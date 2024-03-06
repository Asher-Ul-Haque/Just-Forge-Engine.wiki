# Physics Engine Documentation

The `Physics` class and `Vector2D` class form the core of the physics engine in the Just Forge Game Engine. The `Physics` class provides static methods for calculating overlap between entities, while the `Vector2D` class represents a 2D vector with various mathematical operations.

## Table of Contents

1. [Physics Class Overview](#physics-class-overview)
2. [Vector2D Class Overview](#vector2d-class-overview)

## Physics Class Overview

The `Physics` class contains static methods for performing physics-related calculations, particularly focusing on determining overlap between entities.

### Public Static Methods

#### `getOverlap(std::shared_ptr<Entity> ENTITYA, std::shared_ptr<Entity> ENTITYB)`

**Description:** Calculates and returns the overlap vector between two entities.

**Parameters:**
- `ENTITYA`: A shared pointer to the first entity.
- `ENTITYB`: A shared pointer to the second entity.

**Returns:** A `Vector2D` representing the overlap between the two entities.

#### `getPreviousOverlap(std::shared_ptr<Entity> ENTITYA, std::shared_ptr<Entity> ENTITYB)`

**Description:** Calculates and returns the previous overlap vector between two entities. Useful for tracking changes in overlap over time.

**Parameters:**
- `ENTITYA`: A shared pointer to the first entity.
- `ENTITYB`: A shared pointer to the second entity.

**Returns:** A `Vector2D` representing the previous overlap between the two entities.

## Vector2D Class Overview

The `Vector2D` class represents a 2D vector with various mathematical operations.

### Public Member Variables

- **`x`**: The x-component of the vector.
- **`y`**: The y-component of the vector.

### Public Member Functions

#### `Vector2D()`

**Description:** Default constructor for the `Vector2D` class. Initializes the vector to (0, 0).

#### `Vector2D(float X, float Y)`

**Description:** Constructor for the `Vector2D` class. Initializes the vector with specified x and y components.

#### Operator Overload

- `==`, `!=`, `+`, `-`, `/`, `*`
- `+=`, `-=`, `*=`, `/=`
- `crossMultiply2D`, `dotMultiply`

#### Other Methods

- `distanceSquared`
- `distance`
- `lengthSquared`
- `length`
- `normalise`
- `getAngle`
- `rotate`
