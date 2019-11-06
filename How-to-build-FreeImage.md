- Get source

```shell-session
$ wget http://downloads.sourceforge.net/freeimage/FreeImage3180.zip
$ unzip FreeImage3180.zip
```

- Build

```shell-session
$ cd FreeImage

# Build
$ CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ AR=aarch64-linux-gnu-ar \
make -j$(nproc)

# Install
$ sudo CC=aarch64-linux-gnu-gcc CXX=aarch64-linux-gnu-g++ AR=aarch64-linux-gnu-ar \
> DESTDIR=<Destination> make -j$(nproc) install
```