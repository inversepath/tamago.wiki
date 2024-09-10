## Go standard library support

All Go standard library packages are supported and tested using original Go
distribution tests.

The [testing environment](https://github.com/usbarmory/tamago-go/blob/tamago1.23.0/src/testing/testing_tamago.go)
runs under Linux, either under native ARM or using
[qemu-system-arm](https://www.qemu.org/docs/master/system/target-arm.html) via
[binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html)
, bridging required external functions with Linux system calls.

> :note: `GOARCH=riscv64` support is also planned for the test environment

The following test runs can be executed within a built [TamaGo
compiler](https://github.com/usbarmory/tamago-go).

```
# standard distribution tests
GO_BUILDER_NAME="tamago" GOOS=tamago GOARCH=arm bin/go tool dist test

##### Testing packages.
ok      archive/tar     1.391s
ok      archive/zip     0.828s
ok      bufio   0.710s
ok      bytes   2.290s
ok      cmp     0.097s
ok      compress/bzip2  0.272s
ok      compress/flate  5.010s
ok      compress/gzip   99.112s
ok      compress/lzw    0.139s
ok      compress/zlib   0.195s
ok      container/heap  0.113s
ok      container/list  0.094s
ok      container/ring  0.092s
ok      context 0.182s
ok      crypto  0.104s
ok      crypto/aes      0.161s
ok      crypto/cipher   0.125s
ok      crypto/des      0.118s
ok      crypto/dsa      0.115s
ok      crypto/ecdh     4.022s
ok      crypto/ecdsa    2.456s
ok      crypto/ed25519  3.207s
ok      crypto/elliptic 0.490s
ok      crypto/hmac     0.171s
...
ALL TESTS PASSED

# individual package(s)
GOOS=tamago GOARCH=arm bin/go test -tags fakenet runtime net crypto/tls
ok      runtime 9.766s
ok      net     1.229s
ok      crypto/tls      11.312s
```

> :warning: runtime flags (e.g. `-run`) are ignored due to lack of `os.Args` support

## Go application limitations

The overwhelming majority of applications and libraries are not limited under
`GOOS=tamago`, limitations are common with single-threaded Go platforms:

* There is no thread support and GOMAXPROCS is fixed to 1, this also means that
  Go >= 1.14 asynchronous preemption for Goroutines is not supported (just like
  js/wasm). Therefore [avoid starving the scheduler](http://www.sarathlakshman.com/2016/06/15/pitfall-of-golang-scheduler).

* Just like Go js/wasm blocking functions which are not executed in a new
  goroutine, while no other goroutine is running, will cause a deadlock
  (similar to [this](https://github.com/golang/go/issues/34478) and
  [this](https://github.com/golang/go/issues/32764)). As long as you never
  sleep in your main function without anything else going on this is quite
  natural to avoid.

* Due to the intrinsic nature of a bare metal application: there is no OS,
  there are no users, there are no signals, there are no environment variables.
  This can be seen as a feature, rather than a limitation.

* Applications which import packages that rely on unsupported system calls may
  not compile or work as expected (for instance terminal prompt packages will
  not be able to access `syscall.SYS_IOCTL`).

* Importing libraries that require cgo triggers external linking, which is not
  supported. Internal linking is forced with `GO_EXTLINK_ENABLED=0`, however this
  entails that external functions (e.g. `malloc()`) will be referenced but not
  found. Therefore compiling C code with cgo is possible, however the C code
  must be self standing and without calls to external functions or system calls.

* Care must be taken with direct or indirect (e.g. dependencies) use of the
  atomic package due to the last of [these bugs](https://golang.org/pkg/sync/atomic/#pkg-note-BUG).
  This is a generic Go [issue](https://github.com/golang/go/issues/599) not
  specific to TamaGo, but possible due to TamaGo main targets being 32-bit ones.
