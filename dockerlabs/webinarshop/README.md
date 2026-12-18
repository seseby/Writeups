# Webinarshop

**DockerLabs / BunkerLabs · Linux · Dificultad media**

| Ficha | Detalle |
| --- | --- |
| Entorno | Reto autorizado de BunkerLabs |
| Área | Inyección SQL y autenticación multifactor |
| Alcance | Máquina Webinarshop del laboratorio |

## Resumen ejecutivo

En Webinarshop comprobé que una inyección SQL exponía registros de usuarios y que el flujo de segundo factor permitía llegar al panel administrativo sin completar correctamente la verificación. La vista final mostraba las cuentas registradas y sus roles.

<details>
<summary>Ficha del reto</summary>

![Ficha de Webinarshop en BunkerLabs](assets/imagen1.png)

</details>

**Índice** · [Reconocimiento](#reconocimiento) · [Exposición de datos](#exposición-de-datos) · [Verificación del segundo factor](#verificación-del-segundo-factor) · [Impacto y límites](#impacto-y-límites) · [Perspectiva defensiva](#perspectiva-defensiva) · [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Creé una cuenta de prueba en la tienda Patitas Felices. Desde el área personal revisé el tráfico HTTP con Burp Suite. El análisis se centró en el tratamiento de los datos enviados por el navegador y en los controles de acceso al panel.

<details>
<summary>Ver evidencias de reconocimiento (3)</summary>

![Portada de la tienda Patitas Felices](assets/imagen2.png)

![Área personal de la cuenta registrada para la prueba](assets/imagen3.png)

![Historial de tráfico de la aplicación en Burp Suite](assets/imagen4.png)

</details>

## Exposición de datos

En las notas de la práctica identifiqué la cabecera `User-Agent` como origen de la inyección SQL. El análisis con sqlmap identificó SQLite y mostró siete tablas. Pude consultar registros de usuarios que incluían información de autenticación.

La aplicación aceptó las credenciales de la cuenta administrativa en el primer paso y presentó una segunda comprobación. En ese punto todavía faltaba determinar qué protegía el segundo factor.

![Pantalla de verificación en dos pasos](assets/imagen11.png)

<details>
<summary>Ver evidencias de exposición de datos (6)</summary>

![Cabecera User-Agent de una petición del navegador](assets/imagen5.png)

![Solicitud HTTP guardada para el análisis del laboratorio](assets/imagen6.png)

![Identificación de SQLite como motor de datos](assets/imagen7.png)

![Relación de siete tablas de la aplicación](assets/imagen8.png)

![Registros de la tabla de usuarios en el entorno de prueba](assets/imagen9.png)

![Pantalla de inicio de sesión de la tienda](assets/imagen10.png)

</details>

## Verificación del segundo factor

Registré una respuesta de verificación fallida. Durante la prueba de manipulación de la respuesta en el cliente, la aplicación pasó al área de administración. La vista final mostró el listado de usuarios, sus roles y sus fechas de alta.

El resultado indica que el flujo permitió consultar información restringida. Sin los registros internos del servidor no puedo precisar en qué momento se concedieron los permisos ni qué comprobación faltó en cada operación.

![Panel de administración con usuarios, roles y fechas de alta](assets/imagen15.png)

<details>
<summary>Ver evidencias de verificación del segundo factor (3)</summary>

![Petición de verificación y respuesta de error del segundo factor](assets/imagen12.png)

![Configuración de la prueba de respuesta en Burp Suite](assets/imagen13.png)

![Área personal con identidad administrativa](assets/imagen14.png)

</details>

## Impacto y límites

Las notas de la sesión también recogen la consulta de compras. La captura final acredita directamente el acceso al listado de usuarios. Para documentar el alcance sobre pedidos haría falta una evidencia específica de esa vista. No comprobé modificaciones de pedidos.

## Perspectiva defensiva

| Objetivo | Medida propuesta |
| --- | --- |
| Prevención | Parametrizar las consultas, incluidas las que registran cabeceras HTTP. Exigir en el servidor que la sesión haya superado el segundo factor antes de autorizar operaciones administrativas. |
| Detección | Correlacionar errores de base de datos, verificaciones fallidas y accesos al panel con el mismo identificador de sesión anonimizado. |
| Respuesta | Invalidar las sesiones afectadas, restablecer las credenciales expuestas y revisar qué datos consultó cada cuenta. |

**Cómo comprobaría la corrección.** Revisaría que las cabeceras se procesen como datos. Con una sesión pendiente del segundo factor, el servidor debería denegar el listado de usuarios, incluso si la interfaz muestra el panel. Una sesión administrativa verificada debería conservar el acceso.

## Lecciones aprendidas

Separé el resultado de cada control. La exposición de credenciales explicaba el primer paso. Para evaluar el MFA tuve que comprobar qué información quedaba disponible después de la verificación fallida.

**Prácticas relacionadas en mi homelab** · [Monitorización con Wazuh](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/06-wazuh-siem.md) · [Análisis de incidentes](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/incident-reports/web-exposure.md)

---

Anterior · [Banking](../banking/) | [Todos los writeups](../../README.md) | Siguiente · [CookiePress](../cookiepress/)
