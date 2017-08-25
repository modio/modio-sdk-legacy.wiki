# Windows

## VisualC++

### Setup

In order to compile using the [Visual C++ Redistributable](https://www.microsoft.com/en-US/download/details.aspx?id=48145). The `nmake` command is available on the Visual C++ command line interface provided by the Redistributable or you can add it to your environment path.

### Build

    cd src
    nmake -f MakefileVisual build
    nmake -f MakefileVisual link

This will generate the `libmodworks.lib` library under the src/ directory.

## MinGW

### Setup

Download and install the [MinGW](http://www.mingw.org/) with MinGW32-Make support. Then add mingw32-make.exe to your environment path.

### Build
    cd src
    mingw32-make -f MakefileMingW

This will generate the `libmodworks.a` library under the src/ directory.

# Linux

### Setup

Install the following dependencies:

    #Debian, Ubuntu
    apt-get install g++

    #Fedora
    dnf install gcc-c++

### Build

    cd src
    make

This will generate the `libmodworks.lib` library under the src/ directory.