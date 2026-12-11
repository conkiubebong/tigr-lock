# tigr-lock

Pure Tigr advisory file locks with one cross-platform API. Windows uses
`LockFileEx`; Linux uses `flock`. The compiler selects the native runtime while
the application keeps the same `.tg` source.

## Capabilities

Install `tigr-lock` with `daomai install tigr-lock` and import `tigr_lock`. The only dependency is Tigr's built-in `lock` module. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Open an advisory file lock and acquire shared or exclusive access | `FileLock`, `open_lock`, `acquire` | `tigr_lock.tg` |
| Try acquisition immediately or wait for the lock | `acquire` with `wait=False` or `wait=True` | `tigr_lock.tg` |
| Unlock without closing, or unlock and close the handle | `release`, `close` | `tigr_lock.tg` |

Build a native executable. The backend uses Windows `LockFileEx` or Linux `flock`. The lock file stays on disk after close.

## Install and example

Install into your project with `daomai install tigr-lock`. Save this example as
`app.tg`, then use `daomai build app.tg --release -o app` and run `./app`.
On Windows, use `app.exe` for the output and executable.

```tigr
from tigr_lock import open_lock, acquire, release, close

guard = open_lock("state.lock")
if acquire(guard, True, False):
    # update a user-owned local file
    release(guard)
close(guard)
```

The probe requires a native `daomai build`; the interpreter cannot execute
native file-lock intrinsics yet.
## API reference

The `tigr-lock` distribution exposes `tigr_lock.tg` as `tigr_lock`. It uses the compiler's built-in `lock` module and requires no separately installed module. Import individual symbols with `from tigr_lock import <name>`.

| API | Behavior |
| --- | --- |
| `FileLock` | Owns the native `handle` and tracks whether it is `held`. Use `close` to release the resource. |
| `open_lock(path: str) -> FileLock` | Open or create the lock file. A negative handle means the open failed. |
| `acquire(result: FileLock, exclusive: bool = True, wait: bool = False) -> bool` | Request an exclusive or shared lock. With `wait=False` it returns immediately if the lock is unavailable. Returns false for an invalid handle or a lock already held by this object. |
| `release(result: FileLock) -> bool` | Unlock a held lock and keep its file handle open. Returns false if not held or if the native unlock fails. |
| `close(result: FileLock) -> bool` | Unlock if necessary, close the file handle and mark it invalid on success. Returns false on failure or an invalid handle. The lock file stays on disk. |


## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.

