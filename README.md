# Panargus downloads

Public release downloads for **Panargus**: server binaries, the API gateway, checksums, and debug
symbols. This repository carries release artifacts only - no source. It exists so that installing
Panargus needs nothing but `curl`.

> **Currently published: Linux x86-64 only.** macOS builds and the API gateway are not mirrored
> here yet. See [Releases](https://github.com/Panargus/panargus-dist/releases) for what exists.

## Download

Every release is published as a GitHub release, tagged `v<version>`. Versions are calendar-based -
`v26.12.4.1` is the first release cut on 2026-12-04.

```sh
# the latest version string
VERSION=$(curl -fsSL https://api.github.com/repos/Panargus/panargus-dist/releases/latest \
          | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')

# Linux x86-64 server
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/panargus-$VERSION-Linux-amd64.tar.gz"
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/SHA256SUMS-$VERSION.txt"

sha256sum -c SHA256SUMS-$VERSION.txt
tar -xzf "panargus-$VERSION-Linux-amd64.tar.gz"
./panargus-*/bin/panargus server --version
```

**Always verify the checksum.** `SHA256SUMS-<version>.txt` covers every asset in that release.

## What each asset is

| Asset | What it is |
|---|---|
| `panargus-<V>-Linux-amd64.tar.gz` | Linux x86-64 server. `bin/panargus`, with `bin/panargus-server` and `bin/panargus-client` as symlinks to it. The binary is stripped and carries a `.gnu_debuglink`. |
| `SHA256SUMS-<V>.txt` | Checksums for the assets in that release |

Not published in this repository yet: macOS server archives, the API gateway binaries, and the
debug-symbol archives. They are produced for each build and can be mirrored here when wanted.

The server tarball carries the **server alone**. Embedded Python - UDFs and the `python()` table
function - needs an interpreter that this archive does not include; the container image bundles a
free-threaded CPython 3.14.6 for that.

### Container image

```sh
docker pull ghcr.io/panargus/panargus:latest
```

The image bundles the free-threaded CPython runtime, so it is the way to get embedded Python
working without assembling an interpreter yourself.

## Debug symbols

Shipped binaries are **stripped**, so a core file or a profile is unreadable without the symbol
archive from that exact build. Those archives are produced for every build but are not mirrored
here; ask if you need the one matching a release. Each carries a `metadata.json` naming the build
id a debugger matches on and the sha256 of the production binary it belongs to.

The Linux binary records its build id, so you can always check which symbols belong to it:

```sh
llvm-readelf -n ./bin/panargus | grep -i 'build id'
```

## Container images

| Image | Tags |
|---|---|
| `ghcr.io/panargus/panargus` | `<version>`, `latest`, `<version>-debug`, `latest-debug` |
| `ghcr.io/panargus/api-gateway` | `<version>`, `latest`, `<version>-debug`, `latest-debug` |

The `-debug` variants are the same production image with its symbols layered in.

## Install with an agent

If you use Claude Code or Codex, the `panargus-install` skill does all of the above - platform
detection, download, checksum, unpack, start, verify - and prints a summary. It also has an
interactive mode that asks before choosing paths and ports.

## Reporting problems

Issues with a **download** - a bad checksum, a missing asset, a broken link - belong
[here](https://github.com/Panargus/panargus-dist/issues). Everything else belongs with the product.
