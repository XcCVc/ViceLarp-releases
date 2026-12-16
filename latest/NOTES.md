# ViceLarp 2.0.0-amd, build `452911ed`

**New install:** download `ViceLarp-452911ed.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** the launcher finds this build by itself (Tools, Updates), downloads it, checks it and offers it.

## What's new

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

### Your mods on the Mods page

**Better**

- Glass: your mods, their profiles and the Mod Menu switch are at the top of the Mods page now, as "Your mods", above the mods to get. The Play page keeps what a start needs. Every note that says where the switch is says so, and Ctrl+K finds it there. Classic is unchanged.
- Play: the Ready check's subtitle says what it adds to the Ready list above it, and the Shaders card's three switches are parted like other lists. Tools: the Check section has a subtitle.

### Your last good run's settings, tidier pages

**New**

- Tools, Settings backups: your last good run. A run of 5 minutes or more that ends without a crash keeps the settings it started with, apart from the 20 backups. If a change makes the game crash, one click puts them back (the settings now are backed up first, your play time and runs stay), and the crash message says where it is.

**Fixed**

- Tools, Settings backups: putting one back keeps today's play time, runs, what each setting costs and the What's New already seen. Before, a start right after could read the backup's older ones.
- Language: before the Arabic pack is in, each font's line is whole, not cut off at the bottom of its row.
- Runs: "Learn next" shows its whole sentence, and the costs card has a subtitle like the others.
- Play: the Ready list's Shaders row says "Not checked yet" in full (the whole line on hover). Graphics: the FSR note under Upscaler lines up with the row's words.

**Better**

- Play: the hero's day figures say "Since" and "First run", short enough to fit.

### Saves off the game's thread, stick tuning, your photos

**New**

- Controls, with a controller: a dead zone for each stick (for a worn stick that drifts) and a curve for aiming and for steering (Fine: small moves slower, full tilt as fast as before). Saved into controls.ini with Undo; the game uses them from its next start.
- Runs: what each setting costs on your PC. Every two runs that differ in one setting only (a few minutes each, not compiling, not held at the cap) teach what that setting did to your frame rate, and it is kept after the runs themselves drop off the page. "Learn next" names the big settings not learned yet, to change one at a time.
- Play: your photos. The newest five from photo mode (and share cards), small, under Ready; a click opens one, Open folder the folder. Read only, on a thread of its own.
- Tools, Windows check: hardware-accelerated GPU scheduling (AMD asks for it on with FSR frame generation) and how old the graphics driver is, with a link to the card maker's driver page. Read only.
- Tools, Save backups: a second copy of each backup in a folder you choose, best on another drive, so a dead disk does not take both. The newest copies are kept, as with the first.

**Better**

- F9, Weapons: the aim test range is gone (its teleport, its targets and its corner line), as asked. The aim assist and its four sliders stay as they were.
- Alt-tabbed, the game draws at most 30 frames a second, so the card cools down and the rest of the PC stays quick. That time is left out of the run's figures (frame times, rate on screen, card busy).
- An update or repair that would not fit on the drive says so before it writes a file, with how much room it needs.

**Faster**

- Saving no longer stops the game while the save is written: the game hands it over and goes on, and it is written in the background, in order. When the game quits, it waits for the save first, so the last save is kept.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `452911ed` | `ViceLarp-452911ed-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `452911ed` (CI) | `ViceLarp-452911ed-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-452911ed.zip` SHA-256: `00b006888eeca78720fe576f9fed291b4dff13f029844bff3314727a94306847`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-452911ed.zip -Algorithm SHA256`.

