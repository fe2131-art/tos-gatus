# Gatus for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for [Gatus](https://github.com/TwiN/gatus) —
a developer-oriented status page and health monitoring service — for
TerraMaster NAS devices running TOS 7.0+.

Gatus is a developer-oriented status page and health monitoring service for your TerraMaster NAS. It checks endpoints (HTTP, DNS, ICMP, TCP, certificate and domain expiry) on a schedule and shows their status, response time and history on a web page. Packaged from the official Gatus Docker image (Apache-2.0 license). No authentication is set up by default, and the shipped configuration monitors the upstream demo endpoints with status history kept in memory, so history resets on restart.

## Package contents

The submitted package (`gatus-fe2131art.tar.gz`, attached to this repository's
Releases) follows the TOS 7 Application Development Guide, Chapter 9
(Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `gatus-fe2131art.lang` | Multilingual listing text (26 languages) |
| `gatus-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`twinproduction/gatus:v5.38.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image is built `FROM
scratch` with no user set, so it runs as root by default; it mounts no
volumes and ships no healthcheck. No volume is mounted on purpose: the
image ships its default configuration at `/config/config.yaml` (the
upstream demo endpoints), and binding an empty TOS data folder over
`/config` would hide that file and the server would exit, because it
refuses to start without a configuration file. Status history is kept in
memory by the upstream default, so it resets on restart; custom endpoints
and persistent history need a user-supplied config.yaml with a database,
as the upstream docs describe.

Web UI port: **18096** (host) → 8080 (container). The `/health` endpoint
reports `{"status":"UP"}` when the server is running.

Separate packages are provided per architecture (the only difference is the
`platform` field in `config.ini`, as required by the TOS Developer Platform):

- `gatus_x86_64.tar.gz` — for x86_64 TNAS models
- `gatus_aarch64.tar.gz` — for ARM64 TNAS models (requires the TOS
  built-in Docker Manager / DockerEngine app)

Both packages pass the official `TOSAppSelfTestingTool` v1.0.3-beta
specification check (`-c`) with "check passed" (29/29 rules, 0 warnings).

## First run

1. Install **DockerEngine** from the TOS App Center (required dependency).
2. Install this app from the App Center and open it.
3. The status page shows the shipped demo endpoints. To monitor your own
   endpoints with persistent history, supply your own `config.yaml` with
   a database, as described in the upstream documentation at
   https://gatus.io/.

## Building the package

```bash
python3 build_packages.py --app gatus --publisher "<your registered developer name>"
```

This regenerates `dist/gatus/<platform>/gatus-fe2131art.tar.gz`
(plus `.sha256`) from the sources in `src/`. The publisher string must
match the developer name registered on the
[TOS Developer Platform](https://developer.terra-master.com).

## Support

Questions and issues about **this package** (not the upstream project):
please open an issue in this repository.

Upstream project: https://github.com/TwiN/gatus

## License & attribution

Gatus is developed by TwiN and contributors and is licensed under the
**Apache License 2.0**. The full upstream license text is included in
this repository as `upstream-LICENSE.txt`; the upstream source code is
available at https://github.com/TwiN/gatus.

This repository contains only the TOS packaging files (metadata, listing
text, icon, compose configuration and the build script), provided under
the MIT License as well. "Gatus" is the name of the upstream
open-source project; this package is a community packaging of it for
TerraMaster TOS and is not an official Gatus project release.
