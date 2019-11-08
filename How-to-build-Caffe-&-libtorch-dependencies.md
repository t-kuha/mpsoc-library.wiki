## Boost
  - Reference: https://stackoverflow.com/questions/29029867/cross-compile-boost-1-57-0-on-ubuntu-for-arm

  ```shell-session
  $ ./bootstrap.sh 
  
  # Replace the line in project-config.jam:
  #     using gcc ; 
  # with
  #     using gcc : arm64 : aarch64-linux-gnu-g++ ;
  
  $ ./b2 install \
  toolset=gcc-arm64 \
  variant=release \
  link=shared \
  threading=multi \
  runtime-link=shared \
  --prefix=_install \
  --with-thread \
  --with-system \
  --with-filesystem \
  -j$(nproc)  
  ```

***

## gflags

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/

# Configuration
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_SHARED_LIBS=ON

# Build & install
$ cmake --build . --config Release --target install -- -j$(nproc)
```

***

## glog

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/

# Configuration
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install \
-DBUILD_TESTING=OFF \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_SHARED_LIBS=ON

# Build & install
$ cmake --build . --config Release --target install -- -j$(nproc)
```

***

## leveldb

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/

$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install \
-DCMAKE_BUILD_TYPE=Release \
-DLEVELDB_BUILD_TESTS=OFF \
-DLEVELDB_BUILD_BENCHMARKS=OFF \
-DBUILD_SHARED_LIBS=ON

$ cmake --build . --config Release --target install -- -j$(nproc)
```
***

## LMDB

- Modify Makefile

  - Before:

  ```Makefile
  CC      = gcc
  AR      = ar
  OPT = -O2 -g
     ...
  prefix  = /usr/local
  ```

  - After:

  ```Makefile
  CC      = aarch64-linux-gnu-gcc
  AR      = aarch64-linux-gnu-ar
  OPT = -O3
     ...
  prefix  = <lib output dir>
  ```
  
- Build

```shell-session
$ make -j$(nproc) install
```

***

## OpenBLAS

- Building with CMake causes incompatibility with libtorch; go the Makefile way

```shell-session
# Via Makefile
$ make -j$(nproc) \
CC=aarch64-linux-gnu-gcc HOSTCC=gcc \
CROSS=1 TARGET=ARMV8
$ make PREFIX=_install install

# or with CMake...
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release -DNOFORTRAN=1 -DBUILD_SHARED_LIBS=1 \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install
```

#### protobuf

- First, build protoc for host in static linking mode...

```bash
$ mkdir _protoc_host
$ ./autogen.sh
$ ./configure --prefix=<protobuf output for host> --enable-shared=no
$ make -j`nproc` install
```

- Then, build for target (64bit ARM CPU)...

```bash
$ ./configure ${CONFIGURE_FLAGS}\
> --prefix=<lib output dir> \
> --with-protoc=<protobuf output for host>/bin/protoc
$ make clean
$ make -j`nproc` install
```
***

## snappy

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/

$ cmake .. \
-G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=<output dir> \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_SHARED_LIBS=ON \
-DSNAPPY_BUILD_TESTS=OFF
$ cmake --build . --config Release --target install -- -j$(nproc)
```

***

## RocksDB

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/

# Configure
$ cmake .. -G"Ninja" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DWITH_TESTS=OFF \
-DWITH_TOOLS=OFF \
-DWITH_GFLAGS=OFF \
-DPORTABLE=ON

# Build & install
$ cmake --build . --config Release --target install -- -j$(nproc)
```

***

## ZeroMQ

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc

# Build & install
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=_install -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DBUILD_STATIC=OFF -DBUILD_TESTS=OFF -DWITH_DOCS=OFF -DWITH_PERF_TOOL=OFF

$ cmake --build . --config Release --target install -- -j$(nproc)
```