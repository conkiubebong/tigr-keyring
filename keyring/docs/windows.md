# Windows: `keyring_win`

Credentials are stored in Windows Credential Manager through `advapi32.dll`, as generic credentials that persist on the local machine. Tested on Windows x64.

## Functions

| Function | Returns |
|---|---|
| `win_set(service: str, user: str, secret: str) -> bool` | `True` if stored. An existing credential is overwritten. |
| `win_get(service: str, user: str) -> str` | The secret, or `""` if it cannot be read (for example, it does not exist). |
| `win_delete(service: str, user: str) -> bool` | `True` if deleted, `False` if there was nothing to delete or deletion failed. |
| `win_exists(service: str, user: str) -> bool` | `True` if the credential can be read. |

No function reports a Windows error code.

## Store and read a secret

`win_get` returns `""` both for a missing credential and for a stored empty secret. Use `win_exists` to tell them apart.

```tigr
from keyring_win import win_set, win_get, win_delete, win_exists

def main() -> None:
    if not win_set("myapp-docs", "alice", "s3cret"):
        print("could not store the secret")
        return
    if win_exists("myapp-docs", "alice"):
        print(win_get("myapp-docs", "alice"))
    win_delete("myapp-docs", "alice")
    print(win_exists("myapp-docs", "alice"))

main()
```

Output:

```
s3cret
False
```

## Naming

The Credential Manager target name is `service + ":" + user`, and `user` is also stored as the user name. This has two consequences:

- Target names are not case-sensitive: `("myapp", "Alice")` and `("MYAPP", "alice")` are the same credential.
- A colon can make two pairs collide: `("a:b", "c")` and `("a", "b:c")` are the same credential. Avoid `:` in `service`.

## Limits

- The secret is stored as UTF-8 bytes. Up to 2560 bytes are accepted; with 2561, `win_set` returns `False` and the previous secret is kept.
- `win_get` cuts the secret at the first NUL character: `"ab\x00cd"` reads back as `"ab"`.
- Secrets written by other programs in UTF-16 do not read back correctly. For example, a password `hello` added with `cmdkey /generic:...` reads back as `"h"`.

## Security

Credential Manager scopes generic credentials to the Windows user, not to your program: other programs running as the same user can read them. The module does not wipe its temporary copies of the secret from memory before freeing them.
