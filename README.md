# apt.epsilonrt.fr

Signed Debian packages for Piduino, published with GitHub Pages at <http://apt.epsilonrt.fr>.
Installation instructions are in [index.html](index.html).

| Path | Content |
|---|---|
| `pool/` | Packages, each stored once |
| `dists/` | Signed indexes, generated: do not edit |
| `conf/suites` | Suites, the pool each one uses, and architectures |
| `conf/armv6` | Packages whose latest armhf version must run on ARMv6 |
| `tools/update-index` | Rebuilds and signs the suites that changed (`--dry-run` to preview) |
| `tools/check-repo` | Checks signatures, checksums, secrets and size |
| `tools/publish` | Runs both, then commits and pushes after confirmation |
| `tools/prune` | Keeps the 3 latest versions of each package (`--dry-run` to preview) |
| `tools/test-install` | Simulates installation against the real Debian indexes |
| `tools/build-keyring` | Builds the `piduino-archive-keyring` package |
| `tools/setup-signing-subkey` | Creates the signing subkey, run once by the maintainer |

## Two names, one repository

This repository is served as `apt.epsilonrt.fr`. The former name, `apt.piduino.org`, has the
same content: it is served by [apt-mirror](https://github.com/epsilonrt/apt-mirror), because
GitHub Pages accepts one domain per site. Each deployment updates it automatically, there is
nothing to do there.

## Supported suites

Two Debian releases are published: old (`bookworm`) and current (`trixie`).
Packages are built on the old one, and both suites share the `bookworm` pool.
`trixie` has no `armhf`: the 64-bit `time_t` transition requires a separate build.

When a new Debian release comes out, the current one becomes the old one: build the
packages on it, then update `conf/suites`.

The armhf packages currently need ARMv7 (Raspberry Pi 2, Zero 2 W or later). Packages
rebuilt on Raspbian also run on ARMv6 (Raspberry Pi 1, Zero): list them in `conf/armv6`
so that `tools/check-repo` refuses an ARMv7 build.

## Publish a package

    cp mypackage_1.0_arm64.deb pool/bookworm/piduino/arm64/
    tools/test-install
    tools/publish "Add mypackage 1.0"

The primary key stays on the maintainer's machine. No private key must ever be committed.
Its fingerprint is `2D0F 19AC B9CC 216E F068  5F9F C6CC 397F 9C94 47B7`.
