# etcd

[中文版本](./README.cn.md)

Distributed reliable key-value store for the most critical data of a distributed system

[![x-cmd/install — etcd Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/etcd.svg)](https://x-cmd.com/install/etcd)

## Install

```sh
x install etcd
```

## Code insight

Total: **183,286** lines of code across **1202** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 169,615 | 27,077 | 25,724 | 1097 |
| Json | 5,063 | 0 | 0 | 27 |
| Sh | 3,047 | 1,135 | 729 | 59 |
| Jsonnet | 1,667 | 14 | 14 | 10 |
| Svg | 1,394 | 7 | 0 | 9 |

## OpenSSF Scorecard

Overall score: **7 / 10**

Lowest-scoring checks:

- **Dangerous-Workflow** (0/10) — dangerous workflow patterns detected
- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **Signed-Releases** (0/10) — Project has not signed or included provenance with any releases.

## Source

- **Upstream**: <https://github.com/etcd-io/etcd>
- **Homepage**: <https://etcd.io>
- **License**: Apache-2.0

## Release

- **Latest**: `v3.7.5` (2026-12-16)
- **Last commit**: 2026-12-22
- **Assets in release**: 8

## Popularity

- **Stars**: 52,834 · **Forks**: 10,705 · **Open issues**: 7,443 · **Contributors**: 1,020

## Totals (cumulative)

- **Releases**: 304 · **Merged PRs**: 10903 · **Open PRs**: 418 · **Closed issues**: 7224 · **Open issues**: 219 · **Commits**: 25558

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-23 | 3 | 79 | 116 | 6 | 39 | 87 |
| last60d | 2026-10-24 | 6 | 157 | 187 | 40 | 89 | 211 |
| 90d | 2026-09-24 | 9 | 217 | 230 | 58 | 107 | 305 |
| last180d | 2026-06-26 | 18 | 403 | 310 | 88 | 152 | 577 |
| 360d | 2025-12-28 | 35 | 840 | 387 | 188 | 168 | 1383 |
| last720d | 2025-01-02 | 63 | 1880 | 407 | 507 | 194 | 3287 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [etcd-v3.7.5-darwin-amd64.zip](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-darwin-amd64.zip) | 23.4 MiB | `native/darwin/x64` |
| [etcd-v3.7.5-darwin-arm64.zip](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-darwin-arm64.zip) | 21.9 MiB | `native/darwin/arm64` |
| [etcd-v3.7.5-linux-amd64.tar.gz](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-linux-amd64.tar.gz) | 22.9 MiB | `native/linux/x64` |
| [etcd-v3.7.5-linux-arm64.tar.gz](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-linux-arm64.tar.gz) | 21.0 MiB | `native/linux/arm64` |
| [etcd-v3.7.5-linux-ppc64le.tar.gz](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-linux-ppc64le.tar.gz) | 21.1 MiB | `native/unknown` |
| [etcd-v3.7.5-linux-s390x.tar.gz](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-linux-s390x.tar.gz) | 22.6 MiB | `native/unknown` |
| [etcd-v3.7.5-windows-amd64.zip](https://github.com/etcd-io/etcd/releases/download/v3.7.5/etcd-v3.7.5-windows-amd64.zip) | 23.4 MiB | `native/win/x64` |
| [SHA256SUMS](https://github.com/etcd-io/etcd/releases/download/v3.7.5/SHA256SUMS) | 676 B | `other` |

## Distribution status

Reported by **168** distros on [repology.org](https://repology.org/project/etcd). **17** are ✅ on the latest upstream release, **128** are ⚠️ on an older version.

| Distro | Version | Status |
|--------|---------|--------|
| Debian unstable | `3.5.30` | ⚠️ outdated |
| Debian 14 | `3.5.30` | ⚠️ outdated |
| Debian 13 | `3.5.16` | ⚠️ outdated |
| Ubuntu 26.04 LTS | `3.5.16` | ⚠️ outdated |
| Ubuntu 24.04 LTS | `3.4.30` | ⚠️ outdated |
| Arch | `3.7.5` | ✅ latest |
| Homebrew | `3.7.5` | ✅ latest |
| Nix unstable | `3.7.4` | ⚠️ outdated |
| Void | `3.7.1` | ⚠️ outdated |
| Alpine edge | `3.7.5` | ✅ latest |
| openSUSE Tumbleweed | `3.7.5` | ✅ latest |

## Improve this data

Install metadata for etcd lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `etcd` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/etcd.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261223.yml` · 2026-12-23T05:54:42Z._
