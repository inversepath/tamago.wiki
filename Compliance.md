# Go standard library support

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
