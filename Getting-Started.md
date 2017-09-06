# Windows

## Step 1: Linking the Libraries

ModworksSDK is built on the top of LibCurl, LibZip, Minizip and Pthread. In order to use ModworksSDK on your project you will need to link the libraries depending on your compiler.

### Visual C++

If you are using Visual C++ compiler, link all the `.lib` files provided by the SDK under the `/lib` subdirectory.

    libcurl.a
    libcurldll.a
    zlib.lib
    zdll.lib
    pthreadVC2.lib
    libmodworks.lib

### MinGW

If you are using Visual C++ compiler, link the the `libmodworks.a` files provided by the SDK under the `/lib` subdirectory.

    libmodworks.a

Also add the following compiler flags in order to compile using c++11 and the libraries that should be already present inside your MinGW 

    -std=c++11
    -lcurl
    -pthread
    -lz

## Step 2: Including the Headers

Add the `include/` directory to your include path.

## Step 3: Initializing ModworksSDK

That's it! You should be able to use the ModworksSDK on your project.

    #include <ModworksSDK.h>
    int main()
    {
      modworks::SDK mworks = new modworks::SDK(/*your game id*/7, "YOUR-API-KEY");
      return 0;
    }

## Example Makefiles

### MinGW

https://github.com/DBolical/modworksSDK/blob/master/examples/MakefileMingW

### Visual C++

https://github.com/DBolical/modworksSDK/blob/master/src/MakefileVisual

# Linux

## Step 1: Linking the Libraries

## Step 2: Including the Headers

## Step 3: Initializing ModworksSDK