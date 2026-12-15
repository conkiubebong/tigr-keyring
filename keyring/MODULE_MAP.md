# Module map

## Capabilities

Distribution `tigr_keyring` has a main package and two platform-specific imports:
- `import keyring` — main package; exports nothing
- `import keyring_win` — Windows Credential Manager backend
- `import keyring_linux` — Linux secret-tool / file fallback backend (does not compile with DaoMai 0.2.7: `@extern` uses `lib=`)

| Capability | Function | Returns | Notes |
| --- | --- | --- | --- |
| Store a credential | `win_set(service, user, secret)` / `linux_set(...)` | `bool` | Overwrites existing |
| Read a credential | `win_get(service, user)` / `linux_get(...)` | `str` | `""` when absent |
| Delete a credential | `win_delete(service, user)` / `linux_delete(...)` | `bool` | True on success; `linux_delete` with secret-tool is always True |
| Check existence | `win_exists(service, user)` / `linux_exists(...)` | `bool` | |

## Source ownership

Paths are relative to the repository root.

| File | Purpose |
| --- | --- |
| `keyring/__init__.tg` | Main package (docstring only) |
| `keyring/docs/` | User documentation |
| `keyring_win/__init__.tg` | Re-exports the Windows API |
| `keyring_win/keyring_win.tg` | Windows backend via advapi32.dll (CredWriteW/CredReadW/CredDeleteW/CredFree) |
| `keyring_linux/__init__.tg` | Linux backend via secret-tool (libsecret) with ~/.local/share fallback |
| `tests/test_keyring.tg` | Round-trip tests (Windows); run with `daomai run` |

## Dependencies

- No import edges (direct advapi32.dll / libc.so.6 FFI).
