# Panargus downloads

Release downloads for **Panargus**. This repository carries binaries only - no source.

> Published for **Linux x86-64**, **Linux arm64** and **macOS (Apple silicon)**.

## Install

One command, which picks the right archive for your machine, verifies its checksum and starts a
server:

```sh
curl https://www.panargus.dev/ | sh
```

`PANARGUS_NO_START=1` downloads without starting it; `PANARGUS_VERSION=v26.12.20.1` pins a release.

## Or take an archive yourself

Two archives per platform. Take the **full** one unless you know you do not want Python:

| Archive | Contains |
|---|---|
| `panargus-<version>-<platform>-full.tar.gz` | server + a free-threaded CPython and the `clickhouse-connect` driver |
| `panargus-<version>-<platform>.tar.gz` | server only - smaller, but Python UDFs and `python()` will not start |

Platforms are `Linux-amd64`, `Linux-arm64` and `Darwin-arm64`.

```sh
VERSION=v26.12.20.1
PLATFORM=Linux-amd64          # or Linux-arm64, or Darwin-arm64 on an Apple-silicon Mac

curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/panargus-$VERSION-$PLATFORM-full.tar.gz"
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/SHA256SUMS-$VERSION.txt"

shasum -a 256 -c "SHA256SUMS-$VERSION.txt" --ignore-missing   # sha256sum on Linux
tar -xzf "panargus-$VERSION-$PLATFORM-full.tar.gz"
cd "panargus-$VERSION-$PLATFORM-full"
```

**Verify the checksum.** It is one command, and it is the only thing between you and a corrupted or substituted download.

Both archives are relocatable - untar anywhere, nothing is installed system-wide and nothing needs root. Inside is `bin/panargus`, with `bin/panargus-server` and `bin/panargus-client` as symlinks to it; the full archive adds `bin/python3.14t` and `lib/python3.14t/` beside it.

To get the newest version instead of pinning one:

```sh
VERSION=$(curl -fsSL https://api.github.com/repos/Panargus/panargus-dist/releases/latest \
          | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')
```

## Run it

```sh
./bin/panargus server
```

Then, from another terminal:

```sh
curl "http://localhost:8123/?query=SELECT%20version()"
./bin/panargus-client --query "SELECT 1 + 1"
```

Three things to know before you run it anywhere real:

- **It stores data in the directory you start it from**, creating `9000/`, `access/` and `preprocessed_configs/` there. Start it from the directory you want to keep, not from your home or a temp folder.
- **Ports 9700 and 9800 listen on all interfaces** - they are how nodes find each other. The query ports 8123 and 9000 listen on loopback only. On a machine reachable from a network, firewall 9700 and 9800 unless you are forming a cluster, and set a cluster secret rather than keeping the default.
- **Keep the directory intact.** The server finds its Python interpreter relative to its own location, so copying `bin/panargus` somewhere else leaves embedded Python silently disabled. Move the whole directory.
- **On Linux, a full archive's bundled interpreter needs glibc 2.38 or newer** (Ubuntu 24.04+, Debian 13+). On an older distribution the server still runs, but embedded Python does not initialize - use the container image there instead.

## Docker

```sh
docker run --rm -p 8123:8123 -p 9000:9000 ghcr.io/panargus/panargus:latest
```

The image is multi-architecture (amd64 and arm64), needs no credentials, and bundles the same free-threaded CPython as the full archives.
