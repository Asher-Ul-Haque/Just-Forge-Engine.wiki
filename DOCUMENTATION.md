# DOCUMENTATION

***

Index-
- [Definitions](#Definitions)
- [Asserts and Logging](#asserts-and-logging)

***

## Definitions
_The related files are [here](https://github.com/Asher-Ul-Haque/Just-Forge-Engine/blob/main/engine/src/defines.h)_
- I am not going to use <stdbool.h>  just because. No real reason. So, we need our own boolean data types.
- If we are compiling using gcc or clang compilers, we will define STATIC_ASSERT like they do, ensuring that we have consistent code independent of the compiler used.
- We do a simple platform detection to define our API functions, export, and import from the engine dll or so file.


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