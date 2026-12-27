# Dependencias

*(English: [DEPENDENCIES.md](DEPENDENCIES.md))*

## El proyecto del juego

| | |
|---|---|
| Repositorio | [snesrev/smw](https://github.com/snesrev/smw) |
| Commit | **`eae20c6`** — contra el que se generó el parche |
| Licencia | MIT (`LICENSE.txt`; GitHub no la detecta por el nombre del archivo) |

## Tu propia ROM

| | |
|---|---|
| Archivo | `Super Mario World (USA).sfc` |
| Tamaño | 524 288 bytes |
| SHA-256 | `0838e531fe22c077528febe14cb3ff7c492f1f5fa8de354192bdff7137c27f5b` |

Aquí no se distribuye nada de la ROM. El hash es una huella, para que puedas saber si tu volcado es
el que se usó para construir y probar esto.

## Herramientas de compilación

| | Qué hace falta | Por qué |
|---|---|---|
| Visual Studio 2022 | Con la **carga de trabajo de C++ para UWP** y el conjunto de herramientas **v143**, que es el suyo | MSBuild compila, empaqueta *y* firma |
| SDL2 | **2.26.3, en código fuente**, en `third_party\SDL2\` (lo descarga [`INSTALL.es.md`](INSTALL.es.md) §2) | Los binarios de escritorio no pueden correr en una app empaquetada: sin vídeo de WinRT y con importaciones que no están |
| Python 3 | 3.8 o posterior | `tools/apply_uwp.py` y los guiones del propio proyecto. Solo biblioteca estándar: no hay que instalar nada |
| Git | Cualquiera | Con él se aplica el parche |
| Una Xbox Series X o Series S | En **modo desarrollador** y con un usuario conectado | Instalar un paquete sin nadie conectado parece un paquete roto |

## La consola

El `Microsoft.VCLibs.140.00` para x64 se instala junto al paquete como dependencia. MSBuild lo deja en la carpeta
`Dependencies\x64\`, al lado del `.msix`.
