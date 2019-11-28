This page shows how to compile the mod.io SDK shared library. If you are a Game Developer seeking to add mod.io functionality to your project please refer to the [[Getting Started]] guide instead.

Mod.io SDK is built on the top of [LibCurl](https://curl.haxx.se/libcurl/), [miniz](https://github.com/richgel999/miniz) and [JSON for Modern C++](https://github.com/nlohmann/json). VisualC++, GCC and Clang are supported. In order to build it use CMake combined with your compiler of choice.

[[https://github.com/modio/SDK/blob/master/lib/sdk-requirements-diagram.png|alt=sdk-requirements-diagram.png]]

# Windows

## VisualC++

### Setup

In order to compile using the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=48145). The `nmake` command is available on the Visual C++ command line interface provided by the Redistributable or you can add it to your environment path.

We ship the Curl binaries under the `lib/MSVC` directory but feel free to build them yourself by following [our guide](https://github.com/modio/SDK/tree/master/lib).

### Build

```bash
    mkdir build
    cd build
    cmake -G"NMake Makefiles" ..
    nmake
```

This will generate the import library `modio.lib` and the dynamic library `modio.dll`.

# Linux

### Setup

Install the following dependencies:

```bash
    #Debian, Ubuntu
    apt install cmake g++ libcurl4-gnutls-dev

    #Fedora
    dnf install cmake gcc-c++ libcurl-devel
```

### Build

```bash
    mkdir build
    cd build
    cmake ..
    make
```

This will generate the shared library `libmodio.so` library.

# OSX

### Setup

Install the build essentials shipped with XCode.

### Build

```bash
    mkdir build
    cd build
    cmake ..
    make
```

This will generate the shared library `libmodio.dylib` library.

# Static linking

This article refers to building mod.io as a static library. If instead you want to link a precompiled static library please refer to the [Getting Started Guide](https://github.com/modio/SDK/wiki/Getting-Started#static-linking).

The CMake will build the SDK dynamically by default. To build it statically you have to set the `BUILD_SHARED_LIBS` cache variable to `OFF`.

```bash
    cmake -D BUILD_SHARED_LIBS=OFF ..
```

This will generate the `modio.lib` or `libmodio.a` static library depending on your target.