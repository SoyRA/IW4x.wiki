<blockquote>
<p>⚠️ Aviso<br>
Sólo puedes alojar hasta 15 servidores en la misma dirección IP, los servidores adicionales serán rechazados por el sistema de nodos descentralizado. Esto ha sido implementado como una medida de seguridad para prevenir la inundación (flood) de la lista de servidores.</p>
</blockquote>

## Tipos de Servidor
### Party
Es una Sala Dedicada que utiliza una lista de partidas para su configuración y llevará a los jugadores de vuelta a una sala después de cada mapa. La ventaja del Servidor Party es:
- Ajustar las clases y las rachas de bajas sin salir del servidor.
- Votar para saltar el siguiente mapa.
- La rotación del mapa es aleatoria.

Por eso, un servidor en Modo Party es ideal para los servidores públicos.

<blockquote>
<p>⚠️ Aviso<br>
Un servidor se inicia por defecto en Modo Party.<br>
Los servidores Party son muy defectuosos e inestables, se bloquean a menudo e incluso con scripts el servidor no puede reiniciarse correctamente. Se aconseja no utilizar servidores Party y quedarse con los servidores Match en su lugar!</p>
</blockquote>

### Match
Es un servidor dedicado normal, que utiliza una rotación de mapa, ideal para servidores privados.

## Requisitos
- **Lee antes de hacer, así no cometerás errores.**
- Conexión a Internet (no se requiere para una LAN física).
- Una copia del **[Call of Duty: Modern Warfare 2](../wiki/Preguntas-frecuentes#donde-puedo-descargar-cod-mw-2)**.
  - Los [DLCs](../wiki/Preguntas-frecuentes#donde-puedo-descargar-los-dlc) no son obligatorios, a menos que quieras jugar algo de un DLC.
- Permitir `iw4x.exe` en el **Firewall de Windows** (y en cualquier otro Firewall que tengas en uso).
- Abrir los puertos necesarios en tu Router.
  - Deberás buscar como hacerlo, algo como `Linksys E900 abrir puertos` en Google (donde `Linksys E900` sería el nombre de tu Router). Pero aquí una [posible guía](https://sjsolojuegos.tk/Forum/viewtopic.php?f=17&t=38) ([Otra Opción](https://www.pcworld.com/article/244314/how-to-forward-ports-on-your-router.html) - [Otra Opción](https://portforward.com/help/call-of-duty-modern-warfare-2/)).
- [Notepad++](https://sjsolojuegos.tk/Forum/viewtopic.php?f=16&t=25) para editar archivos de configuración (u otro programa que no sea Notepad / WordPad).
- Conocimientos básicos sobre su Sistema Operativo actual.
- Sentido común (en el caso de un servidor público).

### Aviso
- 🎥 He creado un **vídeo tutorial**, quizás te sea de gran ayuda: [Crea un Servidor Dedicado en IW4x - YouTube](https://www.youtube.com/watch?v=9bm1Db1v_Hs)
  - Solo para IW4x, con algunas cosas a tener en cuenta y esas cosas (bastante recomendado de ver).

## Instrucciones rápidas para alojar un servidor Party
- Copie su CoD: MW 2 a otra ubicación
- Extraiga los archivos de IW4x en su carpeta de CoD: MW 2
- Descargue el [📥 IW4x-Servidor-Dedicado-CFG.zip](../../IW4x/blob/master/Servidor/IW4x-Servidor-Dedicado-CFG.zip) y extraiga su contenido en la carpeta del servidor.
- Edite los archivos `Iniciar-Servidor-Dedicado-Party.bat`, `Servidor.cfg` y `Party.info` según sus necesidades.
- Ejecute el `Iniciar-Servidor-Dedicado-Party.bat` y listo!

## Instrucciones rápidas para alojar un servidor Match
- Copie su CoD: MW 2 a otra ubicación
- Extraiga los archivos de IW4x en su carpeta de CoD: MW 2
- Descargue el [📥 IW4x-Servidor-Dedicado-CFG.zip](../../IW4x/blob/master/Servidor/IW4x-Servidor-Dedicado-CFG.zip) y extraiga su contenido en la carpeta del servidor.
- Edite los archivos `Iniciar-Servidor-Dedicado-Match.bat` y `Servidor.cfg` según sus necesidades.
- Ejecute el `Iniciar-Servidor-Dedicado-Match.bat` y listo!