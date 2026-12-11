# tigr-keyring

Secure credential storage in the OS keystore (Windows Credential Manager, Linux secret-tool/file fallback).

## Install

```sh
daomai install tigr-keyring
```

## Usage

### Windows

```python
from keyring_win import win_set, win_get, win_delete, win_exists

win_set("my-app", "alice", "s3cr3t")   # True
win_get("my-app", "alice")             # "s3cr3t"
win_exists("my-app", "alice")          # True
win_delete("my-app", "alice")          # True
```

### Linux

```python
from keyring_linux import linux_set, linux_get, linux_delete, linux_exists

linux_set("my-app", "alice", "s3cr3t")
linux_get("my-app", "alice")
linux_exists("my-app", "alice")
linux_delete("my-app", "alice")
```

## Notes

- Windows: uses `CredWriteW`/`CredReadW`/`CredDeleteW`/`CredFree` from `advapi32.dll`.
- Linux: uses `secret-tool` (GNOME Keyring / libsecret) when available; falls back to an encrypted file at `~/.local/share/tigr-keyring/`.
- Secrets are stored as UTF-8 bytes.

## Origin

Modelled after [keyring-rs](https://github.com/hwchen/keyring-rs) (MIT / Apache-2.0).
