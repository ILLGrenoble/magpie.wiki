[Back to Contents](Home).

## Preliminary Steps (for Ubuntu)
Run the following commands:
```
sudo apt install git wget cmake g++ libboost-all-dev swig \
    qt6-tools-dev qt6-svg-dev libhdf5-dev libgl1-mesa-dev

git clone https://github.com/ILLGrenoble/magpie
cd magpie
./build_externals.sh
```

## Compiling the *Magpie* C Library
- Go to the library's directory: `cd tools_c`.
- Create a "build" directory: `mkdir build && cd build`.
- Build the *C* library: `cmake -DCMAKE_BUILD_TYPE=Release .. && make -j4`.
  This creates the *libmagpie_c.so* dynamic library file.


## Using *Magpie* from a *McStas* simulation
- Go to the test directory: `cd tools_c/test`.
- Compile the *McStas* test instrument towards C code: `mcstas -o test.c test.instr`.
- Compile the C code and link to the *Magpie* library: `gcc -I.. -L../build -o test test.c -lmagpie_c -lm`.
  The include directory (switch -I) has to point to the *magpie_c.h* file's path, the library directory (switch -L) has to point to path of the *libmagpie_c.so* file.
- Run the instrument simulation: `LD_LIBRARY_PATH=../build ./test`.
  The LD_LIBRARY_PATH has to point to where the *libmagpie_c.so* file is found.
