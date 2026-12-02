# Particles

A basic 2D particle simulation in C++20 and OpenGL 4.1. It simulates 1,000 particles bouncing around the window, colliding with each other and with the walls. Each particle is drawn as a point and coloured by its direction of travel.

## How it works

- **Simulation (CPU):** each frame, every particle moves by `velocity * deltaTime` and bounces off the edges of the `[-1, 1]` clip-space box. Particles closer than `0.02` exchange velocity along their collision normal. The check compares every particle against every other, so cost grows quadratically with particle count.
- **Rendering (GPU):** one point is drawn with instanced rendering, once per particle. Per-particle position and velocity are streamed into an instance buffer each frame.
- **Shaders:** the vertex shader places each point and sets a 4 px point size. The fragment shader converts the velocity angle to a hue (HSV), so particles change colour as they turn. Additive blending makes overlapping particles brighter.

## Requirements

- CMake (the `CMakeLists.txt` currently requires version 4.2.3; lower `cmake_minimum_required` if your CMake is older)
- A C++20 compiler (Clang or GCC)
- [GLFW 3](https://www.glfw.org/)
- [GLM](https://github.com/g-truc/glm)
- OpenGL 4.1 core profile

GLAD (the OpenGL loader) is included in `src/`. Install GLFW and GLM with your package manager, for example:

```sh
# macOS
brew install cmake glfw glm

# Debian / Ubuntu
sudo apt install cmake libglfw3-dev libglm-dev
```

The project was written on macOS. Other platforms are untested.

## Build and run

```sh
git clone https://github.com/86hrs/Particles.git
cd Particles
mkdir -p build

make all     # configure, build, and run
```

Or step by step:

```sh
mkdir -p build && cd build
cmake ..
cmake --build . --parallel
cd bin && ./main
```

The build copies the shaders next to the executable in `build/bin/`, and the program loads them by relative path, so run it from that directory.

| Make target | Description |
| --- | --- |
| `make build_all` | Configure and build |
| `make b` | Rebuild only |
| `make r` | Run `build/bin/main` |
| `make all` | `build_all` then `r` |
| `make clean` | Remove and recreate `build/` |

The build uses `-O3 -ffast-math -march=native -flto`, so the binary is tuned for the machine it was built on.

## Controls

| Input | Action |
| --- | --- |
| `Esc` | Quit |

## Configuration

There are no runtime options. To change the simulation, edit `src/main.cpp` and rebuild:

- `particles_size`: number of particles (default `1000`)
- `minDist`: collision distance (default `0.02`)
- Initial velocity range, set by the `vel` distribution
- `gravity`: commented out in the update loop, along with the damped wall bounces (`-0.85`)

## Project layout

```
src/
  main.cpp         window setup, particle simulation, render loop
  shader.cpp/.h    shader loading, compiling and uniform helpers
  vertex.glsl      places each point and sets its size
  fragment.glsl    colours points by velocity direction
  glad.c/.h        OpenGL loader
  khrplatform.h
CMakeLists.txt
makefile           shortcuts for build and run
```

## License

No license file is included yet.
