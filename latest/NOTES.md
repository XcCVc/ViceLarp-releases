# ViceLarp 2.0.0-amd, build `6f666598`

**New install:** download `ViceLarp-6f666598.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### Send problems says how it played

**Better**

- Tools, Send problems: the zip now also takes how the game played: the frame rates of every run kept (fps, 1% low, what reached the screen, and the switches each run started with) and your two newest Test my PC reports, with your name and folders taken out as before. A zip after a stuttery run that never crashed used to say "nothing to send"; now it says how it went.

### Fixes from larp itself

**Better**

- Textures: after a busy stretch lowered texture detail to save card memory, detail now comes back once things calm down. Before, a full texture pool could hold it low for the rest of the run.

**Fixed**

- World load: pipelines the game makes while the world loads are now counted under one lock, so a worker can't miss a late one. This builds on the load fix that ended the long black screen.
- Ray tracing: updates re-check their source and size before they are recorded, and a failed build no longer leaves a stale one behind.
- GPU waits: a wait that was already met is no longer lost when signals are batched, and a failed wait no longer frees memory the card is still using.
- MSAA resolves of mismatched sizes are clipped to fit or refused, instead of writing past the picture.
- Game memory: late commits inside 64 KiB reserved ranges now work, and a failure rolls back cleanly.
- With "screen edges" on an ultrawide screen, the HUD keeps its 16:9 shape.
- If the game's hooks only partly install, larp now stops cleanly and gives your mouse back, instead of carrying on half-hooked.
- Built shader replacements are no longer hidden by a folder that holds only their source.
- Buffer uploads: when one is dropped halfway, a load waiting for room hears it at once instead of up to a second later, and uploads still being read keep their room, so the 256 MB bound holds.

### Small windows say it whole

**Fixed**

- Glass, in a small window: where the play bar had room only for "144 fps cap x 2x FSR = 288,..." it now says "Past your 165 Hz screen" (still amber, still a link, the whole line on hover).
- Glass Play page, in a small window: "Last 7 days" was cut to "La..." beside "Unknown"; there the value is a dash, and the note on hover says why.
- Glass Runs page, in a small window: Find my best settings' first line was cut ("...one run at Qualit..."); it now reads "No benchmark with a render size yet", with the first step under it.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `6f666598` | `ViceLarp-6f666598-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `6f666598` (CI) | `ViceLarp-6f666598-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-6f666598.zip` SHA-256: `5707c0d094e8408ac5d42c30eb59028b3541620e2cb1ca16eecac70baa0fc7bb`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-6f666598.zip -Algorithm SHA256`.

