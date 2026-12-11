# ViceLarp 2.0.0-amd, build `030a6b39`

**New install:** download `ViceLarp-030a6b39.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### More shader and runtime fixes from the main larp project

**Fixed**

- Shader translation: two more console instruction forms are read (operandless VOP1, the VOP3 CMPX execution mask), a constant given to a 64-bit float is read as a double, and a value one lane wrote is no longer taken as the same for the whole wave.
- A title id written as 0x... or with spaces is read right, a switch whose value is not text counts as off, and two larp processes no longer race on the same temporary file.
- The shader translation changed again, so the first start after this update makes the game's shaders once more (one wait at the menu; if you had not started the last build yet, it is the only one).

**Faster**

- The shader translator sets up its decode work only where the program's flow reaches, so new shaders are made a little sooner.

### FSR: ten fixes from a careful review

**Fixed**

- F10's FSR version rows now show what really runs when the launcher or a variable sets the version: "3.1" only when a 3.1 version was taken, else "Newest". Before, they could show your old menu choice while FSR 4 ran.
- If FSR cannot be made in any version, F10 now says which version failed instead of repeating an older line.
- A refused FSR 3.1 pick now tries the older versions first and only then the newest, so it no longer jumps straight to FSR 4.
- The Ready check no longer offers the 90 MB FSR download to a card that is not a Radeon when FSR is not picked.
- Getting AMD's FSR files: if moving them in fails halfway, every old file goes back, so no mix of two FSR sets is left behind.
- The AMD FSR card stays visible after a card change while one of its choices is still set, so it can be put back to "F10 menu decides".
- The 3x to 6x frame generation hint now says it applies when the generator is left automatic here and in F10.
- FSR version words are read the same way everywhere: "FSR 3.1", "v3.1", latest and auto all work in the launcher's run list too.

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

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `030a6b39` | `ViceLarp-030a6b39-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `030a6b39` (CI) | `ViceLarp-030a6b39-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-030a6b39.zip` SHA-256: `35f532e3e1a157676eeae616fdf7b0920382ee0d037330710189be36c7c059d6`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-030a6b39.zip -Algorithm SHA256`.

