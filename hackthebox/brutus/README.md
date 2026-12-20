# Brutus

**Hack The Box · Sherlocks · Linux · Very Easy · Retirado**

[Volver al índice](../../README.md) · [Cronología](#cronología) · [Investigación](#investigación) · [Respuesta propuesta](#respuesta-propuesta)

> **Aviso de spoilers.** Este informe contiene la resolución del laboratorio y fragmentos de sus registros.

## Resumen ejecutivo

El 6 de marzo de 2024, el servidor de Confluence recibió una ráfaga de intentos fallidos de acceso por SSH desde `65.2.161.68`. Desde esa IP se abrió una terminal como `root` y, minutos después, otra como `cyberjunkie`, una cuenta local recién creada. El segundo acceso demuestra por qué cambiar únicamente la contraseña de `root` habría dejado abierta otra vía de entrada.

Para reconstruir el incidente comparé dos fuentes. **`auth.log`** registra las decisiones de autenticación de SSH y la actividad de gestión de cuentas. **`wtmp`** permite comprobar cuándo quedó registrada una sesión de terminal. El alcance del análisis se limita a las evidencias del laboratorio. El acceso por SSH no demuestra que se explotara una vulnerabilidad de Confluence.

## Cronología

6 de marzo de 2024 · Horas en UTC

| Hora | Evento | Evidencia |
| --- | --- | --- |
| 06:19:54 | SSH acepta la contraseña de `root` desde `203.101.190.9`. El origen es distinto al de la ráfaga posterior. | `auth.log` |
| 06:31:33 | Se observan fallos repetidos desde `65.2.161.68` contra varias cuentas. | `auth.log` |
| 06:31:40 | Se desconecta una conexión de `root` desde esa IP, anterior a la sesión interactiva investigada. | `auth.log`, PID 2411 |
| 06:32:45 | Se registra la terminal de `root` en `pts/1`. | `wtmp`, PID 2549 |
| 06:37:24 | SSH registra la desconexión de `root` desde el origen investigado. | `auth.log`, PID 2491 |
| 06:37:34 | SSH acepta la contraseña de `cyberjunkie` desde la misma IP. | `auth.log`, PID 2667 |
| 06:37:35 | Queda registrada una nueva terminal en `pts/1` para `cyberjunkie`. | `wtmp`, PID 2667 |

## Investigación

### 1. Identificar el origen de los intentos

El primer acceso de `root` que encontré podía llevar a una atribución equivocada. Para comprobar si pertenecía a la misma actividad, revisé las apariciones de su IP y las comparé con los fallos de contraseña.

```bash
grep -F '203.101.190.9' auth.log
grep -F 'Failed password' auth.log
```

![Acceso previo de root y ráfaga de intentos fallidos desde otra dirección](assets/fallos.webp)

En un solo segundo aparecen intentos contra `admin` y `backup`. Unos segundos después aparece `server_adm`. Cambian los puertos de origen y los procesos de SSH, pero se mantiene **`65.2.161.68`**. La concentración temporal y la variedad de usuarios apuntan a un proceso automatizado. Los registros no permiten determinar qué contraseñas se probaron.

### 2. Confirmar la sesión interactiva

En mi instalación de Kali, `last -f wtmp` devolvió `file is not a database`. Revisé el lector de Python incluido en el laboratorio. Lee registros binarios de 384 bytes y convierte las fechas con `time.localtime()`. Para evitar que la zona horaria de mi equipo desplazara las horas del incidente, fijé UTC al ejecutar el script.

```bash
TZ=UTC python3 utmp.py wtmp | grep -F '65.2.161.68'
```

![Dos registros USER de wtmp para root y cyberjunkie con la misma IP de origen](assets/sesiones.webp)

El primer registro `USER` corresponde a `root` a las **06:32:45**. El segundo ilustra la diferencia entre autenticación y sesión. SSH aceptó la contraseña de `cyberjunkie` a las 06:37:34 y la terminal apareció en `wtmp` un segundo después. Ambas sesiones usaron `pts/1` en momentos distintos.

### 3. Delimitar la sesión de root

```bash
grep -F 'New session' auth.log | grep -F 'of user root'
grep -F 'Disconnected from user' auth.log
```

Al cruzar la hora de apertura con los eventos de `systemd-logind`, identifiqué la **sesión 37**. El número de sesión lo asignó `systemd-logind`. El valor `2549` de `wtmp` corresponde al PID y `pts/1` identifica la terminal.

![Dos desconexiones de root desde el mismo origen, a las 06:31:40 y 06:37:24](assets/logout.webp)

La primera desconexión ocurrió antes de la apertura de la terminal. La segunda, a las **06:37:24**, encaja con la sesión investigada. Entre la apertura y esa desconexión transcurrieron **4 minutos y 39 segundos**.

### 4. Persistencia y actividad privilegiada

Para revisar la creación de la cuenta y los comandos registrados por `sudo` se pueden separar los eventos así:

```bash
grep -E 'useradd|usermod|gpasswd' auth.log | grep -F 'cyberjunkie'
grep -F 'sudo:' auth.log | grep -F 'COMMAND='
grep -iF 'session 37' auth.log
```

La sesión de `cyberjunkie` en `wtmp` confirma que la nueva cuenta llegó a utilizarse. Los eventos de gestión de usuarios permiten distinguir el alta de la cuenta de su incorporación al grupo `sudo`.

**Contraste documental.** Para los eventos que no aparecen en las capturas, consulté el [análisis de Brutus de Dudji, apartados 4 a 8](https://dudji.com/writeups/sherlocks/dfir/brutus/). Allí se documentan el cierre de la sesión 37, la pertenencia al grupo `sudo` y dos acciones privilegiadas de interés:

- Una solicitud de lectura de `/etc/shadow`, que obliga a considerar la posible exposición de los hashes de contraseñas.
- Una petición mediante `curl` para recuperar el script `linper.sh`. El campo `COMMAND` permite identificar el recurso solicitado. Para confirmar una transferencia completa o la ejecución posterior del script harían falta otras evidencias.

## MITRE ATT&CK

| Técnica | Evidencia en el caso |
| --- | --- |
| [T1110 · Brute Force](https://attack.mitre.org/techniques/T1110/) | Ráfaga de contraseñas rechazadas por SSH para varios usuarios desde una misma IP. |
| [T1078.003 · Local Accounts](https://attack.mitre.org/techniques/T1078/003/) | Sesiones interactivas con dos cuentas locales desde el mismo origen. |
| [T1136.001 · Create Account: Local Account](https://attack.mitre.org/techniques/T1136/001/) | Creación de `cyberjunkie` como vía de acceso persistente. |

## Respuesta propuesta

Dado que hubo acceso interactivo como `root`, trataría el servidor completo como comprometido.

1. **Contención y preservación.** Aislar el servidor, conservar los registros y capturar el estado de las sesiones antes de cerrarlas. Buscar el mismo origen y la cuenta nueva en otros equipos del entorno.
2. **Recuperación.** Revocar los accesos sospechosos, revisar claves SSH y permisos de administración, rotar los secretos expuestos desde un equipo de confianza y restaurar el servidor desde una imagen verificada.
3. **Prevención.** Validar primero un acceso administrativo alternativo con cuentas individuales y claves SSH. Después, deshabilitar el acceso SSH directo de `root` y la autenticación por contraseña.
4. **Detección.** Correlacionar una ráfaga de fallos con un acceso aceptado desde la misma IP y una posterior alta en un grupo privilegiado. Validar la alerta reproduciendo los registros del laboratorio y comprobar que el acceso aislado de las 06:19:54 queda fuera de esa secuencia.

## Qué aprendí

Mi primera pista fue un acceso correcto de `root` que pertenecía a otro origen. Después confundí la hora de autenticación de la cuenta nueva con el inicio de la primera sesión. Comparar IP, usuario, terminal y hora entre los dos archivos me permitió corregir ambas interpretaciones. En una investigación futura empezaría por construir esa cronología antes de atribuir una acción a una cuenta.
