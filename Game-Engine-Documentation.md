# GameEngine

The `GameEngine` class serves as the core component of the Just Forge Game Engine. It provides functionalities for managing scenes, handling user input, updating game logic, and controlling the overall flow of the game.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)
3. [Protected Member Functions](#protected-member-functions)
4. [Usage Examples](#usage-examples)

## Class Overview

The `GameEngine` class encapsulates the essential elements required for game development, including the rendering window, asset management, and scene transitions. Here's a brief overview of its key components:

- **`gCurrentScene`**: Holds the identifier of the currently active scene.
- **`gCurrentSceneName`**: Stores the name of the current scene.
- **`gWindow`**: Represents the SFML rendering window for graphics display.
- **`gRunning`**: A boolean flag indicating whether the game loop is running.
- **`gPath`**: Path to the game engine's assets.
- **`gAssets`**: Manages game assets such as textures, fonts, and sounds.
- **`gSceneMap`**: A map storing available scenes in the game.

## Public Member Functions

### `GameEngine(const std::string& PATH)`

**Description:** Constructor for the `GameEngine` class.

**Parameters:**
- `PATH`: The path to the game engine's assets.

### `run()`

**Description:** Initiates the game loop, handling user input, updating game logic, and rendering frames.

### `quit()`

**Description:** Exits the game loop, terminating the program.

### `changeScene(std::string SCENENAME, std::shared_ptr<Scene> SCENE, std::string SCENEASSETPATH = "NONE", bool ENDCURRENTSCENE = false, bool INITNEWSCENE = true)`

**Description:** Changes the active scene in the game.

**Parameters:**
- `SCENENAME`: The name of the new scene.
- `SCENE`: A shared pointer to the new scene.
- `SCENEASSETPATH`: The path to assets specific to the new scene (default is "NONE").
- `ENDCURRENTSCENE`: Flag to indicate whether to end the current scene (default is false).
- `INITNEWSCENE`: Flag to indicate whether to initialize the new scene (default is true).

### `getWindow()`

**Description:** Retrieves the SFML rendering window.

**Returns:** A reference to the SFML rendering window.

### `isRunning()`

**Description:** Checks whether the game loop is currently running.

**Returns:** True if the game loop is running, false otherwise.

## Protected Member Functions

### `init(const std::string& ASSETPATH)`

**Description:** Initializes the game engine.

**Parameters:**
- `ASSETPATH`: The path to the game engine's assets.

### `currentScene()`

**Description:** Retrieves a shared pointer to the currently active scene.

### `sUserInput()`

**Description:** Handles user input within the game loop.

### `update()`

**Description:** Updates the game logic within the game loop.

## Usage Examples

```cpp
#include "GameEngine.h"

int main() {
    // Instantiate the GameEngine with the path to assets
    GameEngine gameEngine("path/to/assets");

    // Run the game loop
    gameEngine.run();

    return 0;
}
```