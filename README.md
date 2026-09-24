# MinIO image used by Althaeion

This repository publishes one container image, unmodified:

- **Image:** `ghcr.io/althaeion/minio:RELEASE.2025-09-07T16-13-09Z`
- **What it is:** the official MinIO server image, release `RELEASE.2025-09-07T16-13-09Z`
  (commit `32d8e5209f029a1fb7235308ab32253bface1001`), built by MinIO on Red Hat UBI 9 Micro.
  Nothing was added, removed or rebuilt.

## Why it exists

Althaeion runs several open-source tools on the user's own computer, and some of them store files
in MinIO. MinIO stopped serving its images to anonymous users, first on Docker Hub and then on
quay.io. A new Althaeion installation could no longer download the image, and those tools could not
start. This copy keeps the exact image Althaeion was tested with available to anyone, without an
account.

## How it is published

The image was exported from a machine that had pulled it from quay.io (image id
`69b2ec208575`, manifest digests `sha256:14cea493…` and `sha256:a1a8bd4a…`) and attached to the
`source-image` release of this repository. The `publish` workflow loads that archive and pushes it
to the GitHub Container Registry. Layers are recompressed on push, so the registry digest differs;
the files inside the image are the same.

## License

MinIO is licensed under the GNU Affero General Public License v3.0. The corresponding source for
this binary is the MinIO repository at commit `32d8e5209f029a1fb7235308ab32253bface1001`
(tag `RELEASE.2025-09-07T16-13-09Z`): https://github.com/minio/minio.

The base image is Red Hat Universal Base Image 9 Micro, which Red Hat allows to be redistributed
under the UBI End User License Agreement.
