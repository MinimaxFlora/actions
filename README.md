# Maximize available disk space for build OpenWrt job

ps: uses before `actions/checkout`

## Usage

```yaml
name: Test
on: workflow_dispatch

jobs:
  build:
    name: Test
    runs-on: ubuntu-26.04
    steps:
      - name: Free disk space
        uses: MinimaxFlora/actions@free-disk
        with:
          swap-size-gb: "8"

      - name: Checkout
        uses: actions/checkout@v7

      - name: Build
        run: |
          echo "Free space:"
          df -h
```
