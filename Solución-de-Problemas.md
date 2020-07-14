## System Error: binkw32.dll was not found
- **Descripción del problema**
  - Obtienes este error cuando intentas iniciar IW4x.
  - Este problema se debe a que los archivos del juego base están incompletos o corruptos.
    - Lo que hace que el juego no pueda localizar un archivo central requerido para iniciar el juego.
    - Si descargaste este DLL en Google y lo pusiste en tu carpeta, entonces NECESITAS QUITARLO! Pueden causar más problemas y también se utilizan para difundir malware.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## System Error: mss32.dll was not found
- **Descripción del problema**
  - Obtienes este error cuando intentas iniciar IW4x.
  - Este problema se debe a que los archivos del juego base están incompletos o corruptos.
    - Lo que hace que el juego no pueda localizar un archivo central requerido para iniciar el juego.
    - Si descargaste este DLL en Google y lo pusiste en tu carpeta, entonces NECESITAS QUITARLO! Pueden causar más problemas y también se utilizan para difundir malware.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## System Error: d3dx9_40.dll was not found
- **Descripción del problema**
  - Obtienes este error cuando intentas iniciar IW4x.
  - Este problema se debe a que no tienes instalado DirectX 9.0c.
- **Soluciones**
  - Ve a la carpeta del Juego Base, y entra a las carpetas `Redist\DirectX` para luego iniciar el `DXSETUP.exe`.
    - Una vez finalizada la instalación, reinicia la PC.
  - Si no tenes la carpeta `Redist`, puedes descargarla desde [aquí](https://drive.google.com/file/d/1eEIEWSUQqDMOwOAKWEJ4VFbyK0cHiW9w/view).
    - O descargar el [DirectX End-User Runtimes (March 2009)](https://www.microsoft.com/en-us/download/details.aspx?id=19743).

## Error during initialization: Couldn't load fileSysCheck.cfg
- **Descripción del problema**
  - Obtienes este error cuando intentas iniciar IW4x.
  - Este problema se debe a que los archivos del juego base están incompletos o corruptos.
    - Lo que hace que el juego no pueda localizar un archivo central requerido para iniciar el juego.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## Couldn't load image 'XXX'
- **Descripción del problema**
  - Esto se debe a que el juego intenta cargar una imagen que no existe o está corrupta.
    - Esto casi siempre es causado por una instalación del juego incompleta o corrupta.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## Entry Point Not Found - (DirectSound)
- **Descripción del problema**
  - Este error significa que has intentado descargar una versión DLL incompatible (`mss32.dll`).
  - Esto no funcionará y no se recomienda debido al gran riesgo de infección de virus.
    - Si has hecho esto en primer lugar debido a un error de DLL faltante, es muy probable que la instalación del juego esté incompleta ya que el `mss32.dll` es parte del juego base.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## Zone Version XXX is not supported
- **Descripción del problema**
  - Esto es causado por la falta de coincidencia de los archivos del juego y binarios.
    - Ocurre con instalaciones de juegos corruptas / incompletas.
- **Solución**
  - Reinstala el Juego Base e IW4x, una gran opción es que veas este vídeo: [CoD-MOD + IW4x : Descarga e Instalación de Modern Warfare 2](https://www.youtube.com/watch?v=G063eBJ2_mM).

## Fatal Error con Steam
- **Descripción del problema**
  - Debido a una actualización de Steam, obtendrás este error al abrir IW4x mientras tengas Steam abierto.
    - Debes hacer una de las siguientes soluciones, no todas a la vez.
- **Soluciones**
  - Cierra Steam y luego inicia IW4x.
    - O iniciar IW4x usando `-nosteam` ([ejemplo](https://i.imgur.com/f7oLzNU.png)), así no tendrás que cerrar Steam antes de jugar.
  - Descarga este [iw4x.dll](https://cdn.discordapp.com/attachments/265852764238774273/731989409288814712/iw4x.dll) y reemplazalo con el original.

## Fatal Error en Servidor Dedicado
- **Descripción del problema**
  - Inicias tu Servidor Dedicado y al poco tiempo se cierra con un Fatal Error.
    - Lamentablemente, es un bug conocido que está relacionado con los Nodos y que aún no ha podido ser solucionado completamente.
- **Soluciones**
  - Tendrás que poner `+set sv_lanonly "1"` en tu `.bat` o `set sv_lanonly "1"` en tu `.cfg`.
    - Si estás usando mi [IW4x-Servidor-Dedicado-CFG.zip](../raw/master/Servidor/IW4x-Servidor-Dedicado-CFG.zip), tendrás en el `.bat` una parte que dice `set VisibilidadServidor=0` y deberás ponerlo en `1`.
  - Esto hace que el servidor no aparezca en la lista de servidores (suponiendo que no ha podido aparecer antes), pero los jugadores podrán conectar [abriendo la consola](../wiki/Preguntas-frecuentes#c%C3%B3mo-puedo-abrir-y-usar-la-consola) y escribiendo `connect IP:Puerto` de tu servidor.
    - Además, cuanta más gente se conecte, más posibilidad de que el servidor aparezca en la lista (los jugadores pueden escribir `addnode IP:Puerto` para acelerar el proceso).

## Fatal Error en Windows 7
- **Descripción del problema**
  - IW4x tiene problemas de compatibilidad con Windows 7, dado que ningún tester ni desarrollador utiliza este Sistema Operativo.
- **Soluciones**
  - Inicia IW4x como administrador.
  - Desactiva **DEP** ejecutando el [Editar-DEP.bat](../../IW4x/blob/master/Recursos/Editar-DEP.bat) como administrador y luego reinicia la PC.
  - Reinstala el DirectX yendo a la carpeta del Juego Base, y entra a las carpetas `Redist\DirectX` para luego iniciar el `DXSETUP.exe`.
    - Una vez finalizada la instalación, reinicia la PC.
      - Si no tenes la carpeta `Redist`, puedes descargarla desde [aquí](https://drive.google.com/file/d/1eEIEWSUQqDMOwOAKWEJ4VFbyK0cHiW9w/view) (o descargar el [DirectX End-User Runtimes (March 2009)](https://www.microsoft.com/en-us/download/details.aspx?id=19743)).
  - Dale un ojo a los Fatal Error de más abajo, por si alguno logra solucionar tu problema.
  - Actualiza a [Windows 10](https://www.microsoft.com/es-es/software-download/windows10).
    - Lo sé, esta solución parece un poco exagerada para arreglar un error del cliente, y (personalmente) me parece que va demasiado lejos. Sin embargo, se ha demostrado que IW4x muestra la menor cantidad de problemas y la mayor estabilidad en Windows 10.

## Fatal Error 0xC0000005
- **Descripción del problema**
  - Este es un problema raro que hace que el juego se detenga, parece estar relacionado con el **UPnP** de tu Router.
- **Soluciones**
  - Desactivar **UPnP** en tu Router (consulte la documentación de su ISP sobre cómo acceder al panel web de su Router).
  - Actualizar el Firmware de tu Router (el Firmware obsoleto puede ser la causa).
  - Simplemente reiniciar tu Router puede resolver el problema.
  - Como último recurso puedes desconectar tu internet hasta que IW4x se inicie en el menú principal.

## Fatal Error 0xC000007b
- **Descripción del problema**
  - Este error puede tener muchas causas, algunas de ellas incluyen Antivirus o que las DLLs están dañadas.
- **Soluciones**
  - Descargue y ejecute el siguiente programa (Instala / Repara): [All in One Runtimes](https://www.computerbase.de/downloads/systemtools/all-in-one-runtimes/)
    - Si descargaste algún DLL suelto de Google y lo pusiste en tu carpeta, entonces NECESITAS QUITARLO! Pueden causar este error y también se utilizan para difundir malware.
  - Desactiva tu Antivirus o añade a IW4x a la lista de excepciones.
  - Si tu Windows no está actualizado, asegúrate de actualizarlo.
  - Como último recurso, una instalación limpia de Windows puede ayudar.
    * Pero no olvides que necesitarás actualizar tu Windows con Windows Update, instalar las Librerías necesarias, etc.

## Pantalla en Negro / No responde al iniciar el juego
- **Descripción del problema**
  - Si tienes problemas de que la pantalla se queda en negro o que IW4x no responde al iniciarlo, prueba uno o más de los siguientes métodos:
- **Soluciones**
  - Si tienes una GPU de NVIDIA, desactiva el [In-Game Overlay](https://iw4x.org/images/nvidiaOverlay.jpg).
    - Tambíen desactiva cualquier otro Overlay, como el de Steam, Discord, FRAPS, etc.
  - Haz click derecho al `iw4x.exe` para seleccionar **Propiedades**, luego ve a **Compatibilidad** y pon el **Modo de compatibilidad** en **Windows 8**.
  - Inicia el juego en modo ventana editando tu `players\iw4x_config.cfg`, busca `seta r_fullscreen "1"` y ponglo en `"0"`.
  - Desactiva **DEP** ejecutando el [Editar-DEP.bat](../../IW4x/blob/master/Recursos/Editar-DEP.bat) como administrador.

## Out of memory error
- **Opción A**
  - Elimina la carpeta `players` (o el `iw4x_config.cfg`), y al momento de configurar los gráficos del juego: pon todo lo más bajo posible.
- **Opción B**
  - Abre un `cmd.exe` como administrador, escribe `bcdedit /set IncreaseUserVa 3072` y reinicia tu PC.
    - Si el problema persiste, puedes eliminar esta modificación escribiendo `bcdedit /deletevalue IncreaseUserVa`.
- **Opción C**
  - Asegurate de tener suficiente [Memoria Virtual](https://computerhoy.com/noticias/software/windows-10-aumentar-memoria-virtual-71977).
    - Investiga un poco más sobre esto, dado que no deberías meter mucha Memoria Virtual si tenes (por ejemplo) 32 GB de Memoria RAM.

## El juego se congeló y no puedo cerrarlo
- Puedes jugar en Modo Ventana, así podrás acceder al Administrador de Tareas para finalizar el `iw4x.exe`.
  - También puedes marcar la opción **Siempre visible** en las **Opciones** del administrador de tareas (así cuando lo abres con <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Esc</kbd> o <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Supr</kbd> estará por encima de todas las demás ventanas).
- Puedes usar programas como [SuperF4](https://stefansundin.github.io/superf4/), para forzar el cierre de IW4x al pulsar <kbd>Ctrl</kbd> + <kbd>Alt</kbd> +<kbd>F4</kbd>.

## Baja cantidad de servidores
- **Descripción del problema**
  - Se ven muy pocos servidores en comparación con otros jugadores. Este problema puede ocurrir debido a:
    - Un Router inadecuado.
    - Un Firewall demasiado restrictivo.
    - O simplemente filtros de servidor habilitados.
- **Soluciones**
  - Inicia IW4x, [abre la consola](../wiki/Preguntas-frecuentesc%C3%B3mo-puedo-abrir-y-usar-la-consola) y pon los comandos `net_serverQueryLimit` y `net_serverFrames` en `"1"`.
    - Espera 2 minutos, si las cosas mejoran: ve aumentando su valor hasta lograr una buena relación de tiempo / cantidad.
  - Como último recurso, puedes escribir estos comandos: `addnode 74.91.119.236`, `addnode emosewaj.eu` y `addnode waliant.pw`.

## No hay servidores
- **Descripción del problema**
  - No ves ningún servidor en la lista de servidores. De nuevo hay muchas razones para este problema, desde problemas relacionados con la red hasta tener un cliente obsoleto.
- **Soluciones**
  - Asegurate de usar la [última versión de IW4x](../wiki/Preguntas-frecuentes#donde-puedo-descargar-la-última-versión-de-iw4x).
  - Asegurate de que, en la lista de servidores, tengas esto:
    - Fuente: Internet
    - Modo de juego: Todos
    - Filtro de servidores: Click en Restablecer.
  - [Abre la consola](../wiki/Preguntas-frecuentes#cómo-puedo-abrir-y-usar-la-consola) y escribe `connect emosewaj.eu`.
    - Si te aparece **Server connection timed out**, significa que algo está bloqueando la conexion a IW4x. Revisa el Antivirus y el Firewall, tambíen puedes probar en reiniciar el Router.
  - Como última opción, puedes hacer las soluciones de [Baja cantidad de servidores](../wiki/Solución-de-problemas#baja-cantidad-de-servidores).

## Incrementando el nivel de seguridad
- **Descripción del problema**
  - Estás parado en dicha pantalla o el tiempo estimado no es exacto.
    - No es un problema, esto es parte del mecanismo de seguridad de IW4x que genera un Identificador único global (GUID).
  - El tiempo que toma terminar este proceso está determinado por el nivel de seguridad (más alto = más largo) y el hardware de su PC.
    - Los PC de gama baja tomarán más tiempo para completar este proceso.
      - Los incrementos en el nivel de seguridad son usualmente un evento de una sola vez, así que no te preocupes que esto no sucede cada vez que te unes a un servidor.
- **Soluciones**
  - Espera pacientemente, toma una taza de té mientras esperas.
    - Cancelar el mensaje sólo será una pérdida de tiempo, ten paciencia mientras se completa.

## XUID doesn't match the certificate
- **Descripción del problema**
  - Hay dos razones conocidas por las que se producirá este problema, pero se relaciona con el `guid.dat` (tu identificador único).
    - La primera son las múltiples instancias de IW4x en ejecución.
    - La segunda razón es que usaste el `guid.dat` de otra PC, resultando en que la Clave Privada no coincida con la Clave Pública.
- **Soluciones**
  - Cierra el juego y verifica que no haya ningún proceso `iw4x.exe` en el **Administrador de Tareas** (en caso de haber, finaliza el proceso), o simplemente reinicia la PC.
  - Lo mismo de arriba, pero ahora vas a la carpeta `players` y borras el `guid.dat`.

## Servidor desconectado
- **Descripción del problema**
  - Estás tratando de conectar a un servidor pero sos desconectado con este motivo.
- **Solución**
  - Asegúrate de que tu nombre no contenga caracteres especiales.
    - Tu nombre puede ser alfanumérico, con espacios, con color y con caracteres ASCII (si te llamas `^1Lös Vikt` no funcionará por tener `ö`).

## El servidor es sólo para jugadores con ping bajo
- **Descripción del problema**
  - Tratas de conectarte a un servidor pero te expulsa por este motivo, pese a que tu ping es inferior al límite establecido.
- **Solución**
  - Es un bug de IW4x, así que el servidor deberá establecer su `sv_maxPing` en `"0"`.

## Failed to download Mod List
- **Descripción del problema**
  - Este es un problema bastante común que se produce en los servidores con un mod cargado, generalmente después de un tiempo de funcionamiento.
    - Este problema está relacionado con el propio servidor.
- **Solución**
  - Contacte con el propietario del servidor e infórmele del problema.
    - Reiniciar el servidor sería una gran opción.

## Awaiting gamestate
- **Descripción del problema**
  - Estás cargando un mapa y se te queda en **Awaiting gamestate...**.
  - Esto puede ocurrir en una Partida Privada como en un Servidor Dedicado.
- **Soluciones**
  - Si te pasa en una Partida Privada, asegúrate de que tu nombre no contenga caracteres especiales.
    - Tu nombre puede ser alfanumérico, con espacios, con color y con caracteres ASCII (si te llamas `^1Lös Vikt` no funcionará por tener `ö`).
  - Si te pasa en un Servidor Dedicado, es problema de tu conexión. Intenta reiniciar la PC y el Router.
    - Puedes probar en la casa de un amigo o con otro Internet para determinar si es culpa del Internet de tu casa.

## Si se ejecuta un Mod, sea cual sea, tengo 10-40 FPS!
- [Abre la consola](../wiki/Preguntas-frecuentes#c%C3%B3mo-puedo-abrir-y-usar-la-consola) y escribe `cl_modVidRestart "0"`.

## Bajones de FPS, fotogramas entrecortados y ghosting
- **Descripción del problema**
  - Tenés bajones de FPS, ves entrecortes en la imagen y/o ghosting, pese a que tu PC cumple con los requisitos fácilmente.
  - Esto le sucede a unos pocos usuarios y generalmente está relacionado con algún otro software que se ejecuta en su sistema.
- **Soluciones**
  - Desactiva todos los Overlays que tengas.
    - Como el de Steam, Discord, ShadowPlay, MSI Afterburner, Gamer DVR, Fraps, etc.
  - Poner IW4x en Modo Ventana.
  - Reiniciar la PC.

## No aparece el Punto de Mira / Crosshair
- **Descripción del problema**
  - No estás jugando en Modo Extremo, y el Punto de Mira (Crosshair) no aparece.
  - Puede ser que lo hayas desactivado al editar algún comando, o que algún servidor tiene un Mod mal programado donde lo desactivó a la fuerza.
- **Soluciones**
  - **Opción A**
    - Inicia IW4x y espera a que estés en el **Menú Principal**.
    - [Abre la consola](../wiki/Preguntas-frecuentes#cómo-puedo-abrir-y-usar-la-consola) y escribe `ui_drawcrosshair "1"`.
  - **Opción B**
    - Con IW4x cerrado, ve a la carpeta `players`.
    - Abre `iw4x_config.cfg` con programas mejores que **Bloc de notas** o **WordPad** (como [Notepad++](https://notepad-plus-plus.org/)).
    - Busca `seta ui_drawcrosshair`, edita el valor dentro de las comillas (debes ponerlo en `"1"`) y luego guarda el archivo.

## No aparece el Radar / Minimapa
- **Descripción del problema**
  - No estás jugando en Modo Extremo, y el Radar (Minimapa) no aparece.
  - Puede ser que lo hayas desactivado al editar algún comando, o que algún servidor tiene un Mod mal programado donde lo desactivó a la fuerza.
- **Soluciones**
  - **Opción A**
    - Inicia IW4x y espera a que estés en el **Menú Principal**.
    - [Abre la consola](../wiki/Preguntas-frecuentes#cómo-puedo-abrir-y-usar-la-consola) y escribe `hud_enable "1"`.
  - **Opción B**
    - Con IW4x cerrado, ve a la carpeta `players`.
    - Abre `iw4x_config.cfg` con programas mejores que **Bloc de notas** o **WordPad** (como [Notepad++](https://notepad-plus-plus.org/)).
    - Busca `seta hud_enable`, edita el valor dentro de las comillas (debes ponerlo en `"1"`) y luego guarda el archivo.

## El menú no responde / pantalla negra con música al desconectarme
- **Descripción del problema**
  - El menú deja de funcionar como se esperaba, por ejemplo:
    - Ciertos submenús, como el de seleccionar un accesorio, dejan de funcionar. No permitiéndole hacer click dentro de ellos.
    - Otro problema es que al desconectarse de una partida puede encontrarse con una pantalla negra sin menú pero la música sigue sonando y puede ver el número de versión de IW4x (y puedes abrir/cerrar la consola).
  - Este es un problema que ocurre de forma aleatoria y rompe (total o parcialmente) los menús del juego.
- **Soluciones**
  - [Abre la consola](../wiki/Preguntas-frecuentes#cómo-puedo-abrir-y-usar-la-consola) y escribe `reloadmenus`.
  - Cierra y vuelve a abrir IW4x.

## Mi Mando no funciona en IW4x
- **Descripción del problema**
  - Tu Mando no hace nada en el menú ni tampoco en las partidas, debido a que CoD: MW 2 no tiene soporte nativo para mando (en PC).
- **Solución**
  - Siga la [guía de mando](https://iw4x.org/controllerGuide.html) para emular el soporte del mismo.

## No se desbloquean los Desafíos
- **Descripción del problema**
  - Este "problema" ocurre cuando dejas los desafíos con el estado de "nuevo" (o sea, no has visto el desafío todavía).
  - Esto significa que los desafíos no progresarán, e incluso esto es una característica del juego base y no un problema.
- **Soluciones**
  - Para empezar a progresar un desafío debes verlo una vez desde el menú de **CUARTEL**, para quitarle su estado de nuevo.
    - Tus desafíos deben desbloquearse ahora como de costumbre.

## Muchas horas jugadas en Steam
- **Descripción del problema**
  - Tu tiempo de juego en el CoD: MW 2 de Steam, aumenta si estás jugando por IW4x.
  - Este problema se debe a una actualización de la API de Steam que utiliza IW4x para permitir la integración del mismo, lo que hace que sea incompatible y que el tiempo de juego sea erróneo.
- **Soluciones**
  - Cierra Steam y luego inicia IW4x.
  - Iniciar IW4x usando `-nosteam` ([ejemplo](https://i.imgur.com/f7oLzNU.png)), así no tendrás que cerrar Steam antes de jugar.

## Conexión con el host perdida cuando veo una Demo
- **Descripción del problema**
  - Estás viendo una Demo, y cuando tu personaje va a usar su Laptop (alguna racha de bajas como el AC130) se te desconecta diciendo que se ha perdido la conexión con el host.
- **Soluciones**
  - Lamentablemente no hay solución a este problema, el código de las Demo en IW4 es algo experimental y no es compatible con las racha de bajas basadas en Laptops.
    - Puedes leer más sobre este problema en [Laptop based killstreaks crash theatre mode](https://github.com/IW4x/iw4x-client/issues/16).
  - La única "solución" es que no uses este tipo de racha de bajas.

## Servidor Party: Waiting for public key for minidump upload address.
- No es un error, y tu servidor debería de funcionar correctamente. :P 
