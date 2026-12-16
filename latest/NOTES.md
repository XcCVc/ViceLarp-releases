# ViceLarp 2.0.0-amd, build `98cf7019`

**New install:** download `ViceLarp-98cf7019.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### Arabic game text is back, and shader prep tells the truth

**Fixed**

- Arabic game text: with an Arabic choice picked, the game stayed in English since the December update. The pause menu's new Settings PC row hooks the same text lookup and went in first, so the Arabic hook found changed code and stood aside. Now the two share it, and the pause row shows the Arabic word for settings too.
- Shader prep: "is its disk full?" no longer shows when a shader simply cannot be translated. Those count as failed, with the real reason in the log; a write that fails says the disk's own error.
- Shader prep: when it ran fast, translations that did not fit the cache's write queue were dropped before they reached the disk (in a test of 3,200, only 702 were kept), so the game made them again the first time it drew them: short stutters early in a session. Prep now waits for room and keeps every one. Run Shader prep once after this update to fill the cache.
- In game too: a translation that met a full write queue was thrown away, so the next start translated it again (a stutter in the same place every session, worst after clearing the cache). It is now written by the thread that made it, as the older builds always did.

**Faster**

- Back to the steadier pacing of the builds before the December update, where the update had changed it: the clean-up of upload copies runs every 5 s again instead of every second (it holds a lock the frame needs), and upload memory on Windows is in the PC's memory again instead of the card's, leaving the card's for the game's textures.
- The 30 fps cap for a game in the back now waits for another program to come in front: a window of the game's own taking focus no longer slows it.

### Option text gets the room it needs

**Better**

- Graphics, Tools and the other pages (Glass look): an option with a switch or a short note now lets its text run up to it, instead of stopping a dropdown's width short. Lines wrap less: at 960 px wide, Hold my frame rate takes three lines instead of five, and HDR10 and Even frame pacing fit on one.
- Runs (Glass look): What each setting costs here says which runs it learns from under a How it learns line you can open, like the other Runs cards, instead of only in a note under the pointer, so a controller reaches it too.
- Controls (Glass look): the Menus and hotkeys list now lines up with the Playing keys above it.

### Graphics opens on what you use

**Better**

- Graphics (Glass look): on a card with more than 6 GB of its own memory, Potato mode moves from the top of the page to its foot, so Display and Frame rate come right under Profile. On a card it is made for, it stays on top. Picking Potato in Performance profile scrolls to it.

### F10 says when frame generation passes your screen

**New**

- In game, F10: when frame generation makes more frames than your screen shows (a 144 fps cap with 2x on a 165 Hz screen makes 288), the Frame generation line now says so, and that a lower frame-rate cap or multiplier fits. The launcher already warned before you start; now the menu does too while you change it in game. In all 12 languages.

### Runs opens on what to try next

**Better**

- Runs (Glass look): once you have runs, the page opens on What to try next and Compare runs, then your kept runs. Cards still waiting for a run (Find my best settings with no benchmark yet, an empty Stutter map, nothing learned yet) move under them. A Test my PC run under way stays on top, and a card that has something to show moves up with the others.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `98cf7019` | `ViceLarp-98cf7019-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `98cf7019` (CI) | `ViceLarp-98cf7019-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-98cf7019.zip` SHA-256: `e6822fb7c5d5501efcc0a08ec20d075355e4d9c50882c4cb836d693eaa44fce9`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-98cf7019.zip -Algorithm SHA256`.

