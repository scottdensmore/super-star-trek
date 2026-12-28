<div align="center">

![Super Star Trek](docs/images/super-star-trek-hero.png)

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║  ★  S T A R F L E E T   T A C T I C A L   C O M M A N D   T E R M I N A L  ★ ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║     ____  _   _ ____  _____ ____    ____ _____  _    ____                    ║
║    / ___|| | | |  _ \| ____|  _ \  / ___|_   _|/ \  |  _ \                   ║
║    \___ \| | | | |_) |  _| | |_) | \___ \ | | / _ \ | |_) |                  ║
║     ___) | |_| |  __/| |___|  _ <   ___) || |/ ___ \|  _ <                   ║
║    |____/ \___/|_|   |_____|_| \_\ |____/ |_/_/   \_\_| \_\                  ║
║                       _____ ____  _____ _  __                                ║
║                      |_   _|  _ \| ____| |/ /                                ║
║                        | | | |_) |  _| | ' /                                 ║
║                        | | |  _ <| |___| . \                                 ║
║                        |_| |_| \_\_____|_|\_\                                ║
║                                                                              ║
║                      ______________________                                  ║
║                     /=======/   ____---==='      .  *        .               ║
║                    '-----==='  /    \==================================.     ║
║               *               | (==) |   U.S.S. ENTERPRISE  NCC-1701   |     ║
║                         .      \____/=================================='     ║
║                                   \  \        .                *             ║
║                     .              \  \________________                      ║
║                                    |==================/                      ║
║                                                                              ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  [SYS: ONLINE]   [STARDATE: 1978.2026]   [GRID: 80x24]   [STATUS: COND RED]  ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

### **1978 Mainframe Strategy. Rebuilt for the Modern Terminal.**

[![Rust stable](https://img.shields.io/badge/Rust-stable-DEA584?style=flat-square&logo=rust)](https://www.rust-lang.org)
[![80x24 TUI](https://img.shields.io/badge/TUI-80%C3%9724_Elm--style_console-FF69B4?style=flat-square)](./crates/sst-tui)
[![C17 / Ncurses](https://img.shields.io/badge/Classic_Edition-C17_%2B_ncurses-A8B9CC?style=flat-square)](./c)
[![WebAssembly](https://img.shields.io/badge/Target-WASM_CRT_Browser-654FF0?style=flat-square)](./web)
[![License: MIT / Public Domain](https://img.shields.io/badge/License-Public_Domain_%2F_MIT-2EA44F?style=flat-square)](#-license--heritage)

**[Quick Start](#-60-second-flight-check-quick-start)** •
**[Bridge Tour](#-step-onto-the-bridge)** •
**[Tactical Features](#-tactical-systems--features)** •
**[Scenarios & Campaign](#-tactical-scenarios--patrol-tours)** •
**[Flight Controls](#-bridge-controls--command-reference)** •
**[Installation](#-installation)**

</div>

---

## `>> INCOMING SUBSPACE TRANSMISSION // PRIORITY ONE`

```text
FROM:     STARFLEET COMMAND — SECTOR 001
TO:       CAPTAIN, U.S.S. ENTERPRISE (NCC-1701)
SUBJECT:  GENERAL ORDER 1 — QUADRANT DEFENSE DIRECTIVE
──────────────────────────────────────────────────────────────────────────────
Klingon battlecruisers, cloaked Romulan warbirds, and Tholian web-spinners are
massing across an 8×8 galactic grid. Your mission: chart unknown quadrants,
manage finite dilithium energy reserves, defend Federation starbases, and
eliminate all hostile warships before time runs out.
──────────────────────────────────────────────────────────────────────────────
```

**Super Star Trek** is an authentic, supercharged reimagining of the legendary 1978 BASIC computer game popularized by David H. Ahl's *BASIC Computer Games*.

Whether you want a **state-of-the-art 80×24 interactive terminal dashboard** with real-time ASCII weapon animations and procedural retro audio, a **multi-sector Starfleet career campaign**, or the **pure 1978 teletype printing-terminal experience** of the classic C edition, the modern console ships as a single self-contained Rust binary.

---

## `>> STEP ONTO THE BRIDGE`

### 1. Live 80×24 Tactical Command Console
Every metric you need to survive—Short-Range Sector Grid, Dilithium Energy & Shield Gauges, Subsystem Health, Adjacent Quadrant Radar (`±1`), and an Interactive Command Prompt—at a single glance:

```text
 ★ SUPER STAR TREK ★  USS ENTERPRISE NCC-1701              [Theme: MODERN (F2)] 
┌─────────────────────────────────┐╭─────────────────────────────────────────╮  
│  1   2   3   4   5   6   7   8  ││ CONDITION GREEN   LOC: Q[3,4] S[2,6]    │  
│1  .  --- ---  .   .   .   .   . ││ Stardate: 2508.0   Time Remaining: 30.0 │  
│2  .   .   .   .   .  <E>  .   . ││ Energy:   [██████████] 5000/5000        │  
│3  .   .   .   .   .   .   .   . ││ Shields:  [░░░░░░░░░░]    0/2500        │  
│4  .   .   .   .   .   .   .   . ││ Torpedoes: [TORP: 10/10]   🔊 80%       │  
│5  .   .   .   .   .   .   .   . ││ SUBSYSTEM REPAIR STATUS:                │  
│6  .   .  +K+  .   .   .   .   . ││ Warp:      OK  Tubes:             OK    │  
│7  .   .   .   .   .   .   .   . ││ SRS:       OK  Damage Control:    OK    │  
│8  .   .   .   .   .   .   .   . ││ LRS:       OK  Shields:           OK    │  
└─────────────────────────────────┘│ Phasers:   OK  Computer:          OK    │  
                                   │ RADAR (±1) [K-B-S]:  3    4    5        │  
                                   │   2   008  004  006                     │  
                                   │   3   007 <006> 008                     │  
                                   │   4   005  008  004                     │  
                                   ╰─────────────────────────────────────────╯  
╭──────────────────────────────────────────────────────────────────────────────╮
│ > Phaser banks discharged: 412 units hit Klingon at [6,3]                    │
│ > Klingon shields buckled — vessel destroyed!                                │
│ Super Star Trek — Tactical Display Online                                    │
│ Type 'help' for commands, 'quit' to exit, F2 to cycle themes                 │
│ COMMAND> tor 6 3█                                                            │
╰──────────────────────────────────────────────────────────────────────────────╯
```

### 2. Interactive Subsystem Cutaways & Tactical Target Lock
Pop open full-screen overlay modals without losing bridge awareness. Inspect your ship's hull in the **Damage Control Schematic (`D`)**, lock weapons with the **Tactical Target Lock HUD (`T`)**, or plot warp vectors on the **Galactic Star Chart (`C`)**:

```text
┌─DAMAGE CONTROL SCHEMATIC───────────────────────────────────────┐
│ USS ENTERPRISE  NCC-1701                ALERT STATUS: GREEN    │
│                                                                │
│          .---[SRS: OK]---.              [LRS: OK]              │
│         /    [COMP: 2.1]  \             [PHAS: OK]             │
│        |   (=) Saucer      |===[TUB: 1.4]===.                  │
│         \     Bridge      /                 |                  │
│          '---[SHL: OK]---'                  |                  │
│                   \                         |                  │
│                    \===[DAM: OK]======[WARP: OK]               │
│                                                                │
│ SUBSYSTEM          STATUS    IN-FLIGHT  DOCKED  EFFECT         │
│ Photon Tubes       DAMAGED     1.4 SD    0.3 SD  Tubes Locked  │
│ Library Computer   OFFLINE     2.1 SD    0.5 SD  No Chart/Nav  │
│                                                                │
│ Dock at starbase for accelerated 4x damage repair.             │
│ [ESC / ENTER / Q / D] Dismiss Damage Schematic                 │
└────────────────────────────────────────────────────────────────┘
```

---

## `>> TACTICAL SYSTEMS & FEATURES`

```text
┌──────────────────────────────────────┬──────────────────────────────────────┐
│  [01] REAL-TIME ASCII FX ENGINE      │  [02] RETRO & LCARS VISUAL THEMES    │
│  • Torpedo flight paths (· → o → O)  │  • MODERN: High-contrast tactical    │
│  • 3-frame blast shockwaves (#*#)    │  • LCARS: 24th-century Starfleet UI  │
│  • Directional phaser raycasts       │  • CRT: Vintage amber phosphor glow  │
│  • Condition Red klaxon pulse        │  • Auto/Dark/Light luminance sensing │
│  • Instant zero-lag key-skip         │  • Switch live anytime with [F2]     │
├──────────────────────────────────────┼──────────────────────────────────────┤
│  [03] PROCEDURAL SYNTH AUDIO         │  [04] MOUSE + KEYBOARD PRECISION     │
│  • Built-in PCM wave synthesizer     │  • Click any sector to inspect/lock  │
│  • Retro phasers, torpedoes & alerts │  • Double-click empty space to warp  │
│  • Terminal bell & visual flash mode │  • Fuzzy Command Palette ([/] / ^P)  │
│  • Live mute [M] & volume controls   │  • Full Vi (HJKL) & arrow navigation │
└──────────────────────────────────────┴──────────────────────────────────────┘
```

### Deep Simulation & Expanded Threat Matrix
* **Multi-Faction Adversaries (`--adversaries` / `-a`):**
  * **Klingon Wolf-Packs:** Coordinated fleet maneuvers, flagship commanders, and optional tactical cloaking (`--klingon-cloak`).
  * **Romulan Warbirds:** Ambush predators that strike from behind a cloaking device and launch high-yield homing **Plasma Torpedoes**.
  * **Tholian Web Spinners:** Fast crystalline vessels that weave impassable **Energy Webs** across sector lanes to trap the *Enterprise*.
* **Volatile Spatial Anomalies (`--anomalies`):** Navigate ion storms, sensor-blinding nebulae, gravitic mines, and radiation hazards.
* **Two-Tier Sensor Degradation:** Partial SRS/LRS damage introduces realistic telemetry noise and signal dropouts before total subsystem failure.
* **Starfleet Hall of Fame (`H`):** Earn official Starfleet rank commissions, detailed post-mission efficiency breakdowns, and persistent high-score leaderboards.
* **Starfleet Technical Manual (`F1` / `?`):** Built-in 8-chapter interactive codex covering flight math, weapon decay formulas, subsystem mechanics, and tactical cheatsheets.

---

## `>> TACTICAL SCENARIOS & PATROL TOURS`

Want more than a standard skirmish? Launch curated Starfleet Academy simulations or embark on a multi-sector career tour:

### Starfleet Career & Patrol Tour (`sst --tour`)
Progress through **4 escalating campaign sectors** (*Neutral Zone Patrol* $\to$ *Border Outpost Defense* $\to$ *Commander Decapitation* $\to$ *Invasion Fleet Interception*). Between sectors, dock at **Starbase 01 Drydock** to spend requisition bounties on **3-tier starship refits**:
* **Dilithium Core Tuning:** Boost max reactor capacity up to `4,500` units.
* **Reinforced Deflectors:** Cut shield absorption drain by up to `45%`.
* **High-Yield Torpedoes:** Increase antimatter warhead damage by up to `+75%`.
* **Auxiliary Torpedo Magazine:** Expand forward ordnance bays up to `22` torpedoes.
* **Subspace Sensor Matrix:** Reveal cloaked silhouettes and auto-scan upon quadrant entry.
* **Automated Repair Bots:** Deploy micro-drones for passive hull repair during warp transit.

### Curated Tactical Scenarios (`sst --scenario <id>`)
| Scenario ID | Simulation Name | Difficulty | Tactical Briefing |
| :--- | :--- | :---: | :--- |
| `kobayashi-maru` | **Kobayashi Maru** | `EXTREME` | *The Unwinnable Simulation.* Rescue a crippled neutronic fuel carrier in the Klingon Neutral Zone against overwhelming waves. |
| `mutara-nebula` | **Mutara Nebula** | `HARD` | *Blind Tactical Duel.* Hunt a rogue Klingon Super-Commander inside an ionized gas cloud with shields disabled and sensors blinded. |
| `starbase-siege` | **Starbase Under Siege** | `CHALLENGE` | *Defend Starbase 12.* Intercept a coordinated Klingon strike fleet bombarding Starbase 12 before its orbital shields collapse. |

---

## `>> 60-SECOND FLIGHT CHECK (QUICK START)`

```bash
# 0. Install the stable Rust toolchain (https://rustup.rs) if you have not already
rustup toolchain install stable

# 1. Launch the modern interactive TUI bridge console
cargo run --release

# 2. Launch with CRT amber phosphor theme, all enemy factions, and anomalies
cargo run --release -- --theme crt --adversaries --anomalies

# 3. Embark on the multi-sector Starfleet Patrol Tour campaign
cargo run --release -- --tour

# 4. Face the infamous Kobayashi Maru no-win simulation
cargo run --release -- --scenario kobayashi-maru

# 5. Print the plain-text teletype mission banner and opening ship status
cargo run --release -- --classic
```

---

## `>> INSTALLATION`

### Prebuilt Downloads (macOS / Linux / Windows)
Every [release](https://github.com/scottdensmore/super-star-trek/releases/latest) ships a ready-to-run `sst` binary for each platform, packaged with this README, the license and the original 1978 manual (`sst.doc`). Archives are named `super-star-trek-<version>-<os>-<arch>`:

| Platform | x86_64 | aarch64 (ARM64) |
| :--- | :--- | :--- |
| macOS | `super-star-trek-<version>-macos-x86_64.tar.gz` | `super-star-trek-<version>-macos-aarch64.tar.gz` |
| Linux (glibc) | `super-star-trek-<version>-linux-x86_64.tar.gz` | `super-star-trek-<version>-linux-aarch64.tar.gz` |
| Windows | `super-star-trek-<version>-windows-x86_64.zip` | `super-star-trek-<version>-windows-aarch64.zip` |

```bash
# macOS / Linux: download from the latest release, verify, unpack and run
tar -xzf super-star-trek-<version>-linux-x86_64.tar.gz
cd super-star-trek-<version>-linux-x86_64 && ./sst --version
```
`SHA256SUMS.txt` on the release page lists the checksum of every file (`shasum -a 256 -c SHA256SUMS.txt --ignore-missing`). The macOS binaries are not notarized; if Gatekeeper blocks the first launch, run `xattr -d com.apple.quarantine ./sst`.

Debian/Ubuntu and Fedora/RHEL packages are attached to the release as well:
```bash
sudo dpkg -i super-star-trek-<version>-linux-x86_64.deb    # or ...-linux-aarch64.deb
sudo rpm -i super-star-trek-<version>-linux-x86_64.rpm     # or ...-linux-aarch64.rpm
```
The browser edition is attached as `super-star-trek-<version>-wasm.tar.gz` / `.zip` (serve the unpacked directory with any static web server).

### From Source with Cargo (macOS / Linux / Windows)
Requires a stable [Rust toolchain](https://rustup.rs):
```bash
cargo install --locked --git https://github.com/scottdensmore/super-star-trek super-star-trek
sst --version
```
Or from a local checkout: `cargo install --locked --path crates/sst`.

### WebAssembly CRT Browser Edition
Play inside a retro CRT browser monitor! Build the module with [`wasm-bindgen`](https://github.com/rustwasm/wasm-bindgen) (the CLI version must match the `wasm-bindgen` crate in `Cargo.lock`) and serve the static files:
```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130 --locked
./scripts/build-wasm.sh                 # writes web/pkg/
python3 -m http.server 8080 --directory web
```
`./scripts/package-wasm.sh` produces a distributable `super-star-trek_<version>_wasm.tar.gz` / `.zip` in `build/dist/`.

---

## `>> DEVELOPMENT`

The game is a Cargo workspace:

| Crate | Role |
| :--- | :--- |
| `crates/sst-engine` | Pure game engine: galaxy generation, combat, factions, anomalies, scenarios, Patrol Tour, scoring, save files and the command parser. No terminal I/O. |
| `crates/sst-tuikit` | Terminal toolkit: styled layout and colour-profile rendering, an Elm-style program runtime, text input and fuzzy list widgets. |
| `crates/sst-tui` | The bridge console: themes, ASCII FX animations, modals, and the root model. |
| `crates/sst-audio` | Procedural PCM synthesizer, native OS playback and terminal-bell fallback. |
| `crates/sst` | The `sst` binary and command-line interface. |
| `crates/sst-wasm` | WebAssembly bridge for the browser edition in `web/`. |

```bash
cargo build --release
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt --all -- --check
bash scripts/test-wasm-journeys.sh   # WebAssembly build + Node.js journeys
```

Gameplay is fully deterministic for a given `--seed`. The test suite replays recorded reference transcripts in `testdata/` (engine games, rendered console frames, browser sessions, CLI output and synthesized audio) byte for byte, so any behavioural change shows up as a failing test. Intentional changes are re-recorded case by case and listed in [`testdata/README.md`](testdata/README.md).

### Releasing
Bump `version` under `[workspace.package]` in `Cargo.toml`, then push a matching tag (`git tag v2.1.0 && git push origin v2.1.0`). The [Release workflow](.github/workflows/release.yml) tests, builds the six platform archives, the `.deb`/`.rpm` packages and the WebAssembly bundle, and publishes them with `SHA256SUMS.txt` as a GitHub Release. Running the workflow manually on a branch builds the same files as workflow artifacts without publishing. To package a local build into `dist/`: `cargo build --release --locked -p super-star-trek && bash scripts/package-release.sh host <version>`.

---

## `>> BRIDGE CONTROLS & COMMAND REFERENCE`

### Global Bridge Hotkeys
*(Active when the command prompt is empty, or everywhere for Function/Ctrl keys)*

| Keybinding | Bridge System / Action |
| :--- | :--- |
| `F1` or `?` | **Starfleet Technical Manual & Codex** (8-chapter interactive guide) |
| `F2` | **Cycle Visual Theme** (`MODERN` $\to$ `LCARS` $\to$ `CRT`) |
| `Ctrl+T` | **Cycle Luminance Mode** (`Auto` $\to$ `Dark` $\to$ `Light`) |
| `T` | **Tactical Target Lock HUD** (Auto-compute bearings, hit probability & fire) |
| `C` or `Ctrl+G` | **Interactive Galactic Star Chart** (8×8 map, fog-of-war & one-key warp) |
| `D` or `Ctrl+D` | **Damage Control Schematic** (ASCII starship cutaway & repair ETAs) |
| `H` or `Ctrl+H` | **Starfleet Hall of Fame** (Live score breakdown & persistent leaderboard) |
| `O` | **Tactical Options Modal** (Difficulty, audio, animation speed & rules) |
| `/` or `Ctrl+P` | **Interactive Command Palette** (Search and trigger any ship command) |
| `Ctrl+O` | **Save / Thaw Mission Browser** (Inspect and load saved missions) |
| `M` or `Ctrl+S` | **Toggle Retro Audio Synthesizer** (Mute / unmute procedural sound FX) |
| `Mouse Click` | **Select Sector / Lock Hostile Target** (Double-click empty sector to move) |
| `Esc` / `Ctrl+C` | **Dismiss Modal / Clear Input / Emergency Exit** |

### Command Prompt Lexicon
Type classic or modern commands directly into the `COMMAND>` bar at the bottom of the screen:

| Command | Syntax & Examples | Tactical Action |
| :--- | :--- | :--- |
| **`nav`** | `nav <r> <c>` · `nav q <r> <c> [w]` · `nav <course> <warp>` | Engage impulse/warp drive to sector `[r,c]`, quadrant `[r,c]`, or along a vector. |
| **`tor`** | `tor <r> <c>` · `tor <angle>` · `tor c <1-9>` | Launch a photon torpedo at sector `[r,c]` or along a directional heading. |
| **`pha`** | `pha <energy>` · `pha <energy> <r> <c>` | Discharge phaser banks (auto-split across hostiles or focused on `[r,c]`). |
| **`she`** | `she <amount>` (e.g. `she 500`, `she -200`) | Transfer dilithium energy between main reactor and deflector shields. |
| **`doc`** | `doc` / `dock` | Dock with an adjacent Starbase (`>!<`) for full energy, torpedoes & 4× repair. |
| **`lrscan`** | `lrscan` | Execute a Long-Range Sensor scan of the 3×3 surrounding quadrants. |
| **`srscan`** | `srscan` | Refresh Short-Range Sensor telemetry of the current quadrant. |
| **`target`** | `target` | Open the Tactical Target Lock HUD for computer-assisted weapons firing. |
| **`chart`** | `chart` / `map` | Open the interactive Galactic Star Chart & Warp Planner. |
| **`dam`** | `dam` / `damage` | Open the ASCII Starship Damage Control Schematic. |
| **`scenarios`**| `scenarios` / `scen` | Open the Starfleet Tactical Simulator to launch a challenge scenario. |
| **`tour`** | `tour` / `orders` | Display current Starfleet Patrol Tour sector briefing, bounty & objectives. |
| **`saves`** | `saves` · `thaw <file>` · `freeze <file>` | Open the Save Browser or load/save mission states directly. |
| **`theme`** | `theme <modern\|lcars\|crt>` · `color <auto\|dark\|light>` | Switch visual console aesthetic or color luminance mode. |
| **`anim`** | `anim <off\|fast\|normal\|cinematic>` | Adjust real-time weapon and alert animation speed. |
| **`help`** | `help [nav\|tor\|pha\|she\|doc\|chart\|saves\|opts]` | Open context-sensitive Starfleet Technical Manual chapters. |

### Command-Line Launch Flags
```text
Usage: sst [flags]

  --classic               Print the teletype mission banner and ship status, then exit
  --theme <name>          Initial visual theme: modern (default), lcars, crt
  --mode <mode>           Color luminance mode: auto (default), dark, light
  --difficulty <level>    Profile: casual, normal (default), hardcore, nightmare, expert, emeritus
  --tour / --campaign     Launch Starfleet Career & Campaign (Patrol Tour) mode
  --scenario, -s <id>     Launch tactical scenario (kobayashi-maru, mutara-nebula, starbase-siege)
  --list-scenarios        Display all registered tactical scenarios and exit
  --adversaries, -a       Enable Romulan and Tholian adversary factions in standard games
  --anomalies             Enable spatial anomalies & environmental hazards
  --no-anomalies          Disable spatial anomalies (overrides the difficulty profile)
  --klingon-cloak         Enable Klingon commander tactical cloaking
  --surveillance <mode>   Starbase network coverage: full, classic, local, blackout
  --sensor-degradation    Enable two-tier sensor damage degradation curve (default: true)
  --repair-multiplier <f> Subsystem repair duration multiplier (default: 1.0)
  --sound / --no-sound    Enable or disable procedural retro audio FX (default: enabled)
  --volume <0-100>        Set audio synthesizer playback volume
  --mute                  Mute all audio playback
  --audio-mode <mode>     Audio backend: auto, native, bell, off
  --seed <int>            Fixed PRNG seed for reproducible galaxies (0 = random)
  --version, -v           Print version telemetry and exit
```

---

## `>> CLASSIC C17 & NCURSES HERITAGE EDITION`

For purists and retro-computing historians, the original C implementation and two-panel `ncurses` terminal interface are preserved in the [`c/`](./c) directory.

### Requirements
* C17 compiler (`gcc` or `clang`)
* CMake `3.21+`
* `libncurses-dev` (Linux) or system `ncurses` (macOS)

### Build & Run
```bash
cmake --preset debug           # or 'release'
cmake --build --preset debug

# Run classic scrolling teletype C edition
./build/debug/c/sst

# Run classic curses two-panel full-screen mode (requires 72×24+ terminal)
./build/debug/c/sst -t
```

### Run Verification Suite
```bash
ctest --preset debug
bash c/tests/golden.sh ./build/debug/c/sst
```

---

## History

Bob Leedom created Super Star Trek in 1974 on a Data General Nova 800 minicomputer at Westinghouse Electric, expanding Mike Mayfield and David H. Ahl's earlier Star Trek game with three-letter commands, named galaxy quadrants, and moving Klingon ships.

David H. Ahl later featured Super Star Trek in BASIC Computer Games (1978), making it one of the most widely played early mainframe and microcomputer strategy games.

### Sources

- [Wikipedia — Star Trek (1971 video game)](https://en.wikipedia.org/wiki/Star_Trek_%281971_video_game%29)
- [Wikipedia — BASIC Computer Games](https://en.wikipedia.org/wiki/BASIC_Computer_Games)

---

## `>> LICENSE & HERITAGE`

Released under **Public Domain / MIT** (see [`LICENSE`](LICENSE)).

Inspired by the original 1971–1978 **Star Trek** / **Super Star Trek** mainframe games by Mike Mayfield, Bob Leedom, and David H. Ahl (*BASIC Computer Games*, 1978), and Tom Almy's C port. Re-engineered for modern terminals in Rust.

<div align="center">

```text
══════════════════════════════════════════════════════════════════════════════
       "Second star to the right, and straight on 'til morning."
                        [ END OF TRANSMISSION ]
══════════════════════════════════════════════════════════════════════════════
```

</div>
