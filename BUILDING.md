# Building

Requirements: a C++17 compiler, CMake 3.16+, SDL2 and SDL2_mixer.

Repository layout expected by `CMakeLists.txt`:

```
CMakeLists.txt
vcpkg.json
assets/TimGM6mb.sf2      (SoundFont for the music)
src/*.cpp, src/*.hpp, src/tsf.h, src/tml.h
```

The game also needs its original data: either `assets.glom` or `egames.exe`
(the Win95 game), placed next to the built executable or one folder above it.

## Linux

```sh
sudo apt install libsdl2-dev libsdl2-mixer-dev cmake g++
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

## Arch Linux
```sh
sudo pacman -S libsdl2-dev libsdl2-mixer-dev cmake g++
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```


## Windows, Visual Studio + vcpkg

You might need to download Build Tools for Visual Studio 
from the official Microsoft Visual Studio downloads page.
On the Workloads tab, check the box for Desktop development with C++.

```bat
git clone https://github.com/microsoft/vcpkg C:\vcpkg
C:\vcpkg\bootstrap-vcpkg.bat
```
vcpkg.json should install the sdl2 and sdl2-mixer automatically.
if not do this:
cd C:\vcpkg
.\vcpkg install sdl2:x64-windows sdl2-mixer:x64-windows

Then continue:

cmake -B build -DCMAKE_TOOLCHAIN_FILE=C:\vcpkg\scripts\buildsystems\vcpkg.cmake
cmake --build build --config Release

Add `-DRETROPORT_HIDE_CONSOLE=ON` for a release build without a console window.

## Windows, MSYS2 / MinGW-w64

```sh
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-ninja \
          mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_mixer
cmake -G Ninja -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Run it from the MSYS2 MinGW shell, or copy the SDL DLLs next to `game.exe`.

## Saved data

Player profiles and options live in `Chickens.ini`:
