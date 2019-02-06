- Get source from: [https://www.ffmpeg.org/download.html#releases](https://www.ffmpeg.org/download.html#releases)

```bash
$ tar xf ffmpeg-*.tar.xz
```

- Build

```bash
$ cd ffmpeg-4.0.3

# Configuration
$ ./configure --cross-prefix=aarch64-linux-gnu- \
--arch=${ARCH} --target-os=linux --enable-shared --enable-pic \
--prefix=<Destination>

# Build & install
make -j`nproc` install
```