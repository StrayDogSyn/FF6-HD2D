# Final Fantasy VI HD-2D

An unofficial HD-2D player for the SNES version of *Final Fantasy VI*, by **saieno / Saieno Studios**.

Watch the headlamps catch falling snow on the march into Narshe. Press **F1** to see the same moment as it looked on the SNES. Switch back whenever you like. The game keeps running either way.

**You’ll need your own Final Fantasy III (US) or Final Fantasy VI (Japan) SNES ROM.** The downloads include neither a ROM nor a soundtrack.

Curious how the project got here? Read the [full development history](HISTORY.md).

## Trailer

https://github.com/user-attachments/assets/abbb1756-50dd-4346-921a-decf1525ebb7

[Watch on YouTube](https://www.youtube.com/watch?v=Aj09TozyF54) · [Download the trailer](https://github.com/saieno/FF6-HD2D/raw/refs/heads/main/images/FF6-HD-2D-trailer-1080p.mp4) · 1080p · 1:40 · 85.2 MiB

## Screenshots

![Magitek Armor marching to Narshe](images/01-magitek-march.jpg)

| Original | HD-2D |
| --- | --- |
| ![Figaro Castle, original](images/03b-figaro-castle-original.jpg) | ![Figaro Castle, HD-2D](images/03-figaro-castle.jpg) |

| | |
| --- | --- |
| ![Narshe](images/02-narshe.jpg) | ![Lete River](images/04-lete-river.jpg) |
| ![Phantom Train](images/05-phantom-train.jpg) | ![Opera House](images/06-opera-house.jpg) |
| ![Vector](images/07-vector.jpg) | ![Cranes](images/08-cranes.jpg) |
| ![Tritoch](images/09-tritoch.jpg) | ![The Falcon](images/10-falcon.jpg) |
| ![Jidoor](images/13-jidoor.jpg) | ![Kefka](images/12-kefka.jpg) |

![Doma Castle in ultrawide](images/11-doma-ultrawide.jpg)

## Download and play

**[Version 1.0.0a · AMD GPU fix](https://github.com/saieno/FF6-HD2D/releases/tag/1.0.0a)** · [Windows x64 ZIP](https://github.com/saieno/FF6-HD2D/releases/download/1.0.0a/FF6-HD-2D-1.0.0a-windows-x86_64.zip) · [Linux x86-64 tar.gz](https://github.com/saieno/FF6-HD2D/releases/download/1.0.0a/FF6-HD-2D-1.0.0a-linux-x86_64.tar.gz) · [SHA-256 checksums](https://github.com/saieno/FF6-HD2D/releases/download/1.0.0a/SHA256SUMS)

See [all releases](https://github.com/saieno/FF6-HD2D/releases) for release notes. GitHub’s automatic “Source code” archives contain the public project notes and support files only.

Both builds require an **x86-64 computer** and a graphics driver that supports **OpenGL 4.5**.

| Platform | Getting started | Testing |
| --- | --- | --- |
| Windows 10 or 11 | Extract the ZIP. Keep `SDL3.dll` beside `ff6hd.exe` and run `ff6hd.exe`. | Tested on a Windows PC and through Wine on Linux. |
| Linux | Extract the archive. Install the SDL3, libepoxy and FreeType runtime libraries, then run `./ff6hd` from the extracted folder. | Startup tested on an AMD Radeon 880M. Requires glibc 2.43 and GLIBCXX_3.4.32. |

1. Keep the `notices` folder next to the executable. The shaders, data tables, Japanese font and title art are built in.
2. On **Pick the ROM**, browse to your `.sfc` or `.smc` file, or drop it onto the window.
3. Check the revision on **ROM check** and choose **Play**. Let **Preparing graphics** finish. The first launch can take a few minutes. Later launches load the cached programs before the title screen.

To switch ROMs later, open **Options → Game → Change ROM** and restart the player.

### Which version do I have?

The player identifies your ROM on first launch. The US release was called *Final Fantasy III*.

| ROM | HD-2D support |
| --- | --- |
| Final Fantasy III (US 1.0) | Full. Recommended for a first playthrough. |
| Final Fantasy III (US 1.1) or Final Fantasy VI (Japan 1.0) | Partial |
| Day Night Cycle or Revised Old Style Edition (RoSE 1.13) | Partial |

With partial support, the original picture takes over in scenes the renderer can’t identify. Other modified ROMs may behave differently.

### Useful keys

| Keys | Action |
| --- | --- |
| Arrow keys · X · Z · S | Move · Confirm · Cancel · Menu |
| Esc or F10 | Open options and change controls |
| F1 | Switch between HD-2D and the original picture |
| F5 / F9 | Quick save / load the selected slot |
| F11 / F12 | Toggle fullscreen / take a screenshot |

Gamepads work too. Hold **Select + Start** to open options.

### Optional Pixel Remaster soundtrack

If you own the Steam version of the Pixel Remaster, you can import its soundtrack from your own installation. Open the **Audio** page in the options to start. The SNES music stays the default.

### Saves and updates

Each ROM has its own saves. Regular saves live in `saves`, quick slots in `states`, and screenshots in `screenshots`. Back up these folders before updating.

| System | Default data folder |
| --- | --- |
| Windows | `%APPDATA%\ff6-hd2d\` |
| Linux | `~/.local/share/ff6-hd2d/` or `$XDG_DATA_HOME/ff6-hd2d/` |

## How the picture works

LakeSnes runs your ROM. The renderer reads the current scene and uses the original pixel art to build a miniature 3D set. Characters stand upright, lamps light the streets and water catches reflections. The game still controls movement, dialogue and battles.

### Two paths through one square

At the north bridge in Narshe, your party can stand on the deck or walk along the street below. Both routes pass through the same square on the map. Which part of the bridge should cover the characters?

The renderer checks which level the party is on. The bridge test uses two saved views at exactly the same spot, one on each route. Moving even one step to the side could hide the bug.

## Feedback and source availability

This repository is for player downloads, release notes and bug reports. Development is private. The engine source and build tools aren’t published here.

If something looks wrong, [report a bug](https://github.com/saieno/FF6-HD2D/issues/new?template=bug_report.md). Include the release version, ROM revision, operating system, GPU and steps to reproduce it. For a visual issue, try **F12** in both views using **F1** to switch. Please keep ROMs, save states, extracted assets and music out of reports.

## Credits

Created and developed by **saieno / Saieno Studios**. The [Final Fantasy VI disassembly project](https://github.com/everything8215/ff6) documented the game’s memory layout and symbols.

The player uses LakeSnes, SDL3, libepoxy, GLM, FreeType, stb, clHCA, the LZMA SDK, Signalsmith Stretch and DSP, PixelMplus, Liberation and Noto Serif Display. This software is based in part on the work of the FreeType Team. See the included `notices` folder for third-party credits and license terms.

This is an unofficial, non-commercial fan project with no affiliation with or endorsement from Square Enix. The original game, characters, artwork, music and logo belong to Square Enix. The Japanese title emblem is a redrawing of the original logo.
