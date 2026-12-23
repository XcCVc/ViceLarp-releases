# ViceLarp 2.0.0-amd, build `3030ae18`

**New install:** download `ViceLarp-3030ae18.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### Cleaner made frames, and two picture bugs fixed

**Better**

- MVFG frame generation: turning wheels keep their shape in the made frames, what you see through a fence is a little clearer, and so is a turn right after a cut. No scene of our picture test got worse as a whole; a few spots at a wheel's edge are less exact.

**Faster**

- MVFG makes its frames with about 15% less work at 2560x1440 and 2x, in our picture test, which runs without a real card. That is on top of the last update.
- Where the graphics card writes to very many small places at once, a frame takes the processor 16 to 19% less time with 1,000 places and 4% less with 300, in our test on a Windows PC. With few places nothing changes. How many your game has in a busy scene is not measured yet.

**Fixed**

- When the graphics card finished its work at an unlucky moment, a frame could be drawn with data that was one step old. Two such cases are closed.
- When a piece of work finished just as it was being looked at, the game waited for all the card's work, for nothing. It no longer does.
- The game stood still for a moment the first time MVFG was used, also when you turned it on while playing. It gets ready in the background now, and the game goes on with its own frames until then.

### Busy scenes ask much less of your processor

**New**

- Runs says when the frame rate sank and stayed low, such as "15 fps for 1 min 20 s at 12:31, usually 80", and what it was waiting for. Before, only single long frames were recorded, so a slow chase left no reason. Where it was the graphics card, one button times the next run.
- Runs compares the newest build with the one before it on your PC, from your own runs. If the new one is slower, Play says so and Tools shows "Go back". Nothing is changed by itself.
- RX 9070 and 9070 XT, on a screen of 120 Hz or more: a new install starts with FSR 4 and MVFG at 2x (80 fps cap, up to 160 on a 165 Hz screen). Already playing? Your settings stay as they are: Graphics, "Recommended for this PC", Apply sets it, with Undo. Made frames add a little delay.

**Better**

- MVFG frame generation: what you see through a fence no longer breaks up into strips in the made frames. No other scene of our picture test lost anything.
- At 2560x1440 the launcher fills the window with larger text and controls. Your own text size still goes on top.
- Play: the dark smudges over the city are gone.
- What's New shows a long title in full, and Mods lists a mod's facts as names and values.

**Faster**

- Sending a crowded frame to the graphics card takes the processor about 60% less time. Getting such a frame ready and sent, start to end, took 11.5 ms and now takes 7.1 ms, in our heavy test on a Windows PC. The game gains less than that test, and most in busy scenes.
- Getting a crowded frame's draws ready takes the processor about 15% less time, in our test on a Windows PC with 7,200 draws a frame. How much of that you see in the game depends on your PC.
- On a PC with 32 GB of memory or more, the biggest bursts of loading no longer make their upload memory again each time: 13 ms a burst, now 0.06 ms, on a Windows test PC. It keeps up to 1.25 GB more memory, and gives it back when memory gets short. A 16 GB PC works as before.
- MVFG makes the same frames with less work for the graphics card: 10 to 30% less time in our picture test, which runs without a real card.

**Fixed**

- The Runs page ran past the right edge of a smaller window.

### To try: the game on an RX 580 and other old cards

**New**

- Graphics, Start-up, "Old graphics card" (off) now also covers cards with no mesh shaders, such as an RX 580: ViceLarp does that work with plain draws there. The Play page says whether the option can help your card.
- It is new and has not been tried on such a card: it may be slow, show wrong pictures, freeze or crash. There is no ray tracing on those cards, so dark places stay too dark.

**Better**

- When the game stops because of the graphics card, it says whether "Old graphics card" would start it, and the launcher then points to it.
- Graphics, "Recommended for this PC" says Potato on a card that needs the option.
- A card that has these features is drawn as before. The first start after this update prepares part of the shaders' list once more.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `3030ae18` | `ViceLarp-3030ae18-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `3030ae18` (CI) | `ViceLarp-3030ae18-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-3030ae18.zip` SHA-256: `5a2a475f3daa8586d0de01eb3a96622408ba2f2fcfa7de0a18a2df93c5495ec0`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-3030ae18.zip -Algorithm SHA256`.

