[Back to Contents](Home).

This is a step-by-step guide on how to run *Magpie* from within a *McStas* simulation.


## Preliminary Steps (for Ubuntu)
- Run the following commands to install the needed system packages:
  ```
  sudo apt install git wget cmake g++ libboost-all-dev swig \
      qt6-tools-dev qt6-svg-dev libhdf5-dev libgl1-mesa-dev
  ```

- Ether clone the *Magpie* repository:
  ```
  git clone https://github.com/ILLGrenoble/magpie
  cd magpie
  ```

- ... or update an existing version:
  ```
  cd magpie
  git pull
  ```

- Build the needed external libraries (from within the *Magpie* root directory):
  ```
  ./build_externals.sh
  ```



## Compiling the *Magpie* C Library
Go to [tools_c](https://github.com/ILLGrenoble/magpie/tree/main/tools_c),
the C library's directory (from the *Magpie* root directory), and build the library:
```
cd tools_c
cmake -DCMAKE_BUILD_TYPE=Release -B build && cmake --build build --parallel 4
```
This creates the *build/libmagpie_c.so* dynamic library.


## Using *Magpie* from a *McStas* Simulation
- Go to the *test* directory (from the [magpie/tools_c](https://github.com/ILLGrenoble/magpie/tree/main/tools_c) directory) 
  and compile the *McStas* test instrument, [test.instr](https://github.com/ILLGrenoble/magpie/blob/main/tools_c/tests/test.instr), towards C code:
  ```
  cd test
  mcstas -o test.c test.instr
  ```
  This creates the *test.c* file containing the code for the simulation.

- Compile the C code and link to the *Magpie* library:
  ```
  gcc -I.. -L../build -o test test.c -lmagpie_c -lm
  ```
  This creates the executable file *test*.  
  The include directory (switch -I) has to point to the [magpie_c.h](https://github.com/ILLGrenoble/magpie/blob/main/tools_c/magpie_c.h) file's path (found one directory above, under [magpie/tools_c](https://github.com/ILLGrenoble/magpie/tree/main/tools_c)). 
  The library directory (switch -L) has to point to path of the *libmagpie_c.so* file created before (found under *magpie/tools_c/build*).

- Run the instrument simulation:
  ```
  LD_LIBRARY_PATH=../build ./test
  ```
  The *LD_LIBRARY_PATH* has to point to where the *libmagpie_c.so* file is found, 
  i.e. to the *build* directory created before.
