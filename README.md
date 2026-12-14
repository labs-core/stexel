# stexel

[![CI](https://github.com/labs-core/stexel/actions/workflows/ci.yml/badge.svg)](https://github.com/labs-core/stexel/actions/workflows/ci.yml)
![Standard](https://img.shields.io/badge/C-GCC%20C-blue)
![License](https://img.shields.io/badge/license-AGPL--3.0--or--later-green)

Adaptive BMP steganography library and CLI (`exfilter`) in C.

## Purpose

Embeds and extracts arbitrary binary payloads inside 24-bit BMP images using 3x3 pixel-window color-variance analysis to allocate payload bits to higher-complexity regions. Provides C library functions (`embed`, `disembed`) and a standalone CLI (`bin/exfilter`) using only the C standard library and `libm`. Supports uncompressed BMP cover images only; does not encrypt payloads or validate integrity beyond payload length recovery.

## Installation

Required tools:

- GCC
- GNU Make

Build the CLI binary:

```sh
mkdir -p build bin
make
```

## Usage

Primary commands:

- `./bin/exfilter --mode hide <input.bmp> <payload> <output.bmp>` — embeds `<payload>` into `<input.bmp>` and writes `<output.bmp>`.
- `./bin/exfilter --mode show <input.bmp> <output_file>` — extracts the embedded payload from `<input.bmp>` to `<output_file>`.
- `make clean` — removes object files and `bin/exfilter`.

Minimal working example:

```sh
./bin/exfilter --mode hide img_samples/canary.bmp utils/files/smallfile build/out.bmp
./bin/exfilter --mode show build/out.bmp build/recovered.bin
cmp utils/files/smallfile build/recovered.bin && echo "match (43 bytes)"
```

Expected output:

```text
match (43 bytes)
```

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. All contributions require acceptance of the [Core Labs Contributor License Agreement](https://core.onl/cla/).

## License

GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`).

Copyright (C) 2023-2026 Manoel Augusto de Souza Serafim - Core Labs.

See [LICENSE](LICENSE) for the full license text.
