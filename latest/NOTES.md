# ViceLarp 2.0.0-amd, build `e48913e4`

**New install:** download `ViceLarp-e48913e4.zip`, unzip it over your Larp folder and start `ViceLarp.exe`.
**Already on ViceLarp:** Tools, Updates, Check GitHub finds this build. One click downloads it, checks every file and installs it; your saves, settings and cache stay as they are.

## What's new

### Police 2.0, lighter ray tracing, better in-between frames

**New**

- GG Police 2.0: stop anyone on the street, search them, check their ID, take their gun, arrest, fine or warn them, tell a driver out of a vehicle, and take callouts, with animations and sounds. A prompt at the top of the screen says what the next press does: Y and N, or RB + D-pad right and RB + X. The guns and cash you find are what they really carry.
- It stays off until you turn the mod on in Mods, and "On duty" is off at every start. Handcuffs are a switch of their own, off: nobody has tried them in this build yet. If anything looks wrong, turn the mod off.

**Better**

- Frame generation 3x to 6x on AMD: the pictures in between are much nearer to the true ones, above all when you turn, where walls and windows were shown twice. A sight's dot in the middle stays sharp.
- Frame generation: the pictures come at more even steps. That costs under 1 ms of delay in most cases.

**Faster**

- Ray tracing: turning the camera fast and driving bring many small jobs at once, and each now costs the game much less time. Its memory stays ready while your card has room, and is given back in small steps.
- New textures: the thread that shows your frames no longer waits for pictures that the others have not started on.
- Streaming: less copying in memory while the world loads around you.

**Fixed**

- Ray tracing on AMD cards: 13 shaders read what a ray hit even where it hit nothing. The first start after this update makes them again, once, and takes a little longer.
- Frame generation: after a cut or a loading screen the same picture was shown again and counted as a new one. Now it is shown once, so the rate on the screen can dip for a moment there.
- F10 says when no frames are being generated, and when it failed.
- A freeze's record in freezes.txt says what ray tracing did in it.

### A report that says why a run was slow

**Fixed**

- Tools, Help, "Make a report" left out the game's own log: after a run that was slow but did not crash, the zip held only its averages. The last two runs' logs and their freezes are in it now, your details taken out.

### A new launcher, and sharp motion

**New**

- Play fills the window: the city, one big Play button, your checks in a strip along the foot, and what the next start will look like beside it.
- Controls: your keyboard and mouse, drawn. Drag a word to another key, or click a key and press the new one; a taken key swaps. With a controller you see it live, set each stick's dead zone and curve by dragging, and Fix drift does it for you. Undo steps back, and your controls.ini from before is kept as controls.ini.bak.
- The launcher works with an Xbox controller: the D-pad moves, A picks, B goes back, LB and RB turn the page, Menu starts the game. The page follows what you move to.
- Graphics shows your picture's path: what the game draws, what it is scaled to, the frames with frame generation, and what your screen can show of them.
- Runs is one dashboard: pick a run at the left and see its figures against the run before, its hitches over time, and what to try next.
- Mods is one list with a search, and everything about the picked mod beside it.
- Motion blur is a switch on Graphics, and starts off: at a high frame rate the game's own blur only smears the picture. If you had turned it on in F10, it stays on. Turn it back on any time.
- GG Police (off until you turn it on in Mods). Not yet tried in a real game run: turn it off if anything looks wrong.
- Mods: "Add a mod file you downloaded…" copies a mod you got from a site into quarantine, looks at it, and installs it on trial. A file that already loads, or is a program in disguise, is refused.
- Language: fifteen more Arabic font families, thirty in four groups. The game loads only the family you picked. The letters' weight, a stronger dark edge, and speaker names above the line are new options.

**Better**

- Autopilot has one switch, off; the screen fit, frame-rate cap, first profile and shader prep while away now ask first. Settings from older builds that did act alone are turned off once, and the launcher says so. Two things still act alone before a start, and say so: a render size Series S has no memory for is lowered, as the game would crash; and once the output was fitted to your screen, picking another console or "Game default" gives your render size back.
- Fewer options in sight. "Show advanced options" at the foot of a page brings back the rest, and a row with a value of yours always shows.
- Play asks before starting the game's own Safe Mode after a run that did not close, at the top of the page.
- While Play waits for the shaders, it says so with how far they are, and Skip this time or Cancel beside it.
- A mod on trial that crashes the game: the launcher offers to turn it off and give your saves back, instead of doing it.
- The launcher moves only while you use it, then rests and draws nothing.
- Graphics is four short sections, with one row for the profile that suits your PC. Hold my frame rate asks before it turns on.
- Leaving one of the launcher's mod profiles gives you back your own frame cap, render size and intro, and the note says which settings changed.
- Crash report zips: the newest three are kept in logs.

**Faster**

- After Stop, or a crash after the first five minutes, the next start kept its settings but built a second list of shaders, so the start after it was slow again. It now keeps the list it has.
- A Safe start no longer writes over the shader list of normal starts.
- Two of the game's passes asked for more GPU work groups in one go than Direct3D 12 allows (the trail map always, the haze at large sizes); they now run in parts. (Port of skuza-oss/vodka#4224 by @Vukolak, @CoverRat and @mirjomi.)
- A normal build no longer takes two locks for every placed texture view only to count it. (From Vodka 7d50450, adapted from #3592 by @Davery239.)

**Fixed**

- Smearing on quick turns: when the camera turned fast, the game told FSR and frame generation a much shorter move than the real one, so people and edges broke up. They now get the whole move. (Found by SASKOMANDO; from skuza-oss/vodka 0.5.3.)
- An update of a mod that fails puts the old mod back.
- Putting back a settings backup, or the settings of your last good run, was undone at the next Play when F10's file held other values.
- With the launcher minimized while the game ran, closing it from the taskbar was not refused, and it did not come back when the game ended.
- Up and Down in the sidebar moved two pages at once.
- About: words were printed over other words.
- GG Extras: after a character switch, "Put back my weapons" gave you the other one's weapons. Each character has their own now.

### F10 and the launcher agree, the map key, fewer driver hangs

**Fixed**

- The launcher's options no longer lock their rows in F10. Both now keep the same values: what you pick in the launcher shows in F10, and what you change in F10 is what the launcher shows after the game closes.
- After a crash the next start turned frame generation and the mods off by itself, and nothing said so. That now happens only after a crash in the first five minutes, and the launcher says it while the game runs.
- The map key opens the map where the game's Controller setting gives View another action: it goes through the pause menu's Map.
- Changing the render size with the card nearly full could hang the graphics driver and end the game. The new render targets now share memory when the card has no room for them.
- F10's Performance, Ultra+ and Potato rows said On after other values had replaced all of theirs.
- Arabic messages longer than one line showed their lines in the wrong order.

**Better**

- F10 and the launcher's Graphics page show the options most players need, and any other one you have changed. "Show every option" (F10: Display, Menu; the launcher: the end of the Graphics page) brings the rest back.

### Even frame pacing, steadier frame generation, options that work

**Fixed**

- Even pacing (the launcher toggle, the Frame Gen profile, the advice card and Autopilot) only timed when a frame began, not when it reached the screen: after a late frame the next one could still come 14 ms later, the judder it was meant to stop. It now spaces the frames as they reach the screen, and a frame a little late no longer lets the next one come early.
- Hold my frame rate (F10) never saw the spare time slept before a present, so grass and object detail it lowered in a busy scene did not come back. It now sees the whole frame's spare time.
- Frame generation at 4x to 6x showed its pictures short, short, short, long (6.9, 6.9, 6.9 and 12.5 ms at 30 fps and 4x). Every picture is now a whole step apart, as at 2x and 3x.
- After one hitch (a 100 ms frame), frame generation spaced the next frames too short and let the game's own pictures go. One hitch no longer moves the spacing, and a frame rate that goes up is followed at once.
- Frame generation on async compute sent its pictures too late from 72 fps up, and both were let go. It now keeps to the frame.
- MVFG (3x to 6x on any card) moved the minimap and wanted stars with the scene. It now generates from the picture without the HUD and puts the HUD back still, as DittoSR does.
- Launcher: adaptive triggers Off really turns the trigger effects off.
- Launcher: HDR10 Off now turns off HDR that was turned on in F10, and HDR turned on in F10 shows as on in the launcher. If HDR ran on for you before, it stays on.
- Launcher: a mod that can't be switched on or off says why, instead of nothing happening.
- Launcher: shader prep waits while the game runs, also when it was started without the launcher.
- Launcher: what you change in F10 in a game started without the launcher, or in a mod hunt round, is kept at the next Play instead of written over.
- Graphics (Glass look): the frame generation past-the-screen warning counts no cap as the game's own 60.

**Faster**

- Less CPU work per draw where many new materials stream in (a city chase): bound render targets were noted again for every new texture. Same on every card.
- Turning on the frame-time log, the mod menu, mods off, HDR10 or a texture detail step no longer makes the next start describe every pipeline again.

## Built from

| In the zip | Built from | Source here |
|---|---|---|
| `ViceLarp.exe`, docs | ViceLarp `e48913e4` | `ViceLarp-e48913e4-source.tar.gz` |
| `bin\larp.exe`, `bin\shader-replace\`, `extras\GG-Extras.asi`, `mods\Kerosene.asi` | ViceLarp `e48913e4` (CI) | `ViceLarp-e48913e4-source.tar.gz` |
| `extras\mods\nocrashcam.asi` | AzaelMew/nocrashcam `cdeea371`, unchanged | `nocrashcam-cdeea371-source.tar.gz` |

ViceLarp is GPL-3.0-or-later (`LICENSE.txt` in the zip; `SOURCE.txt` says where everything's source is). Kerosene with
ViceLarp's fixes is MIT; it is built from Kerosene's source and the fixes in `mods/kerosene-larpcity` of the source
archive. The fonts are SIL OFL.

## Check it

`ViceLarp-e48913e4.zip` SHA-256: `863dcb17446f79a365a2c6e0f3fa95f1067036a2e8d55c520a45128a0f56dea1`. Every file in this folder is in `SHA256SUMS.txt`; every file inside the zip
is in its own `manifest.sha256`. In PowerShell: `Get-FileHash .\ViceLarp-e48913e4.zip -Algorithm SHA256`.

