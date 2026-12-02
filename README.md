[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/c/tiny-spreadsheet-01-run-20261201)

# spreadsheet-fahimasl

Formulas as thunks: a tiny spreadsheet engine for
[Build a tiny spreadsheet](https://make.fun/c/tiny-spreadsheet-01-run-20261201)
(`tiny-spreadsheet-01-run-20261201`).

A recursive-descent parser compiles each formula to a lazy thunk; evaluation is
cycle-safe and memoised, with exact SPEC coercions, error precedence, `#CIRC!`
detection and Excel DATE serials. The engine source (`src.ts`, kept uncommitted)
is Brotli-packed into the self-contained `main.ts` loader.

SPDX-License-Identifier: MIT
