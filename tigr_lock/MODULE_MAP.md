# Module map

## Capabilities

Install `tigr_lock` with `daomai install tigr_lock` and import `tigr_lock`. The only dependency is Tigr's built-in `lock` module. The release declares Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Open an advisory file lock and acquire shared or exclusive access | `FileLock`, `open_lock`, `acquire` | `__init__.tg` |
| Try acquisition immediately or wait for the lock | `acquire` with `wait=False` or `wait=True` | `__init__.tg` |
| Unlock without closing, or unlock and close the handle | `release`, `close` | `__init__.tg` |

Build a native executable. The backend uses Windows `LockFileEx` or Linux `flock`. The lock file stays on disk after close.

See the [usage examples](docs/usage.md).

Generated from the current .tg source tree for **tigr_lock**.

- Distribution/import identifiers: `tigr_lock`

## Source ownership

- `__init__.tg`

## Public API

- `__init__.tg`: `acquire(result: FileLock, exclusive: bool = True, wait: bool = False)`
- `__init__.tg`: `close(result: FileLock)`
- `__init__.tg`: `open_lock(path: str)`
- `__init__.tg`: `release(result: FileLock)`

## Dependencies

- `__init__.tg` -> `lock`
