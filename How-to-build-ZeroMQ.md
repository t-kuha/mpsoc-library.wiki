- ZeroMQ: v4.3.2

```shell-session
# Download source
$ wget https://github.com/zeromq/libzmq/archive/v4.3.2.tar.gz

$ tar xf v4.3.2.tar.gz
$ cd libzmq-4.3.2/
$ mkdir _mpsoc
$ cd _mpsoc

# Build & install
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_INSTALL_PREFIX=_install -DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DBUILD_STATIC=OFF -DBUILD_TESTS=OFF -DWITH_DOCS=OFF -DWITH_PERF_TOOL=OFF

$ cmake --build . --config Release --target install -- -j$(nproc)
```
