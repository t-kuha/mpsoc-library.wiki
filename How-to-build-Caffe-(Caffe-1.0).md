#### Get source
- Get Caffe 1.0 source from [Caffe's github](https://github.com/BVLC/caffe/archive/1.0.tar.gz)


#### Edit Makefile.config

- Before
  ```text
  # CPU_ONLY := 1
  
  # OPENCV_VERSION := 3
  
  # CUSTOM_CXX := g++
  
  BLAS := atlas
  
  INCLUDE_DIRS := $(PYTHON_INCLUDE) /usr/local/include
  LIBRARY_DIRS := $(PYTHON_LIB) /usr/local/lib /usr/lib
  ```

- After
  ```text
  CPU_ONLY := 1
  
  OPENCV_VERSION := 3
  
  CUSTOM_CXX := aarch64-linux-gnu-g++
  
  BLAS := open
  
  INCLUDE_DIRS := <Path to zynq-library repo>/dl-framework/caffe-dependency/include <Path to zynq-library repo>/imaging/opencv/include
  LIBRARY_DIRS := <Path to zynq-library repo>/dl-framework/caffe-dependency/lib <Path to zynq-library repo>/imaging/opencv/lib
  ```

#### Build
- Be sure to source Petalinux's setting.sh

  ```bash
  $ PATH=<Path to protoc for host>/bin:${PATH} make -j`nproc`
  $ make distribute
  ```
