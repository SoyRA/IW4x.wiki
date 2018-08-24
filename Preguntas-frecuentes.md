## ¿Cómo puedo desbloquear todo en IW4x?
- Tienes dos opciones para desbloquear todo en IW4x:
1. Iniciar IW4x, en el Menú Principal abrir la **Consola** (pulsando la **Tecla º** que se encuentra abajo del ESC, a la izquierda del 1 y arriba del TAB) y escribir **/unlockstats**, pulsar Intro y listo.
2. Iniciar IW4x, en el Menú Principal ir a **Cuartel** (**Barracks**) y hacer click en **Unlock Stats**.

## ¿Puedo escribir en mi Titulo?
- Si, para eso debes abrir la **Consola** (pulsando la **Tecla º** que se encuentra abajo del ESC, a la izquierda del 1 y arriba del TAB) y escribir **/customtitlte "XXX"**, pulsar Intro y listo (obviamente, reemplaza **XXX** con lo que quieras).

## ¿Por qué veo menos servidores que otros en IW4X?
Al jugar en IW4x usted puede notar que la lista de servidores ocasionalmente muestra menos servidores o diferentes cantidades de servidores para sus amigos.


Esto se debe a la descentralización de IW4x. En circunstancias normales recibiría una lista de servidores de uno o varios servidores maestros, así:

![IMG-01](https://camo.githubusercontent.com/ad0c1181355d30acf6586be225b6d1e1c69ef10a/68747470733a2f2f692e696d6775722e636f6d2f70735a5a6362622e706e67)

Sin embargo, IW4x utiliza un sistema descentralizado en el que los servidores informan directamente al cliente de su presencia y envían su información, de esta forma:

![IMG-02](https://camo.githubusercontent.com/0604e22667791a839c9cff69e69a3a0bd96a3032/68747470733a2f2f692e696d6775722e636f6d2f454930394565772e706e67)

Por lo tanto, en lugar de tener una conexión entrante que entrega una lista de servidores, tiene múltiples conexiones entrantes, potencialmente cientos de conexiones entrantes simultáneas que envían información a su cliente.

### Entonces, ¿por qué esto causa problemas?
Ver pocos servidores es casi siempre un problema de su Router; los Routers antiguos de gama baja pueden no ser capaces de manejar la cantidad de conexiones entrantes a la vez, algunos incluso pueden colapsar debido a eso; los Router más nuevos y de gama alta pueden ver la cantidad de conexiones entrantes como un intento de DDoS, y por lo tanto bloquearlos.

Esto hará que los servidores no aparezcan. Los desarrolladores de IW4x intentaron solucionar este problema (con el [Hotfix #1](https://github.com/SoyRA/IW4x/wiki/IW4x's-Changelog#version-054-21-g9c1ad433-hotfix-1---link)) ralentizando las peticiones, extendiéndolas a lo largo de un periodo de tiempo más largo, aquí es donde entran los comandos `net_serverQueryLimit` y `net_serverFrames`.


`net_serverQueryLimit` define cuántos servidores se consultan por marco de consulta. Un número mayor significa que más servidores le envían su información simultáneamente. Un valor de 10 significará que diez servidores le están enviando su información por marco de consulta.

`net_serverFrames` define la cantidad de marcos de consulta por segundo. Un valor de 1 significa que sólo hay un cuadro de consulta por segundo en tiempo real.


Juntos, estos dos comandos forman una fórmula que puede utilizar para calcular la cantidad de servidores que se consultan por segundo:

```
(Valor de net_serverQueryLimit) * (Valor de net_serverFrames) / 1 segundo
```

Los valores por defecto para estos comandos son de 10 cada uno. Esto significa que hay `10 * 10 / 1 segundo = 100 servidores / segundo` solicitados.

Valores de 3 en cada uno significará que hay `3 * 3 / 1 segundo = 9 servidores / segundo` solicitados, disminuyendo significativamente la cantidad de conexiones entrantes y ayudando con la lista de servidores.

### Muy bonito todo...¿y qué opciones tengo al respecto?
- Abrir el juego y poner en la consola **/addnode waliant.pw**, luego abrir la lista de servidores y probar (recuerda de usar la **Fuente** / **Source** en **Internet** y reiniciar todos los **Filtros** / **Filters** en la lista de servidores).
- Usar el **[Hotfix #1](https://github.com/SoyRA/IW4x/wiki/IW4x's-Changelog#version-054-21-g9c1ad433-hotfix-1---link)** que te permite modificar la cantidad de IPs/Seg que dará la lista de servidores usando los comandos **net_serverFrames** y **net_serverQueryLimit**
- Mover el archivo **[favourites.json](https://cdn.discordapp.com/attachments/275267435945263104/469702582563110923/favourites.json)** y **[nodes.dat](https://cdn.discordapp.com/attachments/219514629703860235/349133675557945358/nodes.dat)** a la carpeta **players**. Y tiene dos opciones: Probar buscando por INTERNET, o probar buscando por FAVORITOS.

Si sigues teniendo problemas, en [esta pregunta](https://github.com/SoyRA/IW4x/wiki/Preguntas-frecuentes#por-qu%C3%A9-veo-menos-servidores-que-otros-en-iw4x) se aclara que puede ser porque tu Router es malo para aguantar muchas IPs/Seg o porque tienes alguna opción de seguridad (como Anti-DoS / DDoS) que interfiere (también se dice que algunos miembros lo solucionaron porque tenían una opción para "Permitir paquetes dañados" o algo así).

## ¿Por qué no puedo grabar usando OBS, FRAPS, Dxtory, etc?
- Esto es debido al "Anti-Cheat" que tiene IW4x, algunos de los programas mencionados pueden SOLAMENTE sacar capturas pero no grabar (o incluso, ninguna de las dos). La única solución es poner el juego en **Modo Ventana** y que tu programa capture LA VENTANA DEL JUEGO.