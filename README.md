<p align="center">
  <img src="https://img.shields.io/badge/uranest-cstd-2F74E8" alt="uranest/cstd">
  <img src="https://img.shields.io/badge/version-0.0.1-2F74E8" alt="0.0.1">
  <img src="https://img.shields.io/badge/os-linux%20%7C%20macos%20%7C%20windows-555" alt="os">
</p>

<h1 align="center">cstd</h1>

<p align="center">
  All C library <code>proto</code>s for <a href="https://github.com/uranest/ura">ura</a>.<br>
  ISO C, POSIX, and Windows — one package, called as <code>cstd::name</code>.
</p>

---

## Use

```ura
use "@/cstd"

fn main() i32:
    cstd::dprintf(1, "hello from cstd\n")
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
cstd.ura          entry — mod cstd + uses
cstd/
  ctype.ura       ctype.h
  errno.ura       errno.h
  float.ura       float.h
  limits.ura      limits.h
  locale.ura      locale.h
  math.ura        math.h (+ link m)
  setjmp.ura      setjmp.h
  signal.ura      signal.h
  stdio.ura       stdio.h
  stdlib.ura      stdlib.h
  string.ura      string.h
  time.ura        time.h
  wchar.ura       wchar.h
  unistd.ura      unistd.h          (not on windows — see windows.ura)
  fcntl.ura       fcntl.h
  stat.ura        sys/stat.h
  dirent.ura      dirent.h
  socket.ura      sys/socket.h + poll + inet
  netdb.ura       netdb.h
  pthread.ura     pthread.h
  dlfcn.ura       dlfcn.h
  mman.ura        sys/mman.h
  wait.ura        sys/wait.h
  windows.ura     Win32 / CRT names when os == windows
```

## Rules

| Do | Don't |
|---|---|
| `cstd::malloc(...)` | bare `proto` in core / apps |
| match real C signedness (`size_t` → `u64`) | invent wrappers here |
| `@if os` for constants / structs that differ | copy the same proto three times |

Wrappers (files, sockets as ura types) belong in other packages — not here.

## Platforms

| API | linux | macos | windows |
|---|---|---|---|
| ISO C (stdio, string, math…) | yes | yes | yes |
| POSIX (fork, mmap, pthread…) | yes | yes | no — use `windows.ura` |
| Winsock / CRT `_open`… | — | — | yes |
