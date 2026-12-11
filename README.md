# sslscan-nmap

sslscan with Nmap, Ncat and Nping, for finding the TLS ports of a host and checking them with both sslscan and Nmap's TLS scripts.

This image is the default image of [sslscan](https://github.com/randomcontainers/sslscan) (`ghcr.io/randomcontainers/sslscan:latest`), published under its own name. The contents are the same; the digests differ. It contains sslscan and Nmap, on Ubuntu or Alpine, for `linux/amd64` and `linux/arm64`.

These are unofficial builds, not affiliated with or endorsed by the upstream projects. Report problems with the image in [randomcontainers/sslscan](https://github.com/randomcontainers/sslscan/issues) and problems with a tool itself in that tool's own issue tracker.

## Quick start

```sh
docker run --rm ghcr.io/randomcontainers/sslscan-nmap <host>
```

The examples in the [sslscan README](https://github.com/randomcontainers/sslscan#readme) work with this image too.

## Tags

`<version>` is the sslscan version.

| Tags | Base |
|---|---|
| `latest`, `<version>`, `ubuntu`, `<version>-ubuntu`, `<version>-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<version>-alpine3.24` | Alpine 3.24 |

`latest` and `<version>` are the Ubuntu 26.04 images. The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one.

Only the tags of the sslscan version currently in [sslscan's package.yml](https://github.com/randomcontainers/sslscan/blob/main/package.yml) are rebuilt, exact-version tags included, so pin a digest when you need the same bytes every time. Tags of older versions stay as they were last built. The published tags and their digests are listed on the [package page](https://github.com/orgs/randomcontainers/packages/container/package/sslscan-nmap).

## Platforms

`linux/amd64` and `linux/arm64`, both built natively on GitHub-hosted runners.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. How to get output files owned by you depends on how you run containers:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

## Contents

| Package | License | Repository |
|---|---|---|
| [sslscan](https://github.com/rbsec/sslscan) | `GPL-3.0-or-later WITH cryptsetup-OpenSSL-exception AND Apache-2.0` | [randomcontainers/sslscan](https://github.com/randomcontainers/sslscan) |
| [Nmap](https://nmap.org/) | `LicenseRef-NPSL-0.95 AND BSD-2-Clause AND BSD-2-Clause-Patent AND BSD-3-Clause AND MIT` | [randomcontainers/nmap](https://github.com/randomcontainers/nmap) |

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run. The run uses the shared build workflow of [randomcontainers/ci](https://github.com/randomcontainers/ci), which signs the attestation, so name both repositories:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/sslscan-nmap:latest \
  --repo randomcontainers/sslscan-nmap --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/sslscan-nmap:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/sslscan-nmap
```

Images from `ghcr.io/randomcontainers/sslscan` are built in [randomcontainers/sslscan](https://github.com/randomcontainers/sslscan), so use `randomcontainers/sslscan` in `--repo` and `--certificate-github-workflow-repository`.

## Updates

The images are rebuilt when a new image of a package above is published, for example after an upstream release. They are also rebuilt when the base image changes and at least every 7 days, so distro security fixes reach the current tags. The package repositories describe how each upstream release is picked up.

## Licenses

The image contents are licensed under `GPL-3.0-or-later WITH cryptsetup-OpenSSL-exception AND Apache-2.0 AND LicenseRef-NPSL-0.95 AND BSD-2-Clause AND BSD-2-Clause-Patent AND BSD-3-Clause AND MIT`. The version of each package is in `/usr/local/share/randomcontainers/<package>/version` and its license files are in `/usr/local/share/randomcontainers/<package>/licenses/`.

Corresponding source:

- sslscan: [randomcontainers/sslscan](https://github.com/randomcontainers/sslscan#licenses) has a `v<version>` release with the source of each sslscan version it builds.
- Nmap: [randomcontainers/nmap](https://github.com/randomcontainers/nmap#licenses) has a `v<version>` release with the source of each Nmap version it builds.

Ubuntu and Alpine packages keep their own licenses. The SBOM of each platform image lists them with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/sslscan-nmap:latest --format '{{ json .SBOM }}'
```

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.

## This repository

The files here are generated from the `combos` section of `package.yml` in [randomcontainers/sslscan](https://github.com/randomcontainers/sslscan). Open issues and pull requests there.
