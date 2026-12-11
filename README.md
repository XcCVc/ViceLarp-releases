# ViceLarp releases

Release zips of **ViceLarp**: an AMD-tuned build of the LarpCity compatibility layer (`bin\larp.exe`) with its own
launcher (`ViceLarp.exe`). This repository holds only the release zips, their notes and their source archives; there is
nothing to build here.

## Get it

The newest build is always in the [`latest`](latest) folder:

1. Open [`latest/NOTES.md`](latest/NOTES.md) for what changed.
2. Download `latest/ViceLarp-<commit>.zip` (open the file, then *Download raw file*).
3. Unzip it over your Larp folder and start `ViceLarp.exe`.

Already have ViceLarp? You don't need this page: the launcher checks it by itself (Tools, Updates). When a newer build is
here, it downloads the zip into `updates\` in your Larp folder, checks it by size and SHA-256, and offers it; nothing is
installed until you click. "New builds on GitHub" in the same card sets it to check and download, check only, or off.

## What `latest/` holds

| File | What it is |
|---|---|
| `ViceLarp-<commit>.zip` | The build. Every file in it is listed with its SHA-256 in its own `manifest.sha256`. |
| `build.txt` | Which build the zip is (version, commit, time). The launcher reads this before downloading anything. |
| `release.txt` | The zip's name and size, for the launcher. |
| `NOTES.md` | What changed, and which program in the zip was built from which commit. |
| `SHA256SUMS.txt` | The SHA-256 of every file in the folder. |
| `ViceLarp-<commit>-source.tar.gz` | ViceLarp's complete source at a commit: one for each commit a program in the zip was built from. |
| `nocrashcam-<commit>-source.tar.gz` | The source of the bundled nocrashcam mod, at the commit it was built from. |

Earlier builds, each with its source, stay in this repository's history (the commits that changed `latest/`). A build
published on the Releases page instead is read by the launcher too; it takes whichever is newer.

Check a download yourself in PowerShell: `Get-FileHash .\ViceLarp-<commit>.zip -Algorithm SHA256`, and compare it with
the zip's line in `SHA256SUMS.txt`.

## Licences

ViceLarp is free software under the GNU General Public License, version 3 or later; the zip carries the licence as
`LICENSE.txt`, and `SOURCE.txt` says where everything's source is. The other programs and files in the zip keep their own
licences, each shipped beside them: nocrashcam (GPL-3.0-only), Kerosene with ViceLarp's fixes (MIT), and the fonts in
`fonts\` (SIL Open Font License).

The game itself is not here: ViceLarp needs your own copy.
