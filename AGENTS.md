# Repository Guidelines

## Project Structure & Module Organization

Muxly is a Docker image that watches a folder and converts every new video with `HandBrakeCLI`. It has two parts: a `Dockerfile` that compiles HandBrake from source on Ubuntu 26.04 with the Intel QSV, NVIDIA NVENC/NVDEC and AMD VCE hardware encoders, and a small Rust binary (`src/`) that does the watching. No GPU vendor is the default: the preset chooses the encoder, and `DEPLOYMENT.md` documents each vendor on equal terms. Read the document that owns the area you are changing, and update it in the same change:

- `README.md`: what Muxly offers its users.
- `DEPLOYMENT.md`: the container requirements, the table of environment variables and defaults, how it works and the GPU encoders. Keep it in sync when configuration changes.
- `CONTRIBUTING.md`: local setup, commands, pull requests and the [architecture](CONTRIBUTING.md#architecture) of the image and the binary. Read the latter before changing either.
- `SECURITY.md`: vulnerability reporting, privileges and file safety.
- `.github/workflows/README.md`: quality gate, versioning and releases.

## Build, Test, and Development Commands

- `cargo build --release` builds the watcher.
- `cargo clippy --all-targets --locked -- -D warnings` lints it.
- `cargo fmt --check` verifies formatting.
- `docker build -t muxly .` builds the image. It compiles HandBrake from source, so it is slow. Build options: `--build-arg HANDBRAKE_ENABLE_LIBDOVI=0` drops Dolby Vision; `--build-arg HANDBRAKE_ENABLE_FDK_AAC=1` adds fdk-aac, whose license makes the image non-redistributable.
- `docker run --rm muxly HandBrakeCLI --preset-list` lists the presets.

Running the binary outside Docker needs `HandBrakeCLI` on `PATH` (startup fails without it, because it lists presets first) and the fixed folders `/watch`, `/output` (writable) and `/config`; their paths are not configurable.

The configuration is deliberately minimal: `PUID`, `PGID`, `TZ`, `MUXLY_PRESET`, `MUXLY_FORMAT` (`mp4`/`mkv`), `MUXLY_OUTPUT_LAYOUT` (`flat`/`mirror`), `MUXLY_SOURCE_ACTION` (`keep`/`delete`), `MUXLY_OTHER_ACTION` (`keep`/`delete`) and `MUXLY_OTHER_EXCEPTIONS` (extension list), plus the optional `/config/presets.json`. Scan interval, stability time, processed extensions and umask are constants.

## Coding Style & Naming Conventions

Code, log messages, error strings and documentation are in English. The documentation follows the structure of the other `hidden-space-xyz` projects, with Prettier-aligned tables. `.gitattributes` forces LF on every file; `entrypoint.sh` must keep LF endings to run in the container.

SonarQube Cloud (project `hidden-space-xyz_Muxly`) analyzes `master` automatically and has no open issues; keep it that way. `apt-get install` always uses `--no-install-recommends`, `curl` downloads use `--proto '=https' --tlsv1.2`, shell tests use `[[`, and `release-version.mjs` runs `/usr/bin/git` rather than relying on `PATH`. The one accepted issue is S6471 (the image starts as root), which the entrypoint needs.

## Testing Guidelines

There are no tests yet; once they exist, `cargo test <name>` runs a single one.

## Commit & Pull Request Guidelines

Use Conventional Commits. Work lands on `develop` and `master` only receives release merges; every merge or commit that reaches `master` publishes a release. Run the local gate in `CONTRIBUTING.md` before requesting review.

## Security & Configuration

The README's Compose example drops every capability and adds back only the ones the entrypoint needs; keep that list, and its explanation in `SECURITY.md`, in step with the entrypoint.

Dependencies are updated by hand: crates, GitHub Actions, the Ubuntu base image and HandBrake (`ARG HANDBRAKE_VERSION` in the `Dockerfile`). There is no Dependabot or Renovate, and none should be added. The third-party `docker/*` actions are pinned to the full commit SHA of a release, without a version comment (`git ls-remote --tags https://github.com/docker/<action>` resolves a tag); `actions/*` and `github/*` keep their major tags.
