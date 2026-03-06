# AGENTS.md

## Cursor Cloud specific instructions

This is a C++ CMake project (`avbd_demo3d`) — a 3D rigid-body physics simulation demo using SDL2, Dear ImGui, and OpenGL. It is a single executable with no backend services, databases, or external APIs.

### Building

See `README.md` for standard build instructions. In short: `git submodule update --init --recursive`, then `mkdir build && cd build && cmake -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ .. && cmake --build . --config Release`.

### Running in the Cloud VM

- The default Clang compiler on this VM cannot link `-lstdc++`. Use `gcc`/`g++` explicitly via `-DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++`.
- The X11 display does not provide GLX visuals with multisampling (4x MSAA requested by the app). Use `SDL_VIDEO_X11_FORCE_EGL=1` to force EGL instead of GLX:
  ```
  DISPLAY=:1 SDL_VIDEO_X11_FORCE_EGL=1 ./build/avbd_demo3d
  ```
- System deps required: `libgl-dev`, `libglu1-mesa-dev`, `libxext-dev`, `libx11-dev`, `libxrandr-dev`, `libxinerama-dev`, `libxcursor-dev`, `libxi-dev`, `libxss-dev`, `mesa-utils`.

### Testing

There are no automated tests in this project. Validation is manual: build the executable, run it, and interact with the ImGui UI to switch scenes and verify physics simulation. The app has ~14 demo scenes (Pyramid, Bridge, Rope, etc.) selectable from the Scene dropdown.

### Lint / Static Analysis

There is no linter or static analysis configured in this project.
