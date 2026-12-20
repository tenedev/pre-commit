# pre-commit

> A shared, versioned pre-commit configuration

[![pre-commit.ci status](https://results.pre-commit.ci/badge/github/tenedev/pre-commit/main.svg?logo=pre-commit)](https://results.pre-commit.ci/latest/github/tenedev/pre-commit/main)
[![GitHub Release](https://img.shields.io/github/v/release/tenedev/pre-commit)](https://github.com/tenedev/pre-commit/releases)

A centralized collection of reusable [pre-commit](https://pre-commit.com/) hooks designed to simplify development workflows, automate routine checks, and maintain consistent code quality across projects.

Instead of maintaining individual hook configurations in every repository, use a single versioned source for your development tools.

## Installation

1. Install pre-commit:

   ```sh
   pip install pre-commit
   ```

2. Add `.pre-commit-config.yaml`:

   ```yml
   repos:
     - repo: https://github.com/tenedev/pre-commit
       rev: v1.0.0
       hooks:
         - id: prettier
   ```

3. Install hooks:
   ```sh
   pre-commit install
   ```

## CI Usage

```yml
- run: pre-commit run --all-files --show-diff-on-failure
```

## Available Hooks

| Hook ID    | Description                                                        |
| ---------- | ------------------------------------------------------------------ |
| `biome`    | Lints and formats project files using Biome.                       |
| `prettier` | Formats project files using your project's Prettier configuration. |

## Compatibility

### Biome and Prettier

Biome and Prettier both support code formatting. Enabling both formatters for the same files may result in conflicting formatting rules, unnecessary file changes, and inconsistent output.

To use both hooks together, assign each tool a distinct responsibility:

| Tool         | Responsibility            |
| ------------ | ------------------------- |
| **Biome**    | Linting and code analysis |
| **Prettier** | Code formatting           |

Disable Biome's formatter in your `biome.json` or `biome.jsonc` configuration:

```json
{
  "formatter": {
    "enabled": false
  }
}
```

With this configuration, Biome continues to perform linting and code analysis, while Prettier handles formatting. This prevents both tools from competing to format the same files.
