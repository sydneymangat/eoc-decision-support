# Operational Workflow: Field Report Intake → EOC Action

**Companion to:** MVP Specification v0.1
**Scope:** The primary information pipeline during activation, from a report originating at the Field level through classification, section action, closure, and aggregation into SITREPs and dashboards.

---

## 1. Workflow at a Glance

| # | Step | SEMS flow position | EOC section | Responsible role | Status transition | Primary dashboard output |
|---|------|-------------------|-------------|------------------|-------------------|--------------------------|
| 1 | Report origination | Field → Local Gov / Op Area (upward info flow) | External (Field/DOC/partner) | Field/Partner Reporter | — → `New` | Intake ticker (reports/hr by source) |
| 2 | Intake & duplicate screen | Local Gov / Op Area EOC | Planning/Intelligence | SitStat Analyst | `New` → `In Triage` | Triage queue depth, oldest-item age |
| 3 | Verification & classification | Local Gov / Op Area EOC | Planning/Intelligence | SitStat Analyst | `In Triage` → `Assigned` (or `Merged` / `Info Filed`) | Classification throughput, priority mix |
| 4 | Section receipt & ownership | Local Gov / Op Area EOC | Assigned function (Ops/Log/Fin/Mgmt/P-I) | Section Chief → assigned staff | `Assigned` → `In Progress` | Section queue by priority, SLA breach flags |
| 5a | Action: decision required | Local Gov / Op Area EOC | Management or owning section | EOC Director / Section Chief | `In Progress` (+ linked Decision) | Decisions this OP, pending Director acks |
| 5b | Action: resource required | Op Area → Region → State (upward request flow) | Logistics (+ Finance for cost) | Resource Unit Coordinator | `In Progress` (+ linked Request); request follows own lifecycle | Resource pipeline by status, needed-by countdown |
| 5c | Action: information only | Local Gov / Op Area EOC | Planning/Intelligence | SitStat Analyst | `In Progress` → `Resolved` | Situation board, SITREP feed |
| 6 | Execution & monitoring | Op Area → Field (downward tasking via Ops/DOC) | Operations | Ops staff / Ops Chief | `In Progress` (status notes) | Stale-item alerts, open Life Safety list |
| 7 | Resolution & verified closure | Local Gov / Op Area EOC | Owning section | Staff resolves; Section Chief verifies | `In Progress` → `Resolved` → `Closed` | Closure rate, mean time to resolve |
| 8 | Aggregation & SITREP feed | Op Area → Region/State (upward reporting) | Planning/Intelligence | SitStat Analyst / EOC Director | No report change; SITREP `Draft` → `Published` | Director common operating picture; published SITREP |

**SEMS orientation:** Information flows *upward* (Field → Local → Operational Area → Region → State) in steps 1–3 and 8. Mission tasking and resources flow *downward* in step 6. Resource requests that cannot be filled locally flow *upward* in step 5b. Lateral coordination (city-to-city, agency-to-agency) is recorded as report source metadata in MVP, not a separate channel.

---

## 2. Step Detail

### Step 1 — Report Origination

**SEMS:** Field Response level (field units, incident command posts), Local Government DOCs, or partner agencies at the Operational Area level. This is the upward information flow entering the EOC boundary.
**Section/Role:** External to the EOC. Submitted by a Field/Partner Reporter via in-app form, public web form, or relayed by phone/radio and entered by SitStat (entry channel is recorded).

**Validation rules (client + server):**
- Required: title (≥ 5 chars), description (≥ 20 chars), location text, reporter name, agency/affiliation, callback contact.
- Attachments: max 3 files, 10 MB each, images/PDF only; virus-scanned before storage.
- Public form: CAPTCHA + rate limit (5 submissions/hour/IP); public-sourced reports are auto-tagged `Unverified public`.
- Timestamps: submission time auto-captured in UTC; reporter may add an "observed at" time which cannot be in the future.

**Status:** — → `New`.
**Dashboard output:** Intake ticker — reports per hour by channel and source type; spike detection (>3× rolling hourly average) highlights the ticker for SitStat.

### Step 2 — Intake Queue & Duplicate Screen

**SEMS:** Local Government or Operational Area EOC (whichever this jurisdiction is configured as).
**Section/Role:** Planning/Intelligence — SitStat Analyst.

**Validation rules:**
- Opening a report locks it to the analyst's session (visible "being triaged by [name]"); locks auto-expire after 10 minutes of inactivity.
- System surfaces duplicate candidates: same normalized location text + title similarity above threshold within a 60-minute window. Analyst must explicitly accept or dismiss each suggestion — no silent auto-merge.
- Reports older than 30 minutes in `New` are visually flagged; older than 60 minutes escalates an in-app alert to the Planning/Intel Section Chief.

**Status:** `New` → `In Triage`. Merge path: duplicate reports → `Merged` (read-only, linked to the surviving report; counted as one everywhere downstream).
**Dashboard output:** Triage queue depth, oldest-unclassified age, count of >30-minute flags, merge count this operational period.

### Step 3 — Verification & Classification

**SEMS:** The analyst records the SEMS level of *origin* (Field / Local Government / Operational Area / Region / State) — this drives downstream reporting rollups and tells the EOC where in the chain the information entered.
**Section/Role:** Planning/Intelligence — SitStat Analyst.

**Classification captured (all required):**
1. SEMS level of origin — fixed 5-value enum.
2. Primary EOC function — Management / Operations / Planning-Intelligence / Logistics / Finance-Administration.
3. Priority — Life Safety / Property / Environment / Routine.
4. Source credibility — Confirmed / Probable / Unconfirmed.

**Validation rules:**
- All four classifications required before the report can leave triage; server rejects partial classification.
- Selecting Life Safety triggers a confirmation prompt (prevents fat-finger priority inflation) and immediately notifies the target section's active users plus the EOC Director's alert feed.
- `Unconfirmed` + Life Safety auto-creates a linked verification task assigned to the target section — unverified life-safety information is routed for action *and* flagged, never held back for verification first.
- Classification must complete in ≤ 4 clicks from the queue (usability AC from the MVP spec).

**Status:** `In Triage` → `Assigned`. Non-actionable informational items may go directly to `Info Filed` (visible on the situation board, skips section queues).
**Dashboard output:** Classification throughput (reports/analyst/hour), priority mix donut, credibility mix, misroute rate (reassignments ÷ classifications — a triage quality signal).

### Step 4 — Section Receipt & Ownership

**SEMS:** Within the EOC; no level change.
**Section/Role:** The assigned function's Section Chief, who assigns an owner (staff member or self).

**Validation rules:**
- Assignment SLA: Life Safety reports must have a named owner within 10 minutes of routing; all others within 30 minutes. Breaches flag on the section dashboard and the Director's COP.
- Misrouted reports: reassignment to another function requires a reason (≥ 5 chars); original classification is preserved in history; the report re-enters the receiving section's queue at the top of its priority band.
- A report cannot enter `In Progress` without a named individual owner — "the section is on it" is not an accepted state.

**Status:** `Assigned` → `In Progress`.
**Dashboard output:** Per-section queue grouped by priority with age; SLA breach count; ownership coverage (percentage of in-progress items with an active-shift owner — drops at shift change until handoff acknowledgment).

### Step 5 — Action Determination (three branches; a report may take more than one)

#### 5a — Decision required
**SEMS:** Within the EOC. Policy-level decisions sit with Management; tactical decisions with the owning section.
**Role:** EOC Director (policy) or Section Chief (tactical/section-scoped).
**Validation:** Decision text + rationale required; decision-maker and timestamp auto-captured; source report auto-linked; decisions are immutable — corrections only by superseding decision referencing the original; Section Chiefs can tag only their own function (enforced server-side); decisions flagged "policy-level" require EOC Director acknowledgment, tracked acknowledged/pending.
**Status effect:** Report remains `In Progress` with a linked Decision (D-xxx).
**Dashboard output:** Decision log stream filtered to current OP; pending Director acknowledgments; decisions-by-function count feeding the SITREP draft.

#### 5b — Resource required
**SEMS:** This is where the workflow leaves the local level. Fill locally if possible; otherwise escalate upward one level at a time — Local Government → Operational Area → Cal OES Administrative Region → State. Each escalation records destination level, receiving contact, channel used (phone/email/Cal EOC), and time sent, since MVP transmission is out-of-band.
**Section/Role:** Logistics — Resource Unit Coordinator; Finance attaches costs; EOC Director approves above the cost threshold.
**Validation:** Kind/type, quantity, mission, needed-by, delivery location, requesting function, priority required; estimated cost above the configured threshold blocks progress past `Submitted` until Director approval (approval auto-writes a linked decision); lifecycle transitions restricted (`Draft → Submitted → In Review → Sourcing → Ordered → En Route → Delivered → Demobilized`, with `Cancelled`/`Unable to Fill` exits requiring a reason); skipped states require a reason note.
**Status effect:** Report remains `In Progress` (or moves to `Escalated` if the report's resolution is wholly dependent on the request) with a linked Request (R-xxx).
**Dashboard output:** Resource pipeline board grouped by status; needed-by countdown (past-due turns red); current SEMS level per open request; approval bottleneck queue.

#### 5c — Information only
**SEMS:** Within the EOC; contributes to the upward reporting flow at Step 8.
**Section/Role:** Planning/Intelligence — SitStat Analyst updates the situation board.
**Validation:** A situation-board tag (topic + geography label) is required so the item is retrievable for SITREP assembly.
**Status effect:** `In Progress` → `Resolved` directly (no field action required).
**Dashboard output:** Situation board updates; item is queued into the next SITREP draft's auto-populated content.

### Step 6 — Execution & Monitoring

**SEMS:** Downward flow — the EOC tasks field action through the Operations Section to DOCs and field units (mission tasking, not command; field ICS retains tactical command).
**Section/Role:** Operations staff coordinate; the report owner posts status notes.

**Validation rules:**
- Stale-item rule: any Life Safety report in `In Progress` without a status note for 2 hours triggers a nudge to the owner and a flag to the Section Chief (4 hours for other priorities).
- Status notes are append-only with actor and timestamp.
- Linked resource requests surface their current state inline on the report — the owner never has to leave the report to know whether the strike team is `En Route`.

**Status:** Remains `In Progress`; the audit trail accumulates.
**Dashboard output:** Stale-item alert list; open Life Safety items with time-in-state; the Director's COP shows the count of items in progress > 4 hours as an attention signal.

### Step 7 — Resolution & Verified Closure

**SEMS:** Within the EOC.
**Section/Role:** Report owner resolves; Section Chief verifies closure for Life Safety items (two-person rule); other priorities close on owner resolution.

**Validation rules:**
- Resolution note required (≥ 10 chars) describing outcome.
- A report cannot close while a linked resource request is in an open state — the request must reach `Delivered`, `Cancelled`, or `Unable to Fill`, or the closer must record an explicit reason for closing around it.
- Life Safety closures enter `Resolved` and require Section Chief verification to reach `Closed`; unverified resolutions older than 1 hour flag on the section dashboard.
- Closure notifies the original reporter (in-app or email) with the resolution summary — closing the loop back down the SEMS chain.

**Status:** `In Progress` → `Resolved` → `Closed`.
**Dashboard output:** Closure rate this OP, mean time to resolve by priority, reopened-report count (a quality signal — closures that bounce back).

### Step 8 — Aggregation & SITREP Feed

**SEMS:** Upward reporting — the published SITREP is the jurisdiction's formal situation flow to the next SEMS level (Op Area → Region → State), transmitted out-of-band in MVP.
**Section/Role:** Planning/Intelligence assembles; Section Chiefs edit their sections; EOC Director publishes.

**Validation rules:**
- SITREP draft auto-populates from live data (counts by function/priority/status with deltas vs. prior OP, decisions this OP, resource pipeline summary, open Life Safety list, situation board items tagged this OP); "refresh data" updates figures without clobbering narrative edits.
- Section narrative locking prevents concurrent edits to the same section.
- Only the EOC Director (or designated deputy) can publish; published versions are immutable and numbered; corrections publish vN+1 with a change note.
- Closing an operational period warns if the SITREP is unpublished.

**Status:** SITREP `Draft` → `In Review` → `Published`.
**Dashboard output:** The Director's common operating picture — activation level banner, totals and deltas by function/priority/status, pending approvals (resource + policy-decision acks), SLA and stale-item flags, resource pipeline summary, last-published SITREP link. Read-Only Observers see published SITREPs and the COP in view-only mode.

---

## 3. Report Status State Machine

```
            ┌──────────── merge ────────────┐
            ▼                               │
New ──► In Triage ──► Assigned ──► In Progress ──► Resolved ──► Closed
            │                          │                ▲
            │                          └── Escalated ───┘
            └──► Info Filed                (resource-dependent)
```

**Transition rules:**
- Every transition records actor, timestamp, and (where required) a reason note; all transitions are append-only audit events.
- Backward transitions: `Resolved` → `In Progress` (reopen, reason required); `Assigned` → `In Triage` (declassify, SitStat only, reason required). No other backward moves.
- Terminal states: `Closed`, `Merged`, `Info Filed`. Terminal reports are read-only; corrections happen via a new linked report.
- `Escalated` is a sub-state of active work meaning "blocked pending an upward SEMS resource action" — it keeps the report visible in stale-item monitoring rather than letting it hide in `In Progress`.

---

## 4. Validation Rule Catalog (consolidated)

| ID | Rule | Enforced at | Failure behavior |
|----|------|-------------|------------------|
| V-01 | Required intake fields (title, description, location, reporter, contact) | Client + server | Reject with field-level errors |
| V-02 | Attachment limits (3 files, 10 MB, image/PDF) + virus scan | Server | Reject file, keep report |
| V-03 | Public form rate limit + CAPTCHA + `Unverified public` tag | Server | Throttle; tag auto-applied |
| V-04 | Triage lock with 10-min inactivity expiry | Server | Lock released, queue position restored |
| V-05 | Duplicate suggestions require explicit accept/dismiss | Server | No silent merges |
| V-06 | Four-part classification required (SEMS, function, priority, credibility) | Server | Report cannot leave `In Triage` |
| V-07 | Life Safety confirmation prompt + immediate notifications | Client + server | Priority not saved until confirmed |
| V-08 | Unconfirmed Life Safety spawns linked verification task | Server | Automatic; cannot be suppressed |
| V-09 | Assignment SLA (10 min Life Safety / 30 min other) | Server (timer) | Dashboard flag + Chief notification |
| V-10 | Reassignment requires reason; history preserved | Server | Reject without reason |
| V-11 | Named individual owner required for `In Progress` | Server | Transition blocked |
| V-12 | Decisions immutable; supersede-only corrections | Server + DB grants | Edit/delete rejected for all roles |
| V-13 | Section Chiefs record decisions only for own function | Server | 403 with audit entry |
| V-14 | Resource request lifecycle transitions restricted; skips need reason | Server | Invalid transition rejected |
| V-15 | Cost threshold gate → Director approval → auto-linked decision | Server | Request held at `Submitted` |
| V-16 | Escalation metadata required (level, contact, channel, time) | Server | Escalation not recorded without all fields |
| V-17 | Stale-item nudges (2 hr Life Safety / 4 hr other) | Server (timer) | Owner nudge + Chief flag |
| V-18 | Resolution note ≥ 10 chars; open linked requests block closure | Server | Closure rejected or reason required |
| V-19 | Life Safety two-person closure (owner + Chief verify) | Server | Held at `Resolved` |
| V-20 | SITREP publish restricted to Director/deputy; versions immutable | Server | 403; corrections via vN+1 |
| V-21 | OP close warns on unpublished SITREP | Client + server | Confirmation required |
| V-22 | All timestamps UTC, displayed incident-local with TZ label | System-wide | N/A (design invariant) |

---

## 5. Dashboard Output Map

| Dashboard | Primary audience | Fed by steps | Key widgets |
|-----------|------------------|--------------|-------------|
| Intake ticker | SitStat, P/I Chief | 1 | Reports/hr by channel, spike highlight |
| Triage queue | SitStat | 2–3 | Queue depth, oldest age, >30-min flags, dup suggestions |
| Section boards (×5) | Section Chiefs, staff | 4–7 | Priority-grouped queue, SLA breaches, stale items, ownership coverage |
| Decision log | Director, Chiefs, Finance | 5a | OP-filtered stream, pending acks, export |
| Resource pipeline | Logistics, Director | 5b | Status board, needed-by countdown, SEMS level per request, approval bottleneck |
| Situation board | All EOC staff | 3, 5c | Tagged items by topic/geography, Life Safety open list |
| Director COP | EOC Director, Observers (read-only) | All | Activation banner, totals + deltas, pending approvals, alert flags, last SITREP |
| SITREP workspace | P/I, Chiefs, Director | 8 | Draft with live-data refresh, section locks, publish/version history |

---

## 6. Cross-Cutting Behaviors

- **Shift change:** All step ownerships (triage locks, report owners, request coordinators) appear in the outgoing shift's handoff summary; incoming staff must acknowledge (timestamped) before ownership coverage metrics return to green.
- **Audit:** Every validation rejection, not just every success, is logged — rejected transitions are diagnostic gold for after-action review.
- **Degraded mode:** If timers/notifications fail, the workflow still functions manually; SLA and stale-item rules degrade to visual flags computed at page load rather than push alerts.
- **Priority inversion guard:** Section boards always sort Life Safety above everything regardless of age; a 5-minute-old Life Safety item outranks a 6-hour-old Routine item.
