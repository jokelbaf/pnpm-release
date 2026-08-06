# pnpm Release Action

Automatically creates and publishes GitHub releases for pnpm/Node.js projects when `package.json` version is updated. Supports publishing to npm as well.

## Usage

Here is an example workflow that uses the `pnpm-release` action:
```yaml
name: Release
on:
  push:
    branches: [main]  # your main branch
    paths:
      - 'package.json'

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: jokelbaf/pnpm-release@master
```

## Publishing to npm

To also publish your package to npm when a release is created, configure [trusted publishing](https://docs.npmjs.com/trusted-publishers) for your package and update your workflows accordingly:

```yaml
name: Release
on:
  push:
    branches: [main]  # your main branch
    paths:
      - 'package.json'

permissions:
  contents: write
  id-token: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: jokelbaf/pnpm-release@master
        with:
          publish: true
```

When `publish` is enabled, the action runs `pnpm install --frozen-lockfile` and `pnpm run --if-present build` before publishing, and only creates the tag and GitHub release after the publish succeeds.

## Inputs

- `publish` (optional): Publish the package to npm using Trusted Publishing (default: false)
- `cliff_template` (optional): URL to custom git-cliff template configuration
- `package_path` (optional): Path to package.json file (default: `package.json`)

## Acknowledgements

[Seria's](https://github.com/seriaati) [create-release](https://github.com/seriaati/create-release) action (for python) was used as a reference for this action.
