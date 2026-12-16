# ViceLarp 2.0.0-amd, build `0d4dcdf6`

**New install:** download `ViceLarp-0d4dcdf6.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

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

### Play's facts fit a small window

**Better**

- Play, Your game (Glass look): in a small window, the small line under a fact now keeps its first parts whole ("1% low 72 fps") instead of cutting a word ("1% low 72 fps · 40 mi..."). A wide window still shows all of it.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `0d4dcdf6` | `ViceLarp-0d4dcdf6-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `0d4dcdf6` (CI) | `ViceLarp-0d4dcdf6-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-0d4dcdf6.zip` SHA-256: `7ad93eefd70c9455d48a1e2942049a70a9324da326180895dca0db9ac61ac73e`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-0d4dcdf6.zip -Algorithm SHA256`.

