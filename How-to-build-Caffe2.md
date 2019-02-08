- Environment
  - Host: Ubuntu 16.04 (x64)
  - CMake: 3.12.4
  - Caffe2: Pytorch 1.0.1
  - PetaLinux: 2018.3

***

- Clone source from github

```bash
# Clone PyTorch repo
$ git clone --recursive https://github.com/pytorch/pytorch.git
$ cd pytorch
$ git checkout v1.0.1
$ git submodule update
```

- Build protobuf compiler for host

```bash
$ scripts/build_host_protoc.sh
# or more explicitly...
$ scripts/build_host_protoc.sh --other-flags "-DCMAKE_BUILD_TYPE=Release -Dprotobuf_BUILD_SHARED_LIBS=OFF"

# Copy js_embed
$ cp ./build_host_protoc/build/js_embed ./build_host_protoc/bin/
```

- Build sleef for host

```bash
$ mkdir _sleef
$ cd _sleef
$ cmake ../third_party/sleef -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
$ make -j`nproc`
```

***

- Build caffe2

```bash
# Set path to directory containing js_embed
export PATH=`pwd`/build_host_protoc/bin:${PATH}

# Set path to OpenBLAS installation path
$ export OpenBLAS=< root pf mpsoc-library >/dl-framework/caffe-dependency/
$ export OpenBLAS_HOME=< root pf mpsoc-library >/dl-framework/caffe-dependency/include/openblas

# Create output directory
# This directory does not have to be in root of PyTorch source
$ mkdir _caffe2
$ cd _caffe2

# Configuration
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=../../toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_PREFIX_PATH=< root pf mpsoc-library >/dl-framework/caffe-dependency \
-DCMAKE_CROSSCOMPILING=1 \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=../build_host_protoc/bin/protoc \
-Dglog_DIR=< root pf mpsoc-library >/dl-framework/caffe-dependency \
-Dgflags_DIR=< root pf mpsoc-library >/dl-framework/caffe-dependency \
-DBLAS=OpenBLAS -DWITH_BLAS=open \
-DBUILD_PYTHON=OFF -DUSE_CUDA=OFF -DUSE_METAL=OFF -DUSE_MPI=OFF \
-DUSE_NCCL=OFF -DUSE_NUMA=OFF -DUSE_MOBILE_OPENGL=OFF \
-DSLEEF_SUPPORTED_EXTENSIONS="ADVSIMD;SVE" \
-DSLEEF_SUPPORTED_GNUABI_EXTENSIONS:STRING="ADVSIMD;SVE" \
-DNATIVE_BUILD_DIR=/home/pentaxmedical/data/kuriharat/zynq/work/pytorch/_sleef

# Build
$ make -j`nproc` install
```
