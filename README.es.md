# Super Mario World en la Xbox — el port UWP

Cómo coger la decompilación [snesrev/smw](https://github.com/snesrev/smw) de *Super Mario World* (Super
Nintendo, 1990) y hacerla correr **en una Xbox Series X o Series S en modo desarrollador**, como un
paquete UWP que compilas y firmas tú.

*(English: [README.md](README.md))*

No es una teoría: el paquete construido con esta receta corre en una Xbox Series X desde el 2026-09-05, y en una Series S
desde diciembre de 2026. El que tienen hoy las dos es el 0.2.1.1 (2 590 394 bytes).

## En qué consola se probó

**En una Xbox Series X y en una Xbox Series S**, las dos en modo desarrollador.

- **Series X** — donde se construyó y se probó, y donde se juega desde el 2026-09-05.
- **Series S** — jugado con mando en diciembre de 2026, y **va bien**: es el mismo paquete, sin cambiar nada para esa
  consola. Allí no se ha medido nada. Los textos del juego estaban en español, que es algo que traen los datos del
  juego; el programa es este.

## Qué es este repositorio

**Una receta.** Nadie había publicado una versión UWP de este juego. Lo que hace falta es un parche
sobre 5 archivos de código —todo bajo `#ifdef SMW_UWP`, así que tu compilación de
escritorio no se toca— más seis archivos que el proyecto no tiene: el punto de entrada de WinRT,
los ayudantes de UWP, los recursos de SDL2 para WinRT y el proyecto de Visual Studio que compila y
empaqueta el objetivo UWP.

`python tools/apply_uwp.py <tu copia>` lo hace todo, comprueba antes de escribir y se niega a dejar una
copia a medias.

## Qué **no** es

Aquí **no hay ROM, ni datos del juego, ni ejecutable, ni paquete `.msix`, ni arte**. Esto no puede
dar un juego jugable por sí solo, y nada de lo que te puedas descargar aquí es un juego. Necesitas
tu propio volcado legal del cartucho. Ver [`NOTICE.es.md`](NOTICE.es.md).

Los mosaicos del paquete tampoco están: los de la consola de verdad se hicieron con el arte del
propio juego, que es de Nintendo. La receta hace siete de color liso para que compile, y
[`docs/ASSETS.es.md`](docs/ASSETS.es.md) explica cómo poner los tuyos.

El proyecto trae además *Super Mario Bros.* y *Lost Levels* (las versiones de All-Stars) si pones esas ROM; esta receta no cambia nada de eso.

## Qué hace falta antes

| | |
|---|---|
| El proyecto del juego | [snesrev/smw](https://github.com/snesrev/smw) en el commit **`eae20c6`**, que es contra el que se generó el parche |
| Tu propia ROM | `Super Mario World (USA).sfc`, 524 288 bytes, SHA-256 `0838e531fe22c077528febe14cb3ff7c492f1f5fa8de354192bdff7137c27f5b` |
| Visual Studio | 2022 con la **carga de trabajo de C++ para UWP**: MSBuild es quien compila, empaqueta y firma |
| SDL2 | **2.26.3, en código fuente**, dentro de la copia. Los binarios de escritorio no sirven: una app empaquetada necesita la parte de WinRT compilada dentro. Lo descarga [`docs/INSTALL.es.md`](docs/INSTALL.es.md) |
| Python 3 | Para `tools/apply_uwp.py` y para los guiones del propio proyecto. Solo biblioteca estándar |
| Una Xbox en modo desarrollador | Y un certificado para firmar, que creas tú ([`docs/INSTALL.es.md`](docs/INSTALL.es.md) apartado 3) |

## Cómo va

```powershell
# 1. parchear tu copia y poner en ella los archivos nuevos
python tools\apply_uwp.py C:\smw

# 2. SDL2 2.26.3, en código fuente, en C:\smw\third_party\SDL2
# 3. tu certificado, y tu nombre en C:\smw\Package.appxmanifest

# 4. compilar, empaquetar y firmar
msbuild src\smw_uwp.vcxproj /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143 `
  /p:AppxBundle=Never /p:UapAppxPackageBuildMode=SideloadOnly `
  /p:AppxPackageSigningEnabled=true /p:PackageCertificateThumbprint=<la huella de tu certificado>
```

Después se instala el paquete por el Device Portal de la consola y se sube un archivo al `LocalState` de la app:
`smw_assets.dat` (878 108 bytes), que el proyecto extrae de tu ROM. Todos los pasos, con su orden: **[`docs/INSTALL.es.md`](docs/INSTALL.es.md)**.

## Qué hubo que resolver

| | Síntoma | Arreglo |
|---|---|---|
| 1 | En UWP el proceso no arranca por `main()` | El punto de entrada de WinRT de SDL2 (`SDL_winrt_main_NonXAML.cpp`) más el arranque que trae el parche |
| 2 | El host de escritorio escribe junto al ejecutable, que una vez instalado es de solo lectura | La carpeta de datos pasa al `LocalState` de la app, que es el único sitio donde una app empaquetada puede escribir |
| 3 | El mezclador de volumen del sistema no compilaba | Es COM solo de escritorio. Se compila fuera bajo el define, y el port deja el volumen a la consola |
| 4 | No había mando | Se lee por `Windows.Gaming.Input` en `uwpfunc.cpp` |
| 5 | El SDL2 de escritorio no funciona dentro de un AppContainer | SDL2 2.26.3 se vendoriza y se compila para WinRT junto al proyecto |
| 6 | Un enlazado de UWP falla por símbolos del CRT duplicados o ausentes | `vccorlib.lib` y `msvcrt.lib` tienen que ir primero y estar en `IgnoreSpecificDefaultLibraries`; ese orden está en el `.vcxproj` |
| 7 | Salir a Home acaba con el juego: el modo desarrollador no lo suspende | Guarda su estado cada diez segundos y lo recupera al abrirlo otra vez |

El detalle está en **[`docs/HOW-IT-WORKS.es.md`](docs/HOW-IT-WORKS.es.md)**.

## Cómo se verificó

No leyéndolo. El 2026-12-26 se siguió entero [`docs/INSTALL.es.md`](docs/INSTALL.es.md) desde una carpeta vacía, con un
clon nuevo de `snesrev/smw` en `eae20c6` y el zip de SDL2 tal como está publicado:

| Qué se comprobó | Resultado |
|---|---|
| El parche aplica a una copia limpia | Sí, con `git apply --check` primero |
| El árbol que deja la receta, contra el árbol del que salió el paquete de las consolas | Los seis archivos copiados y 3 de los 5 parcheados son idénticos; `src/common_rtl.c` y `src/main.c` cambian en lo que arregla la 1.1.0 y en la redacción de un comentario |
| Compilar, empaquetar y firmar | Sí: 23 segundos desde cero, SDL2 incluido, y el paquete sale firmado |
| El paquete que sale | Instalado en una Series S, con sus datos subidos como dice el apartado 5: llega a la pantalla del título, a 60 FPS. Con este no se pasó de ahí; con el que se ha jugado es con el 0.2.1.1 |
| Volver de Home | En una Series X se cortó el juego durante la pantalla del título y se volvió a abrir: volvió a la misma escena y siguió |
| Una segunda pasada de `apply_uwp.py` | Dice que todo está en su sitio y no escribe nada |
| `--revert` | Lo deshace todo y deja la copia como estaba |

## Créditos y licencia

**Casi nada de lo que hace que esto funcione es nuestro.** Este repositorio es una receta que une el trabajo de otros; sin cualquiera de estas piezas no habría port.

| Qué hace | Quién lo hizo | Licencia |
|---|---|---|
| **[smw](https://github.com/snesrev/smw)** — decompila *Super Mario World* | **snesrev** | MIT |
| **[SDL](https://github.com/libsdl-org/SDL)** — ventana, mando y audio | **Sam Lantinga** and the SDL contributors | zlib |

**La receta de empaquetado, las herramientas y esta documentación** son de **Recompilaciones**.

Port y herramientas de **Recompilaciones**, bajo la [licencia MIT](LICENSE).

De trabajo ajeno, este repositorio lleva: `uwpfunc.cpp` y `uwpfunc.h`, del **port UWP de zelda3**
(MIT), y tres archivos de SDL2 (**zlib**). Los dos están acreditados en
[`NOTICE.es.md`](NOTICE.es.md), que además mide exactamente cuánto se cita del proyecto del juego:
123 líneas de contexto en el parche, y nada más.

*Super Mario World* es © Nintendo. Este proyecto no está afiliado con ellos, ni con Microsoft, ni con los
autores de la decompilación, y no distribuye nada que les pertenezca. Los titulares de derechos
pueden escribir a **jajdpmail@gmail.com**.
