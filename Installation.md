In this page, you will learn how to install TDK in your project.

## CMake Installation

As it is a cross-platform library, I recommended you to install it using git
submodules and CMake. Here are the steps to do it:

- Add this repository as a submodule in your project.

```bash
git submodule add https://github.com/skippyr/tdk libs/tdk
```

- Link its source code to your project by modifying your `CMakeLists.txt` file.

```cmake
# Add the library file.
add_library(tdk ${PROJECT_SOURCE_DIR}/libs/tdk/tdk.c)

# Include the header file.
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCE_DIR}/libs/tdk)

# Link the library to your project executable.
target_link_libraries(${PROJECT_NAME} tdk)
```

- Now, you can include TDK's header and build your code using CMake.

```bash
cmake -B out && cmake --build out
```

In this example, the library was placed at the directory `libs/tdk`, but feel
free to change to your own needs.
