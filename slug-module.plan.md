# M4 demo E: slug module

Task: #89
Kind: implementation

## Goals

- Add a single TypeScript module `src/slug.ts` that exports a `slugify` function converting arbitrary text into a URL-style slug.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests under `tests/` discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options object, no configuration, no alternate behaviours (custom separator, maximum length, transliteration of accented characters, camelCase splitting, etc.). Everything is fixed as in the issue body.
- No Unicode-aware transliteration or slug libraries; no dependency additions.
- No runtime handling of non-string inputs (the signature is `string -> string`; TypeScript callers cannot pass anything else, and the function is never called with `null`/`undefined`).
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `slugify(text)` takes a string and returns its slug:
  1. The text is lower-cased (ASCII lower-casing; see Assumptions).
  2. Every run of one or more consecutive non-alphanumeric characters is replaced by a single `-`.
  3. Leading and trailing `-` characters are removed.
- "Alphanumeric" means exactly the ASCII letters `a`–`z` and the digits `0`–`9`. Any other character — punctuation, whitespace, symbols, and non-ASCII characters — is a separator.
- Examples of the fixed behaviour:
  - `"Hello, World!"` → `"hello-world"`
  - `"  --A_B--  "` → `"a-b"` (whitespace, dashes and underscore are all separators; consecutive separators collapse into one `-`)
  - `"A  B"` → `"a-b"` (a run of two spaces becomes one `-`)
  - `"a1-b2"` → `"a1-b2"` (letters and digits are kept, already-lowercase text is unchanged)
  - `"MiXeD 42 Case"` → `"mixed-42-case"`
- Empty input (`""`) returns exactly `""`.
- Input consisting only of separators (e.g. `"!!!"` or `"   "`) returns `""`, because all separators collapse to a single `-` which is then stripped as leading/trailing.
- The function is pure: no I/O, no global state, no environment dependence (including `NODE_ENV`).
- The function never throws for a string input.

## Public interfaces

- File: `src/slug.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function slugify(text: string): string`
  - Parameter: `text` — the input string; may be empty or contain only separators.
  - Returns: the slug as defined in "Behaviour and data"; for `text = ""` the result is `""`.
  - Errors: none; any `string` input returns a `string`.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- Lower-casing is done with the standard JS `text.toLowerCase()`. Because every non-ASCII character is a separator anyway, the exact lower-casing rule for non-ASCII input is unobservable in the output; only ASCII `A`–`Z` lower-casing is covered by acceptance criteria.
- "Non-alphanumeric" is interpreted as ASCII-only: anything outside `a`–`z` and `0`–`9` (after lower-casing) is a separator. Non-ASCII letters such as `é` or `ü` are therefore separators (they become `-`), not preserved characters; no transliteration is attempted.
- Empty input maps to `""` as fixed by the issue body; a thrown error or a special sentinel was considered and rejected.
- Tests for this behaviour live in `tests/slug.test.ts` and are written against only the Public interfaces section, so the module step and test step can be produced independently.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; they already support TypeScript modules in `src/` and tests under `tests/` (as evidenced by the prior M4 modules).

## Module plan

- `src/slug.ts` — the only source file added in this step.
  - Define `slugify(text: string): string`.
  - Implementation sketch (behaviour, not mandate):
    `text.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-+|-+$/g, '')`
    (or an equivalent loop/hand-rolled scan with identical observable behaviour).
- `tests/slug.test.ts` — added alongside the module, asserting the cases in the acceptance criteria by importing `slugify` from `src/slug.ts`.

## Acceptance criteria

- **AC-1.** `slugify("Hello, World!")` returns `"hello-world"` — mixed case is lower-cased and punctuation becomes a single `-`.
- **AC-2.** `slugify("")` returns `""`.
- **AC-3.** `slugify("!!!")` and `slugify("   ")` both return `""` — input made only of separators yields the empty string.
- **AC-4.** `slugify("  --A_B--  ")` returns `"a-b"` — whitespace, dashes and underscores are separators, consecutive separators collapse into one `-`, and leading/trailing `-` are removed.
- **AC-5.** `slugify("A  B")` returns `"a-b"` — a run of multiple whitespace characters becomes exactly one `-`.
- **AC-6.** `slugify("a1-b2")` returns `"a1-b2"` — digits are preserved and already-lowercase alphanumeric text is returned unchanged.
- **AC-7.** `slugify("MiXeD 42 Case")` returns `"mixed-42-case"` — lower-casing, digit preservation and whitespace separation combine in one call.
- **AC-8.** `npm run build` succeeds with `src/slug.ts` present, and `npm test` passes with a test file importing `slugify` from `src/slug.ts`.

## Risks

- Separator-set ambiguity: if a later implementation treats non-ASCII letters (e.g. `é`) as preserved characters instead of separators, AC-level tests built only on ASCII inputs would still pass while behaviour diverges; the Public interfaces and Assumptions sections are the single source of truth that only `a`–`z` and `0`–`9` are kept.
- Collapsing vs. per-character replacement: an implementation that emits one `-` per separator character (e.g. `"A_B"` → `"a--b"`) rather than one per run would fail AC-4/AC-5; tests must assert the single-dash behaviour explicitly.
- Trimming order: stripping leading/trailing `-` must happen after run-collapsing (or equivalently handle runs at the boundaries), otherwise inputs like `"  a  "` could produce `"-a-"` remnants.
