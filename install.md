# Table of Content
* [Requirements](#requirements)
* [Install from source](#install-from-source)
  * [Download the source](#download-the-source)
  * [Compile and install on Linux](#compile-and-install-on-linux)
  * [Compile and install on macOS](#compile-and-install-on-macos)
  * [Compile and install on Windows](#compile-and-install-on-windows)
  * [CMake configuration: NiftyReg-specific options](#cmake-configuration-niftyreg-specific-options)
  * [CUDA: linked in or loaded as a plugin](#cuda-linked-in-or-loaded-as-a-plugin)
  * [Building and running the unit tests](#building-and-running-the-unit-tests)
* [Troubleshooting](#troubleshooting)

# Requirements

* **CMake** 3.18 or newer ([download](https://cmake.org/download/)). On Windows, Visual Studio's
  bundled CMake is enough for command-line builds; install CMake from cmake.org if you want `cmake-gui`.
* **A C++17 compiler.**
  * Linux: gcc or clang.
  * macOS: Xcode or the Command Line Tools (`xcode-select --install`). Apple's clang has no OpenMP
    runtime of its own; install `libomp` with [Homebrew](https://brew.sh) to enable OpenMP.
  * Windows: Visual Studio 2022 with the "Desktop development with C++" workload plus the individual
    components **"C++ Clang Compiler for Windows"** and **"C++ CMake tools for Windows"**. NiftyReg is
    built and tested on Windows with **clang-cl**; plain `cl.exe` is not a supported target.
* **git** to fetch the source.
* Optional, for GPU acceleration: the [CUDA toolkit](https://developer.nvidia.com/cuda-downloads)
  (11.8 or newer; 13.x is what CI and development use). CUDA 13 no longer targets GPUs below compute
  capability 7.5 (Turing). CUDA is available on Linux and Windows only. `nvcc` uses the system C++
  compiler as its host compiler on Linux and always `cl.exe` on Windows, so the MSVC toolset must be
  installed there even when clang-cl compiles the C++.
* Optional, for the unit tests: [Catch2](https://github.com/catchorg/Catch2) v3 (`apt install catch2`
  on Ubuntu 24.04, `brew install catch2` on macOS, built from source on Windows as shown below).
* zlib and libpng are used when present and built from the bundled copies otherwise; nothing needs
  to be installed for them.

# Install from source

## Download the source

```
git clone https://github.com/KCL-BMEIS/niftyreg.git
```

## Compile and install on Linux

```bash
cmake -S niftyreg -B niftyreg/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$HOME/niftyreg_install \
      -DUSE_CUDA=ON            # omit for a CPU-only build
cmake --build niftyreg/build -j$(nproc)
cmake --install niftyreg/build
```

`ccmake niftyreg/build` (or `cmake-gui`) opens the same options interactively: press `c` to
configure, adjust, `c` again and `g` to generate.

Add the executables to your path, e.g. in `~/.bashrc` or `~/.profile`:

```bash
export PATH="$HOME/niftyreg_install/bin:$PATH"
```

and check with `reg_f3d -h` in a new terminal. With CUDA, `reg_gpuinfo` lists the visible devices.

## Compile and install on macOS

CUDA is not available on macOS; this is a CPU build.

```bash
brew install cmake libomp            # libomp only if you want OpenMP (recommended)
cmake -S niftyreg -B niftyreg/build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_INSTALL_PREFIX=$HOME/niftyreg_install \
      -DOpenMP_ROOT=$(brew --prefix libomp)
cmake --build niftyreg/build -j$(sysctl -n hw.ncpu)
cmake --install niftyreg/build
```

Without `libomp`, configure prints a warning and turns `USE_OPENMP` off; the build still works,
single-threaded. On Apple silicon `USE_SSE` is turned off automatically.

## Compile and install on Windows

All commands run in the **x64 Native Tools Command Prompt for VS 2022** (Start menu), which puts
`cl.exe`, `clang-cl`, `ninja` and `cmake` on the path. clang-cl is the compiler to use; it is what
CI builds and tests with.

```bat
git clone https://github.com/KCL-BMEIS/niftyreg.git
cmake -S niftyreg -B niftyreg\build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
      -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl ^
      -DCMAKE_INSTALL_PREFIX=C:\dev\niftyreg_install ^
      -DUSE_CUDA=ON -DUSE_CUDA_PLUGIN=ON
cmake --build niftyreg\build
cmake --install niftyreg\build
```

Drop `-DUSE_CUDA=ON -DUSE_CUDA_PLUGIN=ON` for a CPU-only build, or keep only `-DUSE_CUDA=ON` to link
CUDA directly into the executables (see [below](#cuda-linked-in-or-loaded-as-a-plugin)). Add
`C:\dev\niftyreg_install\bin` to the user `PATH` (Settings → System → About → Advanced system
settings → Environment Variables) and check with `reg_f3d -h` in a new prompt.

Notes:

* Ninja is single-config: `CMAKE_BUILD_TYPE` decides Release/Debug at configure time.
* **Using cmake-gui**: launch it from the same Native Tools prompt (`cmake-gui`), pick a fresh build
  directory and either
  * generator **Ninja**, choose *Specify native compilers* and point both C and C++ at
    `clang-cl.exe` (found with `where clang-cl`), then set `CMAKE_BUILD_TYPE` to `Release`; or
  * generator **Visual Studio 17 2022**, platform `x64`, and type `ClangCL` in *Optional toolset to
    use (argument to -T)*. With this generator the `CMAKE_C_COMPILER`/`CMAKE_CXX_COMPILER` entries
    are ignored, so the toolset field is the only way to select clang-cl; build with
    `cmake --build . --config Release` (or the Release configuration in the IDE) and run the tests
    with `ctest -C Release`.
* Static libraries (the default) are the supported layout on Windows. `BUILD_SHARED_LIBS=ON` does
  not currently produce usable DLLs on Windows because the libraries export no symbols.
* Running from the **build tree** in plugin mode needs the plugin's directory on `PATH`
  (`set PATH=%CD%\niftyreg\build\reg-lib\cuda;%PATH%`), since Windows has no RPATH. The
  **installed** tree needs nothing: the DLL is installed next to the executables in `bin\`.

## CMake configuration: NiftyReg-specific options

| Option | Default | Description |
|--------|---------|-------------|
| `CMAKE_BUILD_TYPE` | (empty) | Set to `Release` for normal use (single-config generators: Makefiles, Ninja). |
| `CMAKE_INSTALL_PREFIX` | system dir | Where `cmake --install` puts `bin/`, `lib/` and `include/`; choose a user directory to avoid needing administrator rights. |
| `BUILD_ALL_DEP` | OFF (ON on Windows) | Build the bundled zlib and libpng even if system copies exist. |
| `BUILD_SHARED_LIBS` | OFF | Build the NiftyReg libraries as shared instead of static. Linux/macOS only; installed shared layouts need `LD_LIBRARY_PATH`/`DYLD_LIBRARY_PATH` set to `<prefix>/lib`. |
| `BUILD_TESTING` | OFF | Build the unit tests (requires Catch2 v3). Also defaults `USE_CUDA_FMA` to OFF so CPU and GPU agree bit-exactly. |
| `USE_OPENMP` | ON | Multi-threaded CPU code through OpenMP. Turned off automatically, with a warning, when the compiler has no OpenMP runtime (Apple clang without `libomp`). |
| `USE_SSE` | ON on x86, OFF elsewhere | SSE code paths (mostly the cubic B-spline deformation field). Forced off on non-x86 processors such as aarch64/Apple silicon. |
| `USE_CUDA` | OFF | Build the CUDA platform (`-platf 1` in the executables). Requires the CUDA toolkit. |
| `USE_CUDA_PLUGIN` | OFF | With `USE_CUDA=ON`: package the CUDA platform as a run-time-loaded library (`libniftyreg_cuda.so` / `niftyreg_cuda.dll`) so the executables themselves link no CUDA library. Not combinable with `USE_OPENCL`. |
| `CHECK_GPU` | ON | Probe the build machine's GPU at configure time and compile for that architecture only. Ignored in plugin mode, which always compiles the full architecture list. With `CHECK_GPU=OFF`, the full list is compiled. |
| `USE_CUDA_FMA` | ON, OFF when `BUILD_TESTING` | Allow fused multiply-add contraction on host and device. Faster, but CPU and GPU results then differ in the last bits. |
| `CUDA_FAST_MATH` | OFF | Pass `--use_fast_math` to nvcc. Trades accuracy for speed; leave off unless you know you want it. |
| `USE_OPENCL` | OFF | Build the OpenCL platform (`-platf 2`). Not exercised by CI. |
| `WITH_COVERAGE` | OFF | (tests only) Add coverage instrumentation to the C, C++ and linker flags. |

## CUDA: linked in or loaded as a plugin

With `USE_CUDA=ON` alone, the executables link the CUDA runtime and libraries directly. They will
not start on a machine without the CUDA libraries, and configure compiles for the build machine's
GPU (`CHECK_GPU`), so the binaries are tied to that GPU generation.

With `USE_CUDA=ON` and `USE_CUDA_PLUGIN=ON`, the CUDA code goes into a separate library that the
executables load at run time:

* `reg_f3d`, `reg_aladin`, `reg_gpuinfo` and the others link no CUDA library at all and run on any
  machine. `-platf 0` (CPU) always works.
* `-platf 1` loads the plugin, checks its version and that a supported GPU is present, and then runs
  on the GPU. If the plugin, the NVIDIA driver, the toolkit's runtime libraries or a supported GPU is
  missing, the request is refused with a message saying why; there is no silent fall-back to the CPU.
  `reg_gpuinfo` prints the same reason as a warning.
* The plugin compiles the full list of architectures supported by the toolkit (Turing to Blackwell
  with CUDA 13), so one build serves every machine.
* At run time the target machine needs the NVIDIA driver and the CUDA toolkit's runtime libraries
  (`libcusolver`/`cusolver64_*` and what they pull in). The executables do not bundle them.
* Layout: the plugin is installed to `lib/` on Linux (found from `bin/` through `../lib`) and to
  `bin\` on Windows (found next to the executables). In the Linux build tree an RPATH points at it;
  in the Windows build tree its directory must be on `PATH`.

Results are identical between the two layouts, and between CPU and GPU when `USE_CUDA_FMA` is off.

## Building and running the unit tests

The tests are Catch2 v3 executables with analytical expectations; no external data and no Matlab
are needed any more.

```bash
cmake -S niftyreg -B niftyreg/build -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON [-DUSE_CUDA=ON ...]
cmake --build niftyreg/build -j$(nproc)
cd niftyreg/build && ctest --output-on-failure
```

* Configure must report `Found Catch2`. If Catch2 is installed in a non-standard prefix, pass
  `-DCMAKE_PREFIX_PATH=<catch2 prefix>`. On Windows build Catch2 yourself, with the same compiler
  and configuration as NiftyReg (mixing Debug and Release runtimes fails at link time):

  ```bat
  git clone --depth 1 https://github.com/catchorg/Catch2.git
  cmake -S Catch2 -B Catch2\build -G Ninja -DCMAKE_BUILD_TYPE=Release ^
        -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl ^
        -DBUILD_TESTING=OFF -DCMAKE_INSTALL_PREFIX=C:\dev\catch2-install
  cmake --build Catch2\build --target install
  ```
  then add `-DCMAKE_PREFIX_PATH=C:\dev\catch2-install` to the NiftyReg configure line.
* With `USE_CUDA=ON` the tests run every check on both the CPU and the GPU, so a CUDA-capable machine
  is required for the CUDA configurations. In plugin mode the CUDA checks run through the loaded
  plugin; on Windows put the plugin directory on `PATH` before running `ctest`.
* With a multi-config generator (Visual Studio), pass the configuration: `ctest -C Release`.

# Troubleshooting

* **`Could not find a package configuration file provided by "Catch2"`**: `BUILD_TESTING=ON`
  without Catch2 v3 reachable; install it or pass `CMAKE_PREFIX_PATH`, or turn `BUILD_TESTING` off.
* **`OpenMP does not appear to be supported by your compiler, forcing USE_OPENMP to OFF`**: Apple
  clang without `libomp`, or a compiler without an OpenMP runtime. Install `libomp` and pass
  `-DOpenMP_ROOT=$(brew --prefix libomp)` on macOS.
* **`SSE is not supported on <processor>, forcing USE_SSE to OFF`**: informational, on non-x86
  machines.
* **`The CUDA platform was requested but ...`** (plugin mode): the plugin or its dependencies could
  not be loaded, or no supported GPU was found. The message lists the paths tried and the reason;
  `reg_gpuinfo` prints the same information. Check the NVIDIA driver and that the toolkit's `bin`
  (Windows) or `lib64` (Linux) directory is on the library search path.
* **Windows, `cmake-gui` with the Visual Studio generator still uses `cl.exe`** although clang-cl was
  entered as the compiler: the compiler entries are ignored by that generator. Use the toolset field
  (`ClangCL`) or the Ninja generator with native compilers.
* **Windows, `LNK2038: mismatch detected for 'RuntimeLibrary'`** when linking the tests: Catch2 and
  NiftyReg were built in different configurations (Debug vs Release). Rebuild Catch2 to match.
* **Windows, `LNK1181: cannot open input file '...\z.lib'`** and similar for every library:
  `BUILD_SHARED_LIBS` is on. Turn it off; shared libraries are not supported on Windows.
