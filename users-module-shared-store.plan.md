# Users module on the shared store

Task: #58
Kind: implementation

## Goals

- Add `src/users.ts` exporting `User`, `addUser` and `userName`, storing each user record in the shared store module from T-1 so that other modules can discover users via `store.keys()`.
- Add `tests/users.test.ts` covering the behaviours listed in the acceptance criteria, runnable via `npm test`.

## Non-goals

- No implementation or change of `src/store.ts`; the store module already exists (T-1) and is used as-is.
- No deletion, update, or lookup-by-name API; only add and read-by-id.
- No persistence beyond what the store module itself provides, no I/O, no CLI entry point, no wiring into `npm start`.
- No handling of non-string inputs at runtime (TypeScript callers cannot pass anything else to `addUser`).

## Behaviour and data

- Each user is a record `{ id: number, name: string }` where `name` is the trimmed input (JavaScript `String.prototype.trim()` semantics) and `id` is a positive integer.
- ID allocation comes from a module-local counter that starts at 1 for a fresh module; the first `addUser` call returns id `1`, and each subsequent successful call returns the previous id plus 1 (`2`, `3`, ...). Duplicate names do not reuse or dedupe ids: `addUser("Ada")` twice yields ids `1` and `2`.
- `addUser(name)`:
  - Trims `name`. If the trimmed name is `""` (empty or whitespace-only input, e.g. `""`, `"   "`, `"\t"`), it throws `Error` **before** allocating or consuming an id; the counter is unchanged, so the next successful call returns the sequential id.
  - Otherwise stores the record under a fresh id in the shared store and returns that same record (`name` trimmed, e.g. `addUser("  Ada  ")` returns `{ id, name: "Ada" }`).
  - Never throws for a non-empty-after-trim string input.
- Storage: exactly one store entry per user. The key is `user:<id>` where `<id>` is the decimal id without padding (e.g. `user:1`). The value stored is the `User` record itself. No other keys are written, so `store.keys()` grows by exactly one per successful `addUser` call and only when it succeeds.
- `userName(id)`:
  - Reads the entry with key `user:<id>` from the store; if it exists, returns the stored `name` (already trimmed at storage time).
  - If there is no such entry (including unknown ids such as a negative number, `0`, or an id larger than any allocated), returns `undefined`.
- Whitespace inside the name is preserved; only outer whitespace is removed (`"Ada  Lovelace"` stays `"Ada  Lovelace"`).

## Public interfaces

- File: `src/users.ts` (ES module, compiled by the project's TypeScript build).
- Import: `import { store } from "./store";` — `store` is the singleton exported by `src/store.ts` (T-1) with `get(key)`, `set(key, value)` and `keys()`.
- Export: `export interface User { id: number; name: string }`
- Export: `export function addUser(name: string): User`
  - Parameter: `name` — may contain leading/trailing whitespace, be empty or whitespace-only.
  - Returns: the stored `User` record with the newly allocated id and the trimmed name.
  - Errors: throws `Error` (not a subclass, and no non-Error value) when `name.trim() === ""`; throws nothing otherwise.
- Export: `export function userName(id: number): string | undefined`
  - Parameter: `id` — any number; ids outside the allocated range simply miss in the store.
  - Returns: the stored trimmed name for an existing user id, otherwise `undefined`.
- No other exports (no default export, no counter export, no helper functions).

## Assumptions

- The store module from T-1 is present at `src/store.ts` and exports a named singleton `store` with `get(key)`, `set(key, value)` and `keys()`; store values are typed as `unknown`/`string`, so `src/users.ts` casts on read (`as User | undefined`) and the module does not modify the store's API.
- `userName` reads through the store rather than from a local map, so `userName` reflects what is actually stored.
- ID allocation uses a module-local counter (fresh module ⇒ first id is 1); it does not inspect existing store entries, so a store pre-populated with user keys outside this module's lifetime is out of scope.
- Because the counter is module state, tests that assert absolute id values (`1`, `2`, ...) must run against a fresh module load; a single test file loading the module once and asserting sequential ids satisfies this.
- `store.keys()` growth of exactly one per user assumes no other store entries are written during the tests; tests count the delta of `store.keys()` around each call rather than absolute key counts, so pre-existing keys from other modules do not break them.
- "Trimmed" is `String.prototype.trim()`; tests use plain spaces, tabs and newlines only.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed.

## Module plan

- `src/users.ts` — the only source file changed in this step.
  - `let nextId = 1;` module-local counter.
  - `addUser(name)`: `const trimmed = name.trim();` if `trimmed === ""` throw `Error`; otherwise `const user = { id: nextId++, name: trimmed };` `store.set(\`user:${user.id}\`, user);` `return user;`
  - `userName(id)`: `const user = store.get(\`user:${id}\`) as User | undefined; return user?.name;`
- `tests/users.test.ts` — added by the test-writing step, asserting the cases in the acceptance criteria.

## Acceptance criteria

- **AC-1.** In a fresh module, the first successful `addUser` call returns `{ id: 1, name: <trimmed input> }`.
- **AC-2.** Successive successful `addUser` calls return ids that increment by exactly 1 (e.g. 1, 2, 3 for three calls).
- **AC-3.** `addUser("  Ada  ")` returns a record with `name === "Ada"`, and `userName` for that id returns `"Ada"` — the stored and returned names are trimmed.
- **AC-4.** Two `addUser` calls with the same name (e.g. `"Ada"` twice) return distinct ids (`n` and `n+1`).
- **AC-5.** `addUser("")`, `addUser("   ")` and `addUser("\t")` each throw `Error`, and each leaves the counter unchanged: the next successful `addUser` returns the sequential id that the previous successful call returned plus 1.
- **AC-6.** `userName(999)` (an id never allocated), `userName(0)` and `userName(-1)` each return `undefined`.
- **AC-7.** Each successful `addUser` call increases the number of keys returned by `store.keys()` by exactly one, and failed calls (empty/whitespace-only names) increase it by zero.
- **AC-8.** `npm run build` succeeds with `src/users.ts` present, and `npm test` passes with `tests/users.test.ts` importing from `src/users.ts` and `src/store.ts`.

## Risks

- If T-1's store module is not yet merged or its exports differ from the assumed `store` singleton shape, `src/users.ts` will not compile; the Public interfaces section fixes the assumed store API as the single source of truth.
- The value type of the store is `unknown`/`string`; if the store serialises values to strings, the read-side cast must round-trip. Tests read back through `userName`, which will catch any serialisation mismatch.
- Module-local counter means id values are only deterministic for a fresh module load; a test suite that re-imports the module between assertions must not assume ids continue from previous values.
