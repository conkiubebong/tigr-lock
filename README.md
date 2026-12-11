# tigr-lock

Cross-platform advisory file locking for Tigr. Prevents multiple processes from running simultaneously using LockFileEx on Windows and flock on Linux.

## Install

```
daomai install tigr-lock
```

## Quick start

```tigr
import tigr_lock

# Open or create a lock file
fl = tigr_lock.open_lock("/tmp/myapp.lock")
if fl.handle < 0:
    print("could not open lock file")
    exit(1)

# Acquire an exclusive lock (non-blocking)
if not tigr_lock.acquire(fl, exclusive=True, wait=False):
    print("another process is running")
    exit(1)

# ... do protected work ...

# Release the lock without closing
tigr_lock.release(fl)

# Or close (releases and closes)
tigr_lock.close(fl)
```

## API

### `open_lock(path: str) -> FileLock`
Open or create a lock file. A negative `handle` on the returned `FileLock` means open failed.

### `acquire(result: FileLock, exclusive: bool = True, wait: bool = False) -> bool`
Acquire a shared or exclusive lock. Set `wait=True` to block until the lock is available. Returns False when the handle is invalid or the lock is already held.

### `release(result: FileLock) -> bool`
Release a held lock without closing the file handle.

### `close(result: FileLock) -> bool`
Release, close and invalidate the owned handle.

### `FileLock`
An owned lock-file handle. Fields: `handle: int`, `held: bool`.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
