## v0.1.28

- **Real YU-RIS choice branching via `ysl.ybn` (`tools/ystb_compile.py`, `tools/build_maggot_data.py`):** parses `YSLB` label tables inside `script.ypf` so all 4 `ES.SEL.SET` / `ES.SEL.GO` choices emit real `OP_IF ChkSelect(k)` branches and inline `OP_JUMP` skips (`GOTO` op=43, `0` invalid jumps across all 178 scenarios). Also preserves voice cues when `known_voices` is empty during standalone script rebuilds.
- **Bytecode FX parity (`tools/ystb_compile.py`):** compiles `es.SP.QX/QY.SET` -> `OP_SHAKE` (190 shakes), `es.SP.X/Y/Z.SET` -> `OP_CAMERA` / `OP_ZOOM` (119 cameras, 35 zooms), and `MAC.FIN` -> `OP_TRANSITION` (208 transitions).
- **Converter sprite width cap (`tools/build_maggot_data.py`):** `resize_char()` now scales by `min(272/h, 480/w)` so wide sprites stay safely within PSP GU limits.
- **Authentic em-dash rendering (`src/vn_engine.cpp`):** `to_ascii_safe()` now preserves `U+2014` (`—`) and `U+2015` (`―`) as UTF-8 em-dashes instead of collapsing them to `-`.
- **Upgrade tip:** Update **`EBOOT.PBP`** and run **Rebuild Scripts** in Luminous Hub (`v0.2.5+`) to unlock real choices and bytecode FX without re-extracting images/audio.

---

## v0.1.27

- **Deferred FX clocks & responsive transitions (`src/vn_engine.cpp`, `src/vn_vm.cpp`, `src/vn_render.cpp`):** defers `bg_fade`, `flash`, `camera`, `zoom`, `shake`, `char_fade`, `move_char`, and `trans_start` until the first rendered frame (`-1.f`/`-2.f`) so Memory Stick I/O never eats animations; pauses typewriter/Auto Mode during active transitions and lets Confirm (`X`) finish transitions immediately without skipping unread dialogue. Also wired decaying `OP_SHAKE` and zero-VRAM `OP_TRANSITION` curtain rendering into `vn_render.cpp`.
- **NVL render optimization (`src/vn_render.cpp`):** replaced the 24-row NVL top vignette fade with 8 smooth bands (3× fewer draw calls) and eliminated repeated per-frame NVL history re-wrapping via `SoftText::wrap_px` LRU cache.
- **`SoftText` VRAM halving & `wrap_px` LRU cache (`src/soft_ui.hpp`, `src/soft_ui.cpp`):** renders pure-white glyph textures once and tints via hardware `SDL_SetTextureColorMod`/`AlphaMod` (cuts outlined/shadowed dialogue VRAM in half and stops fading alpha from thrashing cache), lowers PSP glyph cap to `48`, and caches the last 16 `wrap_px()` layouts to eliminate per-frame `TTF_SizeUTF8()` storms on 333 MHz MIPS.
- **Reduced Memory Stick FAT32 wear (`src/vn_vm.cpp`, `src/vn_render.cpp`):** raised periodic autosave interval from every `10` to every `25` lines (scenario transitions, choices, and pause/exit still save immediately).
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.27`**.

---

## v0.1.26

- **Instant memory-only Save/Load replay (`src/vn_engine.hpp`, `src/vn_saves.cpp`):** rewritten `load_state_file()` replays `0..saved.pc` in RAM with zero intermediate Memory Stick I/O, saves/restores `C <last_select>` (backward-compatible) for `OP_IF`/`OP_JUMP`, clears sprites on `OP_BLACKOUT`, and restores `nvl_history_`, camera, zoom, CRT, and tone state.
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.26`**.

---

## v0.1.25

- **Fixed `char_slot_key()` character collisions (`src/vn_engine.cpp`):** parses YU-RIS `st_*` character tokens cleanly (`st_ser`/`st_sho`/`st_sim`/`st_sun`, `st_igo`/`st_iza`, `st_caa`/`st_car`, `st_ail`/`st_ali`) so simultaneous characters no longer overwrite each other on stage.
- **Fixed `OP_CAMERA` double division (`src/vn_engine.cpp`):** removed redundant `/ 16` and `/ 20` scaling in `set_camera()` (since `ystb_compile.py` already emits PSP pixel offsets `[-40..40]`/`[-30..30]`), restoring full camera pans cleanly with dynamic overscan.
- **PSP GU safety (`src/vn_engine.cpp`):** added `clamp_char_surface()` width guard (`<= 480 px`) and `std::stable_sort` for deterministic sprite Z-order.
- No script rebuild required — just update **`EBOOT.PBP`** (via Luminous Hub or GitHub Releases).
- Synced `kVersion` and `APP_VERSION` to **`0.1.25`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.24

- **Setup Launcher reliability & Windows/Linux polish (`tools/setup_gui.py`, `tools/setup_base.py`):**
  - Fixed Python 3 `NameError` closure bug in conversion error dialogs.
  - Fixed **Play on PC** inside Linux AppImages (auto-injects bundled `usr/lib/player` into `LD_LIBRARY_PATH`) and Windows `pc_bin` DLL lookup, plus checks for `data/scripts` before launch.
  - Enabled **Windows HiDPI awareness** (`SetProcessDpiAwareness`), safe Windows PSP drive detection (`GetLogicalDrives` + `GetDriveTypeW` + `SetErrorMode`, zero "No Disk" popups), silent `CREATE_NO_WINDOW` `ffmpeg` calls, window icon (`iconphoto`), cross-platform fonts (`Segoe UI` / `Noto Sans`), remembered source/output folders, and `--version` CLI flag.
- Fixed `tests/test_ystb_compile.py` em-dash (`—`) assertion so CI compiler unit tests pass cleanly.
- Synced `kVersion` and `APP_VERSION` to **`0.1.24`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.23

- **Performance optimization (`src/vn_engine.cpp`):** added early-return in `VnEngine::set_char()` when the same sprite is already active at the slot (eliminating redundant `IMG_Load()`, RGBA conversion, CPU pixel scans, and VRAM uploads) plus in-memory `s_bottom_pad_cache` per sprite stem.
- Synced `kVersion` and `APP_VERSION` to **`0.1.23`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.22

- **Fixed long-paragraph truncation & unbroken token overflow:** `SoftText::wrap_px()` now breaks long unbroken tokens safely (UTF-8), and the `Original` textbox wraps once before sizing, raises the line cap to `7`, and auto-expands height cleanly.
- Synced `kVersion` and `APP_VERSION` to **`0.1.22`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.21

- Fixed `Optional Add-Ons` copy-paste string (`453 Scenes` → **`178 Scenes`**).
- Synced `kVersion` and `APP_VERSION` to **`0.1.21`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.20

- Synced `kVersion` and installer `APP_VERSION` to **`0.1.20`**.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.19

- Replaced the inherited *Totono* blue/white advance bars with the authentic glowing **magenta ring (`◯`)** inline at the end of the active dialogue/narration line.
- Added **NVL narration mode** for the `Original` textbox style: frameless top-down white narration with soft dark top vignette, automatic paragraph accumulation, and zero-overflow pagination.
- Compiled YU-RIS `es.SP.X/Y/Z.SET` background camera pans and zooms into `OP_CAMERA` / `OP_ZOOM` in `tools/ystb_compile.py` and wired smooth zoom scaling in `vn_render.cpp`.
- Converted `--` to proper typographic em-dash (`—`) during playback and compilation.

## v0.1.18

- Synced in-game **`kVersion`** (`0.1.7 → 0.1.18`).
- Ported the modern **`LRVN` screen effects opcode set** (`OP_SHAKE = 32`, `OP_ZOOM = 33`, `OP_FX = 34`, `OP_TRANSITION = 35`) into `src/vn_engine.hpp` and `src/vn_vm.cpp`.
- Automatically hides the **dialogue textbox and quick bar** during active BG crossfades and transitions (`bg_fade_active_ || trans_active_`).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.17

- Fixed Windows self-updater asset lookup to download and extract `<Game>-Windows-and-PSP.zip` (replacing `<Game>Setup.exe` + `EBOOT.PBP` in place and relaunching automatically).
- Synced launcher `APP_VERSION` to `0.1.17`.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.16

- Customized **Backlog** overlay palette (dark espresso/amber & light `Amber Parchment`), replacing the inherited `euphoria` blue.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.15

- Windows Setup launcher now self-updates in place (downloads `.exe.new`, swaps via `.bat`, and relaunches automatically instead of downloading side-by-side or opening GitHub).
- Synced launcher `APP_VERSION` to `0.1.15`.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.14

- Replaced the inherited `Clinical White` light theme with **`Amber Parchment`** (*Warm candlelit vellum*).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.13

- Added `kMaxSeOggBytes` (`320 KB`) guard before `Mix_LoadWAV()` in `play_se()` / `play_env_se()` to skip oversized SE clips (`921 KB` / `352 KB`) that can stall or OOM the PSP.

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.12

- Updated the **Original** textbox style to match **Maggot Baits PC**: completely frameless floating crisp white text with black outline (no box, no border, no nameplate tab).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.11

- Fixed the 1-frame Auto Mode text flicker when advancing to the next line.
- Added **`Auto: Wait for Voice`** option in Settings (`Display, Fonts & Audio`).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

## v0.1.10

- Fixed `Display Font` override so dialogue fonts work independently of `GUI Font`.
- Dynamic `line_h` scaling and auto-sized choice hint pill for `480×272` PSP fit.
- Customized choice selector palette (amber / espresso).

> **Note:** No copyrighted game files are included. Supply your own PC copy of the game.

---

# Luminous Prohibited Release Notes

## v0.1.3

### Improved
- **Custom Music & SFX player:** replaced the inherited summer landscape with a bespoke themed deck, horizon, orb glow, status pill, and footer for this port.
- **Right-aligned XMB `PIC1.PNG`:** moved all title text, divider, and bunny art to the right so the PSP XMB game icon never covers them.
- **Authentic `PC Original` text box:** replaced *Yosuga no Sora*'s sky-blue strip with a game-accurate **stark clinical steel-white** dialogue box (selectable under **Display & Fonts → Style → PC Original**).
- **Custom theme pair:** replaced *Sora Summer* with **Prohibited Slate / Clinical White** themes and matching live backgrounds.

---

## v0.1.2

### Improved
- **Dynamic word-wrapping choice cards**: synced Milk's auto-wrapping `render_choices()` layout (preserving each game's signature dark palette).
- **Exact choice save/load**: saving right on a decision (`OP_START_SELECT`) now restores the exact choice menu and flags on reload.
- **UTF-8 / Latin-1 polish**: synced `utf8_snap_len()` typewriter clipping and printable Latin-1 support across all 6 Luminous engines.
- **Theme-matched backlog & comment cleanup**: matched backlog cards to each game's palette and cleaned up legacy template comments.

---

## v0.1.1

### Fixed
- **Leftover Saya no Uta references**: updated `start()` prologue ID (`sy00_00` → `yst00140`), `character_dialogue_color()` cast (*Nemu, Kanae, Rin, Rika, Natsuki, Keisuke*), `main.cpp` archive/status copy (`.ypf`), and `BoxColorId::Midnight` label (`Prohibited Slate`).
- **Status pill truncation**: long scenario IDs no longer overflow the top-right status pill.

---

## v0.1.0

First public release of **Luminous Prohibited** — bring your legal PC copy of *euphoria* (YU-RIS `YPF v474`) to **PSP**, **PPSSPP**, **Windows**, and **Linux** with zero copyrighted assets included.

### Added

- **100% pure-Python YU-RIS `YPF v474` / `YSTB` pipeline (`ypf_extract.py`, `ystb_compile.py`, `build_euphoria_data.py`):**
  - Parses all 6 `.ypf` archives (`bn.ypf`, `sn.ypf`, `se.ypf`, `cg.ypf`, `cgsys.ypf`, `vo.ypf`) cleanly and builds a **`~1.1 GB`** PSP/PC pack in **~80 seconds** (zero Mono, zero `ffmpeg`).
  - Compiles all **453 story scenes** (**`34,098` English lines**), `1,749` BGs/Event CGs, `765` flush-bottom RGBA sprites, `21` BGM + `211` SFX `.ogg`, `835` BGM cues (`bgm01..14 -> m01..14`), and `9,446` voices in `voice.pak` (`9,929` voiced cues).
- **Prohibited Slate aesthetic & unified *Luminous Series* XMB art:**
  - Deep obsidian & electric ice-cyan UI, matching text box, choice cards, `Log` pill, `PIC1.PNG` (`480×272`), and `ICON0.PNG` (`144×80`).
  - 3-column Route Flowchart (*Common*, *Heroines*, *Finale* — all `12 / 12` nodes verified).
- **GUI installers for Windows & Linux:**
  - **`LuminousProhibited-Windows-and-PSP.zip`**: `LuminousProhibitedSetup.exe`, `LuminousProhibited.exe` PC player, and PSP `EBOOT.PBP`.
  - **`LuminousProhibitedSetup-x86_64.AppImage`**: self-contained Linux GUI installer + PC player **+ bundled `EBOOT.PBP`** inside `usr/bin/EBOOT.PBP`.
  - Hardened `resolve_install_target()` so a drive labeled `PSP` is never mistaken for the inner `PSP/GAME/` directory.
- **Engine stability:**
  - Includes the `SDL_mutex` voice-thread safety fix, exact `kTotalScriptLines = 34098`, and exact save/load dialogue & flag restoration.
  - Verified full 453-scene headless QA: `SC_OK=453/453`, `FLOW_FAIL=0`, `ADV=34,002`, `VOICED=9,929`, `SAVE_LOAD=1`.
