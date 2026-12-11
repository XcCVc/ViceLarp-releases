# ViceLarp 2.0.0-amd, build `10858321`

**New install:** download `ViceLarp-10858321.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

> **About `bin\larp.exe` here:** it is the last larp.exe built by CI, from commit `bfb53ab3`; the launcher, the docs
> and this What's new are from `10858321`. The in-game side of the newer changes below (Arabic game text and speaker
> names, and the upstream fixes merged since) comes with the next larp.exe build. The launcher says so where it
> matters (Language page, ready checks).

## What's new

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

### ViceLarp

**New**

- The launcher is ViceLarp now: its own name and an icon on the exe, the taskbar and your shortcuts. Your settings come with it; an old LarpCity.exe beside it becomes LarpCity.exe.old.
- Updates in one click: put a newer ViceLarp zip in Downloads and this card offers it (or Tools -> Updates). Every file is checked first, swapped only while the game is closed and all put back if one cannot be; then ViceLarp restarts. Your saves, settings and shaders are never touched.
- This card: what changed, the first time a new build starts.
- Autopilot: after a crash or a slow run it names the likely cause and the known fix. It asks first, and Undo puts everything back.
- Shaders card: prepare the shaders before you play, and bring in older caches so less is compiled again. Only when you ask.
- Photo mode and a benchmark run (GG Extras on F9), share cards for runs and benchmarks, and Discord status.
- Phone map: your phone on the same Wi-Fi becomes the map and sends waypoints. Quick Resume Lite puts you back where you left off. Both off until you turn them on.
- Mods page: a library of 100+ mods from GitHub with Tested and Not tested signs, Meritline and nocrashcam as tested mods, and mod profiles (Vanilla, Chaos, Cinematic, Speedrun, your own).
- Potato mode for 4 GB cards and few-core processors (off; two clicks to turn on), and a Potato preset in F10. Ultra+ in F10, and the launcher says which FSR version ran.
- Hold my frame rate (experimental, off by default).
- Arabic for ViceLarp's own text, and 15 fonts for the game's text.
- A save timeline: a backup after every new save, one-click restore.

**Fixed**

- Play never waits on the shader check: it gives up after 20 s, Skip is always there, and "Ready" shows only when the pipelines were written.
- launcher.ini and settings.ini are written whole, so a crash or a power cut can no longer leave half a file.
- Esc that closes a menu no longer ends a benchmark run, and two photos taken in the same second both stay.
- Hold my frame rate rests longer after giving up again and again, and waits for the game's first frame before judging it.
- Backups, restores and presets keep your settings safe; copying under Wine reads sizes correctly.
- Autopilot never undoes Potato mode, counts compile workers by your PC's memory as the game does, skips a texture change F10 already made, and says plainly where the cache is when an Undo cannot finish.
- Phone map: a slow or stuck device on your Wi-Fi can no longer lock your phone out, two quick taps never mix into one, it picks your Wi-Fi or cable address over a VPN's and follows it when it changes, and Quick Resume only sets a weather the game has.

**Faster**

- ViceLarp starts without asking GitHub anything; the mod library asks only when you open its page.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `10858321` | `ViceLarp-10858321-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `bfb53ab3` (CI) | `ViceLarp-bfb53ab3-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-10858321.zip` SHA-256: `a3da7ae0e80ae5180fb2e39d96debd6b64b3e5f28bb3a0a21db69ccfbf136617`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-10858321.zip -Algorithm SHA256`.

