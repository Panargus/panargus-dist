---
name: panargus-install
description: Install and run Panargus on this machine - download a release, verify it, start the server, prove it answers, and report where everything landed. Also upgrades, restarts and removes an existing install. Use when someone asks to install, set up, deploy, upgrade, start, stop or uninstall Panargus.
---

# Installing Panargus

Panargus is one self-contained binary: a server with an embedded free-threaded Python, its own web
console, and no dependencies to install. This skill downloads it, checks it, starts it, and tells
the person what they now have.

Do the work. Do not print a plan and wait - the only questions you ask are the ones in interactive
mode, and only in interactive mode.

## The two modes

| Invoked as | Do this |
|---|---|
| `panargus-install` (no argument), or any phrasing without "ask"/"interactive"/"step by step" | Run every step below with the defaults. **Ask nothing.** |
| `panargus-install interactive`, or the person asks to be walked through it | Ask the questions in [Interactive mode](#interactive-mode) first, in one message, then run the same steps with their answers |

Other arguments the person may give, in either mode: a version (`v26.12.4.1`), a prefix
(`--prefix /opt/panargus`), ports, `upgrade`, `uninstall`, `status`.

## The defaults

| | Default | Why |
|---|---|---|
| Install prefix | `~/.panargus` | No `sudo`, nothing system-wide, easy to delete |
| Version | the latest release | |
| Data directory | `<prefix>/data` | |
| Logs | `<prefix>/logs/` | |
| Native port | `9000` | the `panargus client` protocol |
| HTTP port | `8123` | queries, the console, `/ping` |
| Cluster ports | `9700` meta, `9800` data | always listen on **all interfaces** - see [Ports](#ports) |
| Bind address | `127.0.0.1` | the two client ports only. The `default` user has no password; do not bind anything else without reading [Exposing it](#exposing-it-to-the-network) |
| Start at boot | no | ask before touching `launchd`/`systemd` |

**Never use `sudo`** anywhere in this skill unless the person asked for a system-wide install and
confirmed it.

## Step 0 - can this machine run it?

```sh
uname -s; uname -m
```

| `uname -s` / `-m` | What to install |
|---|---|
| `Darwin` / `arm64` | the macOS tarball - the full path below |
| `Linux` / `aarch64` or `arm64` | [Linux arm64](#linux-arm64) - container image, or the binary out of it |
| `Linux` / `x86_64` | **Not built yet.** Say so plainly: there is no x86-64 server build in the release. Offer the container image on an arm64 host, or stop. Do not improvise a build from source - it takes hours. |
| `Darwin` / `x86_64` | **Not built.** Same answer. |

Check there is room: the macOS archive is ~110 MB and unpacks to ~335 MB, so want ~1 GB free.

```sh
df -h "$HOME" | tail -1
```

## Step 1 - the credential

The release lives in a **private** repository today, so the download needs the GitHub CLI
authenticated as someone with access.

```sh
gh auth status
gh release view --repo Panargus/Panargus --json tagName -q .tagName
```

- `gh: command not found` → tell them to install it (`brew install gh`, `apt install gh`,
  https://cli.github.com) and re-run. Do not try to work around it.
- Not logged in → `gh auth login`.
- `HTTP 404` on a repository that exists → their account has no access. Say exactly that; it is an
  access grant someone has to make, not something to retry.

> When a public download host exists, only this step changes: fetch
> `https://<host>/panargus-v<version>-<os>-<arch>.tar.gz` with `curl -fL` and keep every other step
> as it is. The rest of this skill does not care where the bytes came from.

## Step 2 - which version

Latest unless the person named one:

```sh
VERSION=$(gh release view --repo Panargus/Panargus --json tagName -q .tagName)   # e.g. v26.12.4.1
echo "$VERSION"
```

If they named one, use it verbatim and confirm it exists with `gh release view "$VERSION" -R Panargus/Panargus`.

## Step 3 - download, and verify what you downloaded

```sh
PREFIX="$HOME/.panargus"                       # or their choice
V="${VERSION#v}"                               # 26.12.4.1
STAGE=$(mktemp -d)
cd "$STAGE"
gh release download "$VERSION" -R Panargus/Panargus \
  -p "panargus-$VERSION-Darwin-arm64-full.tar.gz" -p "SHA256SUMS-$VERSION.txt"
grep "Darwin-arm64-full" "SHA256SUMS-$VERSION.txt" | shasum -a 256 -c -
```

The last line must print `… OK`. **If it does not, stop** - delete the download and say so. A
server you cannot verify is not one to run.

Take `-full` (server + bundled CPython 3.14 + the `clickhouse-connect` driver) unless the person
asked for the bare binary, which is `panargus-$VERSION-Darwin-arm64.tar.gz` and has no Python.

## Step 4 - unpack beside the other versions

```sh
mkdir -p "$PREFIX/versions" "$PREFIX/logs" "$PREFIX/data"
tar -xzf "panargus-$VERSION-Darwin-arm64-full.tar.gz" -C "$PREFIX/versions"
ln -sfn "$PREFIX/versions/panargus-$VERSION-Darwin-arm64" "$PREFIX/current"
"$PREFIX/current/bin/panargus" server --version        # must print the version you just installed
rm -rf "$STAGE"
```

The `current` symlink is the whole upgrade story: a new version unpacks beside the old one and the
symlink moves, so a rollback is the same move back.

If `--version` reports something *other* than what you installed, you are looking at a different
binary - a `panargus` earlier on `PATH`, or a stale prefix. Use the absolute path and find out which
before going on.

## Step 5 - start it

Check **all four** ports first. A port in use is the most common failure, and the two cluster ports
are the ones people forget - a start that fails on 9700 looks exactly like a start that hangs.

```sh
lsof -ti :9000 -ti :8123 -ti :9700 -ti :9800     # any output means something already listens
```

Busy → in interactive mode ask; in default mode move **the whole set** (`9010`/`8133`/`9710`/`9810`,
…), because moving only the client ports is what leaves the next instance colliding on 9700. Say in
the summary which ports you used. Do not kill whatever is already there.

```sh
"$PREFIX/current/bin/panargus" server \
  --path "$PREFIX/data/" \
  --tcp-port 9000 --http-port 8123 \
  --internal-meta-tcp-port 9700 --internal-data-tcp-port 9800 \
  --listen-host 127.0.0.1 \
  --daemon \
  --pidfile "$PREFIX/panargus.pid" \
  --log-file "$PREFIX/logs/panargus.log" \
  --errorlog-file "$PREFIX/logs/panargus.err"
```

Every path must be **absolute**, and `--path` must end in a **trailing slash**. The server appends
the Python package directory to that string rather than joining it as a path, so `--path <prefix>/data`
quietly creates a sibling `<prefix>/datapython/` while `--path <prefix>/data/` keeps it as
`<prefix>/data/python/`, which is where it belongs and what an uninstall then removes.

`--daemon` detaches and writes the pid file; the process under that pid is `clickhouse-watchdog`,
which is correct - it supervises the server.

### Ports

| Port | What | Bound to |
|---|---|---|
| `8123` | HTTP: queries, the console, `/ping` | `--listen-host` (`127.0.0.1` by default) |
| `9000` | the native client protocol | `--listen-host` |
| `9700` | meta plane (Raft) | **`0.0.0.0`, always** - there is no flag to bind it to loopback |
| `9800` | data plane (Raft) | **`0.0.0.0`, always** |

The last two are how nodes talk to each other, and a single-node install still opens them. They are
authenticated by a shared secret that **defaults to `panargus`**, so on a shared or public network
either firewall them or pass `--secret <something>`. Say this in the summary rather than leaving the
person to find it with `lsof`.

## Step 6 - prove it works

Do not report success from the fact that a command returned 0.

```sh
for i in $(seq 1 60); do [ "$(curl -s -m 2 http://127.0.0.1:8123/ping)" = "Ok." ] && break; sleep 1; done
curl -s http://127.0.0.1:8123/ping                                     # Ok.
curl -s "http://127.0.0.1:8123/?query=SELECT+version()"                # must equal $V
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8123/console # 200
```

Then one real round trip. Writes need `POST` - a `GET` is read-only:

```sh
q() { curl -s -X POST http://127.0.0.1:8123/ --data-binary "$1"; }
q "CREATE TABLE IF NOT EXISTS hello (a Int32, b String) ORDER BY a"
q "INSERT INTO hello VALUES (1, 'world')"
for i in $(seq 1 50); do [ "$(q 'SELECT count() FROM hello')" = "1" ] && break; sleep 0.2; done
q "SELECT a, b FROM hello ORDER BY a FORMAT CSV"          # 1,"world"
q "DROP TABLE hello"
```

With the full bundle, prove the thing it is bundled for - one Python UDF, in the embedded
free-threaded interpreter:

```sh
q 'CREATE FUNCTION IF NOT EXISTS answer LANGUAGE PYTHON ARGUMENTS (x UInt8) RETURNS String AS $$
def answer(x):
    return ["42" for _ in x]
$$'
q "SELECT DISTINCT answer(1) FROM numbers(1)"             # 42
q "DROP FUNCTION IF EXISTS answer"
```

**Read the row back in a retry loop, not immediately.** A write is acknowledged when it is durable
and becomes visible to a reader a moment later - about half a second on an idle machine - because it
goes through a replicated log that is applied just behind the acknowledgement. A `SELECT` fired the
instant the `INSERT` returns can legitimately see nothing, and `SETTINGS async_insert=0` does not
change that. Treat "zero rows straight after an insert" as normal and poll; treat "still zero after
ten seconds" as a real failure worth reading the log over.

If the server does not answer within 60 s, do not retry blindly - read `"$PREFIX/logs/panargus.err"`
and the tail of `panargus.log`, and report what they say.

## Step 7 - the summary

Print this, filled in. It is the whole point of the skill: the person should not have to ask a
second question to use what they just installed.

```
Panargus <version> is installed and running.

  Install     <prefix>/current  ->  versions/panargus-<version>-<os>-<arch>
  Data        <prefix>/data
  Logs        <prefix>/logs/panargus.log, panargus.err
  Listening   127.0.0.1:8123 (HTTP, console)   127.0.0.1:9000 (native)   this machine only
              0.0.0.0:9700, 0.0.0.0:9800 (cluster planes, shared secret 'panargus')
  PID         <pid>  (<prefix>/panargus.pid)

  Console     http://127.0.0.1:8123/console
  Query       curl -s -X POST http://127.0.0.1:8123/ --data-binary 'SELECT version()'
  Client      <prefix>/current/bin/panargus client --host 127.0.0.1
  Python      embedded, free-threaded 3.14 - CREATE FUNCTION ... LANGUAGE PYTHON

  Stop        kill $(cat <prefix>/panargus.pid)   (the pid file disappears when it exits)
  Start       <the exact command from Step 5>

Checks passed: checksum, version, /ping, console, a write and a read<, a Python UDF>.
<anything you had to change, e.g. "ports 9010/8133 because 9000 was in use">
<anything you did not do, e.g. "no autostart - it will not come back after a reboot">
```

Say what you skipped. An install that quietly leaves something undone is how someone finds out at
the worst moment.

## Interactive mode

Ask these in **one** message, with the default beside each, and accept "all defaults" as an answer:

1. **Where should it live?** (default `~/.panargus`)
2. **Where should the data live?** (default `<prefix>/data`) - a database grows; point it at a disk
   with room.
3. **Which ports?** (default `9000` native, `8123` HTTP)
4. **Reachable from other machines?** (default **no**, loopback only) - if yes, read them
   [Exposing it](#exposing-it-to-the-network) before doing it.
5. **With the bundled Python?** (default yes) - no makes a ~69 MB download instead of ~110 MB and
   loses Python UDFs and the `Python` table engine.
6. **Start it now, and start it at boot?** (default: start now, no autostart)
7. **Which version?** (default the latest)

Then run Steps 0-7 with their answers. Confirm nothing twice.

## Linux arm64

There is no Linux tarball in the release. Two honest ways to run it:

**The container** (what the release validates):

```sh
docker run -d --name panargus -p 127.0.0.1:8123:8123 -p 127.0.0.1:9000:9000 \
  -v panargus-data:/var/lib/panargus ghcr.io/panargus/panargus:<version>
curl -s http://127.0.0.1:8123/ping
```

**The binary out of the container**, if they want it on the host:

```sh
C=$(docker create ghcr.io/panargus/panargus:<version>)
docker cp "$C:/usr/bin/panargus" ./panargus
docker cp "$C:/usr/share/panargus" ./panargus-python     # only needed for embedded Python
docker rm "$C"
./panargus server --version
```

It is a static-enough binary: it runs on a plain `ubuntu:22.04` with nothing else installed. Point
the server at the Python directory only if they want UDFs; without it everything else still works.

Then Steps 5-7 as above, with `lsof` replaced by `ss -ltn | grep -E '9000|8123'` if `lsof` is absent.

## Stopping it

The pid file is **deleted when the process exits**, so read it once into a variable and wait on
that - a loop that re-reads the file reports a confusing `cat: No such file` the moment it works:

```sh
PID=$(cat "$PREFIX/panargus.pid" 2>/dev/null)
[ -n "$PID" ] || { echo "no pid file at $PREFIX/panargus.pid - is it running?"; exit 1; }
kill "$PID" || { echo "could not signal $PID - check who owns it"; exit 1; }
for i in $(seq 1 30); do kill -0 "$PID" 2>/dev/null || break; sleep 1; done
# the pid file names the watchdog; make sure the server under it let go of every port
for i in $(seq 1 30); do lsof -ti :9000 -ti :8123 -ti :9700 -ti :9800 >/dev/null 2>&1 || break; sleep 1; done
lsof -ti :9000 -ti :8123 -ti :9700 -ti :9800 && echo "still holding ports - find out why before kill -9" || echo stopped
```

**Check that the `kill` actually went somewhere.** An empty `$PID` - a missing pid file, a wrong
prefix, a `cd` that moved underneath you - makes `kill ""` fail silently, and a server nobody
signalled goes on running for days while the person believes they stopped it. That is worth two
lines of guard; I lost two servers to it before adding them.

Then wait for the **ports**, not only the pid: the pid file names the supervising watchdog, which
forwards the signal to the server under it, and a clean shutdown of a loaded node takes a few
seconds - closing connections, stopping the loader, flushing storages. Ten seconds is normal.
Nothing is wrong until the ports are still held well after that, and the install directory should
not be deleted until this reports `stopped`.

## Upgrade

```sh
# Steps 1-4 with the new version (it unpacks beside the old one), then stop it as above, then:
ln -sfn "$PREFIX/versions/panargus-$NEW-Darwin-arm64" "$PREFIX/current"
# Step 5 to start it again, Step 6 to prove it, and say in the summary which version it was before.
```

The data directory is untouched by an upgrade. Keep the previous version directory - rolling back is
pointing `current` at it again and restarting.

## Uninstall

Ask before deleting data, in **both** modes. This is the one place the default mode stops to ask,
because nothing else here destroys anything.

```sh
# stop it first, as above
rm -rf "$PREFIX/versions" "$PREFIX/current" "$PREFIX/logs" "$PREFIX/panargus.pid"
# and only if they said yes:
rm -rf "$PREFIX/data" "$PREFIX/datapython"     # the second only exists if --path was passed without its trailing slash
```

If the prefix is `~/.panargus` and they said yes to the data, `rm -rf ~/.panargus` is the whole
uninstall: nothing was put anywhere else, and no `sudo` was used to put it there.

## Status

```sh
kill -0 $(cat "$PREFIX/panargus.pid" 2>/dev/null) 2>/dev/null && echo running || echo stopped
curl -s http://127.0.0.1:8123/ping
curl -s "http://127.0.0.1:8123/?query=SELECT+version()"
```

## Exposing it to the network

The `default` user has **no password**. Binding to anything but loopback without changing that hands
the database to whoever can reach the port. If the person wants it reachable:

1. Set a password first, over loopback:
   ```sh
   curl -s -X POST http://127.0.0.1:8123/ --data-binary \
     "CREATE USER admin IDENTIFIED BY '<a password they choose>' SETTINGS PROFILE 'default'"
   curl -s -X POST http://127.0.0.1:8123/ --data-binary "GRANT ALL ON *.* TO admin WITH GRANT OPTION"
   ```
2. Restart with `--listen-host 0.0.0.0`.
3. Say in the summary that the port is open to the network and that `default` still has no password -
   locking that down is theirs to decide.

Do not do step 2 without step 1.

## When something is wrong

| What you see | What it means |
|---|---|
| `shasum -c` fails | A truncated or wrong download. Delete it, download again; if it fails twice, stop and report it. |
| Port already in use | Something is on one of 9000/8123/**9700**/**9800** - often an earlier Panargus. `lsof -ti :<port>` names the pid. Move the whole set rather than killing it. |
| Starts, then exits; the log ends in `EADDRINUSE` | A cluster port, almost always: the client ports were moved and 9700/9800 were not. |
| `/ping` never answers | Read `logs/panargus.err`. A missing data directory, a permission error and a port clash all look identical from outside. |
| `--version` disagrees with what you installed | You are running a different binary - an older one on `PATH`, or the wrong prefix. Always use the absolute path under `current/`. |
| A `SELECT` straight after an `INSERT` returns nothing | Expected: a write is visible to readers a moment after it is acknowledged (~0.5 s idle). Poll for it. Only worry past ~10 s. |
| macOS refuses to run the binary | Gatekeeper quarantine, which `gh`/`curl` downloads do not normally set: `xattr -dr com.apple.quarantine "$PREFIX/current"`. |
