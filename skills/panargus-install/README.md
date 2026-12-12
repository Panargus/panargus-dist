# Install Panargus by asking your agent

`SKILL.md` in this directory is an agent skill: install it once, then one sentence gets Panargus
downloaded, verified, started and checked on your machine. It works the same in Claude Code and in
Codex, because it is one markdown file with no tooling of its own.

It needs the GitHub CLI (`gh`) authenticated as someone with access to `Panargus/Panargus`, because
the releases are private today.

## Install the skill

**Claude Code**

```sh
mkdir -p ~/.claude/skills/panargus-install && \
gh api repos/Panargus/Panargus/contents/skills/panargus-install/SKILL.md \
  -H 'Accept: application/vnd.github.raw' > ~/.claude/skills/panargus-install/SKILL.md
```

**Codex**

```sh
mkdir -p ~/.codex/prompts && \
gh api repos/Panargus/Panargus/contents/skills/panargus-install/SKILL.md \
  -H 'Accept: application/vnd.github.raw' > ~/.codex/prompts/panargus-install.md
```

Working from a clone instead: `cp -r skills/panargus-install ~/.claude/skills/` or
`cp skills/panargus-install/SKILL.md ~/.codex/prompts/panargus-install.md`.

## Use it

Say either of these to the agent:

> Install Panargus on this machine using the panargus-install skill.

> Install Panargus using the panargus-install skill, interactive - ask me about the paths and ports.

The first asks nothing and uses the defaults. The second asks seven questions in one message, then
does the same work with your answers. In Claude Code you can also type `/panargus-install` or
`/panargus-install interactive`; in Codex, `/panargus-install`.

The same skill handles the rest of the life cycle - say what you want:

> Upgrade Panargus to the latest release.      Is Panargus running?      Uninstall Panargus.

## What you end up with

```
~/.panargus/
  current -> versions/panargus-v26.12.4.1-Darwin-arm64
  versions/            every version you have installed; upgrading moves the symlink
  data/                the database - an upgrade does not touch it
  logs/                panargus.log, panargus.err
  panargus.pid
```

A server on `127.0.0.1:8123` (HTTP, and the console at `/console`) and `127.0.0.1:9000` (the native
client protocol), reachable from this machine only, with the bundled free-threaded Python 3.14. No
`sudo`, nothing system-wide, and removing it is removing the directory.

## What it will not do

- **Install on Linux x86-64 or Intel macOS.** Those builds are not in the release; the skill says so
  rather than improvising. Linux arm64 works through the container image.
- **Open the database to the network** without first walking you through setting a password - the
  `default` user does not have one.
- **Start Panargus at boot**, unless you ask. The default install leaves nothing behind in `launchd`
  or `systemd`.
- **Use `sudo`** anywhere.

## Keeping it in step

`SKILL.md` is the only file that matters, and everything in it was run on a real machine against the
released artifacts rather than written from the build tree. When the release layout changes - a new
platform, a public download host, a different archive name - edit `SKILL.md` and re-run it end to
end before committing. A skill that is subtly stale is worse than no skill, because it fails on
somebody else's machine.
