# ViceLarp 2.0.0-amd, build `8a480a41`

**New install:** download `ViceLarp-8a480a41.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### Old graphics cards: the card stops far less often

**Faster**

- With Old graphics card on, a card like the RX 580 stopped to wait about 3,800 times a frame. In a player's report that was a good part of its time. Most of those waits came from things drawn one by one that can go together, and now they do: in our test 72 waits became 7, with the same picture. Not timed on a real card of that kind yet.

**Better**

- Nothing changes for newer cards.

### Old graphics cards: a fix for the black world

**Fixed**

- With Old graphics card on, a card like the RX 580 showed the menus over a black world. Windows refused about 900 of the game's shaders there: the card works in groups of 64, and they ask for groups of 32. They are made to fit now. We have no such card to try it on. If something is still missing, make a report: it now says why.
- Tools, Updates said "Not reachable" while a new build was going online. It now says that, and to try again in 5 minutes.

**Better**

- Nothing changes for newer cards. Your shaders stay as they are.

### Sending your problems is one button now

**Better**

- Tools, Problem reports: Make a report is right there. It saves your problems in a zip that you can send, with your details taken out.

**Fixed**

- The same box asked everyone for a GitHub token. Only ViceLarp's owner needs one, and it says so now. Leave it empty.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `8a480a41` | `ViceLarp-8a480a41-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `8a480a41` (CI) | `ViceLarp-8a480a41-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-8a480a41.zip` SHA-256: `1d5ee8348cc2f78da35feb68e357e397881d340e95cd2f57cd1ea4cd77b7b0d0`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-8a480a41.zip -Algorithm SHA256`.

