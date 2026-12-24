# Contributing

This guide covers the repository layout, local setup, commands, tests, pull requests and the
[architecture](#architecture); read the latter before changing the image or the watcher. Coding conventions live
in [AGENTS.md](AGENTS.md), the release pipeline in
[.github/workflows/README.md](.github/workflows/README.md), and the runtime configuration in
[DEPLOYMENT.md](DEPLOYMENT.md).

## Repository layout

```text
Muxly/
├── src/
│   ├── main.rs           Polling loop, conversion pipeline and signal handling
│   ├── config.rs         Environment variables and folder checks
│   ├── watch.rs          Folder scan, disc detection, fingerprints and history
│   └── handbrake.rs      HandBrakeCLI invocation, progress, log and preset list
├── rootfs/usr/local/bin/
│   └── entrypoint.sh     Drops to PUID:PGID, joins the GPU groups and logs hardware detection
├── Dockerfile            HandBrake from source, the watcher and the runtime image
└── .github/              CI, image publishing and CodeQL
```

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with BuildKit, for the image
- A stable Rust toolchain, only to work on the watcher outside Docker

## Local setup

```bash
git clone https://github.com/hidden-space-xyz/Muxly.git
cd Muxly
docker build -t muxly .
```

HandBrake is compiled from source, so the first build takes a while. Two build arguments change what goes in:

| Build argument             | Default | Effect                                                                          |
| -------------------------- | ------- | ------------------------------------------------------------------------------- |
| `HANDBRAKE_ENABLE_LIBDOVI` | `1`     | `0` drops Dolby Vision support                                                  |
| `HANDBRAKE_ENABLE_FDK_AAC` | `0`     | `1` adds the fdk-aac encoder, whose license makes the image non-redistributable |

```bash
docker build --build-arg HANDBRAKE_ENABLE_LIBDOVI=0 -t muxly .
```

Outside Docker the binary needs `HandBrakeCLI` on `PATH` and the fixed folders `/watch`, `/output` and
`/config`.

## Commands

| Command                                              | Purpose                                   |
| ---------------------------------------------------- | ----------------------------------------- |
| `docker build -t muxly .`                            | Build the image                           |
| `cargo build --release`                              | Build the watcher                         |
| `cargo clippy --all-targets --locked -- -D warnings` | Lint the watcher, with warnings as errors |
| `cargo fmt`                                          | Format the code                           |
| `docker run --rm muxly HandBrakeCLI --preset-list`   | List the presets of the image you built   |

## Tests

There are no automated tests yet: the gate checks formatting, lints and builds the watcher. Try your change by
running the image you built on real folders. Reports from GPUs and drivers not tested yet are especially useful.

## Pull requests

Branch from `develop` and open the pull request against it; `master` only receives release merges. CI runs only
on pushes to `master`, so pull requests and `develop` are checked locally (only CodeQL also scans pushes to
`develop`); see [.github/workflows/README.md](.github/workflows/README.md).

Before opening a pull request:

1. Run the [local gate](#local-gate).
2. Update the owning document when behavior, configuration, architecture or security changes.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`, and so on); the
   commit types decide the [next release version](.github/workflows/README.md#versioning).

### Local gate

CI checks the watcher with the Rust toolchain Ubuntu 26.04 packages, the same one the image builds with. These are
its local equivalents:

```bash
cargo fmt --check
cargo clippy --all-targets --locked -- -D warnings
cargo build --release --locked
docker build -t muxly .
```

## Architecture

### Image (`Dockerfile`, `rootfs/`)

Three stages on `ubuntu:26.04`, after the `# syntax=docker/dockerfile:1` directive:

1. `build` compiles HandBrake (`--disable-gtk --enable-x265 --enable-qsv --enable-nvenc --enable-nvdec --enable-vce`) into `/out` (`clang` is a build dependency because NVDEC makes FFmpeg require `cuda_llvm`), then derives its runtime apt packages by running `ldd` on `HandBrakeCLI` and mapping each library to its package with `dpkg -S` into `/runtime-packages.txt`. There is no hand-maintained runtime package list.
2. `muxly` builds the Rust binary with Ubuntu's packaged `cargo` (`--locked`), so the toolchain is whatever Ubuntu 26.04 ships, not rustup.
3. `runtime` upgrades the packages of the base image, installs those packages plus the Intel media driver, copies `/out`, the binary and `rootfs/`, and fails the build if `ldd` reports a missing library. NVENC, NVDEC and VCE load the vendor driver libraries at runtime, so they add no packages: the NVIDIA Container Toolkit mounts NVIDIA's (the image sets `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility`), and AMD's proprietary AMF runtime is not included.

`tini -g` is PID 1 and runs `rootfs/usr/local/bin/entrypoint.sh`, which exits with an error unless it runs as root, sets umask `0022`, drops to `PUID:PGID` with `setpriv` (adding the group of every device under `/dev/dri`), chowns `/config`, warns about render nodes that user cannot open, sets `HOME` to `/config`, logs HandBrake's own hardware detection (the `nvenc`/`nvdec`/`vcn`/`qsv` lines `HandBrakeCLI --version` prints to stderr) and execs `muxly`. The README's Compose example drops every capability and adds back only `CHOWN`, `DAC_OVERRIDE` (chowning `/config` entries owned by another user, even `0700` ones), `SETUID`/`SETGID` (`setpriv`) and `KILL` (without it, `tini` as root cannot forward `SIGTERM` to the `PUID` process and dies with `Operation not permitted`); it was verified end to end with `no-new-privileges`. Keep that list in step with the entrypoint.

### Binary (`src/`)

- `config.rs`: `Config` holds the fixed folders and the `MUXLY_*` variables; `choice()` parses the two-valued ones case-insensitively, the first value being the default. `MUXLY_OTHER_EXCEPTIONS` is split on commas and whitespace, lowercased and stripped of a leading `.`; `is_exception` matches each entry against the end of the file name after a `.`, so `rar` covers `x.part1.rar` and `tar.gz` works. `check_paths` checks that `/watch` and `/output` exist and probes writability of `/output`, and of `/watch` when sources or other files are deleted.
- `main.rs`: single-threaded polling loop. Each pass `poll` first deletes, with `MUXLY_OTHER_ACTION=delete`, the stable non-video files that are not exceptions (a failed deletion is logged once, through `Tracker::block`), then converts at most one stable candidate; after a conversion the loop rescans at once, otherwise it sleeps `SCAN_INTERVAL` (10 s). Existing outputs are never overwritten: a candidate whose target exists is skipped without being recorded (warned once, through `Tracker::block`) and converted once the name is free; if the target appears during the encode, the result is discarded the same way. `output_name` keeps the path relative to `/watch` with `mirror` and only the file or disc folder name with `flat` (the default), so same-named videos in different folders wait for each other. HandBrake writes to `/output/.muxly-tmp/<fingerprint>.<ext>` and the result is moved into place (rename, falling back to copy + delete across filesystems). If the source changed during the encode, the result is discarded and not recorded, so it is converted again. After success, with `delete`, the source is removed. Every deletion, of a source or of another file, is followed by `remove_empty_parents`, which removes the parent folders it left empty up to `/watch`; folders that were already empty are left alone. SIGINT/SIGTERM are caught through a raw `extern "C" signal` binding (no `libc` crate) that sets the `STOP` flag; loops check `stop_requested()` and the HandBrake child is killed. The `info!`/`warn!`/`error!` macros are defined at the top of `main.rs`, before the `mod` declarations, so the submodules can use them.
- `watch.rs`: `scan` walks `/watch` recursively into a `Scan` with the videos (files with an extension in `EXTENSIONS`, oldest mtime first) and, only when other files are deleted, every other regular file (symbolic links and special files are never collected). Names starting with `.` are skipped, which hides `.muxly-tmp`, the writability probes and other tools' temporary files. A folder containing `VIDEO_TS` or `BDMV` is a single candidate (a disc) whose size and mtime are aggregated recursively, and is never walked, so its files are never treated as other files. A candidate's fingerprint is FNV-1a over path, size and mtime; `History` is the append-only `history.tsv` (`<fingerprint hex>\t<done|failed>\t<path>`), and any fingerprint in it is skipped, so a file is retried only if it changes or its line is deleted. `Tracker` keeps in memory how long each candidate or other file has been unchanged (`STABLE_TIME`, 10 s) and which ones were already warned about (waiting for a free output name, or failing to be deleted).
- `handbrake.rs`: runs `HandBrakeCLI --json -i … -o … --main-feature --preset … --format av_<mp4|mkv>`, importing `/config/presets.json` when present. A reader thread extracts the `Progress: { … }` JSON blocks from stdout; stderr is appended to `logs/handbrake.log`, rotated to `.log.1` above 20 MiB. An encode succeeds only if the exit status is success, `WorkDone.Error` is 0 and the output is non-empty. At startup the preset is validated against the parsed `--preset-list` output (as `Category/Name` or just `Name`); validation is skipped if parsing finds no presets.

The only crate dependency is `serde_json`.
