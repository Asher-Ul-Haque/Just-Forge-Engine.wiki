# DOCUMENTATION

***

Index-
- [Definitions](#Definitions)
- [Platform Layer](#platform-layer)
- [Application Layer and Entry Point](#application-layer-and-entry-point)
- [Systems](#systems)
   - [Logging System](#asserts-and-logging)
   - [Memory System](#memory-system)
   - [Input System](#input-system)
   - [Event System](#event-system)
- Data Structures-
  - [Lists](#lists)

***

## Definitions
_The related files are [here](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/defines.h)_
- I am not going to use <stdbool.h>  just because. No real reason. So, we need our own boolean data types.
- If we are compiling using gcc or clang compilers, we will define STATIC_ASSERT like they do, ensuring that we have consistent code independent of the compiler used.
- We do a simple platform detection to define our API functions, export, and import from the engine dll or so file.

***

## Application Layer and Entry Point
_The related files are here: [entry.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/entry.h), [game_types.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/game_types.h), [application.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/core/application.h), [application.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/core/application.c), [game.h : part of testing](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/tester/src/game.h), [game.c : part of testing](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/tester/src/game.c)_

### Application Layer
- The main intention is to provide the game developer with some helpful functions instead of exposing the entire source code of how the engine creates a game. 
- The application layer has an application configuration struct, which holds the information about the game window, such as width, height, title, etc
- Two functions are exposed: create an application and run the application.
- The create application function creates the application and throws an error if the application is attempted to be created more than once. It initialises the subsystems and initialises the game with all the window configurations.
- The run application function is the main game loop, and it is called the render and update function while the application runs. 
- The game struct is simply an application configuration, function pointers to initialize, update, render and behaviour function pointers, and a void pointer for the current game state.

### Entry Point
- This section is where the game engine communicates with the game executable. 
- The main function is defined here.
- The main function creates a game, starts playing it, and throws errors if something goes wrong. Something here means: not able to create the game (FATAL), function pointers to game functions are NULL (FATAL), couldn't create application (INFO), abrupt shutdown (INFO)

***

## Platform Layer
_The related files are here: [platform.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/platform/platform.h), [platform_win32.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/platform/platform_win32.c) and [platform_linux.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/platform/platform_win32.c)_
- The platform layer allows the game engine to be agnostic about which platform or operating system it runs on. 
- The header file's implementation changes depending on the current os. When the program is compiled for Windows, the Linux file is not compiled and vice versa
- The platform layer is completely invisible to the game developer. As a game developer, do not worry about how the operating system works.
- The platform layer has 4 types of functionality-
  - System functions: initialise, shutdown and talk to the os
  - Memory functions: allocate, free, zero, copy
  - Console writing: write console output or error
  - Time functions: sleep or get time
  - Windowing, the platform layer is responsible for creating the window for the game

***

# SYSTEMS

***

## Asserts and Logging
_The related files are here: [asserts.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/asserts.h) [asserts.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/asserts.c) and [logger.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/logger.h)_
### Assertion
- We have a simple toggle to turn assertions on or off as a macro.
- We have one base function template reportAssertionFailure, and all the main functions defined as macros are simple implementations.
- Assertion functions use the logger to function. Assertion failures are classified as a FATAL message.
### Logging
- Logging has 6 classes:
  - FATAL: absolutely bad, game won't run at all; what are you doing bro
  - ERROR: very bad, game might crash, might recover
  - WARNING: are you sure about that
  - INFO: some information
  - DEBUG: some debug information
  - TRACE: become verbose and tell everything
- Everything except FATAL and ERROR can be toggled off in a release build.
- The logger can be initialized and shutdown
- Similar to assertions, there is one base function template, and other function macros use it to log messages of different types.

***

## Memory System
_The related files are [memory.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/memory.h) and [memory.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/memory.c)_
- The point of the memory system is to able to track memory as it is allocated and freed, let the engine have more refined control over allocations of memory
- Memory has multiple classes-
  - NONE     
  - ARRAY
  - LIST
  - DICTIONARY
  - CIRCULAR QUEUE
  - BST
  - STRING
  - APPLICATION
  - TASK
  - TEXTURE
  - MATERIAL
  - RENDERER
  - GAME
  - TRANSFORM
  - ENTITY
  - ENTITY NODE
  - SCENE
  - MAX
- All the functions of the memory system are exposed to the game developer and are recommended to be used for making games
- You can allocate, free, copy, set, zero out memory and get the stats as a nice string
- It is possible but warned against to allocate or free memory with no class or NONE class