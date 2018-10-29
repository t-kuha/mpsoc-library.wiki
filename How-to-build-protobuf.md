
- First, build protoc for host...

```bash
$ mkdir _protoc_host
$ ./autogen
$ ./configure --prefix=<protobuf output for host>
$ make -j`nproc` install
```

- Then, build for target (64bit ARM CPU)...

```bash
$ ./configure ${CONFIGURE_FLAGS}\
> --prefix=<lib output dir> \
> --with-protoc=<protobuf output for host>/bin/protoc
$ make clean
$ make -j`nproc` install
```