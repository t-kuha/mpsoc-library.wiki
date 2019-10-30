## Environment
  - Host: Ubuntu 16.04 (x64)
  - CMake: 3.13.3
  - Pytorch 1.4.0
  - PetaLinux: 2018.3

***

## Preparation

- Get source & checkout ver. 1.4.0

```shell-session
$ git clone --recursive https://github.com/pytorch/pytorch
$ cd pytorch/
$ git checkout v1.4.0
$ git submodule sync
$ git submodule update --init --recursive
```

- Build sleef for host

```shell-session
$ cd third_party/sleef
$ mkdir build && cd build
$ /usr/local/bin/cmake .. -G"Unix Makefiles"
$ /usr/local/bin/cmake --build . --target install -- -j$(nproc)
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
$ cmake ${CAFFE2_ROOT} \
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
$ cmake ${CAFFE2_ROOT} \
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

## libtorch

- Build sleef

```shell-session
$ cd third_party/sleef
$ mkdir build
$ cd build/

$ cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
$ /usr/local/bin/cmake --build . -- -j$(nproc)
```

- Build libtorch (along with caffe2)

```shell-session
# Get dependency files
$ git clone -b 2018.3 https://github.com/t-kuha/mpsoc-library.git 
$ export DEPEND_DIR=$(pwd)/mpsoc-library 

# In order for CMake to detect OpenBLAS
$ export OpenBLAS_HOME=${DEPEND_DIR}/dl-framework/caffe-dependency/include/openblas
$ export OpenBLAS=${DEPEND_DIR}/dl-framework/caffe-dependency

$ export CAFFE2_ROOT=$(dirname $(pwd))
$ cmake ${CAFFE2_ROOT} \
-G"Ninja" \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DCMAKE_BUILD_TYPE=Release \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=${CAFFE2_ROOT}/build_host_protoc/bin/protoc \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_PREFIX_PATH=${DEPEND_DIR}/dl-framework/caffe-dependency \
-DCMAKE_CXX_FLAGS="-L${DEPEND_DIR}/dl-framework/caffe-dependency/lib -L${DEPEND_DIR}/imaging/ffmpeg/lib -llmdb -lleveldb -lsnappy -lopencv_core -lopencv_highgui -lopencv_imgcodecs -lopencv_imgproc -lopencv_video -lopencv_videoio -lavcodec -lavfilter -lavformat -lavutil -lswresample -lswscale" \
-DBUILDING_WITH_TORCH_LIBS=ON \
-DBUILD_TORCH=ON \
-DBUILD_TEST=ON \
-DBUILD_BINARY=ON \
-DBUILD_SHARED_LIBS=ON \
-DBUILD_PYTHON=OFF \
-DUSE_CUDA=OFF \
-DUSE_FFMPEG=ON \
-DUSE_GFLAGS=ON \
-DUSE_GLOG=ON \
-DUSE_OPENCV=ON \
-DUSE_LMDB=ON \
-DUSE_LEVELDB=ON \
-DUSE_MPI=OFF \
-DUSE_NCCL=OFF \
-DUSE_NUMA=OFF \
-DUSE_OPENMP=OFF \
-DUSE_MKLDNN=OFF \
-DBUILD_ATEN_ONLY=OFF \
-D_FFMPEG_AVCODEC_INCLUDE_DIRS=${DEPEND_DIR}/imaging/ffmpeg/include \
-D_FFMPEG_AVCODEC_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVFORMAT_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVUTIL_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_SWSCALE_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-C ~/TryRunResults.cmake \
-DPYTHON_EXECUTABLE=$(which python) \
-DNATIVE_BUILD_DIR=${CAFFE2_ROOT}/third_party/sleef/build

$ /usr/local/bin/cmake --build . --target install -- -j$(nproc)
```
