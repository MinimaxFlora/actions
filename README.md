# Install LLVM/CLANG on Github Action (ubuntu)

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

      - name: Install LLVM
        uses: MinimaxFlora/actions@install-llvm

      - name: Test
        run: |
          clang --version
```
