## Environment
  - Host: Ubuntu 18.04 (x64)
  - CMake: 3.13.3
  - Toolchain: Vitis 2019.2
  - libtorch: PyTorch 1.3.1
  - tochvision: 0.4.2

***

## libtorch

### Preparation

- Get source & checkout ver. 1.3.1

```shell-session
$ git clone --recursive https://github.com/pytorch/pytorch
$ cd pytorch/
$ git checkout v1.3.1
$ git submodule sync
$ git submodule update --init --recursive
```

### Build 

- First, build protoc for host

```shell-session
$ scripts/build_host_protoc.sh
```

- Then, sleef

```shell-session
$ cd third_party/sleef
$ mkdir build
$ cd build/

$ cmake .. -G"Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
$ cmake --build . --target install -- -j$(nproc)
```

- Build libtorch (along with caffe2)

```shell-session
# Get dependency files
$ git clone -b 2019.2 https://github.com/t-kuha/mpsoc-library.git 
$ export DEPEND_DIR=$(pwd)/mpsoc-library 

$ export CAFFE2_ROOT=$(dirname $(pwd))
$ /usr/local/bin/cmake ${CAFFE2_ROOT} -G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install -DCMAKE_BUILD_TYPE=Release \
-DCAFFE2_CUSTOM_PROTOC_EXECUTABLE=${CAFFE2_ROOT}/build_host_protoc/bin/protoc \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_PREFIX_PATH=${DEPEND_DIR}/dl-framework/caffe-dependency \
-DBUILDING_WITH_TORCH_LIBS=ON \
-DBUILD_BENCHMARK=ON -DBUILD_BINARY=ON \
-DBUILD_CAFFE2_MOBILE=ON -DBUILD_CAFFE2_OPS=ON \
-DBUILD_CUSTOM_PROTOBUF=ON -DBUILD_DFT=OFF \
-DBUILD_DOCS=OFF -DBUILD_EXAMPLES=ON \
-DBUILD_GMOCK=ON -DBUILD_GNUABI_LIBS=OFF \
-DBUILD_LIBM=ON -DBUILD_NAMEDTENSOR=OFF \
-DBUILD_ONNX_PYTHON=OFF -DBUILD_PYTHON=OFF \
-DBUILD_QUAD=OFF -DBUILD_SHARED_LIBS=ON \
-DBUILD_TEST=ON -DBUILD_TESTS=ON \
-DUSE_ASAN=OFF -DUSE_C10D_GLOO=OFF \
-DUSE_CUDA=OFF -DUSE_DISTRIBUTED=ON \
-DUSE_FBGEMM=ON -DUSE_FFMPEG=ON \
-DUSE_GFLAGS=ON -DUSE_GLOG=ON \
-DUSE_GLOO=OFF -DUSE_IBVERBS=OFF \
-DUSE_LEVELDB=ON -DUSE_LIBUV=OFF \
-DUSE_LITE_PROTO=OFF -DUSE_LMDB=ON \
-DUSE_METAL=OFF -DUSE_MKL=OFF \
-DUSE_MKLDNN=OFF -DUSE_MPI=OFF \
-DUSE_NATIVE_ARCH=OFF -DUSE_NNAPI=OFF \
-DUSE_NNPACK=ON -DUSE_NUMA=OFF \
-DUSE_NUMPY=ON -DUSE_OBSERVERS=OFF \
-DUSE_OPENCL=OFF -DUSE_OPENCV=ON \
-DUSE_OPENMP=ON -DUSE_PROF=OFF \
-DUSE_PYTORCH_QNNPACK=ON -DUSE_QNNPACK=ON \
-DUSE_RCCL=OFF -DUSE_REDIS=OFF \
-DUSE_ROCKSDB=ON -DUSE_ROCM=OFF \
-DUSE_SNPE=OFF -DUSE_STATIC_DISPATCH=OFF \
-DUSE_SYSTEM_EIGEN_INSTALL=OFF -DUSE_TBB=OFF \
-DUSE_TENSORRT=OFF -DUSE_ZMQ=ON -DUSE_ZSTD=OFF \
-DBLAS=OpenBLAS -DBUILD_ATEN_ONLY=OFF \
-C${DEPEND_DIR}/dl-framework/libtorch/TryRunResults.cmake \
-DPYTHON_EXECUTABLE=$(which python) \
-DNATIVE_BUILD_DIR=${CAFFE2_ROOT}/third_party/sleef/build \
-D_FFMPEG_AVCODEC_INCLUDE_DIRS=${DEPEND_DIR}/imaging/ffmpeg/include \
-D_FFMPEG_AVCODEC_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVFORMAT_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_AVUTIL_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_SWSCALE_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-D_FFMPEG_SWRESAMPLE_LIBRARY_DIRS=${DEPEND_DIR}/imaging/ffmpeg/lib \
-DSLEEF_SUPPORTED_EXTENSIONS="SVE" \
-DHAVE_GNU_POSIX_REGEX=FALSE \
-DHAVE_POSIX_REGEX=TRUE \
-DHAVE_STD_REGEX=TRUE \
-DCMAKE_CXX_FLAGS="-L${DEPEND_DIR}/dl-framework/caffe-dependency/lib \
-L${DEPEND_DIR}/imaging/ffmpeg/lib \
-llmdb -lleveldb -lsnappy -lopencv_core -lopencv_highgui -lopencv_imgcodecs \
-lopencv_imgproc -lopencv_video -lopencv_videoio -lavcodec -lavfilter \
-lavformat -lavutil -lswresample -lswscale -lzmq -lrocksdb"

$ /usr/local/bin/cmake --build . --target install -- -j$(nproc)
```

***

## torchvision

### Preparation

```shell-session
$ wget https://github.com/pytorch/vision/archive/v0.4.0.tar.gz
$ tar xf v0.4.0.tar.gz

$ cd vision-0.4.0/
$ mkdir _mpsoc
$ cd _mpsoc
```

### Build

```shell-session
$ /usr/local/bin/cmake .. -G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DTorch_DIR=${DEPEND_DIR}/dl-framework/libtorch/share/cmake/Torch \
-DCMAKE_PREFIX_PATH=${DEPEND_DIR}/dl-framework/caffe-dependency 

$ /usr/local/bin/cmake --build . --config Release --target install -- -j$(nproc)
```
