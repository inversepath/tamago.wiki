The Go distribution changes created for `GOOS=tamago`, and required by the [tamago package](https://github.com/usbarmory/tamago) are part of an [upstream proposal](https://github.com/golang/go/issues/73608) with accompanying [design document](https://go-review.googlesource.com/c/proposal/+/821260/12/design/73608-custom-goos.md).

The following Go distribution changes, against the current implementation, are introduced by the proposal:

| `GOOS=tamago`                    | `GOOS=custom`                          | Notes                                               |
|----------------------------------|----------------------------------------|-----------------------------------------------------|
| `GOOSPKG` points to module path  | `GOOSPKG` points to package path       | Example `GOOSPKG=github.com/usbarmory/tamago/goos`  |
| `runtime/goos`                   | `internal/runtime/goospkg`             | `GOOSPKG` only exposed through its package path     |
| `-ldflags "-T address"`          | `GOOSPKG` `TextAddr uintpr`            | Can be passed as `ldflags -T` or as `TextAddr` var  |
| `runtime/goos.RamStackOffset`    | removed                                | RAM layout handled within `GOOSPKG`                 |
| `runtime.CallOnG0`               | `internal/runtime/goospkg·SystemStack` | Can only be linked from Go assembly                 |

| `GOOS=tamago`      | `GOOS=custom`                    | Notes                                                            |
|--------------------|----------------------------------|------------------------------------------------------------------|
| `(*CPU).GetTime()` | `(*CPU).GetTime(monotonic bool)` | runtime overlay `Nanotime` now can track monotonic and wall time |
|                    | `shared_stack`                   | new build tag for system stack increase                          |
| `linkhwinit0`      | `linkinithw0`                    | name change                                                      |
   