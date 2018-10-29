```bash
# Configuration
$ ./configure --cross-prefix=${CROSS_COMPILE} \
--arch=${ARCH} --target-os=linux --enable-shared --enable-pic \
--prefix=<Destination>

# Build & install
make -j`nproc` install
```