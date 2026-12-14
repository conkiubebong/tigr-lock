# Usage

The steps are always the same: `open_lock` a path, `acquire`, do the protected work, then `close`. Every process that wants to coordinate must open the same file. A relative path is resolved against the current directory, so use an absolute path if the program can be started from different places.

Use a file that exists only for locking, and keep your data in another file. See [platform differences](platforms.md) for the reason.

## Allow only one running copy

`acquire` without arguments asks for an exclusive lock and does not wait.

```tigr
import sys
from tigr_lock import open_lock, acquire, close


def main() -> int:
    lk = open_lock("myapp.lock")
    if lk.handle < 0:
        print("could not open the lock file")
        return 1
    if not acquire(lk):
        print("another copy is running")
        close(lk)
        return 1
    print("running")
    close(lk)
    return 0


sys.exit(main())
```

Keep the `FileLock` open for as long as the program must stay unique. The file stays on disk after `close`; this is normal, and a leftover file does not mean the lock is held. The operating system drops the lock when the process ends, including when it is killed.

## Wait for another process

With `wait=True`, `acquire` blocks until the lock is free. There is no timeout. Check the result anyway.

```tigr
import sys
from tigr_lock import open_lock, acquire, release, close


def main() -> int:
    lk = open_lock("jobs.lock")
    if lk.handle < 0:
        print("could not open the lock file")
        return 1
    if not acquire(lk, wait=True):
        print("could not lock")
        close(lk)
        return 1
    try:
        print("working alone")
    finally:
        release(lk)
        close(lk)
    return 0


sys.exit(main())
```

`release` unlocks and keeps the file open, so the same `FileLock` can be acquired again. `close` unlocks and closes it.

## Shared and exclusive locks

Several holders can have a shared lock (`exclusive=False`) at the same time. An exclusive lock excludes all other holders. This also applies to two `FileLock` objects for one file inside one process.

```tigr
import sys
from tigr_lock import open_lock, acquire, release, close


def main() -> int:
    a = open_lock("data.lock")
    b = open_lock("data.lock")
    if a.handle < 0 or b.handle < 0:
        print("could not open the lock file")
        return 1
    print(acquire(a, exclusive=False))
    print(acquire(b, exclusive=False))
    release(b)
    print(acquire(b, exclusive=True))
    release(a)
    print(acquire(b, exclusive=True))
    close(a)
    close(b)
    return 0


sys.exit(main())
```

This prints `True`, `True`, `False`, `True`.

A `FileLock` that already holds a lock cannot change its mode: `acquire` returns `False`. Call `release` first, then `acquire` with the new mode. Another process can take the lock between the two calls.
