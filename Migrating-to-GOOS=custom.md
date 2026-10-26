The Go distribution changes created for `GOOS=tamago`, and required by the [tamago package](https://github.com/usbarmory/tamago) are part of an [upstream proposal](https://github.com/golang/go/issues/73608) with accompanying [design document](https://go-review.googlesource.com/c/proposal/+/821260/12/design/73608-custom-goos.md).

The following Go distribution changes, against the current implementation, are introduced by the proposal:

| `GOOS=tamago`                    | `GOOS=custom`                            |
|----------------------------------|------------------------------------------|
| `GOOSPKG` points to module path  | `GOOSPKG` points to package path         |
| `runtime/goos`                   | `internal/runtime/goospkg`               |
| `-ldflags "-T address"`          | `GOOSPKG` `TextAddr uintpr` (or ldflags) |
| `runtime/goos.RamStart`          | removed                                  |
| `runtime/goos.RamSize`           | removed                                  |
| `runtime/goos.RamStackOffset`    | removed                                  |
| `runtime.MemRegion`              | removed                                  |
| `runtime.TextRegion`             | removed                                  |
| `runtime.CallOnG0`               | `internal/runtime/goospkg·SystemStack`   |
| `os/signal.Relay`                | `internal/runtime/goospkg.Relay`         |

The following tamago library changes, against the current implementation, are implemented to follow the proposal:

| `GOOS=tamago`                 | `GOOS=custom`                    |
|-------------------------------|----------------------------------|
| `(*CPU).GetTime`              | `(*CPU).GetTime(monotonic bool)` |
| `linkhwinit0`                 | `linkinithw0`                    |
| `runtime/goos.RamStart`       | `$GOOSPKG/mem.RamStart`          |
| `runtime/goos.RamSize`        | `$GOOSPKG/mem.RamSize`           |
| `runtime/goos.RamStackOffset` | `$GOOSPKG/mem.RamStackOffset`    |
| `runtime.CPU`                 | `(*CPU).Name`                    |
| 