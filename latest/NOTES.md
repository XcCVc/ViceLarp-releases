# ViceLarp 2.0.0-amd, build `771d7de9`

**New install:** download `ViceLarp-771d7de9.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

> **About `bin\larp.exe` here:** it is the last larp.exe built by CI, from commit `bfb53ab3`; the launcher, the docs
> and this What's new are from `771d7de9`. The in-game side of the newer changes below (Arabic game text and speaker
> names, and the upstream fixes merged since) comes with the next larp.exe build. The launcher says so where it
> matters (Language page, ready checks).

## What's new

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

### Arabic in the game

**New**

- The game itself in Arabic: the story's subtitles, the menus and the phone, in one of four Arabic fonts. Language, Game text: pick Arabic and the launcher gets Tetn_5's Arabic pack (about 19 MB, every file checked by SHA-256). From the next start; game build 1.0.2.1. Also in F10 (Display, Language).

**Better**

- The Language page says which part is ViceLarp's menus and which is the game's own text.

### New look

**New**

- A new logo: a white and neon V over a synthwave sunset, palms and a grid, on the exe, the taskbar, the top bar and this card. Drawn by the launcher itself, sharp at every size.
- The launcher moves with you: a page slides in from the side of the tab you pick while the underline stretches across to it, copy buttons say "Copied" in place, and the play bar's lamp sends out a ring when the game starts, runs or ends. The logo and name come in once as it opens. Reduce motion (Tools) turns all of it off.

**Better**

- Section numbers and labels that said nothing are gone, and the launcher's words call it ViceLarp, not V2.

**Fixed**

- After an update replaced ViceLarp.exe, tidying up listed the old copy twice.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `771d7de9` | `ViceLarp-771d7de9-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `bfb53ab3` (CI) | `ViceLarp-bfb53ab3-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-771d7de9.zip` SHA-256: `d21c1ea17567764d4915e6744b4dfaf4f8826aaa50322555e22c19da27cdf80b`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-771d7de9.zip -Algorithm SHA256`.

