
## Use `zig cc`

This is a fresh way which might be not mature yet.
Some refs:
* https://github.com/golang/go/issues/43078, https://github.com/golang/go/issues/44695
* https://lucor.dev/post/cross-compile-golang-fyne-project-using-zig
* https://dev.to/kristoff/zig-makes-go-cross-compilation-just-work-29ho
* https://andrewkelley.me/post/zig-cc-powerful-drop-in-replacement-gcc-clang.html
* https://blog.afoolishmanifesto.com/posts/golang-zig-cross-compilation/

## Use Xcode (for Mac only) or GCC

On Linux, it is easy, just install `gcc`, or `build-essential`.

For Mac, the [official document](https://golang.org/doc/install#requirements) says
> You only need to install the command line tools for Xcode. If you have already installed Xcode 4.3+, you can install it from the Components tab of the Downloads preferences panel. 

I also heard that some gophers have successes by using homebrew: `brew install gcc`.

For Windows, the [official document](https://golang.org/doc/install#requirements) says
> ... [on Windows], use MinGW (386) or MinGW-W64 (amd64) gcc. No need for cygwin or msys.

MinGW means **_Minimalist GNU for Windows_**.

There are several ways to install MinGW on Windows:
* Some people have good experiences with MSYS2: https://www.msys2.org/. After installing MSYS2, run `pacman -S mingw-w64-x86_64-toolchain mingw-w64-x86_64-pkg-config` to install MinGW and pkg-config.
* Many people have good experiences with TDM-GCC: https://jmeubank.github.io/tdm-gcc/, https://github.com/jmeubank/tdm-gcc/releases
* The [go-sdl2]() project recommends to download the installer from here: http://mingw-w64.org/doku.php/download, which then goes here: http://win-builds.org/doku.php
* The [g3n engine](https://github.com/g3n/engine) project recommends to download [this file](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/) in [this folder](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/) of the [MinGW-w64 project](https://sourceforge.net/projects/mingw-w64/). However, [some other release files](https://sourceforge.net/projects/mingw-w64/files/mingw-w64/mingw-w64-release/) provided in this project might be also okay.
* [The official way](http://www.mingw.org/wiki/Getting_Started) might be the least popular way to install MinGW.

Some ways provide the choice to install 32-bit or 64-bit MinGW version. Some ways might config the `PATH` automatically, some might not, so you need do it manually.

## CGO cross platform compile

* https://github.com/karalabe/xgo
* https://github.com/tpoechtrager/osxcross