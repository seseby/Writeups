# Flynn

**DockerLabs · Linux · Dificultad fácil**

| Ficha | Detalle |
| --- | --- |
| Entorno | Reto autorizado de DockerLabs |
| Área | Acceso remoto y autenticación SSH |
| Alcance | Máquina Flynn del laboratorio |

## Resumen ejecutivo

Accedí por SSH a una cuenta cuya contraseña coincidía con el nombre de usuario. La sesión confirmó acceso como usuario ordinario. La imagen publicada en la web fue una pista que descarté durante el análisis.

<details>
<summary>Ficha del reto</summary>

![Ficha de Flynn en DockerLabs](assets/imagen1.png)

</details>

**Índice** · [Reconocimiento](#reconocimiento) · [Análisis de la imagen](#análisis-de-la-imagen) · [Acceso e impacto](#acceso-e-impacto) · [Perspectiva defensiva](#perspectiva-defensiva) · [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Identifiqué dos servicios, HTTP en el puerto 80 y SSH en el 22. La portada contenía un título y una referencia a un archivo PNG. Revisé primero esa pista para determinar si aportaba información relevante para el acceso remoto.

<details>
<summary>Ver evidencias de reconocimiento (3)</summary>

![Servicios SSH y HTTP disponibles en la máquina](assets/imagen2.png)

![Descarga de la página de inicio del laboratorio](assets/imagen5.png)

![HTML con el título Flynn y la referencia al PNG](assets/imagen6.png)

</details>

## Análisis de la imagen

El análisis con binwalk mostró referencias a TIFF y Zlib dentro del PNG. Esas firmas, por sí solas, no demuestran que se haya ocultado información. No recuperé credenciales ni datos útiles de la imagen.

![Estructuras PNG, TIFF y Zlib identificadas por binwalk](assets/imagen7.png)

## Acceso e impacto

La prueba de autenticación confirmó que la cuenta aceptaba una contraseña predecible. Una vez dentro, comprobé la identidad de la sesión. El UID 1001 delimita el resultado obtenido en esta práctica. No documenté una escalada de privilegios.

![Identidad de la sesión con UID 1001 y usuario flynn](assets/imagen4.png)

<details>
<summary>Ver evidencias de acceso e impacto (3)</summary>

![Lista de nombres considerada en el ejercicio](assets/imagen8.png)

![Resultado de la prueba de autenticación de la cuenta del laboratorio](assets/imagen9.png)

![Inicio de sesión remoto en Ubuntu](assets/imagen3.png)

</details>

## Perspectiva defensiva

| Objetivo | Medida propuesta |
| --- | --- |
| Prevención | Usar claves públicas en SSH y desactivar el acceso por contraseña tras verificar el acceso con clave. |
| Detección | Revisar en los registros de SSH los fallos repetidos seguidos de un acceso correcto para la misma cuenta. |
| Respuesta | Revocar el acceso comprometido, revisar las sesiones y aplicar bloqueos temporales al origen si procede. |

**Cómo comprobaría la corrección.** Verificaría que el cliente autorizado entra con su clave y que un intento sin ella queda rechazado y registrado.

## Lecciones aprendidas

Aprendí a descartar una hipótesis cuando la evidencia no la respalda. La comprobación de identidad al final de la sesión me permitió precisar hasta dónde llegaba el acceso.

**Prácticas relacionadas en mi homelab** · [Claves SSH](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/01-linux-hardening.md) · [Fail2ban](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/04-fail2ban.md)

---

Anterior · [Asucar](../asucar/) | [Todos los writeups](../../README.md)
