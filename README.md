# TheGame

A small 2D game made in a few days during an Epitech game jam (Nice, December 2023), written in C++ with SFML.

<p align="center">
  <img src=".github/screenshots/runner.png" alt="Runner mode" width="480">
  <img src=".github/screenshots/get-chair.png" alt="Get Chair mode" width="480">
</p>

## Game modes

- **Get Chair**: move around the arena and avoid the enemy and the obstacles for 60 seconds. Touching either one ends the game.
- **Runner**: a side-scrolling run along the seafront of Nice.

Pick a mode by clicking its picture in the menu. After a game over you can restart or go back to the menu.

| Key | Action |
|---|---|
| Arrow keys | Move |
| `P` | Show or hide hitboxes |
| `Escape` | Quit |

## Build

Requirements: a C++14 compiler, CMake ≥ 3.10 and Ninja. SFML 2.5.1 is downloaded and built by CMake.

```sh
./build.sh      # Linux / macOS (or: make)
build.bat       # Windows
./TheGame       # the binary is written at the root of the repository
```

The map editor is built separately with `make editor`.

## Project structure

```
src/
├── manager/    # Core loop, scenes, entities, music and sounds
├── scenes/     # Menu, Get Chair, Runner, Game over
├── entities/   # Player, Enemy, buttons, texts, tiles
├── renderer/   # SFML renderer behind the IRenderer interface
└── map/        # Tile map loaded from assets/maps
map_editor/     # Standalone tile map editor
assets/         # Images, fonts, maps, music and sounds
```

## Team

[@lionelrs](https://github.com/lionelrs) (Lionel Silva), [@AlexandreDFM](https://github.com/AlexandreDFM), [@cram0](https://github.com/cram0) (Julien Augugliaro), [@Livoooo](https://github.com/Livoooo) and [@frenchkiwi](https://github.com/frenchkiwi) (Raphaël Launay).

## License

The source code is released under the [MIT License](LICENSE). Third-party assets (music, sounds, fonts, images) remain the property of their respective authors and are not covered by this license.
