# tigr_keyring

Store, read and delete credentials in the operating system keystore. The Windows backend uses Windows Credential Manager. A Linux backend (`secret-tool`, with a plain-text file fallback) is in the source but **does not compile with the current compiler** ([details](keyring/docs/linux.md)).

## Install

```
daomai install tigr_keyring
```

Until a release is listed in `update.json`, clone the repository and pass it with `--path`:

```
daomai run --path <clone> app.tg
```

## Example (Windows)

```tigr
from keyring_win import win_set, win_get, win_delete

def main() -> None:
    if win_set("myapp", "api_key", "s3cr3t-token"):
        print(win_get("myapp", "api_key"))
        win_delete("myapp", "api_key")

main()
```

## Imports

| Import | Platform | Contents |
|---|---|---|
| `keyring_win` | Windows x64 | `win_set`, `win_get`, `win_delete`, `win_exists`. [Docs](keyring/docs/windows.md) |
| `keyring_linux` | Linux (does not compile) | `linux_set`, `linux_get`, `linux_delete`, `linux_exists`. [Docs](keyring/docs/linux.md) |
| `keyring` | - | Main package: license and documentation, no functions. [Index](keyring/docs/README.md) |

## License

MIT or Apache-2.0: [LICENSE-MIT](keyring/LICENSE-MIT), [LICENSE-APACHE](keyring/LICENSE-APACHE).
