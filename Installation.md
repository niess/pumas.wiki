_In order to include PUMAS in your project you simply need a copy of the files
[pumas.h](https://github.com/niess/pumas/blob/master/include/pumas.h) and
[pumas.c](https://github.com/niess/pumas/blob/master/src/pumas.c). Nevertheless,
hereafter are detailed instructions for building PUMAS as a standalone library,
for building the `pumas-tabulate` executable and for building the examples.
**Note** that whatever the method used or the platform, you'll need a C99
compatible compiler, e.g. `gcc` on UNIX or `Visual Studio` on Windows._

## Using `make` on UNIX

On UNIX you might directly use the provided
[Makefile](https://github.com/niess/pumas/blob/master/Makefile). E.g., cloning
the present repository:
```bash
git clone https://github.com/niess/pumas && cd pumas && make && make tabulate
```
This will build PUMAS as a shared library (in `lib/libpumas.so`) as well as the
`pumas-tabulate` executable, in the `bin` directory. In addition, the examples
can be built in the `bin` directory as well, by further issuing `make examples`.

## Using `cmake`

The toolchain for building PUMAS can also be generated using CMake with
the provided [CMakeLists.txt](CMakeLists.txt). _**Note** however that currently
there is no CMake support for building the examples._ Instructions for running
cmake on Windows and UNIX platforms are provided on the
[CMake website](https://cmake.org/runningcmake/). The following PUMAS specific
build options are available:

#### `BUILD_SHARED_LIBS` (`BOOL` | `TRUE`)
_Build PUMAS as a shared library. Set to `FALSE` in order to build PUMAS as a
static library instead._

#### `BUILD_TABULATE` (`BOOL` | `ON`)
_Build the `pumas-tabulate` executable, allowing to generate PDG like energy
loss tables for arbitrary materials._

#### `GDB_MODE` (`BOOL` | `OFF`)
_Enable specific options for debuging with `gdb`, on UNIX systems._
