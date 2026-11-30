<div align="center">

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/libracoder/kiri/main/brand/logo/kiri-horizontal-dark.svg">
    <img src="https://raw.githubusercontent.com/libracoder/kiri/main/brand/logo/kiri-horizontal-light.svg" alt="Kiri" width="300">
  </picture>
</p>

<h1>Kiri：适用于 macOS、Windows 和 Linux 的小巧、快速的容器运行时</h1>

<p>Docker Desktop 启动慢，空闲时也很重。Kiri 是用 Rust 编写的轻量替代方案。它运行你的 Docker 镜像，并与你已经在用的 <code>docker</code> CLI、Compose 和 buildx 配合工作。</p>

<p align="center">
  <a href="https://github.com/libracoder/kiri/actions/workflows/ui-tests.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/libracoder/kiri/ui-tests.yml?branch=main&style=for-the-badge&label=CI" alt="CI 状态"></a>
  <a href="https://github.com/libracoder/kiri/releases/latest"><img src="https://img.shields.io/github/v/release/libracoder/kiri?style=for-the-badge&label=release&color=2f6feb" alt="最新版本"></a>
  <a href="https://github.com/libracoder/kiri/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue.svg?style=for-the-badge" alt="Apache 2.0 许可证"></a>
  <a href="https://discord.gg/K5A8wuqcC"><img src="https://img.shields.io/badge/Discord-Join%20Us-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/libracoder/kiri/tree/main/crates/kiri/src/ui/lang"><img src="https://img.shields.io/badge/languages-42-2ea043?style=for-the-badge" alt="42 种语言"></a>
</p>

<p align="center">
  <strong>
    <a href="#快速开始">快速开始</a> ·
    <a href="https://docs.runkiri.com">文档</a> ·
    <a href="https://github.com/libracoder/kiri/blob/main/docs/features.md">功能特性</a> ·
    <a href="https://runkiri.com/releases/">下载</a> ·
    <a href="https://github.com/libracoder/kiri/blob/main/SECURITY.md">安全</a>
  </strong>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/libracoder/kiri/main/docs/images/kiri-window.png" alt="Kiri 窗口：按 Compose 项目分组的容器，显示状态、端口、本地域名与占用大小" width="900">
</p>

</div>

---

## 开始之前

请确保你具备以下条件之一：

- macOS 14 或更高版本，Apple 芯片或 Intel
- Windows 10 或 11，并启用 WSL 2，x86-64 或 Arm
- Linux（Ubuntu、Fedora 等）

## 第 1 步：安装并启动 Kiri

macOS，使用 Homebrew：

```bash
brew install --cask libracoder/kiri/kiri
```

或下载适合你系统的安装包：

| 平台 | 获取方式 |
|----------|--------|
| macOS 14+（Apple 芯片或 Intel） | 从 [runkiri.com/releases](https://runkiri.com/releases/) 下载 `.dmg`，或 `brew install --cask libracoder/kiri/kiri` |
| Windows 10 和 11（x86-64 或 Arm，通过 WSL 2） | 从 [runkiri.com/releases](https://runkiri.com/releases/) 下载 `.msi` |
| Linux（Ubuntu、Fedora 等） | 从 [runkiri.com/releases](https://runkiri.com/releases/) 下载 `.deb` 或 `.rpm` |

首次打开 Kiri 时，它会设置一个名为 `kiri` 的 Docker context。Kiri 会自动更新，并在安装每个新版本前先校验其签名。

然后运行你的第一个容器：

```bash
docker --context kiri run --rm alpine echo hello
```

---

## 目录

- [开始之前](#开始之前)
- [安装并启动 Kiri](#第-1-步安装并启动-kiri)
- [为什么选择 Kiri？](#为什么选择-kiri)
- [快速开始](#快速开始)
- [功能特性](#功能特性)
- [Docker 命令](#docker-命令)
- [性能数据](#性能数据)
- [对比](#对比)
- [工作原理](#工作原理)
- [文档](#文档)
- [路线图](#路线图)
- [社区](#社区)
- [安全](#安全)
- [许可证](#许可证)

---

## 为什么选择 Kiri？

Kiri 在一个精简的 Linux 虚拟机中运行容器（在 Linux 上则直接运行于宿主机内核），
并实现 Docker Engine API，因此你的工具都能照常工作。名字来自伊博语单词
*ntakịrị*，意为“小”。

- **快速**：通过 Docker API 启动并退出一个容器约需 2.5 ms，比 Docker Desktop 快约 80 倍。
- **轻量**：虚拟机空闲 60 秒后休眠，守护进程常驻内存约 15 MB，唤醒约需 0.15 秒。
- **兼容**：支持 `docker`、Compose、buildx、`docker login`，并可通过 Rosetta 运行 amd64 镜像。
- **本地域名**：`http://<name>.kiri.local`，并由 Kiri 自带的证书颁发机构提供 HTTPS。
- **不止容器**：一条命令启动 Kubernetes 集群，还可创建 Linux 机器。
- **原生窗口**：管理容器、镜像、卷和网络，并提供菜单栏入口。
- **多语言**：窗口提供 42 种语言，在 macOS、Windows 和 Linux 上均可使用。

---

## 快速开始

```sh
docker --context kiri run --rm alpine echo hello
docker --context kiri compose up -d
kiri k8s start                      # 以 `kiri` kubectl context 启动单节点 Kubernetes
kiri machine create dev --distro ubuntu && kiri machine shell dev
kiri import                         # 从 OrbStack 或 Docker Desktop 迁移镜像、卷和容器
```

Docker 的命令也可以作为 `kiri` 命令使用（`kiri run`、`kiri ps`、
`kiri compose up` 等），并且始终指向 Kiri。

---

## 功能特性

| 领域 | 你可以得到 |
|------|--------------|
| **容器** | 完整的生命周期：`run`、`exec`、`logs`、`attach`、`stop`、`kill`、`restart`、`pause`、`update`、`stats`、`top`、`diff`、`export`、`commit`，以及双向的 `cp`。记录在守护进程重启后依然保留。 |
| **限制与安全** | `--memory`、`--cpus`、`--pids-limit`、`--shm-size`。Docker 的默认 capabilities 与默认 seccomp 过滤器，`--cap-add`/`--cap-drop`、`--privileged`、`--read-only`、`no-new-privileges`。 |
| **网络** | 默认网桥、支持按名称和别名解析 DNS 的用户网络、用于 TCP 与 UDP 的 `-p`/`-P`、`--network host\|none\|container:<name>`、IPAM（`--subnet`、`--gateway`、`--ip`）、IPv6、`host.docker.internal`。 |
| **本地域名** | 每个容器都有 `http://<name>.kiri.local`，Compose 则为 `<service>.<project>.kiri.local`，并由 Kiri 自带的证书颁发机构提供 HTTPS。 |
| **存储** | 具名与匿名卷、宿主机路径的绑定挂载、`--tmpfs`、`--mount`。 |
| **镜像** | `pull`、`push`、`tag`、`save`、`load`、`history`、`search`，支持 `docker login` 凭据。在 Apple 芯片上，amd64 镜像通过 Rosetta 运行。 |
| **构建** | 通过 BuildKit 支持 `docker build` 与 `buildx build`，空闲时停止。 |
| **Compose** | `up`、`down`、`ps`、`logs`、`exec`、多网络、事件。项目会在窗口中分组显示。 |
| **Kubernetes** | `kiri k8s start`：单节点 k3s 集群，约 20 秒就绪，注册为 `kiri` kubectl context。LoadBalancer 服务发布在 `localhost` 上。 |
| **Linux 机器** | `kiri machine create dev --distro ubuntu`：使用你的用户、sudo 和相同路径的家目录，需要时还可启用 systemd。 |
| **分享** | `kiri share 3000` 把本地端口或容器发布到互联网。 |
| **USB 设备（测试版）** | 把串口适配器、Zigbee 网关或开发板交给容器使用。 |
| **内存** | 气球机制在运行时归还闲置内存，虚拟机空闲 60 秒后休眠。 |
| **窗口** | 容器、镜像、卷和网络，每个容器都有实时日志、命令行和文件。菜单栏入口显示正在运行的内容。 |
| **导入** | `kiri import` 从 OrbStack 或 Docker Desktop 迁移镜像、卷和容器。 |
| **更新** | Kiri 在校验每个版本的 SHA-256 和签名后自动更新。 |

每个参数与已知问题见 **[docs/features.md](https://github.com/libracoder/kiri/blob/main/docs/features.md)**。

---

## Docker 命令

Kiri 实现 Docker Engine API，因此你已有的 `docker` CLI 可以直接对它工作。
只需选择一次 context，其他都不用改：

```bash
docker context use kiri
```

| 领域 | 可用命令 |
|------|--------------------|
| 容器 | `run` `create` `start` `stop` `kill` `restart` `rm` `exec` `logs` `attach` `wait` `rename` `pause` `unpause` `update` `stats` `top` `diff` `export` `commit` `cp` `ps` `inspect` `container prune` |
| 镜像 | `pull` `push` `tag` `images` `rmi` `save` `load` `history` `search` `login` `image prune` |
| 构建 | `build` `buildx build` |
| 网络 | `network create` `ls` `rm` `inspect` `connect` `disconnect` |
| 卷 | `volume create` `ls` `rm` `inspect` `prune` |
| Compose | `compose up` `down` `ps` `logs` `exec` |
| 系统 | `system df` `events` `info` `version` |

同样的命令也可以作为 `kiri` 命令使用，并始终指向 Kiri：

```bash
kiri run -d --name web -p 8080:80 nginx     # 然后打开 http://web.kiri.local
kiri ps
kiri logs -f web
kiri exec -it web sh
kiri compose up -d
kiri build -t myapp .
```

Kiri 自己的命令：

| 命令 | 作用 |
|---------|--------------|
| `kiri start` | 在 Stop 之后重新启动 Kiri，与窗口中的 Start 相同 |
| `kiri k8s start \| stop \| status [--json] \| delete` | 单节点 Kubernetes 集群 |
| `kiri machine create NAME [--distro D] \| list [--json] \| shell NAME \| stop \| delete NAME` | Linux 机器 |
| `kiri share PORT\|CONTAINER [--name N]` | 把本地端口或容器发布到互联网 |
| `kiri import [orbstack \| desktop-linux]` | 迁移镜像、卷和容器 |
| `kiri domains [set --http N --https N \| reset] [--json]` | 本地域名应答的端口 |
| `kiri usb [list [--json]] \| attach DEVICE \| detach DEVICE` | 供容器使用的 USB 设备（测试版） |
| `kiri build-with [docker \| kiri]` | `docker build` 使用哪个构建器 |
| `kiri builder use [kiri \| buildkit]` | `kiri build` 使用哪个构建器：引擎内置的 Kiri 构建器（`kiri`，默认关闭；它暂不支持的构建会交给 BuildKit），或 Kiri 的 BuildKit（`buildkit`）。`kiri build --builder kiri\|buildkit` 可为单次构建选择。它不会改变 `docker build` |
| `kiri update [--check]` | 安装最新版本 |
| `kiri doctor [--json]` | 检查 Kiri 在此处是否可用，每个部分一行，并在某部分不可用时给出该运行的命令 |
| `kiri diag logs \| report` | 日志，以及随问题报告一起发送的报告文件 |
| `kiri bench [--runs N] [--network none\|bridge]` | 测量你机器上的容器启动 |
| `kiri ui` | 打开窗口 |

`--json` 会为脚本输出一行 JSON，内容与窗口得到的一致；`kiri registry` 与 `kiri share status` 也支持。

---

## 性能数据

所有数字均为中位数，在单台机器的同一次会话中，使用相同的 `docker` CLI
和相同的镜像对每个引擎测量。

### macOS

运行 `alpine` 执行 `true` 后删除容器，30 次运行，Apple 芯片 Mac：

| 引擎 | Docker Engine API，p50 | p99 | `docker` CLI，p50 | p99 |
|--------|----------------------:|----:|------------------:|----:|
| **Kiri**       | **2.55 ms** | **4.72 ms** | **14.2 ms** | **17.4 ms** |
| Docker Desktop | 213 ms      | 774 ms      | 243 ms      | 351 ms      |
| OrbStack       | 380 ms      | 829 ms      | 442 ms      | 2383 ms     |

Kiri 通过 `docker` CLI 的 14 ms 大部分是 CLI 自身的启动时间。

引擎运行时的开销：

| 指标 | Kiri |
|--------|-----:|
| 虚拟机冷启动到就绪 | 112 ms |
| 客户内核启动到 PID 1 | 8 ms |
| 虚拟机干净关闭 | 2.2 ms |
| 从休眠唤醒 | 约 150 ms |
| 虚拟机休眠时守护进程内存 | 约 15 MB |
| 每个容器的 shim 内存 | 0 MB（没有 shim） |
| 空闲时守护进程 CPU | 0.0 % |
| 宿主机到客户机往返，p50 / p99 | 31 µs / 62 µs |
| 客户内核镜像 | 10 MB |
| 客户 agent（PID 1 与容器运行时） | 小于 1 MB |

### Linux

在一台 16 核 x86-64 Ubuntu 24.04 机器上对比六个引擎：

| 引擎 | `run --rm alpine true` | 200 MB 容器 → 宿主机 | 1 GB 绑定挂载写入 | 1 GB 绑定挂载读取 | `build`，3 层，无缓存 | 发布的端口 |
|--------|----:|----:|----:|----:|----:|----:|
| **Kiri**       | **188 ms** | **209 MB/s** | **1467 MB/s** | **3851 MB/s** | **1113 ms** | 10.3 Gbit/s |
| Docker Engine  | 697 ms  | 56 MB/s  | 819 MB/s | 1307 MB/s | 1723 ms | **100.7 Gbit/s** |
| Podman         | 1105 ms | 70 MB/s  | 593 MB/s | 907 MB/s  | 1148 ms | 51.9 Gbit/s |
| nerdctl        | 631 ms  | 72 MB/s  | 845 MB/s | 1485 MB/s | 1211 ms | 52.4 Gbit/s |
| Colima         | 635 ms  | 20 MB/s  | 493 MB/s | 1496 MB/s | 2472 ms | 0.8 Gbit/s |
| Docker Desktop | 714 ms  | 114 MB/s | 826 MB/s | 1283 MB/s | 2008 ms | 87.8 Gbit/s |

Kiri 启动容器的速度是 Docker Engine 的 3.4 倍，读取绑定挂载的速度是 2.9 倍。
它通过发布端口进行大流量传输时较慢，因为 Kiri 在用户态转发：对 Web 应用足够，
大文件传输时会有感知。完整说明见
[`bench/ubuntu-2026-10-26.md`](https://github.com/libracoder/kiri/blob/main/bench/ubuntu-2026-10-26.md)。

### Windows

在 16 核 x86-64 PC 上的 Windows 11，两个引擎都运行于 WSL 2：

| | Kiri | Docker Desktop |
|---|----:|----:|
| `docker run --rm alpine true` | **78 ms** | 491 ms |
| `docker exec … true` | **57 ms** | 89 ms |
| 200 MB 容器 → 宿主机 | **255 MB/s** | 40 MB/s |

完整说明见 [`bench/windows-2026-10-25.md`](https://github.com/libracoder/kiri/blob/main/bench/windows-2026-10-25.md)。

### 自己运行

```bash
kiri bench --network bridge --runs 30     # 容器启动，在你的机器上
bench/suite.sh                            # 完整的 Linux 对比
```

测量方法与其余全部数据见 [`bench/results.json`](https://github.com/libracoder/kiri/blob/main/bench/results.json)。

---

## 对比

| | Kiri | Docker Desktop | OrbStack | Colima |
|---|:---:|:---:|:---:|:---:|
| 开源 | ✅ Apache-2.0 | ❌ | ❌ | ✅ MIT |
| 工作用途免费 | ✅ | 较大公司需付费 | 付费 | ✅ |
| macOS | ✅ | ✅ | ✅ | ✅ |
| Windows | ✅ | ✅ | ❌ | ❌ |
| Linux | ✅ | ✅ | ❌ | ✅ |
| 与 `docker` CLI、Compose 和 buildx 兼容 | ✅ | ✅ | ✅ | ✅ |
| 提供容器、镜像、卷和网络的窗口 | ✅ | ✅ | ✅ | ❌ |
| Kubernetes | ✅ | ✅ | ✅ | ✅ |
| Linux 机器 | ✅ | ❌ | ✅ | ❌ |
| 带 HTTPS 的本地域名 | ✅ | ❌ | ✅ | ❌ |
| 空闲时虚拟机休眠 | ✅ | ✅ | ❌ | ❌ |
| 从其他工具导入 | ✅ | ❌ | ✅ | ❌ |
| macOS 上的容器启动（Docker API，p50） | **2.55 ms** | 213 ms | 380 ms | 未测量 |

---

## 工作原理

```
docker CLI ─┐
compose ────┼─ Docker Engine API ─► kiri daemon ── vsock ──► guest agent (PID 1)
buildx ─────┤                         owns the VM           clone3 → container
kiri UI ────┘
```

虚拟机使用定制的 10 MB 内核，其 PID 1 是一个约 900 KB 的 Rust agent。
该 agent 通过一次 `clone3` 进入命名空间和 cgroup 来启动容器。没有 runc、
没有 shim，也没有 dockerd。更多细节见
[docs/development.md](https://github.com/libracoder/kiri/blob/main/docs/development.md#architecture)。

---

## 文档

- [docs.runkiri.com](https://docs.runkiri.com)：每项功能的使用指南
- [功能特性](https://github.com/libracoder/kiri/blob/main/docs/features.md)：当前支持的全部能力、各版本文件与已知问题
- [开发](https://github.com/libracoder/kiri/blob/main/docs/development.md)：构建、从源码运行、架构与仓库结构
- [发布说明](https://github.com/libracoder/kiri/tree/main/docs/releases)

---

## 路线图

接下来是更多分享方式（Tailscale 与 Cloudflare Tunnel，0.3.0）与
Coolify 支持（0.4.0）。每个版本的具体内容见
[ROADMAP.md](https://github.com/libracoder/kiri/blob/main/ROADMAP.md)。

---

## 社区

Kiri 在开放环境中构建。欢迎提交 issue 和 pull request：请参阅
**[CONTRIBUTING.md](https://github.com/libracoder/kiri/blob/main/CONTRIBUTING.md)** 与[行为准则](https://github.com/libracoder/kiri/blob/main/CODE_OF_CONDUCT.md)。
想找第一个贡献？浏览
[`good first issue`](https://github.com/libracoder/kiri/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) 工单。

<p>
  <a href="https://discord.gg/K5A8wuqcC">
    <img src="https://img.shields.io/badge/Join%20our%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="加入我们的 Discord" />
  </a>
</p>

<p align="center">
  <a href="https://www.star-history.com/#libracoder/kiri&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=libracoder/kiri&type=Date&theme=dark">
      <img alt="Star 历史图表" src="https://api.star-history.com/svg?repos=libracoder/kiri&type=Date">
    </picture>
  </a>
</p>

感谢这些了不起的人：

<a href="https://github.com/libracoder/kiri/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=libracoder/kiri&max=200" alt="贡献者" />
</a>

---

## 安全

Kiri 会自动更新，并在安装每个新版本前先校验其签名。如需私下报告漏洞，
请参阅 **[SECURITY.md](https://github.com/libracoder/kiri/blob/main/SECURITY.md)**。

---

## 许可证

[Apache-2.0](https://github.com/libracoder/kiri/blob/main/LICENSE)。第三方许可证见 [NOTICE](https://github.com/libracoder/kiri/blob/main/NOTICE)。客户机
内核为 Linux（GPL-2.0）；其配置、补丁与源码获取方式位于
[`guest/kernel`](https://github.com/libracoder/kiri/tree/main/guest/kernel)。

“Kiri”名称与 Kiri 标志不在许可证覆盖范围内。欢迎分叉，但请使用不同的名称与标志。
