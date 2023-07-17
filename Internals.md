### Key concepts

* Go applications built with TamaGo run on bare metal, without any underlying
  OS. All required support is provided by the Go runtime and driver packages,
  also written in Go.

* When hardware initialization is provided (like in the
  [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul) package),
  the compiled binaries can be directly executed by the processor, without any
  need for a 3rd party bootloader. This completely eliminates any non-Go dependency.

  Alternatively compiled ELF images can be executed directly by a bootloader
  such as U-Boot, responsible for the initial hardware configuration.

### Go distribution changes

* TamaGo modifications to the original Go distribution are
[minimal](https://github.com/golang/go/compare/go1.20...usbarmory:tamago1.20)
to ease maintainability and potential upstream acceptance.

* TamaGo support is implemented with a clean separation from other OSes, all
  modifications are conditional to compilation option `GOOS=tamago` and do not
  affect other architectures.

### Go runtime changes

* The core support is implemented in [os_tamago_arm.go](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/os_tamago_arm.go),
the supporting board drivers need to define the following functions to support the runtime:

  * [hwinit](https://github.com/usbarmory/tamago/blob/master/board/nxp/mx6ullevk/mx6ullevk.go) for preliminary hardware initialization
  * [printk](https://github.com/usbarmory/tamago/blob/master/board/nxp/mx6ullevk/console.go) to provide standard output (typically on a serial console)
  * [initRNG](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul/rng.go) and [getRandomData](https://github.com/usbarmory/tamago/tree/master/internal/rng/rng.go) to initialize and provide random number generation
  * [nanotime1](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/timer.go)
  * [ramStart](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/mem.go), [ramSize](https://github.com/usbarmory/tamago/blob/master/board/usbarmory/mk2/mem.go) and [ramStackOffset](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/init.go) to provide RAM layout

* The [memory allocation](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/mem_tamago.go)
is identical to [plan9](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/mem_plan9.go)
with the exception of the [brk](https://9p.io/magic/man2html/2/brk) call which is not required.

* There is no support for threads, just like for Go js/wasm support, and
[locking](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/lock_tamago.go) is identical
to [js/wasm](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/lock_js.go).

* The only supported, and required, syscall is [write](https://github.com/usbarmory/tamago-go/blob/latest/src/syscall/zsyscall_tamago_arm.go) which allows only stdout and stderr file descriptors.

* The [crypto/rand](https://github.com/usbarmory/tamago-go/blob/latest/src/crypto/rand/rand_tamago.go)
support is delegated to the supporting SoC driver, for example with the
[imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul) packages support for the
[RNGB](https://github.com/usbarmory/tamago/tree/master/soc/nxp/rngb/rngb.go) True Random Number Generator.

* The [file system support](https://github.com/usbarmory/tamago-go/blob/latest/src/syscall/fs_tamago.go)
is identical to [NaCl](https://github.com/golang/go/blob/go1.13.8/src/syscall/fs_nacl.go) and
provides a volatile in-memory emulated disk, the [file descriptor support](https://github.com/usbarmory/tamago-go/blob/latest/src/syscall/fd_tamago.go)
is therefore also identical to [NaCl](https://github.com/golang/go/blob/go1.13.8/src/syscall/fd_nacl.go)
to support it.

* Network I/O through Go own net package requires the application to set an external
[Socket function](https://github.com/usbarmory/tamago-go/blob/tamago1.20.6/src/net/net_tamago.go),
see [imx-enet](https://github.com/usbarmory/imx-enet) or [imx-usbnet](https://github.com/usbarmory/imx-usbnet)) for examples.

### Go application limitations

* Nearly every standard library package can be imported, with
[very few exceptions](https://github.com/usbarmory/tamago/wiki/Import-report)
(in case required stubs and/or `+build tamago` tags are missing in certain
packages please open a GitHub issue for us to fix).

* Applications which import packages that rely on unsupported system calls will
not compile (for instance terminal prompt packages will not be able to access
`syscall.SYS_IOCTL`).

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

* Importing libraries that require cgo triggers external linking, which is not
  supported. Internal linking is forced with `GO_EXTLINK_ENABLED=0`, however this
  entails that external functions (e.g. `malloc()`) will be referenced but not
  found. Therefore compiling C code with cgo is possible, however the C code
  must be self standing and without calls to external functions or system calls.

* Care must be taken with direct or indirect (e.g. dependencies) use of the
  atomic package due to the last of [these bugs](https://golang.org/pkg/sync/atomic/#pkg-note-BUG).
  This is a generic Go [issue](https://github.com/golang/go/issues/599) not
  specific to TamaGo, but possible due to TamaGo main targets being 32-bit ones.

### Memory layout

```
  +----------------------------------+ 0000 0000
  |                                  |
  |                                  |
  |                                  |
  |                                  |
  |                                  |
  +----------------------------------+ runtime.ramStart
  |                                  |
  |  EXCEPTION VECTOR TABLE (16 kB)  |
  |                                  |
  +----------------------------------+ runtime.ramStart + 0x4000 (16 kB)
  |                                  |
  |        L1 PAGE TABLE (16 kB)     |
  |                                  |
  +----------------------------------+ runtime.ramStart + 0x8000 (32 kB)
  |                                  |
  |       EXCEPTION STACK (16 kB)    |
  |                                  |
  +----------------------------------+ runtime.ramStart + 0xC000 (48 kB)
  |                                  |
  |       L2 PAGE TABLE (16 kB)      |
  |                                  |
  +----------------------------------+ runtime.ramStart + 0x10000 (64 kB)
  |                                  |
  | .text                            |
  |                                  |
  | .noptrdata                       |
  |                Go application    |
  | .data                            |
  |                                  |
  | .bss                             |
  |                                  |
  | .noptrbss                        |
  |                                  |
  +----------------------------------+
  |                                  |
  |                                  |
  |                                  |
  |                                  |
  |              HEAP                |
  |                                  |
  |                                  |
  |                                  |
  |                                  |
  +----------------------------------+ runtime.g0.stack.lo (runtime.go.stack.hi - 0x10000)
  |                                  |
  |                                  |
  |           STACK (64 kB)          |
  |                                  |
  |                                  |
  +----------------------------------+ runtime.go.stack.hi (runtime.ramStart + runtime.ramSize - runtime.ramStackOffset)
  |                                  |
  |             UNUSED               |
  |                                  |
  +----------------------------------+ runtime.ramStart + runtime.ramSize
  |                                  |
  |                                  |
  +----------------------------------+ FFFF FFFF
```

Additionally the [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul)
package uses the 128KB On-Chip RAM (also known as iRAM) for
[DMA transfers](https://github.com/usbarmory/tamago/blob/master/dma/dma.go).

The Go runtime is not direcly aware of this memory area, to prevent any GC
operation on it and allow its use for DMA transfers with hardware peripherals.

```
  +----------------------------------+ mem.dmaStart
  |                                  |
  |           DMA BUFFERS            |
  |                                  |
  +----------------------------------+ mem.dmaStart + mem.dmaSize
```

Board packages and applications are free to
[override](https://github.com/usbarmory/tamago/blob/master/board/usbarmory/mk2/mem.go)
`ramStart` and `ramSize` as well as
[re-initialize](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/init.go#L76)
DMA buffers if more space is required.

### Interrupts (ARM)

On the ARM architecture interrupts are supported with the following helpers:

* Package [gic](https://pkg.go.dev/github.com/usbarmory/tamago/arm/gic),
  which provides a driver for the ARM Generic Interrupt Controller.

* Function [RegisterInterruptHandler](https://pkg.go.dev/github.com/usbarmory/tamago/arm#RegisterInterruptHandler),
  which allows registration of a gorouting as IRQ handler.

* Function [WaitInterrupt](https://pkg.go.dev/github.com/usbarmory/tamago/arm#WaitInterrupt),
  which parks the registered goroutine until an IRQ exception is received.

* Peripheral drivers functions to enable specific controller IRQs as needed,
  such as NXP [ENET](https://pkg.go.dev/github.com/usbarmory/tamago/soc/nxp/enet#ENET.EnableInterrupt) Ethernet driver.

The following projects provide an example use of such helpers:

* [Ethernet](https://github.com/usbarmory/tamago-example/blob/master/network/imx-enet.go#L83-L87) and
  [USB](https://github.com/usbarmory/tamago-example/blob/master/network/imx-usbnet.go#L77-L82) interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/irq.go#L23) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

* TrustZone Watchdog [enabling](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/tz.go#L146-L155),
  and [servicing](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/handler.go#L64-L77)
  in [GoTEE-example](https://github.com/usbarmory/GoTEE-example).
