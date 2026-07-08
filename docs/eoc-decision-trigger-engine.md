# Decision-Trigger Engine Specification

**Companion to:** MVP Specification v0.1 and Operational Workflow document
**Purpose:** A rules engine that continuously evaluates hazard data feeds and internal report activity, and converts threshold crossings into *recommendations* — never autonomous actions — for EOC activation, escalation, and protective measures.

---

## 1. Engine Model

### 1.1 Design principles

1. **Human in the loop, always.** The engine recommends; the EOC Director (or Duty Officer when not activated) accepts, modifies, or dismisses. Every disposition is written to the decision log with the triggering evidence linked. The engine has no authority to change activation level, publish alerts, or task resources.
2. **Evidence-attached recommendations.** Every fired rule carries its inputs (feed values, report IDs, timestamps) so the recommendation is auditable years later.
3. **Fail toward human attention.** Feed outages, stale data, and parse errors generate a "monitoring degraded" notice rather than silent rule suppression.
4. **All thresholds are jurisdiction-configurable.** Values below are defensible defaults for a California city/Operational Area; every number lives in an admin-editable rule table, versioned, with changes audit-logged.

### 1.2 Severity tiers → EOC activation mapping

| Tier | Name | Maps to (CA convention) | Meaning |
|------|------|------------------------|---------|
| T0 | Watch | Steady state | Duty Officer awareness item; no posture change |
| T1 | Enhanced monitoring | EOC Level 3 (monitoring) | Duty Officer actively tracking; key staff notified |
| T2 | Partial activation | EOC Level 2 | Selected sections staffed; SITREP cycle begins |
| T3 | Full activation | EOC Level 1 | All sections staffed; full operational tempo |

The engine outputs a recommended tier per hazard. The jurisdiction's overall recommended posture is the **maximum across all active hazards** (multi-hazard rule, §7.1).

### 1.3 Rule schema

Every rule is a record with these fields:

```yaml
rule_id: WF-02                    # hazard prefix + number
hazard: wildfire
name: Confirmed fire start near jurisdiction
condition:                        # boolean expression over inputs
  all:
    - feed: calfire_incidents
      field: distance_to_boundary_mi
      op: "<="
      value: 10
    - feed: calfire_incidents
      field: status
      op: in
      value: [new, active]
verification: confirmed_or_two_sources   # none | single_source | confirmed_or_two_sources
persistence: 0m                   # condition must hold this long before firing
evaluation_interval: 5m           # how often the rule is checked
recommended_tier: T1
recommended_actions: [A-WF-1, A-WF-2]    # references into the action library
escalation:                       # optional compound that upgrades this rule
  when: { rule: WF-RFW-ACTIVE, is: fired }
  then_tier: T2
cooldown: 60m                     # min gap between repeat firings of same rule+subject
expiry: 4h                        # recommendation auto-expires if not dispositioned
de_escalation:                    # hysteresis — see §7.3
  condition_clear_for: 12h
  requires_human_close: true
```

**Verification levels.** `none` = machine feed alone may fire (e.g., a USGS earthquake solution). `single_source` = one credible report or feed. `confirmed_or_two_sources` = either a Confirmed-credibility report in the app or two independent inputs — used where false positives are costly (e.g., "fire crossed trigger line").

### 1.4 Inputs the engine can reference

| Input class | Examples | Refresh |
|---|---|---|
| External feeds | NWS/NOAA alerts API (watches/warnings), USGS earthquake feed + ShakeMap, CAL FIRE incident feed, DWR/CDEC river gauges, CNRFC forecast stages, utility outage/PSPS feed | 1–5 min polling |
| Internal app data | Report counts by priority/function/geography, credibility ratings, resource pipeline state, stale-item counts | Real-time |
| Sensors (optional) | Local weather stations (wind, RH, temp), stream gauges, facility generators | Per sensor |
| Manual declarations | Duty Officer "manual trigger" entries (e.g., phone call from Op Area) | On entry |
| Security telemetry | SOC/SIEM alert severity, EDR detections, uptime monitors for CAD/911, SCADA anomaly flags | Real-time via webhook |

**MVP note:** external feeds are read-only polls of public APIs; security telemetry arrives via a signed webhook from the jurisdiction's SOC tooling. No feed is load-bearing — every rule can also be fired manually by the Duty Officer with a reason note.

---

## 2. Wildfire

### 2.1 Required data inputs
NWS fire-weather products (Fire Weather Watch, Red Flag Warning), CAL FIRE incident feed (location, acreage, containment, status), local RAWS/weather stations (sustained wind, gusts, relative humidity, temperature), utility PSPS notifications and outage counts, evacuation zone status from the Operational Area (manual entry in MVP), and internal reports tagged fire/smoke.

### 2.2 Trigger rules (defaults)

| Rule | Condition (defaults) | Verification | Tier | Key actions |
|------|---------------------|--------------|------|-------------|
| WF-RFW | Fire Weather Watch issued for jurisdiction zone | none | T0 | Duty Officer ack; pre-position awareness |
| WF-01 | Red Flag Warning active for jurisdiction zone | none | T1 | Notify Fire liaison; verify staffing rosters; stand up weather monitoring |
| WF-02 | New/active fire ≤ 10 mi of boundary | single_source | T1 | Open incident in monitoring mode; contact Op Area fire duty officer |
| WF-03 | Fire ≤ 5 mi **and** Red Flag active (compound of WF-01+WF-02) | single_source | T2 | Partially activate (Ops, Planning/Intel, PIO liaison); begin 12-hr SITREP cycle |
| WF-04 | Evacuation warning or order issued anywhere in Op Area intersecting jurisdiction, **or** fire crosses a pre-mapped trigger line | confirmed_or_two_sources | T3 | Full activation; care-and-shelter tasking to Logistics; traffic-control coordination |
| WF-05 | PSPS de-energization affecting ≥ 5% of customer meters | none | T1 (≥ 20% → T2) | Generator status checks on critical facilities; medical-baseline outreach task |
| WF-06 | ≥ 3 Confirmed Life Safety fire/smoke reports in app within 30 min, same geography tag | confirmed (by definition) | Escalate current tier +1 | Push cluster to Ops as a single grouped item |

### 2.3 Escalation logic
WF rules stack: WF-01 alone is posture; WF-02 arriving while WF-01 is active auto-evaluates WF-03. Distance thresholds evaluate against pre-loaded jurisdiction boundary geometry; "trigger lines" are jurisdiction-defined geographic lines (ridgelines, highways) entered at configuration time — crossing one is deliberately a T3 event because trigger lines exist precisely to pre-make that decision on a calm day.

### 2.4 Example
Tuesday 14:10 — NWS issues a Red Flag Warning (WF-01 fires, T1 recommended; Duty Officer accepts; decision D-041 logged automatically as "accepted engine recommendation WF-01"). 16:40 — CAL FIRE feed shows a new 30-acre fire 8 mi northeast (WF-02 fires; compound WF-03 evaluates true → T2 recommended with evidence: feed record + RFW). Director accepts, activates Ops + Planning/Intel. 19:55 — Op Area issues an evacuation warning for a zone overlapping the city's northeast edge; Duty Officer manually confirms via phone and marks the input Confirmed (WF-04 fires → T3). Director accepts; full activation logged with the entire evidence chain attached.

---

## 3. Earthquake

### 3.1 Required data inputs
USGS real-time earthquake feed (magnitude, depth, epicenter), USGS ShakeMap (estimated MMI intensity across jurisdiction), pre-loaded critical facility list with coordinates (dams, hospitals, bridges, fire stations, water/wastewater plants), internal report stream, and utility outage feed.

### 3.2 Trigger rules (defaults)

| Rule | Condition (defaults) | Verification | Tier | Key actions |
|------|---------------------|--------------|------|-------------|
| EQ-01 | M ≥ 4.0 within 50 km, or felt-report cluster | none | T0→T1 | Facility self-inspection checklist pushed to departments; Duty Officer situation check |
| EQ-02 | M ≥ 5.0 within 50 km **or** ShakeMap MMI ≥ VI anywhere in jurisdiction | none | T2 | Partial activation; windshield-survey tasking; utility status poll; muster report to Op Area within 60 min |
| EQ-03 | M ≥ 6.0 within 100 km **or** MMI ≥ VII in jurisdiction | none | T3 | Full activation; safety-assessment (ATC-20) program initiation; mutual aid readiness check |
| EQ-04 | Any qualifying quake **and** ≥ 5 Life Safety reports within 30 min | confirmed reports | Escalate +1 tier | Consolidated damage cluster to Ops; consider proclamation drafting task to Management |
| EQ-05 | M ≥ 4.5 within 25 km of any listed dam/levee-critical facility | none | T1 (facility-specific) | Inspection request to facility owner/DSOD contact; downstream population advisory prep (draft only) |
| EQ-06 | Aftershock M ≥ 5.0 while EOC active for mainshock | none | Maintain/extend current tier | Re-run facility checks; note in current OP SITREP |

### 3.3 Escalation logic
Earthquake rules fire on machine data alone (speed matters; USGS solutions are authoritative), but tier *increases beyond the initial recommendation* require report-based evidence (EQ-04) — this prevents a moderately-sized but deep, harmless quake from over-activating. ShakeMap MMI takes precedence over raw magnitude/distance when both are available, since intensity at the jurisdiction is what matters.

### 3.4 Example
03:12 — USGS posts M5.3, 22 km away, depth 9 km. EQ-02 fires within 90 seconds (T2 recommended). Duty Officer accepts from mobile; partial activation begins. 03:40 — ShakeMap updates to MMI VI-VII in the city's older downtown; seven Life Safety reports (gas odor ×3, facade collapse ×2, water main ×2) arrive by 03:55. EQ-04 fires → T3 recommended with the seven report IDs attached. Director accepts at 04:02; the proclamation-drafting task auto-appears in Management's queue.

---

## 4. Flood

### 4.1 Required data inputs
CDEC/USGS river gauge stages for pre-configured gauges (each with monitor/flood/danger stage values), CNRFC forecast stages (24/48/72-hr), NWS flood products (Flood Watch, Flood Warning, Flash Flood Warning), QPF and observed rain-rate from local gauges, reservoir release notifications (manual entry in MVP), levee patrol reports (internal reports tagged levee), and antecedent soil-saturation flag (manual toggle set by Public Works after sustained wet periods).

### 4.2 Trigger rules (defaults)

| Rule | Condition (defaults) | Verification | Tier | Key actions |
|------|---------------------|--------------|------|-------------|
| FL-01 | Any configured gauge observed or forecast ≥ monitor stage within 48 hr | none | T1 | Begin gauge-watch cycle (4-hr checks); Public Works liaison notified; sandbag site readiness check |
| FL-02 | Gauge forecast ≥ flood stage within 24 hr, **or** NWS Flood Warning for jurisdiction | none | T2 | Partial activation (Ops, Logistics); low-lying area notification prep; pump station status poll |
| FL-03 | Gauge observed ≥ danger stage, **or** Confirmed levee distress report (boils, seepage, slumping) | confirmed_or_two_sources | T3 | Full activation; evacuation decision package to Director; flood-fight resource requests initiated |
| FL-04 | NWS Flash Flood Warning covering jurisdiction | none | T1 (T2 if saturation flag set) | Storm patrol tasking; underpass/known-flooding-point checks |
| FL-05 | Rain rate ≥ 0.5 in/hr sustained 3 hr **and** saturation flag set | sensor | T2 | Localized flooding posture; storm drain crew callout recommendation |
| FL-06 | Reservoir release notice exceeding downstream channel capacity threshold | manual entry | T2 | Downstream timeline modeling task to Planning/Intel; coordinate with releasing agency |

### 4.3 Escalation logic
Flood is the most forecast-driven hazard, so rules distinguish **observed** vs **forecast** conditions: forecast crossings recommend posture and preparation actions; observed crossings and Confirmed field evidence (levee distress) drive T3. Persistence windows apply to rain-rate rules (the 3-hr sustained requirement in FL-05) to avoid firing on a single cell. De-escalation uses long hysteresis — stages must remain below monitor stage for 24 hr *and* the receding limb confirmed on the forecast before the engine recommends stand-down.

### 4.4 Example
Thursday — CNRFC forecasts the river gauge to reach monitor stage Saturday morning (FL-01, T1; accepted). Friday 21:00 — forecast revised: flood stage expected within 18 hr (FL-02, T2; Director activates Ops and Logistics, SITREP cycle begins). Saturday 10:30 — levee patrol submits a report: seepage with sediment at station 14+50, marked Confirmed by the patrol supervisor. FL-03 fires (T3) with the report and gauge trace attached; Director accepts and the evacuation decision package template opens in Management's queue.

---

## 5. Cyber Incident

### 5.1 Required data inputs
SOC/SIEM alert webhook (severity, affected system, detection type), EDR/AV detections, uptime monitors for pre-designated critical systems (CAD/911 interfaces, public-safety radio consoles, financial systems, permit systems, water/wastewater SCADA), identity-provider alerts (privileged credential compromise, mass MFA failures), and manual reports from IT staff. Also a pre-loaded criticality catalog: every monitored system tagged Tier-A (life safety), Tier-B (essential government), Tier-C (routine).

### 5.2 Trigger rules (defaults)

| Rule | Condition (defaults) | Verification | Tier | Key actions |
|------|---------------------|--------------|------|-------------|
| CY-01 | Ransomware/encryption behavior confirmed on any city system | single_source (SOC confirm) | T2 | Quiet partial activation; isolate-and-preserve guidance to IT; notify Cal-CSIC and CISA; legal/insurance carrier notification tasks |
| CY-02 | Tier-A system (CAD/911 interface, PS radio) unavailable > 10 min, cause unknown or malicious | none (uptime monitor) | T3 | Full activation; manual-dispatch continuity procedures; mutual aid dispatch coordination |
| CY-03 | SCADA anomaly on water/wastewater flagged malicious or unexplained | single_source | T2 | Ops-technology bridge with utility staff; regulatory notification checklist (state water board) |
| CY-04 | Privileged credential compromise or mass MFA-failure event | single_source | T1 | Forced credential rotation task; heightened SOC monitoring; freeze on high-risk changes |
| CY-05 | ≥ 2 distinct Tier-B systems degraded within 60 min | none | T2 | Treat as coordinated event; incident commander designation from IT + EOC liaison |
| CY-06 | Public-facing defacement or data-exposure claim (including credible extortion contact) | single_source | T1 (T2 if data exposure confirmed) | PIO holding statement prep; evidence preservation; law-enforcement (FBI field office) notification task |

### 5.3 Escalation logic — cyber-specific behaviors
- **Quiet mode:** CY-triggered activations default to restricted visibility — trigger details, affected-system names, and recommendation cards are visible only to Management, the IT liaison role, and Planning/Intel leads. Cyber details never auto-populate into SITREP drafts; the SITREP shows a Director-approved summary line only. This prevents operational security failures and premature disclosure.
- **Out-of-band assumption:** if the trigger engine's own host is in scope of compromise, the Duty Officer can run the entire flow from the printed playbook; every CY rule has a manual-fire equivalent, and the engine's audit log is exportable continuously for exactly this reason.
- **Convergence rule:** a cyber event that produces physical-world effects (SCADA → water pressure loss) fires the corresponding physical-hazard actions too (e.g., potable water advisories under the flood/utility action set).

### 5.4 Example
09:20 — EDR flags mass file-encryption behavior on two file servers; SOC confirms at 09:31 (CY-01 fires, T2, quiet mode). Director accepts; IT isolates segments; Cal-CSIC and CISA notification tasks complete by 10:15 with confirmation numbers recorded. 11:05 — permit system and financial system both degrade as segments are isolated (CY-05 fires; tier holds at T2 but the coordinated-event checklist attaches). The public SITREP line reads only: "The city is responding to a network security incident; critical public-safety systems are operating normally" — approved by the Director, with full detail retained in the restricted log.

---

## 6. Severe Weather

### 6.1 Required data inputs
NWS alerts API (Excessive Heat Watch/Warning, High Wind Watch/Warning, Winter Storm products, Tornado Warning, Dense Fog Advisory), forecast heat index and duration, local station observations (gusts, temperature), utility outage feed (customer counts), and internal reports tagged weather/outage/tree-down.

### 6.2 Trigger rules (defaults)

| Rule | Condition (defaults) | Verification | Tier | Key actions |
|------|---------------------|--------------|------|-------------|
| SW-01 | Excessive Heat Warning with forecast heat index ≥ 105 °F for ≥ 2 consecutive days | none | T1 | Cooling-center readiness check; vulnerable-population outreach task (homeless services, senior facilities) |
| SW-02 | SW-01 conditions **and** ≥ 3 days duration, or overnight lows ≥ 75 °F | none | T2 | Open cooling centers (recommendation); extend hours coordination; PIO heat messaging |
| SW-03 | High Wind Warning with forecast gusts ≥ 60 mph | none | T1 | Tree crew standby; outdoor-event review task; construction-site advisories |
| SW-04 | Power outage ≥ 10% of customer meters for > 4 hr | none | T2 | Partial activation (Logistics, Ops); generator/fuel status; medical-dependent resident outreach |
| SW-05 | Tornado Warning intersecting jurisdiction | none | T2 immediate | Alert-and-warning coordination with Op Area; post-passage damage survey tasking |
| SW-06 | ≥ 10 Confirmed weather-damage reports within 60 min | confirmed | Escalate +1 | Grouped damage cluster to Ops; damage-assessment mode flag for Planning/Intel |

### 6.3 Escalation logic
Severe weather rules key off NWS products for posture and *observed local effects* (outage percentages, report clusters) for activation — a High Wind Warning alone is T1, but the grid actually failing (SW-04) is what staffs the EOC. Duration terms (2-day/3-day heat) are evaluated against the forecast grid at rule-fire time and re-evaluated every 6 hr; a shortened forecast can trigger the de-escalation path early.

### 6.4 Example
Monday — NWS issues an Excessive Heat Warning, heat index forecast 106–109 °F Tuesday through Friday (SW-01 fires T1; then the ≥ 3-day term evaluates true, SW-02 fires T2). Director accepts cooling-center recommendation; Logistics opens two sites Tuesday 10:00. Wednesday 15:40 — feeder failures push outages to 12% of meters for 4.5 hr during peak heat (SW-04 fires; tier already T2, so the engine attaches the outage checklist rather than re-recommending). Six Confirmed reports of heat illness at a senior complex arrive within 40 min — SW-06 fires, recommending T3; Director instead modifies to "T2 + targeted strike team," and the modification with rationale is logged as decision D-118.

---

## 7. Cross-Hazard Escalation & Governance

### 7.1 Multi-hazard posture
The recommended jurisdiction posture = max(recommended tier across all hazards with active rules). Concurrent hazards (heat + PSPS + fire is the canonical California stack) display as stacked hazard cards on the Director COP; accepting the max-tier recommendation records which hazards contributed.

### 7.2 Escalation semantics
- **Compound rules** are explicit records (WF-03), never implicit — evaluation order is deterministic and testable.
- **Persistence windows** prevent flapping: a condition must hold for its `persistence` duration before firing.
- **Cooldowns** prevent re-fire spam on oscillating feeds; a rule in cooldown that would fire again instead appends evidence to the open recommendation.
- **Report-cluster rules** (WF-06, EQ-04, SW-06) bridge external feeds and the app's own report stream — the engine treats the EOC's incoming reports as a sensor.
- **Manual fire always available:** every rule has a "fire manually" action (Duty Officer + reason), and every recommendation card supports dismiss-with-reason. Dismissals are first-class audit events.
- **Expiry:** undispositioned recommendations expire (default 4 hr) and escalate a notification to the next role up (Duty Officer → Director → alternate) rather than silently vanishing.

### 7.3 De-escalation (hysteresis)
Standing down is a decision, not an absence of alarms. A rule's clear-condition must hold for its `condition_clear_for` window (12–24 hr defaults; longer for flood), after which the engine recommends de-escalation — it never auto-lowers posture. De-escalation acceptance prompts the demobilization checklist and final-SITREP task.

### 7.4 Rule governance
- Rule tables are versioned; every threshold edit records who/when/why, and fired rules reference the rule version active at fire time — essential for after-action defensibility.
- A quarterly rule review task auto-generates against each hazard set (stale contact info in action library, changed gauge datums, new trigger lines).
- **Exercise mode:** rules can be fired in the watermarked test incident with synthetic feed values; exercise firings never touch real posture or notifications.

### 7.5 Recommended action library (structure)
Actions referenced by rules live in a library, each with: action ID, description, responsible function, pre-written task template, and required completion evidence. This keeps rules small and lets multiple rules share actions (e.g., "generator status check on critical facilities" is shared by WF-05, SW-04, and CY-02).

---

## 8. MVP Boundaries for the Engine

**In:** NWS, USGS, CDEC/CAL FIRE polling; SOC webhook; the rule schema, tier model, recommendation cards, quiet mode, manual fire/dismiss, hysteresis, versioned rule tables, exercise mode.
**Out (fast-follow):** geospatial trigger-line evaluation against live fire perimeters (MVP uses distance-to-boundary + manual trigger-line confirmation), ShakeMap raster ingestion (MVP uses USGS summary MMI values), automated reservoir-release feeds, ML-based anomaly scoring, and auto-drafted public messaging.
