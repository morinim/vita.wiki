# Walkthrough: compiling Vita under Windows

## Prerequisites

There're many possibilities:

- [MinGW + CMake](#mingw-and-cmake)
- [MinGW + MSYS2](#mingw-and-msys2)
- [Windows Subsystem for Linux](#windows-subsystem-for-linux)
- Visual Studio + CMake (TODO)

### Notes
- The MinGW distribution available at *nuwens.net* is the suggested one because it's easy to install and always up to date. It's not mandatory: any **recent** distribution *should* be enough.

## MinGW and CMake

This is the way we build and test the framework under Windows.

1. [Download][1] the full distribution (including `git`) of MinGW .
   Install MinGW in a non-system folder (e.g. `C:\MinGW\`).
3. Download and install [CMake][2] (when asked select the checkbox to add CMake to the system path).
4. Clone Vita:
   ```PowerShell
   git clone https://github.com/morinim/vita.git
   ```
5. Run CMake:
   ```PowerShell
   cd c:\vita\src
   mkdir build
   cd build
   cmake -G "MinGW Makefiles" ..
   ```
   The default generator for Windows is set to `NMake`. The `"MinGW Makefiles"` generator produces makefiles that use `cmd.exe` as shell. They don't require a Unix shell.
6. Make what you need (e.g. ```make forex```) or make all (just ```make```).

## MinGW and MSYS2

It can be done (it was the old building environment for Windows) but, at the moment, it's not documented.

If you're [experiencing long delays][4] after the `make` command, try `make -r` (avoids implicit rules).

## Windows Subsystem for Linux
*Thanks to Paolo Ucchino for advising and experimenting this environment*

**Requires Windows 10**

1. [Install][3] the [Windows Subsystem for Linux][5]. Choose the Ubuntu distribution and install only the command-line.
2. Update your WSL environment to make sure it's pointing to the latest catalog of software:
   ```Shell
    sudo apt update
    sudo apt upgrade
    ```
3. Install the developer tools:
   ```Shell
   sudo apt install build-essential g++
   sudo apt install libboost-all-dev
   ```
   possibly also:
   ```Shell
   sudo apt install cmake
   ```
4. Clone Vita:
   ```Shell
   git clone https://github.com/morinim/vita.git
   ```
4. Make what you need (e.g. `make forex` or `make sr`).

   **NOTE**: testing code needs a recent version of the Boost Test Framework (at least v1.6x supporting the new `BOOST_TEST` generic assertion). At the moment Ubuntu supports a previous version of Boost and you cannot build the tests (`make test/*` / `make tests`) but it's mainly of interest to developers of the framework.

[1]: https://nuwen.net/mingw.html
[2]: https://cmake.org/download/
[3]: https://msdn.microsoft.com/commandline/wsl/install_guide
[4]: http://stackoverflow.com/q/8571657/3235496
[5]: https://blogs.windows.com/buildingapps/2016/07/22/fun-with-the-windows-subsystem-for-linux/