## Setup

Shell requirements:
```nix
  nativeBuildInputs = [
    cmake
    SDL2.dev
    SDL2_net.dev
    libogg.dev
    libvorbis.dev
    ffmpeg.dev
  ];
```

```bash
git clone https://github.com/KranX/Vangers
cd Vangers
```

## Clunk
```bash
git clone https://github.com/stalkerg/clunk
cd clunk
mkdir install
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=../install/ ..
make install
cd ..
export CLUNK_ROOT=`pwd`/install
```

## Build

Continue with the game:
```bash
cd Vangers/build
cmake ..
```
Note: the "cmake/FindClunk.cmake" needs to use the `$ENV{CLUNK_ROOT}` to find it.