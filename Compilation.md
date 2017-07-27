## Requirements

You will need the following packages to build the code

* geant4
* cmake
* root
* python
* git (optional)
* boost (optional)

## Build Instructions

We are using an "out of source" build system, which means that the directory where the build products (compiled files) are created is different from the directory with the source code. This keeps the directory with the source code clean.

To build you will first need to create the build directory. If you choose for example a build directory called `build` you would execute:
```
mkdir build
cd build
```

Next, you will use `cmake` to setup the build system:
```
cmake ..
```

Finally, you build the entire simulation by running `make` in your build directory:
```
make
```
During development, it may be easier to run `make -C build` from the top of the source directory.