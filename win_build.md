# Walkthrough: compiling Vita under Windows

## Prerequisites

There're many possibilities:

- [MinGW + CMake](#mingw-and-cmake)
- MinGW + MSYS2
- Visual Studio + CMake
- MinGW + Windows Subsystem for Linux

## MinGW and CMake

You can use the MinGW distribution available at [Nuwen][3]: it's easy to install and up to date. Indeed any other recent distribution is a valid option.

1. Download and install the full distribution of [MinGW at nuwens.net][1] (including `git`). Here we assume the install path is `C:\MinGW\` (any other non-system folder is ok).
2. Download and install [CMake][2] (select the checkbox to add CMake to the system path).
3. Clone Vita:
   ```Shell
   git clone https://github.com/morinim/vita.git
   ```
4. Run CMake:
   ```Shell
   cd c:\vita\src
   md build
   cmake -G "MinGW Makefiles" ..
   ```

   The default generator for Windows seems to be set to `NMake`

[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/
[3]: https://nuwen.net/