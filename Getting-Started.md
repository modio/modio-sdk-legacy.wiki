Before starting this guide, download the [ModworksSDK](https://apps.mod.works/sdk), it provides all the files needed to integrate Modworks into your game or modding tool. MinGW and Visual C++ are supported for Windows and GCC for Linux. This page explains how to link, include and initialize the SDK.

# Step 1: Linking the Libraries

## Windows Visual C++

Link the provided import library `modworks.lib` and place `modworks.dll` and all the DLL dependencies next to your executable.
The import library is located at `/lib/visualc++` and the DLLs at `/bin/visualc++`.

## Windows MinGW

Link the provided import library `modworks.a` and place `modworks.dll` and all the DLL dependencies next to your executable.
The import library is located at `/lib/mingw` and the DLLs at `/bin/mingw`.

**Note:** Modworks is compiled using C++11 so you will need to add the `-std=c++11` compiler flag.

## Linux GCC

ModworksSDK uses LibCurl, LibZip, Minizip and Pthread. Usually, they are already present on your Linux distribution. If it's not the case, install them using your package manager:

    apt-get install libcurl4-openssl-dev libzip-dev libpthread-stubs0-dev

Link the the provided shared library `libmodworks.so` provided by the SDK located in the `/lib/linux` directory.

**Note:** Modworks is built using C++11 so you will need to add the `-std=c++11` compiler flag.

# Step 2: Including the Headers

Add the provided `/include/` directory to your include path.

# Step 3: Initializing ModworksSDK

That's it! You should be able to use the ModworksSDK on your project.

    #include <ModworksSDK.h>
    int main()
    {
      modworks::SDK mworks = new modworks::SDK(/*your game id*/7, "YOUR-API-KEY");
      return 0;
    }

# Makefiles Examples

## Visual C++

The following file is executable with the `nmake` command (e.g. `nmake -f MakefileVisual`): [MakefileVisual](https://github.com/DBolical/modworksSDK/blob/master/examples/MakefileVisual)

## MinGW

The following file is executable with the `MinGW32-make.exe` (e.g. `MinGW32-make.exe -f MakefileMingW`): [MakefileMingW](https://github.com/DBolical/modworksSDK/blob/master/examples/MakefileMingW)

## GCC

The following is executable with the `make` command: [Makefile](https://github.com/DBolical/modworksSDK/blob/master/examples/Makefile)