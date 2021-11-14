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

# Environment variables

| Name | Description |
|------|-------------|
| VERBOSE=1 | Log the build commands that are being invoked | 
