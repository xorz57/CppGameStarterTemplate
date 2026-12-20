# C++ Game Starter Template

A minimal template for C++ game projects built with CMake.

## Requirements

- [CMake](https://cmake.org/) 3.28 or newer.
- [SDL3 Build Dependencies (Linux)](https://wiki.libsdl.org/SDL3/README-linux#build-dependencies)

## Building

```sh
git submodule update --init --recursive
```

### Debug

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --config Debug
```

### Release

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```
