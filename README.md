# Iron Man Recompiler

Turn **your own** Xbox 360 disc of *Iron Man* into a native Linux game — no
emulator, no interpreter. This kit drives the
[ReXGlue](https://github.com/rexglue/rexglue-sdk) recompiler: it extracts your
ISO, translates `Default.xex` into C++, builds it against the bundled SDK and
hands you an executable plus a `Play.sh`.

The kit contains **no game data and no saves**. The ISO is the only input, and
the build writes its output to a folder outside the kit.

**[Download the kit](https://github.com/Jazzneo/Iron-man-Recompiler/releases/latest)** —
`IronMan-Recompiler.zip`, 114 MB. The release also carries the archive's
`.sha256` file, and `SHA256SUMS.txt` holds the same hash in this repository.
Verify it, unpack it, then run `./Start-GUI.sh`.

## What's in the zip

```
IronMan-Recompiler/
  Start-GUI.sh          launcher for the Tk GUI
  recompiler.py         entry point (GUI, --cli, --check)
  recompiler_core.py    the build pipeline
  recompiler_gui.py     Tkinter front end
  project/              native port sources + release manifest
  config/               default game settings
  tools/                XDVDFS extractor, environment helper
  sdk/                  vendored ReXGlue SDK source
  README.md             full instructions
```

| Piece | What it does |
| --- | --- |
| GUI | Pick the ISO and output folder, watch the log, cancel cleanly |
| CLI | `python3 recompiler.py --cli --iso ... --output ... --jobs N` |
| `--check` | Validates the toolchain and the ISO without building |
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

1. `unzip IronMan-Recompiler.zip && cd IronMan-Recompiler`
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
tree tied to the kit's SDK.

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

## Steam Deck

A build made on a newer-glibc host can be too new for SteamOS. To target the
Deck, run the kit on the Deck itself (after installing clang/cmake/ninja), or on
a host whose glibc is no newer than SteamOS's. No prebuilt Deck package is
included.

## Checksum

`IronMan-Recompiler.zip` SHA-256:
`e1c1a94d4c6dd3641cefd925c762b37b3fc37c1c32ffea43deb72ceb5652dbd7`

```bash
sha256sum -c SHA256SUMS.txt     # with the zip in the same folder
```

## License

The kit's own code — the GUI, CLI, pipeline, port sources and documentation — is
**MIT** licensed; see [LICENSE](LICENSE). The vendored ReXGlue SDK keeps its own
**BSD-3-Clause** license and notices, and the `rexglue` tool built from it is
**GPL-2.0-or-later** because it embeds the GNU binutils PowerPC disassembler.
The bundled third-party libraries keep their own terms;
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists every component and its
license file.

## Legal

No game data and no saves are distributed here. Use an ISO you legally own; the
output contains data extracted from your ISO, so do not redistribute it. Built on
[ReXGlue](https://github.com/rexglue/rexglue-sdk), which builds on
[Xenia](https://github.com/xenia-project) and
[XenonRecomp](https://github.com/hedge-dev/XenonRecomp).
