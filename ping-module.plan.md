# M4 demo C: ping module

Task: #77
Kind: implementation

## Goals

- Add a single TypeScript module `src/ping.ts` that exports a `ping` function returning the exact string `pong`.
- The module compiles under the project's build (`npm run build`) and is covered by unit tests discoverable by the project's test mask (`tests/**`, `**/*.test.ts`).
- This is a live workflow-engine check task (spec 30 AC-2/AC-5) for the M4 milestone; the behaviour is fully fixed by the issue, so the plan pins it exactly.

## Non-goals

- No CLI entry point, no wiring into `npm start`, and no printing to stdout.
- No options, no configuration, no arguments, no environment dependence (including `NODE_ENV`), no async, no network I/O.
- No other modules or exports beyond what is listed below.

## Behaviour and data

- `ping()` takes no parameters and returns the exact 4-character ASCII string `pong` (lowercase, no leading or trailing whitespace, no punctuation).
- The function is pure and deterministic: every call returns the same string; no I/O, no global state, no clock or environment dependence.
- The function never throws.

## Public interfaces

- File: `src/ping.ts` (ES module, compiled by the project's TypeScript build).
- Export: `export function ping(): string`
  - Parameters: none.
  - Returns: `"pong"` on every call.
  - Errors: none; the function is total.
- No other exports (no default export, no named constants, no helper functions).

## Assumptions

- The return value is exactly `pong`, matching the issue body; any casing variant (`Pong`, `PONG`) is out of spec.
- Tests for this behaviour belong in `tests/ping.test.ts` and will be written in a separate step from this module; both sides work only against the interface above.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; the project already supports TypeScript modules in `src/` and tests under `tests/` (consistent with the prior M4 demo modules).

## Module plan

- `src/ping.ts` — the only file changed in this step.
  - Define `ping(): string`.
  - Implementation sketch (behaviour, not mandate): `return "pong";`
- `tests/ping.test.ts` — added by the test-writing step, asserting the cases in the acceptance criteria.

## Acceptance criteria

- **AC-1.** `ping()` returns the exact string `"pong"`.
- **AC-2.** Repeated calls return the same value: two consecutive calls to `ping()` return `===`-equal strings.
- **AC-3.** `npm run build` succeeds with `src/ping.ts` present.
- **AC-4.** `npm test` passes with `tests/ping.test.ts` importing `ping` from `src/ping.ts`.

## Risks

- Case or whitespace mismatch between module and tests (e.g. returning `"Pong"` or `"pong\n"`); the Public interfaces section is the single source of truth: exactly `pong`.
- If the test step and the module step are written simultaneously, an accidental extra export or signature change would break the pairing; the module step must not add exports beyond `ping`.
