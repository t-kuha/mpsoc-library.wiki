## Environment

- ARM ComputeLibrary v19.08
- ARM NN SDK v18.11
- Boost: v1.64
- Toolchain: Vitis 2019.2

***

## Get SCons

```
$ wget http://prdownloads.sourceforge.net/scons/scons-3.1.1.tar.gz
$ cd scons-3.1.1/
$ sudo python setup.py install
```

***

## Build ARM Compute Library

- Use ARM NEON instruction

```shell-session
$ scons -j$(nproc) extra_cxx_flags="-fPIC" \
benchmark_tests=1 validation_tests=1 \
neon=1 opencl=0 arch=arm64-v8a debug=0 \
install_dir=_install
```

- Output will be in _build/\_install/lib/_
*** 

## Build ARM NN SDK

- Boost must be compiled before building NN SDK

- Prerequisite

  - boost
  
  ```shell-session
  $ ./bjam install toolset=gcc-arm64 --prefix=`pwd`/_install -j`nproc` \
  link=static cxxflags=-fPIC  \
  --with-filesystem --with-test --with-log --with-program_options --with-thread
  ```
  
  - flaltbuffers
  
  ```shell-session
  $ cmake .. -G"Unix Makefiles" \
  -DCMAKE_TOOLCHAIN_FILE=toolchain_mpsoc.make \
  -DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
  -DFLATBUFFERS_BUILD_SHAREDLIB=OFF -DFLATBUFFERS_BUILD_TESTS=OFF
  
  $ make -j`nproc` install
  ```

- NN SDK

```shell-session
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain_mpsoc.make \
-DCMAKE_INSTALL_PREFIX=_install \
-DCMAKE_BUILD_TYPE=Release \
-DARMCOMPUTENEON=ON -DARMCOMPUTECL=OFF \
-DBOOST_ROOT=< path to mpsoc-library >/arm/boost \
-DARMCOMPUTE_ROOT=< path to ARM ComputeLibrary source > \
-DARMCOMPUTE_BUILD_DIR=< path to mpsoc-library >/arm/computelibrary \
-DPROTOBUF_ROOT=< path to mpsoc-library >/dl-framework/caffe-dependency \
-DBUILD_CAFFE_PARSER=ON \
-DCAFFE_GENERATED_SOURCES=< path to caffe source >/.build_release/src \
-DBUILD_TF_LITE_PARSER=ON \
-DTF_LITE_SCHEMA_INCLUDE_PATH=< tensorflow source >tensorflow/contrib/lite/schema \
-DFLATBUFFERS_ROOT=< path to mpsoc-library >/arm/flatbuffers

$ make -j`nproc` install
```
