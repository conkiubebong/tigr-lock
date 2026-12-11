# Module map

## Capabilities

Install `tigr-lock` with `daomai install tigr-lock` and import `tigr_lock`. The only dependency is Tigr's built-in `lock` module. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Open an advisory file lock and acquire shared or exclusive access | `FileLock`, `open_lock`, `acquire` | `tigr_lock.tg` |
| Try acquisition immediately or wait for the lock | `acquire` with `wait=False` or `wait=True` | `tigr_lock.tg` |
| Unlock without closing, or unlock and close the handle | `release`, `close` | `tigr_lock.tg` |

Build a native executable. The backend uses Windows `LockFileEx` or Linux `flock`. The lock file stays on disk after close.

See the [consumer example](README.md#install-and-example).

Generated from the current .tg source tree for **tigr-lock**.

- Distribution/import identifiers: `tigr_lock`

## Source ownership

- `tigr_lock.tg`

## Public API

- `tigr_lock.tg` — `acquire(result: FileLock, exclusive: bool = True, wait: bool = False)`
- `tigr_lock.tg` — `close(result: FileLock)`
- `tigr_lock.tg` — `open_lock(path: str)`
- `tigr_lock.tg` — `release(result: FileLock)`

## Dependencies

- `tigr_lock.tg` → `lock`
