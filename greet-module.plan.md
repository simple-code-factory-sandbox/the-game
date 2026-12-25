# M4 demo A: greeting module

Task: #44
Kind: implementation

## Goals

- Add a single TypeScript module `src/greet.ts` that exports a `greet` function usable by the rest of the project and by tests.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No localisation, no customisable greeting template, no name capitalisation or other transformations beyond trimming.
- No handling of non-string inputs at runtime (the signature is `string -> string`; TypeScript callers cannot pass anything else).
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `greet(name)` takes the caller-supplied name and trims leading and trailing whitespace from it before interpolation.
- If the trimmed name is a non-empty string `n`, the result is exactly `Hello, n!!!` (a single space after `Hello,`, three `!` characters at the end, no extra whitespace).
- If `name` is an empty string, or contains only whitespace characters (spaces, tabs, newlines), the result is exactly `Hello, world!` (single `!`, as specified in the issue body).
- Internal whitespace inside the name is preserved as-is (e.g. `greet("Ada Lovelace")` → `"Hello, Ada Lovelace!!!"`); only the outer whitespace is removed.
- The function is pure: no I/O, no global state, no environment dependence (including `NODE_ENV`).
- The function never throws for a string input.

## Public interfaces

- File: `src/greet.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function greet(name: string): string`
  - Parameter: `name` — the name to greet; may contain leading/trailing whitespace or be empty/whitespace-only.
  - Returns: `"Hello, <trimmed name>!!!"` when the trimmed name is non-empty, otherwise `"Hello, world!"`.
  - Errors: none; all string inputs return a string.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- "Trimmed" means JavaScript `String.prototype.trim()` semantics: removes whitespace (including tabs and newlines) from both ends only.
- Whitespace-only means `name.trim() === ""`; that case and a truly empty `""` both fall back to the default name `world`.
- The exact output strings matter and are ASCII: `Hello, ` prefix, the name, then exactly three `!` characters for a non-empty name — no trailing space before the exclamation marks. The empty-name fallback keeps the single-`!` form `Hello, world!` from the issue body (per review, only the non-empty case changed to three `!`).
- Tests for this behaviour belong in `tests/greet.test.ts` and will be written in a separate implementation step from this module; both sides work only against the interface above.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; they already support TypeScript modules in `src/`.

## Module plan

- `src/greet.ts` — the only file changed in this step.
  - Define `greet(name: string): string`.
  - Implementation sketch (behaviour, not mandate): `const trimmed = name.trim(); return \`Hello, ${trimmed.length === 0 ? "world" : trimmed}!!!\`;`
- `tests/greet.test.ts` — added by the test-writing step, asserting the cases in the acceptance criteria.

## Acceptance criteria

- **AC-1.** `greet("Ada")` returns `"Hello, Ada!!!"`.
- **AC-2.** `greet("")` returns `"Hello, world!"` (single `!`).
- **AC-3.** `greet("   ")`, `greet("\t")` and `greet("\n")` each return `"Hello, world!"` (single `!`).
- **AC-4.** `greet("  Ada  ")` returns `"Hello, Ada!!!"` — leading and trailing whitespace around the name is removed.
- **AC-5.** `greet("Ada Lovelace")` returns `"Hello, Ada Lovelace!!!"` — internal whitespace and casing inside the name are preserved.
- **AC-6.** Calling `greet` with a name containing a comma or exclamation mark still yields one greeting ending in exactly three `!`, e.g. `greet("hi, there")` returns `"Hello, hi, there!!!"`.
- **AC-7.** `npm run build` succeeds with `src/greet.ts` present, and `npm test` passes with a test file importing `greet` from `src/greet.ts`.

## Risks

- Whitespace definition mismatch: a test using a non-standard whitespace character (e.g. non-breaking space U+00A0) would fail under `String.prototype.trim()`; tests should use plain spaces, tabs and newlines only.
- If the test step and the module step are written simultaneously, an accidental extra export or different fallback name would break the pairing; the Public interfaces section is the single source of truth.
