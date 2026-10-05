[Back to Contents](Home).

## Paths
The *Magpie* project consists of the following sub-modules:
- The basic calculation library can be found in the directory [libs/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/libs/magdyn).
- The code for the GUI is in the directory [magpie/tools/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/tools/magdyn).
- The code for the *Python* scripting interface can be found in the directory [magpie/tools_py/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/tools_py/magdyn).
- The code for the *C* programming interface can be found in the directory [magpie/tools_c](https://github.com/ILLGrenoble/magpie/tree/main/tools_c).


## Preliminary Steps
### General
The general steps to build *Magpie* for all operating systems are described here, please see the next sections for instructions specific to a certain system.

- *Magpie* needs a C++20 compatible compiler, for example [g++](https://gcc.gnu.org) or [clang++](https://clang.llvm.org), as well as [gfortran](https://gcc.gnu.org/wiki/GFortran).
- Please install development versions of the following libraries, preferably using your system's package manager:
  - [Boost](https://www.boost.org) and Boost-Python,
  - [Qt6](https://www.qt.io),
  - [Swig](https://www.swig.org),
  - [HDF5](https://www.hdfgroup.org/solutions/hdf5).
- Clone the source code repository: `git clone https://github.com/ILLGrenoble/magpie`.
- Change into the cloned repository: `cd magpie`.
- External libraries on which *Magpie* depends can be built using `./build_externals.sh`.


### 🐧 Preparing the build environment on Ubuntu
For [Ubuntu](https://ubuntu.com), run the following commands:
```
sudo apt install git wget cmake g++ libboost-all-dev swig \
    qt6-tools-dev qt6-svg-dev libhdf5-dev libgl1-mesa-dev

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./build_externals.sh
```


### 🐧 Preparing the build environment on Fedora
For [Fedora](https://www.fedoraproject.org), run the following commands:
```
sudo dnf install git wget cmake clang boost-devel boost-python3 \
    qt6-qtbase-devel qt6-qtsvg-devel qcustomplot-qt6-devel \
    swig lapack-devel hdf5-devel qhull-devel root-minuit2

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./setup/externals/build_gemmi.sh
```


### 🔱 Preparing the build environment on FreeBSD
For [FreeBSD](https://www.freebsd.org), run the following commands:
```
pkg install git wget cmake bash sudo \
    boost-all boost-libs qt6-base qt6-svg \
    swig lapack lapacke hdf5 qhull gemmi 

git clone https://github.com/ILLGrenoble/magpie
cd magpie
sh ./setup/externals/build_minuit.sh
sh ./setup/externals/build_qcp.sh
```


### 🍎 Preparing the build environment on Mac
Install [Homebrew](https://brew.sh) and run the following commands:
```
brew install git wget cmake llvm gcc boost boost-python3 python \
    swig hdf5 qt qtbase qt3d qtimageformats qtsvg qttools

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./build_externals.sh
```


## Compiling the full *Magpie* Package
In the *Magpie* repository (as set up above), issue the following commands:

- Build: `cmake -DBUILD_MODULES=False -B build && cmake --build build --parallel 4`.
- Install: `sudo cmake --install build --strip`
- Alternatively, the program can be directly launched via `./build/magpie/magpie` without installation.



## Alternative: Compiling Individual Modules
If you want to just compile individual program modules, not the full package, instead follow these instructions.

### Compiling the *Magpie* GUI as Stand-Alone Program
- Go to the GUI's directory: `cd tools/magdyn/`.
- Build the program: `cmake -B build && cmake --build build --parallel 4`.
- The program can be launched via `./build/magpie`.


### Compiling the *Magpie* Python Package
- Go to the module's directory: `cd tools_py/magdyn/`.
- Build the *Python* package: `cmake -B build && cmake --build build --parallel 4`.
- Install the *Python* package: `cmake --install build --strip`.


### Compiling the *Magpie* C Library
- Go to the module's directory: `cd tools_c`.
- Create a "build" directory: `mkdir build && cd build`.
- Build the *C* library: `cmake .. && make -j4`.
- Please see the [test programs](https://github.com/ILLGrenoble/magpie/tree/main/tools_c/tests) on how to use the *C* interface.
