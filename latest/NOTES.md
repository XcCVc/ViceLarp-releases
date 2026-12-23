# ViceLarp 2.0.0-amd, build `bb5cff02`

**New install:** download `ViceLarp-bb5cff02.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### See what your graphics card spends each frame on

**New**

- Runs has a Graphics card bar. After a normal session it shows what one frame was made of on your card: the game's own work, ray tracing, upscaling, frame generation and so on, each with its time.
- It also shows the slowest stretch of the session, like a chase that drops to 15 fps, so you can see what ate the frame there.
- Nothing to turn on. The game times a few short moments by itself. Make a report is on the same card, and takes the figures with it.

**Better**

- What to try next names what caused most of your stutters, and what to do about it, in place of asking you for another run.
- Your settings, your picture and your shaders stay as they are.

**Fixed**

- A loading screen could make a slow stretch look like no loss at all.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `bb5cff02` | `ViceLarp-bb5cff02-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `bb5cff02` (CI) | `ViceLarp-bb5cff02-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-bb5cff02.zip` SHA-256: `c03d6c3b99d5517bb6377367881bc8c63c1058a1b3706e82046d3d3d87fa3144`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-bb5cff02.zip -Algorithm SHA256`.

