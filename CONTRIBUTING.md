# Contributing to stexel

All original source files in this repository are licensed under the GNU Affero General Public License v3.0 or later ([LICENSE](LICENSE)).

## Contributor License Agreement

Contributions require acceptance of the [Core Labs Contributor License Agreement](https://core.onl/cla/) (draft pending legal review), which assigns copyright and grants patent rights in each contribution to **Manoel Augusto de Souza Serafim**.

Include the following verbatim line in the pull request description or in a pull request comment authored by you:

```text
I have read the Core Labs CLA (https://core.onl/cla/) and assign all copyright and grant all patent rights in this contribution to Manoel Augusto de Souza Serafim.
```

An automated workflow (`.github/workflows/cla-check.yml`) validates this statement on every pull request.

## Source File Headers

Add the following header to every new original source file:

```c
/*
 * Copyright (C) 2026 Manoel Augusto de Souza Serafim - Core Labs
 * SPDX-License-Identifier: AGPL-3.0-or-later
 */
```

Do not alter or remove third-party copyright or license notices.

## Verification

Run before opening a pull request:

```sh
mkdir -p build bin
make
```

## Contact

Direct legal or contribution inquiries to `manoel.serafim@core.onl`.
