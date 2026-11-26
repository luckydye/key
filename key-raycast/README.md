# Raycast extension

Search a KeePass database from Raycast on macOS and Windows.

## Setup

The extension runs the `key` binary, so install the CLI first:

```sh
cargo install key
```

Run the extension from source:

```sh
cd key-raycast
bun install
bun run dev
```

Open the `Key` command and set these preferences:

| Preference | Required | Description |
| --- | --- | --- |
| Key bin path | Yes | Path to the `key` binary |
| Database URL | Yes | Database URL, `file://` or `s3://` |
| Password | Yes | Database password |
| Keyfile Path | No | Keyfile used to unlock the database |
| S3 Access Key | No | S3 access key |
| S3 Secret | No | S3 secret key |

## Actions

- Copy a password to the clipboard.
- Paste a password into the active app.
- Copy a one-time password when the entry has an `otp` field.
- Open entry details.
- Add an entry with a title and user name.

## Shortcuts

| Action | Shortcut |
| --- | --- |
| Copy password | `Ctrl+C` |
| Paste password | `Ctrl+P` |
| Copy one-time password | `Ctrl+O` |
| Entry details | `Ctrl+E` |
| New entry | `Ctrl+N` |
