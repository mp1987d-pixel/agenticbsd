# AgenticBSD

Minimal FreeBSD live image (mfsBSD-based), small ISO, root in RAM, optional persistent disk for packages.

## Features

- FreeBSD 15.1-RELEASE, amd64
- Mini ISO (~40 MB class)
- `pkg` / `pkg-static`, Lua 5.4, QuickJS, SQLite3, cURL, jq, and ca_root_nss available
- Boot menu branded AgenticBSD
- Default login: `root` / `agenticbsd`

## Download

See [Releases](https://github.com/mp1987d-pixel/agenticbsd/releases) for the ISO and SHA256.

## Verify

```sh
sha256 -c agenticbsd-15.1-mini-amd64.iso.sha256
