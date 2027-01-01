# OpenWrt Build Environment Setup

**Ubuntu 26.04 OpenWrt 编译环境初始化工具**

为 OpenWrt 固件编译提供统一、完整的 Ubuntu 26.04 构建环境。通过 GitHub Actions Composite Action 自动配置 APT 软件源、安装编译依赖及 Docker 工具链，简化编译环境准备流程。

![GitHub Actions](https://img.shields.io/github/actions/workflow/status/MinimaxFlora/MinimaxFlora/test.yaml?branch=openwrt-build-setup&style=flat-square&label=Build%20Test)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub%20Actions-Composite%20Action-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 功能特性

- **软件源配置**：使用项目维护的 Ubuntu 26.04 软件源配置。
- **编译依赖**：安装 OpenWrt 所需的基础构建工具和开发库。
- **LLVM 工具链**：集成 Clang、LLVM 和 LLD。
- **Python 环境**：安装 Python 3 及相关开发组件。
- **Docker 环境**：配置 Docker 官方软件源并安装 Docker Engine、Buildx 和 Compose。
- **自动清理**：清理 APT 缓存，减少 Runner 磁盘占用。
- **错误处理**：提供分阶段日志、错误定位和环境信息摘要。

## 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Ubuntu 26.04 |
| 架构 | AMD64 / x86_64 |
| 执行环境 | GitHub Actions Runner |
| Action 类型 | Composite |
| Shell | Bash |
| 权限 | 支持 sudo |

> 当前版本针对 Ubuntu 26.04 设计，不保证兼容其他 Ubuntu 版本及非 Ubuntu 系统。

## 使用方法

在 GitHub Actions 工作流中添加：

```yaml
name: OpenWrt Build

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-26.04

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Setup Build Environment
        uses: MinimaxFlora/MinimaxFlora@openwrt-build-setup

      - name: Check Environment
        run: |
          gcc --version
          clang --version
          python3 --version
          git --version
          docker --version
```

## 安装内容

### 基础构建工具

包含 GCC、G++、Make、CMake、Autoconf、Automake、Bison、Flex、Git、Ccache 等常用构建工具。

### LLVM 工具链

- Clang
- LLVM
- LLD

### 开发依赖

包含以下开发库：

- GMP、MPFR、MPC
- OpenSSL、GnuTLS
- ELF、GLib
- Readline、Ncurses
- YAML、zlib
- Python 3 开发组件

### 辅助工具

包含设备树编译、文件系统制作、镜像处理、Python 辅助工具及其他 OpenWrt 编译所需组件。

### Docker

安装以下 Docker 组件：

- Docker Engine
- Docker CLI
- containerd
- Docker Buildx
- Docker Compose Plugin
- Docker Rootless Extras

## 项目结构

```text
.
├── .github/
│   └── workflows/
│       └── test.yaml
├── action.yml
├── sources-26.04.list
└── README.md
```

| 文件 | 说明 |
|---|---|
| `action.yml` | Composite Action 主配置 |
| `sources-26.04.list` | Ubuntu 26.04 APT 软件源 |
| `.github/workflows/test.yaml` | 自动化测试工作流 |

## 注意事项

1. 本项目会替换 Runner 原有的 APT 软件源配置，并清理 `/etc/apt/sources.list.d`，建议仅在专用构建环境中使用。
2. Docker 安装依赖 Docker 官方仓库对 Ubuntu 26.04 的支持情况。
3. 本项目主要用于 OpenWrt 编译环境准备，不负责下载、配置或编译 OpenWrt 源码。
4. 依赖包可能随着 Ubuntu 软件仓库更新而变化，建议定期运行测试工作流。

## License

本项目采用 MIT License 开源协议。
