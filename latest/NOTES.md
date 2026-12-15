# ViceLarp 2.0.0-amd, build `1a711ccc`

**New install:** download `ViceLarp-1a711ccc.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### Saves off the game's thread, stick tuning, your photos

**New**

- Controls, with a controller: a dead zone for each stick (for a worn stick that drifts) and a curve for aiming and for steering (Fine: small moves slower, full tilt as fast as before). Saved into controls.ini with Undo; the game uses them from its next start.
- Runs: what each setting costs on your PC. Every two runs that differ in one setting only (a few minutes each, not compiling, not held at the cap) teach what that setting did to your frame rate, and it is kept after the runs themselves drop off the page. "Learn next" names the big settings not learned yet, to change one at a time.
- Play: your photos. The newest five from photo mode (and share cards), small, under Ready; a click opens one, Open folder the folder. Read only, on a thread of its own.
- Tools, Windows check: hardware-accelerated GPU scheduling (AMD asks for it on with FSR frame generation) and how old the graphics driver is, with a link to the card maker's driver page. Read only.
- Tools, Save backups: a second copy of each backup in a folder you choose, best on another drive, so a dead disk does not take both. The newest copies are kept, as with the first.

**Better**

- F9, Weapons: the aim test range is gone (its teleport, its targets and its corner line), as asked. The aim assist and its four sliders stay as they were.
- Alt-tabbed, the game draws at most 30 frames a second, so the card cools down and the rest of the PC stays quick. That time is left out of the run's figures (frame times, rate on screen, card busy).
- An update or repair that would not fit on the drive says so before it writes a file, with how much room it needs.

**Faster**

- Saving no longer stops the game while the save is written: the game hands it over and goes on, and it is written in the background, in order. When the game quits, it waits for the save first, so the last save is kept.

### Smoother sound, steady night windows

**New**

- Tools, Updates: Go back. Puts back the build before this one (the zip kept in updates\), checked like an update, in two clicks. Your cache, saves and settings stay as they are.

**Fixed**

- Sound decoding moved off the game's own audio thread, which held it up and is heard as crackling while driving. Decoding now runs on its own threads, as on the console (from larp-amd).
- Building windows at night no longer flicker on and off (from larp-amd and LarpCity).
- A save that changes size while it is read is refused, not loaded half-written (LarpCity).
- Two rare sound decoding errors at the loudest steps (a sign flipped, a step counted twice) (LarpCity).
- A map drag let go outside the window stops at the next move.
- Controller haptics come back after the pad reconnects, with no stale frame from before (LarpCity).
- The health heart beside the radar is no longer drawn as part of the radar (LarpCity).
- Two rare GPU crashes: a copy read after its source was let go, and a missing buffer for the ray-tracing index count (LarpCity).
- Upload slots of recording threads that end are given back.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `1a711ccc` | `ViceLarp-1a711ccc-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `1a711ccc` (CI) | `ViceLarp-1a711ccc-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-1a711ccc.zip` SHA-256: `352a270b65b5dbab8c5b71582e0d6f0de2da4b5f7b9fcb05365a83886e6ded8c`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-1a711ccc.zip -Algorithm SHA256`.

