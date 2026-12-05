# RetroBat Very Rich Presence

Muestra en Discord a qué estás jugando en **RetroBat**: el nombre del juego, la consola, el tiempo de juego y el **logo del juego** (o un ícono de la consola si no hay logo). Funciona con todas las consolas de RetroBat y con sus emuladores (RetroArch, PCSX2, Dolphin, DuckStation...).

Es un proyecto **gratuito, sin fines de lucro y de uso no comercial**, hecho solo con librerías y repositorios públicos (más abajo, en *Créditos*). Es un complemento para software que ya existe y no está afiliado a ninguna marca: lee el *Aviso legal y condiciones de uso* antes de usarlo o compartirlo.

<p align="center">
  <img src="https://github.com/user-attachments/assets/52ab8cc6-ff7a-4d53-b9c1-17f99e1a09a5" alt="example" width="307" height="301" style="border: 2px solid lightgray; border-radius: 20px;" />
</p>

## Instalación en 3 pasos

1. **Descarga el proyecto:** en esta página pulsa **Code → Download ZIP** y descomprímelo.
2. **Cierra RetroBat por completo** y haz doble clic en **`instalar.bat`**.
3. **Responde las preguntas:** pulsa Enter para aceptar la carpeta de RetroBat que encuentre (o escríbela, por ejemplo `D:\RetroBat`) y elige la opción **1** (aplicación predeterminada).

Listo. Abre RetroBat y lanza un juego: en unos segundos aparecerá en tu Discord.

> No hace falta crear nada en Discord. Si prefieres usar tu propia aplicación, mira *Usar tu propia aplicación de Discord*, más abajo.

### Qué necesitas

- **Windows** con **RetroBat**.
- **Discord de escritorio** abierto (no sirve el navegador), con *Configuración de usuario → Privacidad de la actividad → Compartir mi actividad detectada con otros* activado.
- **Python 3.8 o superior** ([descargar](https://www.python.org/downloads/)). En la primera pantalla del instalador de Python marca **Add python.exe to PATH**.
- Conexión a internet (para las imágenes).

## Qué hace

- Muestra el **nombre del juego** como aparece en tu lista de RetroBat, sin región ni versión (`Crash Twinsanity (USA) (v1.00).iso` → `Crash Twinsanity`).
- Reconoce los **247 sistemas** de la lista oficial de RetroBat. Para más de 130 busca el logo o la carátula del juego, y para 170 tiene un ícono de la consola como imagen de respaldo.
- Encaja los logos horizontales dentro del cuadrado de Discord, sin recortarlos.
- La presencia aparece en un par de segundos, no retrasa el arranque del juego y desaparece al cerrarlo.
- Se instala solo dentro de la carpeta de RetroBat (no toca el registro de Windows).
- Apaga la presencia propia de RetroArch y de los demás emuladores, que de otro modo taparía a esta (el instalador te lo pregunta).

<p align="center">
  <img src="[https://github.com/user-attachments/assets/52ab8cc6-ff7a-4d53-b9c1-17f99e1a09a5](https://github-production-user-asset-6210df.s3.amazonaws.com/202081582/730475975-152e1a10-de88-4c78-ac66-92c7be44415e.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20261205%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20261205T040330Z&X-Amz-Expires=300&X-Amz-Signature=a08d43ee0b5ff0841fb82f4d23238fd79d994773e1d187014a2bd5fa074a4a48&X-Amz-SignedHeaders=host&response-content-type=image%2Fpng)" alt="example" width="307" height="301" style="border: 2px solid lightgray; border-radius: 20px;" />
</p>

## Opciones

El instalador crea `<RetroBat>\discord_rpc\config.json`. Puedes editarlo con el Bloc de notas; los cambios se aplican la próxima vez que abras un juego.

| Opción | Por defecto | Para qué sirve |
|---|---|---|
| `client_id` | el elegido al instalar | Application ID de la aplicación de Discord que se usa. |
| `imagenes` | `true` | Con `false` no se muestran imágenes y no se hace ninguna petición a internet. |
| `ajustar_cuadrado` | `true` | Encaja el logo en un cuadrado con el servicio wsrv.nl. Con `false`, Discord recorta los logos horizontales. |
| `sistemas_excluidos` | `["retrobat", "library", "screenshots"]` | Carpetas de `roms` para las que no se muestra nada (por ejemplo `"windows"`, `"ports"`). |

## Usar tu propia aplicación de Discord (opcional)

Por defecto, todas las personas usan la misma aplicación de Discord, llamada **RetroBat Very Rich Presence**. Si quieres que se vea con tu propio nombre e ícono:

1. Entra a <https://discord.com/developers/applications> e inicia sesión.
2. Pulsa **New Application** y ponle el nombre que quieras.
3. En **General Information** copia el **Application ID**.
4. Ejecuta `instalar.bat`, elige la opción **2** y pega el número.

También puedes cambiarlo después: abre `config.json` y reemplaza el valor de `client_id`.

## Cómo funciona

RetroBat ejecuta los scripts de las carpetas `game-start` y `game-end` cuando abres y cierras un juego. El instalador deja ahí dos archivos `.bat`. El de inicio lanza un pequeño programa en Python que deduce la consola por la carpeta de la ROM (`roms\<sistema>\`), muestra la presencia con el nombre del juego y busca el logo en la base pública de [libretro-thumbnails](https://github.com/libretro-thumbnails). El de cierre quita la presencia.

## Privacidad

- **Lo que ven los demás:** el nombre del juego, la consola y el tiempo de juego, igual que con cualquier presencia de Discord. Si no quieres mostrarlo en algún sistema, añádelo a `sistemas_excluidos`.
- **Servicios externos** (solo si `imagenes` es `true`):
  - `raw.githubusercontent.com` y `api.github.com` (GitHub): para descargar la lista de títulos y los logos. GitHub puede ver tu dirección IP y qué imagen pides, cuyo nombre incluye el título del juego.
  - `wsrv.nl` (solo si `ajustar_cuadrado` es `true`): recibe la dirección de la imagen (con el título del juego) para ajustar su tamaño.
- **Archivos locales:** `registro.txt` y `eventos.txt` (en `discord_rpc`) guardan las rutas de tus ROMs. Se quedan en tu PC; revísalos antes de compartirlos para pedir ayuda.
- El proyecto no envía datos a su autor ni a ningún servidor propio.

## Solución de problemas

- **No aparece nada en Discord:** abre `discord_rpc\eventos.txt`. Si no hay una línea nueva al abrir el juego, RetroBat no ejecutó el script. Si la hay, mira `discord_rpc\registro.txt`: ahí queda el sistema detectado, la imagen buscada y los errores de Discord. Comprueba también que usas Discord de escritorio y que la actividad compartida está activada.
- **Aparece "RetroArch", "PCSX2", etc. en lugar del juego:** es la presencia propia del emulador. Cierra RetroBat, vuelve a ejecutar `instalar.bat` y acepta apagar la presencia de los emuladores.
- **La primera vez que abres una consola tarda en aparecer:** el programa descarga una lista de títulos de esa consola (se guarda 30 días).
- **No aparece el logo de un juego:** no todos los juegos lo tienen; en ese caso se muestra la carátula o el ícono de la consola.

## Desinstalar

Cierra RetroBat y haz doble clic en `desinstalar.bat`. Quita los dos scripts y, si lo aceptas, la carpeta `discord_rpc` y restaura la configuración original que guardó el instalador (`*.antes_de_discord`).

## Aviso legal y condiciones de uso

**Qué es este proyecto.** Es un complemento gratuito para software que ya existe (RetroBat, Discord y los emuladores que RetroBat incluye). No reemplaza ni modifica ninguno de ellos, y no incluye ROMs, BIOS ni imágenes de juegos.

**Sin afiliación.** El autor no está asociado a ninguna marca (ni RetroBat, Discord, libretro, ni fabricantes de consolas o de videojuegos), no está interesado en estarlo y no es la finalidad de este proyecto. Los nombres de productos y marcas que aparecen pertenecen a sus dueños y se mencionan solo para indicar con qué software funciona.

**Uso no comercial.** El proyecto se ofrece únicamente para uso personal y sin fines de lucro, bajo la licencia [PolyForm Noncommercial 1.0.0](LICENSE).

- **Puedes** usarlo, copiarlo, compartirlo y modificarlo para uso personal, de afición, de estudio o dentro de organizaciones sin fines de lucro, instituciones educativas o gubernamentales, conservando el aviso de la licencia.
- **No puedes** venderlo, incluirlo en un producto o servicio comercial o de pago, usarlo en un negocio o empresa, ni usarlo, reutilizarlo o redistribuirlo para promocionar o dar servicio a una marca.
- La licencia **no concede ningún derecho sobre el nombre del proyecto ni sobre marcas de terceros**: no los uses para sugerir que el proyecto cuenta con el respaldo del autor o de alguna marca.

**Uso libre, modificaciones y proyectos derivados.** El proyecto es de uso libre y gratuito. Puedes modificarlo, compartir tus versiones o usarlo como punto de partida para otros proyectos, siempre que sean **no comerciales** y conserves el aviso de derechos de autor y la licencia. No necesitas pedir permiso ni avisar al autor.

**Responsabilidad sobre versiones y proyectos derivados.** Las modificaciones y los proyectos derivados son responsabilidad exclusiva de quien los crea y los comparte. El autor no los respalda, no se hace responsable de ellos ni de su uso, y pide no ser involucrado en reclamaciones, problemas legales o asuntos de marcas relacionados con ellos. Quien publique una versión modificada debe indicar que es una versión independiente y no presentarla como la oficial.

**Componentes de terceros.** Cada librería, servicio e imagen que usa el proyecto mantiene su propia licencia y sus propios términos (ver *Créditos y licencias*). La restricción de uso no comercial se aplica al código de este proyecto, no a ellos.

**Sin garantía.** El proyecto se ofrece tal cual, sin garantías de ningún tipo. Úsalo bajo tu propia responsabilidad.

## Créditos y licencias

Este proyecto es gratuito y sin fines de lucro, y se apoya únicamente en librerías, servicios y repositorios públicos:

- [Python](https://www.python.org) y su biblioteca estándar.
- [pypresence](https://github.com/qwertyquerty/pypresence) (MIT): comunicación con Discord.
- [libretro-thumbnails](https://github.com/libretro-thumbnails): logos y carátulas de los juegos. Pertenecen a sus respectivos dueños y **no se incluyen en este proyecto**: se consultan en línea.
- [retroarch-assets](https://github.com/libretro/retroarch-assets) (licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)): íconos de consola.
- [RetroBat](https://www.retrobat.org): la lista de sistemas se basa en la lista pública de su repositorio, y el proyecto usa su sistema de scripts por eventos.
- [wsrv.nl](https://wsrv.nl): ajuste del tamaño de las imágenes.

El código de este proyecto se publica con la licencia [PolyForm Noncommercial 1.0.0](LICENSE) (uso no comercial). Ver el *Aviso legal y condiciones de uso* más arriba.

---

## English summary

**RetroBat Very Rich Presence** shows the game you are playing in RetroBat as a Discord Rich Presence: game name, console, play time and the game's logo (or a console icon). It supports all 247 systems in RetroBat's official list and works with RetroArch cores and standalone emulators. It is free, non-profit, for non-commercial use only, and built only on public libraries and repositories. It is an add-on for existing software; the author is not affiliated with, and not interested in being associated with, any brand.

**Install:** download the ZIP, close RetroBat, run `instalar.bat`, enter your RetroBat folder and choose option 1 (default application). To use your own Discord application, choose option 2 and paste its Application ID. Settings live in `discord_rpc\config.json`; uninstall with `desinstalar.bat`.
**Requirements:** Windows, RetroBat, Discord desktop, Python 3.8+.
**Privacy:** with images enabled it contacts GitHub (logos) and wsrv.nl (resizing); set `"imagenes": false` to disable all internet requests. Free to use and modify, including as a starting point for other non-commercial projects, with no need to ask permission. Licensed under PolyForm Noncommercial 1.0.0: no commercial use, no use on behalf of brands or companies. Modified versions and derivative projects are the sole responsibility of whoever publishes them; the author does not endorse them and asks not to be involved in any legal or trademark matter related to them. Third-party components keep their own licenses. No ROMs or game art are bundled.
