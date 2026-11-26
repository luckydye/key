<p align="center">
  <img src="docs/icon.png" width="120" alt="key icon">
</p>

<h1 align="center">key</h1>

<p align="center">
  Access your KeePass database without leaving the keyboard.<br>
  Press one shortcut to search entries, copy a password, and paste it where you are typing.
</p>

<p align="center">
  <a href="https://crates.io/crates/key"><img src="https://img.shields.io/badge/release-v1.3.0-blue" alt="release v1.3.0"></a>
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue" alt="macOS, Windows, Linux">
  <img src="https://img.shields.io/badge/KDBX-4.1-orange" alt="KDBX 4.1">
  <img src="https://img.shields.io/badge/telemetry-none-green" alt="no telemetry">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT"></a>
</p>

![key in Raycast](docs/raycast-screenshot.png)

`key` is a CLI and a set of clients for a standard KeePass KDBX 4.1 database. It opens the file from disk (`file://`) or from S3-compatible storage (`s3://`), and unlocks it with a password, a keyfile, or both. It comes with a CLI, a Raycast extension, and a desktop app in progress.

## Features

- **Standard KeePass files.** KDBX 4.1 with entries, groups, custom fields, and password or keyfile unlock.
- **Local or S3 storage.** Read and write `file://` paths or `s3://` objects. S3 reads fall back to a local cache when the network is unavailable.
- **Passwords and OTP.** Generate passwords with `key gen`, and read TOTP codes from an entry's `otp` field.
- **Keyboard-first CLI.** `get`, `set`, `list`, `find`, `rotate`, `delete`, and `rename`, with clipboard copy and JSON output.
- **Raycast extension.** Search entries, copy or paste passwords, and generate OTP codes.
- **Desktop app.** A library of databases, an entry browser, and per-database settings. Unfinished and not released.

## Install

### CLI

```sh
cargo install key
```

Runs on macOS, Linux, and Windows with a Rust toolchain.

### Raycast

The extension is not in the Raycast store yet. Build it from source:

```sh
cd key-raycast
bun install
bun run dev
```

Set the `key` binary path, database URL, and password in the command preferences. Keyfile and S3 credentials are optional.

### Desktop app

Unfinished. Run it from source:

```sh
cargo run -p key-gpui
```

## Shortcuts

| Action | Shortcut |
| --- | --- |
| Copy password | `Ctrl+C` |
| Paste password | `Ctrl+P` |
| Copy one-time password | `Ctrl+O` |
| Entry details | `Ctrl+E` |
| New entry | `Ctrl+N` |

## Platform support

| Surface | macOS | Windows | Linux |
| --- | --- | --- | --- |
| CLI | ✅ | ✅ | ✅ |
| Raycast | ✅ | ✅ | No |

The desktop app is unfinished and not supported on any platform yet. The Rust library also builds for `wasm32`.

## Docs

- [CLI reference](docs/cli.md)
- [Raycast extension](key-raycast/README.md)
- [License](LICENSE)
