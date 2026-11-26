<!---
{
  "id": "866ad588-53ff-411b-ba93-801d73ec0311",
  "teaches": "CMake: Configure, Build and Build Types",
  "depends_on": [
    "3d0ad147-62b6-44c1-8263-ad4d8340422a",
    "f5d53abd-0e66-4120-9045-4575182d18fe"
  ],
  "author": "Stephan Bökelmann",
  "first_used": "2026-11-26",
  "keywords": [
    "CMake",
    "out-of-source build",
    "configure",
    "generate",
    "CMAKE_BUILD_TYPE",
    "Debug",
    "Release",
    "CMakeCache.txt",
    "cache variable",
    "target_compile_options",
    "CMAKE_CXX_STANDARD",
    "g++"
  ]
}
--->

# CMake: Configure, Build and Build Types

> In this exercise you split the work of CMake into its two steps, configuring and building, see exactly which compiler command line CMake generates for your target, and compare the build types Debug and Release in separate build directories. No `sudo` is required.

## Introduction

CMake is not a build tool in the sense of `make`. It is a **generator**: from a `CMakeLists.txt` it writes the files that another tool (by default GNU Make on Linux) executes. Working with CMake therefore always has two steps:

1. **Configure and generate**: `cmake -S . -B build` reads `CMakeLists.txt` in the source directory (`-S`), looks for a compiler, stores its findings and all settings in `build/CMakeCache.txt` and writes a `Makefile` into the build directory (`-B`).
2. **Build**: `cmake --build build` starts the generated build system. You can call `make -C build` as well, but `cmake --build` works for every generator.

The source tree stays clean, because everything generated lives in the build directory. You can have **several build directories for the same sources**, for example one per build type. The **build type** (`CMAKE_BUILD_TYPE`) selects a set of compiler flags: `Debug` for debugging, `Release` for the optimized program. In the previous GNU Make exercise on debug and release configurations you wrote these flag sets by hand; CMake ships them.

You need `cmake`, `make` and `g++`. All of them are usually installed on a development machine; check with `cmake --version`.

### 1.1) Further Readings and Other Sources

* [CMake documentation: CMAKE_BUILD_TYPE](https://cmake.org/cmake/help/latest/variable/CMAKE_BUILD_TYPE.html)
* [CMake documentation: cmake(1) command line tool](https://cmake.org/cmake/help/latest/manual/cmake.1.html)
* [CMake documentation: target_compile_options](https://cmake.org/cmake/help/latest/command/target_compile_options.html)
* [STEMgraph: Compiling a Single .cpp File Into an Executable Using CMake](https://github.com/STEMgraph/3d0ad147-62b6-44c1-8263-ad4d8340422a)
* [STEMgraph: GNU Make: Debug and Release Configurations](https://github.com/STEMgraph/f5d53abd-0e66-4120-9045-4575182d18fe)

## Tasks

### Task 1: A project, configured out of source

```bash
mkdir -p ~/cmake-buildtypes && cd ~/cmake-buildtypes
```

```c++
// file: main.cpp
#include <cassert>
#include <iostream>
#include <vector>

#ifndef GREETING
#define GREETING "Hello"
#endif

int main() {
#ifdef NDEBUG
    std::cout << "NDEBUG is defined: asserts are removed" << std::endl;
#else
    std::cout << "NDEBUG is not defined: asserts are active" << std::endl;
#endif
    std::cout << GREETING << " from __cplusplus = " << __cplusplus << std::endl;

    std::vector<int> v(1000000, 1);
    long long sum = 0;
    for (int round = 0; round < 200; ++round)
        for (std::size_t i = 0; i < v.size(); ++i)
            sum += v[i] * round;
    std::cout << "sum = " << sum << std::endl;

    int x = 1;
    assert(x == 2 && "x should be 2");
    std::cout << "assert passed or removed" << std::endl;
}
```

```cmake
# file: CMakeLists.txt
cmake_minimum_required(VERSION 3.16)
project(BuildTypes VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(app main.cpp)
target_compile_options(app PRIVATE -Wall -Wextra)
```

The program contains an `assert` that is **false on purpose**, and a loop that is slow without optimization. Configure the project:

```bash
cmake -S . -B build
ls
ls build
```

`ls` in the source directory shows only `main.cpp`, `CMakeLists.txt` and the new `build`. In `build` you find `CMakeCache.txt`, `CMakeFiles/`, `cmake_install.cmake` and a `Makefile`. Nothing has been compiled yet: configuring only generates. Open `build/Makefile` with `less` and look for the target `app`.

### Task 2: Build and read the compiler command line

```bash
cmake --build build --verbose
./build/app
```

The `--verbose` option prints the commands that the generated Makefile runs (the same as `make VERBOSE=1`). Find the compile line, it looks like this:

```
/usr/bin/c++   -Wall -Wextra -std=c++17 -o CMakeFiles/app.dir/main.cpp.o -c .../main.cpp
```

Every flag has a reason in `CMakeLists.txt`: `-Wall -Wextra` come from `target_compile_options`, `-std=c++17` comes from `CMAKE_CXX_STANDARD`. Now set `CMAKE_CXX_EXTENSIONS` to `ON`, run `cmake -S . -B build` and `cmake --build build --verbose` again, and watch the flag change to `-std=gnu++17`. Which one do you want in a portable project?

The program stops with `Assertion ... failed` and exit code 134. No build type was chosen, so the compile line contains neither `-O` nor `-g`. Verify with `echo $?` after the run.

### Task 3: Build types in separate build directories

Set `CMAKE_CXX_EXTENSIONS` back to `OFF` and configure one build directory per build type:

```bash
for t in Debug Release RelWithDebInfo MinSizeRel; do
    cmake -S . -B build-$t -DCMAKE_BUILD_TYPE=$t
    cmake --build build-$t --verbose 2>&1 | grep -E "^/usr/bin/c\+\+ .* -c "
done
```

The four compile lines differ only in the flags that belong to the build type:

| Build type | Flags added by CMake |
|---|---|
| `Debug` | `-g` |
| `Release` | `-O3 -DNDEBUG` |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` |
| `MinSizeRel` | `-Os -DNDEBUG` |

Run the program from each directory and measure it:

```bash
for t in Debug Release RelWithDebInfo MinSizeRel; do
    echo "== $t"; time ./build-$t/app
done
```

`Debug` is slower by an order of magnitude and aborts at the `assert`. The other three define `NDEBUG`, which removes the `assert`, so the program prints `assert passed or removed`. Two further observations: when you build `Release`, `g++` warns about the unused variable `x`, because the `assert` that used it no longer exists. And the source tree is still clean: `ls` shows only the build directories next to your sources.

### Task 4: Cache variables and options

The settings of a build directory live in `CMakeCache.txt`. Show the one for the build type, and every variable that has a help text:

```bash
grep CMAKE_BUILD_TYPE build-Release/CMakeCache.txt
cmake -LH -N build-Release | less
```

(`-L` lists the cache, `-H` adds the help text, `-N` does not run the configure step again.) Now add your own cache variable to the end of `CMakeLists.txt` and use it for a preprocessor definition:

```cmake
set(APP_GREETING "Hello" CACHE STRING "Greeting printed by the program")
target_compile_definitions(app PRIVATE GREETING="${APP_GREETING}")
```

Reconfigure the Release directory with a different value and rebuild:

```bash
cmake -S . -B build-Release -DAPP_GREETING="Hi there"
cmake --build build-Release --verbose | grep -o 'DGREETING[^ ]* [^ ]*'
./build-Release/app
```

The value is stored in the cache, so you do not have to repeat it with the next `cmake -S . -B build-Release`. Check with `cmake -LH -N build-Release | grep -A1 APP_GREETING`. Why was `-DCMAKE_BUILD_TYPE=Release` not needed this time?

### Task 5: Re-running CMake, and generators

```bash
touch CMakeLists.txt
cmake --build build-Debug
```

Because `CMakeLists.txt` is newer than the generated files, the build step runs the configure step again by itself. Now try to switch the generator of an existing build directory:

```bash
cmake -S . -B build-Debug -G Ninja
```

CMake refuses (`Does not match the generator used previously: Unix Makefiles`), because the cache belongs to one generator. A generator is chosen per build directory. `cmake --help` lists the generators that your machine knows (the end of the output). Create a second Debug directory with the default generator spelled out, `cmake -S . -B build-n -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Debug`, and build it with two parallel jobs: `cmake --build build-n -- -j2`. Everything after `--` is handed to the underlying tool.

### Task 6: A default build type

When the user does not specify a build type, you get no flags at all (Task 2). Many projects choose `Release` in this case. Insert this block in `CMakeLists.txt`, directly before `add_executable`:

```cmake
# Use "Release" when the user did not choose a build type.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()
```

Configure a new directory without `-DCMAKE_BUILD_TYPE` (`cmake -S . -B build-default`), look at the compile line, then configure another one with `-DCMAKE_BUILD_TYPE=Debug` and check that the choice of the user wins. `CMAKE_CONFIGURATION_TYPES` is only set by generators for Visual Studio and Xcode, where the build type is selected at build time. Finally clean up: `rm -r build build-*` removes every build directory, and the sources are untouched.

## Questions

- What does the configure step do, what does the build step do, and which file connects them?
- Why do we build in a separate directory, and what does that make possible that an in-source build does not?
- Which flags does CMake add for `Debug`, `Release`, `RelWithDebInfo` and `MinSizeRel`, and which of them defines `NDEBUG`?
- Why does an `assert` fire in the Debug build and not in the Release build, and why can a warning appear in Release only?
- What is the difference between `target_compile_options` and `CMAKE_CXX_STANDARD`, and what does `CMAKE_CXX_EXTENSIONS OFF` change?
- Where does CMake store `-D` settings, and why does a second configure run remember them?
- Why can you not change the generator of an existing build directory?

## Advice

Treat a build directory as disposable: it can always be deleted and generated again from the sources. Keep one directory per configuration (`build-debug`, `build-release`) instead of switching the build type in one directory back and forth, then you never wait for a full rebuild just because you wanted to look at the other variant. Use `--verbose` whenever a flag does not seem to arrive: the generated command line is the ground truth. And put warnings and the language standard into the `CMakeLists.txt` as target properties, so that every developer builds with the same settings.
