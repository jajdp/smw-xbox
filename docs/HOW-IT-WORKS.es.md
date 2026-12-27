# Cómo funciona

*(English: [HOW-IT-WORKS.md](HOW-IT-WORKS.md))*

## Qué cambia una versión UWP y qué no

El juego en sí no se toca: la decompilación sigue haciendo lo que hace. Lo que añade esta receta actúa con `SMW_UWP`
definido, que es lo que hace `smw_uwp.vcxproj`, así que tu compilación de escritorio sigue haciendo lo que hacía. Un cambio
sí le llega: cuando el juego no puede abrir el archivo para guardar su estado, lo dice y sigue, en vez de cerrarse.

Lo que cambia es todo lo de alrededor, porque una app empaquetada en una consola vive con unas reglas que una compilación
de escritorio nunca se encuentra:

- **No arranca por `main()`.** El proceso empieza en `CoreApplication`. SDL2 trae el cascarón para
  eso (`SDL_winrt_main_NonXAML.cpp`), y el parche engancha ahí el arranque del juego.
- **No debe escribir junto a su ejecutable.** Todo lo que escribe el juego va al `LocalState` de la app, como cuenta el
  apartado siguiente. Por eso también hay que subir ahí los datos del juego a mano una vez
  ([`INSTALL.es.md`](INSTALL.es.md), apartado 5).
- **Partes del host de escritorio simplemente no existen.** El mezclador de volumen del sistema es
  COM solo de escritorio: se compila fuera y manda el volumen de la consola.
- **El mando viene de otro sitio.** Lo lee la parte de WinRT de SDL2, por `Windows.Gaming.Input`, y el juego sigue con las
  mismas llamadas a SDL. Pero el proyecto lo trae apagado si no lo enciende el `smw.ini`. En una consola no hay otra cosa
  con que jugar, así que el port lo enciende él; si el archivo está, manda lo que diga.

## Dónde va tu partida

En `LocalState\saves` hay tres cosas: `smw.srm`, la partida del cartucho, con la anterior a su lado como `smw.srm.bak`;
`save0.sav`, el estado del juego entero, que es lo que te trae de vuelta de Home; y `suspension.marca`, que dice qué
compilación escribió ese estado.

Hasta la 1.1.0, la primera estaba en el sitio equivocado. El proyecto abre `saves/smw.srm` desde la carpeta en la que corre,
y en una consola esa es la carpeta del paquete. Es una trampa que se esconde bien. La **primera** vez que se instala un
paquete por el Device Portal corre desde `DevelopmentFiles\WindowsApps`, donde se puede escribir, así que todo parece
funcionar. Una **actualización** corre desde `S:\Program Files\WindowsApps`, donde no: el juego ni encuentra la partida ni
escribe una nueva, y nada en la pantalla lo dice.

Si portas algo por tu cuenta, prueba a guardar **después de actualizar**, no solo recién instalado.

## Volver de Home

Una consola en modo desarrollador no suspende el juego cuando pulsas el botón Xbox: lo **termina**, y el aviso que da no
deja tiempo a guardar. El proyecto ya sabe guardar su estado entero y cargarlo al arrancar, así que lo que añade el parche
es guardarlo cada diez segundos, con el cuadro ya completo: bastante a menudo para perder poco y no tanto como para
castigar el disco.

Un estado solo le vale a la compilación que lo escribió. A su lado va una marca con la ruta del ejecutable, que en una
consola lleva la versión del paquete, y un estado con otra marca se descarta: después de actualizar, el juego empieza por
el principio, con la partida del propio cartucho intacta.

Aquí con eso no bastaba. La versión de escritorio corre a la vez el código original y el decompilado, y los compara; en la
consola solo corre el decompilado, que es lo que permite los 60 FPS, y dibuja en su propia copia de la imagen. El estado
guardaba la otra copia, que en ese modo no actualiza nadie, así que volvía con el fondo vacío y Mario hecho un bloque de
colores. `SaveSnesState` copia antes la que está en uso.

El estado se escribe en un archivo aparte y ocupa el sitio del anterior de un solo paso, así que un corte de luz a mitad
deja entero el anterior. Al arrancar se compara su tamaño con lo que dice su propia cabecera, y el que no cuadra se
descarta. Antes de eso, un estado cortado dejaba el juego parado en `fread failed` cada vez que se abría.

## SDL2 hay que compilarlo, no descargarlo

Este es el paso que pilla a todo el mundo. Los binarios de escritorio de SDL2 no se pueden usar
dentro de un AppContainer: importan bibliotecas que no están y les falta el backend de vídeo de
WinRT. Así que el 2.26.3 va **en código fuente** dentro de la copia y se compila con el proyecto. Su
archivo de proyecto pide las herramientas de Visual Studio 2019, y `/p:PlatformToolset=v143` en la
orden hace que use las de 2022 sin tocarlo.

De SDL2 no se redistribuye nada en este repositorio salvo su propio punto de entrada de WinRT y dos
archivos de recursos, sin modificar y bajo su licencia zlib (ver [`../NOTICE.es.md`](../NOTICE.es.md)).

## El orden de enlazado que no es opcional

Un enlazado de WinRT necesita `vccorlib.lib` y `msvcrt.lib` **primero**, y los dos en
`IgnoreSpecificDefaultLibraries`. Si se equivoca, los errores hablan de símbolos del CRT duplicados
o ausentes, que suena a cadena de compilación corrupta. Ese orden va dentro de `smw_uwp.vcxproj`, que es
también por lo que esta receta publica un archivo de proyecto en vez de una lista de opciones que
marcar a mano.

## Cómo se verificó esto

No leyéndolo. El 2026-12-26 se siguió entero [`INSTALL.es.md`](INSTALL.es.md) desde una carpeta vacía, con sus propias
órdenes, un clon nuevo de `snesrev/smw` en `eae20c6` y el zip de SDL2 tal como está publicado. En las consolas se manejó
todo desde un ordenador, por el Device Portal:

| Qué se comprobó | Resultado |
|---|---|
| El parche, en una copia limpia | Aplica con el `core.autocrlf` de Git en `true`, en `false` y en `input`. Una segunda pasada no encuentra nada que hacer, y `--revert` deja limpio el `git status` |
| El árbol que deja la receta, contra el árbol del que salió el paquete de las consolas | El mismo, salvo la redacción de dos comentarios y la línea que enciende el mando sin `smw.ini`: esas consolas tienen el archivo |
| Compilar, empaquetar y firmar | Sí: alrededor de medio minuto, SDL2 incluido, y el paquete sale firmado |
| El paquete que sale | En una Series S, con sus dos archivos subidos como dice el apartado 5: hasta el mapa del primer mundo, a 60 FPS. En una Series X, lo mismo sin `smw.ini` |
| Actualizarlo desde la 1.1.0, como en el apartado 6 | El árbol queda igual que uno nuevo. En una Series X, sin mover la partida los tres huecos salen vacíos; una vez movida vuelven, y siguen ahí después de actualizar otra vez |
| El juego escribiendo su partida | Borrando uno de los tres huecos desde su propio menú, en una Series X: la 1.1.0 escribe en la carpeta del paquete, y esta versión en `LocalState` |
| Volver de Home | Cortado en el mapa y abierto otra vez, en las dos consolas: vuelve al mismo sitio. Con el paquete que tienen esas consolas, el 0.2.3.1, también dentro de un nivel en las dos, y con otra app delante durante doce segundos en la Series X |
| Un estado cortado por la mitad | Se descarta, y el juego empieza por el principio |
| El mando sin `smw.ini` | Preguntado al propio `config.c` del proyecto, compilado en un ordenador: la 1.1.0 lo deja apagado y esta versión encendido, y un `smw.ini` que lo apague lo sigue apagando |
| Con mando, después | El paquete que tienen esas consolas, el 0.2.3.1, con su `smw.ini`, en una Series S: guardar, salir a Home y volver al mismo sitio, con su sonido. La segunda fila dice en qué se distingue del de la receta |
| **Sin probar** con esta versión | Un mando en una Series X, y un mando sin `smw.ini` en cualquiera de las dos |

## Sobre el idioma

Los comentarios que añade esta receta al código están en español. Esta documentación está en inglés y en español.
