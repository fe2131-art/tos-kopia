# Kopia for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Kopia](https://github.com/kopia/kopia) — a fast, encrypted,
deduplicated backup tool: it runs a repository server on the NAS,
Kopia clients on the user's computers connect to it and back up to
the NAS, and snapshot sources inside the container can also be taken
from the web UI — for TerraMaster NAS devices running TOS 7.0+.

Single container. Packaged from the official Kopia Docker image on
Docker Hub, `kopia/kopia:0.23.1` (Apache License 2.0). The server
boots with no repository configured and the user creates one from
the web UI (Create Repository, Filesystem, path `/repository`) — no
CLI step and no config file is needed. The default web UI login is
`admin` / `kopia` (a package-chosen default, not an upstream one);
change it immediately after first login (see the listing text for
details). The repository password is always the user's own, chosen
in the web UI at creation time, and is persisted for automatic
reconnects after restarts.

## Package contents

The submitted package (`kopia-fe2131art.tar.gz`, attached to
this repository's Releases) follows the TOS 7 Application
Development Guide, Chapter 9 (Docker Development) and contains
exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `kopia-fe2131art.lang` | Multilingual listing text (26 languages) |
| `kopia-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`kopia/kopia:0.23.1` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a curl probe of
the server's own `/` page with the default login (the image is
Ubuntu-based and ships curl).

Web UI port: **18111** (host) → 51515 (container). The package mounts
four subdirectories of the TOS data folder: `config/` (server config
and the persisted repository password), `cache/` (content cache),
`logs/` (server and content logs) and `repository/` (the encrypted
backup repository itself). The image runs as root by design (no User
in the image config) and the entrypoint is the kopia binary itself,
so the compose sets no `user:` field.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/kopia/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
