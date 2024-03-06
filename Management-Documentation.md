# Management Documentation

The `Management` module in the Just Forge Game Engine is responsible for the efficient handling and organization of assets, animations, and actions within the game. This module consists of three key components: 
* [Assets](#assets-class-documentation)
* [Animations](#animations-class-documentation)
* [Actions](#actions-class-documentation). 

These classes collaborate to streamline the management of resources, provide dynamic animations, and define user actions, contributing to a more structured and organized game development process.

***

# Assets Class Documentation

The `Assets` class in the Just Forge Game Engine serves as a central hub for managing various types of game assets, including textures, fonts, sounds, music, and animations. This documentation outlines the structure and functionality of the `Assets` class, offering insights for developers interested in efficiently handling and organizing assets within their game.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)

## Class Overview

The `Assets` class is designed to organize and facilitate the loading of different types of assets in a game. It contains sub-structures for texture assets, font assets, sound assets, music assets, and animation assets. Here's a brief overview of its key components:

- **`gPath`**: A string representing the base path for asset loading.
- **`TextureAsset`**: A structure defining texture assets with a name and path.
- **`FontAsset`**: A structure defining font assets with a name and path.
- **`SoundAsset`**: A structure defining sound assets with a name and path.
- **`MusicAsset`**: A structure defining music assets with a name and path.
- **`AnimationAsset`**: A structure defining animation assets with a name, sprite sheet path, frame count, speed, and frame size.

## Public Member Functions

### `Assets()`

**Description:** Default constructor for the `Assets` class. Initializes the assets with default values.

### `loadFromFile(const std::string& PATH)`

**Description:** Loads asset information from a specified file.

**Parameters:**
- `PATH`: The path to the asset information file.

### `getPath()`

**Description:** Returns the base path for asset loading.

**Returns:** A constant reference to the base path string.

### `setPath(const std::string& PATH)`

**Description:** Sets the base path for asset loading.

**Parameters:**
- `PATH`: The new base path.

### `getAssets()`

**Description:** Returns a shared pointer to the structure containing all loaded assets.

**Returns:** A shared pointer to the `allAssets` structure containing texture, font, sound, music, and animation assets.

***

# Animation Class Documentation

The `Animation` class in the Just Forge Game Engine is designed to handle sprite-based animations, providing a versatile solution for incorporating dynamic visual elements into the game. This documentation outlines the structure and functionality of the `Animation` class, offering insights for developers interested in creating and managing animations within their game.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)

## Class Overview

The `Animation` class encapsulates the essential elements required for managing sprite-based animations. Here's a brief overview of its key components:

- **`aSpriteSheet`**: An SFML texture representing the sprite sheet containing animation frames.
- **`aSpriteSheetPath`**: A string indicating the path to the sprite sheet.
- **`aName`**: A string representing the unique name of the animation.
- **`aCurrentFrame`**: The current frame index within the animation.
- **`aSprite`**: A pointer to the SFML sprite used for rendering the animation.
- **`aFrameCount`**: The total number of frames in the animation.
- **`aSize`**: A 2D vector representing the size of each animation frame.
- **`aSpeed`**: The speed at which the animation progresses.
- **`aloop`**: A boolean indicating whether the animation should loop.

## Public Member Functions

### `Animation()`

**Description:** Default constructor for the `Animation` class. Initializes an animation with default values.

### `Animation(std::string& NAME, sf::Sprite* SPRITE, std::string& SPRITESHEETPATH, size_t FRAMECOUNT, size_t SPEED, Vector2D SIZE, bool LOOP = true)`

**Description:** Constructor for the `Animation` class. Initializes an animation with the provided parameters.

### `update()`

**Description:** Updates the animation frame based on the current speed.

### `getSize()`

**Description:** Returns the size of each animation frame.

**Returns:** A constant reference to the `Vector2D` representing the size.

### `getName()`

**Description:** Returns the name of the animation.

**Returns:** A constant reference to the name string.

### `getSpriteSheetPath()`

**Description:** Returns the path to the sprite sheet.

**Returns:** A constant reference to the sprite sheet path string.

### `hasEnded()`

**Description:** Checks whether the animation has reached its end.

**Returns:** True if the animation has ended, false otherwise.


***

# Actions Class Documentation

The `Action` class in the Just Forge Game Engine represents a fundamental unit for defining user actions within the game. Each action consists of a unique name and type, providing a standardized way to manage and handle user inputs. This documentation outlines the structure and functionality of the `Action` class, offering insights for developers interested in incorporating and managing user actions within their game.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)

## Class Overview

The `Action` class encapsulates the essential elements required for defining and identifying user actions. Here's a brief overview of its key components:

- **`aName`**: A string representing the unique name of the action.
- **`aType`**: A string indicating the type or category of the action.

## Public Member Functions

### `Action()`

**Description:** Default constructor for the `Action` class. Initializes an action with empty strings for name and type.

### `Action(const std::string &NAME, const std::string& TYPE)`

**Description:** Constructor for the `Action` class. Initializes an action with the provided name and type.

### `getName()`

**Description:** Returns the name of the action.

**Returns:** A constant reference to the name string.

### `getType()`

**Description:** Returns the type of the action.

**Returns:** A constant reference to the type string.
