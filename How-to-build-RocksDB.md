- RockDB: v.6.4.6

```shell-session
# Get source
$ wget https://github.com/facebook/rocksdb/archive/v6.4.6.tar.gz

$ tar xf v6.4.6.tar.gz 
$ cd rocksdb-6.4.6/
$ mkdir _mpsoc
$ cd _mpsoc/

# Configure
$ cmake .. -G"Ninja" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=$(pwd)/_install \
-DWITH_TESTS=OFF \
-DWITH_TOOLS=OFF \
-DWITH_GFLAGS=OFF \
-DPORTABLE=ON

# Build & install
$ cmake --build . --config Release --target install -- -j$(nproc)
```