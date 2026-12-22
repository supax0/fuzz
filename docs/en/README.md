<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# fuzz

**Turn raw bytes into structured test input**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A fuzzer produces random bytes, but a test needs numbers, flags and lists. This package reads the bytes as a sequence of typed choices: the same bytes always give the same choices, so every failure can be replayed.

## Features

- Reads booleans, unsigned integers, bounded numbers and byte ranges
- Reports plainly when the input runs out
- Mutations for building new inputs: flip, replace, delete and insert

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add fuzz
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `fuzz.core` | `فز.نواة` | The input reader and the mutations |

## Notes

- Coverage tracking and corpus management are not part of this package.

## License

[MIT](../../LICENSE)
