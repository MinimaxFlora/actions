# Free disk space

为 GitHub Actions **Ubuntu 26.04** Runner 释放磁盘空间，并在条件满足时整合根文件系统与 `/mnt` 的可用空间，适用于 OpenWrt 等大型源码编译任务。

## 功能

- **Ubuntu 26.04**：面向 `ubuntu-26.04` GitHub-hosted Runner。
- **清理预装软件**：移除 Android SDK、Google Cloud SDK、JVM、Clang/LLVM、.NET、Swift 等非构建必需组件。
- **处理 /tmp**：检测到 `/tmp` 使用 tmpfs 时，将其切换到 Runner 磁盘，避免临时文件配额限制。
- **Swap 管理**：默认在 `/mnt` 创建 4 GiB Swap，可设置为 0 禁用。
- **空间整合**：当 `/` 与 `/mnt` 属于不同文件系统，且 LVM/XFS 工具已存在时，使用 loop、LVM 和 XFS 整合可用空间。
- **Runner 用户兼容**：自动获取当前执行用户的 UID/GID，不假定用户名为 `runner`。

## 使用方法

建议在 Checkout、下载源码和编译步骤之前执行：

```yaml
name: OpenWrt Build

on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-26.04
    steps:
      - name: Free disk space
        uses: MinimaxFlora/actions@free-disk

      - name: Checkout
        uses: actions/checkout@v6

      - name: Build OpenWrt
        run: |
          df -Th
          # OpenWrt build commands
```

## 输入参数

| 参数 | 默认值 | 说明 |
|---|---:|---|
| `root-reserve-gb` | `2` | 根文件系统至少保留的空间，单位 GiB |
| `swap-size-gb` | `4` | 在 `/mnt` 创建的 Swap 大小，单位 GiB；设为 `0` 禁用 |
| `build-mount-path` | `GITHUB_WORKSPACE` | 整合后的构建空间挂载目录，必须是绝对路径 |

自定义参数：

```yaml
- name: Free disk space
  uses: MinimaxFlora/actions@free-disk
  with:
    root-reserve-gb: 2
    swap-size-gb: 4
    build-mount-path: ${{ github.workspace }}
```

## 设计边界

本 Action **只负责 Runner 磁盘清理、Swap 和可选的存储空间整合**：

- 不配置或替换 APT 软件源。
- 不执行 `apt-get update`。
- 不安装系统软件包、OpenWrt 编译依赖或 Docker。
- 如果缺少 LVM/XFS 工具，会发出警告并跳过空间整合，不会为了安装工具而修改系统软件源。
- 不负责 OpenWrt 编译环境初始化；编译依赖和 Docker 应由独立的 `openwrt-build-setup` Action 处理。

## 注意事项

- 仅面向 Ubuntu 26.04 GitHub-hosted Runner，执行时需要 sudo 权限。
- 会删除 Runner 预装的部分开发工具和缓存，属于面向一次性 Runner 的破坏性清理操作。
- 建议在 Checkout 之前运行，避免清理或挂载操作影响已下载的工作区内容。
- 当 `/` 与 `/mnt` 位于同一文件系统时，不执行 LVM 整合。
- `root-reserve-gb` 用于避免整合空间时耗尽根文件系统；`/mnt` 也会为 Swap 和系统运行保留空间。

## 上游参考

参考 [sbwml/actions](https://github.com/sbwml/actions) 的 `free-disk` 分支，并针对 Ubuntu 26.04 Runner 进行独立适配。

## License

MIT
