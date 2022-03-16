# Windows Toolchain Setup

## MSYS

MSYS2 is a collection of tools and libraries providing you with an easy-to-use environment for building, installing and running native Windows software.

Download MSYS2 from https://www.msys2.org/ and follow the instructions as stated on their website.

After installing 

### MinGW64

For targetting x86_64, lanch "MSYS2 MinGW 64-bit". Take care to use this launcher when building.

#### Installing the toolchain. 
This should already be done if you followed the instructions on the MSYS2 website
```
pacman -S --needed base-devel mingw-w64-x86_64-toolchain
```

#### Installing git
```
pacman -S --needed git
```

#### Installing the SDL2 libraries
```
pacman -S --needed  mingw-w64-x86_64-SDL2  mingw-w64-x86_64-SDL2_gfx   mingw-w64-x86_64-SDL2_image   mingw-w64-x86_64-SDL2_mixer   mingw-w64-x86_64-SDL2_net   mingw-w64-x86_64-SDL2_ttf  
```

#### Installing the cxxopts library
```
pacman -S --needed  mingw-w64-x86_64-cxxopts
```

#### Installing the jsoncpp library
```
pacman -S --needed mingw-w64-x86_64-jsoncpp
```

#### Building the IMGUI library
There is no IMGUI package in the repository.
The ArchLinux User Repository (AUR) provides a PKGBUILD. These are user-provided pacakges that are built from source.
This PKGBUILD can be modified to build under MSYS2. This is a TODO.



