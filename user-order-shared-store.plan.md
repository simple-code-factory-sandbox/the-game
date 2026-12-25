# M4 demo B: user and order modules on a shared in-memory store

Task: #45
Kind: split

## Goals

- Add three TypeScript modules under `src/` — a shared in-memory key-value store (`store.ts`), a users module on top of it (`users.ts`), and an orders module on top of both (`orders.ts`) — each independently useful, reviewable and acceptable on its own.
- All three modules compile under the project's build (`npm run build`) and are covered by unit tests discoverable by the project's test mask (`tests/**`, `**/*.test.ts`), reporting to `reports/junit/*.xml` via `npm test`.

## Reason

- The issue explicitly asks for three independently useful parts; each can be implemented, reviewed and accepted separately, and the purpose of the task is to demonstrate the factory splitting one task into linked tasks.
- `users.ts` and `orders.ts` both depend on `store.ts`; `orders.ts` additionally depends on `users.ts` for its user-existence check. The dependency chain is small and acyclic, so three sequential tasks are sufficient; no parallelism or further decomposition is needed.

## Non-goals

- No persistence beyond process lifetime, no file or network I/O, no environment dependence (including `NODE_ENV`).
- No deletion, update or listing APIs beyond the ones specified (no `delete`, no "all users", no "all orders").
- No CLI entry point, no wiring into `npm start`, no printing to stdout.
- No input validation beyond what is specified (no type checking of runtime arguments, no integer range checks on ids).
- No exact key-format guarantees: the `user:`/`order:` prefixes are an implementation detail (see Assumptions).

## Behaviour and data

Shared store (`src/store.ts`):

- One module-level singleton `Map<string, unknown>` backs the three named exports; all importers share the same instance within a process.
- `set(key, value)` stores `value` under `key`; setting an existing key replaces its value and does not change the key set.
- `get(key)` returns the stored value, or `undefined` when the key was never set or was not set to a defined value.
- `keys()` returns every stored key as a `string[]`, sorted in ascending order (JavaScript default lexicographic string sort); the array is a snapshot, and mutating it must not affect the store.
- Setting `undefined` as a value is not specially supported: `set(k, undefined)` behaves like never having set `k` as far as `get(k)` is concerned (returns `undefined`), but is not an error.

Users (`src/users.ts`):

- A user record is `{ id: number; name: string }`, stored in the shared store under a user-namespaced key (exact key format is an implementation detail; it must not collide with order keys or arbitrary caller keys).
- Ids are positive integers starting at 1, produced by a counter used only by the users module (independent of the orders counter). `addUser` never reuses an id, even after errors.
- `addUser(name)` trims `name`; if the trimmed name is empty it throws an `Error` and stores nothing (no id is consumed). Otherwise it stores the record with the trimmed name and returns the new id.
- Duplicate names are allowed: calling `addUser` twice with the same name creates two distinct users with distinct ids.
- `userName(id)` returns the `name` of the stored user with that id, or `undefined` when no such user exists.

Orders (`src/orders.ts`):

- An order record is `{ id: number; userId: number; item: string }`, stored in the shared store under an order-namespaced key that must not collide with user keys.
- Ids are positive integers starting at 1, produced by a counter used only by the orders module (independent of the users counter).
- `addOrder(userId, item)` first checks that a user with id `userId` exists (by querying the users module): if not, it throws an `Error` and stores nothing (no order id is consumed). It then trims `item`; if the trimmed item is empty it throws an `Error` and stores nothing. Otherwise it stores the record with the trimmed item and returns the new order id.
- `ordersOf(userId)` returns all order records whose `userId` matches, sorted by `id` ascending, as `{ id, userId, item }[]`. For an unknown user id, or an existing user with no orders, it returns `[]`.

Cross-module behaviour:

- Because all records live in one singleton store, `store.keys()` reflects every user and order record created by either module, mixed with any keys set directly via `store.set`.
- `store.keys()` sorts purely lexicographically; no guarantee is made about user keys interleaving with order keys beyond that single ordering.

## Public interfaces

- File: `src/store.ts` (ES module, compiled by the project's TypeScript build).
  - `export function set(key: string, value: unknown): void`
  - `export function get(key: string): unknown` — returns the stored value or `undefined`.
  - `export function keys(): string[]` — all stored keys, ascending sort, fresh array each call.
  - No other exports (no default export, no store object, no clear/reset helper).

- File: `src/users.ts` (imports `set`, `get`, `keys` from `./store`).
  - `export interface User { id: number; name: string }`
  - `export function addUser(name: string): number` — returns the new id; throws `Error` when `name.trim() === ""`.
  - `export function userName(id: number): string | undefined` — trimmed stored name, or `undefined` for unknown id.
  - No other exports (no user list, no delete, no counter export).

- File: `src/orders.ts` (imports `set`, `get` from `./store` and `userName` from `./users`).
  - `export interface Order { id: number; userId: number; item: string }`
  - `export function addOrder(userId: number, item: string): number` — returns the new order id; throws `Error` when no user with `userId` exists or when `item.trim() === ""`.
  - `export function ordersOf(userId: number): Order[]` — matching records sorted by `id` ascending; `[]` for unknown or orderless user.
  - No other exports (no delete, no counter export).

- Test files (written by each task for its own module): `tests/store.test.ts`, `tests/users.test.ts`, `tests/orders.test.ts`, runnable via `npm test` and emitted as JUnit XML under `reports/junit/`.

## Assumptions

- All module-level decisions come from the engineer's answers: named exports backed by one singleton; ids positive integers from 1 with independent per-module counters; `addOrder` returns the new order id; `ordersOf` returns full order records; `get`/`userName` return `undefined` and `ordersOf` returns `[]` for missing data; `addOrder` on an unknown user throws and stores nothing; `keys()` and `ordersOf()` are sorted; duplicate names allowed; module-specific namespaced keys with implementation-detail prefixes; name and item are trimmed and rejected with an `Error` if empty after trimming.
- "Sorted" for `keys()` means ascending lexicographic order using JavaScript's default `Array.prototype.sort()` on strings; for `ordersOf` it means ascending by numeric `id`.
- Overwriting an existing key with `set` replaces the value; the acceptance criteria do not depend on the old value surviving.
- A failed `addUser` or `addOrder` (validation or unknown user) consumes no id: the next successful call returns the id the failed call would have had.
- Record keys must be unique across the whole store; the modules satisfy this with distinct namespaces so a user id `n` and order id `n` never collide, and must not overwrite keys a test may have set directly (e.g. via `store.set`).
- Tests use only the public interfaces above and the exact prefixes stay unasserted; where tests need to observe store growth they compare key counts or membership, not exact key strings.
- As in demo A, no changes to `package.json`, `tsconfig.json` or build/test configuration are needed; they already support TypeScript modules in `src/` and JUnit reporting.
- Each task below also writes its own test file; tests are written against only this plan's Public interfaces, so tasks may be implemented by different people without coordination beyond the plan.

## Tasks

### T-1: In-memory key-value store module

Add `src/store.ts` with the singleton-backed `set`, `get` and `keys` exactly as specified in Public interfaces, plus `tests/store.test.ts` covering: set-then-get round trip; overwrite replacing the value; `get` returning `undefined` for unknown keys and for values never set; `keys()` returning all keys sorted ascending and reflecting both direct `set` calls and store growth; `keys()` returning a fresh array (mutating the result does not affect the store); `keys()` being empty initially. Accept when `npm run build` and `npm test` pass with only this module and its tests added.

### T-2: Users module on the shared store

Add `src/users.ts` with `User`, `addUser` and `userName` exactly as specified in Public interfaces, plus `tests/users.test.ts` covering: first user gets id 1 and ids increment by 1 across successive calls; `userName` returns the trimmed stored name; duplicate names yield distinct ids; whitespace-only and empty names throw `Error` and consume no id (next successful `addUser` returns the sequential id); `userName` on an unknown id returns `undefined`; user records appear in the shared store (`store.keys()` grows by one per user). Accept when `npm run build` and `npm test` pass with the store module already present.

Blocked by: T-1

### T-3: Orders module on the shared store and users

Add `src/orders.ts` with `Order`, `addOrder` and `ordersOf` exactly as specified in Public interfaces, plus `tests/orders.test.ts` covering: first order gets id 1 with its own counter independent of users (creating users does not shift order ids and vice versa); `addOrder` returns the new id and `ordersOf` returns the full `{ id, userId, item }` record with the trimmed item; unknown `userId` throws `Error` and stores nothing (no id consumed, next valid order sequential); empty or whitespace-only `item` throws `Error` even for a valid user; `ordersOf` for an existing orderless user and for an unknown user both return `[]`; multiple orders for one user come back sorted by id ascending; order records appear in the shared store and never collide with user keys (`store.keys()` grows by exactly one per new order). Accept when `npm run build` and `npm test` pass with the store and users modules already present.

Blocked by: T-1, T-2

## Risks

- Key-collision subtlety: because callers can `set` arbitrary keys directly, a poorly chosen internal key format could overwrite test data; tests should not assert exact internal key strings, and the modules must use namespaces an ordinary test key (like `"x"`) cannot collide with.
- `undefined` as a store value: `get` cannot distinguish "key absent" from "value is undefined"; the plan resolves this by declaring both yield `undefined`, and modules must never store `undefined` as a record value.
- Sorting ambiguity: "sorted" could be read as insertion order or numeric-suffixed order; the plan pins lexicographic ascending for `keys()` and ascending `id` for `ordersOf`, and tests must only use data where both readings agree or follow the pinned definition.
- Cross-module test interference: the singleton store persists across tests in one process; tests for users and orders must not assume an empty store and should tolerate records created by other tests (count deltas, not absolute contents, where possible).
