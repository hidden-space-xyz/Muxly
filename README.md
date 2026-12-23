<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hidden-space-xyz/hidden-space-xyz/main/assets/dark/hero-muxly.svg" />
    <img src="https://raw.githubusercontent.com/hidden-space-xyz/hidden-space-xyz/main/assets/light/hero-muxly.svg" width="100%" alt="Muxly. Drop a video in a folder and get it converted." />
  </picture>
</p>

<p align="center">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img alt="Intel QSV" src="https://img.shields.io/badge/Intel_QSV-0071C5?style=for-the-badge&logo=intel&logoColor=white" />
  <img alt="NVIDIA NVENC" src="https://img.shields.io/badge/NVIDIA_NVENC-76B900?style=for-the-badge&logo=nvidia&logoColor=white" />
  <img alt="AMD VCE" src="https://img.shields.io/badge/AMD_VCE-000000?style=for-the-badge&logo=amd&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/GPL--3.0-red?style=for-the-badge&logo=gnu&logoColor=white" />
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/hidden-space-xyz/Muxly?style=for-the-badge&label=Release&color=2EA44F&logo=github&logoColor=white" />
  <img alt="CI" src="https://img.shields.io/github/actions/workflow/status/hidden-space-xyz/Muxly/ci.yml?style=for-the-badge&label=CI&logo=githubactions&logoColor=white" />
  <a href="https://github.com/hidden-space-xyz/Muxly/actions/workflows/codeql.yml">
    <img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/hidden-space-xyz/Muxly/codeql.yml?branch=develop&style=for-the-badge&label=CodeQL&logo=github&logoColor=white" />
  </a>
</p>

<p align="center">
  <a href="https://sonarcloud.io/summary/overall?id=hidden-space-xyz_Muxly">
    <img alt="Security" src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fsonarcloud.io%2Fapi%2Fproject_badges%2Fmeasure%3Fproject%3Dhidden-space-xyz_Muxly%26metric%3Dsecurity_rating&query=%2F%2F%2A%5Blocal-name%28%29%3D%27text%27%5D%5Blast%28%29%5D&label=Security&style=for-the-badge&logo=sonarqubecloud&logoColor=white&color=126ED3" />
  </a>
  <a href="https://sonarcloud.io/summary/overall?id=hidden-space-xyz_Muxly">
    <img alt="Reliability" src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fsonarcloud.io%2Fapi%2Fproject_badges%2Fmeasure%3Fproject%3Dhidden-space-xyz_Muxly%26metric%3Dreliability_rating&query=%2F%2F%2A%5Blocal-name%28%29%3D%27text%27%5D%5Blast%28%29%5D&label=Reliability&style=for-the-badge&logo=sonarqubecloud&logoColor=white&color=126ED3" />
  </a>
  <a href="https://sonarcloud.io/summary/overall?id=hidden-space-xyz_Muxly">
    <img alt="Maintainability" src="https://img.shields.io/badge/dynamic/xml?url=https%3A%2F%2Fsonarcloud.io%2Fapi%2Fproject_badges%2Fmeasure%3Fproject%3Dhidden-space-xyz_Muxly%26metric%3Dsqale_rating&query=%2F%2F%2A%5Blocal-name%28%29%3D%27text%27%5D%5Blast%28%29%5D&label=Maintainability&style=for-the-badge&logo=sonarqubecloud&logoColor=white&color=126ED3" />
  </a>
</p>

# 🎬 Muxly

**Muxly watches a folder and converts every new video with HandBrake, on the CPU or on an Intel, NVIDIA or
AMD GPU, writing the result to another folder.**

Copy your videos into one folder and collect the converted files from another. Muxly runs unattended in Docker: it
waits until each copy is complete, converts it with the preset you chose and remembers what it has already done.

## Features

- **Smaller library** — Re-encode recordings and rips with any HandBrake preset, from H.264 to H.265 and AV1
- **Hardware encoding** — Intel QSV, NVIDIA NVENC and AMD VCE are built in; the preset decides which encoder runs
- **Discs too** — ISO images and DVD or Blu-ray folders become a single video of their main title
- **Your own presets** — Use a built-in preset or the ones you exported from the HandBrake desktop app
- **Converted once** — Every video is converted a single time, and again only if it changes
- **Tidy** — Optionally delete each original once it is converted, and the files that are not videos
- **Free and open source** — Forever

## Getting started

Save this as `docker-compose.yml`, with your own folders:

```yaml
services:
  muxly:
    image: ghcr.io/hidden-space-xyz/muxly:latest
    container_name: muxly
    restart: always
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - KILL
      - SETGID
      - SETUID
    security_opt:
      - no-new-privileges:true
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Madrid
      - MUXLY_PRESET=General/Very Fast 1080p30
    volumes:
      - /path/to/config:/config
      - /path/to/input:/watch
      - /path/to/output:/output
```

Then start it and follow its progress:

```bash
docker compose up -d
docker compose logs -f muxly
```

[DEPLOYMENT.md](DEPLOYMENT.md) covers the permissions of the folders, every setting and
[encoding on the GPU](DEPLOYMENT.md#hardware-encoding).

## Usage

| Setting               | What you can do                                                           |
| --------------------- | ------------------------------------------------------------------------- |
| `MUXLY_PRESET`        | Choose any HandBrake preset, for the CPU or the GPU                       |
| `MUXLY_FORMAT`        | Get `mp4` or `mkv` files                                                  |
| `MUXLY_OUTPUT_LAYOUT` | Collect every file in one folder, or keep the subfolders of the originals |
| `MUXLY_SOURCE_ACTION` | Keep each original, or delete it once it is converted                     |
| `MUXLY_OTHER_ACTION`  | Keep the files that are not videos, or delete them                        |

> [!WARNING]
> `MUXLY_OTHER_ACTION=delete` permanently deletes every file in the input folder that Muxly does not convert,
> including audio, images and archives. Read [how to keep some of them](DEPLOYMENT.md#environment-variables)
> before turning it on.

## Security

- **Never overwrites** — Nothing in the output folder is ever overwritten, and your originals stay unless you ask otherwise
- **Runs as your user** — Conversions run as the user you choose, never as root
- **Least privilege** — The Compose file drops every capability the container does not need
- **Nothing exposed** — No web server, no open ports and no telemetry
- **Traceable images** — Every image carries its build provenance and a list of its components

[SECURITY.md](SECURITY.md) explains every measure in detail.

## Technology

| Area         | Built with                                                               |
| ------------ | ------------------------------------------------------------------------ |
| Watcher      | Rust, a single binary with one dependency                                |
| Conversion   | HandBrake compiled from its official release, with x265 and Dolby Vision |
| Hardware     | Intel QSV, NVIDIA NVENC and NVDEC, AMD VCE                               |
| Quality      | Clippy with warnings as errors, CodeQL and SonarQube Cloud analysis      |
| Distribution | Docker image on Ubuntu 26.04 LTS, with build provenance and SBOM         |

## Get involved

- **Improve it** — Report bugs, suggest features, tell us how your GPU performs or, to work on the code, start with [CONTRIBUTING.md](CONTRIBUTING.md)
- **Keep it safe** — Report vulnerabilities privately, as [SECURITY.md](SECURITY.md#reporting-a-vulnerability) describes

## License

Free software, released under the [GNU General Public License v3.0](LICENSE). HandBrake is distributed under the
GNU General Public License v2.0.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hidden-space-xyz/hidden-space-xyz/main/assets/dark/tide-muxly.svg" />
    <img src="https://raw.githubusercontent.com/hidden-space-xyz/hidden-space-xyz/main/assets/light/tide-muxly.svg" width="100%" alt="" />
  </picture>
</p>
