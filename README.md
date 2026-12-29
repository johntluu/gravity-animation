# Gravity animation

Two blue giant stars pulling on each other, drawn with C++ and OpenGL.

![Two bright blue stars curving around each other](demo.gif)

## How it works

Every frame, the program works out the pull between the two stars with Newton's law of gravitation:

```
F = G * m1 * m2 / r²
```

One star has twice the mass of the other, so the same force bends its path half as much. The force changes each star's speed, and the speed moves its position.

Each star is a flat square with a photo of a star on it. The square always turns to face the camera, and the shader makes dark pixels transparent, so it looks like a glowing ball.

The force is applied once per frame, so the paths depend on your screen's refresh rate. The recording above was made at 60 frames per second.

The physics and drawing are in [`src/main.cpp`](src/main.cpp).

## Build and run

You need a C++ compiler, CMake, [GLFW](https://www.glfw.org) and [GLM](https://github.com/g-truc/glm). Set `GLFW_DIR` and `GLM_INCLUDE_DIR` to their folders, or install both system-wide.

```sh
mkdir build && cd build
cmake ..
cmake --build .
./lab3
```

Run it from the `build` folder, because it loads its shaders and textures from `../resources`. With CMake 4 or newer, add `-DCMAKE_POLICY_VERSION_MINIMUM=3.5` to the first `cmake` command.

| Key | Action |
|---|---|
| W / S | Move forward / back |
| A / D | Turn left / right |
| Esc | Quit |

## Credits

Made in 2018 for a computer graphics class at Cal Poly, San Luis Obispo. It builds on the CPE/CSC 471 lab base code by Wood, Dunn and Eckhardt, and uses stb_image and tinyobjloader.
