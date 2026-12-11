# tigr-keyring

Store, retrieve and delete credentials in the OS keystore: Windows Credential Manager on Windows, secret-tool (libsecret) with a file fallback on Linux.

## Install

```
daomai install tigr-keyring
```

## Quick start

```tigr
import keyring_win    # Windows
# import keyring_linux  # Linux

# Store an API key
ok = keyring_win.win_set("myapp", "api_key", "s3cr3t-token")

# Retrieve it later
secret = keyring_win.win_get("myapp", "api_key")
print(secret)  # "s3cr3t-token"

# Check existence
exists = keyring_win.win_exists("myapp", "api_key")

# Remove it
keyring_win.win_delete("myapp", "api_key")
```

## API

### Windows (`keyring_win`)

### `win_set(service: str, user: str, secret: str) -> bool`
Store a credential in Windows Credential Manager. Returns True on success.

### `win_get(service: str, user: str) -> str`
Read a credential from Windows Credential Manager. Returns "" when absent.

### `win_delete(service: str, user: str) -> bool`
Delete a credential from Windows Credential Manager. Returns True on success.

### `win_exists(service: str, user: str) -> bool`
True when the credential exists in Windows Credential Manager.

### Linux (`keyring_linux`)

### `linux_set(service: str, user: str, secret: str) -> bool`
Store a credential on Linux (secret-tool or file fallback at `~/.local/share/tigr-keyring/`).

### `linux_get(service: str, user: str) -> str`
Read a credential on Linux. Returns "" when absent.

### `linux_delete(service: str, user: str) -> bool`
Delete a credential on Linux.

### `linux_exists(service: str, user: str) -> bool`
True when the credential exists on Linux.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
