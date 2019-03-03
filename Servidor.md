Configuración rápida y avanzada para servidores de IW4x.

<blockquote>
<p>⚠️ Aviso<br>
Sólo puedes alojar hasta 15 servidores en la misma dirección IP, los servidores adicionales serán rechazados por el sistema de nodos descentralizado. Esto ha sido implementado como una medida de seguridad para prevenir la inundación (flood) de la lista de servidores.</p>
</blockquote>

## Tipos de Servidor
### Party
Una Party es una Lobby Dedicada, que utiliza una lista de reproducción para su configuración y llevará a los jugadores de vuelta a una lobby después de cada mapa. La ventaja del sistema de Party es:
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
Una Match es un servidor dedicado normal, que utiliza una rotación de mapa, ideal para servidores privados.

## Requisitos
Debe cumplir los siguientes requisitos para poder alojar un servidor en IW4x:
- Una conexión a Internet
- Una instalación limpia de [Call of Duty: Modern Warfare 2](https://store.steampowered.com/app/10180/)
- [Notepad++](https://notepad-plus-plus.org/) para editar archivos de configuración (u otro programa que no sea Notepad / WordPad)
- [7-ZIP](https://www.7-zip.org/) para extraer los archivos del cliente (u otro programa)
- Conocimientos básicos sobre su Sistema Operativo actual
- Sentido común (en el caso de un servidor público)

## Instrucciones rápidas para alojar un servidor Party
- Copie su CoD: MW 2 a otra ubicación
- Extraiga los archivos de IW4x en su carpeta de CoD: MW 2
- Descargue el [📥 Party.info](https://github.com/SoyRA/IW4x/blob/master/Servidor/iw4x/Party.info) y colóquelo en la carpeta **iw4x**, edítelo según sus necesidades.
- Descargue el [📥 Servidor.cfg](https://github.com/SoyRA/IW4x/blob/master/Servidor/main/Servidor.cfg) y colóquelo en la carpeta **players**, edítelo según sus necesidades.
- Descargue el [📥 IW4x-Server-Launcher.bat](https://github.com/SoyRA/IW4x/blob/master/Servidor/IW4x-Server-Launcher.bat) y colóquelo en la carpeta principal del CoD: MW 2, edítelo según sus necesidades.
- Abra los Puertos TCP y UDP que usted ponga con el comando `net_port` (por ejemplo: `+set net_port "28961"`)
- Ejecute el **IW4x-Server-Launcher.bat** y listo!

## Instrucciones rápidas para alojar un servidor Match
- Copie su CoD: MW 2 a otra ubicación
- Extraiga los archivos de IW4x en su carpeta de CoD: MW 2
- Descargue el [📥 Servidor.cfg](https://github.com/SoyRA/IW4x/blob/master/Servidor/main/Servidor.cfg) y colóquelo en la carpeta **players**, edítelo según sus necesidades.
- Descargue el [📥 IW4x-Server-Launcher.bat](https://github.com/SoyRA/IW4x/blob/master/Servidor/IW4x-Server-Launcher.bat) y colóquelo en la carpeta principal del CoD: MW 2, edítelo según sus necesidades.
- Abra los Puertos TCP y UDP que usted ponga con el comando `net_port` (por ejemplo: `+set net_port "28961"`)
- Ejecute el **IW4x-Server-Launcher.bat** y listo!