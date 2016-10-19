* For debugging
  ```
  ./configure --enable-debug-tiles --disable-multithreading CFLAGS="-g -O0" CXXFLAGS="-g -O0"
  ```
* Doxygen
  ```
  ./configure --enable-doxygen-all-code
  ```
* Clang
  ```
  ./configure CC=clang CXX=clang++
  ```
* Work with Eclipse CDT indexer
  ```
  ./configure --disable-silent-rules
  ```
* 3rd party plugin development
  ```
  ./configure --prefix=${HOME}/opt/scroom-snapshot
  ```
  and
  ```
  ./configure CPPFLAGS=-I${HOME}/opt/scroom-snapshot/include/ LDFLAGS=-L${HOME}/opt/scroom-snapshot/lib
  ```
* Debian package build
  ```
  ./configure  LDFLAGS="-Wl,-z,defs"
  ```
* ccache
  ```
  ./configure CC="ccache gcc" CXX="ccache g++" &&
  make distcheck DISTCHECK_CONFIGURE_FLAGS='CC="ccache gcc" CXX="ccache g++"'
  ```