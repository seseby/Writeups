<h1 align="center">Writeups de ciberseguridad</h1>

<p align="center">Seguridad web · Aplicaciones móviles · Control de acceso</p>

<p align="center">
  <img alt="DockerLabs" src="https://img.shields.io/badge/DockerLabs-1668AC?style=flat-square">
  <img alt="The Hackers Labs" src="https://img.shields.io/badge/The_Hackers_Labs-243447?style=flat-square">
  <img alt="Markdown" src="https://img.shields.io/badge/Markdown-20232A?style=flat-square&amp;logo=markdown&amp;logoColor=white">
</p>

<p align="center">
  <a href="#laboratorios">Laboratorios</a> ·
  <a href="#metodología">Metodología</a> ·
  <a href="#herramientas">Herramientas</a> ·
  <a href="https://github.com/seseby/homelab-cybersecurity-portafolio">Homelab defensivo</a>
</p>

Aquí documento los retos de ciberseguridad que resuelvo en entornos controlados. En cada ejercicio intento identificar qué control falló, qué evidencias permiten medir el impacto y cómo se podría evitar el mismo problema.

## Laboratorios

| Writeup | Plataforma | Tema principal |
| --- | --- | --- |
| [Banking](Docker%20Labs/Banking/APK.md) | DockerLabs | Análisis de una aplicación Android y control de acceso a recursos de usuario (IDOR) |
| [Webinarshop](Docker%20Labs/Webinarshop/Bypass%20MFA.md) | DockerLabs | Inyección SQL y autenticación multifactor (MFA) |
| [CookiePress](Docker%20Labs/CookiePress/Login%20Bypass.md) | DockerLabs | Autenticación en WordPress y seguridad de sus complementos |
| [Asucar](Docker%20Labs/Asucar/Plugin%20Site%20Editor.md) | The Hackers Labs | Acceso a archivos locales desde el complemento Site Editor de WordPress |
| [Flynn](Docker%20Labs/Flynn/SSH%20Hydra.md) | DockerLabs | Análisis de información expuesta en una imagen y seguridad del acceso SSH |

## Qué aprendí al comparar los casos

**Autenticación y autorización.** Webinarshop y CookiePress se centran en cómo una aplicación verifica la identidad de un usuario. Banking plantea una pregunta distinta. Una vez iniciada la sesión, ¿comprueba el servidor que la cuenta tiene permiso para modificar el recurso solicitado?

**Información expuesta.** En Banking y Flynn analicé dos tipos de archivo muy distintos, un paquete de Android y una imagen. Ambos ejercicios me llevaron a revisar qué información recibe el usuario junto con los archivos que publica una aplicación.

## Metodología

Adapto el análisis a cada reto. Cuando el entorno lo permite, organizo el writeup en seis fases.

1. **Alcance.** Defino el objetivo del ejercicio y los límites del entorno autorizado.
2. **Reconocimiento.** Identifico los servicios y componentes relevantes.
3. **Análisis.** Examino el comportamiento observado y planteo una hipótesis sobre su causa.
4. **Validación.** Compruebo el impacto dentro del laboratorio.
5. **Evidencias.** Registro las observaciones, capturas y resultados que sustentan las conclusiones.
6. **Mitigación.** Propongo medidas correctivas y explico cómo comprobaría su eficacia.

## Herramientas

<details>
<summary><strong>Herramientas utilizadas según el laboratorio</strong></summary>

| Área | Herramientas |
| --- | --- |
| Análisis de tráfico HTTP | Burp Suite |
| Revisión de aplicaciones web | Gobuster, WPScan |
| Análisis de inyección SQL | sqlmap |
| Identificación de servicios | Nmap |
| Entorno de trabajo y documentación | Linux, terminal, Markdown |

</details>

## Uso responsable

Los ejercicios se realizaron con fines educativos en laboratorios y retos CTF autorizados. Las pruebas deben limitarse a sistemas propios o a entornos para los que se disponga de autorización expresa y respetar el alcance acordado.

---

**[Ionut Sebastian Cristea](https://github.com/seseby)** · Estudiante de ASIR · [Portfolio académico](https://github.com/seseby/ASIR)
