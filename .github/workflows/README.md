# GitHub Actions workflow

Muxly ships through a single gated flow that ends in a container image published to GitHub Container Registry:

```text
push to master
  -> formatting, lints and release build of the watcher
  -> Conventional Commits version resolution
  -> image with build provenance and SBOM
  -> GitHub Container Registry, tag and GitHub Release
```

The entry point is [`ci.yml`](ci.yml). It is the only workflow that publishes and calls
[`docker-publish.yml`](docker-publish.yml) as a reusable workflow, so a release cannot run when validation fails.
It runs only on pushes to `master`, never on pull requests or `develop`. Runs are serialized without cancelling
one in progress. [`codeql.yml`](codeql.yml) runs on its own and does not gate publishing.

## Quality gate

The `quality` job runs in an `ubuntu:26.04` container with Ubuntu's `cargo`, `rust-clippy` and `rustfmt`, the same
toolchain the image builds with. It runs `cargo fmt --check`,
`cargo clippy --all-targets --locked -- -D warnings` and `cargo build --release --locked`. There are no tests yet.

## CodeQL

Pushes to `develop` or `master` that change `src/`, `Cargo.toml`, `Cargo.lock` or the workflow itself start CodeQL,
which is independent of CI and does not gate publishing. A newer push to the same branch cancels the scan in
progress. Findings never fail the run; review them in the repository's code scanning alerts or in the
`codeql-sarif-rust` workflow artifact, retained for 7 days. The Rust analysis uses the build-free mode.

## Versioning

[`release-version.mjs`](../scripts/release-version.mjs) finds the highest stable `vX.Y.Z` tag (or `0.0.0`) and
inspects every commit after it. The highest applicable Conventional Commit change wins:

| Commit           | Version change |
| ---------------- | -------------- |
| `type!:`         | major          |
| `feat:`          | minor          |
| any other commit | patch          |

Any other commit includes `fix`, `perf`, `refactor`, `docs`, `chore`, merge commits and non-conventional subjects,
so every merge or commit that reaches `master` publishes a release. Only with no new commit since that tag, as in a
rerun of the released commit, is nothing built. The previous tag must be an ancestor of `HEAD`, so rerunning an old
commit cannot move `latest` backwards.

## Container publication

For a new version, [`docker-publish.yml`](docker-publish.yml) builds the image for linux/amd64 with provenance and
SBOM and pushes it to `ghcr.io/hidden-space-xyz/muxly:<X.Y.Z>`. Only after the push succeeds and the version is
rechecked does the last job promote it to `latest` and create the `vX.Y.Z` tag and GitHub release.

## Dependency updates

Dependencies are updated by hand: crates in `Cargo.toml`, GitHub Actions in the workflows, the Ubuntu base image,
and HandBrake through `ARG HANDBRAKE_VERSION` in the `Dockerfile`. There is no Dependabot or Renovate.

## Cutting a release

1. Merge normal work into `develop` using Conventional Commits.
2. Merge `develop` into `master`.
3. The workflow validates the exact `master` commit and publishes a new version for every merge or
   commit that reaches `master`.

There is no version file to raise: `Cargo.toml` has none, so the crate is `0.0.0`.
