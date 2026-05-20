## Go standard library support

The `GOOS=tamago` target maintains full language and standard library support,
stdlib is tested using original distribution tests, status is tracked through a
[tamago-go GitHub workflow](https://github.com/usbarmory/tamago-go/blob/latest/.github/workflows/build.yml):

[![GitHub release](https://img.shields.io/github/v/release/usbarmory/tamago-go)](https://github.com/usbarmory/tamago-go/tree/latest) [![Build Status](https://github.com/usbarmory/tamago-go/workflows/Build%20Go%20compiler/badge.svg)](https://github.com/usbarmory/tamago-go/actions)

Distribution tests are executed under the default implementation for
[runtime/goos](https://github.com/usbarmory/tamago-go/tree/latest/src/runtime/goos)
which provides standard Linux system calls bridge for `GOOS=tamago` under Linux
on amd64/arm/arm64/riscv64 architectures.

The following test runs can be executed within a built
[TamaGo compiler](https://github.com/usbarmory/tamago-go)
on native Linux or under cross-compilation, with the relevant `GOARCH` override, as supported by

[qemu-user-static](https://www.qemu.org/docs/master/user/main.html)
via
[binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html).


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
> the `fakenet` tag is required for testing individual packages making network API calls,  

> [!WARNING]
> runtime flags (e.g. `-run`) are ignored due to lack of `os.Args` support
> under bare metal, for this reason `-test.short` is always assumed

## Go application limitations

Most applications and libraries are not limited under `GOOS=tamago`, the
following caveats apply:

* Asynchronous preemption for Goroutines is not supported, additionally
  [Ms](https://go.dev/src/runtime/HACKING#gs-ms-ps) are never dropped and
  M <= P is always enforced, in other words every CPU is assigned at most
  one persistent "OS thread".

  For this reason [scheduler starvation should be avoided](http://www.sarathlakshman.com/2016/06/15/pitfall-of-golang-scheduler).

  On single-core platforms, just like Go js/wasm, blocking functions which are
  not executed in a new goroutine, while no other goroutine is running, will
  cause a deadlock (similar to [this](https://github.com/golang/go/issues/34478)
  and [this](https://github.com/golang/go/issues/32764)). As long as you never
  sleep in your main function without anything else going on this is quite
  natural to avoid.

  On multi-core platforms (currently only [amd64](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#CPU.InitSMP))
  scheduler starvation might happen in the unlikely scenario every core is
  busy processing an unpreemptible loop, if such cases are a concern an interrupt service
  routine, handling a [timer](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#CPU.SetAlarm)
  can be used to serve as watchdog.

* Due to the intrinsic nature of a bare metal application: there is no OS,
  there are no users, there are no signals, there are no environment variables.
  These are intended to be seen as feature, rather than limitations.

* Applications which import packages that rely on unsupported system calls may
  not compile or work as expected (for instance terminal prompt packages will
  not be able to access `syscall.SYS_IOCTL`).

* Cgo is not supported.

* On `GOOS=arm` care must be taken with direct or indirect (e.g. dependencies) use of the
  atomic package due to the last of [these bugs](https://golang.org/pkg/sync/atomic/#pkg-note-BUG).
  This is a generic Go [issue](https://github.com/golang/go/issues/599) not
  specific to TamaGo but possible on the supported 32-bit target.
