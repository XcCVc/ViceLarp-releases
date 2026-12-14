# ViceLarp 2.0.0-amd, build `ac4198e0`

**New install:** download `ViceLarp-ac4198e0.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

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

### Skip missions, and controls that stay yours

**New**

- Mission Skipper, an addon for Kerosene: F3 > Addons > Mission Skipper marks a story mission on offer as completed and moves the story on. Your saves are copied and checked before every skip, and Restore-Mission-Skip-Backup.cmd puts a copy back. A mission already running has to be quit first. Add it on the Mods page. It is new and has not been played with yet.
- F10 > Controls has a Map row, so the map can have its own key.
- A ready key layout where R reloads, E interacts and the left mouse button punches when unarmed: docs/controls.r-reload.ini in the source.

**Fixed**

- Driving with WASD and the aircraft keys no longer stay off after one stray press of F5: its on-foot keys end when you leave the vehicle.
- Your own key layout is kept when you try a controls preset or reset the controls; the Custom profile brings it back. Before, it was lost.

### More shader and runtime fixes from the main larp project

**Fixed**

- Shader translation: two more console instruction forms are read (operandless VOP1, the VOP3 CMPX execution mask), a constant given to a 64-bit float is read as a double, and a value one lane wrote is no longer taken as the same for the whole wave.
- A title id written as 0x... or with spaces is read right, a switch whose value is not text counts as off, and two larp processes no longer race on the same temporary file.
- The shader translation changed again, so the first start after this update makes the game's shaders once more (one wait at the menu; if you had not started the last build yet, it is the only one).

**Faster**

- The shader translator sets up its decode work only where the program's flow reaches, so new shaders are made a little sooner.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `ac4198e0` | `ViceLarp-ac4198e0-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `ac4198e0` (CI) | `ViceLarp-ac4198e0-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-ac4198e0.zip` SHA-256: `6448eda64b8ec081749fdf1d3cce1ff6f48a13730a3c77414406c269f59a20f8`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-ac4198e0.zip -Algorithm SHA256`.

