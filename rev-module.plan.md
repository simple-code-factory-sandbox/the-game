# M4 demo G: rev module

Task: #101
Kind: implementation

## Goals

- Add a single TypeScript module `src/rev.ts` that exports a `rev` function returning the input string with its characters in reverse order.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests under `tests/` discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options object, no configuration, and no alternate behaviours (word-wise reversal, unicode-grapheme mode, in-place buffer variant, etc.).
- No mutation of any shared state; the function is pure and returns a new string.
- No runtime handling of non-string inputs (the signature is `string -> string`; TypeScript callers cannot pass anything else).
- No changes to `package.json`, `tsconfig.json`, or build/test configuration.
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `rev(text)` returns a string containing the characters of `text` in reverse order: the last character first, the first character last.
- Length is preserved: `rev(text).length === text.length` for every input.
- Edge cases:
  - Empty string (`""`) returns `""`.
  - Single-character string returns the same string.
  - A palindromic string returns an equal string (same content, new or equal object — equality is by value only).
- The reversal is per UTF-16 code unit (plain JS string reversal, e.g. `text.split('').reverse().join('')` or equivalent index-based iteration). ASCII input is therefore exact; supplementary-plane characters (e.g. emoji outside the BMP) may be split into surrogate halves, which is accepted and out of scope.
- The function is pure: no I/O, no global state, no environment dependence (including `NODE_ENV`).
- The function never throws for a string input.

## Public interfaces

- File: `src/rev.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function rev(text: string): string`
  - Parameter: `text` — the string to reverse; may be empty.
  - Returns: the characters of `text` in reverse order, per UTF-16 code unit; `""` for `""`.
  - Errors: none; any `string` input returns a `string`.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- "Reverse the characters" means per UTF-16 code-unit reversal, the default JS semantics; no Unicode grapheme-cluster handling is required. This was fixed by the issue body ("no other behaviour, no options, no configuration").
- The result is a fresh string value; whether the runtime interns or returns the same object for a single-character or empty input is unobservable through value equality and is not specified.
- Tests for this behaviour live in `tests/rev.test.ts` and are written against only the Public interfaces section, so the module step and test step can be produced independently.
- No changes to project configuration are needed; the existing setup supports TypeScript modules in `src/` and tests under `tests/` (as evidenced by the prior M4 modules).

## Module plan

- `src/rev.ts` — the only source file added in this step.
  - Define `rev(text: string): string`.
  - Implementation sketch (behaviour, not mandate): `return text.split('').reverse().join('');` or an equivalent index-based loop from the last code unit to the first.
- `tests/rev.test.ts` — added alongside the module, asserting the cases in the acceptance criteria by importing `rev` from `src/rev.ts`.

## Acceptance criteria

- **AC-1.** `rev("hello")` returns `"olleh"`.
- **AC-2.** `rev("")` returns `""`.
- **AC-3.** `rev("a")` returns `"a"` — a single-character string is its own reverse.
- **AC-4.** `rev("ab")` returns `"ba"` — a two-character string swaps its characters.
- **AC-5.** `rev("racecar")` returns `"racecar"` — a palindromic string yields an equal string.
- **AC-6.** For `"hello"`, `""`, and `"abc"`, `rev(s)` applied twice returns `s` unchanged (`rev(rev(s)) === s`), and the result length equals the input length.
- **AC-7.** `rev("AbC d")` returns `"d CbA"` — case, whitespace, and non-letter characters are preserved and reversed exactly like any other code unit.
- **AC-8.** `npm run build` succeeds with `src/rev.ts` present, and `npm test` passes with a test file importing `rev` from `src/rev.ts`.

## Risks

- Surrogate pairs: code-unit reversal splits astral characters (e.g. `"👍"` becomes two invalid half-units). Tests must not assert on astral input, or must assert only the code-unit semantics defined above.
- Empty-string identity: `"".split('').reverse().join('')` correctly yields `""`, but an index-loop implementation with an off-by-one could throw or return `undefined`; the empty case in AC-2 guards this.
- An accidental extra export or a thrown error on the empty string would break the pairing between module and tests; the Public interfaces section is the single source of truth.
