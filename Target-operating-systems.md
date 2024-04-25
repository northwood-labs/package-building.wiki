Only non-end-of-life OS releases are considered (e.g., CentOS Linux is dead). We are starting with this list, but will probably expand in the future for things that are reasonably maintainable.

| OS       | Release   | CPUs             | End-of-life date                                  | Package manager |
|----------|-----------|------------------|---------------------------------------------------|-----------------|
| [Alpine] | 3.17      | `amd64`, `arm64` | [2024-11-22](https://endoflife.date/alpine)       | `apk`           |
| [Alpine] | 3.18      | `amd64`, `arm64` | [2025-05-09](https://endoflife.date/alpine)       | `apk`           |
| [Alpine] | 3.19      | `amd64`, `arm64` | [2025-11-01](https://endoflife.date/alpine)       | `apk`           |
| [Amazon] | 2         | `amd64`, `arm64` | [2025-06-30](https://endoflife.date/amazon-linux) | `yum`           |
| [Amazon] | 2023      | `amd64`, `arm64` | [2028-03-15](https://endoflife.date/amazon-linux) | `dnf`           |
| [Ubuntu] | 20.04 LTS | `amd64`, `arm64` | [2025-04-02](https://endoflife.date/ubuntu)       | `apt-get`       |
| [Ubuntu] | 22.04 LTS | `amd64`, `arm64` | [2027-04-01](https://endoflife.date/ubuntu)       | `apt-get`       |
| [Ubuntu] | 24.04 LTS | `amd64`, `arm64` | [2029-04-XX](https://endoflife.date/ubuntu)       | `apt-get`       |

> [!IMPORTANT]
> We will build exclusively for 64-bit ARM (`arm64`) and Intel-compatible (`amd64`) CPU architectures. If you need support for anything outside of those two, you should look elsewhere.

### Possibly in the future

> [!NOTE]
> These are only important for packages compiled from source that are sensitive to which versions of shared C libraries are installed on the current system. Many of the packages we're providing are written in Go or Rust, and will run on any Linux without modification.

* [AlmaLinux](https://hub.docker.com/_/almalinux) (binary compat with RHEL)
* [Debian](https://hub.docker.com/_/debian)
* [Fedora](https://hub.docker.com/_/fedora)

[Alpine]: https://hub.docker.com/_/alpine
[Amazon]: https://hub.docker.com/_/amazonlinux
[Ubuntu]: https://hub.docker.com/_/ubuntu
