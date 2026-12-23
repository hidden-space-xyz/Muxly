# Security Policy

## Reporting a vulnerability

Report security issues privately through **Security → Advisories → Report a vulnerability** in the GitHub
repository. Do not open a public issue. Include the affected version or commit, impact, reproduction steps
and any suggested mitigation. Fixes are published in a new release, so only the
[latest one](https://github.com/hidden-space-xyz/Muxly/releases/latest) is supported. Report flaws in the
conversion itself to [HandBrake](https://github.com/HandBrake/HandBrake).

## Security model

Muxly listens on no port and makes no network request of its own: its only inputs are the environment variables
and the files in `/watch` and `/config`. Whoever can write to those folders decides what is converted, so give
that access only to people you trust.

### Privileges

- The container starts as root only to prepare itself: it takes ownership of `/config` and switches to
  `PUID:PGID`. The watcher and HandBrake run as that user, with no other groups than those of the GPU devices
  under `/dev/dri`; only `tini`, the first process, stays as root
- The Compose file of the [README](README.md#getting-started) drops every capability and adds back only `CHOWN`
  and `DAC_OVERRIDE` (taking ownership of `/config`), `SETUID` and `SETGID` (switching user) and `KILL`
  (forwarding `docker stop`), and sets `no-new-privileges`

### Files

- Nothing in `/output` is ever overwritten, and nothing is deleted from `/watch` unless
  `MUXLY_SOURCE_ACTION=delete` or `MUXLY_OTHER_ACTION=delete` asks for it
- A symbolic link with a video extension is followed, so it can make Muxly read any file of the container that
  `PUID:PGID` can read. Mount only the folders Muxly needs
- HandBrake decodes the videos, and a malicious file could exploit a flaw in its decoders. The privileges above
  limit what such a file could reach; keep the image up to date

### Release integrity

Every image is published with its build provenance and a software bill of materials (SBOM). Inspect them with
Docker:

```bash
docker buildx imagetools inspect ghcr.io/hidden-space-xyz/muxly:latest --format '{{ json .Provenance }}'
docker buildx imagetools inspect ghcr.io/hidden-space-xyz/muxly:latest --format '{{ json .SBOM }}'
```
