The [official document](https://golang.org/doc/install#requirements) says
> ... [on Windows], use MinGW (386) or MinGW-W64 (amd64) gcc. No need for cygwin or msys.

There are several ways to install MinGW on Windows:
* Some people have good experiences with MSYS2: https://www.msys2.org/
* Many people have good experiences with TDM-GCC: https://jmeubank.github.io/tdm-gcc/, https://github.com/jmeubank/tdm-gcc/releases
* The [go-sdl2]() project recommends to download the installer from here: http://mingw-w64.org/doku.php/download, which then goes here: http://win-builds.org/doku.php
* The [g3n engine](https://github.com/g3n/engine) project recommends to download [this file](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/) in [this folder](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/). However, please note that there are several release files in this [MinGW-w64 project](https://sourceforge.net/projects/mingw-w64/), some [other release files](https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/) provided there might be also okay.


On Mac, the [official document](https://golang.org/doc/install#requirements) says
> You only need to install the command line tools for Xcode. If you have already installed Xcode 4.3+, you can install it from the Components tab of the Downloads preferences panel. 
