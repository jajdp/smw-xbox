# How it works

*(Español: [HOW-IT-WORKS.es.md](HOW-IT-WORKS.es.md))*

## What a UWP build changes, and what it does not

The game itself is untouched: the decompilation keeps doing what it does. What this recipe adds takes effect with
`SMW_UWP` defined, which is what `smw_uwp.vcxproj` does, so your desktop build keeps doing what it did. One change does
reach it: when the game cannot open the file to save its state, it says so and goes on, instead of closing.

What changes is everything around the game, because a packaged app on a console lives under rules a desktop build never
meets:

- **It does not start at `main()`.** The process begins at `CoreApplication`. SDL2 ships the shell
  for that (`SDL_winrt_main_NonXAML.cpp`), and the patch wires the game's startup into it.
- **It must not write next to its executable.** Everything the game writes goes to the app's `LocalState` instead, as the
  next section tells. That is also why the game data has to be uploaded there by hand once
  ([`INSTALL.md`](INSTALL.md), section 5).
- **Parts of the desktop host simply do not exist.** The system volume mixer is desktop-only COM:
  it is compiled out, and the console's own volume takes over.
- **The controller comes from somewhere else.** SDL2's WinRT part reads it through `Windows.Gaming.Input`, and the game
  goes on with the same SDL calls. The project, though, has it off unless `smw.ini` turns it on. On a console there is
  nothing else to play with, so the port turns it on by itself; if the file is there, it has the last word.

## Where your save goes

In `LocalState\saves` there are three things: `smw.srm`, the cartridge's save, with the previous one next to it as
`smw.srm.bak`; `save0.sav`, the state of the whole game, which is what brings you back from Home; and `suspension.marca`,
which says which build wrote that state.

Until 1.1.0 the first of them was in the wrong place. The project opens `saves/smw.srm` relative to the folder it runs
from, and on a console that is the folder of the package. It is a trap that hides well. The **first** time a package is
installed through the Device Portal it runs from `DevelopmentFiles\WindowsApps`, which can be written, so everything seems
to work. An **update** runs from `S:\Program Files\WindowsApps`, which cannot: the game neither finds the save nor writes a
new one, and nothing on the screen says so.

If you port something yourself, try saving **after an update**, not only after installing it.

## Coming back from Home

A console in Developer Mode does not suspend a game when you press the Xbox button: it **ends** it, and the warning it
gives leaves no time to save. The project can already save its whole state and load it at start-up, so what the patch
adds is saving it every ten seconds, once a frame is complete: often enough to lose little, seldom enough not to
hammer the disk.

A state is only good for the build that wrote it. Next to it goes a mark with the path of the executable, which on a
console carries the version of the package, and a state with another mark is discarded: after an update the game starts
from the beginning, with the cartridge's own save intact.

That alone was not enough here. The desktop build runs the original code and the decompiled one side by side and
compares them; on the console only the decompiled one runs, which is what makes 60 FPS possible, and it draws on its
own copy of the picture. The state was saving the other copy, which nobody updates in that mode, so it came back with an
empty background and Mario as a block of colours. `SaveSnesState` copies the one in use first.

The state is written to a file apart, and takes the place of the previous one in a single step, so a power cut halfway
leaves the previous one whole. At start-up its size is checked against what its own header says, and one that does not add
up is discarded. Before that, a state cut short left the game stopped at `fread failed` every time it was opened.

## SDL2 has to be built, not downloaded

This is the step that catches people. SDL2's desktop binaries are not usable inside an
AppContainer: they import libraries that are not there and they lack the WinRT video backend. So
2.26.3 goes **as source** into the checkout and is compiled with the project. Its own project file asks
for the tools of Visual Studio 2019, and `/p:PlatformToolset=v143` on the command line makes it use
those of 2022 without touching it.

Nothing of SDL2 is redistributed in this repository except its own WinRT entry point and two
resource files, unmodified and under its zlib license (see [`../NOTICE.md`](../NOTICE.md)).

## The link order that is not optional

A WinRT link needs `vccorlib.lib` and `msvcrt.lib` **first**, and both listed in
`IgnoreSpecificDefaultLibraries`. Get it wrong and the errors are about duplicate or missing CRT
symbols, which read like a corrupted toolchain. That ordering is baked into `smw_uwp.vcxproj`, which is
also why this recipe ships a project file rather than a list of settings to click through.

## How this was verified

Not by reading it. On 2026-12-26 the whole of [`INSTALL.md`](INSTALL.md) was followed from an empty folder, with its own
commands, a fresh clone of `snesrev/smw` at `eae20c6` and the SDL2 zip as published. On the consoles, everything was driven
from a computer, through the Device Portal:

| What was checked | Result |
|---|---|
| The patch, on a clean checkout | It applies with Git's `core.autocrlf` set to `true`, `false` and `input`. A second run finds nothing to do, and `--revert` leaves `git status` clean |
| The tree the recipe leaves, against the one the package on the consoles was built from | The same, but for the wording of two comments and the line that turns the controller on without a `smw.ini`: those consoles have the file |
| Build, package and sign | Yes: about half a minute, SDL2 included, and the package comes out signed |
| The package that comes out | On a Series S, with its two files uploaded as in section 5: up to the map of the first world, at 60 FPS. On a Series X, the same without `smw.ini` |
| Updating it from 1.1.0, as in section 6 | The tree ends up the same as a new one. On a Series X, without moving the save the three files show as empty; once moved they are back, and still there after updating once more |
| The game writing its save | Erasing one of the three files from its own menu, on a Series X: 1.1.0 writes in the folder of the package, this version in `LocalState` |
| Coming back from Home | Cut off on the map and opened again, on both consoles: back to the same place. With the package those consoles have, 0.2.3.1, also inside a level on both, and with another app in front for twelve seconds on the Series X |
| A state cut in half | It is discarded, and the game starts from the beginning |
| The controller without `smw.ini` | Asked to the project's own `config.c`, compiled on a computer: 1.1.0 leaves it off and this version on, and a `smw.ini` that turns it off still does |
| With a controller, afterwards | The package those consoles have, 0.2.3.1, with its `smw.ini`, on a Series S: saving, going out to Home and coming back to the same place, with its sound. The second row says how it differs from the recipe's |
| **Not tried** with this version | A controller on a Series X, and a controller without `smw.ini` on either |

## A note on language

The comments this recipe adds to the code are in Spanish. This documentation is in English and Spanish.
