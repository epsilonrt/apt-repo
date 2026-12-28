# apt.epsilonrt.fr

Signed Debian packages for Piduino, published with GitHub Pages at <http://apt.epsilonrt.fr>.
Installation instructions are in [index.html](index.html).

| Path | Content |
|---|---|
| `pool/` | Packages, each stored once |
| `dists/` | Signed indexes, generated: do not edit |
| `conf/suites` | Suites, the pool each one uses, and architectures |
| `conf/armv6` | Packages whose latest armhf version must run on ARMv6 |
| `conf/sources` | Projects whose releases can be imported, with the expected packages |
| `tools/release` | Publishes the latest release of a project |
| `tools/import-release` | Imports the packages of a release into the pool, used by `tools/release` |
| `tools/update-index` | Rebuilds and signs the suites that changed (`--dry-run` to preview) |
| `tools/check-repo` | Checks signatures, checksums, secrets and size |
| `tools/publish` | Runs both, then commits and pushes after confirmation |
| `tools/prune` | Keeps the 3 latest versions of each package (`--dry-run` to preview) |
| `tools/test-install` | Simulates installation against the real Debian indexes |
| `tools/build-keyring` | Builds the `piduino-archive-keyring` package |
| `tools/setup-signing-subkey` | Creates the signing subkey, run once by the maintainer |
| `tools/new-releases` | Lists the releases that are not in the repository yet |
| `tools/export-signing-subkey` | Gives GitHub a copy of the signing subkey |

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

The armhf packages built on Raspbian also run on ARMv6 (Raspberry Pi 1, Zero). They are
listed in `conf/armv6`, so that `tools/check-repo` refuses an ARMv7 build. The other armhf
packages need ARMv7 (Raspberry Pi 2, Zero 2 W or later).

`raspbian/` holds the recipe of the image that builds them: `build-rootfs` makes it,
`check-toolchain` and `build-deb` run in it. The workflow `Raspbian build image`, run by
hand, publishes it as `ghcr.io/epsilonrt/raspbian-build`; projects refer to it by digest.
libmodbus, piduino and mbpoll are built this way.

## Publish a release

Once the release of a project listed in `conf/sources` is on GitHub, with its packages:

    tools/release piduino

It downloads the latest release (or the given tag), checks it, keeps the 3 latest versions,
tests the installation, signs, shows the changes and pushes after confirmation. On any error,
the repository is left as it was. `apt.piduino.org` follows automatically.

For a package that does not come from a release:

    cp mypackage_1.0_arm64.deb pool/bookworm/piduino/arm64/
    tools/test-install
    tools/publish "Add mypackage 1.0"

### From GitHub

Two workflows can do the same work, without the maintainer's machine. They are not active
yet: they will be at the end of March 2027, once users have received the signing subkey.

- `Check for new releases` looks every hour for a new release and starts its import. Its
  schedule does nothing until the repository variable `AUTO_PUBLISH` is `true`.
- `Import a release` imports the packages and tests their installation, then waits for the
  approval of the maintainer before it signs, checks and publishes. Run by hand, it makes a
  dry run by default: a throwaway key signs, and nothing is published.

A rejected or failed import is not started again: run `Import a release` by hand for that.

To activate them: run `tools/export-signing-subkey`, which gives GitHub a copy of the subkey
only, enable the workflow `Check for new releases` if GitHub has disabled it, then set
`AUTO_PUBLISH` to `true`. To go back: set it to `false`, delete the secret
`APT_SIGNING_KEY`, then run `tools/update-index --force` and `tools/publish`.

## Keys

The primary key stays on the maintainer's machine. No private key must ever be committed.
Its fingerprint is `2D0F 19AC B9CC 216E F068  5F9F C6CC 397F 9C94 47B7`.
