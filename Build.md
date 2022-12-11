# Unix-like build

Haven't tried BSD yet.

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

# Windows (ew) build

Only tried MSYS/MinGW64, MSVC is probably broken

Very standard CMake C++ project.
First, dependencies of course
```
pacman -S build-essential cmake libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-mixer-dev`
```
And then, as any CMake project
```
mkdir build && cd build
cmake ..
make
```

Optionally add `-DCMAKE_BUILD_TYPE=Debug` to build with Debug symbols for a windows debugger (gdb for windows)