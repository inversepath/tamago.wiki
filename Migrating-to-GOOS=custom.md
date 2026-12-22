The Go distribution changes created for `GOOS=tamago`, and required by the [tamago package](https://github.com/usbarmory/tamago), are part of an [upstream proposal](https://github.com/golang/go/issues/73608) and described in its [design document](https://go-review.googlesource.com/c/proposal/+/821260/12/design/73608-custom-goos.md).

> [!IMPORTANT]
> These changes, except the `GOOS` target rename, will be part of future major releases of [tamago-go](https://github.com/usbarmory/tamago-go) and [tamago](https://github.com/usbarmory/tamago) regardless of upstream adoption.

The following Go distribution changes, against the current implementation, are introduced by the proposal:

| `GOOS=tamago`                    | `GOOS=custom`                            |
|----------------------------------|------------------------------------------|
| `GOOSPKG` points to module path  | `GOOSPKG` points to package path         |
| `runtime/goos`                   | `internal/runtime/goospkg`               |
| `-ldflags "-T address"`          | `GOOSPKG` `TextAddr uintpr` (or ldflags) |
| `runtime/goos.Hwinit0`           | `internal/runtime/goospkg.InitHW0`       |
| `runtime/goos.Hwinit1`           | `internal/runtime/goospkg.InitHW1`       |
| `runtime/goos.RamStart`          | removed                                  |
| `runtime/goos.RamSize`           | removed                                  |
| `runtime/goos.RamStackOffset`    | removed                                  |
| `runtime.MemRegion`              | removed                                  |
| `runtime.TextRegion`             | removed                                  |
| `runtime.CallOnG0`               | `internal/runtime/goospkg·SystemStack`   |
| `runtime.Printk`                 | `internal/runtime/goospkg.WriteConsole`  |
| `os/signal.Relay`                | `internal/runtime/goospkg.Relay`         |

The following tamago library changes, against the current implementation, are implemented to follow the proposal:

| `GOOS=tamago`                 | `GOOS=custom`                    |
|-------------------------------|----------------------------------|
| `linkhwinit0` (build tag)     | `linkinithw0` (build tag)        |
| `linkhwinit1` (build tag)     | `linkinithw1` (build tag)        |
| `runtime/goos.RamStart`       | `mem.RamStart`                   |
| `runtime/goos.RamSize`        | `mem.RamSize`                    |
| `runtime/goos.RamStackOffset` | `mem.RamStackOffset`             |
| `runtime.MemRegion`           | `mem.Region`                     |
| `runtime.TextRegion`          | `mem.Text`                       |
| `(*CPU).GetTime`              | `(*CPU).GetTime(monotonic bool)` |
| `runtime.CPU`                 | `(*CPU).Name`                    |

All such changes, except the `GOOS` renaming which will still be tracked as `tamago` until upstream acceptance, are implemented in the following repositories:
  * https://github.com/abarisani/tamago-go/tree/tamago1.27.5-73608
  * https://github.com/abarisani/tamago/tree/proposal
  * https://github.com/abarisani/tamago-example/tree/proposal