# Asucar

**DockerLabs · Linux · Dificultad media**

| Ficha | Detalle |
| --- | --- |
| Entorno | Reto autorizado de DockerLabs |
| Área | WordPress, acceso SSH y privilegios locales |
| Alcance | Máquina Asucar del laboratorio |

## Resumen ejecutivo

Identifiqué tres fallos que se encadenaron en Asucar. WordPress permitió leer un archivo local, una cuenta aceptó una contraseña débil y una regla de sudo concedió permisos excesivos. La comprobación final mostró una sesión como `root`.

<details>
<summary>Ficha del reto</summary>

![Ficha de Asucar en DockerLabs](assets/imagen1.png)

</details>

**Índice** · [Reconocimiento](#reconocimiento) · [Exposición de archivos](#exposición-de-archivos) · [Acceso inicial](#acceso-inicial) · [Privilegios e impacto](#privilegios-e-impacto) · [Perspectiva defensiva](#perspectiva-defensiva) · [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

El servidor Debian ofrecía SSH y un sitio WordPress bajo Apache. WPScan no identificó complementos en la primera revisión. Al leer el código de la página encontré una referencia a Site Editor. El archivo informativo del complemento indicaba la versión estable 1.1.

![Archivo informativo de Site Editor con la etiqueta estable 1.1](assets/imagen6.png)

<details>
<summary>Ver evidencias de reconocimiento (4)</summary>

![Servicios SSH y HTTP identificados en Debian](assets/imagen2.png)

![Rutas web y códigos HTTP observados](assets/imagen3.png)

![WPScan informa de que no ha encontrado complementos](assets/imagen4.png)

![Referencia a Site Editor en el código de la página](assets/imagen5.png)

</details>

## Exposición de archivos

Relacioné el comportamiento del complemento con [CVE-2018-7422](https://nvd.nist.gov/vuln/detail/CVE-2018-7422). La respuesta web contenía entradas de `/etc/passwd`. Esto confirmó la lectura de un archivo local y reveló nombres de cuentas. La contraseña utilizada después no procedía de ese archivo.

<details>
<summary>Ver evidencias de exposición de archivos (3)</summary>

![Referencia pública sobre la inclusión de archivos en Site Editor](assets/imagen7.png)

![Fragmento de la referencia técnica consultada](assets/imagen8.png)

![Respuesta web con entradas de cuentas del sistema](assets/imagen9.png)

</details>

## Acceso inicial

La prueba de autenticación mostró que una de las cuentas aceptaba una contraseña débil. La sesión SSH confirmó que podía iniciar sesión como usuario local. En ese momento aún no tenía privilegios de administración.

<details>
<summary>Ver evidencias de acceso inicial (2)</summary>

![Resultado de la comprobación de credenciales de laboratorio](assets/imagen10.png)

![Sesión SSH inicial de la cuenta sin privilegios](assets/imagen11.png)

</details>

## Privilegios e impacto

La revisión de permisos mostró que la cuenta podía ejecutar PuTTYgen mediante sudo sin volver a autenticarse. Esa autorización permitía modificar archivos protegidos. La segunda sesión y el resultado de `whoami` confirmaron el acceso como superusuario.

![Resultado de whoami con identidad root](assets/imagen15.png)

<details>
<summary>Ver evidencias de privilegios e impacto (3)</summary>

![Registro de generación de una clave durante la práctica](assets/imagen13.png)

![Registro de la operación privilegiada con PuTTYgen](assets/imagen14.png)

![Segunda sesión SSH con identidad de superusuario](assets/imagen12.png)

</details>

## Perspectiva defensiva

| Objetivo | Medida propuesta |
| --- | --- |
| Prevención | Retirar el complemento vulnerable, exigir claves SSH y limitar sudo a operaciones concretas que requiera cada cuenta. |
| Detección | Correlacionar solicitudes anómalas de WordPress, accesos SSH y cambios en las claves autorizadas de cuentas privilegiadas. |
| Respuesta | Aislar el servidor afectado, preservar los registros y revisar las claves, las cuentas y las reglas de sudo antes de recuperar el servicio. |

**Cómo comprobaría la corrección.** Comprobaría por separado que WordPress impide la lectura de archivos ajenos al sitio, que SSH exige una clave válida y que los permisos efectivos del usuario coinciden con su función.

## Lecciones aprendidas

El primer informe de WPScan omitió un complemento que sí aparecía en la página. También aprendí a separar tres impactos que requieren controles distintos, desde la divulgación de nombres de usuario hasta el acceso como superusuario.

**Prácticas relacionadas en mi homelab** · [Acceso SSH](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/01-linux-hardening.md) · [Análisis de registros](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/06-wazuh-siem.md)

---

Anterior · [CookiePress](../cookiepress/) | [Todos los writeups](../../README.md) | Siguiente · [Flynn](../flynn/)
