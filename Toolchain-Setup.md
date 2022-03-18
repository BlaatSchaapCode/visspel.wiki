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


## Microsoft Visual Studio 2022

Visual Studio can be downloaded from https://visualstudio.microsoft.com/downloads/
* For a free version with IDE, Download [Visual Studio Community 2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false)
* For a free version without IDE, Download [Build Tools for Visual Studio 2022](https://aka.ms/vs/17/release/vs_BuildTools.exe)

These are web installers, that download the actual software during the installation process. To create an offline installer, follow these instructions https://docs.microsoft.com/en-us/visualstudio/install/create-an-offline-installation-of-visual-studio
Please note, the "Community Edition" and "Build Tools" do not complement each other. If you install both, the compiler and its support files will be installed twice. Such an installation will take up several gigabytes (~10).  One can use the compiler from the command line with the Community Edition as well. So the build tools are only recommended when the IDE is not being used at all. (eg. on a build server)

Select Workload "Desktop development wiht C++" (?)


# Linux Toolchain Setup

## ArchLinux

On ArchLinux, we assume `yaourt` has been installed as pacman/aur helper. Pacman will do `sudo pacman` if we are installing a package from the configured repositories, otherwise, it will build a package from the `AUR` repository. 
The AUR repository, is the Arch User Repository, where users can supply PKGBUILD files to build additional packages. 
Yaourt is provided by ArchLinbux France, instructions can be found at https://archlinux.fr/yaourt


### Cross Compiling toolchain for MinGW

```
yaourt -S  mingw-w64-toolchain
```


```
yaourt -S mingw-w64-sdl2
```