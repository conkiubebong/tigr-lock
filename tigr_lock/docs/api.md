# API

```
from tigr_lock import FileLock, open_lock, acquire, release, close
```

## `FileLock`

An owned lock-file handle. The caller must close it.

| Field | Type | Meaning |
| --- | --- | --- |
| `handle` | `int` | Native handle. Negative when not open. |
| `held` | `bool` | True while this object holds a lock. |

`FileLock()` creates an object that is not open (`handle` is `-1`). Normally use `open_lock`.

## `open_lock(path: str) -> FileLock`

Opens the file for reading and writing, and creates it if it does not exist. The parent directory must already exist. It does not lock.

On failure, Linux returns an object with a negative `handle`, and Windows raises an exception. See [platforms](platforms.md#open-failures).

## `acquire(result: FileLock, exclusive: bool = True, wait: bool = False) -> bool`

Locks the file. `exclusive=False` asks for a shared lock. `wait=True` blocks until the lock is available.

Returns `False` when:

- the object is not open,
- the object already holds a lock (in either mode),
- `wait=False` and another holder has a conflicting lock,
- on Linux, the system call fails for any other reason.

On Windows any other failure raises an exception.

## `release(result: FileLock) -> bool`

Unlocks and keeps the file open. Returns `False` when the object is not open or holds no lock.

## `close(result: FileLock) -> bool`

Releases a held lock, closes the file and sets `handle` to `-1`. Returns `False` when the object is not open, so a second `close` returns `False`. The file is not deleted.

See [usage](usage.md) for complete programs.
