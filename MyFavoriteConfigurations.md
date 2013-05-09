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