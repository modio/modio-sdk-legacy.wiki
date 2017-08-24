# Windows

## VisualC++

    cd src
    nmake -f MakefileVisual build
    nmake -f MakefileVisual link

This will generate the `libmodworks.lib` library under the src/ directory.

## MingW

    cd src
    mingw32-exe -f MakefileMingW

This will generate the `libmodworks.a` library under the src/ directory.

# Linux

    cd src
    make

This will generate the `libmodworks.lib` library under the src/ directory.