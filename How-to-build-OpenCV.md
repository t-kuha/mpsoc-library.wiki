- Get source from: [https://github.com/opencv/opencv/releases](https://github.com/opencv/opencv/releases)

- Build (Basic)

```bash
# Configuration
cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release -DBUILD_PERF_TESTS=OFF -DBUILD_TESTS=OFF \
-DBUILD_ZLIB=ON  -DZLIB_INCLUDE_DIR=<OpenCV source root>/3rdparty/zlib \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install

# Build & install
make -j$(nproc) install
```
