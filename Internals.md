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
see [Compatibility](https://github.com/usbarmory/tamago/wiki/Compatibility).

### Go runtime API for `GOOS=tamago`

[![Go Reference](https://pkg.go.dev/badge/github.com/usbarmory/tamago/doc/doc.svg)](https://pkg.go.dev/github.com/usbarmory/tamago/doc)

Board support packages or applications are required to define specific
functions to support the runtime, additional functions/variables can be
optionally set for more fine grained control over the runtime context.

The API is described in package
[tamago/doc](https://pkg.go.dev/github.com/usbarmory/tamago/doc).

### Go distribution changes

* TamaGo modifications to the original Go distribution are
[minimal](https://github.com/golang/go/compare/go1.25.0..usbarmory:tamago1.25.0)
to ease maintainability and potential upstream acceptance.

TamaGo support is implemented with a clean separation from other OSes, all
modifications are conditional to compilation option `GOOS=tamago` and do not
affect other architectures.

### Go runtime changes

In addition to the runtime API, the following changes are highlighted:

* The [memory allocation](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/mem_tamago.go)
is identical to [plan9](https://github.com/usbarmory/tamago-go/blob/latest/src/runtime/mem_plan9.go)
with the exception of the [brk](https://9p.io/magic/man2html/2/brk) call which is not required.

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
[ARM](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_arm.s),
[ARM64](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_arm64.s) and
[RISCV64](https://github.com/usbarmory/tamago-go/blob/latest/src/testing/testing_tamago_riscv64.s)
architectures runs under Linux natively or using
[qemu-user-static](https://www.qemu.org/docs/master/user/main.html)
via
[binfmt_misc](https://docs.kernel.org/admin-guide/binfmt-misc.html).

### Default memory layout (AMD64)

```
  +----------------------------------+ 0x00000000 (zero page start)
  |                                  |
  |           INACCESSIBLE           |
  |                                  |
  +----------------------------------+ 0x00001000 (zero page end)
  |                                  |
  |     REAL/PROTECTED MODE STACK    |
  |                                  |
  +----------------------------------+ 0x00009000
  |                                  |
  |        PAGE TABLES (16 kB)       |
  |                                  |
  +----------------------------------+ 0x0000d000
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
  +----------------------------------+ 0x100000000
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
  +----------------------------------+ runtime.ramStart + 0xc000 (48 kB)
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
  +----------------------------------+ 0x100000000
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
		isr(irq_number())
	}
}
```

To reduce power consumption when the CPU is idle, tamago
[amd64](https://github.com/usbarmory/tamago/blob/master/amd64/amd64.go)
and [arm](https://github.com/usbarmory/tamago/blob/master/arm/arm.go)
packages use the optional `runtime.Idle` function to halt the processor, until
an interrupt is received, when no runtime activity is scheduled in the future.

More aggressive power management patterns can take advantage of countdown timers:

```go
runtime.Idle = func(pollUntil int64) {
	if pollUntil == 0 {
		return
	}

	cpu.SetAlarm(pollUntil)
	cpu.WaitInterrupt()
	cpu.SetAlarm(0)
}
```

### Interrupts (AMD64)

On AMD/Intel 64-bit architecture interrupts are supported with the following helpers:

* Packages [lapic](https://pkg.go.dev/github.com/usbarmory/tamago/amd64/lapic) and
  [ioapic](https://pkg.go.dev/github.com/usbarmory/tamago/soc/intel/ioapic)
  provides a driver for Intel Local (LAPIC) and I/O (IOAPIC) Advanced Programmable Interrupt Controllers.

* Package [pci](https://pkg.go.dev/github.com/usbarmory/tamago/soc/intel/pci)
  provides support for [MSI-X](https://en.wikipedia.org/wiki/Message_Signaled_Interrupts).

* Function [ServiceInterrupts](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#ServiceInterrupts)
  allows registration of a goroutine as IRQ handler.

* Function [SetAlarm](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#CPU.SetAlarm),
  allows registration of a physical countdown timer to raise an interrupt at a specific time.

* Function [WaitInterrupt](https://pkg.go.dev/github.com/usbarmory/tamago/amd64#CPU.WaitInterrupt)
  allows explicit wait for an interrupt event.

The following projects provide an example use of such helpers:

* VirtIO networking interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/virtio.go) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

### Interrupts (ARM)

On the ARM architecture interrupts are supported with the following helpers:

* Package [gic](https://pkg.go.dev/github.com/usbarmory/tamago/arm/gic),
  provides a driver for the ARM Generic Interrupt Controller (GICv2).

* Function [ServiceInterrupts](https://pkg.go.dev/github.com/usbarmory/tamago/arm#ServiceInterrupts),
  allows registration of a goroutine as IRQ handler.

* Function [SetAlarm](https://pkg.go.dev/github.com/usbarmory/tamago/arm#CPU.SetAlarm),
  allows registration of a physical countdown timer to raise an interrupt at a specific time.

* Function [WaitInterrupt](https://pkg.go.dev/github.com/usbarmory/tamago/arm#CPU.WaitInterrupt)
  allows explicit wait for an interrupt event.

* Peripheral drivers functions to enable specific controller IRQs as needed,
  such as NXP [ENET](https://pkg.go.dev/github.com/usbarmory/tamago/soc/nxp/enet#ENET.EnableInterrupt) Ethernet driver.

The following projects provide an example use of such helpers:

* [Ethernet](https://github.com/usbarmory/tamago-example/blob/master/network/imx-enet.go) and
  [USB](https://github.com/usbarmory/tamago-example/blob/master/network/imx-usbnet.go) interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/imx6.go) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

* TrustZone Watchdog [enabling](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/tz.go),
  and [servicing](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/handler.go)
  in [GoTEE-example](https://github.com/usbarmory/GoTEE-example).

* The [tamago-example](https://github.com/usbarmory/tamago-example/blob/master/network/imx6.go)
  interrupt handler for ARM halts the processor at any given idle period.

### Interrupts (ARM64)

On the ARM64 architecture interrupts are supported with the following helpers:

* Package [gic](https://pkg.go.dev/github.com/usbarmory/tamago/arm64/gic),
  provides a driver for the ARM Generic Interrupt Controller (GICv3).

* Function [ServiceInterrupts](https://pkg.go.dev/github.com/usbarmory/tamago/arm64#ServiceInterrupts),
  allows registration of a goroutine as IRQ handler.

* Function [WaitInterrupt](https://pkg.go.dev/github.com/usbarmory/tamago/arm64#CPU.WaitInterrupt)
  allows explicit wait for an interrupt event.

* Peripheral drivers functions to enable specific controller IRQs as needed,
  such as NXP [ENET](https://pkg.go.dev/github.com/usbarmory/tamago/soc/nxp/enet#ENET.EnableInterrupt) Ethernet driver.

The following projects provide an example use of such helpers:

* [Ethernet](https://github.com/usbarmory/tamago-example/blob/master/network/imx-enet.go) interrupt
  [handling](https://github.com/usbarmory/tamago-example/blob/master/network/imx8.go) in
  [tamago-example](https://github.com/usbarmory/tamago-example).

* TrustZone Watchdog [enabling](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/tz.go),
  and [servicing](https://github.com/usbarmory/GoTEE-example/blob/master/trusted_os_usbarmory/internal/handler.go)
  in [GoTEE-example](https://github.com/usbarmory/GoTEE-example).

* The [tamago-example](https://github.com/usbarmory/tamago-example/blob/master/network/imx8.go)
  interrupt handler for ARM halts the processor at any given idle period.
