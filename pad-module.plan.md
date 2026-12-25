# M4 demo F: pad module

Task: #90
Kind: implementation

## Goals

- Add a single TypeScript module `src/pad.ts` that exports a `pad(text: string, width: number): string` function: when `text.length >= width` it returns `text` unchanged, otherwise it left-pads `text` with spaces to exactly `width` characters.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).
- This is a live workflow-engine check task (spec 30 AC-2/AC-5) for the M4 milestone; the behaviour is fully fixed by the issue, so the plan pins it exactly with no options or configuration.

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options, no configuration, no fill-character parameter, no right/center padding modes, no truncation of over-width input.
- No environment dependence (including `NODE_ENV`), no async, no network I/O.
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `pad(text, width)` takes a `text` string and a `width` number and returns a string.
- If `text.length >= width`, the return value is exactly `text` (the same string content, unchanged; no truncation).
- If `text.length < width`, the return value is `text` prefixed with `width - text.length` space characters (`" "`, U+0020) so that the total length is exactly `width` and `text` appears as the trailing (right-aligned) part.
- The function is pure and deterministic: the same inputs always produce the same output; no I/O, no global state, no clock or environment dependence.
- The function never throws for the tested inputs.

## Public interfaces

- File: `src/pad.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function pad(text: string, width: number): string`
  - Parameters:
    - `text: string` — the input string; must not be modified.
    - `width: number` — the target total length.
  - Returns:
    - `text` unchanged when `text.length >= width`.
    - otherwise `" ".repeat(width - text.length) + text`, a string of length exactly `width`.
  - Errors: none; the function is total for the inputs exercised by the tests.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- "Left-pad it with spaces to `width`" means the padding characters are spaces (U+0020) and the result length is exactly `width`, matching the common `padStart` semantics; the issue fixes this and no clarification is expected.
- The equal-length boundary case (`text.length === width`) returns `text` unchanged, since `text.length >= width` includes equality.
- Only non-negative integer `width` values and plain single-line ASCII strings are exercised by the tests; behaviour for negative, fractional, or `NaN` widths is out of spec and untested.
- Tests for this behaviour belong in `tests/pad.test.ts` and will be written in a separate step from this module; both sides work only against the interface above.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; the project already supports TypeScript modules in `src/` and tests under `tests/` (consistent with the prior M4 demo modules).

## Module plan

- `src/pad.ts` — the only file changed in this step.
  - Define `pad(text: string, width: number): string`.
  - Implementation sketch (behaviour, not mandate): `return text.length >= width ? text : " ".repeat(width - text.length) + text;`
- `tests/pad.test.ts` — added by the test-writing step, asserting the cases in the acceptance criteria.

## Acceptance criteria

- **AC-1.** `pad("abc", 5)` returns `"  abc"`: two leading spaces, total length 5, ending with the original text.
- **AC-2.** `pad("", 3)` returns `"   "` (three spaces, length 3).
- **AC-3.** `pad("abc", 3)` returns `"abc"` unchanged (equal-length boundary is not padded).
- **AC-4.** `pad("abcdef", 3)` returns `"abcdef"` unchanged (longer input is returned as-is, not truncated).
- **AC-5.** `pad("abc", 5)` is `===` to the string `"  abc"`, i.e. the return value is a plain string of length exactly `width` whose trailing `text.length` characters equal `text`.
- **AC-6.** `npm run build` succeeds with `src/pad.ts` present.
- **AC-7.** `npm test` passes with `tests/pad.test.ts` importing `pad` from `src/pad.ts`.

## Risks

- Padding on the wrong side (right-padding via `padEnd`) or trimming a longer input; the Public interfaces section is the single source of truth: spaces on the left, longer input returned unchanged.
- Boundary confusion at `text.length === width` (padding or not); the issue states `text.length >= width` returns `text`, so equality means no padding.
- If the test step and the module step are written simultaneously, an accidental extra export or signature change would break the pairing; the module step must not add exports beyond `pad`.
