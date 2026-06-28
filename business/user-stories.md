Generated `user-stories.md` for **field-force** — 13 stories across 4 epics.

**Epic 1 — Jobs & Scheduling** (the wedge): fast job creation, drag-drop schedule+assign, status lifecycle, recurring jobs.
**Epic 2 — Field Rep Mobile**: day's job list, offline-first field updates, signature + on-site payment capture.
**Epic 3 — Customer Records & Comms**: unified customer history, automated reminders, "on my way" notification.
**Epic 4 — Owner Visibility & Money**: daily ops dashboard, CSV revenue export, rep productivity summary.

Each story carries 3–5 acceptance criteria and an S/M/L estimate (6 S / 7 M / 0 L — deliberately small to honor the "simplified + affordable" hypothesis).

Two opinionated calls I baked in for the downstream chain:
- **MVP loop** = US-1.1 → 1.2 → 1.3 → 2.1 → 2.2 → 4.1 (create → schedule/assign → field update → dashboard). Proves the core hypothesis before any CRM/billing build.
- **Defensible sliver** = offline-first field capture (US-2.2) + no-show-killing reminders (US-3.2) — what separates this from "a shared calendar" or a generic CRM.
- **Scope guardrail**: flagged routing/payroll/inventory/accounting as out-of-bounds since the validated pain is explicitly *anti-complexity* (the ServiceTitan/Jobber gap).

Note: the file previously held stories for a different product (`agent-orchestra`) — I overwrote it with the field-force pack.