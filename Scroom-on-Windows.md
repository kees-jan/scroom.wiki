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
* Open an MinGW shell by executing C:\msys64\mingw64.exe
* Install the required packages by invoking the following commands
```
# First update the cache. If you're asked to close the terminal and run the upgrade again, do it
pacman -Syu
# Next, install all required packages. This list may be updated in the future
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-boost mingw-w64-x86_64-gtk2 mingw-w64-x86_64-glade mingw-w64-x86_64-libglade mingw-w64-x86_64-gtest libtool pkg-config mingw-w64-x86_64-dlfcn automake autoconf doxygen make ccache git mingw-w64-x86_64-cmake mingw-w64-x86_64-python mingw-w64-x86_64-python-pip mingw-w64-x86_64-toolchain
```

# Building Scroom on windows

Make sure you have set up your Windows development environment as described above

* Switch to the branch that you want to build
* Create a folder somewhere into which you want Scroom to be built, e.g. C:/Users/User/Desktop/scroombuild
* Open a MinGW prompt (`C:\msys64\mingw64.exe`)
* Change to the directory where the Scroom repository is located
* Invoke `autoreconf -i`
* Invoke `./configure --prefix=C:/Users/User/Desktop/scroombuild`. If you are using a different folder, change the prefix accordingly. **Important**: Make sure to use **forward** slashes in the path
* Invoke make install-win-portable


The folder `C:/Users/User/Desktop/scroombuild` should now contain the Scroom executable and all libraries it requires. Simply run `scroom.exe` and everything should work. The application is fully portable so you should be able to copy the folder to any other Windows machine and run Scroom there.



