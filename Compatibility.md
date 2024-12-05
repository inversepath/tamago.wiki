## Go standard library support

The `GOOS=tamago` target maintains full language and standard library support,
stdlib is tested using original distribution tests, status is tracked through a
[tamago-go GitHub workflow](https://github.com/usbarmory/tamago-go/blob/latest/.github/workflows/build.yml):

[![GitHub release](https://img.shields.io/github/v/release/usbarmory/tamago-go)](https://github.com/usbarmory/tamago-go/tree/latest) [![Build Status](https://github.com/usbarmory/tamago-go/workflows/Build%20Go%20compiler/badge.svg)](https://github.com/usbarmory/tamago-go/actions)

Distribution tests are executed by mocking the required runtime support,
implemented with bare metal drivers under `GOOS=tamago,` with a bridge to
standard Linux system calls.

The [testing environment](https://github.com/usbarmory/tamago-go/blob/tamago1.23.4/src/testing/testing_tamago.go) for
[AMD64](https://github.com/usbarmory/tamago-go/blob/tamago1.23.4/src/testing/testing_tamago_amd64.s),
[ARM](https://github.com/usbarmory/tamago-go/blob/tamago1.23.4/src/testing/testing_tamago_arm.s) and
[RISCV64](https://github.com/usbarmory/tamago-go/blob/tamago1.23.4/src/testing/testing_tamago_riscv64.s)
architectures runs under Linux natively or using
[qemu-system-x86_64](https://www.qemu.org/docs/master/system/target-i386.html),
[qemu-system-arm](https://www.qemu.org/docs/master/system/target-arm.html) and
[qemu-system-riscv64](https://www.qemu.org/docs/master/system/target-riscv.html) via
[binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html) respectively.

The following test runs can be executed within a built [TamaGo
compiler](https://github.com/usbarmory/tamago-go) on a natively supported architecture or cross-compiling with the relevant `GOARCH` override.

Standard distribution tests:

```
GO_BUILDER_NAME=tamago GOOS=tamago bin/go tool dist test

##### Testing packages.
ok      archive/tar     0.098s
ok      archive/zip     0.054s
ok      bufio   0.033s
...
ok      crypto/x509     0.226s

ALL TESTS PASSED
```

Individual package(s):

```
GOOS=tamago bin/go test -tags fakenet runtime net crypto/tls
ok      runtime 2.504s
ok      net     0.862s
ok      crypto/tls      0.218s
```

> [!NOTE]
> the `fakenet` tag is required for testing individual packages making network API calls

> [!WARNING]
> runtime flags (e.g. `-run`) are ignored due to lack of `os.Args` support
> under bare metal, for this reason `-test.short` is always assumed

## Go application limitations

Most applications and libraries are not limited under `GOOS=tamago`, caveats
are common with existing single-threaded Go behavior:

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
