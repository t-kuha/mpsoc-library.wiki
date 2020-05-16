## Environment

- Larq compute engine: v.0.9.5
- TensorFlow: v2.2.0
- Vitis: 2019.2

## Get source

```shell-session
$ wget https://github.com/larq/compute-engine/archive/v0.3.0.tar.gz
$ wget https://github.com/tensorflow/tensorflow/archive/v2.2.0.tar.gz

$ tar xf v0.3.0.tar.gz
$ tar xf ../v2.2.0.tar.gz -C compute-engine-0.3.0/third_party/tensorflow/ --strip-components=1
```

## Edit source

- Edit __larq_compute_engine/tflite/build_make/build_lce.sh__ 

  - Before

  ```sh
  make -j ${NUM_HYPERTHREADS} TARGET=aarch64 -C "${ROOT_DIR}" -f ${LCE_MAKEFILE}
  ```

  - After

  ```sh
  make -j ${NUM_HYPERTHREADS} TARGET=linux TARGET_ARCH=aarch64 TARGET_TOOLCHAIN_PREFIX=aarch64-linux-gnu- -C "${ROOT_DIR}" -f ${LCE_MAKEFILE}
  ```
## Build

```shell-session
$ larq_compute_engine/tflite/build_make/build_lce.sh --aarch64
```

- Output files will be in __third_party/tensorflow/tensorflow/lite/tools/make/gen/linux_aarch64__
