#### Version 1.12.0

- Download & untar source code

  - https://github.com/tensorflow/tensorflow/archive/v1.12.0.tar.gz


- Build
```bash
$ cd <root of source code>
$ ./tensorflow/contrib/lite/tools/make/download_dependencies.sh
$ make -f tensorflow/contrib/lite/tools/make/Makefile -j`nproc` \
  TARGET_ARCH=aarch64 TARGET_TOOLCHAIN_PREFIX=aarch64-linux-gnu-
```

- Output is in _tensorflow/contrib/lite/tools/make/gen/linux_aarch64_

***

#### Run example