# Build

- Download & untar source code

  - https://github.com/tensorflow/tensorflow/archive/v1.15.0.tar.gz

- Edit _Makefile_ in _tensorflow/lite/tools/make_
  - INCLUDES: remove "-I$(OBJDIR)"
  - INCLUDES: remove "-I/usr/local/include"
  - LIBS: remove "-lz"
  - LDOPTS: remove "-L/usr/local/lib"

- Build

```shell-session
$ cd <root of source code>
$ ./tensorflow/lite/tools/make/download_dependencies.sh
$ make -f tensorflow/lite/tools/make/Makefile -j$(nproc) \
  TARGET_ARCH=aarch64 TARGET_TOOLCHAIN_PREFIX=aarch64-linux-gnu-
```

- Output is in _tensorflow/lite/tools/make/gen/linux_aarch64_

***

# Run example

- Download example models from [here](https://storage.googleapis.com/download.tensorflow.org/models/tflite/mobilenet_v1_224_android_quant_2017_11_08.zip)

```shell-session
# minimal
$ bin/minimal mobilenet_quant_v1_224.tflite
```

```
# benchmark
$ tensorflow/lite/tools/make/gen/linux_aarch64/bin/benchmark_model \
--graph=mobilenet_quant_v1_224.tflite

STARTING!
Min num runs: [50]
Min runs duration (seconds): [1]
Max runs duration (seconds): [150]
Inter-run delay (seconds): [-1]
Num threads: [1]
Benchmark name: []
Output prefix: []
Min warmup runs: [1]
Min warmup runs duration (seconds): [0.5]
Graph: [mobilenet_quant_v1_224.tflite]
Input layers: []
Input shapes: []
Use nnapi : [0]
Use legacy nnapi : [0]
Use gpu : [0]
Allow fp16 : [0]
Require full delegation : [0]
Enable op profiling: [0]
Max profiling buffer entries: [1024]
Loaded model mobilenet_quant_v1_224.tflite
resolved reporter
Initialized session in 16.361ms
Running benchmark for at least 1 iterations and at least 0.5 seconds but terminate if exceeding 150 seconds.
count=3 first=226559 curr=225111 min=224922 max=226559 avg=225531 std=731

Running benchmark for at least 50 iterations and at least 1 seconds but terminate if exceeding 150 seconds.
count=50 first=224877 curr=224904 min=224834 max=225139 avg=224932 std=69

Average inference timings in us: Warmup: 225531, Init: 16361, no stats: 224932
```

***

# Build _label\_image_

```shell-session
$ aarch64-linux-gnu-g++ \
-std=c++11 \
tensorflow/lite/examples/label_image/label_image.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/label_image.o

$ aarch64-linux-gnu-g++ \
-std=c++11 \
tensorflow/lite/examples/label_image/bitmap_helpers.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/bitmap_helpers.o

$ aarch64-linux-gnu-g++ \
-std=c++11 \
tensorflow/lite/tools/evaluation/utils.cc \
-I. \
-I./tensorflow \
-I./tensorflow/lite/tools/make/downloads \
-I./tensorflow/lite/tools/make/downloads/eigen \
-I./tensorflow/lite/tools/make/downloads/absl \
-I./tensorflow/lite/tools/make/downloads/gemmlowp \
-I./tensorflow/lite/tools/make/downloads/neon_2_sse \
-I./tensorflow/lite/tools/make/downloads/farmhash/src \
-I./tensorflow/lite/tools/make/downloads/flatbuffers/include \
-c -o tensorflow/lite/tools/make/gen/utils.o

$ aarch64-linux-gnu-g++ \
tensorflow/lite/tools/make/gen/label_image.o \
tensorflow/lite/tools/make/gen/bitmap_helpers.o \
tensorflow/lite/tools/make/gen/utils.o \
tensorflow/lite/tools/make/gen/linux_aarch64/lib/libtensorflow-lite.a \
-o tensorflow/lite/tools/make/gen/linux_aarch64/bin/label_image \
-ldl -lpthread -lrt
```

- Result:

```shell-session
$ label_image
Loaded model ./mobilenet_quant_v1_224.tflite
resolved reporter
invoked
average time: 64.669 ms
0.666667: 458 bow tie
0.290196: 653 military uniform
0.0117647: 835 suit
0.00784314: 611 jersey
0.00392157: 922 book jacket
```
