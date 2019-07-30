## Environment
  - Host: Ubuntu 16.04 (x64)
  - CMake: 3.13.4
  - Caffe2: Pytorch 1.1.0
  - PetaLinux: 2018.3

***

## Preparation

- Get source & checkout ver. 1.1.0

```shell-session
$ git clone --recursive https://github.com/pytorch/pytorch
$ cd pytorch/
$ git checkout v1.1.0
$ git submodule sync
$ git submodule update --init --recursive
```

- Build protobuf compiler for host

```shell-session
$ mkdir _mpsoc
$ cd _mpsoc/
$ ../scripts/build_host_protoc.sh
```

***

## Build - without ATen

- Build Caffe2 - minimal

```shell-session
$ export CAFFE2_ROOT=$(dirname $(pwd))
$ /usr/local/bin/cmake ${CAFFE2_ROOT} \
-G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DCMAKE_BUILD_TYPE=Release \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=${CAFFE2_ROOT}/build_host_protoc/bin/protoc \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DBUILD_TEST=OFF \
-DBUILD_BINARY=ON \
-DBUILD_SHARED_LIBS=ON \
-DBUILD_PYTHON=OFF \
-DUSE_CUDA=OFF \
-DUSE_GFLAGS=OFF \
-DUSE_OPENCV=OFF \
-DUSE_LMDB=OFF \
-DUSE_LEVELDB=OFF \
-DUSE_MPI=OFF \
-DUSE_OPENMP=OFF \
-DBUILD_ATEN_MOBILE=1
$ /usr/local/bin/cmake --build . --target install -- -j$(nproc)
```

- Build Caffe2 - (almost) maximal

```shell-session
# Get dependency files
$ git clone -b 2018.3 https://github.com/t-kuha/mpsoc-library.git 
$ export DEPEND_DIR=$(pwd)/mpsoc-library 

$ export CAFFE2_ROOT=$(dirname $(pwd))
$ /usr/local/bin/cmake ${CAFFE2_ROOT} \
-G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DCMAKE_BUILD_TYPE=Release \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=${CAFFE2_ROOT}/build_host_protoc/bin/protoc \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DBUILD_TEST=ON \
-DBUILD_BINARY=ON \
-DBUILD_SHARED_LIBS=ON \
-DBUILD_PYTHON=OFF \
-DCMAKE_PREFIX_PATH=${DEPEND_DIR}/dl-framework/caffe-dependency \
-DCMAKE_CXX_FLAGS="-L${DEPEND_DIR}/dl-framework/caffe-dependency/lib -L${DEPEND_DIR}/imaging/ffmpeg/lib -llmdb -lleveldb -lsnappy -lopencv_core -lopencv_highgui -lopencv_imgcodecs -lopencv_imgproc -lopencv_video -lavcodec -lavfilter -lavformat -lavutil -lswresample -lswscale" \
-DUSE_FFMPEG=ON \
-D_FFMPEG_AVCODEC_INCLUDE_DIRS=${DEPEND_DIR}/imaging/ffmpeg/include \
-D_FFMPEG_AVCODEC_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVFORMAT_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVUTIL_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_SWSCALE_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-DUSE_GFLAGS=ON \
-DUSE_GLOG=ON \
-DUSE_OPENCV=ON \
-DUSE_LMDB=ON \
-DUSE_LEVELDB=ON \
-DUSE_CUDA=OFF \
-DUSE_MPI=OFF \
-DUSE_METAL=OFF \
-DUSE_NCCL=OFF \
-DUSE_NUMA=OFF \
-DUSE_OPENMP=OFF \
-DBUILD_ATEN_MOBILE=1 \
-DHAVE_STD_REGEX=True
$ /usr/local/bin/cmake --build . --target install -- -j$(nproc)
```

***

## [WIP] libtorch

```shell-session
$ export SRC_ROOT=$(dirname $(pwd))
$ /usr/local/bin/cmake \
${SRC_ROOT} -G"Unix Makefiles" \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DCMAKE_TOOLCHAIN_FILE=../../toolchain-mpsoc.make \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=${SRC_ROOT}/build_host_protoc/bin/protoc \
-DBUILDING_WITH_TORCH_LIBS=ON \
-DBUILD_BINARY=False \
-DBUILD_PYTHON=False \
-DBUILD_CAFFE2_OPS=True \
-DBUILD_SHARED_LIBS=ON \
-DBUILD_TORCH=ON \
-DUSE_CUDA=False \
-DUSE_DISTRIBUTED=True \
-DUSE_FBGEMM=True \
-DUSE_FFMPEG=False \
-DUSE_LEVELDB=False \
-DUSE_LMDB=False \
-DUSE_MKLDNN=True \
-DUSE_NCCL=False \
-DUSE_NNPACK=True \
-DUSE_NUMPY=True \
-DUSE_OPENCV=False \
-DUSE_QNNPACK=True \
-DUSE_ROCM=False \
-DBUILD_ATEN_MOBILE=1
```
