# ViceLarp 2.0.0-amd, build `7ec27122`

**New install:** download `ViceLarp-7ec27122.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### What to try next knows your screen

**Better**

- Runs, What to try next: when a run with frame generation put out more pictures than your display shows (144 fps cap x 2x is about 280 on a 165 Hz screen), it now says so first and offers the cap that fits, with one click (80 fps on 165 Hz, 70 on 144 Hz), instead of a lower render size for frames you never saw whole.
- When the cap held a frame generation run with room to spare, the next cap it offers fits your screen: 60 x 2x on 165 Hz steps to 80 (160), not 90 (180). At 80 it says a higher cap would pass your screen.
- Glass: when the play bar or the Play page says frame generation passes your screen, that line turns amber and is a link: click it for Graphics' frame generation section, where the caps and multipliers that fit your screen are one click each. The one that keeps your frame generation as it is (80 x 2x on 165 Hz) stands out in amber, so only the cap changes.

### Frames your screen can show

**Fixed**

- Glass: with frame generation on, the play bar no longer claims more frames on screen than your display shows. 144 fps cap x 2x on a 165 Hz screen now reads "= 288, but your screen shows 165", and Graphics says the rest tear (or are dropped with No tearing on) while your card still makes them, above the caps and multipliers that fit your screen.
- The Smooth frame gen profile capped at your display's rate, so 2x made twice what your screen shows (165 x 2 = 330 on 165 Hz). It now caps at half (80 on 165 Hz, 70 on 144 Hz, 120 on 240 Hz; 60 at least), so every frame made reaches the screen.
- Glass Play page: "Last 7 days" counts the runs kept from before the launcher started counting days, and their days fill in on the week's bars. When you played this week before the counting began and no run says how long, it reads "Unknown" instead of "0 m".

**New**

- 70 and 80 fps caps, in the launcher and in F10: with 2x frame generation they make 140 and 160, which fit a 144 or 165 Hz screen. Graphics' "Aim for 165 on screen" now offers 80 x 2x, and Find my best settings can aim for 70 or 80.

### Frame generation after a cut

**Fixed**

- Frame generation (FSR and DLSS): a camera cut the game does not mark itself (a respawn, a jump to another camera) starts the generation anew, so the first picture after it is no longer smeared across the two scenes. A fast car or plane is not taken for a cut. The run report counts these as "camera jumps".

**Better**

- Glass: a row that only says something, with no button beside it (Runs' Learn next, Tools' live card and PC line), uses the whole width instead of stopping two thirds of the way.
- Glass Controls: the top row is Device (not Play with a second time) and the section says what it holds; at the smallest window its line stays whole with the choice under it, as the stick rows do. The left stick's line says what lowering it does too.

### Glass at every window size

**Fixed**

- Glass, at the smallest window: a picker wider than its room (the stick dead zones) goes under its words instead of over them, and the Graphics page's Recommended card and profile list no longer run past the right edge.

**Better**

- Glass: Mods' icon is a sparkle, not a plus that read as "add"; a mod's own file shows a puzzle piece, and the Mod Menu row GG Engine's sliders.
- Glass, in a wide or full-screen window: the page sits in the middle instead of hugging the sidebar, and the bar at the bottom lines up with it.
- Glass: this card is as tall as what it says, not a tall sheet with one entry at its top.
- Glass, at the usual window size: the bar at the bottom leaves out a whole piece (the controller first) instead of cutting the frame rate in half, and a long page intro takes two lines instead of stopping mid-sentence. While the game runs it says how long in words, not the clock a second time and a process number.
- Glass, Play page: after a week without play, the empty week chart says so instead of looking unfinished.

### Find my best settings

**New**

- Runs page, Find my best settings (Glass): pick a frame rate to hold, and it finds the sharpest render size that holds it on this PC, from your own in-game benchmarks (GG Mod, Benchmark, 60 s you drive).
- Each size shows what its benchmark measured: holds or misses, the frame rate, the 1% low and the freezes. "Play at this size" sets the next size to try and starts the game; three runs at most settle it.
- When it is settled, "Use this size" sets that render size and a cap at your frame rate. "Put back my settings" undoes the tries.
- Nothing is guessed: no figure is shown that a benchmark did not measure, and a run capped under your target is tried again.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `7ec27122` | `ViceLarp-7ec27122-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `7ec27122` (CI) | `ViceLarp-7ec27122-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-7ec27122.zip` SHA-256: `fddf95267dff08fc7f511eaebb37c48f136913e2c4192ad9b45d6d6acc92e858`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-7ec27122.zip -Algorithm SHA256`.

