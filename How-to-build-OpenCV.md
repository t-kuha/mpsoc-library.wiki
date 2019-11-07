- Get source from: [https://github.com/opencv/opencv/releases](https://github.com/opencv/opencv/releases)

- Build (Basic)

```shell-session
# Untar source
$ tar xf 4.1.2.tar.gz 

$ cd opencv-4.1.2/
$ mkdir _mpsoc
$ cd _mpsoc/

# Configuration
$ cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release -DBUILD_PERF_TESTS=OFF -DBUILD_TESTS=OFF \
-DBUILD_ZLIB=ON -DZLIB_INCLUDE_DIR=../3rdparty/zlib \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install

# Build & install
$ cmake --build . --config Release --target install -- -j$(nproc)
# or...
$ make -j$(nproc) install
```
