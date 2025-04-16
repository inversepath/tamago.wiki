### Key concepts

* Go applications built with TamaGo run on bare metal, without any underlying
  OS. All required support is provided by the Go runtime and driver packages,
  also written in Go.

* When hardware initialization is provided (like in the
  [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul) package),
  the compiled binaries can be directly executed by the processor, without any
  need for a 3rd party bootloader. This completely eliminates any non-Go dependency.

* Due to its design TamaGo also allows [user space execution](https://github.com/usbarmory/tamago/wiki#userspace-targets).

### Go language and library support

The `GOOS=tamago` target maintains full language and standard library support,
see the following page for all compatibility notes:

* [Compatibility](https://github.com/usbarmory/tamago/wiki/Compatibility)

### Go distribution changes

* TamaGo modifications to the original Go distribution are
[minimal](https://github.com/golang/go/compare/go1.24.0..usbarmory:tamago1.24.0)
to ease maintainability and potential upstream acceptance.

* TamaGo support is implemented with a clean separation from other OSes, all
  modifications are conditional to compilation option `GOOS=tamago` and do not
  affect other architectures.

### Go runtime changes

* Board support packages (or [applications](https://github.com/usbarmory/tamago?tab=readme-ov-file#build-tags)) are required to define the following functions to support the runtime:

  * [cpuinit](https://github.com/usbarmory/tamago/blob/master/arm/init.s): pre-runtime CPU initialization
  * [runtime.hwinit](https://github.com/usbarmory/tamago/blob/master/board/nxp/mx6ullevk/mx6ullevk.go): early runtime hardware initialization
  * [runtime.printk](https://github.com/usbarmory/tamago/blob/master/board/nxp/mx6ullevk/console.go): standard output (e.g. serial console)
  * [runtime.initRNG](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul/rng.go) and [runtime.getRandomData](https://github.com/usbarmory/tamago/tree/master/internal/rng/rng.go): random number generation initialization and retrieval
  * [runtime.nanotime1](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/timer.go): system time in nanoseconds
  * [runtime.ramStart](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/mem.go), [runtime.ramSize](https://github.com/usbarmory/tamago/blob/master/board/usbarmory/mk2/mem.go) and [runtime.ramStackOffset](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/init.go): RAM layout

* Board support packages or applications can optionally define the following:

  * [runtime.Bloc](https://github.com/usbarmory/tamago/blob/master/user/linux/runtime.go): heap memory start address override
  * [runtime.Exit](https://github.com/usbarmory/tamago/blob/development/amd64/amd64.go): runtime termination
  * [runtime.Idle](https://github.com/usbarmory/tamago/blob/development/amd64/amd64.go): CPU idle time management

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
[RNGB](https://github.com/usbarmory/tamago/tree/master/soc/nxp/rngb/rngb.go) True Random Number Generator
or [amd64](https://github.com/usbarmory/tamago/tree/master/amd64) use of
[RDRAND](https://github.com/usbarmory/tamago/blob/master/amd64/rng.s).

* The [file system support](https://github.com/usbarmory/tamago-go/blob/latest/src/syscall/fs_tamago.go)
is identical to [NaCl](https://github.com/golang/go/blob/go1.13.8/src/syscall/fs_nacl.go) and
provides a volatile in-memory emulated disk, the [file descriptor support](https://github.com/usbarmory/tamago-go/blob/latest/src/syscall/fd_tamago.go)
is therefore also identical to [NaCl](https://github.com/golang/go/blob/go1.13.8/src/syscall/fd_nacl.go)
to support it.

* Network I/O through Go own net package requires the application to set an external
[Socket function](https://github.com/usbarmory/tamago-go/blob/latest/src/net/net_tamago.go),
see [imx-enet](https://github.com/usbarmory/imx-enet) or [virtio-net](https://github.com/usbarmory/virtio-net) for examples.

* The [testing environment](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago.go) for
[AMD64](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_amd64.s),
[ARM](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_arm.s) and
[RISCV64](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_riscv64.s)
architectures runs under Linux natively or using
[qemu-system-x86_64](https://www.qemu.org/docs/master/system/target-i386.html),
[qemu-system-arm](https://www.qemu.org/docs/master/system/target-arm.html) and
[qemu-system-riscv64](https://www.qemu.org/docs/master/system/target-riscv.html) via
[binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html) respectively.

### Default memory layout (AMD64)

```
  +----------------------------------+ 0x00000000 (zero page start)
  |                                  |
  |           INACCESSIBLE           |
  |                                  |
  +----------------------------------+ 0x00009000
  |                                  |
  |        PAGE TABLES (16 kB)       |
  |                                  |
  +----------------------------------+ 0x0000d000
  |                                  |
  |           INACCESSIBLE           |
  |                                  |
  +----------------------------------+ 0x00200000 (zero page end)
  |                                  |
  |             UNUSED               |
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
  |              HEAP                |
  |                                  |
  +----------------------------------+ runtime.g0.stack.lo (runtime.go.stack.hi - 0x10000)
  |                                  |
  |             STACK                |
  |                                  |
  +----------------------------------+ runtime.go.stack.hi (runtime.ramStart + runtime.ramSize - runtime.ramStackOffset)
  |                                  |
  |             UNUSED               |
  |                                  |
  +----------------------------------+ runtime.ramStart + runtime.ramSize
  |                                  |
  |             UNUSED               |
  |                                  |
  +----------------------------------+ 0xc0000000
  |                                  |
  |           UNCACHEABLE            |
  |                                  |
  +----------------------------------+ 0x17fffffff
```

### Default memory layout (ARM)

```
  +----------------------------------+ 0x00000000 (zero page start)
  |                                  |
  |           INACCESSIBLE           |
  |                                  |
  +----------------------------------+ 0x00001000 (zero page end)
  |                                  |
  |             UNUSED               |
  |                                  |
  +----------------------------------+ runtime.ramStart (default for runtime.vecTableStart)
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
  |              HEAP                |
  |                                  |
  +----------------------------------+ runtime.g0.stack.lo (runtime.go.stack.hi - 0x10000)
  |                                  |
  |             STACK                |
  |                                  |
  +----------------------------------+ runtime.go.stack.hi (runtime.ramStart + runtime.ramSize - runtime.ramStackOffset)
  |                                  |
  |             UNUSED               |
  |                                  |
  +----------------------------------+ runtime.ramStart + runtime.ramSize
  |                                  |
  |                                  |
  +----------------------------------+ 0xffffffff
```

### Direct memory access (DMA)

The [dma](https://pkg.go.dev/github.com/usbarmory/tamago/dma) provides
primitives for direct memory allocation.

Such DMA areas can be defined outside Go runtime, to prevent any GC operation
on it and allow its use for transfers with hardware peripherals.

```
  +----------------------------------+ mem.dmaStart
  |                                  |
  |           DMA BUFFERS            |
  |                                  |
  +----------------------------------+ mem.dmaStart + mem.dmaSize
```

As an example the [imx6ul](https://github.com/usbarmory/tamago/tree/master/soc/nxp/imx6ul)
package uses the 128KB On-Chip RAM (also known as iRAM) for
[DMA transfers](https://github.com/usbarmory/tamago/blob/master/dma/dma.go).

Board packages and applications are free [re-initialize DMA buffers](https://github.com/usbarmory/tamago/blob/master/soc/nxp/imx6ul/init.go)
if more, or alternate, space is required.

## Interrupts

The handling of [interrupts](https://en.wikipedia.org/wiki/Interrupt) is
achieved by `GOOS=tamago` specific `runtime.WakeG` which implements a pure Go
assembly procedure to wake a sleeping goroutine.

In combination with `runtime.GetG`, which obtains the current goroutine
pointer, this allows to park an arbitrary goroutine and asynchronously wake it
from an execution context outside the Go runtime, such as an interrupt service
routine (ISR) vector.

This enables the following pattern to implement ISRs:

```go
func ServiceInterrupts(isr func(id int)) {
	irqHandlerG, _ = runtime.GetG()

	// irqHandlerG gets registered to be woken up by runtime.WakeG with
	// architecture specific code, see tamago/{amd64|arm}/irq.{go|s}

	for {
		// re-enable interrupts after we get parked
		go irq_enable()

		// sleep indefinitely until woken up by runtime.WakeG
		time.Sleep(math.MaxInt64)

		// handle interrupts
		isr(id)
	}
}
```

To reduce power consumption when the CPU is idle, if the runtime detects that
the indefinite sleep is the only ongoing, or activity scheduled in the future,
the processor is halted until an interrupt is received.

To reduce power consumption when the CPU is idle, tamago
[amd64](https://github.com/usbarmory/tamago/blob/development/amd64/amd64.go)
and [arm](https://github.com/usbarmory/tamago/blob/development/arm/arm.go)
packages use the optional `runtime.Idle` function to halt the processor until
an interrupt is received when no runtime activity is scheduled in the future.

### Interrupts (AMD64)

On AMD/Intel 64-bit architecture interrupts are supported with the following helpers:

* Package [apic](https://pkg.go.dev/github.com/usbarmory/tamago/soc/intel/apic)
  provides a driver for Intel Local (LAPIC) and I/O (IOAPIC) Advanced Programmable Interrupt Controllers.

* Package [pci](https://pkg.go.dev/github.com/usbarmory/tamago/soc/intel/pci)
  provides support for [MSI-X](https://en.wikipedia.org/wiki/Message_Signaled_Interrupts).

* Function [ServiceInterrupts](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#ServiceInterrupts)
  allows registration of a goroutine as IRQ handler.

The following projects provide an example use of such helpers:

* VirtIO networking interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/virtio.go) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

### Interrupts (ARM)

On the ARM architecture interrupts are supported with the following helpers:

* Package [gic](https://pkg.go.dev/github.com/usbarmory/tamago/arm/gic),
  provides a driver for the ARM Generic Interrupt Controller.

* Function [ServiceInterrupts](https://pkg.go.dev/github.com/usbarmory/tamago/arm#ServiceInterrupts),
  allows registration of a goroutine as IRQ handler.

* Function [SetAlarm](https://pkg.go.dev/github.com/usbarmory/tamago/arm#CPU.SetAlarm),
  allows registration of a physical countdown timer to raise an interrupt at a specific time.

* Peripheral drivers functions to enable specific controller IRQs as needed,
  such as NXP [ENET](https://pkg.go.dev/github.com/usbarmory/tamago/soc/nxp/enet#ENET.EnableInterrupt) Ethernet driver.

The following projects provide an example use of such helpers:

* [Ethernet](https://github.com/usbarmory/tamago-example/blob/master/network/imx-enet.go) and
  [USB](https://github.com/usbarmory/tamago-example/blob/master/network/imx-usbnet.go) interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/imx.go) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

* TrustZone Watchdog [enabling](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/tz.go),
  and [servicing](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/handler.go)
  in [GoTEE-example](https://github.com/usbarmory/GoTEE-example).

* The [tamago-example](https://github.com/usbarmory/tamago-example/blob/development/network/imx.go)
  interrupt handler for ARM halts the processor at any given idle period.
