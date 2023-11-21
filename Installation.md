## CMake Installation

As it is a cross-platform library that can work on C/C++ projects, I recommend
you use `git` submodules and `CMake` to install it in your project. Like this,
you will be able to use a specific version of the library and update it in the
future, if needed.

Here are the steps to do so:

- In the root directory of your project, add this library as a submodule
  dependency using `git`.

```bash
git submodule add https://github.com/skippyr/tdk libs/tdk
```

A quick reminder: as you are using `git` submodules, in the next time you clone
your project, you will need to use the `--recurse-submodule` option to download
the submodules together with it.

- Modify your `CMakeLists.txt` file to include the library in your executable.

```cmake
# Add the library file.
add_library(tdk ${PROJECT_SOURCE_DIR}/libs/tdk/tdk.c)

# Include the header file.
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/libs/tdk)

# Link the library to your project executable.
target_link_libraries(${PROJECT_NAME} tdk)
```

- Now, you are able to include its header file in your project and start using
  it.

```c
#include <tdk.h>
```

## Dependency Headers

By including TDK, you will also be placing its dependency headers into the scope
of your project, so you do not need to include them again:

```c
/* C Standard Headers */
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#ifdef _WIN32
/* Windows Headers */
#include <Windows.h>
#else
/* UNIX Headers */
#include <sys/ioctl.h>
#include <termios.h>
#include <unistd.h>
#endif
```
