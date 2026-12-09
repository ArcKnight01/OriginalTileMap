<h1 align="center">OriginalTileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

**Repository:** [github.com/ArcKnight01/OriginalTileMap](https://github.com/ArcKnight01/OriginalTileMap)

## Table of Contents

- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [References](#references)
- [Authors and Contributors](#authors-and-contributors)
- [Notes](#notes)

An early version of my TileMap project -- a simple map creator built in C++ with SFML graphics, featuring dungeon textures.

Its final intent was to serve a grocery store mapping service; this is the early version, before the full TileMap revamp.

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/OriginalTileMap
```

## Build

Open `TileMap/TileMap.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
OriginalTileMap/
├── TileMap/
│   ├── TileMap/
│   │   ├── Textures/
│   │   ├── a.txt
│   │   ├── character.cpp
│   │   ├── character.h
│   │   ├── default.txt
│   │   ├── dungeon.txt
│   │   ├── stdafx.cpp
│   │   ├── stdafx.h
│   │   ├── targetver.h
│   │   ├── Tile.cpp
│   │   ├── Tile.h
│   │   ├── TileMap.cpp
│   │   ├── TileMap.h
│   │   ├── TileMap.vcxproj
│   │   ├── TileMap.vcxproj.filters
│   │   ├── TileMap.vcxproj.user
│   │   └── Unamed_Map.txt
│   └── TileMap.sln
└── README.md
```

## Key Files

- [`TileMap/TileMap.sln`](TileMap/TileMap.sln): Visual Studio solution.
- [`TileMap/TileMap/Tile.cpp`](TileMap/TileMap/Tile.cpp): Implementation of `Tile`.
- [`TileMap/TileMap/Tile.h`](TileMap/TileMap/Tile.h): Declarations for `Tile`.
- [`TileMap/TileMap/TileMap.cpp`](TileMap/TileMap/TileMap.cpp): Implementation of `TileMap`.
- [`TileMap/TileMap/TileMap.h`](TileMap/TileMap/TileMap.h): Declarations for `TileMap`.
- [`TileMap/TileMap/character.cpp`](TileMap/TileMap/character.cpp): Implementation of `character`.
- [`TileMap/TileMap/character.h`](TileMap/TileMap/character.h): Declarations for `character`.
- [`TileMap/TileMap/stdafx.h`](TileMap/TileMap/stdafx.h): Precompiled-header support.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- Checked-out branch is `OldVersion2.0`.

- An early version of the TileMap project: a simple map creator by Aidan Carrier, built in C++ with SFML graphics and featuring dungeon textures. Its final intent was a grocery-store mapping service; this is the early version, before the full TileMap revamp.
- Branch [`arcknight01-folder-copy`](https://github.com/ArcKnight01/OriginalTileMap/tree/arcknight01-folder-copy): same code from the former local copy `ArcKnight01/OriginalTileMap` (`master`), retargeted to toolset `v143`, with a different saved map in `TileMap/TileMap/default.txt`; also lists `TileMap/TileMap/TileMap.h`.

## Notes

- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
