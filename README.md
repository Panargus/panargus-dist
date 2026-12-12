# Panargus downloads

Release downloads for **Panargus**. This repository carries binaries only - no source.

> Currently published: **Linux x86-64**. macOS builds are not mirrored here yet.

## Install

Two archives per release. Take the **full** one unless you know you do not want Python:

| Archive | Contains |
|---|---|
| `panargus-<version>-Linux-amd64-full.tar.gz` | server + a free-threaded CPython and the `clickhouse-connect` driver |
| `panargus-<version>-Linux-amd64.tar.gz` | server only - smaller, but Python UDFs and `python()` will not start |

```sh
VERSION=v26.12.12.1

curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/panargus-$VERSION-Linux-amd64-full.tar.gz"
curl -fL -O "https://github.com/Panargus/panargus-dist/releases/download/$VERSION/SHA256SUMS-$VERSION.txt"

sha256sum -c "SHA256SUMS-$VERSION.txt" --ignore-missing
tar -xzf "panargus-$VERSION-Linux-amd64-full.tar.gz"
cd "panargus-$VERSION-Linux-amd64-full"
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

## Docker

```sh
docker run --rm -p 8123:8123 -p 9000:9000 ghcr.io/panargus/panargus:latest
```

The image bundles the same free-threaded CPython as the full archive.

## Install with an agent

If you use Claude Code or Codex, the `panargus-install` skill does all of the above - picks the right build, downloads, verifies, unpacks, starts the server, checks it answers, and prints a summary. It has an interactive mode that asks before choosing paths and ports, and a default mode that asks nothing.
