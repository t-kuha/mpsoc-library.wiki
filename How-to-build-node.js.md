## Environment

- Node.js: v10.16.3

## Build

```shell-session
# Configure
$ CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ CC_host=gcc CXX_host=g++ \
./configure --prefix=$(pwd)/_install --cross-compiling --dest-os=linux --dest-cpu=arm64

# Build & install
$ CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ CC_host=gcc CXX_host=g++ \
make -j$(nproc) install
```
