# Platforms and troubleshooting

## Supported targets

| Target | Status | Backend |
| --- | --- | --- |
| Windows x64 | Declared in `update.json` | `LockFileEx` over the whole file |
| Linux x64 | Declared in `update.json` | `flock` |
| Android ARM64, macOS ARM64 | Not supported: the build fails | none |

## The file while it is locked

| Action by another handle or process | Windows | Linux |
| --- | --- | --- |
| Read while an exclusive lock is held | Program stops with a trap | Allowed |
| Read while a shared lock is held | Allowed | Allowed |
| Write while a shared or exclusive lock is held | Program stops with a trap | Allowed |
| Delete the file while it is open | Refused | Allowed |

On Linux the lock is advisory: it only stops code that also asks for the lock. On Windows the operating system also blocks access to the contents of the file, and in Tigr that failure is a trap that `try` does not catch. For code that works on both, lock a separate empty file (for example `data.lock`) and keep the data elsewhere.

Do not delete a lock file. On Linux, a process that opens the path after the deletion gets a new file and can lock it while the old lock is still held.

## Open failures

When the file cannot be opened, for example because the parent directory does not exist, the two platforms differ. Linux returns a negative `handle`. Windows raises an exception. Handle both:

```tigr
import sys
from tigr_lock import open_lock, close


def main() -> int:
    try:
        lk = open_lock("no-such-directory/app.lock")
        if lk.handle < 0:
            print("could not open the lock file")
            return 1
        close(lk)
    except Exception as e:
        print("could not open the lock file:", e)
        return 1
    return 0


sys.exit(main())
```

## Troubleshooting

**``rt_fs_message` is also defined in module `tigr_db_os` `** when building for Windows: with DaoMai 0.2.7, a program that calls `fs.remove` cannot be built together with this module. The same call builds for Linux.

**`ARM64 Android direct imports currently require libc.so`** or the matching macOS message: the target is not supported.

**`acquire` returns `False` although no other process runs**: check that this `FileLock` does not already hold the lock (`held`), that the file opened (`handle >= 0`), and that no second `FileLock` in the same program holds it.
