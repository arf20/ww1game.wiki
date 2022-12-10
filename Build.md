# Unix-like build

Currently this only compiles in Linux (haven't tried BSD yet). I will fix Windows (ugh) support in the future.

Very standard CMake C++ project.
First, dependencies of course
```
sudo apt install build-essential cmake libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev`
```
And then, as any CMake project
```
mkdir build && cd build
cmake ..
make
```

Optionally add `-DCMAKE_BUILD_TYPE=Debug` to build with Debug symbols for gdb