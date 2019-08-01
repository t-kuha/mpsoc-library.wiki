***

#### Boost
  - Reference: https://stackoverflow.com/questions/29029867/cross-compile-boost-1-57-0-on-ubuntu-for-arm

  ```bash
  $ ./bootstrap.sh 
  
  # Replace the line in project-config.jam:
  #     using gcc ; 
  # with
  #     using gcc : arm64 : aarch64-linux-gnu-g++ ;
  $ nano project-config.jam 
  
  $ ./bjam install toolset=gcc-arm64 \
  > --prefix=<lib output dir> \
  > --with-thread \
  > --with-system \
  > --with-filesystem \
  > -j`nproc` 
  ```

#### gflags

```bash
# Configuration
cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=<Destination> \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_SHARED_LIBS=ON

# Build & install
$ make -j`nproc` install
```

#### glog

```bash
# Configuration
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=<Destination> \
-DBUILD_TESTING=OFF \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_SHARED_LIBS=ON

# Build & install
$ make -j`nproc` install
```

#### leveldb

```bash
$ CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ make -j`nproc`
$ cp -R ./include/leveldb <lib output dir>/include/
$ cp -R ./out-shared/libleveldb* <lib output dir>/lib
$ cp -R ./out-static/lib*.a <lib output dir>/lib
```

#### LMDB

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

```bash
$ make -j`nproc` install
```

#### OpenBLAS

- Building with CMake causes incompatibility with libtorch; go the Makefile way

```bash
# Via Makefile
$ make -j$(nproc) \
CC=aarch64-linux-gnu-gcc HOSTCC=gcc \
CROSS=1 TARGET=ARMV8 PREFIX=<Destination> install 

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

#### snappy

```bash
$ cmake ..\
> -G"Unix Makefiles" \
> -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
> -DCMAKE_INSTALL_PREFIX=<output dir> \
> -DCMAKE_BUILD_TYPE=Release \
> -DBUILD_SHARED_LIBS=ON \
> -DSNAPPY_BUILD_TESTS=OFF
$ make -j`nproc` install
```

#### hdf5

- Configuration

```bash
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release \
-DBUILD_TESTING=OFF \
-DHDF5_BUILD_TOOLS=OFF \
-DHDF5_BUILD_EXAMPLES=OFF \
-DHDF5_ENABLE_Z_LIB_SUPPORT=OFF \
-DTEST_LFS_WORKS_RUN=1 \
-DH5_PRINTF_LL_TEST_RUN=1
```

- Copy H5Tinit.c & H5lib_settings.c into top of build directory & _shared_ directory

- Edit build.cmake
  - src\CMakeFiles\hdf5-shared.dir\build.make
  - src\CMakeFiles\hdf5-static.dir\build.make

- Build & install
```bash
$ make -j`nproc` install
```
