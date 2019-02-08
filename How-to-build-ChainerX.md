- Get source from: [https://github.com/chainer/chainer/archive/v6.0.0b2.tar.gz](https://github.com/chainer/chainer/archive/v6.0.0b2.tar.gz)

```bash
$ tar xf v6.0.0b2.tar.gz
$ cd chainer-6.0.0b2/chainerx_cc

$ mkdir _build
$ cd _build
```

- Build:

```bash
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_CXX_FLAGS_RELEASE="-O3"

$ make -j`nproc` install
```