- Get source from: [https://github.com/chainer/chainer/archive/v6.5.0.tar.gz](https://github.com/chainer/chainer/archive/v6.5.0.tar.gz)

```shell-session
$ tar xf v6.5.0.tar.gz
$ cd chainer-6.5.0/chainerx_cc

$ mkdir _mpsoc
$ cd _mpsoc/
```

- Build:

```shell-session
$ cmake .. -G"Unix Makefiles" \
-DCMAKE_TOOLCHAIN_FILE=toolchain.make \
-DCMAKE_INSTALL_PREFIX=_install -DCMAKE_BUILD_TYPE=Release \
-DCMAKE_CXX_FLAGS_RELEASE="-O3" \
-DTHREADS_PTHREAD_ARG=2

$ cmake --build . --config Release --target install -- -j$(nproc)
```
