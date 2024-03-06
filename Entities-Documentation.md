# Entity System Documentation

The entity system in the Just Forge Game Engine forms the backbone for managing game entities, providing a flexible and modular approach to constructing and organizing game elements. This documentation delves into the intricacies of the entity system, detailing key components such as  
* [Components](#components-class-documentation)
* [Entity](#entity-class-documentation) 
* [EntityManager](#entitymanager-class-documentation). 

Developers will find comprehensive insights into creating and manipulating entities within the game using these essential building blocks.

***
# Components Class Documentation

The `Components` module in the Just Forge Game Engine comprises a set of essential classes representing various attributes and behaviors of game entities. These components facilitate the creation and customization of entities, allowing developers to define their appearance, movement, collision behavior, and more. This documentation explores the key components within the `Components` module: [CTransform](#ctransform-class-documentation), [CSprite](#csprite-class-documentation), [CCollision](#ccollision-class-documentation), [CScore](#cscore-class-documentation), [CLifespan](#clifespan-class-documentation), [CInput](#cinput-class-documentation), [CState](#cstate-class-documentation), [CHitBox](#chitbox-class-documentation), [CGravity](#cgravity-class-documentation), and [CTexture](#ctexture-class-documentation). Developers will gain insights into utilizing these components to create dynamic and interactive game entities.

## Table of Contents

1. [CTransform Class Documentation](#ctransform-class-documentation)
2. [CSprite Class Documentation](#csprite-class-documentation)
3. [CCollision Class Documentation](#ccollision-class-documentation)
4. [CScore Class Documentation](#cscore-class-documentation)
5. [CLifespan Class Documentation](#clifespan-class-documentation)
6. [CInput Class Documentation](#cinput-class-documentation)
7. [CState Class Documentation](#cstate-class-documentation)
8. [CHitBox Class Documentation](#chitbox-class-documentation)
9. [CGravity Class Documentation](#cgravity-class-documentation)
10. [CTexture Class Documentation](#ctexture-class-documentation)

## CTransform Class Documentation

The `CTransform` class represents the transformation attributes of a game entity, including position, velocity, scale, and angle. Developers can use this component to define the spatial properties of entities within the game.

## CSprite Class Documentation

The `CSprite` class is designed for rendering game entities. It encapsulates information about the size and SFML sprite associated with an entity, facilitating visual representation in the game.

## CCollision Class Documentation

The `CCollision` class provides functionality for collision detection in the game. It includes data about the sprite of another entity involved in collisions.

## CScore Class Documentation

The `CScore` class enables the tracking of scores for entities within the game. Developers can use this component to implement scoring mechanics for various game elements.

## CLifespan Class Documentation

The `CLifespan` class allows developers to manage the lifespan of entities by tracking the remaining and total lifespan. This component is useful for implementing time-dependent behaviors in the game.

## CInput Class Documentation

The `CInput` class handles user input for entities. Developers can use this component to define how entities respond to keyboard or other input devices.

## CState Class Documentation

The `CState` class represents the state of entities within the game. It provides a flexible way to manage and track the current state of different game elements.

## CHitBox Class Documentation

The `CHitBox` class facilitates collision detection by defining a hitbox for entities. It includes information about the position, size, and previous position of the hitbox.

## CGravity Class Documentation

The `CGravity` class introduces gravity to entities by defining a gravity value. This component enables developers to implement gravity-related behaviors in the game.

## CTexture Class Documentation

The `CTexture` class associates an entity with a specific texture, providing visual representation. It includes information about the texture name, sprite sheet path, frame count, and animation speed.

***

# Entity Class Documentation

The `Entity` class in the Just Forge Game Engine represents fundamental building blocks within the game, each comprising a set of components that define its attributes and behavior. Entities are managed by the `EntityManager` and can have various components such as `CTransform`, `CLifespan`, `CInput`, `CHitBox`, `CTexture`, `CGravity`, `CState`, and `CSprite`. This documentation provides insights into the structure and functionality of the `Entity` class, offering guidance for developers on creating, modifying, and managing game entities.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)

## Class Overview

The `Entity` class encapsulates the essential elements required for creating and managing game entities. Here's a brief overview of its key components:

- **`eAlive`**: A boolean indicating whether the entity is alive or destroyed.
- **`eTag`**: A string representing the tag or category of the entity.
- **`eID`**: A unique identifier for the entity.
- **`eComponents`**: A tuple containing various components such as `CTransform`, `CLifespan`, `CInput`, `CHitBox`, `CTexture`, `CGravity`, `CState`, and `CSprite`.
- **`eComponentPresence`**: An array indicating the presence of components within the entity.

## Public Member Functions

### `Entity(const size_t& ID, const std::string& TAG)`

**Description:** Constructor for the `Entity` class. Initializes the entity with a unique ID and tag.

**Parameters:**
- `ID`: A unique identifier for the entity.
- `TAG`: A string representing the tag or category of the entity.

### `template<typename T, typename... TArgs> T& addComponent(TArgs&&... EARGS)`

**Description:** Adds a new component of type `T` to the entity.

**Parameters:**
- `EARGS`: Additional arguments required for constructing the component.

**Returns:** A reference to the added component.

### `template<typename T> bool hasComponent() const`

**Description:** Checks if the entity has a component of type `T`.

**Returns:** `true` if the entity has the component, `false` otherwise.

### `template<typename T> void removeComponent()`

**Description:** Removes the component of type `T` from the entity.

### `template<typename T> T& getComponent()`

**Description:** Retrieves the component of type `T` from the entity.

**Returns:** A reference to the specified component.

### `const std::string& getTag() const`

**Description:** Gets the tag of the entity.

**Returns:** A constant reference to the entity's tag.

### `bool isActive() const`

**Description:** Checks if the entity is active (alive).

**Returns:** `true` if the entity is alive, `false` otherwise.

### `size_t getID() const`

**Description:** Gets the unique identifier of the entity.

**Returns:** The unique identifier of the entity.

### `void destroy()`

**Description:** Marks the entity as destroyed.

**Note:** This does not immediately remove the entity but flags it for destruction.

***

# EntityManager Class Documentation

The `EntityManager` class in the Just Forge Game Engine is responsible for the creation, management, and updating of game entities. This documentation provides insights into the structure and functionality of the `EntityManager` class, guiding developers on the usage of entity-related operations such as creation, deletion, and retrieval.

## Table of Contents

1. [Class Overview](#class-overview)
2. [Public Member Functions](#public-member-functions)

## Class Overview

The `EntityManager` class serves as a central hub for handling game entities. It maintains a collection of entities, categorizes them based on tags, and handles the addition and removal of entities during runtime. It manages memory by component instead of by entity for cache hit optimisation, making the game engine very fast. Here's a brief overview of its key components:

- **`mEntities`**: A vector containing all active entities.
- **`mEntitiesToAdd`**: A vector containing entities scheduled for addition.
- **`mEntitiesToDelete`**: A vector containing entities scheduled for deletion.
- **`mEntityMap`**: A map categorizing entities based on their tags.
- **`mTotalEntities`**: A count of the total number of entities.

## Public Member Functions

### `EntityManager()`

**Description:** Default constructor for the `EntityManager` class. Initializes the entity manager with default values.

### `void update()`

**Description:** Updates the entity manager, removing dead entities and processing pending additions and deletions.

### `std::shared_ptr<Entity> createEntity(const std::string& TAG)`

**Description:** Creates a new entity with the specified tag and returns a shared pointer to it.

**Parameters:**
- `TAG`: A string representing the tag or category of the entity.

**Returns:** A shared pointer to the newly created entity.

### `const EntityVector& getEntities()`

**Description:** Retrieves all active entities.

**Returns:** A constant reference to the vector containing all active entities.

### `const EntityVector& getEntities(const std::string &TAG)`

**Description:** Retrieves entities based on the specified tag.

**Parameters:**
- `TAG`: A string representing the tag or category of the entities.

**Returns:** A constant reference to the vector containing entities with the specified tag.

### `void killEntity(std::shared_ptr<Entity> ENTITY)`

**Description:** Schedules the specified entity for deletion.

**Parameters:**
- `ENTITY`: A shared pointer to the entity to be deleted.

### `void setTag(std::shared_ptr<Entity> ENTITY, const std::string &TAG)`

**Description:** Sets the tag of the specified entity.

**Parameters:**
- `ENTITY`: A shared pointer to the entity.
- `TAG`: A string representing the new tag or category of the entity.

### `void setAnimation(std::shared_ptr<Entity> ENTITY, const std::vector<std::string> ANIMATION)`

**Description:** Sets the animation for the specified entity based on the provided animation asset names.

**Parameters:**
- `ENTITY`: A shared pointer to the entity.
- `ANIMATION`: A vector of strings representing the names of animation assets.

**Note:** This function allows entities to be associated with specific animations, enhancing visual representation in the game.

