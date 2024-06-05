# DOCUMENTATION

***

## This is the documentation for Just-Forge-Engine

Index-
- [Definitions](#Definitions)
- [Platform Layer](#platform-layer)
- [Application Layer and Entry Point](#application-layer-and-entry-point)
- [Systems](#systems)
   - [Logging System](#asserts-and-logging)
   - [Memory System](#memory-system)
   - [Input System](#input-system)
   - [Event System](#event-system)
- [Data Structures](#data-structures)
  - [Lists](#lists)
- [Renderer](#renderer)
  - [Backend](#backend)
  - [Frontend](#frontend)
  - [Vulkan](#vulkan)
    - [frontend](#vulkan-frontend)
    - [backend](#vulkan-backend)
    - [platform](#vulkan-platform)
    - [device](#vulkan-device)
    - [swapchain](#vulkan-swapchain)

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
- It is possible but warned against allocating or free memory with no class or NONE class
- The memory layer uses these tags to allocate, free and reallocate memory faster.

***

## Input System
_The related files are [input.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/input.h) nad [input.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/input.c)_
- The input system, much like other systems, works to make the engine agnostic of the input devices and operating system
- The input devices have their possible inputs enumerated
- The input layer provides a nice interface to the game developer
  - Find out if a key or mouse button is pressed
  - Find out if a key or mouse button was pressed
  - Get the current and previous mouse position
- The actual input is extracted from the platform layer and passed through these functions
- The input is queried at the end of a frame, i.e. after the frame has been rendered and the game updated.

***

## Event system
_The related files are [event.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/event.h) and [event.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/core/event.c)_
- This is one of the most complex systems in place
- First of all, there are event codes (0-255 reserved for the system). These codes tell the system what kind of event is being polled. Take, for example, EVENT_CODE_APPLICATION_QUIT, which tells the application to quit
- Then, there is the event context. Which tells the system, hey we got this type of event (say key press) what is the context, what do we know about it (which key was pressed).
- So the context is just data about that event. I have given 16 bytes to this context data. This could be divided into two numbers of 8 bytes, 4 numbers of 4 bytes, 8 numbers of 2 bytes or 16 numbers of 1 byte each. 
- Now, you can register to listen for events and unregister when you don't want to listen anymore. You can also trigger an event
- When you register or unregister, you are required to pass in as an argument, a callback function
- The callback function must return a bool8, take in as input the event sender, event listener, event code and context. When the function returns TRUE, it is assumed that the event has been handled and it is killed of then, i.e. other listeners would not receive the event. If the callback function returns FALSE, the event will be received by other listeners if they exist
- You can only add unique sender and listener pairs to register or unregister for an event.

***

# DATA STRUCTURES

***

## List
_The related files are [list.h](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/dataStructures/list.h) and [list.c](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/dataStructures/list.c)_
- The list data structure is better known as a vector or dynamic array from C++. I call it a list because of the mathematical significance of the term 'vector'
- The list data structure is just an array of size_t or unsigned long long. The first three indices store the capacity (how many elements can be stored), length (how many elements are stored), and stride (how many bytes is one element in the array)
- The list has functions like create, destroy, append, pop, insert, remove and some query functions to get a list's capacity, length and stride. Also, the list can be resized using a resize function. There are also functions to manually set the capacity, length and stride and, lastly, a function to reserve some amount of memory.
- The list create function adds 3 to the list pointer to be used simply as an array and looped through. you can do list[0] and get the first element instead of the listCacity.
- The pop and remove functions ask a pointer to update the value.
- You can also change
