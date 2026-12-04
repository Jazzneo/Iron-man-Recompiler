# Iron Man Recompiler

<a href="https://recomplauncher.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>

Turn **your own** Xbox 360 disc of *Iron Man* into a native Linux game — no
emulator, no interpreter. This kit drives the
[ReXGlue](https://github.com/rexglue/rexglue-sdk) recompiler: it extracts your
ISO, translates `Default.xex` into C++, builds it against the bundled SDK and
hands you an executable plus a `Play.sh`.

The kit contains **no game data and no saves**. The ISO is the only input, and
the build writes its output to a folder outside the kit. Under RecompLauncher
the kit is the game's own folder and the build goes to `IronMan-Native/` inside
it, which the launcher keeps with the game.

**[Download the kit](https://github.com/Jazzneo/Iron-man-Recompiler/releases/latest)** —
the Linux x64 zip (`IronMan-Recompiler-v1.1.0-Linux-x64.zip` from `V1.1.0` on;
`IronMan-Recompiler.zip` in `V1.0.0`). The release also carries the archive's
`.sha256` file, and `SHA256SUMS.txt` holds the same hash in this repository.
Verify it, unpack it, then run `./Start-GUI.sh`. The same zip also installs
from [RecompLauncher](https://recomplauncher.com), which runs the build itself
and keeps saves and settings in its own data folder.

## What's in the zip

```
Start-GUI.sh            launcher for the Tk GUI
recompiler.py           entry point (GUI, --cli, --check, --prepare)
recompiler_core.py      the build pipeline
recompiler_gui.py       Tkinter front end
recomplauncher.json     RecompLauncher manifest
project/                native port sources + release manifest
config/                 default game settings
tools/                  XDVDFS extractor, environment helper, pack-release.sh
sdk/                    vendored ReXGlue SDK source
README.md               full instructions
```

The `V1.0.0` archive unpacks these into an `IronMan-Recompiler/` folder. From
the next release they sit at the top of the archive, which is where
RecompLauncher reads `recomplauncher.json`.

| Piece | What it does |
| --- | --- |
| GUI | Pick the ISO and output folder, watch the log, cancel cleanly |
| CLI | `python3 recompiler.py --cli --iso ... --output ... --jobs N` |
| `--check` | Validates the toolchain and the ISO without building |
| `--prepare` | RecompLauncher's setup step: headless, `progress` lines, rebuilds from the kept data |
| `--play` | RecompLauncher's start: hands over to the built game's `Play.sh` |
| Extractor | Reads the XDVDFS volume straight from the ISO |
| SDK build | Compiles ReXGlue and its CLI (`rexgluerd`) |
| Codegen + link | Recompiles the game to C++ and builds the native binary |

## Requirements

- Linux x86_64.
- Python 3.9+ with tkinter (`python3-tk` on Debian/Ubuntu, `python3-tkinter` on
  Fedora).
- `clang`, `clang++`, `cmake` 3.25 or newer, and `ninja` on `PATH`.
- X11 or Wayland, the ALSA/PulseAudio development libraries, and a working
  Vulkan driver for playing.
- About 25 GB of free disk space: the extracted game is ~7 GB and the build
  uses a few more.
- Your own Xbox 360 ISO of the USA/Europe release
  `Iron Man (USA, Europe) (En,Fr,De,Es,It).iso`.

The pipeline pins the SHA-256 of the extracted `Default.xex` and refuses any
other build, because the hooks and the setjmp/longjmp addresses in the manifest
are release-specific. Tested XEX:
`3e857d04568efd02c4f7b1ca4ab42892932fed0c7eeacdd1c4bd59606af1aaf6`.

## Quick start

1. Unzip the release (`V1.0.0` has an `IronMan-Recompiler/` folder; later
   archives put the files at the top) and enter that folder.
2. `./Start-GUI.sh`
3. Pick the Xbox 360 ISO.
4. Pick an output folder **outside this kit** (default `~/IronMan-Native`).
5. Press **Recompile**.

The first build compiles the SDK and the game, which is the slow part. Later
builds reuse the SDK, the extracted data and the generated code. **Cancel**
stops the build and the process group it started.

### Headless

```bash
python3 recompiler.py --cli --iso "Iron Man (USA, Europe) (En,Fr,De,Es,It).iso" \
    --output ~/IronMan-Native --jobs 16

python3 recompiler.py --check --iso "Iron Man (USA, Europe) (En,Fr,De,Es,It).iso"
```

`--force-extract` replaces previously extracted data.

## RecompLauncher

`recomplauncher.json` at the top of the archive lets RecompLauncher install the
kit. The player points the launcher at their ISO, it runs
`recompiler.py --prepare` as a windowless setup step (`progress 0..1` lines, the
ISO checked against title ID `534507F2`), and Play starts the same shipped
program, `recompiler.py --play <build>`, which hands over to the built
`IronMan-Native/Play.sh`. The step keeps the extracted data (`keeps_copy`), so
after a release update it rebuilds without the ISO if the player deleted it.
Saves, settings and logs live in the launcher's data folder (`{data}`), which
`Play.sh` receives as `RECOMPLAUNCHER_DATA`; without it they stay in `user/`
next to the script, as before. Saves are `{data}/534507F2/` and `{data}/achievements/`
(the unlock file is named after the title, `534507F2.toml`).

The launcher's `prepare.done` lists `recompile.json`, `Play.sh`,
`config/ironman.toml`, `game/Default.xex` and `bin/ironman`, so a player who
deletes the extracted data, the script or the executable is sent back through
setup instead of getting a game that cannot start.

The ISO is checked by its Xbox 360 title ID (`534507F2`), so the launcher can
show Verified Copies, and the settings it writes are the same keys as
`config/ironman.toml`.

Rebuild the archive with `tools/pack-release.sh <output.zip>`, which puts the
kit's files at the top, next to the manifest and `recompiler.py`.

## The output folder

```
~/IronMan-Native/
  Play.sh                  launch script
  bin/ironman              native executable + runtime libraries
  game/                    files extracted from your ISO
  src/                     generated C++ and the native build tree
  config/ironman.toml      default settings
  user/                    created on first play; starts empty (no saves)
```

`bin/`, `game/`, `config/` and `Play.sh` are relocatable. `src/` is a build
tree tied to the kit's SDK. Under RecompLauncher the `user/` files live in its
data folder instead, and the build folder is `IronMan-Native/` inside the
installed kit.

## How it works

1. Validate the ISO and read its XDVDFS volume.
2. Extract the game partition and verify the tested `Default.xex` SHA-256.
3. Build the bundled ReXGlue SDK and its CLI.
4. Recompile `Default.xex` to C++ (`rexgluerd codegen`).
5. Build the native executable against the bundled SDK sources.
6. Assemble `bin/`, `game/`, the config and `Play.sh`, then verify the runtime
   libraries with `ldd`.

The pipeline lives in `recompiler_core.py`; the GUI is only a front end.

## Verified

- Fresh end-to-end build from this kit with the USA/Europe ISO: 227 files and
  7,220,763,081 bytes extracted, 18 runtime modules, 639 native targets, `ldd`
  clean, no `user/` directory created.
- The resulting build launched under Xvfb at 1280×800 for 30 s: Vulkan swapchain
  created, controller 0 connected, no crash, no save files.
- RecompLauncher's setup step (`--prepare --game=… --out …`), fresh folder,
  same ISO: full SDK build, extraction, codegen and link, `progress` lines from
  0.02 to 1, exit 0, `recompile.json` written.
- A second run, with and without the ISO, answered `progress 1 Already built`
  in 35 ms. Editing a port file makes it rebuild instead.
- With the ISO gone (`keeps_copy`), the step rebuilt from the kept game data,
  exit 0.
- `Play.sh` under Xvfb with `RECOMPLAUNCHER_DATA`: settings, logs and the shader
  cache landed in that folder and no `user/` appeared in the build. Without the
  variable, the old `user/` folder beside `Play.sh` is used, as before.
- Wrong files are refused with `wrong-input game …` and exit 2: a 1 MiB file in
  0.1 s, a 1.2 GB image without an Xbox 360 partition in 0.6 s.
- `recompiler.py --play <build>` handed over to `Play.sh` with its arguments and
  environment, and came back with the game's exit code; a missing build exits 1
  with a message, and `--play` with no folder exits 2.
- The program `start.program` names (`recompiler.py`) is at the top of the
  archive, next to `recomplauncher.json`, as the launcher's own check requires.
- Deleting the extracted data makes the setup step answer `wrong-input game …`
  and ask for the ISO again, instead of failing with a locked "Already built".
- `--play` refuses an incomplete build (`Play.sh`, `config/ironman.toml`,
  `bin/ironman` or `game/Default.xex` missing) with exit 1 and a "run the setup
  again" message, and restores a lost execute bit on `Play.sh`.

## Steam Deck

A build made on a newer-glibc host can be too new for SteamOS. To target the
Deck, run the kit on the Deck itself (after installing clang/cmake/ninja), or on
a host whose glibc is no newer than SteamOS's. No prebuilt Deck package is
included.

## Checksum

`V1.1.0`, `IronMan-Recompiler-v1.1.0-Linux-x64.zip` SHA-256:
`83dea1707e6e73afb5c119f53b37ef75aed6f0c742ce09c40d772e88edb6ee03`

`V1.0.0`, `IronMan-Recompiler.zip` SHA-256:
`e1c1a94d4c6dd3641cefd925c762b37b3fc37c1c32ffea43deb72ceb5652dbd7`

```bash
sha256sum -c SHA256SUMS.txt     # with the zips in the same folder
```

## License

The kit's own code — the GUI, CLI, pipeline, port sources and documentation — is
**MIT** licensed; see [LICENSE](LICENSE). The vendored ReXGlue SDK and the
bundled third-party libraries keep their own terms, and the `rexglue` tool built
from them is GPL-2.0-or-later; [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)
holds the component list and the scope carve-out.

The `V1.0.0` archive was cut before these files were added; the same terms apply
to it.

## Legal

No game data and no saves are distributed here. Use an ISO you legally own; the
output contains data extracted from your ISO, so do not redistribute it. Built on
[ReXGlue](https://github.com/rexglue/rexglue-sdk), which builds on
[Xenia](https://github.com/xenia-project) and
[XenonRecomp](https://github.com/hedge-dev/XenonRecomp).
