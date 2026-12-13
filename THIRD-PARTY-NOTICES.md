# Third-party notices: Arrabha 1.4.0

Arrabha (عرّبها) is distributed with the third-party components below. Each keeps its own licence; the licence texts are in `licenses/` here and inside the installation (the app folder `arrabha\licenses`, the fonts' own licence files, and every Python package's `*.dist-info`). Generated from `THIRD_PARTY.md` by `tools/make_notices.py`; tools and models that the app downloads later at your request are not in the installer and are listed in the app's own notices; those new in 1.3.0 are also listed below.


## Committed binary files: origin, licence, sha256

Every binary file in this repository (and so in the installer's app folder) is listed here. `tools/hygiene.py`
and `tests/test_release.py` fail when a tracked binary is missing from this table or its sha256 differs.
Details per component are in the linked notes. Nothing here is downloaded at run time.

| File | Origin | Licence | sha256 |
|---|---|---|---|
| `arrabha/web/noto-sans-arabic.ttf` | Noto Sans Arabic 2.013, notofonts/arabic release `NotoSansArabic-v2.013.zip`, `slim-variable-ttf/NotoSansArabic[wght].ttf` renamed, unmodified (`arrabha/web/THIRD_PARTY.md`) | SIL OFL 1.1 (`arrabha/web/noto-sans-arabic-ofl.txt`) | `c16ae8cbd93e8f2d15b5462dcb717dba11ff961efbe4610a78f566b77be820f4` |
| `arrabha/web/arrabha.ico` | Arrabha's own icon: an emerald-to-teal tile with a warm-white play mark pointing left over two right-aligned subtitle bars (cream, amber), no letter and no font, 16-256 px (`tools/make_icon.py`, 2026-12-11) | Arrabha's own | `f31ac273c733c93858048f57f62bd9ba4f536a654101b1be355e72525ce4e107` |
| `arrabha/engines/godot/fonts/Cairo-Bold.ttf` | Cairo Bold 3.130, Google Fonts `ofl/cairo`, unmodified (`arrabha/engines/godot/fonts/README.md`) | SIL OFL 1.1 (`arrabha/engines/godot/fonts/Cairo-OFL.txt`) | `cad8564334938a5867e2b8200e9b882067811bc09e26314f2d3aa95ccfe54015` |
| `arrabha/engines/godot/fonts/Tajawal-Bold.ttf` | google/fonts `ofl/tajawal`, unmodified | SIL OFL 1.1 (`arrabha/engines/godot/fonts/Tajawal-OFL.txt`) | `0342ab6b74b6bd1b4b5bf7beda45a9734a2b3147a31e8a3a45b6a3417a52d9d7` |
| `arrabha/engines/godot/fonts/Almarai-Bold.ttf` | google/fonts `ofl/almarai`, unmodified | SIL OFL 1.1 (`arrabha/engines/godot/fonts/Almarai-OFL.txt`) | `06401391b5b39fbcf2bc0c6a6e03faf992435e7b011183a1861737e913af8613` |
| `arrabha/engines/godot/fonts/NotoKufiArabic-Bold.ttf` | notofonts `fonts/NotoKufiArabic/hinted/ttf`, unmodified | SIL OFL 1.1 (`arrabha/engines/godot/fonts/Noto-OFL.txt`) | `1feda69b8b77a5efd9c55f03081f309c8776b08030296638c519d154d9971447` |
| `arrabha/engines/godot/fonts/NotoSansArabic-Bold.ttf` | notofonts `fonts/NotoSansArabic/hinted/ttf`, unmodified | SIL OFL 1.1 (`arrabha/engines/godot/fonts/Noto-OFL.txt`) | `4e5462d2e8be880317b9f49b5b2da109ddb6a3563d91cc604b67f3535832a555` |
| `arrabha/engines/unity/rtl_plugin/bin/mono/Arrabha.Rtl.dll` | Arrabha's own code: `rtl_plugin/ArrabhaRtl.cs` compiled by `rtl_plugin/build.py` (Roslyn from the .NET SDK); no third-party code inside (`arrabha/engines/unity/THIRD_PARTY.md`); pinned in `engines/unity/rtl.py` | Arrabha's own | `df8fb050c6408e014128e28def18d51c1f99355136dc2c93b946cce31467326b` |
| `arrabha/engines/unity/rtl_plugin/bin/il2cpp/Arrabha.Rtl.dll` | same source, IL2CPP interop build | Arrabha's own | `5d50639f7283e82af0c0790a0c6cace198d0466d7ef5ce182ce62e346beb6497` |
| `arrabha/engines/unity/rtl_plugin/bin/mono/Arrabha.Explore.dll` | Arrabha's own code: `rtl_plugin/ArrabhaExplore.cs` compiled by `rtl_plugin/build.py` (test runs only) | Arrabha's own | `fe8acfaf0d05ffd345d98cfbb11775e67da236da9bd4729f945b8f4a75ca985a` |
| `arrabha/engines/unity/rtl_plugin/bin/il2cpp/Arrabha.Explore.dll` | same source, IL2CPP interop build | Arrabha's own | `184289b653f9a6ca99c61bfb0536bd9097071d40eb36bb6e82161fadf0ba1a10` |


## Not in the repository, added by the installer build (`tools/build_installer.py`)

| Part | Origin | Licence | Integrity |
|---|---|---|---|
| Python 3.12.3 embeddable (amd64) | python.org `python-3.12.3-embed-amd64.zip` | PSF License 2.0 (`LICENSE.txt` inside) | zip sha256 pinned in `build_installer.PYEMBED` |
| tkinter, Tcl/Tk 8.6, pip | copied from the build PC's CPython 3.12.3 (python.org installer) | PSF License 2.0; Tcl/Tk BSD-style; pip MIT | tree sha256 pinned in `build_installer.HOST_TREES` (the build refuses other bytes) |
| Python packages | PyPI wheels of `requirements.lock.txt` | each package's own licence (in its `*.dist-info`) | every file pinned by sha256 (`pip --require-hashes`) |
| uharfbuzz 0.57.0 (in the Python packages above; 2026-12-04) | PyPI `uharfbuzz-0.57.0-cp311-abi3-win_amd64.whl` (1,591,678 bytes): Python bindings with HarfBuzz built in; shapes Arabic for the font library (`arrabha/fonts/shape.py`, `forms.py`); fontTools also uses its repacker when present (the derivatives turn it off to keep their bytes) | bindings Apache-2.0; HarfBuzz MIT ("Old MIT") | wheel sha256 `0448bc4ab92a9c65a8526fa743452c2313314d1d9675d308cf989da99ace8e04` in `requirements.lock.txt` |
| RapidOCR: rapidocr_onnxruntime 1.4.4 (in the Python packages above; 2026-12-07) | PyPI `rapidocr_onnxruntime-1.4.4-py3-none-any.whl` (14,915,192 bytes): the overlay's second OCR engine for hard lines (`arrabha/fallback/reread.py`), CPU only, in the background. The ONNX models are inside the wheel (`models/ch_PP-OCRv4_det_infer.onnx`, `ch_PP-OCRv4_rec_infer.onnx`, `ch_ppocr_mobile_v2.0_cls_infer.onnx`, converted from PaddleOCR); nothing is fetched at run time | Apache-2.0 (RapidOCR); models from PaddleOCR, Apache-2.0 | wheel sha256 `971d7d5f223a7a808662229df1ef69893809d8457d834e6373d3854bc1782cbf` in `requirements.lock.txt` |
| ONNX Runtime 1.32.0, standard CPU build (with RapidOCR) | PyPI `onnxruntime-1.32.0-cp312-cp312-win_amd64.whl` (16,698,767 bytes). Every session is made with the CPU provider only and checked (`RapidEngine.providers`); the build's Azure provider (remote inference) is never put in a session | MIT | sha256 `efe7456952c243a05a53d5b8732953625144642c2f3989094277f6217f0c0c40` |
| RapidOCR's other dependencies (2026-12-07) | PyPI wheels: opencv-python 5.1.0.95 (47,965,460 bytes), shapely 2.2.0, pyclipper 1.4.0, PyYAML 6.0.3, protobuf 7.36.2, flatbuffers 25.12.19, six 1.17.0, tqdm 4.70.1, colorama 0.4.6, packaging 26.3 | opencv-python Apache-2.0 (its bundled FFmpeg LGPL-2.1); shapely BSD-3-Clause; pyclipper MIT; PyYAML MIT; protobuf BSD-3-Clause; flatbuffers Apache-2.0; six MIT; tqdm MPL-2.0 AND MIT; colorama BSD-3-Clause; packaging Apache-2.0 OR BSD-2-Clause | each wheel's sha256 in `requirements.lock.txt` |
| Inno Setup 7.1.1 (the setup program itself) | jrsoftware/issrc GitHub release | Inno Setup License | sha256 pinned in `build_installer.INNO` |


## Source code ported from other projects

Ported code keeps its notice: a header in each file names the origin, and the licence text is in `arrabha/licenses/`.

| Our file | Origin | Licence |
|---|---|---|
| `arrabha/fallback/noise.py` (`NoiseMask`) | Craft Anything, commit c751fba, `crates/engine/src/tools/web_common.rs` `NoiseMask` (rewritten in Python; the live-overlay learner `ThumbNoise` is our own) | MIT (Craft Anything is MIT OR Apache-2.0; MIT elected), `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/likeness.py` (SSIM over 8x8 brightness windows after shrinking to 512 px; 16 px block likeness within 24/channel; score = (ssim + layout) x 50) | Craft Anything c751fba, `crates/engine/src/tools/web_common.rs` `perceptual_similarity` / `block_similarity`, `crates/ai/src/rebuild/kinds/screenshot.rs` | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/fallback/capture.py` (`descendants`, `is_named`, `find_game_window`: the window among the launched process's descendants, then a whole-word exe name for capture only) | Craft Anything c751fba, `crates/engine/src/tools/window_tools/process_tree.rs`, `crates/platform/src/window.rs` (rewritten in Python with a Toolhelp snapshot) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/jobobject.py` (a kill-on-close Windows Job Object per helper program we start) | idea from Craft Anything c751fba, `crates/platform/src/process.rs` (our own ctypes code) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/xna/lzx.py` (LZX decompression of XNA 4 / FNA XNB files: bit reader, pretree / main / length / aligned trees with delta lengths, verbatim / aligned / uncompressed blocks, repeated offsets, Intel E8 undo) | MonoGame `MonoGame.Framework/Content/LzxDecoder.cs` at develop `9e4ee7b4e1ec44e84955ecac378fc6fdcfe68440` (read 2026-12-11), itself derived from libmspack `lzxd.c` (C) 2003-2004 Stuart Caie, (C) 2011 Ali Scissons, dual-licensed LGPL 2.1 / MS-PL with Stuart Caie's consent (its header). Rewritten in Python; the file header keeps the notice. Checked against Microsoft's own LZX encoder (Windows `makecab`, 64 KB window) in `tests/engines/xna/test_xna.py` | MS-PL elected (not the LGPL), `arrabha/licenses/MS-PL.txt` |
| `arrabha/fallback/uia.ps1` (UI Automation tree read: password fields skipped, observe only) | derived from Craft Anything c751fba, `crates/engine/src/tools/apple_runtime/native_ui_windows.ps1` (walkthrough/actions removed, one window, request loop) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/unreal/iostore.py` (IoStore `.utoc` header, chunks, blocks, directory index; stored/zlib chunk reads) | Craft Anything c751fba, `crates/formats/src/unreal_iostore.rs` (rewritten in Python; chunk reading and summary our own) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/godot/key.py` (static Godot pack key: anchor strings in `.rdata`, RIP-relative LEA, `mov edx, 20h` + MOV/LEA of the key, key-copy loop) | idea and patterns of KeyDot by Titoot, `src/pe/pe_scanner.cpp`, `src/pe/pe_patterns.cpp` (rewritten in Python; every candidate is validated on the pack, which KeyDot does not do) | MIT, `arrabha/licenses/keydot-MIT.txt` |
| `arrabha/engines/generic/madewith.py` (engine marker rules: Source, Cube, GameMaker, MonoGame/FNA/XNA, LÖVE, CryEngine, Axmol, Cocos2d; bounded listing) and the extra markers in `arrabha/scan.py` | Craft Anything c751fba, `crates/engines/src/game.rs` `detect_in` / `list` (rewritten in Python; Electron/NW.js added) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/generic/asar.py` (Electron `.asar` header, listing, file reads; hostile-header limits) | Craft Anything c751fba, `crates/formats/src/asar.rs` (rewritten in Python; files read by seeking) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/engines/generic/fuses.py` (Electron fuse wire: sentinel, version, states, v1 names) | Craft Anything c751fba, `crates/engine/src/tools/electron_fuse_tools.rs` (rewritten in Python) | MIT, `arrabha/licenses/craft-anything-MIT.txt` |
| `arrabha/detect/steamdb.py` (rule loading, extension grouping, `TryDeduceEngine` / `IsEngineGodot` second pass: engine / SDK / anti-cheat / launcher tags from file names) | SteamDatabase/FileDetectionRuleSets commit `243cf741921d2c8fd6b844f83831edf4692cf788`, `tests/FileDetector.php` (rewritten in Python; a capturing group per rule instead of PCRE marks; checked against upstream's `tests/types` and `tests/filelists` at that commit: no difference) | MIT, `arrabha/licenses/steamdb-FileDetectionRuleSets-MIT.txt` |


## Data files taken from other projects (text, unmodified)

Refreshed only from a pinned commit by `tools/refresh_steamdb_rules.py`, which checks the sha256 (of the LF bytes) before writing.

| File | Origin | Licence | sha256 |
|---|---|---|---|
| `arrabha/detect/steamdb_rules.ini` | SteamDatabase/FileDetectionRuleSets `rules.ini` at commit `243cf741921d2c8fd6b844f83831edf4692cf788` (2026-04-02), unmodified: 401 file-name rules, 299 tags (Engine 129, SDK 118, Evidence 23, AntiCheat 16, Launcher 10, Emulator 2, Container 1); read by `arrabha/detect/steamdb.py`, pin in its `PIN` / `RULES_SHA256` | MIT (`arrabha/licenses/steamdb-FileDetectionRuleSets-MIT.txt`) | `719633617b1cbb394c837203889414bba6c6b310d6e6229c0e70efa5c2b2507d` |


## Data files taken from other projects (selected fields)

Refreshed only from a pinned commit by `tools/refresh_awacy.py`, which checks the upstream file's sha256 before writing.

| File | Origin | Licence | sha256 |
|---|---|---|---|
| `arrabha/detect/awacy_games.json` | AreWeAntiCheatYet/AreWeAntiCheatYet `games.json` at commit `4e999a073a4da561b3aebfc68259fc08ed39ae08` (read 2026-12-12; upstream sha256 `0814988b0dee11b00525814cea2fd75be5e61f425834822b688b75f5711ac5ad`), three fields kept (Steam app id, name, anti-cheats) of the 677 Steam games that name an anti-cheat; the Linux `status` field is not used; read by `arrabha/detect/awacy.py` (stricter-only anti-cheat evidence), pin in its `PIN` / `UPSTREAM_SHA256` / `FILE_SHA256` | MIT, Copyright (c) 2021 Starz0r, Curve (`arrabha/licenses/AreWeAntiCheatYet-MIT.txt`) | `5e5b6ad4364dc2579a3c63f46a52fe6558f11440cbea498fab8a3e8c3c0faec3` (LF bytes) |


### Python packages in this installer (from the release's SBOM)

| Package | Version | Licence |
|---|---|---|
| _tkinter.pyd, tcl86t.dll, tk86t.dll, zlib1.dll (CPython 3.12.3) |  | PSF-2.0 |
| archspec | 0.2.8 | Apache-2.0 OR MIT |
| AreWeAntiCheatYet (code or text under AreWeAntiCheatYet-MIT.txt) |  | MIT |
| astc-encoder-py | 0.1.12 | MIT License |
| attrs | 26.1.0 | MIT |
| brotli | 1.2.1 | MIT |
| cffi | 2.1.1 | MIT-0 |
| colorama | 0.4.6 | BSD License |
| craft anything (code or text under craft-anything-MIT.txt) |  | MIT |
| cryptography | 50.0.2 | Apache-2.0 OR BSD-3-Clause |
| etcpak | 0.9.15 | MIT License |
| flatbuffers | 25.12.19 | Apache 2.0 |
| fmod-toolkit | 0.1.3 | MIT License |
| fonttools | 4.60.1 | MIT |
| fsspec | 2026.9.0 | BSD-3-Clause |
| keydot (code or text under keydot-MIT.txt) |  | MIT |
| LGPL 2.1 (code or text under LGPL-2.1.txt) |  | LGPL-2.1 |
| Lucide icons (a subset, as inline SVG in icons.js) | lucide-static 1.84.0 | ISC (some icons derive from Feather, MIT; both notices are in the file) |
| lz4 | 4.4.5 | BSD License |
| MIT (code or text under MIT.txt) |  | MIT |
| MS PL (code or text under MS-PL.txt) |  | MS-PL |
| numpy | 2.5.4 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| onnxruntime | 1.32.0 | MIT License |
| opencv-python | 5.1.0.95 | Apache 2.0 |
| packaging | 26.3 | Apache-2.0 OR BSD-2-Clause |
| pillow | 13.0.0 | MIT-CMU |
| pip (CPython 3.12.3) |  | MIT |
| protobuf | 7.36.2 | 3-Clause BSD License |
| pyclipper | 1.4.0 | MIT |
| pycparser | 3.12 | BSD-3-Clause |
| pyfmodex | 0.7.2 | MIT |
| pyyaml | 6.0.3 | MIT |
| rapidocr-onnxruntime | 1.4.4 | Apache-2.0 |
| shapely | 2.2.0 | BSD-3-Clause |
| six | 1.17.0 | MIT |
| steamdb FileDetectionRuleSets (code or text under steamdb-FileDetectionRuleSets-MIT.txt) |  | MIT |
| Tcl/Tk 8.6 (CPython 3.12.3) |  | Tcl/Tk licence (BSD-style) |
| texture2ddecoder | 1.0.6 | MIT License |
| tkinter (CPython 3.12.3) |  | PSF-2.0 |
| tpk-ar | 0.2.4 | see its *.dist-info |
| tqdm | 4.70.1 | MPL-2.0 AND MIT |
| typetreegeneratorapi | 0.0.10 | see its *.dist-info |
| typing-extensions | 4.16.0 | PSF-2.0 |
| uharfbuzz | 0.57.0 | Apache License 2.0 |
| unitypy | 1.25.4 | MIT License |
| winrt-runtime | 4.2.1 | MIT |
| winrt-windows-foundation | 4!10.0.28000.2957 | MIT |
| winrt-windows-foundation-collections | 4!10.0.28000.2957 | MIT |
| winrt-windows-globalization | 4!10.0.28000.2957 | MIT |
| winrt-windows-graphics | 4!10.0.28000.2957 | MIT |
| winrt-windows-graphics-capture | 4!10.0.28000.2957 | MIT |
| winrt-windows-graphics-directx | 4!10.0.28000.2957 | MIT |
| winrt-windows-graphics-directx-direct3d11 | 4!10.0.28000.2957 | MIT |
| winrt-windows-graphics-imaging | 4!10.0.28000.2957 | MIT |
| winrt-windows-media-ocr | 4!10.0.28000.2957 | MIT |
| winrt-windows-storage-streams | 4!10.0.28000.2957 | MIT |
| zstandard | 0.25.0 | BSD-3-Clause |

## Downloaded by the app at run time (not in the installer)

New in 1.3.0. These programs and files are not in the installer. The app fetches each one only when you use the feature named in the row, checks its size and sha256 before use, and refuses any other bytes. Each keeps its own licence, which is shipped with the download or is the project's published licence; the licence texts are not copied into `licenses/` here because nothing below is part of the installer.

| Part | Origin | Licence | Integrity |
|---|---|---|---|
| cloudflared 2026.11.0, Windows amd64 (`arrabha/remote.py` `CLOUDFLARED`), downloaded only when you turn on «تحكّم من الهاتف» → «من أي مكان» (phone control, off by default); makes the free Cloudflare quick tunnel (no account) and runs as a child of the app while that is on | `https://github.com/cloudflare/cloudflared/releases/download/2026.11.0/cloudflared-windows-amd64.exe` | Apache-2.0 (Cloudflare; run as a separate program, never bundled) | sha256 `d5c1d82031da6253dcdcff64c944cd0fe063016edeb2e4fd088075fc9bd52d0a` |
| Syncthing v2.1.7, Windows amd64 (`syncthing.exe` and its `LICENSE.txt` only), the internet link of «حواسيبي» (sharing translation work between your own PCs; `arrabha/farm/sync.py`): fetched only when you link a second PC; runs hidden with its own config folder, control page on 127.0.0.1 only, relay-only by default, no usage or crash reports, no auto-upgrade; only the shared folders of the feature are synchronised | `https://github.com/syncthing/syncthing/releases/download/v2.1.7/syncthing-windows-amd64-v2.1.7.zip` (14,281,765 bytes), the project's own GitHub release | MPL-2.0 (not modified; run as a separate program) | zip sha256 `3ce7da770f546a8d02b65b2e7ee31f2a3b8b7c3f990ede045590cca4172ecfe1` (= the GitHub asset digest and the release's signed `sha256sum.txt.asc`); `syncthing.exe` sha256 `cd9aea20afda2b9bdba5aff2e6ac964ed5c2e741ed4ceb48ad9e1be096ca7891`, checked before every start |
| llama.cpp b12823, CUDA 12.4 x64 build and its CUDA runtime (`llama-b12823-bin-win-cuda-12.4-x64.zip`, `cudart-llama-bin-win-cuda-12.4-x64.zip`), fetched only on a helper PC of «حواسيبي» whose main PC runs the CUDA build | `https://github.com/ggml-org/llama.cpp/releases/download/b12823/` (370,264,480 and 391,443,627 bytes) | MIT (llama.cpp); the CUDA runtime DLLs: NVIDIA CUDA Toolkit EULA (redistributable runtime, as shipped by llama.cpp) | sha256 `5e850de49760bf246dd6a080a3a8a6cbc5d230ba0fda315a97a0570312b6f1d8` / `8c79a9b226de4b3cacfd1f83d24f962d0773be79f1e7b75c6af4ded7e32ae1d6` (= GitHub asset digests) |
| Gemma 4 26B-A4B-it MTP drafter, `mtp-gemma-4-26B-A4B-it.gguf` (optional speed setting «مسودة أسرع»): fetched only while that setting is on and the main model is the QAT build it belongs to | Hugging Face `unsloth/gemma-4-26B-A4B-it-qat-GGUF` at commit `7b92b5b28818151e8669af2e45e88d6086f490dd` (251,939,328 bytes) | Gemma Terms of Use (Google) | sha256 `7272d97595f0d4c74bd7b623492b7dbdaafd8b7c72f329a8270ba4eca68f768a` |

## Arrabha Remote for Android (the optional phone app, a separate APK)

The APK contains these libraries, each under the Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0): AndroidX Core, Activity, Fragment, Lifecycle, SwipeRefreshLayout, Biometric, WorkManager and CameraX (The Android Open Source Project); Kotlin standard library and kotlinx.coroutines (JetBrains); ZXing core 3.5.3 (ZXing authors). No Google Play Services.

## Licence texts

- [`licenses/Almarai-OFL.txt`](licenses/Almarai-OFL.txt)
- [`licenses/AreWeAntiCheatYet-MIT.txt`](licenses/AreWeAntiCheatYet-MIT.txt)
- [`licenses/Cairo-OFL.txt`](licenses/Cairo-OFL.txt)
- [`licenses/LGPL-2.1.txt`](licenses/LGPL-2.1.txt)
- [`licenses/MIT.txt`](licenses/MIT.txt)
- [`licenses/MS-PL.txt`](licenses/MS-PL.txt)
- [`licenses/Noto-OFL.txt`](licenses/Noto-OFL.txt)
- [`licenses/Tajawal-OFL.txt`](licenses/Tajawal-OFL.txt)
- [`licenses/craft-anything-MIT.txt`](licenses/craft-anything-MIT.txt)
- [`licenses/keydot-MIT.txt`](licenses/keydot-MIT.txt)
- [`licenses/noto-sans-arabic-ofl.txt`](licenses/noto-sans-arabic-ofl.txt)
- [`licenses/steamdb-FileDetectionRuleSets-MIT.txt`](licenses/steamdb-FileDetectionRuleSets-MIT.txt)
