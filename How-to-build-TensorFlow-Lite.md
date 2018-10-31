#### Version 1.12.0

- Download & untar source code

  - https://github.com/tensorflow/tensorflow/archive/v1.12.0-rc2.tar.gz


- Build
```bash
$ ./tensorflow/contrib/lite/tools/make/download_dependencies.sh


$ make -f tensorflow/contrib/lite/tools/make/Makefile TARGET_ARCH=armv8
```

- Output is in _tensorflow/contrib/lite/tools/make/gen/linux_armv8_

***

#### Run example