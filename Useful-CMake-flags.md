# CMake flags

Pass these when invoking `cmake` to configure Scroom.

| Name | Description |
|------|-------------|
|-GNinja | Use `ninja` instead of `make`|
| --graphviz=scroom.dot | Generate graphs with dependency information (graphviz/dot format) |

# CMake variables

Pass these with `-D` to `cmake` at any time (and/or use the `ccmake` tool to change them interactively).

| Name | Description |
|------|-------------|
|CMAKE_INSTALL_PREFIX | Install somewhere else |
|CMAKE_EXPORT_COMPILE_COMMANDS=ON | Generate a compilation database (useful for clang-tidy or SourceTrail) |

# Environment variables

| Name | Description |
|------|-------------|
| VERBOSE=1 | Log the build commands that are being invoked | 

# Ninja flags

Ninja flags can be passed to `cmake --build` after a double hyphen `--`.

| Name | Description |
|------|-------------|
| -k n | Stop after n errors. Default is 1. My personal favorite is 0 (unlimited) |
