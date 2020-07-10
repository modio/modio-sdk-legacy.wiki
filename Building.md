This page shows how to compile the mod.io SDK shared library. If you are a Game Developer seeking to add mod.io functionality to your project please refer to the [[Getting Started]] guide instead.

Mod.io SDK is built on the top of [LibCurl](https://curl.haxx.se/libcurl/), [miniz](https://github.com/richgel999/miniz) and [JSON for Modern C++](https://github.com/nlohmann/json). VisualC++, GCC and Clang are supported. In order to build it use CMake combined with your compiler of choice.

# Windows

## VisualC++

### Build

In order to compile using the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=48145).

Run the following in your command prompt:

```bash
mkdir build
cd build
cmake -G "Visual Studio 15 2017 Win64" ..
```

Now open `modio.sln` in Visual Studio, select `Release` mode and click the Build button.

The library is now located at `build/modio.lib` and binary at `build/modio.dll`

#### Alternative builds

Our preferred way of building mod.io is with `Visual Studio 15 2017 Win64` selection for CMake because it's compatible with UE4.24 and downwards. However, it's also possible to build it the following ways:

Visual Studio 15 32bits: `Visual Studio 15 2017`
Visual Studio 16 64bits: `Visual Studio 16 2019 Win64`
Visual Studio 16 32bits: `Visual Studio 16 2019`

This will generate the import library `modio.lib` and the dynamic library `modio.dll`.

# Linux

### Dependencies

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

The library is now located at `build/libmodio.so`.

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

The library is now located at `build/libmodio.dylib`.

# Static linking

This article refers to building mod.io as a static library. If instead you want to link a precompiled static library please refer to the [Getting Started Guide](https://github.com/modio/SDK/wiki/Getting-Started#static-linking).

The CMake will build the SDK dynamically by default. To build it statically you have to set the `BUILD_SHARED_LIBS` cache variable to `OFF`.

```bash
    cmake -D BUILD_SHARED_LIBS=OFF ..
```

This will generate the `modio.lib` or `libmodio.a` static library depending on your target.