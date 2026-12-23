# Deployment

Muxly is distributed as a Docker image on GitHub Container Registry (GHCR). [README.md](README.md#getting-started)
has the Compose file to start from; this guide covers its permissions, settings and GPU encoders.

## Container requirements

The container must start as root, so don't set `user:`: it switches to `PUID:PGID` by itself. The added
capabilities are only what that needs: taking ownership of `/config`, switching user, and letting `tini`
forward `docker stop` to the watcher.

| Volume    | Contents                  | Permissions for `PUID:PGID`                                |
| --------- | ------------------------- | ---------------------------------------------------------- |
| `/config` | Presets, history and logs | Muxly takes ownership of it                                |
| `/watch`  | Videos to convert         | Readable; writable when sources or other files are deleted |
| `/output` | Converted videos          | Writable                                                   |

`/watch` and `/output` must exist before the container starts.

## Environment variables

| Variable                 | Values              | Default                     | Effect                                                                       |
| ------------------------ | ------------------- | --------------------------- | ---------------------------------------------------------------------------- |
| `PUID` / `PGID`          | User and group IDs  | `1000`                      | User and group Muxly runs as; the groups of the `/dev/dri` devices are added |
| `TZ`                     | IANA time zone      | `Etc/UTC`                   | Container time zone, used by the timestamps in `logs/handbrake.log`          |
| `MUXLY_PRESET`           | `<category>/<name>` | `General/Very Fast 1080p30` | HandBrake preset, given with its category or by its name alone               |
| `MUXLY_FORMAT`           | `mp4`, `mkv`        | `mp4`                       | Container format of the converted files                                      |
| `MUXLY_OUTPUT_LAYOUT`    | `flat`, `mirror`    | `flat`                      | `mirror` keeps the subfolders of `/watch` in `/output`; `flat` drops them    |
| `MUXLY_SOURCE_ACTION`    | `keep`, `delete`    | `keep`                      | What happens to the original after a successful conversion                   |
| `MUXLY_OTHER_ACTION`     | `keep`, `delete`    | `keep`                      | What happens to the files under `/watch` that are not videos                 |
| `MUXLY_OTHER_EXCEPTIONS` | Extension list      | None                        | Extensions kept by `MUXLY_OTHER_ACTION=delete`, such as `srt,rar,7z`         |

The preset is checked at startup, and Muxly refuses to start with one that doesn't exist. List them with:

```bash
docker run --rm ghcr.io/hidden-space-xyz/muxly HandBrakeCLI --preset-list
```

> [!WARNING]
> `MUXLY_OTHER_ACTION=delete` permanently deletes every file under `/watch` that Muxly does not convert,
> including audio, images and archives, unless its extension is in `MUXLY_OTHER_EXCEPTIONS`. Exceptions are
> separated by commas or spaces, ignore case and match the end of the name, so `rar` also keeps
> `movie.part1.rar` and `tar.gz` works. An unfinished download with its own extension, such as `.part`, is
> deleted too if it stops changing for 10 seconds; add it to the exceptions if that can happen.

### Files in `/config`

| File                 | Purpose                                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------- |
| `presets.json`       | Optional presets exported from the HandBrake desktop app, available to `MUXLY_PRESET`        |
| `history.tsv`        | Videos already processed, `done` or `failed`. Delete a line to convert that video again      |
| `logs/handbrake.log` | HandBrake's output for every conversion, rotated to `handbrake.log.1` once it exceeds 20 MiB |

> [!NOTE]
> A failed conversion is not retried by itself: check `logs/handbrake.log`, then delete its line from
> `history.tsv` or replace the file.

## How it works

- **Scan** — Every 10 seconds Muxly looks for videos under `/watch` (`mkv mp4 m4v avi mov wmv flv webm ts m2ts mts mpg mpeg vob ogv 3gp iso`), oldest first. Names starting with `.` are ignored
- **Discs** — ISO images and folders containing `VIDEO_TS` or `BDMV` are treated as one disc, and only their main title is converted
- **Wait** — A video is picked up once its size and modification time have stayed the same for 10 seconds
- **Convert** — One video at a time, with the new extension, straight into `/output`, or under the same relative path with `MUXLY_OUTPUT_LAYOUT=mirror`. HandBrake writes into a hidden `/output/.muxly-tmp` folder and the finished file is moved into place
- **Never overwrite** — If the output file already exists, the video waits in `/watch` until that name is free. With the flat layout, videos with the same name in different folders take turns this way
- **Retry on change** — A video that changes while it is being converted is converted again from scratch
- **Record** — The result is written to `history.tsv`. A video in the history is skipped until it changes, or until you delete its line
- **Clean up** — With `MUXLY_SOURCE_ACTION=delete`, the original is removed after a successful conversion. With `MUXLY_OTHER_ACTION=delete`, every other file under `/watch` is removed once it has stayed the same for 10 seconds, except the extensions in `MUXLY_OTHER_EXCEPTIONS`, hidden files, symbolic links and the contents of discs. The folders either one leaves empty are removed too, up to `/watch`

On `docker stop`, the conversion in progress is cancelled and its partial file is discarded; it starts over on
the next run.

## Hardware encoding

HandBrake chooses the encoder from the preset, so encoding on the GPU only takes a preset that uses it (the
`Hardware` category, or your own in `presets.json`) and access to the device:

| Encoder      | Example preset               | The container needs                  |
| ------------ | ---------------------------- | ------------------------------------ |
| Intel QSV    | `Hardware/H.265 QSV 1080p`   | `/dev/dri`                           |
| NVIDIA NVENC | `Hardware/H.265 NVENC 1080p` | NVIDIA Container Toolkit on the host |
| AMD VCE      | `Hardware/H.265 VCN 1080p`   | `/dev/dri` and AMD's AMF runtime     |

At startup the log shows what HandBrake detected; AMD appears as `vcn`:

```text
[init] nvenc: version 13.1 is available
[init] nvdec: is available
[init] vcn: not available on this system
[init] qsv: not available on this system
```

### Intel QSV

Add the device to the `muxly` service:

```yaml
devices:
  - /dev/dri:/dev/dri
```

Works on 11th generation Intel processors or later and on Intel Arc, with the drivers Ubuntu packages.

### NVIDIA NVENC

With the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
installed on the host, reserve the GPU in the `muxly` service:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

With `docker run`, use `--gpus all`. The image sets `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility`, so the
toolkit mounts the driver's encoding and decoding libraries.

### AMD VCE

Add the device to the `muxly` service:

```yaml
devices:
  - /dev/dri:/dev/dri
```

> [!WARNING]
> On Linux, HandBrake reaches the AMD encoder through AMF, which needs AMD's proprietary AMF runtime
> (`libamfrt64.so.1`). Ubuntu does not package it, so the image does not include it, and VCE presets fail
> without it.

## Upgrading

The Compose file follows `latest`, which every
[release](.github/workflows/README.md#container-publication) updates. Upgrade with:

```bash
docker compose pull
docker compose up -d
```

The history and the presets live in `/config`, so nothing is converted twice. A conversion in progress is
cancelled and starts over with the new version.
