## Alpine Linux

> [!TIP]
> Some packages rely on a stable Node.js installation. We recommend [node:alpine](https://hub.docker.com/_/node) Docker images.

Install repository:

```bash
curl -Lf https://nwlabs-381491855445-package-builder.s3.amazonaws.com/installer/alpine.sh | sh
```

List available packages:

```bash

```

List all available versions of all packages:

```bash

```

## Ubuntu

> [!TIP]
> Some packages rely on a stable Node.js installation. We recommend [nodesource/distributions](https://github.com/nodesource/distributions#debian-and-ubuntu-based-distributions).

Install repository:

```bash
apt-get -y update && apt-get -y install wget
wget -q -O - https://nwlabs-381491855445-package-builder.s3.amazonaws.com/installer/ubuntu.sh | bash
```

List available packages:

```bash
wget -q -O - https://nwlabs-381491855445-package-builder.s3.amazonaws.com/apt/dists/$(lsb_release -cs)/main/binary-amd64/Packages |\
    grep -i -P "^(Package|Version):" | \
    tr '\n' ' ' | \
    sed -r 's,Package:\s((\w|-)+)\sVersion:\s([0-9a-z._~\-]+)\s?,\1 \3\n,g'
```

## Amazon Linux 2

> [!CAUTION]
> We leverage [GoReleaser] and [nFPM] to build our packages. Although the packages are GPG-signed, they are signed in a way that Amazon Linux 2 is too old to support. (Support for sub-key signing wasn't added to `rpm` until v4.12.x.) As a result, we've disabled GPG signature validation for Amazon Linux 2.

> [!TIP]
> Some packages rely on a stable Node.js installation. We recommend [nodesource/distributions](https://github.com/nodesource/distributions#enterprise-linux-based-distributions).

Install repository:

```bash
curl -Lf https://nwlabs-381491855445-package-builder.s3.amazonaws.com/installer/amzn-2.sh | bash
```

List available packages:

```bash
yum list | grep -i northwood-labs
```

List all available versions of all packages:

```bash
yum list --showduplicates | grep -i northwood-labs
```

## Amazon Linux 2023

> [!TIP]
> Some packages rely on a stable Node.js installation. We recommend [nodesource/distributions](https://github.com/nodesource/distributions#enterprise-linux-based-distributions).

Install repository:

```bash
curl -Lf https://nwlabs-381491855445-package-builder.s3.amazonaws.com/installer/amzn-2023.sh | bash
```

List available packages:

```bash
dnf list | grep -i northwood-labs
```

List all available versions of all packages:

```bash
dnf list --showduplicates | grep -i northwood-labs
```

[GoReleaser]: https://goreleaser.com/pro/
[nFPM]: https://nfpm.goreleaser.com
