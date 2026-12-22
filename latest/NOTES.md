# ViceLarp 2.0.0-amd, build `b6afdefd`

**New install:** download `ViceLarp-b6afdefd.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### One clear message on a card that can't run the game

**Better**

- On a graphics card that can't run the game, the launcher no longer tries to check or prepare shaders and then shows "larp.exe ended with code 78" twice. The Play page says once what is wrong, and the Shaders card says there is nothing to prepare. Cards that run the game are not affected.
- Where a card's answer is not known, code 78 is said in words.

### Old graphics cards: told before Play, and one option

**New**

- ViceLarp asks the graphics card before the first Play whether it can run the game, and says so on the Play page. Before, the game just closed with exit code 78. Play still works: the check never blocks it.
- Graphics, Start-up, "Old graphics card" (off): starts the game on a card with no ray tracing, such as a GTX 1650. Dark places stay too dark, and it may freeze or crash: it has not been tested on such a card. It does not help an RX 500, RX 5000, Vega or GTX 10, which lack more than that.

**Better**

- After exit code 78 the launcher tells an old card, an old driver and a card that is fine but failed to start apart, and says what to do.

### Cleaner in-between frames, and mods that say Update

**New**

- Mods says "Update" on a mod that came with an older ViceLarp and has changed since. One click puts the new one in, on or off as yours is. Before, an old copy stayed and nothing said so: if you installed GG Police before 2.0, press Update there.

**Better**

- Frame generation 3x to 6x on AMD: turning the camera no longer shows thin lines in walls and a narrow strip at the sides of the picture, and the edges of people, cars and posts are cleaner. Measured on drawn scenes, where it takes no longer than before; not in the game yet.

### Police 2.0, lighter ray tracing, better in-between frames

**New**

- GG Police 2.0: stop anyone on the street, search them, check their ID, take their gun, arrest, fine or warn them, tell a driver out of a vehicle, and take callouts, with animations and sounds. A prompt at the top of the screen says what the next press does: Y and N, or RB + D-pad right and RB + X. The guns and cash you find are what they really carry.
- It stays off until you turn the mod on in Mods, and "On duty" is off at every start. Handcuffs are a switch of their own, off: nobody has tried them in this build yet. If anything looks wrong, turn the mod off.

**Better**

- Frame generation 3x to 6x on AMD: the pictures in between are much nearer to the true ones, above all when you turn, where walls and windows were shown twice. A sight's dot in the middle stays sharp.
- Frame generation: the pictures come at more even steps. That costs under 1 ms of delay in most cases.

**Faster**

- Ray tracing: turning the camera fast and driving bring many small jobs at once, and each now costs the game much less time. Its memory stays ready while your card has room, and is given back in small steps.
- New textures: the thread that shows your frames no longer waits for pictures that the others have not started on.
- Streaming: less copying in memory while the world loads around you.

**Fixed**

- Ray tracing on AMD cards: 13 shaders read what a ray hit even where it hit nothing. The first start after this update makes them again, once, and takes a little longer.
- Frame generation: after a cut or a loading screen the same picture was shown again and counted as a new one. Now it is shown once, so the rate on the screen can dip for a moment there.
- F10 says when no frames are being generated, and when it failed.
- A freeze's record in freezes.txt says what ray tracing did in it.

### A report that says why a run was slow

**Fixed**

- Tools, Help, "Make a report" left out the game's own log: after a run that was slow but did not crash, the zip held only its averages. The last two runs' logs and their freezes are in it now, your details taken out.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `b6afdefd` | `ViceLarp-b6afdefd-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `b6afdefd` (CI) | `ViceLarp-b6afdefd-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-b6afdefd.zip` SHA-256: `1f89904ca5b9f2049c1c080f4a4c2dcf06149510145f294d5c44713f3d4aaa63`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-b6afdefd.zip -Algorithm SHA256`.

