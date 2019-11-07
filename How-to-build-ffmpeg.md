- Get source from: [https://www.ffmpeg.org/download.html#releases](https://www.ffmpeg.org/download.html#releases)

```shell-session
$ tar xf ffmpeg-*.tar.xz
```

- Build

```shell-session
$ cd ffmpeg-4.2.1

# Configuration
$ ./configure --cross-prefix=aarch64-linux-gnu- \
--arch=aarch64 --target-os=linux --enable-shared --enable-pic \
--prefix=$(pwd)/_install

# Build & install
$ make -j$(nproc) install
```