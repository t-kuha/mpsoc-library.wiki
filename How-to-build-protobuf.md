***

#### OpenBLAS
```bash
$ make -j`nproc` HOSTCC=gcc CROSS=1 TARGET=ARMV8 PREFIX=<Destination> install 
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

#### protobuf

- First, build protoc for host...

```bash
$ mkdir _protoc_host
$ ./autogen
$ ./configure --prefix=<protobuf output for host>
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


#### hdf5

```bash
# Configuration


# Copy H5Tinit.c & H5lib_settings.c into "src"

# Build & install
$ make -j`nproc` install
```