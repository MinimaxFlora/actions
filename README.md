# OpenWrt Build Setup (ubuntu-26.04)

## Usage

```yaml
name: Test
on: workflow_dispatch

jobs:
  build:
    name: Test
    runs-on: ubuntu-26.04
    steps:
      - name: Checkout
        uses: actions/checkout@v7

      - name: Build System Setup
        uses: MinimaxFlora/actions@openwrt-build-setup
```
