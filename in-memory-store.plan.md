# In-memory key-value store module

Task: #57
Kind: implementation

## Goals

- Add a single TypeScript module `src/store.ts` exporting exactly `set`, `get` and `keys`, backed by a module-level singleton `Map`.
- Add `tests/store.test.ts` covering the behaviours listed in Acceptance criteria.
- The module compiles under `npm run build` and passes `npm test` with only `src/store.ts` and `tests/store.test.ts` added.

## Non-goals

- No `delete`, `has`, `clear`, `reset`, `size` or any other export; the singleton is deliberately not resettable from outside.
- No persistence, no TTL/expiry, no value validation or serialisation, no I/O, no `NODE_ENV`-dependent behaviour.
- No `store` singleton object exported directly — consumers interact only through `set`/`get`/`keys`.
- No CLI entry point or `npm start` wiring.
- No changes to other modules (e.g. `src/greet.ts`) or to build/test configuration.

## Behaviour and data

- Storage: one module-level singleton `Map<string, unknown>` created when the module is first imported and reused for the lifetime of the process. All imports (including separate test files) share this one instance.
- `set(key, value)`: stores `value` under `key`, creating the key if it does not exist and replacing the value if it does. Storing `undefined` is a normal set: the key is created and appears in `keys()`, and `get` of it returns `undefined`.
- `get(key)`: returns the value stored under `key`, or `undefined` when the key was never set. A key holding `undefined` (via `set(key, undefined)`) is observably identical to a never-set key through `get`, but distinguishable through `keys()`.
- `keys()`: returns all keys currently in the store, sorted ascending, as a fresh array on every call. Mutating the returned array has no effect on the store. Sorting is the default lexicographic string sort (`Array.prototype.sort()` with no comparator).
- Overwriting a key changes its value but never adds a key: `keys()` output is unchanged by an overwrite.
- Purity: no I/O, no environment dependence; the only state is the singleton map.

## Public interfaces

- File: `src/store.ts` (ES module compiled by the project's TypeScript build).
- Export: `export function set(key: string, value: unknown): void`
  - Parameter `key`: the key under which to store; any string, including `""`.
  - Parameter `value`: any value, including `undefined`.
  - Returns: nothing. Errors: none for any string key and any value.
- Export: `export function get(key: string): unknown`
  - Parameter `key`: the key to look up.
  - Returns: the stored value if the key exists, otherwise `undefined`. (The declared type `unknown` admits `undefined`; tests assert with `toBeUndefined()`.)
  - Errors: none.
- Export: `export function keys(): string[]`
  - Parameters: none.
  - Returns: a new `string[]` containing every key in the store, sorted ascending; `[]` when the store is empty.
  - Errors: none.
- No other exports (no default export, no singleton object, no reset/clear helper).

## Assumptions

- Signatures (engineer's answer: first option): string keys, `unknown` values, `set` returns `void`, `get` returns the value or `undefined` (typed `unknown`), `keys` returns `string[]`. `unknown` values are required so that later modules (users/orders) can store record objects, not just strings.
- `set(key, undefined)` (first option): stored like any other value — the key appears in `keys()` and `get` returns `undefined`; no special-casing and no throwing.
- Singleton scope (first option): one module-level singleton shared across all imports and all tests, with no reset/clear export. Tests must therefore be order-independent or run in a fixed file order (see Module plan).
- Build scaffolding (first option): `package.json`, `tsconfig.json` and the `npm run build` / `npm test` scripts already exist on the target branch; this task adds only `src/store.ts` and `tests/store.test.ts` and touches no configuration.
- "Sorted ascending" means the default lexicographic sort of the key strings; tests use ASCII keys so no locale-aware comparator is involved.
- Test files other than `tests/store.test.ts` are isolated from it by the test runner's per-file module registry, so only the ordering inside this one test file matters.
- Consumers of this store (e.g. the orders plan's assumption of an exported `store` Map) interact through `set`/`get`/`keys` only; if a sibling module genuinely needs the raw `Map`, that is a change to this interface and must go through the spec, not this implementation.

## Module plan

- `src/store.ts` — the only source file added in this step.
  - `const store = new Map<string, unknown>()` (module-private, not exported).
  - `set(key, value)` → `store.set(key, value)`.
  - `get(key)` → `return store.get(key)`.
  - `keys()` → `return [...store.keys()].sort()`.
- `tests/store.test.ts` — added in this step, a single ordered scenario (tests run in file order and share the singleton, so state accumulates deliberately):
  1. `keys()` is `[]` before anything is set (must be the first test).
  2. Set `c`, `a`, `b` in that order; `keys()` returns `["a", "b", "c"]` — direct sets grow the store and the output is sorted.
  3. Round trip: `get` of each of those keys returns the value that was set.
  4. Overwrite: `set("b", newValue)`; `get("b")` returns `newValue` and `keys()` is still `["a", "b", "c"]`.
  5. `get("no-such-key")` returns `undefined` for a key that was never set.
  6. Fresh array: capture `keys()`, mutate the captured array (push/pop), call `keys()` again — unchanged.
  7. `set("z-undef", undefined)`; `keys()` now contains `"z-undef"` and `get("z-undef")` is `undefined`.
  8. Singleton: the values and keys set above are still visible from a second import site of the same module in the same test file (same instance, no per-import copy).

## Acceptance criteria

- **AC-1.** After `set("k", v)`, `get("k")` returns `v` for representative values (a string, a number and an object) — the set-then-get round trip.
- **AC-2.** `set("b", v1)` followed by `set("b", v2)` leaves `get("b")` equal to `v2`, and `keys()` output unchanged (still one `b` key, same sorted list).
- **AC-3.** `get` of a key that was never set returns `undefined` (e.g. `get("no-such-key")`), and does not throw.
- **AC-4.** Before any `set` call in the test run, `keys()` returns `[]` — the store starts empty.
- **AC-5.** After setting keys `c`, `a`, `b` (in that order), `keys()` returns exactly `["a", "b", "c"]` — all keys, sorted ascending, reflecting each direct `set` call and the store's growth.
- **AC-6.** The array returned by `keys()` is fresh: mutating a captured result (pushing or splicing) does not change the next `keys()` call's output.
- **AC-7.** `set(key, undefined)` makes the key appear in `keys()` while `get(key)` returns `undefined`.
- **AC-8.** State persists across import sites: keys and values set through one import of `src/store.ts` are visible through a second import of the same module (one shared singleton, no per-import state).
- **AC-9.** `npm run build` succeeds with `src/store.ts` present, and `npm test` passes with `tests/store.test.ts` added, with no other files changed.

## Risks

- Shared singleton without a reset means test ordering inside `tests/store.test.ts` is load-bearing: the "empty initially" case must run first and later cases must account for accumulated keys. If the runner shuffles or parallelises tests within a file, the scenario must be restructured (e.g. filter expectations) — but the module itself must not gain a `clear` export to make tests convenient.
- Interface drift with sibling plans: `orders-shared-store.plan.md` assumed a directly exported `store` Map; this spec (per the issue body, which names only `set`/`get`/`keys`) does not export it. Any consumer needing raw `Map` access requires a spec change.
- `get` on a key holding `undefined` is indistinguishable from a missing key except through `keys()`; tests must not assert a distinction `get` cannot provide.
- If the target branch lacks the build scaffolding, AC-9 fails for reasons outside this task's files; the scaffolding's existence is an assumption, not something this step fixes.
