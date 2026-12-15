# tigr_lock

File locks between processes for Tigr, built on the native `lock` module: `LockFileEx` on Windows and `flock` on Linux. Declared targets: Windows x64 and Linux x64.

## Install

```
daomai install tigr_lock
```

## Example

Allow only one running copy of a program:

```tigr
import sys
import tigr_lock


def main() -> int:
    lk = tigr_lock.open_lock("myapp.lock")
    if lk.handle < 0:
        print("could not open the lock file")
        return 1
    if not tigr_lock.acquire(lk):
        print("another copy is running")
        tigr_lock.close(lk)
        return 1
    print("lock acquired")
    tigr_lock.close(lk)
    return 0


sys.exit(main())
```

On Windows a failed `open_lock` raises an exception instead of returning a negative handle; see [platform differences](tigr_lock/docs/platforms.md).

## Imports

| Import | Contents | Documentation |
| --- | --- | --- |
| `tigr_lock` | `FileLock`, `open_lock`, `acquire`, `release`, `close` | [docs](tigr_lock/docs/README.md) |

## License

MIT, see [tigr_lock/LICENSE](tigr_lock/LICENSE).
