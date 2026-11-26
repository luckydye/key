# CLI reference

`key` reads and writes a KeePass database from a local file or S3-compatible storage.

## Connection

Pass the database URL and credentials as flags or environment variables.

| Flag | Environment variable | Description |
| --- | --- | --- |
| `--kdbx <URL>` | `KEY_DATABASE_URL` | Database URL, `file://` or `s3://` |
| `-k, --keyfile <PATH>` | `KEY_KEYFILE` | Keyfile used to unlock the database |
| `-p, --password <PASSWORD>` | `KEY_PASSWORD` | Database password |
| `--s3-access-key <KEY>` | `KEY_S3_ACCESS_KEY` | S3 access key |
| `--s3-secret-key <KEY>` | `KEY_S3_SECRET_KEY` | S3 secret key |

If no password is provided, `key` prompts for one.

```sh
export KEY_DATABASE_URL=file://$HOME/vault.kdbx
key list
```

For S3, the host is the endpoint, followed by the bucket and object path:

```sh
export KEY_DATABASE_URL=s3://s3.example.com/vaults/passwords.kdbx
key list
```

Writing upgrades older databases to KDBX 4.1.

## Commands

| Command | Description |
| --- | --- |
| `create <PATH>` | Create a new local database and prompt for its password |
| `list [--output json]` | List entry titles, or print the full tree as JSON |
| `get <NAME> [--field Password] [--clipboard]` | Read one field from an entry |
| `set <NAME> <VALUE> [--field Password]` | Write one field, creating the entry when needed |
| `delete <NAME>` | Delete an entry |
| `rename <NAME> <NEW_NAME>` | Rename an entry |
| `find [--field Password] [--clipboard] [--otp]` | Choose an entry in a terminal UI |
| `rotate [--length 18] [--field Password] [--clipboard]` | Choose an entry, generate a password, and set it |
| `otp <NAME> [--field otp] [--clipboard]` | Generate a TOTP code from an entry |
| `gen [--length 18]` | Generate a password without touching the database |

Entries are addressed by title. Fields use KeePass names such as `Title`, `UserName`, `Password`, `URL`, and `Notes`, plus any custom fields.

## Examples

Copy a password to the clipboard:

```sh
key get github --clipboard
```

Pick an entry interactively and copy its password:

```sh
key find --clipboard
```

Copy a one-time password:

```sh
key otp github --clipboard
```

List the database as JSON:

```sh
key list --output json
```

Rotate a password and copy the new value:

```sh
key rotate --length 32 --clipboard
```

Create a new database:

```sh
key create $HOME/vault.kdbx
```
