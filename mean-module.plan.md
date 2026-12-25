# M4 demo D: mean module

Task: #78
Kind: implementation

## Goals

- Add a single TypeScript module `src/mean.ts` that exports a `mean` function computing the arithmetic mean of an array of numbers.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests under `tests/` discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options object, no configuration, no alternate behaviours (median, weighted mean, trimmed mean, etc.).
- No rounding, formatting, or precision fixing of the result; the raw IEEE-754 double is returned.
- No runtime handling of non-number or non-array inputs (the signature is `number[] -> number`; TypeScript callers cannot pass anything else, and `NaN`/`Infinity` inputs behave as plain JS arithmetic dictates — see Assumptions).
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `mean(values)` takes an array of numbers and returns their arithmetic mean: the sum of the elements divided by the number of elements.
- An empty array (`[]`) returns exactly `0` (positive zero).
- A one-element array returns that element unchanged.
- The result is not rounded: fractional results are returned at full double precision (e.g. `mean([1, 2])` → `1.5`, `mean([1, 2, 2])` → `5/3` with its native floating-point value).
- Element order does not affect membership, but floating-point summation is left-to-right over the array order (JS `reduce`-style); the spec does not require any specific summation algorithm beyond ordinary JS arithmetic.
- The function is pure: no I/O, no global state, no environment dependence (including `NODE_ENV`).
- The function never throws for an array input.

## Public interfaces

- File: `src/mean.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function mean(values: number[]): number`
  - Parameter: `values` — the numbers to average; may be empty.
  - Returns: `values.reduce((a, b) => a + b, 0) / values.length` when `values.length > 0`, otherwise `0`.
  - Errors: none; any `number[]` input returns a `number`.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- "Arithmetic mean" is the plain JS sum divided by the element count, at double precision, with no rounding step anywhere.
- Empty array maps to `0` as fixed by the issue body; a separate `NaN` sentinel or thrown error was considered and rejected.
- Degenerate numeric inputs are out of scope but follow JS semantics naturally: an array containing `NaN` yields `NaN`; `Infinity`/`-Infinity` combine by ordinary arithmetic; an empty array never divides by zero because the empty case short-circuits to `0`.
- Tests for this behaviour live in `tests/mean.test.ts` and are written against only the Public interfaces section, so the module step and test step can be produced independently.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; they already support TypeScript modules in `src/` and tests under `tests/` (as evidenced by the prior M4 modules).

## Module plan

- `src/mean.ts` — the only source file added in this step.
  - Define `mean(values: number[]): number`.
  - Implementation sketch (behaviour, not mandate): `if (values.length === 0) return 0; return values.reduce((a, b) => a + b, 0) / values.length;`
- `tests/mean.test.ts` — added alongside the module, asserting the cases in the acceptance criteria by importing `mean` from `src/mean.ts`.

## Acceptance criteria

- **AC-1.** `mean([1, 2, 3, 4])` returns `2.5`.
- **AC-2.** `mean([])` returns `0`.
- **AC-3.** `mean([7])` returns `7` — a single-element array returns that element.
- **AC-4.** `mean([1, 2])` returns `1.5` — the result is not rounded to an integer.
- **AC-5.** `mean([1, 2, 2])` returns the exact double-precision value of `5 / 3` (asserted with `toBeCloseTo` or against `Number((1 + 2 + 2) / 3)`, not against a manually rounded decimal).
- **AC-6.** `mean([-4, 4])` returns `0`, and `mean([0.1, 0.2])` returns the plain JS value of `(0.1 + 0.2) / 2` — negative numbers and non-integer inputs work with native arithmetic (the latter asserted without decimal rounding of the expectation).
- **AC-7.** `npm run build` succeeds with `src/mean.ts` present, and `npm test` passes with a test file importing `mean` from `src/mean.ts`.

## Risks

- Floating-point expectations in tests: exact `toBe` comparisons on results like `(0.1 + 0.2) / 2` are correct only if the test computes the expectation with the same JS arithmetic rather than hard-coding a decimal literal; tests should use `toBeCloseTo` or derive the expectation in JS.
- Summation-order sensitivity: for pathological inputs (huge mixed-magnitude values) the left-to-right sum may differ from a more clever algorithm; tests should use ordinary magnitudes where JS arithmetic is unambiguous.
- An accidental extra export or a thrown error on the empty array would break the pairing between module and tests; the Public interfaces section is the single source of truth.
