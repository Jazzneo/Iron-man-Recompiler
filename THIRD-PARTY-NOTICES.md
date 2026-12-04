# Third-party notices

The Iron Man Recompiler kit includes the ReXGlue SDK and the libraries ReXGlue
builds with. This file records them and where their notices live. The kit's own
MIT license (`LICENSE`) does not relicence any of this code, and every license
file listed here is shipped unchanged.

## Scope of the kit's MIT license

`LICENSE` covers the parts of the kit that are original to it:
`recompiler.py`, `recompiler_gui.py`, `recompiler_core.py`, `Start-GUI.sh`, the
kit's own scripts in `tools/`, `config/`, `project/`, and the documentation.

It does not cover anything in `sdk/`. That directory keeps its own terms: the
ReXGlue SDK under BSD-3-Clause (`sdk/LICENSE`), the `rexglue` tool under
GPL-2.0-or-later because it embeds the bundled binutils disassembler
(`sdk/src/rexglue/NOTICE`), and the third-party libraries listed below.

## ReXGlue SDK — `sdk/`

- Version 0.12.0, upstream <https://github.com/rexglue/rexglue-sdk>.
- License: **BSD-3-Clause**, `sdk/LICENSE`:
  - Copyright (c) 2026, Tom Clay <tomc@tctechstuff.com>
  - Portions derived from the Xenia project, Copyright (c) 2022, Ben Vanik and
    Xenia project contributors (<https://xenia.jp>)
- The SDK libraries and runtime stay under this license. A game built with the
  SDK does not link the GPL code below.

### The `rexglue` tool is GPL-2.0-or-later

`sdk/src/rexglue/NOTICE` records that the rexglue tool includes the GNU binutils
PowerPC disassembler (`sdk/thirdparty/disasm`, `sdk/tools/binutils`), which is
GPL-2.0 or later, and that the tool as a whole is therefore distributed under
GPL-2.0-or-later. The corresponding source is the vendored `sdk/` tree. Full
texts: `sdk/tools/binutils/LICENSE`, `sdk/docs/licenses/disasm/COPYING`.

## Bundled libraries — `sdk/thirdparty/`

Paths are relative to the kit root (`IronMan-Recompiler/`).

| Component | License | Notice |
| --- | --- | --- |
| Catch2 | BSL-1.0 | `sdk/thirdparty/catch2/LICENSE.txt` |
| CLI11 | BSD-3-Clause | `sdk/thirdparty/cli11/LICENSE` |
| GNU binutils PowerPC disassembler | GPL-2.0-or-later | `sdk/docs/licenses/disasm/COPYING` |
| dxbc | MIT | `sdk/docs/licenses/dxbc/LICENSE` |
| DirectX Shader Compiler | UIUC/NCSA (the file is headed "LLVM Release License") | `sdk/docs/licenses/dxc/LICENSE.TXT` |
| excrypt | BSD-3-Clause | `sdk/thirdparty/excrypt/LICENSE` |
| FFmpeg | LGPL-2.1-or-later, or GPL-2.0-or-later depending on the build | `sdk/thirdparty/FFmpeg/COPYING.LGPLv2.1`, `sdk/thirdparty/FFmpeg/COPYING.GPLv2`; the generated lists in `sdk/thirdparty/ffmpeg-overlay/` belong to this component |
| glslang | Apache-2.0 and others (see file) | `sdk/thirdparty/glslang/LICENSE.txt` |
| Dear ImGui | MIT | `sdk/thirdparty/imgui/LICENSE.txt` |
| inja | MIT | `sdk/thirdparty/inja/LICENSE` |
| libmspack | LGPL-2.1 | `sdk/thirdparty/libmspack/libmspack/COPYING.LIB` |
| cabextract | GPL-2.0-or-later | `sdk/thirdparty/libmspack/README.md` |
| MoltenVK | Apache-2.0 | `sdk/docs/licenses/MoltenVK/LICENSE` |
| pe (PE image header) | Microsoft Corporation header with no license text in the file; ships unchanged inside the vendored SDK, is not covered by the kit's MIT license, and sits in the vendored tree at `sdk/thirdparty/pe/` | `sdk/thirdparty/pe/pe_image.h` |
| ProggyFonts | MIT | `sdk/docs/licenses/ProggyFonts/LICENSE` |
| RenderDoc | MIT | `sdk/docs/licenses/renderdoc/LICENSE` |
| SDL3 | Zlib | `sdk/thirdparty/sdl3/LICENSE.txt` |
| SIMDe | MIT | `sdk/thirdparty/simde/COPYING` |
| spdlog | MIT | `sdk/thirdparty/spdlog/LICENSE` |
| stb | MIT or public domain (choose either) | `sdk/docs/licenses/stb/LICENSE` |
| TLSF | BSD-3-Clause | `sdk/docs/licenses/tlsf/LICENSE` |
| Tracy | BSD-3-Clause | `sdk/thirdparty/tracy/LICENSE` |
| toml++ | MIT | `sdk/thirdparty/tomlplusplus/LICENSE` |
| Vulkan-Headers | Apache-2.0 / MIT | `sdk/thirdparty/Vulkan-Headers/LICENSE.md` |
| Vulkan-Loader | Apache-2.0, with CC-BY-4.0, HPND-Kevlin-Henney, MIT and MIT-Khronos-old texts alongside | `sdk/docs/licenses/Vulkan-Loader/LICENSE.txt`, `sdk/docs/licenses/Vulkan-Loader/LICENSES/` |
| VulkanMemoryAllocator | MIT | `sdk/thirdparty/VulkanMemoryAllocator/LICENSE.txt` |
| xxHash | BSD-2-Clause (library); GPL-2.0 (CLI) | `sdk/thirdparty/xxHash/LICENSE`, `sdk/thirdparty/xxHash/cli/COPYING` |

cabextract's vendored tree has no separate `COPYING` file: its license is stated
in `sdk/thirdparty/libmspack/README.md`, and the GPL-2.0 text itself ships with
the bundled binutils at `sdk/tools/binutils/LICENSE`.

Several components also carry licenses in nested sub-trees — for example
`sdk/thirdparty/sdl3/src/hidapi/`, `sdk/thirdparty/inja/third_party/`,
`sdk/thirdparty/tracy/public/libbacktrace/`, `sdk/thirdparty/simde/test/munit/`
and `sdk/thirdparty/xxHash/tests/`. Those files ship unchanged too; the table
names the license that governs each component, not every nested notice.

## Keeping the notices intact

None of these license files is modified, moved or rewritten by this project. The
vendored SDK's own build files were adapted where the kit needed it, but every
notice and license text stays as upstream shipped it. If you redistribute the kit
or a build made with it:

- **Source redistribution** — keep `sdk/LICENSE`, `sdk/src/rexglue/NOTICE`,
  `sdk/tools/binutils/LICENSE` and the third-party license files listed here.
- **Binary redistribution** of a game built with the SDK — reproduce the
  BSD-3-Clause notice from `sdk/LICENSE` in your documentation, and observe the
  terms of any third-party library you actually link.
- **The `rexglue` tool** is GPL-2.0-or-later; if you redistribute the binary,
  ship its source (the `sdk/` tree) or a written offer as the GPL requires.

## No game data

Nothing in this repository or in the kit is game data. A build contains files
extracted from your own ISO; do not redistribute those.
