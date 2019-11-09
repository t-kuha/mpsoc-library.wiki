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

- Get TensorFlow source

```shell-session
$ wget https://github.com/tensorflow/tensorflow/archive/v1.15.0.tar.gz
$ tar xf v1.15.0.tar.gz 
```

- Get prebuilt dependencies

```shell-session
$ git clone https://github.com/t-kuha/mpsoc-library.git
$ export MPSOC_LIB_DIR=$(pwd)/mpsoc-library```

- Prerequisite
  
  - flaltbuffers
  
  ```shell-session
  # Build for host
  $ cmake .. -G"Unix Makefiles" \
  -DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
  -DFLATBUFFERS_BUILD_SHAREDLIB=OFF -DFLATBUFFERS_BUILD_TESTS=OFF
  $ cmake --build . --config Release --target install -- -j$(nproc)
  ```

  ```shell-session
  # Build for target
  $ cmake .. -G"Unix Makefiles" \
  -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
  -DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_C_FLAGS="-fPIC" -DCMAKE_CXX_FLAGS="-fPIC" \
  -DFLATBUFFERS_BUILD_SHAREDLIB=OFF -DFLATBUFFERS_BUILD_TESTS=OFF
  
  $ cmake --build . --config Release --target install -- -j$(nproc)
  ```

- NN SDK

```shell-session
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install \
-DCMAKE_BUILD_TYPE=Release \
-DBOOST_ROOT=${MPSOC_LIB_DIR}/dl-framework/caffe-dependency/ \
-DARMCOMPUTENEON=ON \
-DARMCOMPUTE_ROOT=${MPSOC_LIB_DIR}/arm \
-DARMCOMPUTE_LIBRARIES="${MPSOC_LIB_DIR}/arm/lib/libarm_compute-static.a;${MPSOC_LIB_DIR}/arm/lib/libarm_compute_core-static.a" \
-DBUILD_ARMNN_QUANTIZER=ON \
-DBUILD_ARMNN_SERIALIZER=ON \
-DFLATBUFFERS_ROOT=${MPSOC_LIB_DIR}/arm \
-DFLATC=<Path to flatc for host> \
-DBUILD_CAFFE_PARSER=ON \
-DCAFFE_GENERATED_SOURCES=<Caffe directory>/.build_release/src \
-DPROTOBUF_ROOT=${MPSOC_LIB_DIR}/dl-framework/caffe-dependency/ \
-DBUILD_TF_LITE_PARSER=ON \
-DTF_LITE_SCHEMA_INCLUDE_PATH=../../tensorflow-1.15.0/tensorflow/lite/schema/

$ cmake --build . --config Release --target install -- -j$(nproc)
```
