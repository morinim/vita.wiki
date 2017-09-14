# Walkthrough: compiling Vita under Windows

## Prerequisites

There're many possibilities:

- [MinGW + CMake](#mingw-and-cmake)
- MinGW + MSYS2
- Visual Studio + CMake
- MinGW + Windows Subsystem for Linux

## MinGW and CMake

You can use the MinGW distribution available at [Nuwen][3]: it's easy to install and up to date. Indeed any other recent distribution is a valid option.

1. Download the full distribution (including `git`) of [MinGW available at nuwens.net][1]. This distribution is easy to install and always up to date but any other recent distribution is a valid option. Install MinGW in a non-system folder (e.g. `C:\MinGW\`).
3. Download and install [CMake][2] (select the checkbox to add CMake to the system path).
4. Clone Vita:
   ```Shell
   git clone https://github.com/morinim/vita.git
   ```
5. Run CMake:
   ```Shell
   cd c:\vita\src
   md build
   cmake -G "MinGW Makefiles" ..
   ```

   The default generator for Windows seems to be set to `NMake`. The `"MinGW Makefiles"` generator produces makefiles that use `cmd.exe` as shell. They do not require *msys* or a *Unix shell*.

[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/