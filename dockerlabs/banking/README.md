# Banking

**DockerLabs / BunkerLabs · Linux · Dificultad media**

| Ficha | Detalle |
| --- | --- |
| Entorno | Reto autorizado de BunkerLabs |
| Área | Aplicación Android, autorización de cuentas y sesiones JWT |
| Alcance | Máquina Banking del laboratorio |

## Resumen ejecutivo

En Banking documenté dos formas independientes de acceder a la cuenta administrativa. En la primera, el servidor permitió cambiar la contraseña de otra cuenta. En la segunda, la exposición del repositorio comprometió la clave de firma que protegía las sesiones.

<details>
<summary>Ficha del reto</summary>

![Ficha de Banking en BunkerLabs](assets/imagen1.png)

</details>

**Índice** · [Reconocimiento](#reconocimiento) · [Caso 1 Autorización de cuentas](#caso-1-autorización-de-cuentas) · [Caso 2 Firma de sesiones](#caso-2-firma-de-sesiones) · [Comparación de resultados](#comparación-de-resultados) · [Perspectiva defensiva](#perspectiva-defensiva) · [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Encontré un servicio HTTP en el puerto 8000. La página ofrecía un APK de Android. Al revisar sus recursos y la documentación de la API con JADX, identifiqué dos pistas que investigué por separado.

<details>
<summary>Ver evidencias de reconocimiento (6)</summary>

![Servicio HTTP de Banking en el puerto 8000](assets/imagen2.png)

![Portada de la banca digital](assets/imagen3.png)

![Enlace de descarga de la aplicación Android](assets/imagen4.png)

![Contenido del paquete APK de Banking](assets/imagen5.png)

![Referencias a operaciones de cuenta en los recursos de la aplicación](assets/imagen6.png)

![Documentación de la API en la vista de JADX](assets/imagen7.png)

</details>

## Caso 1 Autorización de cuentas

**Hipótesis.** El servidor podía estar aceptando la cuenta indicada en una solicitud de cambio de contraseña sin comprobar que perteneciera al usuario autenticado.

**Evidencia.** Registré una cuenta ordinaria y revisé el formulario de seguridad y su petición HTTP. La aplicación confirmó un cambio para una cuenta distinta. El inicio de sesión posterior mostró el panel de `admin`.

**Impacto.** El fallo de autorización sobre el recurso (IDOR) permitió cambiar una credencial ajena. La operación afectó a la cuenta incluso después de cerrar la sesión inicial.

![Panel de Banking tras el acceso como admin](assets/imagen12.png)

<details>
<summary>Ver evidencias de caso 1 autorización de cuentas (4)</summary>

![Panel de la cuenta ordinaria de prueba](assets/imagen8.png)

![Formulario de cambio de contraseña](assets/imagen9.png)

![Petición de cambio de contraseña de la cuenta de prueba](assets/imagen10.png)

![Respuesta de la API que confirma el cambio para otra cuenta](assets/imagen11.png)

</details>

## Caso 2 Firma de sesiones

**Hipótesis.** Una referencia en los recursos de Android apuntaba a una copia del repositorio del servidor. Comprobé que se podía consultar por HTTP y revisé la configuración recuperada.

**Evidencia.** El código incluía una clave de firma predeterminada. Su presencia en el código por sí sola no indica que el servidor la utilice. En esta práctica, la API reconoció la identidad administrativa del token de prueba y el panel reflejó esa misma cuenta.

**Impacto.** La aplicación aceptó una identidad administrativa sin que esta segunda resolución requiriera cambiar la contraseña de la cuenta.

![Panel de admin y vista de almacenamiento del navegador](assets/imagen22.png)

<details>
<summary>Ver evidencias de caso 2 firma de sesiones (9)</summary>

![Referencia a una copia del repositorio en los recursos del APK](assets/imagen13.png)

![Índice del directorio Git accesible por HTTP](assets/imagen14.png)

![Directorio recuperado durante la práctica](assets/imagen15.png)

![Archivos de la aplicación y su configuración](assets/imagen16.png)

![Configuración con un valor predeterminado para la clave de firma](assets/imagen17.png)

![Respuesta de inicio de sesión con un token de la cuenta de prueba](assets/imagen18.png)

![Campos de identidad del JWT original](assets/imagen19.png)

![Identidad administrativa en el token de laboratorio](assets/imagen20.png)

![Respuesta de la API con la identidad administrativa](assets/imagen21.png)

</details>

## Comparación de resultados

| Pregunta | Caso 1 | Caso 2 |
| --- | --- | --- |
| ¿Qué falló? | La comprobación de permisos sobre la cuenta | La protección de la clave de firma |
| ¿Qué se vio afectado? | La contraseña de otra cuenta | La confianza en la identidad de la sesión |
| ¿Qué evidencia lo respalda? | Confirmación del cambio y acceso posterior | Respuesta de la API y cuenta visible en el panel |

Las capturas acreditan el acceso al panel. No evalué transferencias ni otras operaciones financieras.

## Perspectiva defensiva

| Objetivo | Medida propuesta |
| --- | --- |
| Prevención | Comprobar la titularidad de cada recurso en el servidor. Excluir el historial de Git del despliegue y gestionar las claves fuera del código. |
| Detección | Auditar los cambios de contraseña con identificadores de actor y cuenta afectada. Correlacionar accesos a archivos internos con actividad administrativa inusual, sin registrar tokens completos. |
| Respuesta | Revisar los cambios de contraseña, retirar la copia publicada, rotar la clave expuesta e invalidar las sesiones afectadas. |

**Cómo comprobaría la corrección.** Con dos cuentas de prueba, verificaría que cada una solo pueda modificar su propia contraseña. Por separado comprobaría que el repositorio ya no sea accesible por HTTP y que el servidor rechace sesiones firmadas con la clave retirada.

## Lecciones aprendidas

Llegué al mismo panel por dos vías. Comparar la identidad de quien realiza una acción con la cuenta afectada me ayudó a distinguir un fallo de permisos de otro que comprometía la propia identidad de la sesión.

**Prácticas relacionadas en mi homelab** · [Exposición de archivos](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/incident-reports/web-exposure.md) · [Registros de Nginx](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/06-wazuh-siem.md)

---

[Todos los writeups](../../README.md) | Siguiente · [Webinarshop](../webinarshop/)
