# 🟧 Toaster Sandbox

A minimal, cross-platform C++ application using SDL3, CMake and Emscripten.

Toaster Sandbox serves as a known-good starting point for future Flamehorn applications, demonstrating native Windows and browser execution from a shared C++ codebase.

Its sole responsibility is to render an orange square.

## Objectives

- Maintain a simple, readable C++ codebase.
- Support native Windows and WebAssembly builds.
- Keep platform-specific configuration separate from application logic.
- Minimise external dependencies.
- Retain direct control over rendering, application architecture and UI.
- Provide a reusable foundation for future projects.

## Technology

| Technology | Purpose |
|---|---|
| C++20 | Application language |
| SDL3 | Windowing, rendering, input and platform abstraction |
| CMake | Build configuration |
| Ninja | Build execution |
| MSYS2 UCRT64 | Native Windows toolchain |
| Emscripten | WebAssembly toolchain |
| VS Code | Development environment |
| clangd | Code intelligence |
| GDB | Native debugging |

## Project Structure

```text
sdl-sandbox/
├── .vscode/           # Editor and debugger configuration
├── main.cpp           # Application source
├── CMakeLists.txt     # Shared build configuration
├── shell.html         # Minimal browser host
├── README.md
├── .gitignore
├── build/             # Generated native build
└── build-web/         # Generated web build
```

Build directories are generated locally and should not be committed.

## Environment Setup

### Native Windows

Install MSYS2 from https://www.msys2.org/.

Open the MSYS2 UCRT64 terminal and install the required packages:

```bash
pacman -S --needed \
    mingw-w64-ucrt-x86_64-gcc \
    mingw-w64-ucrt-x86_64-sdl3 \
    mingw-w64-ucrt-x86_64-cmake \
    mingw-w64-ucrt-x86_64-ninja \
    mingw-w64-ucrt-x86_64-clang-tools-extra \
    mingw-w64-ucrt-x86_64-gdb
```

Add the following directory to the Windows user PATH:

```text
C:\msys64\ucrt64\bin
```

Restart VS Code and any open terminals after modifying PATH.

Verify the installation:

```powershell
g++ --version
cmake --version
ninja --version
clangd --version
gdb --version
```

### WebAssembly

Install Git and Python if they are not already available.

Clone and install the Emscripten SDK:

```powershell
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk

.\emsdk.bat install latest
.\emsdk.bat activate latest
```

The SDK is installed primarily within the cloned repository directory.

Activate the Emscripten environment in each terminal session used for web development:

```powershell
& D:\dev\emsdk\emsdk_env.ps1
```

Adjust this path to match your installation.

Verify the installation:

```powershell
em++ --version
```

Emscripten automatically downloads and builds its SDL3 port when required.

## Building and Running

### Native Windows

From the project root, configure the native build:

```powershell
cmake -S . -B build -G Ninja -DCMAKE_CXX_COMPILER=C:/msys64/ucrt64/bin/g++.exe
```

Build the application:

```powershell
cmake --build build
```

Run the executable:

```powershell
.\build\sandbox.exe
```

### WebAssembly

Ensure the Emscripten environment is active.

Configure the web build:

```powershell
emcmake cmake -S . -B build-web -G Ninja
```

Build the application:

```powershell
cmake --build build-web
```

The generated output consists of:

- `sandbox.html` — browser host page.
- `sandbox.js` — generated JavaScript runtime and integration.
- `sandbox.wasm` — compiled application.

Start the development server:

```powershell
emrun --no_browser --port 8080 build-web/sandbox.html
```

Open http://localhost:8080/sandbox.html in a browser.

The web application should be served over HTTP rather than opened directly from the filesystem.

## VS Code

Recommended extensions:

- clangd
- CMake Tools
- C/C++ by Microsoft (for debugging)

The project includes VS Code configuration for native development and GDB debugging.

Use clangd for code intelligence and disable Microsoft's competing IntelliSense engine.

Press `F5` to build and debug the native application using the configured launch target.

## Application Architecture

The application uses SDL3's callback-based lifecycle rather than a traditional blocking main loop.

| Callback | Responsibility |
|---|---|
| `SDL_AppInit` | Initialise application resources |
| `SDL_AppEvent` | Process application events |
| `SDL_AppIterate` | Update and render the application |
| `SDL_AppQuit` | Release application resources |

SDL manages the application lifecycle, allowing the same application source to operate within native and browser execution environments.

Platform-specific compilation is handled by CMake:

- Native builds link against the installed SDL3 library.
- Web builds use Emscripten's SDL3 port.
- Each target maintains an independent build directory.

## Browser Integration

The browser serves as a host for the compiled application rather than as its UI framework.

Application rendering occurs within an HTML canvas. The minimal `shell.html` provides the canvas and loads the generated Emscripten runtime.

JavaScript and DOM integration remain available through Emscripten when platform-specific functionality is required.

Generated JavaScript and WebAssembly files should not be edited manually.

## Development Principles

- Prefer straightforward, understandable code.
- Introduce abstractions when they solve demonstrated problems.
- Keep dependencies intentional and minimal.
- Separate platform services from application logic.
- Test native and web targets regularly.
- Preserve control over rendering, memory, scheduling and interaction.
- Allow shared framework components to emerge through practical application development.

## Scope

This repository is intentionally minimal.

It is not a game engine, GUI framework or complete application development framework. It is a working foundation from which those systems may emerge.

Windows and WebAssembly are the initial supported targets. Linux and mobile platforms may be explored in future projects.

The toolchain versions are not currently pinned. Exact dependency versions should be recorded if reproducible builds become a requirement.

## The Orange Square

The orange square is the first inhabitant of the Flamehorn ecosystem.

It has no physics, no ambitions, no dependencies beyond those strictly necessary for its existence.

It exists on Windows.

It exists on the web.

It is enough.

**Long live the orange square.** 🟧