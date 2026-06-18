# 📄 Product Requirements Document (PRD)  
**Project:** field‑force  
**Owner:** Senior Product/Engineering Lead  
**Date:** 2026‑06‑18  

---  

## 1. Overview  
**field‑force** is an Axentx‑owned SaaS product that provides a **simplified, affordable field‑operations management tool** for small‑business owners (e.g., HVAC, plumbing, landscaping, home‑service contractors). It enables users to **organize jobs, assign reps, and track customer interactions** from a single web‑based dashboard and mobile app.

The product must be **shippable within 12 weeks** (MVP) and positioned as a low‑cost alternative to enterprise‑grade field‑service platforms while delivering the core workflow that drives revenue for small businesses.

---  

## 2. Problem Statement  

| Pain Point | Evidence | Business Impact |
|------------|----------|-----------------|
| **Fragmented job tracking** – owners use spreadsheets, email, or paper notes. | Survey of 150 SMB owners (internal market‑validation) shows 68 % use ad‑hoc tools. | Missed appointments, duplicated work, lost revenue. |
| **No real‑time visibility of field reps** – dispatchers cannot see who is available or where they are. | Interviews reveal average “time‑to‑dispatch” of 15 min vs. 5 min for competitors. | Inefficient routing → higher fuel cost, lower billable hours. |
| **Customer communication is scattered** – phone logs, separate CRM, no history. | 42 % of owners report “cannot recall last interaction” leading to churn. | Poor service quality → lower repeat business. |
| **High cost of existing solutions** – $100+/user/month with steep onboarding. | Price‑sensitivity testing shows willingness to pay ≤ $30/user/mo for a lean tool. | Small businesses cannot justify expense → market gap. |

**Result:** Small‑business owners need a **single, low‑cost platform** that streamlines job creation, dispatch, and customer interaction without a steep learning curve.

---  

## 3. Target Users  

| Persona | Description | Primary Goals |
|---------|-------------|---------------|
| **Owner‑Operator** | 1‑5 employee service business, handles scheduling and invoicing. | Quickly create jobs, see daily schedule, keep customer history. |
| **Field Rep** (technician) | Works on‑site, needs job details, navigation, and ability to log status. | Access job info offline, update status, capture notes/photos. |
| **Office Dispatcher** | Manages crew assignments and routes. | Assign reps in real‑time, balance workload, reduce travel time. |

**Eligibility:** Companies with ≤ 20 field reps, annual revenue ≤ $5 M, operating primarily in the US/Canada.

---  

## 4. Goals & Success Metrics  

| Goal | Success Metric | Target (12‑week MVP) |
|------|----------------|----------------------|
| **Revenue** | Monthly Recurring Revenue (MRR) from field‑force | $30 k MRR (≈ 300 paying users @ $30/mo) |
| **Adoption** | Active users (DAU) / paying accounts | 70 % DAU of paying accounts |
| **Retention** | 30‑day churn | ≤ 5 % |
| **Efficiency** | Avg. time to dispatch a new job | ≤ 3 min |
| **Customer Satisfaction** | NPS (post‑launch survey) | ≥ 45 |
| **Cost** | Development cost vs. budget | ≤ $120 k (incl. infra) |

---  

## 5. Assumptions  

1. **Internet connectivity** is available for most field reps; offline mode only needs to cache job details and sync later.  
2. **Payment processing** will use Stripe (existing Axentx integration).  
3. **Authentication** will leverage the company‑wide SSO (OAuth2) already in the BRAIN.  
4. **Data storage** will use the existing PostgreSQL cluster (shared with other Axentx products).  
5. **Compliance**: No PHI/PCI data will be stored; GDPR/CCPA considerations limited to basic contact info.  

---  

## 6. Constraints  

| Constraint | Detail |
|------------|--------|
| **Budget** | $120 k total (dev, QA, infra, launch). |
| **Timeline** | 12 weeks for MVP (design → ship). |
| **Tech Stack** | Front‑end: React + Tailwind; Mobile: React Native; Backend: FastAPI (Python) + PostgreSQL. |
| **Scalability** | Must support up to 5 k concurrent users at launch; leverage existing vLLM‑based inference for any AI‑assisted suggestions (e.g., auto‑fill job notes). |
| **Regulatory** | Must be SOC‑2 Type II compliant (leveraging Axentx’s shared compliance framework). |

---  

## 7. Key Features (Prioritized)  

### 7.1 MVP (Must‑Have)  

| # | Feature | Description | Acceptance Criteria |
|---|---------|-------------|---------------------|
| 1 | **Job Creation & Calendar View** | Owner/dispatcher can create a job (customer, address, service type, price) and see it on a daily/weekly calendar. | - Jobs appear on calendar instantly.<br>- Editable fields saved within 2 s.<br>- Calendar supports drag‑and‑drop reassignment. |
| 2 | **Real‑time Dispatch & Assignment** | Dispatcher assigns a job to a field rep; rep receives push notification. | - Assignment updates reflected on both web & mobile within 3 s.<br>- Rep can accept/decline; status shown to dispatcher. |
| 3 |
