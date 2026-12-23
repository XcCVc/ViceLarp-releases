# ViceLarp 2.0.0-amd, build `6a25c97c`

**New install:** download `ViceLarp-6a25c97c.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### ViceLarp updates by itself now

**New**

- No more Check GitHub and Install. When a new build is out, ViceLarp downloads it, checks it, puts it in and opens again by itself.
- Never while you play. If a build comes out during a session, it goes in after you close the game.
- Your saves, settings, mods and shaders stay, as with every update.
- Want to choose yourself? Tools, Updates, New builds on GitHub. If you had it off, it stays off.

**Better**

- Go back keeps the older build: the one you left does not come back by itself. The next new one does.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `6a25c97c` | `ViceLarp-6a25c97c-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `6a25c97c` (CI) | `ViceLarp-6a25c97c-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-6a25c97c.zip` SHA-256: `34277e949feec92d144377b2928df9ca02b672347a388e98e1d8bf6ab88ed35b`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-6a25c97c.zip -Algorithm SHA256`.

