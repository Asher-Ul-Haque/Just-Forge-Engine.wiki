# DOCUMENTATION

***

Index-
- [Definitions](#Definitions)
- [Asserts and Logging](#asserts-and-logging)
- [Application Layer and Entry Point](#application-layer-and-entry-point)

***

## Definitions
_The related files are [here](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/defines.h)_
- I am not going to use <stdbool.h>  just because. No real reason. So, we need our own boolean data types.
- If we are compiling using gcc or clang compilers, we will define STATIC_ASSERT like they do, ensuring that we have consistent code independent of the compiler used.
- We do a simple platform detection to define our API functions, export, and import from the engine dll or so file.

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

## Application Layer and Entry Point
_The related files are here: [entry.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/entry.h), [game_types.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/game_types.h), [application.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/core/application.h), [application.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/engine/src/core/application.c), [game.h : part of testing](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/tester/src/game.h), [game.c : part of testing](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/Just-Forge-3D/tester/src/game.c)_

### Application Layer
- The main intention is to provide the game developer with some helpful functions instead of exposing the entire source code of how the engine creates a game. 
- The application layer has an application configuration struct, which holds the information about the game window, such as width, height, title, etc
- Two functions are exposed: create application and runApplication.
- The create application function creates the application and throws an error if the application is attempted to be created more than once. It initialises the subsystems and initialises the game with all the window configuration.
- The run application function simply is the main game loop and it calls the render and update function while the application runs. 
- The game struct is simply an application configuration, function pointers to initialize, update, render and behaviour function pointers along with a void pointer for the current game state.

### Entry Point
- This section is where the game engine communicates with the game executable. 
- The main function is defined here.
- The main function creates a game and starts playing it and throws errors if something goes wrong. Something here means: not able to create the game (FATAL), function pointers to game functions are NULL (FATAL), couldn't create application (INFO), abrupt shutdown (INFO)