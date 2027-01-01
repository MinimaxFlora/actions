# Free disk space for OpenWrt builds

为 GitHub Actions 的 **Ubuntu 26.04** Runner 释放并整合磁盘空间，适合 OpenWrt 等大型源码编译任务。

## 特性

- **Ubuntu 26.04 适配**：测试工作流固定使用 \`ubuntu-26.04\`。
- **处理 /tmp tmpfs 限制**：检测到 \`/tmp\` 使用 tmpfs 时，将其卸载并恢复为根磁盘目录，避免大型编译任务触发临时文件配额限制。
- **清理预装工具**：移除 Android SDK、Google Cloud SDK、JVM、多个版本的 Clang/LLVM、.NET、Swift 等非编译必需组件。
- **释放 /opt 空间**：清理非 Runner 目录，保留 Runner 相关目录。
- **可配置 Swap**：默认创建 4 GiB Swap，可设置为 0 禁用。
- **整合磁盘空间**：当 \`/\` 与 \`/mnt\` 位于不同文件系统时，使用 loop + LVM + XFS 将可用空间整合到构建目录。
- **兼容运行用户**：自动获取当前 Runner 的 UID/GID，不假定用户名固定为 \`runner\`。

## 使用方法

将 Action 放在 **Checkout 之前**：

\`\`\`yaml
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
\`\`\`

## 输入参数

| 参数 | 默认值 | 说明 |
|---|---:|---|
| \`root-reserve-gb\` | \`2\` | 根文件系统保留空间，单位 GiB |
| \`swap-size-gb\` | \`4\` | 创建 Swap 的大小，单位 GiB；设为 \`0\` 禁用 |
| \`build-mount-path\` | \`GITHUB_WORKSPACE\` | 整合后的构建空间挂载目录，必须为绝对路径 |

自定义参数示例：

\`\`\`yaml
- name: Free disk space
  uses: MinimaxFlora/actions@free-disk
  with:
    root-reserve-gb: 2
    swap-size-gb: 4
\`\`\`

## 注意事项

- 必须在 Ubuntu 26.04 GitHub-hosted Runner 上运行，并需要 sudo 权限。
- 建议在 Checkout、下载源码和编译步骤之前执行。
- Action 会删除 Runner 中预装的部分开发工具和缓存；这是面向一次性构建 Runner 的破坏性清理操作。
- 如果需要在整合不同文件系统时缺少 LVM/XFS 工具，Action 会尝试通过 APT 安装 \`lvm2\` 和 \`xfsprogs\`。
- 当 \`/\` 与 \`/mnt\` 本身位于同一文件系统时，不执行 LVM 整合，只执行清理和 Swap 配置。
- \`/tmp\` 的 tmpfs 处理针对 Ubuntu 26.04 Runner 的临时目录配额问题；不会改变 Ubuntu 系统版本。

## 上游参考

本 Action 参考 [sbwml/actions](https://github.com/sbwml/actions) 的 \`free-disk\` 分支，并针对 Ubuntu 26.04 Runner 的目录布局、工具版本及临时目录行为进行了适配。

## License

MIT
