# Panargus downloads

Public release downloads for **Panargus**: server binaries, the API gateway, checksums, and debug
symbols. This repository carries release artifacts only - no source. It exists so that installing
Panargus needs nothing but `curl`.

> **Status: not yet stocked.** The repository is live but no release has been published here yet.
> Until the first one lands, the download URLs below will 404. Watch the
> [Releases](https://github.com/Panargus/panargus-dist/releases) page.

## Download

Every release is published as a GitHub release, tagged `v<version>`. Versions are calendar-based -
`v26.12.4.1` is the first release cut on 2026-12-04.

```sh
# the latest version string
VERSION=$(curl -fsSL https://api.github.com/repos/Panargus/panargus-dist/releases/latest \
          | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')

# macOS (Apple silicon), server with the bundled Python runtime
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/panargus-$VERSION-Darwin-arm64-full.tar.gz"
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/SHA256SUMS-$VERSION.txt"

shasum -a 256 -c SHA256SUMS-$VERSION.txt --ignore-missing
tar -xzf "panargus-$VERSION-Darwin-arm64-full.tar.gz"
./panargus-*/bin/panargus server --version
```

**Always verify the checksum.** `SHA256SUMS-<version>.txt` covers every asset in that release.

## What each asset is

| Asset | What it is |
|---|---|
| `panargus-<V>-Darwin-arm64-full.tar.gz` | macOS arm64 server **with** a bundled free-threaded CPython and its stdlib. Use this one unless you know you don't need Python. |
| `panargus-<V>-Darwin-arm64.tar.gz` | macOS arm64 server binary alone. Smaller; embedded Python will not start. |
| `panargus-api-gateway-<V>-Darwin-arm64` | API gateway, macOS arm64 |
| `panargus-api-gateway-<V>-Linux-amd64` | API gateway, Linux x86-64 |
| `panargus-api-gateway-<V>-Linux-arm64` | API gateway, Linux arm64 |
| `*-debug.tar.gz` | Debug symbols, one archive per production executable (see below) |
| `SHA256SUMS-<V>.txt` | Checksums for everything above |

The macOS archives are relocatable - untar anywhere - but **layout-sensitive**: the server finds its
Python interpreter relative to its own location, so keep `bin/` and `lib/` as they come out of the
archive rather than copying `bin/panargus` out on its own.

### Linux

Linux currently ships as a **container image**, not a tarball:

```sh
docker pull ghcr.io/panargus/panargus:latest
```

A Linux server tarball and an x86-64 server build are not published yet. The API gateway *is*
available as a Linux binary for both architectures.

## Debug symbols

Shipped binaries are **stripped**, so a core file or a profile is unreadable without the symbol
archive from that exact build. Each `*-debug.tar.gz` carries a `metadata.json` naming the id a
debugger matches on (ELF build id, Mach-O UUID, Go build id) and the sha256 of the production binary
it belongs to, plus a `DEBUGGING.md` with the commands. The Linux archive uses the
`usr/lib/debug/.build-id/ab/cdef….debug` layout, so extracting it over a root is enough.

Symbols are published for every release. They are large (around 1 GB per release) and are only
needed when debugging a crash - ordinary installs can ignore them.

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
