# M4 demo H: max module

Task: #102
Kind: implementation

## Goals

- Add a single TypeScript module `src/max-of.ts` that exports a `maxOf` function returning the largest value of an array of numbers, or `null` for an empty array.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests under `tests/` discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options object, no configuration, no alternate behaviours (argmax index, clamping, tie-breaking by position, comparator-based variants, etc.).
- No throwing on the empty array; the empty case returns `null` exactly as fixed by the issue body.
- No runtime handling of non-number or non-array inputs (the signature is `number[] -> number | null`; TypeScript callers cannot pass anything else, and `NaN`/`Infinity` inputs behave as plain JS comparison dictates — see Assumptions).
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `maxOf(values)` takes an array of numbers and returns the largest value in the array.
- An empty array (`[]`) returns exactly `null` — never `undefined`, never a thrown error.
- A one-element array returns that element unchanged.
- Comparison semantics are ordinary JS `>` (reduced by `Math.max`-equivalent behaviour): `-Infinity` loses to every finite number, `Infinity` wins against any finite number, and negative values are handled naturally (e.g. `maxOf([-3, -1, -2])` → `-1`).
- Element order does not matter; the returned value is the maximum element, not a position.
- The function is pure: no I/O, no global state, no environment dependence (including `NODE_ENV`).
- The function never throws for an array input.

## Public interfaces

- File: `src/max-of.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function maxOf(values: number[]): number | null`
  - Parameter: `values` — the numbers to scan; may be empty.
  - Returns: the largest element of `values` when `values.length > 0`, otherwise `null`.
  - Errors: none; any `number[]` input returns a `number` or `null`.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- "Largest value" is the plain maximum under JS numeric comparison, as produced by e.g. `values.reduce((a, b) => (b > a ? b : a))` or `Math.max(...values)` with a separate empty-array guard; both satisfy the criteria, so the implementation algorithm is not mandated.
- Empty array maps to `null` as fixed by the issue body; a `NaN` sentinel or thrown error was considered and rejected.
- Degenerate numeric inputs are out of scope but follow JS semantics naturally: an array containing `NaN` behaves per JS comparison (`Math.max` returns `NaN` when any argument is `NaN`; `NaN > x` is always false, so a reduce-based scan ignores it) — tests do not assert `NaN` behaviour either way, keeping module and test steps independent.
- Tests for this behaviour live in `tests/max-of.test.ts` and are written against only the Public interfaces section, so the module step and test step can be produced independently.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; they already support TypeScript modules in `src/` and tests under `tests/` (as evidenced by the prior M4 modules).

## Module plan

- `src/max-of.ts` — the only source file added in this step.
  - Define `maxOf(values: number[]): number | null`.
  - Implementation sketch (behaviour, not mandate): `if (values.length === 0) return null; return values.reduce((a, b) => (b > a ? b : a));`
- `tests/max-of.test.ts` — added alongside the module, asserting the cases in the acceptance criteria by importing `maxOf` from `src/max-of.ts`.

## Acceptance criteria

- **AC-1.** `maxOf([1, 3, 2])` returns `3`.
- **AC-2.** `maxOf([])` returns `null`.
- **AC-3.** `maxOf([7])` returns `7` — a single-element array returns that element.
- **AC-4.** `maxOf([-3, -1, -2])` returns `-1` — the maximum of an all-negative array is a negative number, not `0`.
- **AC-5.** `maxOf([5, 5, 5])` returns `5` — duplicated values work and the returned value is the element itself.
- **AC-6.** `maxOf([2.5, 2.75, 2.5])` returns `2.75` — non-integer values work (asserted with `toBe` or `toBeCloseTo`, expectation derived from the same JS literal).
- **AC-7.** `maxOf([1, Infinity, -Infinity])` returns `Infinity`, and `maxOf([Number.MAX_VALUE, 1e300])` returns `1e300` — extremes compare by ordinary JS numeric ordering.
- **AC-8.** `maxOf([3, 1])` and `maxOf([1, 3])` both return `3` — element order does not affect the result.
- **AC-9.** `npm run build` succeeds with `src/max-of.ts` present, and `npm test` passes with a test file importing `maxOf` from `src/max-of.ts`.

## Risks

- Empty-array confusion: an implementation returning `undefined`, `-Infinity`, or throwing on `[]` would break the pairing between module and tests; `null` is the single fixed contract (Public interfaces section is the source of truth).
- `NaN` semantics differ between `Math.max` (returns `NaN`) and a reduce scan (ignores `NaN`); because the acceptance criteria deliberately avoid asserting `NaN` inputs, any ordinary implementation passes, but a test author must not add `NaN` cases.
- Integer-only bias in tests: hard-coding `0` as a minimum or expecting non-negative results would wrongly fail AC-4; the test step must derive expectations from the same JS literals it passes in.
