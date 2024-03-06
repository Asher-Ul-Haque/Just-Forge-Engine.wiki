# Scene Class Documentation

The `Scene` class represents an abstract scene in the Just Forge Game Engine. Scenes are essential for organizing and managing different sections of the game, providing a modular and organized structure. A sample scene has been made

## Table of Contents

1. [Class Overview](#class-overview)
2. [Protected Member Variables](#protected-member-variables)

## Class Overview

The `Scene` class serves as an abstract base class for implementing specific game scenes. It provides a framework for initializing scenes, updating game logic, handling user actions, and managing assets. Here's an overview of its key components:

- **`sceneGameEngine`**: A pointer to the `GameEngine` instance associated with the scene.
- **`sceneEntityManager`**: Manages entities within the scene using the Entity-Component-System (ECS) architecture.
- **`sceneCurrentFrame`**: Tracks the current frame number within the scene.
- **`simulationSpeed`**: Represents the speed at which the scene simulation progresses.
- **`sceneHasEnded`**: Indicates whether the scene has reached its end.
- **`scenePaused`**: Flags whether the scene is currently paused.
- **`sceneActionMap`**: Maps input keys to corresponding action names for user interaction.

## Protected Member Variables

- **`setPaused(bool PAUSED)`**: Sets the pause state of the scene.

## Public Member Functions

### `Scene()`

**Description:** Default constructor for the `Scene` class.

### `Scene(GameEngine * SCENEGAMEENGINE)`

**Description:** Constructor for the `Scene` class, accepting a pointer to the associated `GameEngine` instance.

### `Scene(GameEngine * SCENEGAMEENGINE, const std::string& LEVELPATH)`

**Description:** Constructor for the `Scene` class, accepting a pointer to the associated `GameEngine` instance and a path to the level.

### `onEnd()`

**Description:** Pure virtual function to be implemented by derived classes. Called when the scene is ending.

### `init()`

**Description:** Pure virtual function to be implemented by derived classes. Initializes the scene.

### `sDoAction(const Action& ACTION)`

**Description:** Pure virtual function to be implemented by derived classes. Performs actions based on user input.

### `sRender()`

**Description:** Pure virtual function to be implemented by derived classes. Renders the scene.

### `update()`

**Description:** Pure virtual function to be implemented by derived classes. Updates the game logic.

### `registerAction(int INPUTKEY, const std::string& ACTIONNAME)`

**Description:** Pure virtual function to be implemented by derived classes. Registers an action for a specific input key.

### `drawLine(const Vector2D& POINT1, const Vector2D& POINT2)`

**Description:** Virtual function to be optionally implemented by derived classes. Draws a line between two points.

### `collectAnimationAssets(std::vector<std::string> ASSETS)`

**Description:** Pure virtual function to be implemented by derived classes. Collects animation assets.

### `collectFontAssets(std::vector<std::string> ASSETS)`

**Description:** Pure virtual function to be implemented by derived classes. Collects font assets.

### `collectTextureAssets(std::vector<std::string> ASSETS)`

**Description:** Pure virtual function to be implemented by derived classes. Collects texture assets.

### `collectSoundAssets(std::vector<std::string> ASSETS)`

**Description:** Pure virtual function to be implemented by derived classes. Collects sound assets.

### `collectMusicAssets(std::vector<std::string> ASSETS)`

**Description:** Pure virtual function to be implemented by derived classes. Collects music assets.

### `currentFrame()`

**Description:** Returns the current frame number within the scene.

### `getActionMap()`

**Description:** Returns the action map mapping input keys to action names.

### `hasEnded()`

**Description:** Returns whether the scene has ended or is paused.
