# goteleport-build

GitHub Actions pipeline that builds [Teleport](https://github.com/gravitational/teleport)
(Community Edition) from unmodified upstream sources, on every tag.

> **Unofficial** build, not affiliated with Gravitational, Inc. The pipeline and the
> binaries and images it produces are licensed under the **GNU AGPLv3**
> (see [License](#license)).

## Usage

Push a tag to this repository with **the same name as an upstream tag**:

```bash
git tag -a v18.11.10 -m "Build Teleport v18.11.10"
git push origin v18.11.10
```

The workflow [`.github/workflows/build-teleport.yml`](.github/workflows/build-teleport.yml)
runs these jobs:

| Job | Purpose |
| --- | --- |
| **prepare** | Checks that the tag exists in `gravitational/teleport`. |
| **build-linux** (amd64, arm64) | `make -C build.assets release-<arch>` on native runners, inside the official buildboxes (CentOS 7 for broad glibc compatibility, FIDO2/PIV, BPF, RDP client, web UI). |
| **build-windows** | `make -C build.assets release-windows-unsigned` (mingw cross-compilation in the official Ubuntu buildbox): `tsh.exe`, `tctl.exe`, `tbot.exe`. Optional Authenticode signing. |
| **docker** (teleport, tbot) | Multi-arch distroless images built from the Linux binaries ([`docker/Dockerfile`](docker/Dockerfile)). |
| **operator** | `teleport-operator` image built from source with the upstream Dockerfile (`integrations/operator/Dockerfile.gha`). |
| **event-handler** | `teleport-event-handler` (audit event export to Fluentd) for Linux and macOS, plus its image, using the upstream Makefile and Dockerfile (`integrations/event-handler`). |
| **release** | GitHub Release with all archives, their `.sha256` files and `SHA256SUMS`. |

The macOS client (`tsh`) is built by a separate workflow,
[`.github/workflows/build-macos.yml`](.github/workflows/build-macos.yml), triggered by
the same tag. It adds its archives to the same release (creating it if the main build
has not finished yet). macOS runners are sometimes unavailable: a failure there never
blocks the main build, and the workflow can be re-run on its own.

You can also run the workflow manually (*Actions* tab → *Build Teleport* →
*Run workflow*) with an upstream tag. No release is created in that case.

## Artifacts

| File | Contents |
| --- | --- |
| `teleport-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport`, `tctl`, `tsh`, `tbot`, `fdpass-teleport`, `teleport-update`, `install` script, examples |
| `teleport-vX.Y.Z-linux-amd64-centos7-bin.tar.gz` | copy of the amd64 archive (upstream naming) |
| `teleport-update-vX.Y.Z-linux-{amd64,arm64}-bin.tar.gz` | `teleport-update` only |
| `tsh-vX.Y.Z-darwin-{arm64,amd64,universal}-bin.tar.gz` | `tsh` for macOS (unsigned) |
| `teleport-vX.Y.Z-windows-amd64-bin.zip` | `tsh.exe`, `tctl.exe`, `tbot.exe` |
| `teleport-event-handler-vX.Y.Z-{linux,darwin}-{amd64,arm64}-bin.tar.gz` | `teleport-event-handler` |

Every archive includes the AGPLv3 license text (`LICENSE`).

## Docker images (linux/amd64, linux/arm64)

| Image | Use |
| --- | --- |
| `ghcr.io/<owner>/teleport` | auth, proxy and agents (`teleport-cluster`, `teleport-kube-agent` charts) |
| `ghcr.io/<owner>/tbot` | Machine ID (`tbot` chart) |
| `ghcr.io/<owner>/teleport-operator` | Kubernetes operator (`teleport-cluster`, `operator.enabled=true`) |
| `ghcr.io/<owner>/teleport-plugin-event-handler` | Event handler (`teleport-plugin-event-handler` chart) |

Tags: `X.Y.Z`, plus `X.Y` and `X` for stable versions (pre-releases such as `-rc.1`
only get the full tag; there is no `latest`).

Helm example:

```bash
helm install teleport teleport/teleport-cluster --version 18.11.10 \
  --set image=ghcr.io/<owner>/teleport \
  --set operator.enabled=true \
  --set operator.image=ghcr.io/<owner>/teleport-operator
```

```bash
helm install tbot teleport/tbot --version 18.11.10 \
  --set image=ghcr.io/<owner>/tbot
```

## Configuration

- **GHCR**: images are pushed with `GITHUB_TOKEN`; nothing to configure. Each package
  is private after its first publication; change its visibility in the package
  settings if needed (otherwise use an `imagePullSecrets` on the Kubernetes side).
- **Optional secrets**:

  | Secret | Effect |
  | --- | --- |
  | `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_PUBLIC_KEY_B64`, `TELEPORT_UPDATE_ARTIFACT_SIGNATURE_BACKUP_PUBLIC_KEY_B64` | Public keys embedded in `teleport-update` to verify update artifacts. Without them, the build uses `TELEPORT_UPDATE_DEV_BUILD=1`. |
  | `WINDOWS_SIGNING_CERT_PFX_B64` (+ `WINDOWS_SIGNING_CERT_PASSWORD` if the PFX has one) | Code-signing certificate (base64-encoded PFX) used to sign the `.exe` files. Without it, Windows binaries are unsigned (SmartScreen will warn). |

## Limitations

- No Enterprise edition: the `e` submodule is private.
- No Teleport Connect.
- macOS: only `tsh` is built (no server, no `tctl`/`tbot`). It needs the macOS SDK
  (Objective-C code linked against Apple frameworks), so it runs on a macOS runner;
  it cannot be cross-compiled from Linux. The binary is not signed or notarized (no
  Apple certificate): Gatekeeper blocks it until the quarantine attribute is removed
  (`xattr -d com.apple.quarantine tsh`). It is not packaged as an app bundle, so
  Touch ID is not available; hardware security keys (FIDO2) work.
- The arm64 job uses the `ubuntu-24.04-arm` runner. For a private repository, check
  that your GitHub plan gives access to arm64 runners.
- Automatic updates (`teleport-update`, `kube-agent-updater`) download Gravitational's
  official binaries by default: disable them or point them to your own hosting.
- A build takes roughly 30 to 60 minutes per architecture.

## Supported Teleport versions

Teleport has no "LTS" designation. Gravitational ships one major version per year and
provides security support for the current and previous major versions, 24 months
each (see [Upcoming Releases](https://goteleport.com/docs/upcoming-releases/)).
Upgrades cannot skip a major version (16 → 17 → 18).

## License

This repository (workflow, Dockerfile, scripts) is licensed under the
**GNU Affero General Public License v3.0 or later**: see [`LICENSE`](LICENSE).

The binaries and images produced by this pipeline are compiled from the Teleport
source code, itself licensed under the AGPLv3 (the `api/` module is Apache 2.0).
They are therefore distributed under the **AGPLv3**. The corresponding source code
for each release is the upstream tag with the same name,
`https://github.com/gravitational/teleport/tree/<tag>`, unmodified.

They are **not** covered by the "Teleport Community Edition License", which only
applies to binaries distributed by Gravitational. Upstream archives normally ship
`LICENSE-community`; this pipeline replaces it with the AGPLv3 text.

"Teleport" is a trademark of Gravitational, Inc.; this project is neither affiliated
with nor endorsed by Gravitational.
