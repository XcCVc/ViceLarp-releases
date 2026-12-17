# ViceLarp 2.0.0-amd, build `cd32e65c`

**New install:** download `ViceLarp-cd32e65c.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### FSR starts clean after a missed frame

**Fixed**

- FSR (3.1 and 4): after a frame it could not upscale (a resource not ready, or the upscaler refused one), the next frame blended the old history as if nothing was missed, which can leave a short smear or ghost. It now starts that frame clean, as DLSS already did. Frames that go through as normal are unchanged.

### No hidden 60 fps cap, a quieter shader fill on AMD

**Fixed**

- No more hidden 60 fps cap: with no frame-rate cap set anywhere (not in the launcher, not in F10, not in your own variables), the game held its own 60, so frame generation showed 120 at most. On a 16 GB card such a start now caps at your screen's rate, 120 at most, divided by frame generation's multiplier (165 Hz with 2x: 80, so 160 reach the screen). Done once. A cap you chose anywhere is never changed, nor is it done while F10's Hold my frame rate is on. Graphics > Frame-rate cap changes it, and F10 can too.

**Faster**

- AMD: the background shader fill after the game's start runs at the lowest priority every time. After some starts it ran level with the game's own streaming thread, so a fresh shader cache could slow loading in the first minutes.

**Better**

- On a 2K or 1080p screen the performance profiles say the render size they really set there (High FPS: Ultra quality at 2560 x 1440), not the 4K one.
- The log's pipelines line says how many of the shaders made were the AMD background fill and how many threads are on it, and the start's line says how many compile threads stay in play. The fill's thread count in the log is the real one.

### 2K output by default, fewer stutters in busy chases

**Faster**

- 2K by default: on a 2560 x 1440 or 1920 x 1080 screen (Series X, 16 GB cards) the game now outputs at the screen's own size, not 4K squeezed down. FSR, frame generation and the post passes work on far fewer pixels, and tearing and VRR work again. The render size moves up a step so the picture keeps its detail (performance becomes ultra quality at 1440p). Done once, only where nothing else picked a resolution. Graphics > Resolution > Game default puts it all back.
- When the game lets go of many textures at once (a fast drive or a chase), they are freed on the background thread again, as in the builds before the December update. Since the update only 64 at a time went there, and the rest were freed on the game's own threads, mid-frame.
- AMD cards keep emptied texture memory for a moment instead of handing it straight back, so streaming no longer makes and frees 64 MB blocks over and over while you drive. Intel cards already did this.
- Textures that streamed out are kept for a quick return: up to 1 GB on a 16 GB card (512 MB before), so driving back past them reads them from the card again. Nothing looks different. Smaller cards keep what they kept.
- Busy scenes ran out of room for the GPU's change checks (1,024 slots, 1 MB of results), which made the next frame wait for every frame in flight. Both are larger now (4,096 slots, 16 MB).

**Fixed**

- Series S at 1920 x 1080 or 2560 x 1440 with the render size at native or ultra quality (the boot crash at the start screens) now starts at quality, however it was picked.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `cd32e65c` | `ViceLarp-cd32e65c-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `cd32e65c` (CI) | `ViceLarp-cd32e65c-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-cd32e65c.zip` SHA-256: `32a2425cf7c5817445bb950946bed7ccf1977b6520f0efed2d15ad75cb250f27`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-cd32e65c.zip -Algorithm SHA256`.

