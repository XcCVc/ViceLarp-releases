# ViceLarp 2.0.0-amd, build `5e9908ae`

**New install:** download `ViceLarp-5e9908ae.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### Shader and crash fixes from the main larp project

**Fixed**

- Two shader translation fixes for the console's 64-lane wave reads: a lane number wraps at 64 as on the console, and a read of the first running lane with no lane running gives lane 0.
- Crash fixes: title memory is freed only by the size it was allocated with, a DirectStorage read's range is checked before its buffer is made, the relaunch handle is closed, and closing a window ends the game only when it is the game's own window.
- Because the shader translation changed, the first start after this update makes the game's shaders again: one longer wait at the menu, then starts are quick again.

**Faster**

- The pipeline catalogs are mapped from disk instead of copied at start.
- The warm pipeline list is kept when only the audio reverb switch or the number of recording threads changes, so no recompile follows.

### FSR 4, checked and in your hands

**New**

- Graphics page, on a Radeon card: an AMD FSR card with the FSR upscaler version (newest, or FSR 3.1), the frame generation version, AMD's frame pacing and frame generation on async compute. Each stays with the F10 menu until you pick it here.
- Frame generation 5x and 6x, and DittoSR as a frame generator. FSR generates 2x; for 3x to 6x the page points you to MVFG.

**Better**

- The ready check reads AMD's FSR files: AMD's signed FidelityFX SDK 2.4.0 set (FSR 4.1.2 upscaling, frame generation 4.0.2) shows as checked, other files are named as such. "Get it" keeps the files that were there in a previous- folder beside them; nothing is deleted.
- The Graphics page says which FSR ran last time: FSR 4 on an RX 9000, FSR 4 in its INT8 form on an RX 6000 or RX 7000, and, when FSR 3 ran on an RX 9000, whether it was picked or the driver needs an update.
- An FSR version names its first parts (3.1 is 3.1.5, never 3.10), and when the version asked for cannot be made on the card, larp tries the other versions, newest first, instead of turning FSR off; F10 and play.log say which one it fell back to.

### A steadier, smoother launcher

**Fixed**

- An update that could not put every old file back keeps them, says so, and holds the next update until it is sorted; files it had to move aside are cleared away after that.
- The update card says where the new zip is (GitHub, Downloads, Desktop, the Larp folder), and nothing is downloaded from GitHub when a newer zip is already on this PC.
- Tools, mod switches and profiles wait while an update installs.
- Backups: a start with the saves unchanged adds no copy, and the backup just made is never the one cleared away, even after a clock change.
- Bringing a save in keeps a file it would replace, renamed ".before-bring-in".
- Mods: when a mod is both on and off in the folder, the list shows the copy that loads, and switching it never writes over the other file.
- Profiles saved by Notepad load; a profiles file that cannot be read is left as it is, never written over.
- Share card: saving never writes over an earlier picture.
- Discord status: "Invalid Client ID" is shown in Discord's words, a turned-down ID is not asked again every 30 seconds, and the status shows as soon as the next game starts.
- The phone map and resume switches flipped while the game is starting stay as you set them.
- Escape no longer closes a card while you type in a text box.
- Play waits while older shaders are still being imported or cleared, and pressing it twice keeps one note on screen, not two.

**Faster**

- The save timeline is read on its own thread: no pause on the Tools page.
- Fewer redraws while nothing moves (first start, the "copied" tick, the spinner, the update card), and the game folder is checked twice a second instead of every frame.
- Toasts glide into place when one goes, and a glide that changes course carries on from where it is.

### Updates from GitHub

**New**

- Updates from GitHub: at a start, once an hour at most, ViceLarp reads the newest build on github.com/XcCVc/ViceLarp-releases. A newer build is downloaded into the updates folder, checked by size and SHA-256, and offered here; nothing is installed without your click. Tools, Updates: "Check GitHub", a download button, and "New builds on GitHub" (check and download, check only, or off).

**Better**

- The zips on this PC are looked for on the Desktop and in the Larp folder's updates folder too, besides Downloads and the Larp folder; the card says where the newest one is.

### Pick your Arabic font, and a Windows check

**New**

- Language, Game text: the four Arabic fonts as a list to pick from, each showing its own menu line and subtitle line, taken from the pack's own font picture. The one you pick writes its lines in from the right.
- Speaker names on or off for Arabic subtitles: on the Language page and in F10 (Display, Language), where it changes at once.
- Tools, Windows check: Game Mode, background recording and the power plan, each with what it does to the game and an Open button to its Windows Settings page. The launcher only reads them.
- Play, Power plan: High performance while the game runs, then your own plan back, even if the launcher closed in between. Off by default and not measured on your PC; left alone on X3D Ryzens with two dies, whose V-Cache driver needs Balanced.

**Better**

- The ready checks say when Arabic is picked but its pack is missing (with the download), and when this larp.exe was built before Arabic game text.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `5e9908ae` | `ViceLarp-5e9908ae-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `5e9908ae` (CI) | `ViceLarp-5e9908ae-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-5e9908ae.zip` SHA-256: `140b363d572e5f71ddac215b95968c787a4ae87bc0c70d513e3fd221bd4a8357`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-5e9908ae.zip -Algorithm SHA256`.

