# ViceLarp

An AMD-tuned build of the LarpCity compatibility layer (`bin\larp.exe`), with its own launcher (`ViceLarp.exe`) that
sets it up, keeps it up to date and shows how each run went. This page holds the release zips, their notes and their
complete source; there is nothing to build here.

**Get the newest build:** open [`latest/`](latest), download `ViceLarp-<commit>.zip` (open the file, then *Download raw
file*), unzip it over your Larp folder and start `ViceLarp.exe`. What changed is in [`latest/NOTES.md`](latest/NOTES.md).

ViceLarp is only published here. A "PC installer" `.exe` found anywhere else is not from this project.

## What it does

**Sets itself up**
- Picks settings for your card's memory and your screen's refresh rate, with a sign on every option saying whether it
  suits this PC, and why.
- The Ready check says what is missing before you play. *Get it* fetches Microsoft's Direct3D 12 runtime and AMD's FSR
  runtime, each file checked against a pinned SHA-256.
- Prepares the shaders before you play, and again after a driver update, so the first minutes don't stutter as much.

**Made for AMD Radeon**
- Fixes for RX 9000 (RDNA 4) cards, defaults tuned for RX 9000 and RX 7000, and Ryzen-aware thread placement.
- AMD FSR 4 upscaling and FSR frame generation; MVFG, the layer's own frame generator, goes up to 6x on any card.
- Frame-rate caps past 60, up to uncapped, with a warning when frame generation makes more frames than your screen
  shows.
- Ray tracing on by default. NVIDIA and other cards get their own defaults.

**Shows how a run went**
- When the game closes, the Play page shows the run's average fps, 1% low and frame-time spikes.
- The Runs page keeps your last eight runs: compare any two, see what each setting cost on your own PC and where frame
  time goes.
- *Find my best settings* climbs to the sharpest render size that holds your frame rate, from your own benchmarks.
- *Test my PC* runs the in-game benchmark once and writes one report to share, with personal details taken out.

**Keeps your game safe**
- Backs up your saves before every start; Tools, Save backups lists them and puts any one back.
- Safe mode starts without mods, and *Find the mod that crashes* narrows it down for you.
- *Repair install* checks every file of the build against its list and puts back any that is missing or damaged.

**Mods and menus**
- A mod library with a sign on each mod: every one is unpacked into a sandbox copy and scanned before it is marked.
- In game: GG Engine (F11), GG Mod (F9), the Kerosene menu (F3) and the settings menu (F10).
- The layer's own menus come in English, Arabic and other languages. The launcher has two looks: Glass and Classic.

## What you need

- 64-bit Windows 11.
- A working LarpCity folder (the one that holds `bin\`, `cache\`, `data\` and `controls.ini`) and your own copy of the
  game. The game is not here and never will be.
- Any recent graphics card; the defaults are tuned for AMD Radeon RX 9000 and RX 7000.

## Install

1. Download `latest/ViceLarp-<commit>.zip` and check it (see *Is it safe?* below).
2. Unzip it over your Larp folder. Your `cache\` and `data\` folders stay: shaders, saves and settings are kept.
3. Start `ViceLarp.exe`, not as Administrator. On the Play page, pick the game folder, follow the Ready check, then
   press Play.

The first start after an update that changes the shader translator compiles shaders again, so that run stutters more;
the Runs page marks it *Compile run* and never compares it with a normal one.

## Updating

Already have ViceLarp? You don't need this page: the launcher checks it by itself (Tools, Updates). When a newer build
is here, it downloads the zip into `updates\` in your Larp folder, checks it by size and SHA-256, shows what changed and
offers it; nothing is installed until you click. "New builds on GitHub" in the same card sets it to check and download,
check only, or off.

An update checks every file against the zip's own list first, then swaps in only the files that changed. If one file
can't be replaced, every file is put back and the launcher says which one and why. Your `cache\`, `data\`, saves, logs
and settings are never in a package and never touched.

## Is it safe?

- Every zip here was built by GitHub Actions, and each build's complete source sits beside it in `latest/`.
- `SHA256SUMS.txt` lists the SHA-256 of every file in `latest/`, and every file inside the zip is listed with its own
  SHA-256 in `manifest.sha256`.
- Check a download yourself in PowerShell, then compare it with the zip's line in `SHA256SUMS.txt`:
  `Get-FileHash .\ViceLarp-<commit>.zip -Algorithm SHA256`.
- Hardware readings (card, clocks, temperatures) are read only: the launcher never changes a fan, clock or voltage.
  It switches the Windows power plan only if you pick *High performance while playing*, and puts yours back after.

## If something goes wrong

- The game won't start, or crashes with mods: use **Safe mode** on the Play page, then *Find the mod that crashes*.
- Files look damaged after a crash or an antivirus scan: Tools, **Repair install**.
- The game ends with an error: the logs are zipped into `Larp\logs\` for a report. Look through the zip before you share
  it.
- Something broke after an update: an older build's zip is in this repository's history (the commits that changed
  `latest/`); *Choose a zip...* in Tools, Updates installs any of them.

## What `latest/` holds

| File | What it is |
|---|---|
| `ViceLarp-<commit>.zip` | The build. Every file in it is listed with its SHA-256 in its own `manifest.sha256`. |
| `build.txt` | Which build the zip is (version, commit, time). The launcher reads this before downloading anything. |
| `release.txt` | The zip's name and size, for the launcher. |
| `NOTES.md` | What changed, and which program in the zip was built from which commit. |
| `SHA256SUMS.txt` | The SHA-256 of every file in the folder. |
| `ViceLarp-<commit>-source.tar.gz` | ViceLarp's complete source at a commit: one for each commit a program in the zip was built from. |
| `nocrashcam-<commit>-source.tar.gz` | The source of the bundled nocrashcam mod, at the commit it was built from. |

Earlier builds, each with its source, stay in this repository's history. A build published on the Releases page
instead is read by the launcher too; it takes whichever is newer.

## Licences and credits

ViceLarp is free software under the GNU General Public License, version 3 or later; the zip carries the licence as
`LICENSE.txt`, and `SOURCE.txt` says where everything's source is. The other programs and files in the zip keep their own
licences, each shipped beside them: nocrashcam (GPL-3.0-only), Kerosene with ViceLarp's fixes (MIT), and the fonts in
`fonts\` (SIL Open Font License).

ViceLarp is built on LarpCity and on work by many others; every author is credited in `README-ViceLarp.txt` in the zip
and in the source archive. Not affiliated with or endorsed by the game's publisher, AMD or NVIDIA.
