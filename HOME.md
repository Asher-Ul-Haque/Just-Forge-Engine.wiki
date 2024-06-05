# WELCOME TO THE JUST-FORGE ENGINE WIKI


#### The Just Forge Engine is a 3D game engine written entirely in C with OpenGL/Vulkan/DirectX/Metal as the graphics library

**TABLE OF CONTENTS**

1. [PLATFORM SUPPORT](#platform-support)
2. [PROJECT STRUCTURE](#project-structure)
3. [PROPOSED FEATURES](#proposed-features)
4. [ARCHITECTURE](#architecture)
5. [DOCUMENTATION](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/wiki/DOCUMENTATION)


***

## PLATFORM SUPPORT

### Operating Systems
1. Windows (I will test on Windows 7 32-bit and Windows 11 64-bit Home)
2. Linux (I will test on Debian 12 32-bit and Debian 12 64-bit)

### Compiler
1. Clang compiler for C for cross-platform support

***

## PROJECT STRUCTURE

- **Just Forge Engine**: This will be a DLL or so
- **Hot reloading**: Another DLL or so which the game points to, where the game can be recompiled while the application is running
- **Game application**: This will be a lightweight executable of the actual game linking the engine
- **Tester**: A game application that will test the game engine feature
- **Forge Factory**: The editor executable is separate from the engine, allowing one to create a game using an editor. This also prevents the actual game from shipping with the editor code, reducing bloat. It will enable the game and editor to run at the same time.

***

## PROPOSED FEATURES

_NOT EXHAUSTIVE OR FINAL_

- **A lightweight cross-platform build system**: a bash file to build the engine.
- **Low-level utilities and data structures**: dynamic arrays, BST, linked lists etc
- **Platform layer**: handles OS-specific things so that the rest of the engine doesn't care whether it is running on Linux or Windows.
- **Logger**: for debugging purposes, write to the console or file
- **File I/O**
- **Runtime layer**: manages subsystems like physics, renderer, game loop
- **Renderer Abstraction layer**: manages the renderer; the rest of the engine doesn't care whether it is being run with openGL, Metal or even RinyTenderer.
- **ECS and scripting**: utilities to write the game easily
- **Physics and Math system**

***

## ARCHITECTURE

- Platform Layer
  - OS-specific APIs for Windows and Linux
  - Console/File I/O
  - Memory Management
- Base Layer
  - Logger 
  - Assertions
  - Memory Managers
  - Math Library
  - RNG
  - File Parsers
  - Engine Configurations
  - Physics and Math libraries
  - Data Structures and Algorithms
- Resource Layer
  - Images
  - Materials, meshes, animation
  - World Map
- Renderer Layer
  - Front Layer
    - GUI
    - Effects
  - Back End
    - API abstraction
    - Materials, Meshes, Sahders and Lighting
    - OpenGL/DirectX
- Misc Layer
  - Audio
  - Events
  - Animation
  - ECS   