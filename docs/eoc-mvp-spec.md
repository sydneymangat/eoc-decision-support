# MVP Specification: California EOC Decision-Support Application

**Version:** 0.1 (MVP definition)
**Framework alignment:** SEMS (Standardized Emergency Management System), NIMS/ICS, Cal OES resource ordering flow

---

## 1. Product Summary

A web application that supports activated Emergency Operations Centers (EOCs) in California by centralizing four things that today live in email, whiteboards, and spreadsheets:

1. **Incident report intake and classification** — structured capture of field and partner reports, classified by SEMS level and routed to the correct EOC function.
2. **Decision tracking** — a timestamped, attributable decision log for the EOC Director and Section Chiefs.
3. **SITREP generation** — assembly of Situation Reports from live data at the end of each operational period.
4. **Resource request management** — tracking requests through the SEMS upward flow (Local → Operational Area → Region → State).

**MVP goal:** A single jurisdiction's EOC (city or county Operational Area) can run one full activation — intake through demobilization — using the app as its system of record, producing defensible documentation for after-action review and FEMA Public Assistance cost recovery.

### Explicitly out of scope for MVP
- GIS/mapping layers and CAD integration
- Automated multi-agency data exchange (e.g., Cal EOC / WebEOC interoperability)
- Mass notification / public alerting (WEA, EAS)
- Mobile field-reporting app (mobile-responsive web is sufficient)
- AI-assisted classification (MVP uses rule-assisted manual classification; AI suggestion is a fast-follow)
- Damage assessment modules and FEMA forms automation

---

## 2. Domain Model (core concepts)

| Concept | Description |
|---|---|
| **Incident** | The overarching event (e.g., "River Fire 2026"). Has activation level (Level 3 monitoring / Level 2 partial / Level 1 full) and operational periods. |
| **Operational Period** | A defined time window (typically 12 or 24 hours) that scopes SITREPs, objectives, and shift assignments. |
| **Incident Report** | A discrete piece of incoming information (field report, 911 spillover, partner agency email, public report). Has source, timestamp, location, classification, status. |
| **SEMS Level** | One of: Field, Local Government, Operational Area, Region, State. |
| **EOC Function** | One of: Management, Operations, Planning/Intelligence, Logistics, Finance/Administration. |
| **Decision** | A recorded determination by an authorized role: what was decided, by whom, when, on what basis, superseding what. |
| **Resource Request** | A request for personnel, equipment, supplies, or mutual aid; modeled on the Cal OES 213RR flow with status lifecycle. |
| **SITREP** | A generated Situation Report snapshot for an operational period, with approval workflow and immutable published versions. |

---

## 3. Roles and Permissions

| Role | Description | Key permissions |
|---|---|---|
| **EOC Director** | Overall EOC authority (Management function) | Approve/publish SITREPs; record policy-level decisions; set activation level and operational periods; approve high-cost resource requests |
| **Section Chief** (Ops, Planning/Intel, Logistics, Finance/Admin) | Leads one EOC function | Record section decisions; reassign reports within section; approve resource requests within thresholds; edit their SITREP section |
| **Situation Status (SitStat) Analyst** | Planning/Intelligence unit staff | Triage and classify incoming reports; draft SITREPs; maintain situation board |
| **Resource Unit Coordinator** | Logistics staff | Create/update resource requests; track fulfillment; manage upward escalation to Op Area/Region/State |
| **Field/Partner Reporter** | Field units, DOCs, partner agencies, liaisons | Submit incident reports via form; view status of own reports only |
| **Finance/Admin Recorder** | Finance section staff | Attach cost data to decisions and resource requests; export cost-recovery documentation |
| **Read-Only Observer** | Elected officials, PIO, mutual-aid liaisons | View dashboards and published SITREPs; no edit rights |
| **System Admin** | IT/pre-incident setup | Manage users, roles, jurisdiction configuration, report intake channels |

Permission rules the MVP must enforce: role-based access checked server-side; every create/update/approve action written to an immutable audit log with user, timestamp, and before/after values.

---

## 4. Core Workflows

### Workflow A — Incident Report Intake & Classification
1. Report arrives via (a) in-app form, (b) public web form link, or (c) manual entry by SitStat from phone/radio/email.
2. Report lands in the **Triage Queue** with status `New`.
3. SitStat Analyst classifies it: SEMS level of origin, primary EOC function, priority (Life Safety / Property / Environment / Routine), and location (address or lat/long text field — no map in MVP).
4. System routes the report to the assigned function's queue; status becomes `Assigned`.
5. Section staff work the report; status moves through `In Progress` → `Resolved` or `Escalated` (escalation creates a linked decision or resource request).
6. Duplicate reports can be merged, preserving both originals in the audit trail.

### Workflow B — Decision Logging
1. An authorized role opens "Record Decision" from anywhere in the app (global action) or from a specific report/request (which auto-links context).
2. Decision captures: statement, decision-maker, function, timestamp (auto), rationale, information relied upon (links to reports), alternatives considered (optional), expiration/review time (optional).
3. Decisions are immutable once saved; corrections are made by recording a superseding decision linked to the original.
4. Decision log is filterable by operational period, function, and decision-maker, and exportable to PDF/CSV.

### Workflow C — SITREP Generation
1. At a configurable time before the end of each operational period, the system opens a **SITREP draft** pre-populated with: incident summary, activation level, report counts by status/priority/function, decisions recorded this period, resource request status summary, and open critical items.
2. Each Section Chief edits their function's narrative section; SitStat edits the situation summary.
3. EOC Director reviews, edits, and clicks **Publish**. Published SITREPs are versioned and immutable; a correction creates SITREP vN+1.
4. Published SITREPs are exportable as PDF and viewable by Read-Only Observers.

### Workflow D — Resource Request Lifecycle
1. Any section creates a request: item/kind/type, quantity, mission (what/where/when needed), requesting function, priority.
2. Logistics reviews: fills from local resources (`Filled – Local`), or escalates upward following SEMS flow — Local → Operational Area → Region (Cal OES Administrative Region) → State. Each escalation records who it was sent to and by what channel (phone/email/Cal EOC), since MVP has no system-to-system integration.
3. Status lifecycle: `Draft → Submitted → In Review → Sourcing → Ordered → En Route → Delivered → Demobilized` (or `Cancelled` / `Unable to Fill` at any point, with reason).
4. Finance can attach cost estimates and actuals to any request for cost-recovery export.
5. High-cost requests (threshold configurable per jurisdiction) require EOC Director approval before escalation.

### Workflow E — Activation Setup & Shift Change
1. Admin pre-configures jurisdiction, users, roles, and thresholds before any incident ("blue-sky setup").
2. On activation, EOC Director creates the Incident, sets the activation level, and defines Operational Period 1.
3. At shift change, the outgoing user's open items appear in a **handoff summary**; incoming staff acknowledge assignment transfer (acknowledgment is logged).

---

## 5. Epics, User Stories, and Acceptance Criteria

### Epic 1 — Report Intake & Classification

**US-1.1** — As a Field/Partner Reporter, I want to submit an incident report through a simple form so that the EOC receives structured information instead of unstructured phone calls and emails.
- **AC1:** Form requires: title, description, location text, reporter name/agency, contact info; optional: photo attachment (max 3 files, 10 MB each).
- **AC2:** Submission returns a report ID and confirmation within 2 seconds.
- **AC3:** Reporter can view the status of their own reports but no others.
- **AC4:** Form is usable on a phone browser (single column, no horizontal scroll at 375 px width).

**US-1.2** — As a SitStat Analyst, I want a triage queue of unclassified reports so that nothing incoming is lost or double-worked.
- **AC1:** Queue shows all `New` reports sorted oldest-first by default, with age indicator; reports older than 30 minutes are visually flagged.
- **AC2:** Opening a report locks it to my session; other analysts see "being triaged by [name]."
- **AC3:** I can classify SEMS level (5 fixed values), EOC function (5 fixed values), and priority in ≤ 4 clicks from the queue.
- **AC4:** Classification routes the report to the target function's queue within 5 seconds and notifies that section's active users in-app.

**US-1.3** — As a SitStat Analyst, I want to merge duplicate reports so counts and workload reflect reality.
- **AC1:** Merge preserves all source reports read-only and links them to the surviving report.
- **AC2:** Merge action, actor, and timestamp appear in the audit log.
- **AC3:** Status views and SITREP counts count merged sets as one report.

**US-1.4** — As a Section Chief, I want to reassign a misrouted report to another function so misclassification doesn't strand information.
- **AC1:** Reassignment requires selecting the new function and entering a reason (min 5 characters).
- **AC2:** Original classification remains visible in report history.

### Epic 2 — Decision Tracking

**US-2.1** — As the EOC Director, I want to record decisions with rationale and linked evidence so the jurisdiction has a defensible record for after-action review and litigation.
- **AC1:** A decision record captures: decision text (required), rationale (required), function, auto timestamp, auto decision-maker identity, and zero or more linked reports/requests.
- **AC2:** Saved decisions cannot be edited or deleted by any role, including System Admin.
- **AC3:** A superseding decision must reference the decision it replaces; the original displays a "Superseded by D-xxx" banner.
- **AC4:** Recording a decision takes ≤ 60 seconds for a trained user (validated in usability test).

**US-2.2** — As a Section Chief, I want to record decisions scoped to my function so the log reflects the real distribution of authority.
- **AC1:** Section Chiefs can record decisions tagged only to their own function; attempts otherwise are rejected server-side.
- **AC2:** Decisions above a configurable significance flag (e.g., "policy-level") prompt for EOC Director acknowledgment, tracked as acknowledged/pending.

**US-2.3** — As a Finance/Admin Recorder, I want to export the decision log filtered by operational period so documentation packages can be assembled for FEMA Public Assistance.
- **AC1:** Export produces PDF and CSV containing all decision fields plus links resolved to report IDs.
- **AC2:** Export completes in under 30 seconds for logs up to 1,000 decisions.
- **AC3:** PDF footer includes incident name, generation timestamp, and generating user.

### Epic 3 — SITREP Generation

**US-3.1** — As a SitStat Analyst, I want a SITREP draft auto-populated from live data so I spend my time on analysis, not copy-paste.
- **AC1:** Draft auto-includes: incident metadata, activation level, operational period, report counts by function/priority/status (delta vs. prior period), decisions this period, resource request pipeline summary, and a list of open Life Safety-priority reports.
- **AC2:** Auto-populated figures match the underlying data at draft-open time; a "refresh data" action updates them without losing narrative edits.
- **AC3:** Draft is generated in under 10 seconds.

**US-3.2** — As a Section Chief, I want to edit only my function's narrative section so parallel editing doesn't cause conflicts.
- **AC1:** Each function section is independently lockable; two users cannot edit the same section simultaneously.
- **AC2:** Section save shows last-edited-by and time.

**US-3.3** — As the EOC Director, I want to approve and publish the SITREP so there is exactly one authoritative version per operational period.
- **AC1:** Only the EOC Director (or designated deputy role) can publish.
- **AC2:** Published SITREPs are immutable and version-numbered; corrections require publishing a new version with a change note.
- **AC3:** Publication generates a PDF, notifies all active users in-app, and makes the SITREP visible to Read-Only Observers.

### Epic 4 — Resource Request Management

**US-4.1** — As a Resource Unit Coordinator, I want to create and track resource requests through a defined status lifecycle so nothing falls into a phone-call black hole.
- **AC1:** Request form captures: kind/type, quantity, mission description, needed-by date/time, delivery location, requesting function, priority, and estimated cost (optional).
- **AC2:** Status transitions are restricted to the defined lifecycle; skipping states requires a reason.
- **AC3:** Every status change records actor, timestamp, and optional note.
- **AC4:** A dashboard shows all requests grouped by status with age and needed-by countdown; requests past needed-by turn red.

**US-4.2** — As a Resource Unit Coordinator, I want to record upward escalation (Op Area → Region → State) so the SEMS chain is documented even though transmission is by phone/email in MVP.
- **AC1:** Escalation captures destination SEMS level, receiving contact, channel used, and time sent.
- **AC2:** The request displays its current SEMS level prominently.
- **AC3:** Escalation history is exportable per request as a one-page PDF suitable for inclusion in a 213RR package.

**US-4.3** — As the EOC Director, I want approval gates on high-cost requests so financial exposure is controlled during chaos.
- **AC1:** Requests with estimated cost above the jurisdiction's configured threshold cannot move past `Submitted` until Director approval.
- **AC2:** Approval/denial requires a note and is written to the decision log automatically as a linked decision.

**US-4.4** — As a Finance/Admin Recorder, I want to attach actual costs to requests so cost recovery documentation is complete.
- **AC1:** Cost entries capture amount, category (labor/equipment/materials/contract), vendor (optional), and supporting document upload.
- **AC2:** A cost summary export by function and category is available in CSV.

### Epic 5 — Activation, Roles, and Audit

**US-5.1** — As a System Admin, I want to configure jurisdiction, users, roles, and thresholds before an incident so activation setup takes minutes, not hours.
- **AC1:** Admin can create users with role assignments; users can hold different roles per incident.
- **AC2:** Jurisdiction settings include: name, SEMS level of the jurisdiction, cost-approval threshold, default operational period length.
- **AC3:** A "test incident" mode exists for exercises, clearly watermarked and excluded from real-incident reporting.

**US-5.2** — As the EOC Director, I want to activate an incident and manage operational periods so all data is correctly scoped.
- **AC1:** Incident creation requires name, type, activation level, and OP-1 start/end.
- **AC2:** Changing activation level is logged and displayed in the header banner for all users.
- **AC3:** Closing an operational period prompts SITREP status check (warn if unpublished) and opens the next period.

**US-5.3** — As any incoming shift user, I want a handoff summary of open items assigned to my role so shift change doesn't drop tasks.
- **AC1:** Handoff view lists open reports, in-flight resource requests, and pending approvals for the role, sorted by priority then age.
- **AC2:** Incoming user must click "Acknowledge handoff," which is timestamped in the audit log.

**US-5.4** — As a compliance stakeholder, I want a complete immutable audit trail so the record survives scrutiny.
- **AC1:** Every create/update/status-change/approve/publish action logs actor, timestamp, entity, and before/after values.
- **AC2:** Audit log is append-only at the database level (no UPDATE/DELETE grants on the audit table).
- **AC3:** Audit export is available to System Admin and EOC Director as CSV.

---

## 6. Non-Functional Requirements (MVP)

- **Availability:** Designed for degraded conditions — target 99.5% during activation; all pages functional on a 3G-class connection; no single page payload over 1 MB.
- **Concurrency:** Support 50 concurrent users per incident without degradation (typical county EOC full activation).
- **Security:** Role-based access enforced server-side; TLS everywhere; MFA for Director/Admin roles; CJIS-adjacent data handling assumptions documented even though MVP stores no CJIS data.
- **Data retention:** Incident data retained indefinitely by default (public records / cost recovery); jurisdictions own their data and can export everything (full JSON + PDFs).
- **Accessibility:** WCAG 2.1 AA for all operator-facing screens.
- **Time handling:** All timestamps stored UTC, displayed in incident local time with timezone label — critical for multi-region mutual aid later.

---

## 7. Suggested MVP Milestones

1. **M1 — Foundation:** Auth, roles, jurisdiction config, incident/OP model, audit logging.
2. **M2 — Reports:** Intake form, triage queue, classification, routing, merge/reassign.
3. **M3 — Decisions & Resources:** Decision log, resource request lifecycle, approval gates.
4. **M4 — SITREP:** Draft generation, sectioned editing, publish/versioning, PDF export.
5. **M5 — Hardening:** Handoff flow, exports, load test at 50 users, tabletop-exercise pilot with one jurisdiction.

**Definition of MVP done:** One jurisdiction completes a full-scale exercise (activation → 2 operational periods → demobilization) using only the app for report tracking, decisions, SITREPs, and resource requests, and the after-action documentation package is generated entirely from exports.
