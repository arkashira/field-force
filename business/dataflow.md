Generated `dataflow.md` for **field-force**.

The architecture is shaped by the two constraints that actually matter for small-business field teams:

- **Offline-first sync** — reps create work in cellular dead zones, so the device's local queue is treated as a first-class data source. The sync endpoint uses client-supplied idempotency keys + last-write-wins on `updated_at` + an append-only `events` log, so a full day of offline work replays cleanly with no dupes or lost updates.
- **Defense-in-depth tenant isolation** — `org_id` is asserted three times (JWT claim → middleware → Postgres RLS), so one forgotten `WHERE` clause can't leak one business's customers to another.

Six tiers as requested, each with an ASCII block diagram + component bullets:
1. **External sources** — rep mobile, owner SPA, offline device queue, Stripe/Twilio/Calendar webhooks, CSV import (with auth/cadence table)
2. **Ingestion** — gateway/WAF, REST+WebSocket API, dedicated sync endpoint, HMAC-verified webhook receiver
3. **Processing** — tenant-scoping middleware, job-state machine, async worker pool, job queue
4. **Storage** — Postgres w/ RLS, S3 (presigned-only), Redis
5. **Query/serving** — tenant-scoped read API, materialized rollups, read replica
6. **Egress** — owner dashboard, rep schedule push, exports, signed outbound accounting webhooks

**Auth boundaries** are explicit: Boundary A (public edge — JWT-gated except HMAC webhooks) and Boundary B (internal VPC, RLS as second line). Deliberately kept to one Postgres / one Redis / one object store to fit a founder-sized ops budget rather than microservice sprawl.

Note: the file at `/tmp/dataflow.md` previously held a `medtech-engineers` dataflow (different product) — I overwrote it with the field-force content.