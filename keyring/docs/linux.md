# Linux: `keyring_linux`

## It does not compile

Any program that imports `keyring_linux` fails to build, also with `--target=linux`:

```
keyring_linux/__init__.tg:21: malformed `@extern`: expected C with dll= and/or name=, or indirect=True
```

The declarations in `keyring_linux/__init__.tg` use `lib="libc.so.6"`, which the compiler (DaoMai 0.2.7) does not accept. The rest of this page describes what the source is written to do, so you know what to expect once it builds. The repository has no Linux tests.

## Functions

| Function | Returns |
|---|---|
| `linux_set(service: str, user: str, secret: str) -> bool` | `True` if stored. An existing credential is overwritten. |
| `linux_get(service: str, user: str) -> str` | The secret, or `""` if it cannot be read. |
| `linux_delete(service: str, user: str) -> bool` | See below; the meaning depends on the storage used. |
| `linux_exists(service: str, user: str) -> bool` | See below; the meaning depends on the storage used. |

## Which storage is used

Each call runs `which secret-tool`. If that succeeds, `secret-tool` (libsecret) is used; otherwise a file. There is no fallback when `secret-tool` is installed but fails, for example without a Secret Service to talk to.

## With `secret-tool`

- Items carry the attributes `service` and `user`, and the label `service/user`.
- `linux_get` removes trailing newlines and carriage returns from the secret.
- `linux_delete` always returns `True`.
- `linux_exists` is `linux_get(...) != ""`, so a stored empty secret counts as absent.

## File fallback

**The secret is stored unencrypted.** Only file permissions protect it.

- Location: `$HOME/.local/share/tigr_keyring/`, or under `/tmp` if `HOME` is unset.
- One file per credential, mode `0600`. The module creates missing directories with mode `0700`; existing ones keep their mode.
- The file name is a non-cryptographic hash of `service + ":" + user`, so `("a:b", "c")` and `("a", "b:c")` share a file.
- `linux_delete` returns `False` if there was no file.
- A `HOME` path containing non-ASCII characters is decoded wrongly, so storing fails.
