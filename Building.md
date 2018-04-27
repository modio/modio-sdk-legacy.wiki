This page shows how to compile the mod.io SDK shared library. If you are a Game Developer seeking to add mod.io functionality to your project please refer to the [[Getting Started|Getting Started]] instead.

Mod.io SDK is built on the top of [LibCurl](https://curl.haxx.se/libcurl/) and [Zlib](https://zlib.net/). VisualC++, MinGW, GCC and Clang are supported. In order to build it run the makefile compatible with your compiler.

# Windows

## VisualC++

### Setup

In order to compile using the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=48145). The `nmake` command is available on the Visual C++ command line interface provided by the Redistributable or you can add it to your environment path.

We ship the Zlib and Curl binaries under the `lib/MSVC` directory but feel free to build them yourself by following [our guide](https://github.com/DBolical/modioSDK/tree/master/lib).

### Build

    cd src
    mkdir build
    cd build
    cmake -G"Nmake Makefiles" ..
    nmake

This will generate the import library `modio.lib` and the dynamic library `modio.dll` under the src/ directory.

## MinGW

### Setup

* Download and install the [MinGW](http://www.mingw.org/) with MinGW32-Make support. Then add mingw32-make.exe to your environment path.
* Install the [32 bits Microsoft Visual C++ Redistributable](http://www.microsoft.com/download/en/details.aspx?id=5555)

We ship the Zlib and Curl binaries under the `lib/MinGW` directory but feel free to build them yourself by following [our guide](https://github.com/DBolical/modioSDK/tree/master/lib).

### Build

    cd src
    mkdir build
    cd build
    cmake -G"MinGW Makefiles" ..
    mingw32-make

This will generate the import library `modio.a` and the dynamic library `modio.dll` under the src/ directory.

# Linux

### Setup

Install the following dependencies:

    #Debian, Ubuntu
    apt-get install g++ zlib1g-dev libcurl4-gnutls-dev

    #Fedora
    dnf install gcc-c++ libcurl-devel zlib-devel

### Build

    mkdir build
    cd build
    cmake ..
    make

This will generate the shared library `libmodio.so` library under the build/ directory.

# OSX

### Setup

Install the build essentials shipped with XCode.

### Build

    mkdir build
    cd build
    cmake ..
    make

This will generate the shared library `libmodio.dylib` library under the build/ directory.