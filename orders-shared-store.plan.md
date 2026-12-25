# Orders module on the shared store and users

Task: #59
Kind: implementation

## Goals

- Add a single TypeScript module `src/orders.ts` exporting `Order`, `addOrder` and `ordersOf`, layered on the shared store and the users module (tasks T-1 and T-2, already present when this step runs).
- Add `tests/orders.test.ts` covering the behaviours listed in Acceptance criteria.
- Everything compiles under `npm run build` and passes `npm test` alongside the existing store and users modules.

## Non-goals

- No changes to `src/store.ts` or `src/users.ts`; orders read the shared store but never mutate user or store code.
- No deletion, update or cancellation of orders; orders are immutable once stored.
- No order pricing, quantities, timestamps, status fields or multi-item carts — an order is exactly `{ id, userId, item }`.
- No persistence beyond the in-memory shared store (no files, no database, no `NODE_ENV`-dependent behaviour).
- No CLI or `npm start` wiring.
- No pagination or filtering on `ordersOf` beyond the single `userId` argument.

## Behaviour and data

- Storage: every order is stored in the shared store singleton under the key `order:<id>` (e.g. order 1 lives at key `"order:1"`); the value is the full `Order` record. Keys `order:*` never equal user keys, which live in the `user:*` namespace.
- Order ids: allocated by orders alone, starting at 1. The next id is `1 + (the largest numeric id n among existing store keys of the form "order:n")`, or 1 when no order exists. Because the id is derived from the store only after validation, a failed `addOrder` consumes no id and the next successful order is sequential.
- Independence from users: user ids come from the users module's own counter; creating or not creating users never shifts order ids, and creating orders never shifts user ids. Order id 1 is the first order regardless of how many users exist.
- `addOrder(userId, item)`:
  1. If no user with id `userId` exists (the store has no `user:<userId>` key), throws `Error` and stores nothing. The user is checked before the item so an unknown user always raises the unknown-user error.
  2. Trims `item` with `String.prototype.trim()` semantics.
  3. If the trimmed item is the empty string (i.e. `item` was empty or whitespace-only), throws `Error` and stores nothing.
  4. Otherwise stores `{ id, userId, item: trimmedItem }` at key `order:<id>` and returns `id`.
- `ordersOf(userId)`: returns every stored order whose `userId` equals the argument, sorted by `id` ascending. It never throws: an unknown user or an existing user with no orders yields `[]`. The returned records are the full stored records `{ id, userId, item }` with the trimmed item.
- Error behaviour: both failure modes throw plain `Error` instances (not subclasses, not non-Error values) with a message that names the problem (`Unknown user: <userId>` / `Item must be a non-empty string`); tests assert only that an `Error` is thrown, not the exact message text.
- Purity: no I/O, no environment dependence (including `NODE_ENV`); the only shared state is the store singleton.

## Public interfaces

- File: `src/orders.ts` (ES module compiled by the project's TypeScript build).
- Export: `export interface Order { id: number; userId: number; item: string }`
  - `id`: the order's own sequential id, starting at 1.
  - `userId`: the id of the user the order belongs to.
  - `item`: the trimmed item string (never empty, never with leading/trailing whitespace).
- Export: `export function addOrder(userId: number, item: string): number`
  - Parameter `userId`: id of an existing user.
  - Parameter `item`: item description; leading/trailing whitespace is trimmed before storing.
  - Returns: the new order id (the number stored as the record's `id` and used in its store key).
  - Throws: `Error` when `userId` does not match an existing user (nothing stored); `Error` when `item.trim()` is `""` (nothing stored). In both failure cases no id is consumed and no store key is added.
- Export: `export function ordersOf(userId: number): Order[]`
  - Parameter `userId`: id of any user, existing or not.
  - Returns: array of the stored `Order` records for that user, ascending by `id`; `[]` when there are none (including unknown users).
  - Throws: never.
- No other exports (no default export, no counter export, no helper functions).

## Assumptions

- T-1 (`src/store.ts`) exports a shared singleton `store` that is a `Map<string, unknown>` with a `keys()` method, as referenced by the issue (`store.keys()` grows by one per order). `src/orders.ts` imports it directly, with an import specifier consistent with the one `src/users.ts` uses (e.g. `./store.js` under NodeNext ESM).
- T-2 (`src/users.ts`) stores users in that same shared store under keys `user:<id>` with sequential ids starting at 1, and exports a way for tests to create users (e.g. `addUser(name: string): { id: number; name: string }`). Orders detect user existence purely via the store key `user:<userId>`, so no users API needs to be imported by `src/orders.ts`.
- Order key namespace is `order:<id>`; user key namespace is `user:<id>`; these cannot collide because the prefixes differ.
- "Trimmed" and "whitespace-only" use `String.prototype.trim()` semantics; tests use plain spaces, tabs and newlines only (no exotic Unicode whitespace).
- When both the user and the item are invalid, the unknown-user error is raised (user checked first); the observable contract tested is only "an `Error` is thrown and nothing is stored".
- Tests in `tests/orders.test.ts` may reset the store between cases (e.g. `store.clear()`); since id derivation is based on store contents, a reset returns the order counter to 1 — this is intended behaviour, not a leak.
- No changes to `package.json`, `tsconfig.json`, or build/test configuration are needed; the project already supports TypeScript modules in `src/` and tests matching `tests/**`.

## Module plan

- `src/orders.ts` — the module added by the implementation step.
  - `import { store } from "./store.js"` (specifier per Assumptions).
  - `interface Order` as specified; `addOrder` and `ordersOf` per Public interfaces.
  - Internal helpers (not exported): `nextOrderId()` scanning `store.keys()` for `order:<n>` keys, and the storage write `store.set(\`order:${id}\`, record)`.
- `tests/orders.test.ts` — added in this step, asserting exactly the cases in Acceptance criteria; imports `store` from `src/store.ts`, a user-creation function from `src/users.ts`, and `addOrder`/`ordersOf`/`Order` from `src/orders.ts`.

## Acceptance criteria

- **AC-1.** With no prior orders, `addOrder` of a valid user returns `1`, and `ordersOf` of that user returns `[{ id: 1, userId, item }]`.
- **AC-2.** Order ids are independent of users: after creating any number of users, the first `addOrder` still returns `1`; creating a new user after orders exist does not consume or shift order ids (the next order continues the sequential order sequence).
- **AC-3.** `addOrder` returns the new id as a number, and for an order created with `item = "  tea  "` the record returned by `ordersOf` is exactly `{ id, userId, item: "tea" }` — full record shape with the trimmed item.
- **AC-4.** `addOrder` with a `userId` that matches no existing user throws `Error`, adds no store key (`store.keys()` size unchanged), and the next successful `addOrder` returns the id the failed call would have had (no gap in the sequence).
- **AC-5.** For a valid user, `addOrder(userId, "")`, `addOrder(userId, "   ")` and `addOrder(userId, "\t\n")` each throw `Error` and store nothing; the next successful order for that user is sequential.
- **AC-6.** `ordersOf` for an existing user who has no orders returns `[]`, and `ordersOf` for an unknown (never created) user id returns `[]`; neither call throws.
- **AC-7.** For one user with several orders (e.g. created in the order that yields ids 2, 1, 3 after a reset, or 1, 2, 3 otherwise), `ordersOf(userId)` returns them sorted by `id` ascending.
- **AC-8.** Each successful `addOrder` adds exactly one key to the shared store, of the form `order:<id>` holding the full record; `store.keys()` grows by exactly one per order, and order keys never equal user keys (e.g. after one user and one order the store contains both `user:1` and `order:1`).
- **AC-9.** `npm run build` succeeds with `src/orders.ts` present, and `npm test` passes with `tests/orders.test.ts` against the store and users modules from T-1 and T-2.

## Risks

- Interface drift with T-1/T-2: if the store singleton is not exported as a `Map` named `store`, or users are not keyed as `user:<id>`, the import and the existence check must be adjusted; the Public interfaces section here only pins `src/orders.ts`, not the upstream modules.
- If tests cannot reset the shared store, id derivation across test cases still works (ids keep increasing), but the "first order gets id 1" case must then run before any other order is created — test ordering matters.
- Whitespace definition mismatch: a test using non-standard whitespace (e.g. U+00A0) would fail under `String.prototype.trim()`; tests should use plain spaces, tabs and newlines only.
