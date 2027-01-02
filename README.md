# Super Mario World on Xbox — the UWP port

How to take the [snesrev/smw](https://github.com/snesrev/smw) decompilation of *Super Mario World* (Super
Nintendo, 1990) and run it **on an Xbox Series X or Series S in Developer Mode**, as a UWP package
you build and sign yourself.

*(Español: [README.es.md](README.es.md))* · **[Something fails?](#something-fails)**

It is not a theory: the package built with this recipe has been running on an Xbox Series X since 2026-09-05, and on a
Series S since December 2026. The one on both today is 0.2.3.1 (2,590,750 bytes).

## Which console this was tested on

**An Xbox Series X and an Xbox Series S**, both in Developer Mode.

- **Series X** — where it was built and tested, and where it has been played since 2026-09-05.
- **Series S** — played with a controller in December 2026, and **it runs well**: the same package, with nothing
  changed for that console. The game's text was in Spanish there, which is something the game data brings; the program
  is this one.

On the Series S, what has been played is the current package, 0.2.3.1, with its `smw.ini`: saving, going out to Home and
coming back to the same place, with its sound. On the Series X, what has been played with a controller is the version
before, 0.2.1.1; the current one has only been driven there from a computer, through the Device Portal. It runs at 60
FPS by the counter the game itself draws, and that is the only thing measured.

## What this repository is

**A recipe.** Nobody had published a UWP build of this game. What it takes is a patch over
5 source files — it takes effect with `SMW_UWP` defined, so your desktop build keeps
doing what it did — plus six files the project does not have: the WinRT entry point, the UWP helpers, the
SDL2 WinRT resources, and the Visual Studio project that builds and packages the UWP target.

`python tools/apply_uwp.py <your checkout>` does it all, checks before it writes, and refuses to leave
a checkout half-applied.

## What this repository is **not**

It contains **no ROM, no game assets, no built executable, no `.msix` package and no artwork**. It
cannot produce a playable game on its own, and nothing you can download here is a game. You need
your own legally dumped copy of the cartridge. See [`NOTICE.md`](NOTICE.md).

The package tiles are not here either: the ones on the real console were made from the game's own
art, which is Nintendo's. The recipe makes seven plain-colour ones so that it builds, and
[`docs/ASSETS.md`](docs/ASSETS.md) says how to put your own.

The project also carries *Super Mario Bros.* and *Lost Levels* (the All-Stars versions) if you supply those ROMs; this recipe does not change anything about that.

## What you need first

| | |
|---|---|
| The game project | [snesrev/smw](https://github.com/snesrev/smw) at commit **`eae20c6`**, which is what the patch is generated against |
| Your own ROM | `Super Mario World (USA).sfc`, 524,288 bytes, SHA-256 `0838e531fe22c077528febe14cb3ff7c492f1f5fa8de354192bdff7137c27f5b` |
| Visual Studio | 2022 with the **C++ UWP workload**: MSBuild is what builds, packages and signs |
| SDL2 | **2.26.3, as source**, inside the checkout. The desktop binaries will not do: a packaged app needs the WinRT part compiled in. [`docs/INSTALL.md`](docs/INSTALL.md) downloads it |
| Python 3 | For `tools/apply_uwp.py` and for the project's own scripts. Standard library only |
| An Xbox in Developer Mode | And a certificate to sign with, which you create yourself ([`docs/INSTALL.md`](docs/INSTALL.md) section 3) |

## How it goes

```powershell
# 1. patch your checkout, and put the new files in it
python tools\apply_uwp.py C:\smw

# 2. SDL2 2.26.3, as source, in C:\smw\third_party\SDL2
# 3. your certificate, and your name in C:\smw\Package.appxmanifest

# 4. build, package and sign
msbuild src\smw_uwp.vcxproj /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143 `
  /p:AppxBundle=Never /p:UapAppxPackageBuildMode=SideloadOnly `
  /p:AppxPackageSigningEnabled=true /p:PackageCertificateThumbprint=<your certificate's thumbprint>
```

Then the package is installed through the console's Device Portal, and two files go to the app's `LocalState`:
`smw_assets.dat` (878,108 bytes), which the project extracts from your ROM, and `smw.ini`, its settings. Every step,
with its command: **[`docs/INSTALL.md`](docs/INSTALL.md)** ([en español](docs/INSTALL.es.md)).

**If you already have it installed**, [section 6](docs/INSTALL.md#6-updating-it-later) updates it. Coming from 1.1.0 or
earlier, it also tells you how to keep your save.

## What it had to solve

| | Symptom | Fix |
|---|---|---|
| 1 | In UWP the process does not start at `main()` | SDL2's own WinRT entry point (`SDL_winrt_main_NonXAML.cpp`) plus the startup path in the patch |
| 2 | The desktop host writes next to the executable, and on a console a package cannot rely on that | Everything the game writes goes to the app's `LocalState`, the cartridge's save included |
| 3 | The system volume mixer would not compile | It is desktop-only COM. Compiled out behind the define, and the port leaves volume to the console |
| 4 | The controller did nothing | SDL2's WinRT part reads it, through `Windows.Gaming.Input`. The project has it off unless `smw.ini` turns it on, so the port turns it on by itself |
| 5 | The desktop SDL2 does not work in an AppContainer | SDL2 2.26.3 is vendored and compiled for WinRT with the project |
| 6 | A UWP link fails with duplicate or missing CRT symbols | `vccorlib.lib` and `msvcrt.lib` have to come first and be listed in `IgnoreSpecificDefaultLibraries`; that ordering is in the `.vcxproj` |
| 7 | Going Home ends the game: Developer Mode does not suspend it | It saves its state every ten seconds and picks it up when you open it again |

The detail is in **[`docs/HOW-IT-WORKS.md`](docs/HOW-IT-WORKS.md)**.

## How it was verified

Not by reading it. On 2026-12-26 the whole of [`docs/INSTALL.md`](docs/INSTALL.md) was followed from an empty folder, with
its own commands, a fresh clone of `snesrev/smw` at `eae20c6` and the SDL2 zip as published. The packages that came out were
installed on the two consoles and driven from a computer:

| What was checked | Result |
|---|---|
| From nothing to a signed package | Yes. The build takes about half a minute, SDL2 included |
| Installing it, with its two files | Up to the map of the first world, at 60 FPS, on a Series S |
| Updating it from 1.1.0 | With the save moved as section 6 says, it is back, the game writes to it, and it is still there after updating once more, on a Series X |
| Coming back from Home | Cut off on the map and opened again, on both consoles: back to the same place |
| With a controller, afterwards | The package those consoles have, 0.2.3.1, on a Series S: saving, going out to Home and coming back to the same place, with its sound |
| **Not tried** with this version | A controller on a Series X, and a controller without `smw.ini` |

The whole list is in [`docs/HOW-IT-WORKS.md`](docs/HOW-IT-WORKS.md#how-this-was-verified).

## Something fails?

**[Tell us here](https://github.com/jajdp/smw-xbox/issues/new/choose)**, whether it is the game or a step of the guide. The form asks for
your version, where you play, how to repeat it and **one proof: a picture or a video**. Without it we can only guess.

- **A picture or a video**: this game leaves no log on the console, so that is what helps. One from your phone is fine. The portal takes
  pictures too, in **Media capture** → **Capture Screenshot**.
- **Your save**, if you can, inside a `.zip`: the files in `LocalState\saves`. It spares us playing up to that point.

If it works well for you, there is a form to say so too: it is what we know least about.

## Credits and license

**Almost none of what makes this work is ours.** This repository is a recipe that glues together other people's work; without any one of these pieces there would be no port at all.

| What it does | Who made it | License |
|---|---|---|
| **[smw](https://github.com/snesrev/smw)** — decompiles *Super Mario World* | **snesrev** | MIT |
| **[SDL](https://github.com/libsdl-org/SDL)** — window, input and audio | **Sam Lantinga** and the SDL contributors | zlib |

**The packaging recipe, the tooling and this documentation** are by **Recompilaciones**.

Port and tooling by **Recompilaciones**, under the [MIT License](LICENSE).

Of other people's work this repository carries: `uwpfunc.cpp` and `uwpfunc.h`, from the **zelda3
UWP port** (MIT), and three SDL2 files (**zlib**). Both are credited in
[`NOTICE.md`](NOTICE.md), which also measures exactly how much is quoted from the game project
itself: 146 context lines in the patch, and nothing else.

*Super Mario World* is © Nintendo. This project is not affiliated with them, with Microsoft, or with the
authors of the decompilation, and it distributes nothing that belongs to them. Rights holders can
write to **jajdpmail@gmail.com**.
