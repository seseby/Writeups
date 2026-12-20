<p align="center">
  <img src="assets/brutus.webp" width="180" alt="Insignia del laboratorio Brutus de Hack The Box">
</p>

<h1 align="center">Brutus</h1>

**Hack The Box · Sherlocks · Linux · Very Easy · Retirado**

[Volver al índice](../../README.md) · [Cronología](#cronología) · [Investigación](#investigación) · [Respuesta propuesta](#respuesta-propuesta)

> **Aviso de spoilers.** Este informe contiene la resolución del laboratorio y fragmentos de sus registros.

## Resumen ejecutivo

El 6 de marzo de 2024, el servidor de Confluence recibió una ráfaga de intentos fallidos de acceso por SSH desde `65.2.161.68`. Desde esa IP se abrió una terminal como `root` y, minutos después, otra como `cyberjunkie`, una cuenta local recién creada. El segundo acceso demuestra por qué cambiar únicamente la contraseña de `root` habría dejado abierta otra vía de entrada.

Para reconstruir el incidente comparé dos fuentes. **`auth.log`** registra las decisiones de autenticación de SSH y la actividad de gestión de cuentas. **`wtmp`** permite comprobar cuándo quedó registrada una sesión de terminal. El alcance del análisis se limita a las evidencias del laboratorio. El acceso por SSH no demuestra que se explotara una vulnerabilidad de Confluence.

<details>
<summary>Ver el escenario original de Hack The Box</summary>

![Descripción de Brutus y archivos del laboratorio](assets/escenario.webp)

</details>

## Cronología

6 de marzo de 2024 · Horas en UTC

| Hora | Evento | Evidencia |
| --- | --- | --- |
| 06:19:54 | SSH acepta la contraseña de `root` desde `203.101.190.9`. El origen es distinto al de la ráfaga posterior. | `auth.log` |
| 06:31:33 | Se observan fallos repetidos desde `65.2.161.68` contra varias cuentas. | `auth.log` |
| 06:31:40 | SSH acepta la contraseña de `root` desde `65.2.161.68` y registra la desconexión en el mismo segundo. | `auth.log`, PID 2411 |
| 06:32:44 | SSH vuelve a aceptar la contraseña de `root`. `systemd-logind` abre la sesión 37. | `auth.log`, PID de SSH 2491 |
| 06:32:45 | Se registra la terminal de `root` en `pts/1`. | `wtmp`, PID 2549 |
| 06:34:18 | Se crea la cuenta local `cyberjunkie` desde `/dev/pts/1`. | `useradd`, UID 1002 |
| 06:35:15 | Se incorpora la cuenta al grupo `sudo`. | `usermod` |
| 06:37:24 | SSH registra la desconexión de `root` desde el origen investigado. | `auth.log`, PID 2491 |
| 06:37:34 | SSH acepta la contraseña de `cyberjunkie` desde la misma IP. | `auth.log`, PID 2667 |
| 06:37:35 | Queda registrada una nueva terminal en `pts/1` para `cyberjunkie`. | `wtmp`, PID 2667 |
| 06:37:57 | `cyberjunkie` solicita leer `/etc/shadow` como `root`. | `sudo`, campo `COMMAND` |
| 06:39:38 | La misma cuenta solicita el script remoto `linper.sh` mediante `curl` con privilegios de `root`. | `sudo`, campo `COMMAND` |

## Investigación

### Preparación de las evidencias

Con `file auth.log wtmp utmp.py` comprobé qué podía leer directamente. El registro `auth.log` contiene texto ASCII. Para interpretar el archivo binario `wtmp` utilicé el lector `utmp.py` incluido en el ZIP.

![Tipos de archivo identificados con file en Kali Linux](assets/archivos.webp)

### 1. Identificar el origen de los intentos

El primer acceso de `root` que encontré podía llevar a una atribución equivocada. Para comprobar si pertenecía a la misma actividad, revisé las apariciones de su IP y las comparé con los fallos de contraseña.

```bash
grep -F '203.101.190.9' auth.log
grep -F 'Failed password' auth.log
```

![Acceso previo de root y ráfaga de intentos fallidos desde otra dirección](assets/fallos.webp)

En un solo segundo aparecen intentos contra `admin` y `backup`. Unos segundos después aparece `server_adm`. Cambian los puertos de origen y los procesos de SSH, pero se mantiene **`65.2.161.68`**. La concentración temporal y la variedad de usuarios apuntan a un proceso automatizado. Los registros no permiten determinar qué contraseñas se probaron.

### 2. Confirmar la sesión interactiva

Primero busqué las autenticaciones correctas con `grep 'Accepted password' auth.log`.

![SSH acepta dos conexiones de root y una de cyberjunkie desde 65.2.161.68](assets/accesos.webp)

Para `root` aparecen dos accesos desde la IP investigada, a las 06:31:40 y a las 06:32:44. ¿Cuál de los dos abrió una terminal? Para resolverlo comparé esas horas con las de `wtmp`.

En mi instalación de Kali, `last -f wtmp` devolvió `file is not a database`. Revisé el lector de Python incluido en el laboratorio. Lee registros binarios de 384 bytes y convierte las fechas con `time.localtime()`. Para evitar que la zona horaria de mi equipo desplazara las horas del incidente, fijé UTC al ejecutar el script.

```bash
TZ=UTC python3 utmp.py wtmp | grep -F '65.2.161.68'
```

![Dos registros USER de wtmp para root y cyberjunkie con la misma IP de origen](assets/sesiones.webp)

El primer registro `USER` corresponde a `root` a las **06:32:45**. El segundo ilustra la diferencia entre autenticación y sesión. SSH aceptó la contraseña de `cyberjunkie` a las 06:37:34 y la terminal apareció en `wtmp` un segundo después. Ambas sesiones usaron `pts/1` en momentos distintos.

### 3. Delimitar la sesión de root

```bash
grep -i 'session 37' auth.log
grep -F 'Disconnected from user' auth.log
```

![systemd-logind abre la sesión 37 a las 06:32:44 y la cierra a las 06:37:24](assets/sesion-37.webp)

La **sesión 37** se abrió a las 06:32:44, un segundo antes de que `wtmp` registrara la terminal. El número de sesión lo asignó `systemd-logind`. El valor `2549` de `wtmp` corresponde al PID y `pts/1` identifica la terminal.

![Dos desconexiones de root desde el mismo origen, a las 06:31:40 y 06:37:24](assets/logout.webp)

La primera desconexión ocurrió antes de la apertura de la terminal. La segunda, a las **06:37:24**, encaja con la sesión investigada. Entre el registro de la terminal en `wtmp` y esa desconexión transcurrieron **4 minutos y 39 segundos**.

### 4. Creación de la cuenta y asignación de privilegios

```bash
grep -E 'useradd|usermod|groupadd|gpasswd' auth.log
```

![Alta de cyberjunkie con UID 1002 y posterior incorporación al grupo sudo](assets/cuenta.webp)

A las **06:34:18**, `useradd` registró el alta de `cyberjunkie` con UID y GID 1002, directorio personal `/home/cyberjunkie` y shell `/bin/bash`. El campo `from=/dev/pts/1` vincula el alta con la terminal que ocupaba `root` durante la sesión 37.

**57 segundos después**, `usermod` añadió la cuenta al grupo `sudo`. Tras cerrarse la sesión de `root`, el atacante volvió a entrar desde la misma IP con la cuenta recién creada.

### 5. Actividad privilegiada de la nueva cuenta

```bash
grep 'sudo:' auth.log
```

![Eventos sudo de cyberjunkie con usuario de destino root y dos comandos registrados](assets/sudo.webp)

El campo `USER=root` identifica la cuenta de destino. Las líneas de apertura de sesión indican que quien solicitó los privilegios fue `cyberjunkie` (UID 1002).

- **06:37:57 UTC.** El registro muestra una solicitud de lectura de `/etc/shadow`. Trataría los hashes de contraseñas como potencialmente expuestos. El registro no muestra el contenido devuelto.
- **06:39:38 UTC.** El campo `COMMAND` registra una petición de `curl` para recuperar `linper.sh`. La sesión de `sudo` se cerró un segundo después. Para confirmar la transferencia o la ejecución posterior del script harían falta registros de red o de procesos.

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

## Laboratorio completado

![Hack The Box confirma la resolución de Brutus y la obtención de 195 XP](assets/resuelto.webp)
