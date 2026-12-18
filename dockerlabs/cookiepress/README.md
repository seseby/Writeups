# CookiePress

**DockerLabs / BunkerLabs · Linux · Dificultad media**

| Ficha | Detalle |
| --- | --- |
| Entorno | Reto autorizado de BunkerLabs |
| Área | WordPress y autenticación con Pie Register |
| Alcance | Máquina CookiePress del laboratorio |

## Resumen ejecutivo

El sitio me reconoció como administrador sin haber validado las credenciales de esa cuenta. Documenté la emisión de la sesión, la identidad que mostraba WordPress y las vistas administrativas disponibles.

<details>
<summary>Ficha del reto</summary>

![Ficha de CookiePress en BunkerLabs](assets/imagen1.png)

</details>

**Índice** · [Reconocimiento](#reconocimiento) · [Análisis de la sesión](#análisis-de-la-sesión) · [Impacto confirmado](#impacto-confirmado) · [Perspectiva defensiva](#perspectiva-defensiva) · [Lecciones aprendidas](#lecciones-aprendidas)

## Reconocimiento

Identifiqué una instalación de WordPress servida por Apache. La revisión inicial de rutas no explicó el problema. WPScan identificó Pie Register y el archivo informativo del complemento indicaba la versión 3.7.1.0.

![Etiqueta estable 3.7.1.0 en la documentación de Pie Register](assets/imagen5.png)

<details>
<summary>Ver evidencias de reconocimiento (3)</summary>

![Servidor HTTP con Apache y WordPress](assets/imagen2.png)

![Resultado de la revisión inicial de rutas web](assets/imagen3.png)

![WPScan identifica Pie Register y su versión declarada](assets/imagen4.png)

</details>

## Análisis de la sesión

Contrasté la versión declarada con la referencia de [CVE-2025-34077](https://nvd.nist.gov/vuln/detail/CVE-2025-34077). Durante la prueba, la aplicación emitió cookies de autenticación sin que hubiera acreditado la identidad de la cuenta administradora. Después comprobé qué identidad asociaba WordPress a la sesión.

<details>
<summary>Ver evidencias de análisis de la sesión (4)</summary>

![Referencias consultadas sobre la vulnerabilidad del complemento](assets/imagen6.png)

![Extracto de la prueba descrita en la referencia](assets/imagen7.png)

![Respuesta HTTP que establece cookies de WordPress](assets/imagen8.png)

![Cookies de la sesión de prueba en el navegador](assets/imagen9.png)

</details>

## Impacto confirmado

La barra superior identificaba la cuenta como `admin`. Pude consultar el escritorio y el perfil de administración. La evidencia alcanza al panel de WordPress. No comprobé el control del sistema operativo.

![Vista del escritorio de administración de WordPress](assets/imagen11.png)

<details>
<summary>Ver evidencias de impacto confirmado (2)</summary>

![Barra de WordPress con la cuenta admin activa](assets/imagen10.png)

![Perfil de WordPress con el usuario admin](assets/imagen12.png)

</details>

## Perspectiva defensiva

| Objetivo | Medida propuesta |
| --- | --- |
| Prevención | Actualizar o desactivar Pie Register y exigir que el servidor verifique la identidad antes de emitir una sesión. |
| Detección | Relacionar los inicios de sesión de administradores con el método de autenticación empleado y los cambios de permisos. Evitar registrar cookies completas. |
| Respuesta | Invalidar las sesiones afectadas y revisar las cuentas administrativas, los complementos y los cambios recientes. |

**Cómo comprobaría la corrección.** Repetiría la comprobación con una sesión nueva. Sin autenticación válida, el servidor debería denegar el panel. Después comprobaría que una cuenta autorizada sigue accediendo correctamente.

## Lecciones aprendidas

La versión declarada del complemento me ayudó a formular una hipótesis. Lo que permitió medir el impacto fue comprobar qué identidad reconocía el sitio y qué páginas podía consultar con esa sesión.

**Prácticas relacionadas en mi homelab** · [Monitorización web](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/docs/06-wazuh-siem.md) · [Respuesta a incidentes](https://github.com/seseby/homelab-cybersecurity-portafolio/blob/main/incident-reports/web-exposure.md)

---

Anterior · [Webinarshop](../webinarshop/) | [Todos los writeups](../../README.md) | Siguiente · [Asucar](../asucar/)
