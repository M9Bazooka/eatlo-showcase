# Eatlo — Key Technical Decisions

A deeper look at six decisions that shaped the system, written in problem → options → choice → reasoning → outcome form. These aren't textbook choices made in a vacuum — each one came out of a concrete constraint the product imposes: real money, real-time multi-party state, and a single person operating it all in production.

---

## 1. Raw SQL via `pg`, no ORM

**The Problem**
The system needs hand-tuned aggregate queries — GST breakdowns split into CGST/SGST, daily sales reports, and a combo-suggestion engine that mines 90 days of order-item co-occurrence — alongside simple CRUD. It also has a hard, non-negotiable rule: every monetary value is an integer number of paise, with zero tolerance for floating-point drift.

**Options Considered**
- An ORM (Sequelize / Prisma / TypeORM) for migrations, models, and query building
- Raw SQL with a thin query-builder layer
- Raw SQL with named, parameterised query strings (`db/queries.js`)

**What I Chose**
Raw, parameterised SQL via the `pg` driver, with reusable queries centralised in a `queries.js` module and business logic composing them inside controllers and domain-util modules.

**Why**
ORMs are excellent at generating the 80% of queries that look like simple CRUD — and a liability for the 20% that don't. The reporting and combo-mining queries here involve multi-table joins, window-style aggregates, and date-range filtering that would be awkward (and easy to get subtly wrong) through a query builder's abstraction. Raw SQL also makes the "money is always an integer" contract impossible to violate silently — there's no ORM type layer that might coerce a `NUMERIC` column to a JS float on the way out.

**Outcome**
Query logic is visible, reviewable, and exactly as fast as the SQL itself — no ORM-generated N+1s to hunt down. The cost is more boilerplate per query and fully manual schema management, which led directly to decision #2.

---

## 2. Inline, idempotent SQL migrations

**The Problem**
Schema needs to evolve continuously (16 migrations and counting) on a deploy target — Railway — that doesn't provide a separate "run migrations, then start the app" step as a first-class primitive. A failed or partially-applied migration on a production redeploy would be a serious incident for a system with paying customers and no dedicated ops team.

**Options Considered**
- A traditional migration framework with up/down scripts and a tracked migration-history table
- Manually running migrations against production before each deploy
- Numbered, fully idempotent `.sql` files (`CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`) executed automatically at application boot

**What I Chose**
The third option — every migration file is safe to run any number of times, in order, and migrations execute as part of the app's startup sequence.

**Why**
Idempotency turns "did this migration already run?" from a question that needs tracked state to answer into a question that doesn't need to be asked at all. That removes an entire category of deploy-time failure mode — the "redeploy fails because the migration already ran last time" incident — which is exactly the kind of thing that's costly to debug live and easy to prevent by construction.

**Outcome**
Sixteen migrations have shipped without a single migration-related production incident. The trade-off is explicit and accepted: schema changes are additive-only, with no down-migrations. At the current scale, that's the right call — the moment it isn't, it's a contained, well-understood piece of debt to revisit.

---

## 3. Shared-schema multi-tenancy with a defense-in-depth ownership layer

**The Problem**
Multiple restaurants' data — menus, orders, staff, payments — lives in one system. A single mis-scoped query is the difference between "works in the demo" and "Restaurant A can see Restaurant B's orders," which is the single most damaging bug class a multi-tenant SaaS can ship.

**Options Considered**
- Separate database per tenant (strong isolation, heavy operational overhead for dozens of small restaurants)
- Separate schema per tenant within one database (middle ground, still meaningful migration/connection complexity)
- Shared schema, with `restaurant_id` as a column-level tenant boundary on every owned table

**What I Chose**
Shared schema with `restaurant_id` foreign keys (cascading deletes) on every tenant-owned table — *plus* a separate `requireOwnership` middleware that re-checks, against an explicit allow-list of tables, that a requested resource belongs to the authenticated staff member's restaurant before the controller ever runs.

**Why**
At the scale of independent restaurants (not enterprise chains with compliance mandates for physical data separation), shared-schema is operationally the simplest model — one pool, one migration path, trivial cross-tenant analytics for the operator console. But "every query must remember to filter by `restaurant_id`" is a rule that depends on humans never making a mistake. The ownership middleware exists *because* that assumption is fragile: it's an independent, second check that doesn't trust the first one to have been written correctly.

**Outcome**
Two layers that fail closed independently: even if a controller's query were ever mis-scoped, the ownership check still 403s before any cross-tenant data could be returned. The allow-list (rather than dynamic table-name interpolation) also closes off SQL-injection-via-table-name as a class of risk entirely.

---

## 4. Server-side, transactional price snapshotting on order placement

**The Problem**
`POST /orders` is the financial heart of the product. If a client could influence the price recorded for an item, a modifier, or a discount — even slightly — that's a direct path to revenue loss, incorrect GST filings, and disputes with restaurant owners over "the bill doesn't match what the dashboard shows."

**Options Considered**
- Trust client-supplied prices (fast, but trivially exploitable and fragile to client bugs)
- Re-fetch and re-validate everything server-side, but outside a transaction (closes the trust gap, leaves a race-condition gap)
- Re-fetch, recompute, and persist everything inside a single database transaction before any response or broadcast

**What I Chose**
The order endpoint opens a transaction, re-fetches every menu item and modifier price from the database (ignoring whatever the client sent), computes the subtotal, resolves the single best-applicable discount, calculates GST — split into CGST/SGST where the restaurant's settings require it — and only commits once all of that is consistent. Nothing is broadcast over sockets until the commit succeeds.

**Why**
"Never trust the client for anything that affects money" is a security cliché for a reason — it's the single highest-leverage rule in a commerce system. Wrapping the whole computation in one transaction additionally guarantees that the kitchen, the customer, and the admin dashboard can never observe an order that the database itself doesn't durably contain — there's no window where a broadcast happens before a commit, or a partial write is visible to a concurrent read.

**Outcome**
An entire class of "the totals don't add up" bugs — the worst possible bug for a payments-adjacent product — is structurally impossible rather than merely unlikely. The cost is a few extra round-trips inside the transaction on the hot path of placing an order; an easy trade given what's being protected.

---

## 5. A two-tier cancellation model, not a single cancel path

**The Problem**
Customers misorder. Sometimes they realise immediately (before the kitchen has even seen it); sometimes they realise after the dish is already on the stove. A single cancellation policy can't serve both cases without being either exploitable (free cancellation of cooked food) or unfriendly (no cancellation at all for an honest mistake).

**Options Considered**
- One cancellation flow, free, regardless of item status
- One cancellation flow, always requiring staff approval
- Two distinct flows, branching on the item's current kitchen-workflow status

**What I Chose**
Items still in `pending`/`confirmed` can be cancelled instantly and for free by the customer — the kitchen hasn't started, so there's no cost to absorb. Items already `preparing`/`ready` instead create a `cancellation_request` that kitchen staff must explicitly approve or reject, optionally applying or waiving a `cancellation_charge`; either outcome triggers a transactional recalculation of the order's totals (and auto-cancels the parent order if it was the last active item).

**Why**
The right policy *depends on where the item is in the kitchen's workflow* — which is information the system already has. Branching on it means the policy matches how a real restaurant actually thinks about cancellations, rather than forcing the restaurant to adapt to a one-size-fits-all rule.

**Outcome**
More state to model (`cancellation_requests`, charge fields, `replaced_by_item_id` / `replacement_for_item_id` links for swaps) than a single path would need — but the resulting behaviour is something a restaurant owner immediately recognises as "how it should work," which is the actual measure of correctness for a domain-modelling decision like this.

---

## 6. Stateless JWTs with a server-side revocation list

**The Problem**
JWTs are attractive for stateless verification — no database round-trip on every authenticated request — but that statelessness is exactly what makes them impossible to invalidate before they expire. "Log out" and "I think my password leaked, kill all my sessions" are both real, common requests that a pure-JWT system structurally cannot satisfy.

**Options Considered**
- Pure stateless JWTs (fast, but un-revocable before expiry)
- Full server-side session storage (revocable, but reintroduces a DB round-trip on every request and gives up JWTs' main advantage)
- Stateless JWTs carrying a unique `jti`, checked against a lightweight revocation list on each request

**What I Chose**
Each issued token carries `{ staffId, role, restaurantId, jti }`; logout and password-reset write that token's `jti` to a `token_blacklist` table (with its own expiry, cleaned up automatically), and `authenticate` checks the blacklist on every request before trusting the token's claims.

**Why**
This keeps the common case — verifying a token — cheap and stateless, while making the *rare* but security-critical case — revoking one — possible without rearchitecting the whole auth model into full session storage. Keying the blacklist on a short random ID rather than the full token keeps the check fast and the storage small.

**Outcome**
"Log out" and "reset my password" both immediately and verifiably kill the old token, closing a real security gap, at the cost of one indexed lookup per authenticated request — a cost that scales with active sessions, not with total users, and stays small in practice.
