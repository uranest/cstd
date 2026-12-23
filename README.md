<p align="center">
  <img src="https://img.shields.io/badge/uranest-cstd-2F74E8" alt="uranest/cstd">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="0.0.1">
  <img src="https://img.shields.io/badge/os-linux%20%7C%20macos%20%7C%20windows-555" alt="os">
</p>

<h1 align="center">cstd</h1>

<p align="center">
  All C library <code>proto</code>s for <a href="https://github.com/uranest/ura">ura</a>.<br>
  ISO C, POSIX, Windows, and <code>libm</code> — one package, called as <code>cstd::name</code>.
</p>

---

## Use

```ura
use "@/cstd"

fn main() i32:
    cstd::dprintf(1, "hello from cstd\n")
    x f64 = cstd::sin(cstd::PI / 2.0)
    return 0
```

```
ura.lock
  dep cstd 0.0.1 https://github.com/uranest/cstd <commit>
```

```
ura install
ura main.ura
./main
```

## Layout

```
_.ura                 entry — mod cstd + uses
iso/
  base.ura            limits, float, locale, setjmp
  errno.ura           errno.h
  text/               ctype, string, wchar
  lib/                stdio, stdlib, math, time
unix/
  fs/                 unistd, fcntl, stat, dirent, mman
  sys/                wait, signal, pthread, dlfcn
  net/                socket, netdb
windows/
  crt.ura             CRT names when os == windows
  net/                Winsock
  load.ura            LoadLibrary
```

`iso/lib/math.ura` is `math.h`: `sin`, `sqrt`, `PI`, `E`, and the rest of `libm`.

## Rules

| Do | Don't |
|---|---|
| `cstd::malloc(...)` | bare `proto` in core / apps |
| `cstd::sin(...)` | a separate math package |
| match real C signedness (`size_t` → `u64`) | invent wrappers here |
| `@if os` for constants / structs that differ | copy the same proto three times |

Wrappers (files, sockets as ura types) belong in other packages — not here.

## Platforms

| API | linux | macos | windows |
|---|---|---|---|
| ISO C (stdio, string, math…) | yes | yes | yes |
| POSIX (fork, mmap, pthread…) | yes | yes | no — use `windows/` |
| Winsock / CRT `_open`… | — | — | yes |

## Used by

This library stays in [uranest](https://github.com/uranest). These apps use it:

- [Atelier](https://github.com/mohammedhrima/ura-booking) — Open studios, held sessions, and notes.
- [donut](https://github.com/mohammedhrima/ura-donut) — Spinning ASCII donut in the terminal.
- [chatroom](https://github.com/mohammedhrima/ura-chatroom) — TCP chat: one server, many clients.

## Ura

- Compiler: [uranest/ura](https://github.com/uranest/ura)
- Site: [uranest.github.io/website](https://uranest.github.io/website)
- Repos: [github.com/uranest](https://github.com/uranest)
