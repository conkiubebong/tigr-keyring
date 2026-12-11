# Module map

## Capabilities

Distribution `tigr-keyring` exposes two platform-specific imports:
- `import keyring_win` — Windows Credential Manager backend
- `import keyring_linux` — Linux secret-tool / file fallback backend

| Capability | Function | Returns | Notes |
| --- | --- | --- | --- |
| Store a credential | `win_set(service, user, secret)` / `linux_set(...)` | `bool` | Overwrites existing |
| Read a credential | `win_get(service, user)` / `linux_get(...)` | `str` | `""` when absent |
| Delete a credential | `win_delete(service, user)` / `linux_delete(...)` | `bool` | True on success |
| Check existence | `win_exists(service, user)` / `linux_exists(...)` | `bool` | |

## Source ownership

| File | Purpose |
| --- | --- |
| `keyring_win.tg` | Windows backend via advapi32.dll (CredWriteW/CredReadW/CredDeleteW/CredFree) |
| `keyring_linux.tg` | Linux backend via secret-tool (D-Bus/libsecret) with ~/.local/share fallback |
| `tests/test_keyring.tg` | Round-trip tests (Windows); build with `daomai build` |

## Dependencies

- No import edges (direct advapi32.dll / libc.so.6 FFI).
