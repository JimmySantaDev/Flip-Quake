# Quake for the Miyoo Flip

Quake through [QuakeSpasm](https://github.com/sezero/quakespasm), set up for the Miyoo Flip running JimmyOS or Zlyme. The release zip copies straight onto the SD card. No game data is included: you add your own copy.

## Install

1. Download `Flip-Quake.zip` from the latest release and unzip it onto the root of the Flip's main SD card. It adds `Roms/Ports (PORTS)/Quake.sh` and the `quakespasm` folder.
2. Copy `PAK0.PAK` and `PAK1.PAK` from the `id1` folder of the original Quake (CD, or the `id1` folder in a Steam or GOG install) into `Roms/Ports (PORTS)/quakespasm/id1/`. The shareware `PAK0.PAK` alone gives the first episode.
3. Optional, for music: put the soundtrack as `track02.ogg` to `track11.ogg` in `quakespasm/id1/music/`.
4. On the Flip, open Ports and start **Quake**.

Without `PAK0.PAK` the port says where the files go and goes back to the menu.

## Flip settings

| Setting | Value | Why |
| --- | --- | --- |
| Frame cap | 60 fps | The Flip's screen rate; anything above it only costs battery |
| FPS counter | Off | |
| Menu and HUD scale | 1.5 | Readable on the 640x480 screen |
| Ports list | Quake only | QuakeSpasm's mod launchers and the free mods they need are left out |

## Controls

PortMaster's QuakeSpasm layout: left stick moves, right stick looks, R1 fires, L1 jumps, A uses the weapon wheel key, X runs, L2 quicksaves, R2 quickloads, Start opens the menu.

## How this repo works

`port.lock` pins the PortMaster build by URL and SHA-256. `files/` holds the Flip launcher. `build.py` downloads the pin, checks it, drops the x86_64 builds and the paths in `drop.txt`, and writes the SD card zip. `names.txt` sets the game's name on the Flip's Ports list and its box art. Publishing a release on GitHub, such as `v1`, builds the zip in GitHub Actions and attaches it to the release.

QuakeSpasm is by Ozkan Sezer and contributors, the GL4ES build is by [Slayer366](https://github.com/Slayer366/quakespasm-for-GL4ES), packaged for handhelds by the [PortMaster](https://portmaster.games) team. This repo only adds the Flip setup.
