# cstd

One package with the C library symbols Ura may call. Other libs depend on this.

```
  @/core  @/posix  @/sqlite …
       │
       ▼
  ┌──────────────────┐
  │     @/cstd       │
  │  printf  malloc  │
  │  socket  pthread │
  └──────────────────┘
       │
       ▼
     libc / libm
```

## Install

```
ura install cstd
```

## Call C

```ura
use "@/cstd"

fn main() i32:
    cstd::dprintf(1, "hi from C\n")
    return 0
```

## Layout

Mirrors C headers, one file each:

```
cstd/
  stdio.ura    stdlib.ura   string.ura
  unistd.ura   socket.ura   pthread.ura
  …
```

OS-only pieces sit behind `@if os == "linux"` / `"macos"` / `"windows"`.

## Notes

- Protos keep the **bare C link name** (`printf`, not a renamed wrapper).
- Prefer `@/core` `io::` for normal printing; use `cstd::` when you need the raw C API.
- Prefer `@/posix` for higher-level files / sockets when you can.

## See also

- [uranest/core](https://github.com/uranest/core)
- [uranest/posix](https://github.com/uranest/posix)
