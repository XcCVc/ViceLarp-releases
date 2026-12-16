# ViceLarp 2.0.0-amd, build `9c5a860a`

**New install:** download `ViceLarp-9c5a860a.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### F10 says when frame generation passes your screen

**New**

- In game, F10: when frame generation makes more frames than your screen shows (a 144 fps cap with 2x on a 165 Hz screen makes 288), the Frame generation line now says so, and that a lower frame-rate cap or multiplier fits. The launcher already warned before you start; now the menu does too while you change it in game. In all 12 languages.

### Runs opens on what to try next

**Better**

- Runs (Glass look): once you have runs, the page opens on What to try next and Compare runs, then your kept runs. Cards still waiting for a run (Find my best settings with no benchmark yet, an empty Stutter map, nothing learned yet) move under them. A Test my PC run under way stays on top, and a card that has something to show moves up with the others.

### Play's facts fit a small window

**Better**

- Play, Your game (Glass look): in a small window, the small line under a fact now keeps its first parts whole ("1% low 72 fps") instead of cutting a word ("1% low 72 fps · 40 mi..."). A wide window still shows all of it.

### Unfair comparisons stay grey

**Fixed**

- Runs, Compare runs (Glass look): when two runs can't be compared fairly (different frame-rate caps, a timing run, or a run that compiled shaders), the changes now show in grey, not green or red. Before, an 80 fps cap next to a 144 fps cap showed every figure as a red loss. The reason now shows above the figures, and hovering a change says why it isn't judged. The same goes for the Last run card on Play.
- Play, Last run (Glass look): a run that ended at its cap no longer shows the "Cap" label over its own bar; the label moves to the other side of the cap line.
- Runs, Compare runs (Glass look): in a small window, "On screen (frame generation)" ran into the figure beside it. The labels' column now fits its longest label.

### Send problems says how it played

**Better**

- Tools, Send problems: the zip now also takes how the game played: the frame rates of every run kept (fps, 1% low, what reached the screen, and the switches each run started with) and your two newest Test my PC reports, with your name and folders taken out as before. A zip after a stuttery run that never crashed used to say "nothing to send"; now it says how it went.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `9c5a860a` | `ViceLarp-9c5a860a-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `9c5a860a` (CI) | `ViceLarp-9c5a860a-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-9c5a860a.zip` SHA-256: `fc082724e14ba9b429543512b367e3945ecbac6a4c9747aef1237a4ee87d9edd`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-9c5a860a.zip -Algorithm SHA256`.

