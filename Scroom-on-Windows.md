# Credits

The Windows version of scroom would not have been possible without the help of "Sep group 2", doing their final project "Scroom++" at the [TU/e](https://www.tue.nl/universiteit/faculteiten/wiskunde-en-informatica) for [Canon](https://cpp.canon/). You can find their original work [here](https://gitlab.com/sep-group-2).

# Prebuilt binaries

* **People working for Canon Production Printing**
  * [Stable versions](https://github.com/SCROOM-plugin-cpp/SCROOM-plugin-cpp/releases)
  * [Latest development snapshots](https://fuzzy.mandryn.eu/~project/scroom/travis/scroom-cpp/builds/next/)
* **Everyone else**
  * [Stable versions](https://fuzzy.mandryn.eu/~project/scroom/travis/scroom/builds/master/)
  * [Latest development snapshots](https://fuzzy.mandryn.eu/~project/scroom/travis/scroom/builds/next/)

# Setting up a windows VM

Using a dedicated VM is of course not necessary but very convenient for separating everything from your native environment, reverting to snapshots etc.
The [pre-built VMs from Microsoft](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/) are quite handy for this purpose. If you have the resources, do yourself a favor and give the VM 4GB of RAM and 4 CPU cores.

# Setting up MSYS

In order to keep the building somewhat simple, we will be using the MSYS platform. To set it up, follow these steps.

* Download the MSYS x64 One-Click Installer from https://www.msys2.org/ and execute it
* Install MSYS with the default parameters, do not change the install path!
* Open an MSys shell from the start menu
* Install the required packages by invoking the following commands
  ```
  # First update the cache. If you're asked to close the terminal and run the upgrade again, do it
  pacman -Syu
  # Next, install all required packages. This list may be updated in the future
  pacman -S  doxygen git make mingw-w64-x86_64-boost mingw-w64-x86_64-cmake mingw-w64-x86_64-dlfcn mingw-w64-x86_64-gcc mingw-w64-x86_64-glade mingw-w64-x86_64-gtest mingw-w64-x86_64-gtk-update-icon-cache mingw-w64-x86_64-gtk3 mingw-w64-x86_64-libglade mingw-w64-x86_64-python mingw-w64-x86_64-python-pip mingw-w64-x86_64-toolchain pkg-config zip mingw-w64-x86_64-ninja
  ```
* Now open a MinGW64 shell from the start menu, and install the Conan package manager and cmake-format by typing `pip install conan cmake-format`

# CLion on Windows

You can do MinGW development with CLion, but there are a few gotchas, mostly having to do with the integration of the Conan package manager. For minimum hassle, Conan has to be installed in MinGW (we just did that, above), and has to use the MingGW python version. That last step is automatic when building from the MinGW command line, but from within CLion, you have to make sure that **your path doesn't contain any version of python**. 

With that out of the way
* Define a toolchain (in File->Settings->Build, Execution, Deployment->Toolchain)
  * Environment: C:\msys64\mingw64
  * cmake: C:\msys64\mingw64\bin\cmake.exe
  * The rest should be autodetected
* Define a new profile (in File->Settings->Build, Execution, Deployment->CMake)
  * Use the toolchain you just defined
  * In CMake options put `-GNinja`
* Be sure to also check out [[Scroom in CLion]] for further tips and gotchas. Do make sure to use the `ENVIRONMENT.cmd` for your environment variables, not `ENVIRONMENT`
