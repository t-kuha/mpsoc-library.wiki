## Get source

- Get Caffe 1.0 source from [my github](https://github.com/t-kuha/caffe.git)

```shell-session
$ git clone https://github.com/t-kuha/caffe.git
$ git clone https://github.com/t-kuha/mpsoc-library.git
$ export MPSOC_LIB_DIR=$(pwd)/mpsoc-library
```

## Build

```shell-session
$ cd caffe
$ cp Makefile.mpsoc.config Makefile.config

$ PATH=${MPSOC_LIB_DIR}/dl-framework/protoc-host:${PATH} make -j$(nproc)
$ make distribute
```
