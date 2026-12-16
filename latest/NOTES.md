# ViceLarp 2.0.0-amd, build `97f093b4`

**New install:** download `ViceLarp-97f093b4.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

### Freeze clip: Scroll Lock right after a stutter

**New**

- In game: press Scroll Lock right after a stutter. The last 10 s of frame times, the stutters among them with what was seen, and the log's last lines are kept in logs\freeze-clip-<time>.txt (the newest 5 stay). A notice says it was kept. Scroll Lock because every F key is already someone's (Kerosene has F12).
- Tools, Problem reports: Send problems puts the freeze clips in its zip, under freeze-clips\, your user name and folders taken out like the rest. A clip alone is enough to make the zip.
- GG Engine (F11): the Performance panel row says what Scroll Lock does. Menus and hotkeys (Glass) lists it.

**Faster**

- Keeping the last seconds costs each frame one store to memory: no lock, no file. The file is written on its own thread only when you press the key.

### Beta channel for new builds

**New**

- Tools, Updates (Glass): Build channel. Stable is the default and what everyone gets. Beta gets newer builds first, as soon as they pass every check, before they go to Stable; when Stable is newer, Beta gets Stable. Switching looks on GitHub again at once. A beta build says "beta" beside its number. Going back to Stable keeps the build you have until Stable passes it.

### F10 Controls in Arabic

**Better**

- F10 in Arabic: the Controls page is in Arabic too: every key's name and what it does, the mouse and driving rows, and the layout notes. 144 lines that were still in English. The Headlights line now says what the key does today (B on Classic PC, X on Modern PC, hold to duck). Names stay as names: HDR, Potato, AMD Anti-Lag 2, NVIDIA Reflex.

### Tidier Glass rows: mods, empty lists, Ultra+

**Better**

- Mods, Your mods (Glass): each installed mod is a row like the rest of Glass, its switch at the right, and says whether it loads with the game and from which folder (or that it is off and kept as .off).
- Mods, Your mods (Glass): Kerosene, GG Extras and Installed mods are rows too, each with its button at the right (Reinstall, Add GG Extras, Rescan, Open folder) and one line on what is in and on.
- Graphics (Glass): Ultra+ is a row like the others, saying it is switched in F10. Tools: Back up now and Open backups line up with the row they act on.

**Fixed**

- Glass: a list with nothing in it yet (No run kept yet, Nothing learned yet, Time one run, No stutter map) lines up with the rows beside it, and its last line is no longer cut off at the bottom.

### What changed since your last good run

**New**

- Tools, Settings backups: under "Your last good run", what is not as that run started: each setting by its row's name, then and now ("Frame generation: 2x, now Off"), the mods turned on or off since, and the other settings files that differ, such as controls.ini or a mod's own. After a crash, the cause is most often in that list. Records, the launcher's looks and play time are not counted as changes. Glass only.

**Better**

- Play: the chip over "Ready to play" says how many things want a look ("1 thing to check") and names them when you point at it, instead of a bare "Needs check" beside "Ready". The game folder's line names the file it found; the folder is right above it.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `97f093b4` | `ViceLarp-97f093b4-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `97f093b4` (CI) | `ViceLarp-97f093b4-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-97f093b4.zip` SHA-256: `ef9bc1c72697c554ff8f649399925fd6fc0ce655b40c977df1bda9bb3429413d`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-97f093b4.zip -Algorithm SHA256`.

