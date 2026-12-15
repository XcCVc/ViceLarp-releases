# ViceLarp 2.0.0-amd, build `2d1042da`

**New install:** download `ViceLarp-2d1042da.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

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

### WASD driving comes back

**Fixed**

- Vehicles drive with W / S again. Older versions could switch keyboard driving off on their own (in a key layout they read as Custom, or with one press of Space on its row in F10) and it stayed off, so only the mouse buttons drove. It is on again unless you use Modern PC or switch it off yourself, and resetting the controls brings it back.
- W / S keep gas and brake when the game reports the weapon wheel as open while you hold no wheel key.
- A diagonal mouse movement is no longer split over two frames.

**Better**

- F10 > Controls > Keyboard driving says what W / S do right now, and F5 shows the same line when you press it.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `2d1042da` | `ViceLarp-2d1042da-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `2d1042da` (CI) | `ViceLarp-2d1042da-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-2d1042da.zip` SHA-256: `50143854609e2cfcce123f5afe363406e7d6714cf02d9b1efb24a399ebed1ba7`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-2d1042da.zip -Algorithm SHA256`.

