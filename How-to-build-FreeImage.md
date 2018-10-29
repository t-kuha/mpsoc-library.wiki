
```bash
# Build
$ CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ AR=aarch64-linux-gnu-ar make -j`nproc`

# Install
$ sudo CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ AR=aarch64-linux-gnu-ar \
DESTDIR=<Destination> make -j`nproc` install
```