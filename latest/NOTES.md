# ViceLarp 2.0.0-amd, build `ef5bbe41`

**New install:** download `ViceLarp-ef5bbe41.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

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

### FSR: ten fixes from a careful review

**Fixed**

- F10's FSR version rows now show what really runs when the launcher or a variable sets the version: "3.1" only when a 3.1 version was taken, else "Newest". Before, they could show your old menu choice while FSR 4 ran.
- If FSR cannot be made in any version, F10 now says which version failed instead of repeating an older line.
- A refused FSR 3.1 pick now tries the older versions first and only then the newest, so it no longer jumps straight to FSR 4.
- The Ready check no longer offers the 90 MB FSR download to a card that is not a Radeon when FSR is not picked.
- Getting AMD's FSR files: if moving them in fails halfway, every old file goes back, so no mix of two FSR sets is left behind.
- The AMD FSR card stays visible after a card change while one of its choices is still set, so it can be put back to "F10 menu decides".
- The 3x to 6x frame generation hint now says it applies when the generator is left automatic here and in F10.
- FSR version words are read the same way everywhere: "FSR 3.1", "v3.1", latest and auto all work in the launcher's run list too.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `ef5bbe41` | `ViceLarp-ef5bbe41-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `ef5bbe41` (CI) | `ViceLarp-ef5bbe41-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-ef5bbe41.zip` SHA-256: `91d2a6f250fcf3656ba85aa4045c6430e435abc57601fcbf82d8a5fa4b027fc7`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-ef5bbe41.zip -Algorithm SHA256`.

