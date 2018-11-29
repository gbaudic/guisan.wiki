# Building on Windows

## Visual Studio

A VS solution and project file for VS 2017 can be found at the root of the `msvc` branch of this repository. Make sure the dependencies (SDL2, SDL2_ttf, SDL2_image, SDL2_mixer) are available; you may have to edit their location in the project properties depending on your exact configuration.  
The demos can also be built this way if needed, using the same solution file. 

## MSYS2

The locations are slightly different from the usual ones on a real Linux system. Make sure to use the shell named MSYS2 MinGW 32-bit or 64-bit (**NOT** MSYS!).

    export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/mingw64/lib/pkgconfig  # on 64-bit
    export PKG_CONFIG_PATH=$PKG_CONFIG_PATH:/mingw32/lib/pkgconfig  # on 32-bit
    scons prefix=/mingw**

On Appveyor: the system seems to be quite different. TBD