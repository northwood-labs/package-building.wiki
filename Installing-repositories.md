## Alpine Linux

## Ubuntu

Install repository:

```bash
# Prerequisites
apt-get -y update
apt-get -y install --no-install-recommends \
    apt-utils \
    ca-certificates \
    gnupg2 \
    lsb-release \
    software-properties-common \
    ;

# Add the signing public key
gpg --keyserver hkps://keys.openpgp.org \
    --receive-keys 2C1A348F6149F5AC21D9DCB68D4B026D3C7658F0 2>/dev/null
gpg --output /etc/apt/trusted.gpg.d/northwood-labs.asc \
    --armor \
    --export 2C1A348F6149F5AC21D9DCB68D4B026D3C7658F0

# Add the definition
mkdir -p /etc/apt/sources.list.d
cat << EOF > /etc/apt/sources.list.d/northwood-labs.list
deb https://nwlabs-381491855445-package-builder.s3.amazonaws.com/apt $(lsb_release -cs) main
EOF

# Update the package index
apt-get clean && apt-get autoclean && apt-get -y update
```

## Amazon Linux 2

Install repository:

```bash
# Prerequisites
yum -y update

# Add the signing public key
rpm --import https://nwlabs-381491855445-package-builder.s3.amazonaws.com/signing.key.asc
rpm --import https://nwlabs-381491855445-package-builder.s3.amazonaws.com/amazon-ssm-agent-exp20250217.asc

# Add the definition
cat << EOF > /etc/yum.repos.d/northwood-labs.repo
[northwood-labs-amzn2]
name="Northwood Labs: Amazon Linux 2 Packages"
baseurl=https://nwlabs-381491855445-package-builder.s3.amazonaws.com/rpm/amazonlinux/2/\$basearch/
enabled=1
gpgcheck=1
gpgkey=https://nwlabs-381491855445-package-builder.s3.amazonaws.com/signing.key.asc
priority=1
check_obsoletes=1
skip_if_unavailable=1
EOF

# Update the package index
yum clean all && rm -rf /var/cache/yum && yum -y update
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

Install repository:

```bash
# Prerequisites
dnf -y update

# Add the signing public key
rpm --import https://nwlabs-381491855445-package-builder.s3.amazonaws.com/signing.key.asc
rpm --import https://nwlabs-381491855445-package-builder.s3.amazonaws.com/amazon-ssm-agent-exp20250217.asc

# Add the definition
cat << EOF > /etc/yum.repos.d/northwood-labs.repo
[northwood-labs-amzn2023]
name="Northwood Labs: Amazon Linux 2023 Packages"
baseurl=https://nwlabs-381491855445-package-builder.s3.amazonaws.com/rpm/amazonlinux/2023/\$basearch/
enabled=1
gpgcheck=1
gpgkey=https://nwlabs-381491855445-package-builder.s3.amazonaws.com/signing.key.asc
priority=1
check_obsoletes=1
skip_if_unavailable=1
EOF

# Update the package index
dnf clean all && rm -rf /var/cache/dnf && dnf -y update
```

List available packages:

```bash
dnf list | grep -i northwood-labs
```

List all available versions of all packages:

```bash
dnf list --showduplicates | grep -i northwood-labs
```
