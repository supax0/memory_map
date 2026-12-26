<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# memory_map

**Map memory pages from the operating system**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Pages of memory taken straight from the operating system.

## Features

- Mapping and unmapping of anonymous memory
- Protection: no access, read, write and execute
- Locking pages in memory, and advice on how they are used
- The page size of the system

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add memory_map
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `memory_map` | `ربط_الذاكرة` | The mapping functions |

## Notes

- Works on Linux, macOS and FreeBSD. On other systems only the page size is known, and the other functions give an error.
- A mapping lives until it is unmapped.

## License

[MIT](../../LICENSE)
