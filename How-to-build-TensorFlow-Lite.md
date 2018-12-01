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

- Download example models from [here](https://storage.googleapis.com/download.tensorflow.org/models/tflite/mobilenet_v1_224_android_quant_2017_11_08.zip)

```bash
# minimal
$ bin/minimal mobilenet_quant_v1_224.tflite

# benchmark
$ bin/benchmark_model --graph=mobilenet_quant_v1_224.tflite
```
