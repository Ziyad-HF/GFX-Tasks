# GFX-Tasks

A set of five OpenGL (C++ / FreeGLUT) computer-graphics assignments, progressing from basic 2D primitives to an animated 3D car game with lighting and textures.

## Overview

The repository collects the coursework tasks of a computer-graphics course. Each task is a self-contained program in its own folder with its own README and CMake project. The tasks build on one another:

1. Draw characters and polygons with OpenGL primitives.
2. Compose a 2D scene (house, sun, clouds, tree) and draw a leaf from curves.
3. Animate a man throwing a ball, with projectile motion and bouncing.
4. A simple 3D game in which the user drives a car through obstacles to a target.
5. The same game extended with lighting and textures.

## Key features

- Use of `GL_POLYGON`, `GL_TRIANGLE_FAN`, `GL_TRIANGLE_STRIP` and `GL_LINE_LOOP` primitives.
- Scene composition from simple shapes, including circle-equation geometry for the sun.
- Keyboard-driven animation with projectile motion and bouncing.
- Collision detection against obstacles and the target, with a win/lose message and automatic restart.
- Camera controls: zoom, rotation about the x and y axes, and reset.
- Lighting and BMP texture mapping, with switchable textures for sky, road, buildings and land.

## Tech stack

- C++20
- OpenGL, FreeGLUT and GLEW
- CMake (projects were configured with CLion on Windows)

## Repository structure

```
GFX-Tasks/
├── task01/   Getting started with OpenGL (main.cpp, img/)
├── task02/   Scene composition and leaf drawing (home_scene.cpp, coil.cpp, leaf.cpp, img/)
├── task03/   Animated man throwing a ball (main.cpp, img/)
├── task04/   Car game (task.cpp, imgs/)
└── task05/   Car game with light and textures
              (lighting.cpp, texture.cpp, texture+lighting.cpp, getBMP.cpp/.h, imgs/)
```

Each task folder contains its own `CMakeLists.txt` and `README.md`:

- [Task 1 README](task01/README.md)
- [Task 2 README](task02/README.md)
- [Task 3 README](task03/README.md)
- [Task 4 README](task04/README.md)
- [Task 5 README](task05/README.md)

## Installation

Requirements: a C++ compiler with C++20 support, CMake, and the OpenGL, GLEW and FreeGLUT development libraries.

The CMake files link against `freeGLUT` (and `GLU32` in task 5), which are the Windows/MinGW library names, and task 1 includes `<glew.h>` and `<freeglut.h>` directly. The projects were developed on Windows; on other platforms the link line and include paths in `CMakeLists.txt` may need adjusting.

## Usage

Build and run one task at a time, for example task 4:

```bash
cd task04
cmake -S . -B build
cmake --build build
./build/task        # executable name is set in each CMakeLists.txt
```

The executable names are `task_1`, `task_2`, `task_3`, `task` (task 4) and `task` (task 5), as defined in each `CMakeLists.txt`.

Notes:

- Task 2 contains three stand-alone programs (`home_scene.cpp`, `coil.cpp`, `leaf.cpp`), each with its own `main`. As the task 2 README notes, only one `main` can be active at a time, so comment out the others before building.
- Task 5 loads its `.bmp` textures from the program's working directory by file name (for example `road1.bmp`, `sky1.bmp`, `car.bmp`). Copies are in `task05/cmake-build-debug/`; run the executable from a directory that contains them.

Controls in the car game (task 4, from `task04/task.cpp`):

| Key | Action |
|---|---|
| `Space` | Start the game (pressed twice in the code before the car responds) |
| Arrow keys | Move the car |
| `r` / `l` | Rotate right / left around the y-axis |
| `u` / `d` | Rotate up / down around the x-axis |
| `i` / `o` | Zoom in / out |
| `x` | Reset rotation and zoom |
| `Esc` | Quit |

Task 5 adds further keys for lighting and texture switching; see `task05/texture+lighting.cpp`.

## Task previews

### Task 1: Getting Started with OpenGL
<div align="center">
  <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task01/img/output.png" alt="System and biomedical engineering" width="300">
</div>

### Task 2: Composing a Scene & Drawing a Leaf
<div align="center">
  <div style="display: inline-block; margin-right: 20px;">
    <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task02/img/Home_Scene.png" alt="System and biomedical engineering" width="400">
  </div>
  <div style="display: inline-block; height: 250px; margin: 40px;">
    <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task02/img/Screenshot%202023-11-02%20190151.png" alt="System and biomedical engineering" width="200";style="height: 200px; margin: 40px;">
  </div>
</div>

### Task 3: Animate a man throwing a ball
<p align="center">
  <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task03/img/projection.gif" alt="GIF Demo">
</p>

### Task 4: A simple game
<p align="center">
  <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task04/imgs/collistion with target.gif" alt="GIF Demo">
</p>

### Task 5: A simple game with light and textures on objects
<p align="center">
  <img src="https://github.com/Zoz-HF/GFX-Tasks/blob/main/task05/imgs/Full demo.gif" alt="GIF Demo">
</p>

## Team / credits

Contributors, as recorded in the git history:

- Ziyad ElFayoumy (Ziyad-HF)
- Kareem Salah (cln-Kafka)
- Mohamed Ibrahim
- Youssef Ahmed (joyou159)
- nouran-19

## Contact

Ziyad ElFayoumy: [LinkedIn](https://www.linkedin.com/in/ziyad-el-fayoumy)
