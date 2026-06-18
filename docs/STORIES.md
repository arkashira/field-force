# STORIES.md  

## Overview  
**Product:** *field‑force* – a lightweight, affordable field‑operations management tool for small‑business owners.  
**Goal:** Enable owners to create, assign, and track jobs; manage reps and customers; and gain actionable insights—all from a simple web/mobile interface.  

---

## Epic 1 – Core Management (MVP)

| # | User Story |
|---|------------|
| **1.1** | **As a Business Owner, I want to create a new Customer record, so that I can store contact details and reference them when scheduling jobs.** |
| **1.2** | **As a Business Owner, I want to add, edit, and deactivate Field Representatives, so that I can keep my workforce roster up‑to‑date.** |
| **1.3** | **As a Business Owner, I want to create a Job (service request) with a description, location, and price, so that I can capture work that needs to be done.** |
| **1.4** | **As a Business Owner, I want to assign a Job to a specific Representative, so that the right person is responsible for execution.** |
| **1.5** | **As a Representative, I want to view a list of my assigned Jobs, so that I know what work I need to complete today.** |
| **1.6** | **As a Representative, I want to update the status of a Job (e.g., “In‑Progress”, “Completed”, “Cancelled”), so that the owner can see real‑time progress.** |

### Acceptance Criteria (applies to all stories in this epic)

- All forms have client‑side validation (required fields, proper email/phone formats).  
- Data is persisted in the PostgreSQL backend and reflected instantly in the UI (optimistic UI updates).  
- CRUD endpoints follow REST conventions (`/api/customers`, `/api/reps`, `/api/jobs`).  
- Role‑based access control: Owners have full CRUD rights; Reps can only read customers and update their own jobs.  
- UI is responsive (desktop & tablet) and meets WCAG AA contrast guidelines.  

---

## Epic 2 – Scheduling & Dispatch

| # | User Story |
|---|------------|
| **2.1** | **As a Business Owner, I want to view a calendar heat‑map of all upcoming Jobs, so that I can quickly spot workload spikes.** |
| **2.2** | **As a Business Owner, I want to drag‑and‑drop Jobs between Representatives on the calendar, so that I can re‑balance workloads efficiently.** |
| **2.3** | **As a Representative, I want to receive an email and in‑app notification when a new Job is assigned to me, so that I can act promptly.** |

### Acceptance Criteria

- Calendar displays jobs by date, color‑coded by status.  
- Drag‑and‑drop updates the job’s `assigned_rep_id` and triggers a notification.  
- Notifications are sent via SendGrid (email) and WebSocket push (in‑app).  
- Time‑zone handling respects the owner’s configured locale.  

---

## Epic 3 – Communication Log

| # | User Story |
|---|------------|
| **3.1** | **As a Representative, I want to add notes to a Job (text, photos, or files), so that I can record on‑site observations for future reference.** |
| **3.2** | **As a Business Owner, I want to view the full communication timeline for any Job, so that I can audit work quality and customer interactions.** |

### Acceptance Criteria

- Notes support rich‑text, image upload (max 5 MB), and PDF attachment.  
- Each note is timestamped and attributed to the author.  
- Communication timeline is displayed in reverse chronological order on the Job detail page.  
- Attachments are stored in S3‑compatible storage with signed URLs for secure access.  

---

## Epic 4 – Reporting & Analytics

| # | User Story |
|---|------------|
| **4.1** | **As a Business Owner, I want a Dashboard showing key metrics (jobs completed, revenue, average completion time), so that I can gauge business health at a glance.** |
| **4.2** | **As a Business Owner, I want to export a CSV report of Jobs filtered by date range and status, so that I can perform deeper analysis in external tools.** |

### Acceptance Criteria

- Dashboard widgets refresh every 5 minutes and are cached via Redis.  
- CSV export respects the current filter settings and includes all columns displayed in the Jobs table.  
- Export operation streams data to avoid memory blow‑up on large result sets.  

---

## Epic 5 – Mobile & Offline Support

| # | User Story |
|---|------------|
| **5.1** | **As a Representative, I want a mobile‑optimized web app that works offline and syncs when connectivity returns, so that I can continue working in the field without internet.** |
| **5.2** | **As a Representative, I want to see only my assigned Jobs when offline, so that I’m not overwhelmed with irrelevant data.** |

### Acceptance Criteria

- Service Worker caches the latest Jobs list for the logged‑in Rep.  
- Offline edits (status changes, notes) are stored in IndexedDB and synced via a background job on reconnection.  
- Conflict resolution follows “last write wins” with a UI warning if a server‑side change overrides the local edit.  

---

## Epic 6 – Billing Integration (Stretch)

| # | User Story |
|---|------------
