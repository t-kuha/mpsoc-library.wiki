## Build environment

- OS: Ubuntu 16.04
- Python: Python 3.7.1 (miniconda)

***

## Prepare

- Install ninja
  - ninja version must be >= v1.5

```shell-session
$ wget https://github.com/ninja-build/ninja/releases/download/v1.9.0/ninja-linux.zip
$ unzip ninja-linux.zip 
$ sudo cp -R ninja /usr/local/bin/ 
```

- Build meson
  - Using ver. 0.50 causes an error related cross-compilation

```shell-session
$ wget https://github.com/mesonbuild/meson/archive/0.50.1.tar.gz
$ tar xf 0.49.2.tar.gz 
$ cd meson-0.49.2/
$ python3 setup.py install
```

- Build libfuse

```shell-session
$ wget https://github.com/libfuse/libfuse/archive/fuse-3.5.0.tar.gz
$ tar xf fuse-3.5.0.tar.gz
$ cd libfuse-fuse-3.5.0/
$ mkdir build; cd build
$ meson .. --cross-file ../../meson-arm64.txt 
$ ninja
```
