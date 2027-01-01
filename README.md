# OpenWrt 编译环境配置

为 OpenWrt 固件编译提供统一的 Ubuntu 26.04 构建环境。

通过 GitHub Actions Composite Action 自动配置 APT 软件源、安装编译依赖及 Docker 工具链，简化编译环境的初始化流程。

![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Composite%20Action-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-x86__64-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 项目特性

- **软件源配置**：使用项目维护的 Ubuntu 26.04 APT 软件源。
- **编译依赖**：自动安装 OpenWrt 编译所需的基础工具及开发库。
- **LLVM 工具链**：集成 Clang、LLVM 和 LLD。
- **Python 环境**：安装 Python 3 及相关开发组件。
- **Docker 环境**：安装 Docker Engine、Buildx 和 Compose。
- **日志管理**：提供清晰的分阶段执行日志和错误提示。
- **环境摘要**：初始化完成后输出系统及工具链信息。
- **自动清理**：清理 APT 缓存，减少磁盘占用。

## 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Ubuntu 26.04 |
| 系统架构 | x86_64 / AMD64 |
| Shell | Bash |
| 权限 | sudo |
| 运行环境 | GitHub Actions Runner |

## 使用方法

在 GitHub Actions 工作流中添加以下步骤即可：

```yaml
- name: Build System Setup
  uses: MinimaxFlora/MinimaxFlora@openwrt-build-setup
```

### 完整示例

```yaml
name: OpenWrt Build

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-26.04

    steps:
      - name: Build System Setup
        uses: MinimaxFlora/MinimaxFlora@openwrt-build-setup

      - name: Checkout OpenWrt
        uses: actions/checkout@v6

      - name: Build OpenWrt
        run: |
          echo "Start building OpenWrt..."
          # 在这里添加 OpenWrt 编译命令
```

## 安装组件

### 编译工具

- GCC / G++
- Clang / LLVM / LLD
- Make / CMake / Ninja
- Autoconf / Automake
- Bison / Flex
- Ccache
- Git
- Binutils

### 开发库

- GMP / MPFR / MPC
- OpenSSL / GnuTLS
- GLib
- Ncurses
- Readline
- libelf
- libyaml
- zlib
- ICU

### Python 环境

- Python 3
- pip
- PLY
- Docutils
- Pyelftools
- Python 开发头文件

### 打包及辅助工具

- Device Tree Compiler
- QEMU Utils
- SquashFS Tools
- 7-Zip
- Genisoimage
- UPX
- rsync
- Subversion
- SWIG
- XML 工具
- 压缩工具

### Docker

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
| `action.yml` | Composite Action 定义及环境初始化脚本 |
| `sources-26.04.list` | Ubuntu 26.04 APT 软件源配置 |
| `test.yaml` | 自动化环境测试工作流 |
| `README.md` | 项目说明文档 |

## 自动化测试

项目通过 GitHub Actions 自动验证构建环境：

1. 调用远程 Composite Action 初始化环境。
2. 检查关键编译工具及命令是否正常安装。
3. 验证 Docker 服务及容器运行能力。

支持以下触发方式：

- 推送至 `openwrt-build-setup` 分支。
- 创建或更新 Pull Request。
- 手动触发工作流。

## 注意事项

- 当前版本专为 Ubuntu 26.04 设计。
- 建议在干净的 GitHub Actions Runner 中使用。
- 初始化过程中会替换系统现有 APT 软件源配置。
- Docker 安装依赖 Docker 官方仓库对 Ubuntu 26.04 的支持情况。
- 本项目仅负责编译环境初始化，不负责 OpenWrt 源码管理及固件编译。

## 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。
