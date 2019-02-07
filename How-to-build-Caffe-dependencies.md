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
```bash
# Via Makefile
$ make -j`nproc` HOSTCC=gcc CROSS=1 TARGET=ARMV8 PREFIX=<Destination> install 

# or with CMake...
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release -DNOFORTRAN=1 -DBUILD_SHARED_LIBS=1 \
-DCMAKE_INSTALL_PREFIX=`pwd`/_install
```

#### protobuf

- First, build protoc for host...

```bash
$ mkdir _protoc_host
$ ./autogen.sh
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

#### snappy

```bash
$ cmake ..\
> -G"Unix Makefiles" \
> -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
> -DCMAKE_INSTALL_PREFIX=<output dir> \
> -DBUILD_SHARED_LIBS=ON \
> -DSNAPPY_BUILD_TESTS=OFF
$ make -j`nproc` install
```

#### hdf5

- Configuration
```bash
./configure --prefix=`pwd`/_mpsoc --host=arm-none-linux \
--enable-shared \
hdf5_cv_system_scope_threads=yes \
hdf5_cv_ldouble_to_long_special=no \
hdf5_cv_long_to_ldouble_special=no \
hdf5_cv_ldouble_to_llong_accurate=yes \
hdf5_cv_llong_to_ldouble_correct=yes
```

- Copy H5Tinit.c & H5lib_settings.c into "src"

- Edit Makefile

```Makefile
# Number format detection
# The LD_LIBRARY_PATH setting is a kludge.
# Things should have been all set during H5detect making.
# Remove the generated .c file if errors occur unless HDF5_Make_Ignore
# is set to ignore the error.
H5Tinit.c: H5detect$(EXEEXT)
	LD_LIBRARY_PATH="$$LD_LIBRARY_PATH`echo $(LDFLAGS) |                  \
		sed -e 's/-L/:/g' -e 's/ //g'`" 
	# $(RUNSERIAL) ./H5detect$(EXEEXT) > $@  || 
	#     (test $$HDF5_Make_Ignore && echo "*** Error ignored") || 
	#     ($(RM) $@ ; exit 1)

# Build configuration header file generation
# The LD_LIBRARY_PATH setting is a kludge.
# Things should have been all set during H5make_libsettings making.
# Remove the generated .c file if errors occur unless HDF5_Make_Ignore
# is set to ignore the error.
H5lib_settings.c: H5make_libsettings$(EXEEXT) libhdf5.settings
	LD_LIBRARY_PATH="$$LD_LIBRARY_PATH`echo $(LDFLAGS) |                  \
		sed -e 's/-L/:/g' -e 's/ //g'`" 
	# $(RUNSERIAL) ./H5make_libsettings$(EXEEXT) > $@  || 
	#     (test $$HDF5_Make_Ignore && echo "*** Error ignored") || 
	#     ($(RM) $@ ; exit 1)
```

- Build & install
```bash
$ make -j`nproc` install
```