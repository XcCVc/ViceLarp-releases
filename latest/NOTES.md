# ViceLarp 2.0.0-amd, build `4a9c060d`

**New install:** download `ViceLarp-4a9c060d.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### A living window, Leonida Menu, mod signs

**New**

- Glass: the window's background is alive. Aurora, a neon grid and the city's lights follow the time of day and lean with the pointer.
- Glass sidebar: a glass dock that slides between pages and casts its shadow on the page, with a tip in its free room.
- Play: a dashboard with your play time in 3D, lit by the sun or the night, with Resume and your recent runs.
- Welcome back: a short reel with your name, lit by the window's lights, and a tip each time.
- Tools > Problems: one zip of your logs with your name, paths and email taken out, ready to send.
- Mods: each library mod carries a sign from a scan in a copy sandbox: Checked, Warning, Tool, Nothing to install or Not tested. Point at the sign for what was found.
- Leonida Menu (its own DLL in mods): opens on Pause, not F4, so it never clashes with Kerosene or the overlay. Numpad 7, 1 and 5 (Num Lock on) stand in for Home, End and F2. Its menu text still says F4.

**Fixed**

- A black screen on some world loads (upstream fix).

**Faster**

- The game starts faster (upstream fix).
- A check the renderer makes many times a frame no longer slows down as more threads make it.

### Glass on every page, aim assist tuning

**New**

- Every page in the Glass look now has grouped rows with icons and status chips: Mods, Runs, Graphics, Controls, Tools, Language, About.
- Runs: compare two runs side by side, with the change in each figure and the switches that differed.
- Tools > This PC: a small live graph beside each reading.
- F9 > Weapons: separate sliders for aim slowdown, aim pull and assist range, live as you move them.
- F9 > Weapons: "Go to aim test range" to try aim assist on still targets, and "Leave test range" to go back where you were.

**Better**

- The updater is now tested with real ViceLarp builds: your settings, saves, cache, logs and mods stay exactly as they were.

### A new look: Glass

**New**

- Glass: a new look with a sidebar, grouped settings and a night skyline on Play. Classic (the orange and black look) is one click away at the bottom of the sidebar, under Look.
- A new welcome that comes down into the skyline. Click or press a key to skip it; Reduce motion turns it into a fade.
- Graphics: eight performance profiles in one step, with Undo, and a suggestion for this PC's card and display.
- Tools > This PC: the card's memory, temperature, fan and clocks where Windows reports them. Read only: nothing is ever changed.
- Controls: what each key does on foot and at the wheel.

**Faster**

- Kerosene (F3): fixes for small hitches every second or two, from Kerosene 0.11.1.

### New GG menus, mods from inside the game, aim assist

**New**

- GG Mod (F9) and GG Engine (F11) are a side panel now, in the launcher's look, so the game stays in view. Full page names, more rows.
- F9 > Mods: turn a mod on or off, or add one from the extras folder, while you play. The change happens at the next start.
- F9 > Weapons: aim assist for mouse and keyboard (slowdown near a target, soft pull). Off unless you turn it on.
- F9 > Realism: recoil, weapon sway, health regeneration, harder falls, damage affects driving. All off unless you turn them on.

**Fixed**

- A mouse button whose release was lost no longer stays held.
- A replacement pipeline the driver refused is made again.

**Better**

- The 5-second log line says how many pipelines were made in play and how long draws waited for them.

### Signs on every option, mods on trial, freezes on record

**New**

- Every option carries a sign for this PC: Highly recommended, Recommended, Depends, Optional or Not important. Click a sign for why, what it costs and a drawn example.
- Mods rows show the GitHub page, the last update and a warning where one applies. A new mod installs on trial: a checkpoint is taken first, and a crash on the next run takes the mod out again.
- Freezes are written to logs\freezes.txt with what ran around each long frame, and the Runs page groups the causes.
- A short welcome as the window opens. Reduce motion turns it off.

**Better**

- Frame generation says what really runs: FSR makes 2x; MVFG makes up to 6x. The Play line shows cap x multiplier.
- What you change in F10 while playing shows in the launcher afterwards.
- The mark is redrawn for small sizes.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `4a9c060d` | `ViceLarp-4a9c060d-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `4a9c060d` (CI) | `ViceLarp-4a9c060d-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-4a9c060d.zip` SHA-256: `25e07c04f8743f3b63da68e5a3467365326aade3d28da3ad363f89f225aca95b`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-4a9c060d.zip -Algorithm SHA256`.

