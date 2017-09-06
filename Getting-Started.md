Before starting this guide, download the [TODO: ModworksSDK](#), it provides all the files needed to integrate Modworks into your game or modding tool. MinGW and Visual C++ are supported for Windows and GCC for Linux. This page explains how to link, include and initialize the SDK.

# Step 1: Linking the Libraries

ModworksSDK is built on the top of [LibCurl](https://curl.haxx.se/libcurl/), [Zlib](https://zlib.net/), [Minizip](http://www.winimage.com/zLibDll/minizip.html) and [Pthread](http://www.gnu.org/software/hurd/libpthread.html). In order to use it on your project you will need to link the libraries depending on your compiler.

## Windows Visual C++

Link all the `.lib` files provided by the SDK under the `/lib` subdirectory.

    libcurl.a
    libcurldll.a
    zlib.lib
    zdll.lib
    pthreadVC2.lib
    libmodworks.lib

## Windows MinGW

Link the the libraries provided by the SDK under the `/lib` subdirectory.

    libcurl.a
    libcurldll.a
    libz.a
    libmodworks.a

Also add the following compiler flags in order to compile using c++11 and using pthread.

    -std=c++11
    -pthread

## Linux GCC

ModworksSDK uses LibCurl, LibZip, Minizip and Pthread. Usually, they are already present on your Linux distribution. If it's not the case, install them using your package manager:

    apt-get install libcurl4-openssl-dev libzip-dev libpthread-stubs0-dev

Link the the `libmodworks.a` library provided by the SDK under the `/lib` subdirectory. And add the flags and dependencies needed.

    -std=c++11
    -lcurl
    -pthread
    -lz

# Step 2: Including the Headers

Add the provided `include/` directory to your include path.

# Step 3: Initializing ModworksSDK

That's it! You should be able to use the ModworksSDK on your project.

    #include <ModworksSDK.h>
    int main()
    {
      modworks::SDK mworks = new modworks::SDK(/*your game id*/7, "YOUR-API-KEY");
      return 0;
    }

# Example Makefiles

## Visual C++

Makefile sample executable with the `nmake -f MakefileVisual` command provided by Visual C++: [MakefileVisual](https://github.com/DBolical/modworksSDK/blob/master/examples/MakefileVisual)

## MinGW

Makefile sample executable with the `MinGW32-make.exe -f MakefileMingW` command: [MakefileMingW](https://github.com/DBolical/modworksSDK/blob/master/examples/MakefileMingW)

## GCC

Makefile sample executable with the `make` command provided by the GNU GCC: [Makefile](https://github.com/DBolical/modworksSDK/blob/master/examples/Makefile)