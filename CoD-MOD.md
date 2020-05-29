# CoD-MOD
- Creado por **[momo5502](https://momo5502.com/)** y **[Dasfonia](https://www.youtube.com/user/Those2menoverthere)**.
- Compilado por **urmomma**.
- También se le da créditos y gracias a **[NTAuthority](https://refint.net/)**, **kiwidog** ([#1](https://kiwidog.me/) - [#2](https://allenthinks.com/blog/)), **zxz0O0**, **Icedream**, **the_Uli**, **Dekart811** y **archony** ([#1](http://triobit.net/) - [#2](http://archon.rekt.in/)).

### Resumen
- Este proyecto tiene como objetivo proporcionar la capacidad de modificar el **SP** / **SO** de IW4 e IW5.
  - Muy similar a la forma en que IW4M (proyecto de FourDeltaOne) lo permitía.
- Puedes visitar el [Repositorio de CoD-MOD](https://github.com/momo5502/cod-mod), de ahí he traducido todo (aunque los créditos los he tomado de `\spdata\console.log`).

## Lista de características en IW4
- Eliminar la Autenticación de Steam.
- Eliminar la censura en las versiones alemanas.
- Permitir que se salte la introducción de la Campaña.
- Sistema de logros personalizados (pulse <kbd>F11</kbd> dentro del juego para ver su progreso).
- Cooperativo funcional con comando `connect` (escribe `connect IP:Puerto` en la consola para conectar. El Puerto por defecto es `28960`).
- Developer Console (protecciones de Escritura y Lectura eliminadas, pulse tilde (<kbd>~</kbd>) para abrirla).
- Facilidad de uso porque MANIPULA AMBAS VERSIONES de `iw4sp.exe` sin problemas.
- Cargar GameScript Code (archivos `.gsc`, `\maps` o `\character`, etc.).
- Cargar archivos String (`.str`, `\english\localizedstrings`).
- Cargar archivos UI (archivos `.menu`, `\ui` o `\ui\scriptmenus`).
- Carga y descarga de Entidades d3dbsp.
- Carga y descarga de archivos de armas personalizados.
- Sin Bordes (`/r_fullscreen 0; vid_xpos 0; vid_ypos 0`).
- Activar Hitmakers (`/scr_damageFeedback 1`).
- Las modificaciones de DVAR comunes se guardan (`/cg_fov 1` hasta `160`).
- Cargar los `.iwi` de CoD: OL sin crasheos.
- Creación de MiniDump para la depuración.

## Lista de características en IW5
- Eliminar la Autenticación de Steam.
- Consola Externa.
- Maneja sólo las versiones 1.0.358 y 1.4.382 a partir de ahora.
- Sin Bordes (`/r_fullscreen 0; vid_xpos 0; vid_ypos 0`).
- Las modificaciones de DVAR comunes se guardan (`/cg_fov 1` hasta `160`).
- Creación de MiniDump para la depuración.

## Instalación / Utilización
- Compile y ponga el `d3d9.dll` en la carpeta del CoD: MW 2.
  - Oh bien, descargue el [CoD-MOD-31337.zip](../../IW4x/blob/master/Cliente/CoD-MOD-31337.zip) y extrae los 3 archivos en la carpeta del CoD: MW 2.
  - 🎥 He creado un **vídeo tutorial**, quizás te sea de gran ayuda: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2 - YouTube](https://www.youtube.com/watch?v=G063eBJ2_mM)
    - El vídeo se hace como si no tenés nada, donde te tocará descargar e instalar el juego base y se te enseñará a como instalar CoD-MOD e IW4x, jugar en Solo, Crear y Unirte a las Partidas, etc.
- Los archivos modificados de su elección deben ser puestos en sus respectivas carpetas dentro de la nueva carpeta de datos que se crea automáticamente por el `.dll`.
  - Algunos ejemplos:
    - `CoD MW 2\spdata\english\localizedstrings\example.str`
    - `CoD MW 2\spdata\ui\scriptmenus\pausedmenu.menu`
    - `CoD MW 2\spdata\maps\estate.gsc`
