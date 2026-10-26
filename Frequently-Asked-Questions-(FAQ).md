## What is TamaGo?

TamaGo is a framework that enables compilation and execution of unencumbered Go
applications on bare metal processors (AMD64, ARM, ARM64, RISCV64).

The project spawns from the desire of reducing the attack surface of embedded
systems firmware by removing any runtime dependency on C code and Operating
Systems.

## Why?

A lot of our custom [USB armory](https://github.com/usbarmory/usbarmory/wiki)
projects entail developing Go applications executed under minimal
[Buildroot](https://github.com/usbarmory/usbarmory/tree/master/software/buildroot)
environments, typically we are asked to develop cryptocurrency wallets, HSMs,
cryptographic provisioning dongles, secure storage, etc.

The USB armory and Go are perfect for such applications, but somewhat the
burden of carrying over a full Linux kernel and runtime, albeit minimal, feels
excessive and requires a fair deal of maintenance.

We love Go and we love for unencumbered Go applications to be executed without
any C code supporting its execution, to decrease the overall attack surface,
improve security and aid maintainability of the code.

For this reason TamaGo was born.

## Why the name TamaGo?

In Japanese tamago (卵) means "egg", given that we are surrounding Go just with
the bare metal the name seemed appropriate. When running under QEMU emulation I
guess you can call it TamaGotchi ＼(＾O＾)／.

## How do I perform I/O from my TamaGo application?

The [imx6 USB driver](https://github.com/usbarmory/tamago/tree/master/soc/nxp/usb) supports enumeration and bulk endpoints, example use cases are [Mass Storage](https://github.com/usbarmory/armory-ums), [Ethernet](https://github.com/usbarmory/go-net) with full [TCP/IP stack integration](https://github.com/usbarmory/tamago-example/blob/master/network), [CCID](https://github.com/usbarmory/GoKey/tree/master/internal/ccid), [U2F](https://github.com/usbarmory/GoKey/tree/master/internal/u2f), [Serial](https://github.com/usbarmory/imx-usbserial).

The [generic network driver](https://github.com/usbarmory/go-net) supports
networking over a [generic interface](https://pkg.go.dev/github.com/usbarmory/go-net#NetworkDevice),
implemented by the
[i.MX Ethernet driver](https://pkg.go.dev/github.com/usbarmory/tamago/soc/nxp/enet),
[i.MX Ethernet over USB driver](https://pkg.go.dev/github.com/usbarmory/go-net/imx-usb),
[UEFI Simple Network driver](https://pkg.go.dev/github.com/usbarmory/go-boot/uefi#SimpleNetwork)
and [VirtIO network driver](https://github.com/usbarmory/go-net/tree/main/virtio).

The [imx6 UART driver](https://github.com/usbarmory/tamago/tree/master/soc/nxp/uart/uart.go) supports serial communication,
allowing on the [USB armory Mk II](https://github.com/usbarmory/tamago/tree/master/board/usbarmory) console or Bluetooth communication.

## What are the current limitations for compiled applications?

Most applications and libraries are not limited under `GOOS=tamago` and can be
compiled/developed as expected, see
[Compatibility](https://github.com/usbarmory/tamago/wiki/Compatibility)
for a few caveats.

## Can I run `go test` when using `GOOS=tamago`?

Yes, however the `fakenet` might be needed, see [Compatibility](https://github.com/usbarmory/tamago/wiki/Compatibility).

## Are interrupts supported?

Yes, there is support for interrupts on
[amd64](https://github.com/usbarmory/tamago/wiki/Internals#interrupts-amd64),
[arm](https://github.com/usbarmory/tamago/wiki/Internals#interrupts-arm) and
[arm64](https://github.com/usbarmory/tamago/wiki/Internals#interrupts-arm64)
architectures, see [Interrupts](https://github.com/usbarmory/tamago/wiki/Internals#interrupts).

## What is the performance compared to Go running under a conventional OS?

As expected, performance is identical if not superior on equivalent Go code and
CPU resources.

## So what can I do with it?

On the [USB armory Mk II](https://github.com/usbarmory/usbarmory/wiki) TamaGo
is currently capable of perform cryptographic operations leveraging, other than
Go own libraries, on the NXP DCP/CAAM hardware cryptographic accelerators.

On AMD/Intel processors TamaGo can run bare metal Go code under a
[KVM](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine), 
such as [QEMU microvm](https://www.qemu.org/docs/master/system/i386/microvm.html),
or under [UEFI](https://en.wikipedia.org/wiki/UEFI) to act as boot manager.

Finally, the TamaGo modifications also find applications in
[user space](https://github.com/usbarmory/tamago/wiki#userspace-targets).

The following projects provide some examples:

  * [go-boot](https://github.com/usbarmory/go-boot) - UEFI boot manager
  * [GoKey](https://github.com/usbarmory/GoKey) - OpenPGP/U2F/age smartcard
  * [GoTEE](https://github.com/usbarmory/GoTEE) - Trusted Execution Environment w/ TrustZone
  * [ArmoredWitness](https://github.com/transparency-dev/armored-witness) - cross-ecosystem witness network
  * [armory-drive](https://github.com/usbarmory/armory-drive) - USB encrypted drive
  * [armory-ums](https://github.com/usbarmory/armory-ums) - USB mass storage interfacing
  * [armory-boot](https://github.com/usbarmory/armory-boot) - secure primary boot loader

## Can I deploy TamaGo unikernels in the cloud?

Yes! See relevant documentation for Google Compute Engine deployments in
[tamago-example](https://github.com/usbarmory/tamago-example/tree/master/tools#google-compute-engine) (plain VM),
[tamago-sev-example](https://github.com/usbarmory/tamago-sev-example) (confidential VM with AMD SEV-SNP)
and
[go-boot](https://github.com/usbarmory/go-boot/?tab=readme-ov-file#cloud-deployments).

## How does TamaGo differ from past/current similar efforts?

### TinyGo

The wonderful [TinyGo](https://tinygo.org) project targets microcontrollers
with a [new LLVM based Go compiler](https://tinygo.org/faq/what-is-tinygo/)
that minimizes the footprint of the resulting programs, to make them suitable
for constrained MCU environments.

This entails that, inevitably, memory allocation, datatypes, and other Go
specific behaviors are implemented in a
[different way](https://tinygo.org/compiler-internals/differences-from-go/)
and that the resulting [language support differs from standard Go](https://tinygo.org/lang-support/).

TamaGo modifications are minimal against the original Go compiler, runtime and
the target application (only one import required), with a clean separation from
other architectures.

The focus on more powerful hardware (SoC vs microcontrollers), with an
extensive re-use of the original Go runtime and packages, entails that
[complete standard library support](https://github.com/usbarmory/tamago/wiki/Compatibility).

### Embedded Go

The [Embedded Go](https://github.com/embeddedgo) project is a quite new effort,
with a very similar approach to TamaGo but which targets the ARMv7-M/Thumb2
architecture by adding new compiler support for it within the Go runtime.

Similarly to TamaGo it adds a specific `GOOS=noos` support but targeting
microcontrollers, it re-uses less existing Go runtime components than TamaGo.

The need to add a new `GOARCH`, in addition to the new `GOOS` and its threading
re-implementation, makes it a somewhat more invasive (but with reasons!) patch
than TamaGo other than currently targeting a different class of hardware.

### eggos

The [eggos](https://github.com/icexin/eggos) project targeted x86 platforms,
re-using the vanilla compiler by wrapping `GOOS=linux` required syscalls back
to Go.

### Biscuit

The [Biscuit research OS](https://github.com/mit-pdos/biscuit) is a research
project that provides a full OS kernel written in Go, therefore meant to run
non-Go software underneath.

The project definitely inspired TamaGo as it proven the possibility of adapting
the Go runtime, on amd64 hardware, for bare metal execution.

However Biscuit scope is far larger than TamaGo, which remains a focused effort
to purely run a monolithic Go application on the bare metal, requiring a less
invasive approach.

Unlike Biscuit, which hijacks the `GOOS=linux` support, TamaGo places strong
emphasis on code re-use from existing architectures already included within the
standard Go runtime while cleanly separating them with its own `GOOS=tamago`.

Additionally TamaGo does not require any C intermediate bootloader or 3rd party
initial bootloader (such as U-Boot), both needed by Biscuit, as the compiled
application can be natively executed.

See [Internals](https://github.com/usbarmory/tamago/wiki/Internals) for more
information.

### G.E.R.T.

The [G.E.R.T.](https://github.com/ycoroneos/G.E.R.T) project is a Biscuit based
modification which aims to achieve a similar goal to TamaGo.

The Go runtime modifications applied by G.E.R.T. are however fairly extensive
for the required task, Biscuit concepts are adapted to the ARM architecture
with a rather extensive overhaul of the runtime.

Unlike G.E.R.T, which hijacks the `GOOS=linux` support like Biscuit does,
TamaGo places strong emphasis on code re-use from existing architectures
already included within the standard Go runtime while cleanly separating them
with its own `GOOS=tamago`.

Additionally TamaGo does not require any C intermediate bootloader or 3rd party
initial bootloader (such as U-Boot), both needed by G.E.R.T., as the compiled
application can be natively executed.

G.E.R.T. greatly inspired TamaGo in proving the feasibility of an ARM port of
Biscuit, however TamaGo provides a much simpler implementation with minimal
modifications to the Go runtime.

See [Internals](https://github.com/usbarmory/tamago/wiki/Internals) for more
information.

## Why Go and not Rust?

Well why not both? :)

The TamaGo project spawns from the desire of being able to use Go
excellent cryptographic primitives on embedded systems, without carrying the
burden of a full blown OS.

The TinyGo FAQ has an excellent
[response to this question](https://tinygo.org/faq/why-go-instead-of-rust/).

## Are there plans to get TamaGo merged upstream?

For now TamaGo patches against the standard Go distribution remain maintained
as an out-of-tree port, with our commitment to consistently keep them up to
date.

While past proposals for official inclusion have been rejected
([#37503](https://github.com/golang/go/issues/37503),
[#46802](https://github.com/golang/go/issues/46802)) a current one is up for
consideration ([#73608](https://github.com/golang/go/issues/73608)).

The current proposal introduces several changes for migrating from
`GOOS=tamago`
[to `GOOS=custom`](https://github.com/usbarmory/tamago/wiki/Migrating-to-GOOS=custom).

## How can I debug applications?

On real hardware [GDB and JTAG are available](https://github.com/usbarmory/tamago/tree/master/board/usbarmory#executing-and-debugging).

On emulated hardware, such as QEMU, [GDB can also be used](https://github.com/usbarmory/tamago/tree/master/board/usbarmory#qemu).

Additionally networked applications can use Go [pprof](https://golang.org/pkg/net/http/pprof/) as usual.

## Can I cross compile the TamaGo compiler for it to save time?

We prepare [binary releases](https://github.com/usbarmory/tamago-go/releases/latest) for this purpose, if you want to cross compile your own here's how to do it:

```sh
git clone https://github.com/usbarmory/tamago-go && \
cd tamago-go && git pull && git checkout latest && cd src && \
GOARCH=arm GOROOT_FINAL=/usr/local/tamago GOARM=7 ./make.bash && \
cd .. && mv bin/linux_arm/* bin/ && rmdir bin/linux_arm && \
rm -rf pkg/linux_amd64* && rm -rf pkg/tool/linux_amd64 && \
tar -c --transform 's+^./+/usr/local/tamago-go/+' --owner=0 --group=0 -f ../tamago-go$V.linux-armv7l.tar.gz -v -z --exclude .git .
```

## How can I help?

Start developing drivers and send pull requests!

### Can you provide commercial support for custom firmware, drivers, development?

Of course!

Please email us at usbarmory@inversepath.com and/or take a look at [Reversec Foundry](https://reversec.com/foundry).
