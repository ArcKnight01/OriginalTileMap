<h1 align="center">OriginalTileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/graphics-SFML-8CC445" alt="SFML" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
</p>

This is a simple Map creator created by Aidan Carrier, created using SFML graphics, and with nice dungeon textures.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

Its final intent is to be used as part of a project for a grocery store mapping service, but this is just an early version of it before the full one.

## Build

Open the solution in Visual Studio (project toolset `v143`) with SFML configured, then build and run the x64 configuration.

## Dependencies

- [SFML](https://www.sfml-dev.org/): Graphics, windowing, and text rendering.

## File Structure

```text
OriginalTileMap/
├── TileMap/
│   ├── TileMap/
│   │   ├── Textures/
│   │   ├── character.cpp
│   │   ├── character.h
│   │   ├── stdafx.cpp
│   │   ├── stdafx.h
│   │   ├── targetver.h
│   │   ├── Tile.cpp
│   │   ├── Tile.h
│   │   ├── TileMap.cpp
│   │   ├── TileMap.h
│   │   ├── TileMap.vcxproj
│   │   ├── TileMap.vcxproj.filters
│   │   ├── a.txt
│   │   ├── default.txt
│   │   ├── dungeon.txt
│   │   └── Unamed_Map.txt
│   └── TileMap.sln
└── README.md
```

- [`TileMap/TileMap.sln`](TileMap/TileMap.sln): Visual Studio solution.

## Key Files

- [`TileMap/TileMap/TileMap.cpp`](TileMap/TileMap/TileMap.cpp): Program entry point and SFML window/main loop (based on the iD Tech Game Plan SFML template).
- [`TileMap/TileMap/Tile.cpp`](TileMap/TileMap/Tile.cpp) / [`TileMap/TileMap/Tile.h`](TileMap/TileMap/Tile.h): Tile class.
- [`TileMap/TileMap/character.cpp`](TileMap/TileMap/character.cpp) / [`TileMap/TileMap/character.h`](TileMap/TileMap/character.h): Character class.
- [`TileMap/TileMap/Textures/`](TileMap/TileMap/Textures/): Tile textures (start, end, checkpoint, floor, wall, empty).
- `TileMap/TileMap/*.txt`: Saved map data files (`default.txt`, `dungeon.txt`, `Unamed_Map.txt`, `a.txt`).
- [`TileMap/TileMap/TileMap.h`](TileMap/TileMap/TileMap.h): TileMap header.

## References

- [GitHub repository](https://github.com/ArcKnight01/OriginalTileMap)

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01): Author.
