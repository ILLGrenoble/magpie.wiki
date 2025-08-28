[Back to Contents](Home).

## Paths
The magnon code consists of the following sub-modules:
- The basic calculation library can be found in the directory [magpie/tlibs2/libs/magdyn](https://github.com/ILLGrenoble/magpie/tree/master/tlibs2/libs/magdyn).
- The code for the GUI is in the directory [magpie/tools/magdyn](https://github.com/ILLGrenoble/magpie/tree/master/tools/magdyn).
- The code for the *Python* scripting interface can be found in the directory [magpie/tools_py/magdyn](https://github.com/ILLGrenoble/magpie/tree/master/tools_py/magdyn).


## Preliminary Steps
- Clone the source code repository: `git clone https://github.com/ILLGrenoble/magpie`.
- Change into the cloned repository: `cd magpie`.
- External libraries on which *Magpie* depends can be build using `./build_externals.sh`.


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
