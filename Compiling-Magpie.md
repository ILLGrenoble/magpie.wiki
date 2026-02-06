[Back to Contents](Home).

## Paths
The magnon code consists of the following sub-modules:
- The basic calculation library can be found in the directory [magpie/tlibs2/libs/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/tlibs2/libs/magdyn).
- The code for the GUI is in the directory [magpie/tools/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/tools/magdyn).
- The code for the *Python* scripting interface can be found in the directory [magpie/tools_py/magdyn](https://github.com/ILLGrenoble/magpie/tree/main/tools_py/magdyn).
- The code for the *C* programming interface can be found in the directory [magpie/tools_c](https://github.com/ILLGrenoble/magpie/tree/main/tools_c).


## Preliminary Steps
### General
- *Magpie* needs a C++20 compatible compiler, for example [g++](https://gcc.gnu.org) or [clang++](https://clang.llvm.org), as well as [gfortran](https://gcc.gnu.org/wiki/GFortran).
- Please install development versions of the following libraries, preferably using your system's package manager:
  - [Boost](https://www.boost.org) and Boost-Python,
  - [Qt6](https://www.qt.io),
  - [Swig](https://www.swig.org),
  - [HDF5](https://www.hdfgroup.org/solutions/hdf5).
- Clone the source code repository: `git clone https://github.com/ILLGrenoble/magpie`.
- Change into the cloned repository: `cd magpie`.
- External libraries on which *Magpie* depends can be built using `./build_externals.sh`.


### Example: Fedora
For [Fedora](https://www.fedoraproject.org), run the following commands:
```
sudo dnf install git wget cmake clang boost-devel boost-python3 \
    qt6-qtbase-devel qt6-qtsvg-devel qcustomplot-qt6-devel \
    swig lapack-devel hdf5-devel qhull-devel root-minuit2

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./setup/externals/build_gemmi.sh
```


### Example: Ubuntu
For [Ubuntu](https://ubuntu.com), run the following commands:
```
sudo apt install git wget cmake g++ libboost-all-dev \
    qt6-tools-dev qt6-svg-dev gemmi gemmi-dev \
    swig liblapacke-dev libhdf5-dev

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./setup/externals/build_minuit.sh
./setup/externals/build_qhull.sh
./setup/externals/build_qcp.sh
```


## Compiling the *Magpie* GUI as Stand-Alone Program
- Go to the GUI's directory: `cd tools/magdyn/`.
- Create a "build" directory: `mkdir build && cd build`.
- Build the binary: `cmake -DCMAKE_BUILD_TYPE=Release .. && make -j4`.
- The program can be launched via `./magpie`.


## Compiling the *Magpie* Python Package
- Go to the module's directory: `cd tools_py/magdyn/`.
- Create a "build" directory: `mkdir build && cd build`.
- Build the *Python* package: `cmake -DCMAKE_BUILD_TYPE=Release .. && make -j4`.
- Install the *Python* package: `sudo make install`.


## Compiling the *Magpie* C Library
- Go to the module's directory: `cd tools_c`.
- Create a "build" directory: `mkdir build && cd build`.
- Build the *C* library: `cmake -DCMAKE_BUILD_TYPE=Release .. && make -j4`.
- Please see the [test programs](https://github.com/ILLGrenoble/magpie/tree/main/tools_c/tests) on how to use the *C* interface.