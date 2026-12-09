<h1 align="center">build-docker</h1>

<p align="center">
  <strong>A GitHub Action that builds a container image and pushes it to ghcr.io in one step, instead of wiring QEMU, Buildx, login, tags and cache around docker/build-push-action. Signing and scanning are there when you ask for them.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/build-docker/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/build-docker/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/build-docker/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/build-docker?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/build-docker?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/build-docker"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="https://github.com/marketplace/actions/docker-build-plus"><img alt="GitHub Marketplace" src="https://img.shields.io/badge/marketplace-docker--build--plus-2088FF?logo=github&logoColor=white&style=flat-square"></a>
  <a href="action.yml"><img alt="Composite action" src="https://img.shields.io/badge/action-composite-2088FF?logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="#inputs"><img alt="Default platforms linux/amd64 and linux/arm64" src="https://img.shields.io/badge/default%20platforms-amd64%20%7C%20arm64-2496ED?logo=docker&logoColor=white&style=flat-square"></a>
</p>

`docker/build-push-action` builds and pushes, but a real pipeline needs more around it: QEMU for
the foreign architecture, Buildx, a registry login, tag rules, a cache, and then cosign, an SBOM
and a vulnerability scan as further steps. This action runs that chain as one `uses:` line, with
defaults that suit a multi-architecture image on ghcr.io:

- It builds for `linux/amd64` and `linux/arm64`, caches in the GitHub Actions cache, and pushes.
- It checks out the repository and logs in to ghcr.io with the workflow's token.
- It tags the image with `docker/metadata-action`.
- Signing, SBOM, Docker Scout and Kubescape are all off until you turn them on.

## Quick start

Add this job to a workflow. It builds the `Dockerfile` at the root of the repository and pushes
`ghcr.io/<owner>/<repo>`:

```yaml
name: image

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: meysam81/build-docker@v<version>
        with:
          image-name: ghcr.io/${{ github.repository }}
```

`image-name` is the only input you must set. There is no separate checkout step, because the
action does it. Replace `v<version>` with a [release](https://github.com/meysam81/build-docker/releases)
tag, or with a full commit SHA and the version in a trailing comment, which Renovate and Dependabot
keep current. A tag can be moved; a SHA cannot.

Without `metadata-tags`, the image gets the tags `docker/metadata-action` picks for the event (the
branch name on a push to a branch, the tag on a tag push, `pr-<number>` on a pull request). To set
your own, pass its [tag rules](https://github.com/docker/metadata-action#tags-input):

```yaml
with:
  image-name: ghcr.io/${{ github.repository }}
  metadata-tags: |
    type=semver,pattern={{version}}
    type=sha
```

## Sign and scan

This job signs the image with cosign, attaches an SBOM and provenance, scans it with Docker Scout
and Kubescape, and sends the Kubescape results to GitHub code scanning:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write # cosign keyless signing
      packages: write
      security-events: write # kubescape-upload-sarif
    steps:
      - id: image
        uses: meysam81/build-docker@v<version>
        with:
          image-name: ghcr.io/${{ github.repository }}
          cosign: true
          sbom: true
          provenance: mode=max
          scout-cves: true
          dockerhub-username: ${{ vars.DOCKERHUB_USERNAME }}
          dockerhub-password: ${{ secrets.DOCKERHUB_TOKEN }}
          kubescape: true
          kubescape-upload-sarif: true
      - run: echo "pushed ${{ steps.image.outputs.image-name }}@${{ steps.image.outputs.digest }}"
```

What each switch does:

- `cosign` signs `image-name@digest` without a long-lived key (it uses the job's OIDC token, so the
  job needs `id-token: write`). If `image-name` has several lines, only the first is signed.
- `sbom` and `provenance` are passed to `docker/build-push-action`. `provenance` is empty by
  default, which keeps that action's own default.
- `scout-cves` runs Docker Scout on the image, writes a summary to the job and uploads the SARIF
  file as an artifact. `scout-compare` compares the image with `image-name:latest`, and
  `scout-comment-pr` posts that comparison on the pull request. Docker Scout needs a Docker Hub
  login, so pass `dockerhub-username` and `dockerhub-password` (the action only logs in to Docker
  Hub when both are set).
- `kubescape` scans the pushed image by digest (the first `image-name` line), so it needs
  `push: true`. For a private image, pass `registry-username` and `registry-password` so Kubescape
  can pull it.

The Kubescape steps are set to `continue-on-error`, so a Kubescape finding or failure never fails
the job.

## Inputs

All inputs are optional except `image-name`. Booleans are strings: write `true` or `false`.

| Input                    | Default                    | Meaning                                                                                 |
| ------------------------ | -------------------------- | --------------------------------------------------------------------------------------- |
| `image-name`             | required                   | Image name with registry path. Several lines are allowed; the first is signed.          |
| `build-args`             | `""`                       | Build arguments, one `KEY=value` per line.                                              |
| `cache-from`             | `type=gha`                 | Build cache source.                                                                     |
| `cache-to`               | `type=gha,mode=max`        | Build cache destination.                                                                |
| `checkout`               | `true`                     | Check out the repository first. Set `false` if an earlier step already did.             |
| `context`                | `.`                        | Build context.                                                                          |
| `cosign`                 | `false`                    | Install cosign and sign the image.                                                      |
| `dockerfile`             | `""`                       | Path to the Dockerfile. Empty means `Dockerfile` in the context.                        |
| `dockerhub-username`     | `""`                       | Docker Hub username. With the password, enables the Docker Hub login (Scout needs it).  |
| `dockerhub-password`     | `""`                       | Docker Hub password or token.                                                           |
| `github-token`           | `${{ github.token }}`      | Token for the ghcr.io login and for Scout's PR comment.                                 |
| `image-extra-tags`       | `""`                       | Extra full image references to push, one per line.                                      |
| `image-target`           | `""`                       | Target stage of a multi-stage Dockerfile.                                               |
| `kubescape`              | `false`                    | Scan the pushed image with Kubescape.                                                   |
| `kubescape-upload-sarif` | `false`                    | Upload the Kubescape SARIF to code scanning (needs `security-events: write`).           |
| `metadata-tags`          | `""`                       | Tag rules for `docker/metadata-action`. Empty uses its defaults.                        |
| `persist-credentials`    | `true`                     | Leave the token in the checkout's git config. Set `false` if no later step pushes.      |
| `platforms`              | `linux/amd64,linux/arm64`  | Platforms to build for.                                                                 |
| `pre-build-commands`     | `""`                       | Bash commands to run before the build. They run as written: pass only trusted text.     |
| `provenance`             | `""`                       | Provenance attestation, for example `mode=max`. Empty keeps the build action's default. |
| `pull`                   | `false`                    | Always pull the base image.                                                             |
| `push`                   | `true`                     | Push the image (needs `packages: write` on ghcr.io).                                    |
| `ref`                    | `""`                       | Ref to check out. Empty means the event's default.                                      |
| `registry-password`      | `""`                       | Password Kubescape uses to pull the image.                                              |
| `registry-username`      | `""`                       | Username Kubescape uses to pull the image.                                              |
| `repository`             | `${{ github.repository }}` | Repository to check out.                                                                |
| `runner`                 | `ubuntu-latest`            | Does nothing. The job's `runs-on` decides where this runs.                              |
| `sbom`                   | `false`                    | Attach an SBOM attestation to the image.                                                |
| `scout-comment-pr`       | `false`                    | Post the `scout-compare` result as a pull request comment.                              |
| `scout-compare`          | `false`                    | Compare the image with `image-name:latest` using Docker Scout.                          |
| `scout-cves`             | `false`                    | Scan the image for fixed medium, high and critical CVEs with Docker Scout.              |
| `setup-qemu`             | `true`                     | Set up QEMU. See below. On `main` but not in a release yet.                             |
| `submodules`             | `""`                       | Submodules to check out (`true` or `recursive`). Empty skips them.                      |

`setup-qemu: "false"` skips the QEMU step. It is safe when the Dockerfile cross-compiles (its
stages start `FROM --platform=$BUILDPLATFORM`) or when `platforms` is only the runner's own
platform. Otherwise a `RUN` in a foreign-platform stage fails with `exec format error` instead of
emulating.

## Outputs

| Output       | Meaning                                                         |
| ------------ | --------------------------------------------------------------- |
| `digest`     | Digest of the pushed image.                                     |
| `image-name` | The first line of `image-name`, trimmed (the one cosign signs). |
| `imageid`    | ID of the built image.                                          |
| `metadata`   | Build result metadata, as JSON.                                 |

## Registries and pinning

The action logs in to ghcr.io with `github-token` and to Docker Hub when both Docker Hub inputs are
set. It does not log in to any other registry: add your own `docker/login-action` step before this
one if you push elsewhere.

Every action it uses is pinned to a commit SHA, and the QEMU (`tonistiigi/binfmt`) and BuildKit
(`moby/buildkit`) images are pinned by digest. Renovate moves the pins. The Kubescape action is
pinned to a commit on its `main` branch, because it has no recent release.

## Security

Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache-2.0](LICENSE).

---

If build-docker saved you from writing this pipeline again, a
[star](https://github.com/meysam81/build-docker) helps other people find it.
