# tigr_lock documentation

`tigr_lock` locks a file so that separate processes can coordinate. It uses only Tigr's built-in `lock` module.

| Page | Contents |
| --- | --- |
| [Usage](usage.md) | Single running copy, waiting for a lock, shared and exclusive locks |
| [API](api.md) | `FileLock`, `open_lock`, `acquire`, `release`, `close` |
| [Platforms and troubleshooting](platforms.md) | Windows and Linux differences, unsupported targets, common errors |

Install with `daomai install tigr_lock`, then `import tigr_lock`.
