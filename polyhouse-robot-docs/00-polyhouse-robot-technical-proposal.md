# Autonomous Polyhouse Crop-Work Robot & Farm Brain AI — Technical Proposal

## 0. Document control

| Field | Value |
|---|---|
| **Title** | Autonomous Polyhouse Crop-Work Robot and Farm-Specific Decision System ("Farm Brain") — Technical Proposal |
| **Document reference** | PH-ROBOT-PROP-001 |
| **Version** | **0.9 — draft** |
| **Date of issue** | **30 November 2026** |
| **Status** | **For discussion.** Not an offer and not a contractual commitment. Every figure is an engineering estimate for planning — hardware parameters to about ±30%, benefit lines to about ±40% — to be replaced by measured values at the Phase-0 survey and the Phase-1 gate (§10.4, §10.13). Commercial figures will be provided separately on request. |
| **Prepared by** | Founder/CTO, on behalf of the engineering, agronomy-liaison and commercial leads named in §10.9 |
| **Prepared for** | The leadership, agronomy and engineering team of the client polyhouse operation |
| **Confidentiality** | **Commercial in confidence.** Issued under mutual NDA. It contains our design approach and engineering build-up, and it is intended only for the named recipients and their professional advisers. Please do not circulate it beyond that group, or to any party operating in protected-cultivation robotics, without our written agreement. The client's own operational, yield, labour and plant-health data referenced in it remains the client's property throughout (§2.19, §11.20); nothing in this document licenses us to use it beyond preparing this proposal |
| **Review required before issue at v1.0** | Client plant-health/compliance owner (syndrome-labelling and record-retention policy, §1.3 and §9); client EHS owner (safety case route, §9.9); client finance (GST input-tax-credit position and subsidy eligibility, §11.19); our safety/compliance engineer (ISO 13849 performance levels per function); our statistician (gate testability, §10.6) |

### 0.1 How to read this document, and what still conflicts inside it

This document is assembled from eleven independently written sections, and a substantial number of cross-section numeric conflicts remain in it. Several are material to the commercial conclusion. **Until v1.0 resolves them, the following precedence applies and is binding on any number quoted from this document:**

| Quantity | Controlling section |
|---|---|
| Labour hours and crew counts | §2.4 (hours), with §11.10 for the value framing and §1.1 aligned to it |
| Pass cadence and coverage commitments | §1.2 |
| Effective cycle times and the single-robot farm coverage cycle as a function of farm area | §10.2 |
| Mechanical envelope, mass, wheel/ground loading and traction, power and duty cycle | §3 |
| Measurement uncertainty budgets | §5 (thermal §5.1.5, growth §5.4.3), with §4.9 for placement error |
| Safety functions, performance levels, speeds and stopping distances | §9, with §2.15 and §3.7 aligned to it |
| Hygiene protocol, agents, temperatures and contact times | §9.4.1, pending the §4.8 validation gate |
| Data volumes, retention and storage sizing | §8.9 |
| Phase boundaries and gate dates | §10.4 |
| Commercial model, value drivers and all commercial terms | §11 |

**Known open conflicts carried into v1.0, in order of weight:** the fixed-IoT installed scope per hectare (§5.2.2 assumes a far denser instrumented build-out than §11.3, a material difference at 5 ha); the omission of the minimal site-preparation scope — dock power point, row-end markers and plant-ID tags, hose-crossing protectors and local levelling/compaction of very soft main-path stretches (§3.2, §3.10) — from the capital scope described in §11; the pilot duration (§1.5 against §11.8(c)); the subsystem configuration of that single robot (§1.5 against §11.8(a), §3.10 and §4.11 — the one-robot-per-farm baseline itself is settled and is not in conflict); and the understated consumables, lab-diagnostics and data-review lines in §11.9. Each is flagged in place.

**Document-level parameter register — required before v1.0.** The root cause of the conflicts above is that the same physical and commercial parameters were re-assumed independently in eleven sections. v1.0 will carry a single machine-readable register (one row per parameter: value, units, controlling section, estimate or measured, owner, date, and the §10.13 replacement trigger), with every section's tables generated against it, so that a figure cannot be changed in one place and left stale in six others. Readers are asked to treat any number not yet in that register as provisional.




## 1. Executive summary & value proposition

We propose to design, build and deploy an autonomous crop-work robot and a farm-specific decision system ("Farm Brain") for your polyhouse operation. The robot is a tyre-based, four-wheel-drive skid-steer platform — four industrial in-wheel BLDC hub motors, wide low-pressure all-terrain tyres — that drives your existing paths and rows as they are, on sand, soil, gravel, ground cover or mulch film, tarpaulin, concrete and wet patches, with **no rail, track or guideway installed anywhere in the house**, carrying a sensing mast (RGB-D, calibrated radiometric thermal, multispectral, LiDAR, controlled illumination). **The machine is deliberately contact-free for its first two phases**: Phase 1 drives, images and measures every plant with no arm fitted and nothing touching the crop; Phase 2 adds no mechanism at all and spends its effort on model accuracy, forecasts and approve-to-act advice; arms, a tool changer and the full tool set — de-leafing and side-shoot/truss pruning, selective harvest, contact leaf-clip and calliper sensing, micro-spraying, pollination and leaf-punch lab sampling — are developed and bench-tested off-crop during Phase 2 and enter the house in Phase 3, each task only after it passes its own safety and plant-damage gate. Every pass writes a per-plant record — surveyed position, growing-point advance, head-region stem diameter, leaf-air temperature differential, truss/fruit count and maturity class, leaf size and leaf-area change, an imaging-derived chlorophyll/greenness index calibrated against your agronomist's handheld meter, lesion and discolouration findings, and the images themselves — fused with a fixed IoT network (air T/RH, PPFD and DLI, CO₂, substrate EC/moisture/pH, drip/drain volumes) into a per-plant digital twin of the house. On that twin we train a decision layer on *your* agronomists' rules, scouting history and interventions, so the output is the action your head grower would take, per bay, per row, per plant, with a number attached and its evidence shown — fired as typed events into work orders, scout tasks, quarantine flags and (where permitted and bounded) climate/fertigation setpoint requests.

Three things we will not claim. "Zero manual work" is not reachable on day 1 or day 1,000 — we give staged, auditable automation targets instead (§1.6). Round-the-clock operation is valuable for **sensing**, not for **wounding**: cutting at 90% night RH is a Botrytis and Didymella invitation, so pruning and harvesting — which only exist from Phase 3 — are restricted to a drying window (§1.4). And labour substitution alone does not justify this robot at Indian labour-hour intensities — the case rests on loss avoidance, grade consistency and peak-week capacity, which we show openly in §1.5 rather than hide behind a labour-saving percentage.

### 1.1 The problem, in auditable numbers

All figures are **engineering estimates** from published horticultural practice norms and our own modelling, to be replaced in the pilot's week-1 baseline (§10) by your records. They are not sourced statistics about your farm. Assumed crop: high-wire tomato or coloured capsicum, 2.5 stems/m², ~25,000 plants/ha, double rows on 1.6 m centres (≈6,250 m of drivable path per hectare), row length 40-100 m.

| Pain point | Estimate, with the arithmetic shown | Why it hurts |
|---|---|---|
| Labour intensity | **4,500-7,400 crop-work hours/ha/yr, planning mid-point ~6,000** (de-leaf, side-shoot and truss pruning, clipping/lowering, scouting, harvest). Harvest + de-leaf/pruning ≈ **60-70%** of that | Headcount, training and attrition set the production ceiling, not genetics or climate |
| Direct labour requirement | At **8 h/day**, 6,000 crop-work hours/ha/yr implies roughly **4.4-6.5 workers/ha** on crop work (full range 3.2-5.4 at 4,500 h and 5.4-8.0 at 7,400 h). **§2.4 is the single source for labour hours**, deriving 4,500-7,400 h/ha/yr bottom-up for hand-worked Indian practice, and §11.10 works to the same basis (4.4-6.5 workers/ha); the week-1 timesheet study in §10.7 replaces the estimate with your own records. Peak-week demand adds 10-25% | Large and rising, but *small relative to the capital intensity of the machine* — this is why European robot business cases do not transfer to India unchanged (§1.5) |
| Scout scarcity | One trained scout inspects **1,500-4,000 plants/day at useful depth** (= 7-19 s/plant over an 8 h walk, including walking). A 2 ha house holds **45,000-55,000 plants**, so a full individual walk-through is **11-37 days (2-7 weeks)** — hence sampling, not census | Most plants are never individually looked at in a season |
| Late detection | Sample-based scouting typically finds foliar fungal or viral symptoms **5-15 days** after first symptom expression, longer in low-traffic bays | What earlier detection buys differs sharply by pathogen — see §1.3 |
| Inconsistent crop work | Worker-to-worker variation of **±20-40%** in leaves removed and stump length; maturity-grade error (picked early/late) commonly **5-15%** of picks | Moves fruit-size curve, shelf life, colour/Brix grade and reject rate |
| Data blind spots | Typically **1 climate sensor cluster per 1,000-4,000 m²**, no per-plant growth record, scouting notes on paper or in an unqueried sheet | You cannot correlate a setpoint change with a per-plant outcome |
| Heat and hours | Midday house temperature **38-45 °C** is common; crew availability is bounded by shift law, heat stress and spray re-entry intervals | Measurement frequency is capped by human availability, not by what the crop is doing |

The structural point: the farm already emits enough signal to be managed per plant, but nobody can *collect* it at that resolution with people, so decisions are made at bay or house resolution and problems are found when they are visible from the path.

### 1.2 Throughput and cadence from a single robot (the number everything else depends on)

**One robot serves a whole farm on its own.** That is a design requirement, not an aspiration: there is no per-hectare machine count in this proposal, and nothing in the concept requires a second unit to function. A single wheeled robot runs a continuous, event-driven, priority-scheduled rotation out of one dock — (1) event interrupts first (suspected disease or virus flags, alarms, safety and recovery events), then (2) work tasks that are due (**Phase 3 only**: de-leafing, pruning, robotic leaf-punch sampling, harvest windows — in Phases 1 and 2 this queue is empty, because no tool is fitted and the robot's entire duty cycle goes to sensing), then (3) the scouting rotation, which fills all remaining duty time so that every plant is imaged within a cycle that depends on farm area. Additional robots are **optional** and buy cadence and peak-week throughput only; what they buy is quantified at the end of this subsection.

We replace vague cadence claims with a budget you can check. Per hectare of cropped area worked by one robot, with a 16 h usable window and 80% availability:

| Pass type | Model | Result per hectare |
|---|---|---|
| **Drive-by RGB coverage** (every plant, 2 mast cameras per side, continuous motion) | 6,250 m of in-row path at 0.25-0.35 m/s = 5.0-7.0 h travel; ~125 row entries/exits at 45-90 s each — row-head turn in a designated turning zone, path re-acquisition and row-following lock-on — = 1.6-3.1 h; ~0.4-0.7 h of main-path transit at 0.8-1.0 m/s between row heads and dock; duty-cycle and charging factor 0.7 | **10-15 h → one pass per 16-24 h is the optimistic case** |
| **Detail pass** (stop-and-image, 4 viewpoints, stem/height metrology) | Stop every 0.8 m = 7,800 stops × (3.0-4.5 s dwell + 1.5 s index) = 9.8-13.0 h; + row-head turns; + duty factor | **18-26 h of productive time → 1 pass per 2-3 days nominal, 3-7 days realistically** |
| **Thermal / multispectral subsample** (non-contact throughout Phases 1-2; contact clip and calliper sensing only from Phase 3) | Stratified **5-10% of plants** (1,250-2,500) × 12-20 s | 4-7 h, absorbed inside the detail pass |

Two honest adjustments relative to a guided platform are already carried above: there is **no transfer-carriage or guideway-handover time**, and instead each row change pays a **wheeled row-head turn**. Skid-steer pivoting scrubs the surface and can tear mulch film or ground cover and dig into loose sand, so pivot turns are taken only at row heads and designated hard turning zones; on film the manoeuvre is a slow large-radius or multi-point turn, which is why the per-row-change allowance is 45-90 s and not a few seconds. Turning behaviour is selected from the surface tag in the farm map, so a sand-floored house is slower at the row head than a concrete-aisled one, and the pass budget above should be read with the slower end of each range for soft-floor sites.

**Cycle time is a function of farm area, and we state it as one.** With one robot:

| Cropped area served by one robot | Tier-1 drive-by imaging of every plant | How the rotation copes |
|---|---|---|
| ~0.5 ha | **every ~24-36 h** | Whole population in the rotation; detail sample each pass |
| ~1 ha | **every ~48-72 h** | The committed Phase-1 case below |
| ~2-3 ha | **every ~4-7 days** | Stratified sampling becomes load-bearing; risk-weighted prioritisation of blocks by crop stage, vector pressure and history |
| ≥5 ha | **every ~1.5-3 weeks for a full census**, with risk-weighted blocks revisited far sooner | Census cadence is no longer the product; the product is prioritised coverage — sentinels daily, flagged and high-risk blocks inside 48 h, remainder on a long rotation |

Therefore the Phase-1 **committed** cadence, for one robot on the pilot house of 2,000-5,000 m², is: *every plant drive-by imaged at least once per 72 h; a stratified 5-10% sample measured in detail each pass; no block without a reading for more than 72 h.* Above ~1 ha served by a single robot, the 72 h census commitment is replaced by the prioritised-coverage commitment in the table above, and we will state which regime your farm is in before kickoff rather than carry a census claim we cannot keep.

**Cadence is stated once, here, and every other section works to it.** Cadence propagates into every detection-lead-time and storage figure in this document, so it is fixed in one place. The committed ladder, for **one robot on ≤1 ha**:

| Tier | What is measured | Coverage | Committed revisit |
|---|---|---|---|
| 1 — drive-by | every plant: canopy RGB both sides, growing-point advance, thermal, fruit-load estimate | 100% | **≤72 h** |
| 2 — stop-and-measure | stratified 5-10% cohort: multi-view, stem profile, both leaf surfaces | 5-10% per pass, every plant on a rotation | **weekly cohort, ~10-week whole-population underside rotation** |
| 2s — sentinels | fixed 2% set (500 plants/ha): in Phases 1-2 non-contact multi-view, laser-profile stem and thermal readings only, plus the fixed in-bay instruments; the contact calliper and leaf-clip sensor are added to this same set in Phase 3 | 2% | **daily** |
| 3 — event-triggered | any plant flagged by tier 1 or the Farm Brain | as flagged | **within 48 h of flag** |

We will not claim a 24 h per-plant census on a hectare from one machine — at 2.3 s per plant it is not physically available, and contact calliper metrology — once an arm can carry one, in Phase 3 — would make it impossible, which is one reason we specify non-contact stem measurement as the permanent whole-population method (§1.4). The dominant sensitivities in the budget above are **row-head turning time** and **surface-dependent speed and wheel slip** — loose sand and film force slower transit, larger-radius turns and traction-limited acceleration, and slip is detected by comparing wheel odometry against LiDAR/visual-inertial odometry; see §3.

**Utilisation contention, and what a second robot buys.** This contention is a **Phase-3 problem and does not exist in Phases 1-2**: with no tool fitted, the whole duty cycle is sensing, so the cadence above is what the grower gets. From Phase 3 onward, one platform cannot scout, de-leaf and harvest in the same peak week. In high season, harvest and wounding demand will consume most of the duty cycle — exactly when scouting matters most. With one robot this is resolved by the priority scheduler, openly and with a cost: event interrupts and due work tasks pre-empt the scouting rotation, so the census cycle **stretches** during peak weeks (typically by a factor of 1.5-2.5 on the figures above) while sentinels, flagged plants and high-risk blocks keep their committed revisit. That trade is explicit in the schedule and visible to the grower, not hidden.

A second or third robot is therefore a **cadence and capacity purchase, never a functional requirement**. Concretely, per added robot on the same farm and dock infrastructure: tier-1 census cycle time shortens roughly in proportion to the number of robots (two robots take a ~72 h cycle to ~36 h on the same hectare); peak-week contention largely disappears because sensing and wounding can be run on separate units; the detail-pass cohort can be enlarged or its rotation shortened; and single-point downtime stops being a coverage outage, since a second unit degrades cadence instead of halting the rotation. Nothing else changes — same dock design, same maps, same Farm Brain, same per-plant twin. §10/§11 price and schedule additional units per *function* and *season week* (for example a dedicated sensing unit alongside a work unit in Phase 3, or simply a second sensing unit in Phase 1-2 to shorten the census cycle) as an **option the grower may take for cadence**, with the single-robot case as the baseline every KPI is committed against.

### 1.3 Detection: what earlier sight actually buys, by transmission mode

The system is a **triage** instrument, not a diagnostic. It emits **neutral syndrome classes** — `mosaic/mottle_syndrome`, `leaf_curl_syndrome`, `necrotic_ring_syndrome`, `powdery_colony`, `grey_mould_lesion`, `chlorosis_interveinal` — with "confirm" status. **No pathogen is ever named by the model.** Two things elsewhere in this document look like exceptions and are not. The detection class identifiers in §6.2, §6.4 and §8.2 (`virus_suspect_tobrfv`, `virus_suspect_tylcv`) and the event types in §7.5 are **internal routing keys that carry a transmission-route hypothesis**, because containment geometry, tool policy and vector action differ completely by route (§7.6) and cannot be selected from a route-neutral syndrome label. They are renamed to route form — `virus_suspect_mechanical`, `virus_suspect_whitefly_persistent`, `virus_suspect_aphid_nonpersistent`, `virus_suspect_thrips` — and **no species name is ever written to a plant record, shown in the grower UI, exported or retained except as a laboratory result with its assay, laboratory and date attached.** The per-plant record carries the neutral syndrome class; the route hypothesis lives on the event, not on the plant. Only a laboratory result writes a pathogen name into the record. This is deliberate: machine-written "suspect ToBRFV" entries at per-plant resolution, in a system you own, create a discoverable record with notification, destruction and export-certification consequences for a regulated organism, and our accepted false-positive rate guarantees such entries would exist. Record retention, who may escalate externally, and the labelling policy itself must be signed by your plant-health/compliance owner before kickoff (§1.7, §9).

| Transmission mode | Examples relevant to your crop set | What earlier detection buys |
|---|---|---|
| Mechanically transmitted (tools, hands, bumblebees) | ToBRFV, ToMV/TMV, PepMV | The largest win: hygiene enforcement and **work-order sequencing** (clean blocks first, suspect blocks last or never), tool-sanitation escalation for the crew in Phases 1-2 and the robot cut-interlock once a blade exists in Phase 3 |
| Persistent, whitefly-transmitted | ToLCV/TYLCV, ChiLCV (capsicum), ToLCNDV (cucumber) | Modest: 2-4 week latent period means first symptom is already weeks after infection. The controlling lever is **vector pressure monitoring** (sticky-trap counts, screen integrity) plus roguing policy — not earlier roguing alone. We do **not** claim a "removal radius" benefit here |
| Non-persistent, aphid-transmitted | CMV | Vector influx timing and source-weed hygiene; rapid spread means detection lead time has limited leverage |
| Thrips-transmitted | TSWV | Vector monitoring plus early roguing both help; lead time has real value |
| Fungal foliar | *Leveillula taurica*, *Podosphaera xanthii*, *Pseudoperonospora cubensis*, *Botrytis cinerea*, *Didymella* | Strongest measurable value: **microclimate correction and spray timing**, where 3-10 days of lead time maps directly to fewer applications and less loss |

**Committed Phase-1 detection metrics** are therefore **precision and lead time**, not recall. Recall cannot be honestly measured by testing only model-flagged plants: sampling positives yields precision, never false negatives. To bound recall at 0.80 with a 95% CI half-width of ±0.10 requires roughly **60 confirmed positives**; at 2% prevalence, random sampling to find those would need ~3,000 tests, far beyond any feasible pilot diagnostics programme. **Who takes the sample matters for the phase plan.** In Phases 1 and 2 the robot flags and maps the suspect plant and routes a sampling task with its position, images and evidence; the **leaf sample itself is taken by a staff member guided by that flag**, because no arm and therefore no leaf-punch sampler exists before Phase 3. Robotic sampling, and the tool-sterilisation cycle it needs, arrive with the Phase-3 tool set. Our design instead uses (a) 120-180 lab/lateral-flow tests on flagged plants for precision, and (b) a **2,000-plant audit sub-block double-read weekly by your scout** as the reference standard for a recall *estimate* with stated confidence intervals, plus negative-arm testing of ~40 randomly chosen unflagged plants per month. Recall is reported as exploratory in Phase 1 and becomes a committed KPI in Phase 2 once prevalence and the available test count are known.

**Pilot-duration contingency:** a 6-month Phase 1 on a 9-11 month crop may contain zero confirmed virus incidents. We will not manufacture incidents. Fallbacks: historical-image backfill from your diaries, naturally infected material from your own cull under containment, multi-site data sharing, and a defined minimum event count below which the detection KPI is **deferred, not failed**.

### 1.4 Biosecurity, duty cycle and bounded authority — stated up front

A de-leafing robot visiting 25,000 plants with one blade is a more efficient mechanical vector than a human crew, who are at least instructed to disinfect between rows. That risk belongs to **Phase 3**, because nothing on the machine touches a plant before then — which is precisely why we design and validate for it during Phases 1-2 rather than discover it later (full case in §9):

- **Non-contact stem metrology by default.** Head-region stem diameter is measured by laser-line profile / structured light at a defined **150 mm below the apex**, target **±0.35 mm run-to-run repeatability with ±0.5-1.0 mm absolute** against a certified calliper (§4.9 and §6.2 are the budgets of record; tighter tolerances sit below the achievable uncertainty once jaw or laser placement height, stem ovality, turgor state and re-association error are included). The reference height is **150 mm below the growing point**, fixed here and used by §2.7, §6.2 and §7.2, with every reading taken inside a fixed 2 h daily window because diurnal shrink and swell exceeds the sensor error. Routine whole-population measurement is non-contact **in every phase**, and in **Phases 1 and 2 it is the only stem measurement there is**: with no arm fitted, nothing on the robot can touch a stem at all, and the only contact instruments on site are the fixed reference-plant dendrometers and your agronomist's own handheld tools. From **Phase 3**, when the stem calliper joins the tool set, a contact calliper touches **only the 2% sentinel set and the reference plants** (§4.9, §5.1.7, §7.2), under the per-plant hygiene cycle — so the Phase-3 claim is "no calliper touches a plant outside the sentinel set", not "no calliper touches the plant". Growth is reported as **growing-point advance in cm/week** (not "daily height"), because stems are lowered and leaned weekly in high-wire culture.
- **Tool hygiene cycle — validated off-crop before Phase 3 goes live.** The sterilisation protocol and its validation gate are worked through on the bench and in a test bay during **Phase 2**, alongside the arms and end-effectors themselves, and **no cutting task is enabled in the house until that gate is passed**. Per-plant blade sanitation (one protocol, stated here and adopted by §2.10, §3.8, §4.8, §9.4.1 and §11.6: **induction dry heat to ≥250 °C for ≥3 s at the coldest measured point on the contact surface, two-channel temperature confirmed**, with **flooded sodium hypochlorite at ≥10,000 ppm free chlorine for ≥60 s on a multi-tip carousel** as the parallel candidate. Both are **unvalidated against tobamoviruses on a sap-fouled edge** and both are carried into the single validation gate in §4.8, with the snap/twist blade-free de-leaf head as the fallback if neither passes) as the default for cutting tools, with per-row escalation and a cycle-time cost we have budgeted (adds 1.5-3 s per cut, carried in the §1.2 model). Optics and tool interfaces are wiped on a scheduled cycle.
- **Hard cut-interlock (Phase 3).** The robot will not operate a cutting tool in any block flagged suspect; it reverts to non-contact sensing only — which is, in any case, its entire behaviour in Phases 1 and 2.
- **Duty cycle split by task.** In **Phases 1 and 2 there is no task split to make** — every hour of the duty cycle is non-contact sensing, day or night, which is one reason the early phases get the cleanest cadence the machine will ever have. The split below applies from **Phase 3**. Night = non-contact imaging and metrology only (controlled illumination, stable geometry, no crew traffic, repeatable exposure — the honest reasons; *not* "pre-dawn stomatal response", which is physiologically the least informative moment). **Wounding operations run only inside a drying window** gated by **one interlock specification, stated here and shared verbatim by §4.6, §9.3, §10.8 and §11.5: leaf-wetness sensor dry for ≥30 min, RH ≤ 85% and falling, canopy surface temperature ≥ dew point + 1.5 K, and VPD ≥ 0.45 kPa with a modelled drying horizon through the task.** In a closed Indian polyhouse this window is typically **09:30-18:30, giving 9-10 contact-capable hours per day** — the figure used in §10.2 and §11.5.
- **In-hours coexistence.** Because wounding is a daytime task from Phase 3 — and because even in Phases 1-2 daytime passes are needed for ripeness, thermal and CWSI windows — the robot shares the same paths and rows as the crew and their picking trolleys, and — being free-roaming rather than captive to a guideway — it cannot be assumed to be anywhere predictable, so right-of-way is specified rather than inferred: robot yields unconditionally, 0.5 m/s maximum in occupied bays, audible/visual presence signalling, scanner-based protective stop, and a crew-occupancy map from the work-order system. Strictly out-of-hours operation is the alternative and caps the duty cycle; §9 states which applies per phase.
- **Bounded actuation authority, not an "irreversibility" test.** Authority is itself staged: in **Phase 1** the event engine runs in **advise mode** only — it writes recommendations your agronomists approve or reject, and those decisions become training signal. In **Phase 2**, climate and fertigation advice moves to **approve-to-act**: the system proposes a bounded setpoint change with its evidence and forecast, a human presses accept, and only then is it issued. Nothing below is enabled in advise mode. Climate commands are reversible in command but not in consequence: a wrong vent or fog command can condense the crop or exceed 45 °C within minutes; a wrong EC command damages the root zone first and alarms later. We implement per-variable deviation limits from your baseline recipe, rate limits, a daily change budget, a hard T/RH/EC envelope enforced *below* the AI, watchdog reversion to the grower's recipe on heartbeat loss or stale sensors, and a full command audit trail. Fertigation EC/pH and CO₂ dosing remain **advisory-only permanently** unless you direct otherwise.
- **Controller integration is an assumption, not a given.** Many Indian polyhouses are naturally ventilated or fan-pad with no process computer, and write access to an existing controller is frequently not granted. Fallback ladder: (a) full API/Modbus write; (b) read-only + recommendation to the grower's screen; (c) no controller — our own ESP32/Modbus actuation layer for vents, fogging and fertigation valves, scoped separately. **Phase-1 value does not depend on write access.**
- **Pollination and crop protection interfaces.** The pollination head and the micro-sprayer are **Phase-3 attachments**; in Phases 1-2 the robot neither pollinates nor sprays, and the interfaces below are navigation and hygiene constraints only. Bumblebee hives are collision hazards, disturbance-sensitive, and themselves ToBRFV vectors: hive exclusion zones, no operation within 3 m during peak foraging, and hive-contact surfaces excluded from tool paths. Spray re-entry intervals apply to the robot as to people (residue on tools and optics), and removed leaves and culled plants are handled as biowaste to a defined collection point, never dropped in-row in a flagged block.

### 1.5 Value drivers (structure; derived in §11)

| Item | Indicative scope (estimate) |
|---|---|
| Phase-1 pilot, one house of 2,000-5,000 m² (1 prototype robot provided by us, fixed IoT network, edge + platform, engineering team) | **9 months** (the binding scope, as scoped in §11.8(c): one robot that remains our asset, fixed IoT on one hectare, edge server, agronomist knowledge capture, labelling of the client's crop and KPI reporting, milestone-paid, with defined KPI-failure terms). The engineering effort is carried once, in §10.9, and the pilot hardware remains our asset. The pilot house is **2,000-5,000 m²** per §10.7 |
| Series per-robot configuration, Phase 2-3 | Supplied **per robot in batches of 2-5 units**, delivered duty paid — per §11.8(a), and consistent with §3.10's and §4.11's landed subsystem specifications. Volume terms exist only against a firm 20-unit / 36-month commitment and are not available on a pilot order. Annual service is a single bundled agreement **which already subsumes the platform licence, model retraining and remote operations** (§11.9) |
| Annual service, software, spares and model retraining | Single bundled annual-service agreement covering software, spares and model retraining, per §11.9 |
| Payback drivers, multi-hectare deployment, Phase 3 | **A 5 ha deployment does not pay for itself on today's hardware and operating assumptions** — §11.12. At **20 ha on the 2030 hardware-reduction targets** (§11.13, §11.14), the deployment becomes self-funding inside the machine's service life across an agronomic-uplift band of **4.5-6.5%**, and the data-layer-only configuration needs an agronomic uplift of **≈5.6%** to clear our assumed return threshold. **Labour substitution alone never pays this robot back at Indian labour-hour intensities, at any scale we can see.** Measuring the agronomic uplift is the entire purpose of the pilot. The payback drivers, in order: agronomic uplift (marketable yield and grade-out avoidance), loss avoidance through earlier detection, peak-week capacity, hours released from scouting, recording and decision time — including the Phase-2 oversight ratio in which one agronomist covers 100+ acres (≈40 ha) by reviewing only flagged plants — and hardware simplification over the 2030 horizon |

Commercial figures will be provided separately on request.

**The honest comparison**, which we would rather you hear from us:

| Metric | Robot | Manual equivalent |
|---|---|---|
| Plant inspection | Every plant, with a permanent image and measurement record | 7-19 s/plant, no record |
| Full detail pass per hectare | Delivered on the §1.2 committed cadence | not performed at all today |
| Fruit picking (Phase 3, single-arm) | 12-25 s/fruit | 300-600 fruit/h, i.e. 6-12 s/fruit |

Robotic *inspection* is already competitive in India on a per-plant basis and delivers something labour cannot — a per-plant record. Robotic *harvesting* at Indian labour-hour intensities remains materially less efficient per fruit than a human picker and will for the foreseeable term. We are not going to pretend otherwise: Phase 3 is justified by peak-week capacity, grade consistency, night/heat independence and labour scarcity, not by per-fruit efficiency. If your decision rests on harvest efficiency alone, stop at the end of Phase 2: the sensing platform and the decision system stand on their own, with no arm ever fitted.

### 1.6 Target outcomes by phase, with definitions

Targets, not guarantees; each becomes a §10 acceptance criterion against the week-1 baseline. **All yield and quality claims are measured against a control**: paired bays or alternating rows, robot-managed vs grower-managed, same variety, planting date, trellis and fertigation, harvest and grading recorded per treatment unit, with the minimum detectable effect stated before kickoff. Season-over-season comparison is confounded by variety, radiation and pest pressure and is not acceptable evidence for effects of this size. If a split design is not feasible at your site, yield claims are downgraded to "loss avoidance, unquantified in Phase 1".

**Metric definitions** (carried unchanged into §10): *Coverage* = share of plants with ≥3 usable viewpoints at ≤0.3 mm/px ground sampling distance on the head region. *Harvest rate* = fruit harvested ÷ ripe fruit present in the row (= detection rate × attempt rate × success-per-attempt), reported alongside success-per-attempt. *De-leaf success* = leaf detached with stump ≤10 mm and no stem or truss wound, scored against a manual audit of 200 plants. *Plant-identity accuracy* = correct head-to-base association per pass, against a manually mapped audit row.

| | **Phase 1 — See and learn** (M0-M8, spanning one full crop cycle; **no arm, no plant contact**; **§10.4 and its Gantt are the schedule of record — gates at M8, M19 and M30**, because it alone anchors phases to crop events rather than month numbers and keeps the robot out of the house through the crop-change sanitation window) | **Phase 2 — Sharper AI** (M8-M19; **still no arm**) | **Phase 3 — Hands: arms and attachments** (M19-M36, gate at M30) |
|---|---|---|---|
| Scope | Navigation, imaging and measurement of every plant, per-plant twin and records, syndrome triage, growth metrology (growing-point advance, leaf size/area, imaging chlorophyll index, leaf temperature, non-contact stem diameter, fruit/flower count and ripeness), event engine in **advise mode**, agronomist labelling and rule authoring. Virus-suspect plants are **flagged and mapped by the robot; the leaf sample is taken by a staff member** following the flag | No new mechanism in the house. Models retrained on your own seasons of data → higher accuracy, fewer false alarms, committed recall, growth/yield/disease-risk **forecasts**, and climate and fertigation advice in **approve-to-act** mode. **Oversight leverage is the headline outcome: one agronomist reviews only flagged plants and can oversee 100+ acres (≈40 ha).** In parallel, arms, end-effectors and the tool-sterilisation validation gate are developed and bench/trial-tested **off-crop or in a test bay**, so they are ready for Phase 3 | + two arms and tool changer, with the full tool set: de-leafing and side-shoot/truss pruning, selective harvest, leaf-clip sensor (contact chlorophyll, leaf temperature, wetness), stem calliper, micro-sprayer, pollination head, leaf-punch lab sampler and sterilisation station. Crops: tomato and capsicum for crop work, tomato and cucumber for harvest. **Each task goes live only after it passes its own safety and plant-damage gate** |
| Cadence (committed) | Drive-by RGB ≤72 h/plant with **one robot on ≤1 ha**; above that, the area-dependent prioritised-coverage regime of §1.2; 5-10% stratified detail sample per pass | Same cadence as Phase 1 — unchanged, because the duty cycle is still entirely sensing; what improves is what each pass concludes, not how often it happens | Same + post-work verification imaging + pre-harvest maturity pass ≤48 h in picking blocks. Peak-week contention now stretches the census cycle per §1.2 |
| Net crop-work labour change | **3-6% reduction** (scouting and recording), **net of** robot supervision hours | **No hands-on crop-work hours are released in Phase 2, because nothing touches the plant until Phase 3** — we will not book de-leafing savings a year before the blade exists. What Phase 2 releases is **scouting, recording and decision time**, carried forward from Phase 1 and extended by the oversight ratio above: the same agronomist covers far more area at the same or better detection quality. That ratio is a **target measured in the pilot and scale-up**, and at 100+ acres the farm runs more robots or longer visit cycles (§1.2) — stated plainly rather than implied | **11-13% of total crop-work hours, equal to 3-5 h per 1,000 m² per week**, derived in §11.11 from the §10.2 capacity model (237 hours released per week across 5 ha, then a 60% realisation factor, attrition-only with no backfill). This is where hands-on hours are actually displaced, by de-leafing, pruning and selective harvest. **>20% requires the 2030 cycle-time targets, and on today's cycle times it also requires the grower to take the optional extra units of §1.2 — stretch, not committed, and the machine count behind it is in §11.13 for the reader to judge. Every committed figure in this column is achievable with the single robot.** |
| Detection | Foliar fungal precision **≥0.70** on flagged plants; lead time **3-10 days** earlier vs current scouting; recall exploratory; plant-identity accuracy **≥98%**; coverage **≥95%** | Precision ≥0.75; **recall becomes a committed KPI** with a power-justified test count; false-alarm volume per hectare per day falls against the Phase-1 measured rate; forecast skill reported for growth, yield and disease risk | Maintained |
| Task success | Coverage **≥95%**; plant-identity accuracy **≥98%**; leaf-air ΔT uncertainty **≤0.5 °C** | Model-accuracy, false-alarm and forecast-skill metrics replace mechanical task metrics (there is no mechanical task); **agronomist span of oversight** reported in acres per agronomist against the 100+ acre target; approve-to-act acceptance rate and reversal rate | De-leaf success **80-92%**/attempt with stem/truss damage **<2%**; harvest **60-85%**/attempt; harvest rate vs ripe fruit **50-75%**; fruit damage **<5%**; cycle **12-25 s/fruit** single-arm; sterilisation gate passed before each cutting task is enabled |
| Yield / quality (control-referenced) | Information only | **Information and forecast only, or a small effect we will not pre-commit to a number** — better and earlier decisions can lift marketable yield slightly, but with no tool on the plant there is no mechanism for a de-leafing or picking-timing gain, and any measured difference is reported against control bays for what it is | **2-6%** cumulative marketable yield; **2-5%** fewer grade-outs; **10-25%** fewer mis-timed picks — the de-leafing and harvest-timing gains sit here, with the tools that cause them |
| Loss avoidance | Measured as **lead time (days)** and **block area under quarantine at first confirmation**, baselined from your diary in week 1. Plants-saved figures are a *modelled consequence*, not a KPI | Same, with tighter confidence intervals from a season of accumulated confirmations | Same |
| Autonomy | **Unattended night sensing** (closed interlocked house, no arm and no cutting tool fitted at all, remote e-stop, teleop recovery) + **attended** daytime passes. Monitoring cost: **0.8-1.0 FTE of remote-operator cover per robot** — §9.8 derives 5-6 robots per 24x7 operator post from a 5-minute mean handling time and a 1 assist/robot/hour assist rate, and a continuously covered post is 4.8-5.0 FTE. **Assist rate is the single most load-bearing operating assumption in this proposal and is a published pilot KPI** (§10.7); at 2 assists/robot/hour the figure doubles | Unattended night sensing, still with no tool fitted; decision autonomy rises instead of mechanical autonomy — advise mode becomes approve-to-act inside the §1.4 bounded envelope | Unattended night sensing; **attended wounding operations**; supervised-unattended harvest with the §9 safety case |
| Reliability | MTBI **≥4 h** rising to **≥8 h** by M6; stuck/recovery events **≤3 per 100 operating h**; availability **≥85%** | ≥10 h; ≤2/100 h; ≥90% | ≥12 h; ≤2/100 h; ≥90%, measured with the arms fitted and the mass and duty cycle of the work build |

**Night recovery**, the question that decides unattended operation: on fault the robot brakes, parks clear of the path, dims, and raises an alert. Remote teleop recovery is attempted first (success target ≥60% of events). Where no night staff exist, a stranded robot waits until morning — the cost of that is lost pass time, not crop risk, and it is in the availability figure above. A named site contact and an agreed response SLA are part of §1.7.

### 1.7 Platform envelope, data, people and what we ask

**Mechanical envelope (derivation in §3-§4).** The platform is wheeled by decision, not by default: pipe-rail trolleys of the kind used in Dutch glasshouses were evaluated and rejected, because retrofitting rails into existing client polyhouses is neither practically feasible nor economical, and a machine that can only work where rails have been laid cannot serve a real farm's sand paths, gravel aisles and film-covered beds (options trade-off in §3). Everything below follows from that. **Phases 1 and 2 ship no arm at all** — the build is a sensing platform: mast, cameras, thermal, multispectral, LiDAR and compute, with the arm mounting interfaces and the lift carriage present but unpopulated. **Phase 3 ships two** 6-DOF arms — a tool arm on the mast lift carriage and an assist arm on a fixed low mount — subject to the kill criterion in §4.2, and §3.4, §4.4 and §11.1 all specify that two-arm build. Reach **850-1,000 mm** (§4.3; 1,300 mm is not available at the required continuous payload), **continuous payload ≥3.5 kg at a 165 mm CoG offset, i.e. 6.3 N·m dynamic wrist moment** (§4.4 worst case, a1 carrying a full truss), on a vertical lift column with **1.75 m travel** (§3.4). The sensing mast reaches **3.20 m on the standard build and 4.00 m only on the tall-mast variant**; head work above 3.2 m is out of scope for v1 (§3.4). Base footprint **0.65-0.75 m wide × 1.1-1.3 m long** against a minimum path width of 0.8 m (wider paths are simply easier; nothing in the design needs them); total mass **~200 kg gross in the Phase 1-2 arm-free sensing build and 370 kg gross in the Phase-3 two-arm work build** (§3.4 mass budget), with the battery pack lowest in the chassis and the tool magazine mounted low, both for ground-pressure spread and for tip-over margin. On a wheeled machine **gross mass is a flotation and ground-pressure problem rather than a structural one**: at 440 kg gross the static wheel load is ~1.08 kN, and a 100 mm wide low-pressure tyre with a ~150 mm contact patch sits near **70-75 kPa, above our ≲50 kPa ground-pressure target**, so the Phase-3 work build must take either the wider/larger tyre option (13 inch, 120-150 mm section) or a mass reduction toward the platform target envelope, and **§3.3 is the ground-pressure and sinkage check of record**. This is the single most load-bearing mechanical trade on a wheeled base and we would rather show it than bury it: too much mass on a soft floor means rutting, slip, torn ground cover and a slower §1.2 pass budget, not a broken machine.

**Drive and running gear.** Four BLDC outer-rotor in-wheel hub motors (48 V class, sealed IP65+, hall sensors plus encoder, field-oriented-control controllers on CAN, electromagnetic/regenerative braking with a fail-safe parking brake), skid-steer on **10-13 inch wide (≥90-100 mm section) low-pressure pneumatic all-terrain tyres** as the default for sand flotation, with a foam-filled/airless variant where puncture risk dominates; non-marking compound and a tread profile chosen not to cut plastic film. Qualified surfaces: loose sand, soil, gravel, tarpaulin, plastic mulch film and ground cover, concrete, cocopeat spill and standing wet patches. Transit **0.8-1.0 m/s** on main paths, **0.2-0.4 m/s** for in-row imaging, gradeability **≥8-10%**, slip and traction control active on sand. Ground clearance **≥80-100 mm** so the robot can cross drip laterals, hoses and film folds, with hose-crossing protectors fitted at fixed crossings. Turning is surface-aware: pivot turns only at row heads and designated hard turning zones, slow large-radius or multi-point manoeuvres on film, behaviour selected from the surface tag in the farm map. A four-wheel-steer variant is a later option, not baseline.

**Stability on a wheeled base**, which is the price of removing the guideway: the mast works from 0.3 m to 4 m, and a free-standing wheeled chassis gives no reaction path to a track. Driving is permitted only with the mast lowered below ~1.5 m (slow creep excepted); for work above that the robot stops, deploys **four electric stabiliser legs/outriggers** that level the chassis against the IMU and unload the tyres, and only then raises the mast. **Stability margin ≥1.5** against tipping at worst-case arm extension for the Phase-3 work build (and at full mast extension for the arm-free Phase 1-2 build), combined with floor slope and soft-ground sinkage, at 3.0 m working height; the mast-height, drive and outrigger interlocks are enforced in the safety controller, not in application software.

**Navigation without any guideway.** 3D LiDAR, IMU and wheel odometry — optionally visual-inertial odometry — fused in an EKF against a surveyed map of the whole farm; in-row navigation by LiDAR/stereo row-following (plant-row and wire-line detection) holding a lateral offset of **±2-3 cm**; AprilTag/QR markers on row-end posts plus plant-ID tags for absolute fixes; target localisation **±3-5 cm**; wheel slip detected by disagreement between odometry and LiDAR/VIO, which is also the trigger for derating speed on a soft floor.

**Power and docking.** 48 V LiFePO4 pack sized for **10-12 h of mixed duty**, charged at a **single dock at the head-house** with autonomous approach and self-aligning charge contacts, plus opportunity charging between missions — which is how the one robot sustains a continuous rotation rather than a shift.

**Environmental envelope.** Operating 5-45 °C, 20-98% RH non-condensing on electronics; base IP54, tool interfaces IP65, optics with heated windows and dry-air purge for condensation; an embedded GPU-SoC compute module sized with **30% thermal derating at 45 °C ambient**; survives wash-down and inter-crop fumigation with the sensing head removable. Cocopeat dust and fertigation salts are addressed by sealed connectors and a sparing plan; the baselined active-stereo depth-camera family is a single-option dependency, so we carry an alternative stereo path (an independent embedded stereo module family, or a custom stereo rig) by design.

**Measurement honesty on thermal and multispectral.** Leaf-air differentials of interest are 0.5-2 °C, so an uncooled core with ±5 °C class radiometric accuracy is unusable. We specify a genuinely calibrated radiometric core (an industrial fixed-mount radiometric LWIR camera, or a radiometric-qualified OEM LWIR module — the non-radiometric variants of the same module families do not qualify), an in-frame reference emitter in every thermal image, a shutter/drift calibration schedule, co-located canopy-height T/RH, and a published uncertainty budget of **±0.75-0.80 °C on absolute leaf temperature, ±0.80 °C on absolute leaf-air ΔT, and ±0.25-0.30 °C on same-plant day-over-day ΔT trend** — §5.1.5 is the budget of record. **≤0.3-0.5 °C absolute is not achievable with any core in this BOM, and we will not claim it.** The core is a radiometric LWIR with an in-frame temperature-controlled reference emitter in every image (a radiometric-qualified OEM module or an industrial radiometric camera); the non-radiometric OEM module SKUs and the low-resolution microbolometer module named in §6.2 and §7.2 do not meet the specification. **Trend, not absolute temperature, is the agronomic signal, and no irrigation action is driven from thermal data until §5.7's gate against the weighing gutters is passed**. CWSI is reported only in windows where **VPD ≥ 0.8 kPa**; in a saturated low-VPD house it means nothing and we will say so. The multispectral head is fitted and recorded from Phase 1, but its **quantitative calibration is a research workstream carried through Phase 2** with its own success criterion, and no agronomic index is committed from it until that criterion is met: UAV-class sensors depend on downwelling-light and solar calibration that does not exist indoors at night under lamps at variable range. If it proceeds, the specification is the radiometric protocol — controlled on-board illumination of known spectrum, an in-frame reflectance reference panel per image, fixed working distance and ±10° angle tolerance, per-pass calibration verification — not a brand name.

**Addressing and identity.** No GNSS inside a structure. Plants are addressed as `house/bay/row/position-index` in a surveyed local frame, with localisation tolerance **±3 cm along-row, ±2 cm cross-row**. Identity is anchored at the **stem base / dripper / slab** (surveyed once, optionally RFID or printed tag), because heads migrate metres along the wire over a 9-11 month crop and interleave. Head-to-base association is treated as an explicit perception problem with a ≥98% target, lowering events are ingested as twin transactions, and re-identification errors are detected by audit-row comparison and repaired. Light is reported as **PPFD (µmol m⁻² s⁻¹)** and **DLI (mol m⁻² d⁻¹)**; VPD is stated as derived from T and RH, not sensed.

**Data volume and retention.** Edge-first: 25,000 plants × 4 viewpoints raw would be ~200 GB/day, so inference runs on-robot and we retain one compressed keyframe per plant per pass (~300 KB) plus full multi-view for the 5-10% detail sample and all flagged plants → **10-15 GB/day/ha** retained locally on a 20-40 TB on-site store, with **1-2 GB/day** of derived records and selected imagery to your cloud tenancy, with a stated retention policy (flagged imagery and audit sets kept for the crop + 2 years; routine keyframes tiered to cold storage at 90 days). LoRa carries **fixed sensor bytes only** — it cannot carry imagery; imagery moves over 5 GHz Wi-Fi at the dock and the backhaul.

**What the head grower actually sees.** One morning view: block-level ranked actions, not 25,000 plant rows. Hard cap of **10-15 actionable alerts per day per hectare**, with per-plant flags clustered to block level, duplicate suppression, and a stated daily false-positive volume at precision 0.70 so the alert-fatigue budget is explicit before go-live, not discovered in week 3.

**People.** This is an automation pitch and we will not pretend it is politically free. Phase 1-2 reduce hours in scouting, recording and decision time, not headcount, and touch no hands-on crop work at all: we propose redeployment and retraining of 2-4 crew into robot supervision, **flag-guided leaf-sample collection**, audit reading and quality scoring (new, higher-skilled roles), explicit review of contractor-contract volumes before Phase 3 — the first phase in which hands-on hours are displaced — and a joint communication plan with your HR lead before the first robot enters the house.

**Explicitly out of scope** (so labour percentages are not read as whole-farm figures): clipping and truss support to wire, stem lowering and leaning, planting and crop termination, substrate change, hive placement and rotation, whole-crop spray application (the Phase-3 micro-sprayer does targeted spot treatment of flagged plants only, and does not replace your spray programme), grading and packhouse work, inter-crop sanitation, irrigation hardware maintenance, and any judgement call on a damaged plant.

**Schedule credibility.** M19-M36 to arms, crop work and selective harvesting is deliberately slower than our first instinct and still aggressive relative to any shipped greenhouse harvester programme. It is predicated on the arms and end-effectors being developed, bench-tested and sterilisation-validated **off-crop during Phase 2** rather than started at the Phase-3 gate, and on: buying rather than building the arm and motion stack (industrial collaborative-arm classes, evaluated in §4), licensing or partnering on end-effector prior art rather than reinventing grippers, two senior hires we have not yet made (horticultural robotics and plant pathology), and your agronomy time. If any of those slip, the honest consequence is a later Phase 3, and we will say so at the gate rather than ship a 65%-success harvester.

**What we ask for the Phase-1 pilot** (6 months, one house, 2,000-5,000 m², one crop, preferably high-wire tomato or coloured capsicum): a nominated pilot house with a row, path, floor-surface and gradient specification, and permission for the **minimal site preparation this platform needs — a power point for one dock at the head-house, row-end markers/tags, hose-crossing protectors at fixed crossings, and light levelling or compaction of the main path only where it is very soft** (there is no rail, track or guideway to install, and no structural work), plus network infrastructure; **a paired control bay or alternating-row split** with matched variety, planting and fertigation; after-hours access with a named site contact and recovery SLA; **4-8 h/week of a senior agronomist** for rule elicitation, label review and weekly adjudication (the single biggest determinant of whether the Farm Brain is credible); 2-3 seasons of climate, fertigation, scouting, spray, harvest and grading records in any format including paper; an allocation of **120-180 confirmation tests plus ~40/month negative-arm tests**; controller access per the §1.4 ladder with a named controller-integration contact on your side; sign-off by your plant-health/compliance owner on the syndrome-labelling and record-retention policy; agreement on this acceptance table before kickoff; and a hard **month-6 go/no-go** with a pre-agreed path to Phase 2 and a clean exit if the gate fails.

**On lock-in, concretely.** The exit deliverable is: the raw and labelled image archive in open formats with manifests; the twin as a documented SQL/Parquet schema with a dump; the rulebook as human-readable versioned artefacts; model weights plus the inference contract (input specification, preprocessing, and a perpetual licence to run them after termination); and a source-available or escrowed copy of the serving code. Your data, your labels, your models, your twin — and enough of the surrounding contract to actually run them without us.

Sections 2-11 give the operating concept, the full mechanical, sensing, perception and platform design, the safety and biosecurity case, the roadmap with KPI definitions, and the bill of materials (structure), the commercial model and the value drivers behind every number above.



## 2. Problem, farm context & operating concept (ConOps)

### 2.1 What actually goes wrong today

A commercial polyhouse is not short of labour in the abstract — it is short of *repeatable, attributable observation per plant*. A 1 ha high-wire tomato block at 2.5 stems/m² holds ~25,000 stems. A scout walking the paths does cover the block: at a walk-by glance rate of 2,000–3,000 plants/hour, 6–10 h/week of scouting passes 15,000–25,000 plant-glances, i.e. most of the block. That is the honest picture, and it is why "the scout only sees a few per cent of the crop" is the wrong argument.

The right argument is **record depth**. A walk-by glance is a 1–2 second, single-side, single-height, single-time-of-day human judgement that is written down for nobody and compared with nothing. A *per-plant inspection* — the kind that actually yields a number — runs at 150–400 plants/hour, so 6–10 h/week of true inspection covers 2–5% of the block. Everything the operation steers on therefore comes from either (a) undocumented glances, or (b) 10–20 "registration plants" per hectare extrapolated to 25,000.

The specific failures that follow, and that this proposal is scoped to attack:

- **Discovery delay, not detection magic.** Begomovirus symptoms appear roughly 2–4 weeks after inoculation; nothing optical changes that. What is addressable is the *symptom-to-discovery* interval, today typically 5–15 days for a developing hotspot. We claim only that second interval (§2.11).
- **No per-plant time series.** Growth rate, stem diameter, truss load, leaf-temperature margin and fruit load are the variables agronomists steer on, and none of them exists per plant, per day, anywhere on the farm.
- **Non-uniform execution.** De-leaf height, side-shoot timing, truss count and harvest maturity vary by worker, shift and day. It surfaces downstream as grade loss and as bay-to-bay yield differences nobody can explain.
- **Unworked measurement windows.** Night and pre-dawn carry agronomically valuable signals (dew duration, condensation risk, overnight growth increment) and are simply not worked. This is the real "round the clock" benefit — access to windows that are currently empty, plus continuity through peak weeks. We make no labour-law argument; unattended machine hours still require on-call human cover, which we scope in §2.12 and §11.
- **Tacit knowledge with no machine-readable form.** The senior agronomist's rules exist in their head and in WhatsApp.

The robot is a **per-plant data acquisition platform that can later also act**: it is sensing-only through Phases 1 and 2, and the arms and tools that act on the crop arrive in Phase 3 (§2.5). The data is what makes the acting safe; the acting is what eventually pays for the data.

### 2.2 Site survey: the parameters that set the design (Phase 0 input)

§2.3's envelope is a *superset*. The design freeze depends on the client's actual structures, which Phase 0 (§10) must survey per block. We will not freeze a platform variant before this table is filled.

| Survey parameter | Why it is binding |
|---|---|
| Surface type per path and per zone: loose sand, soil, gravel, tarpaulin / plastic mulch film / woven ground cover, concrete, cocopeat spill, habitual wet patches | Sets tyre choice (wide low-pressure all-terrain vs foam-filled), traction-control tuning and the **surface tag** carried in the farm map; it also decides where pivot (skid-steer) turning is forbidden, because scrub tears film and digs into sand |
| Floor flatness, local slope, rut depth, standing-water zones | Tipping-stability case and traction case; we require sustained slope within the platform's ≥ 8–10% gradeability with ≤ 4% sustained and ≤ 8% transient on worked paths, rut/step ≤ 25 mm against ≥ 80–100 mm ground clearance, and no standing water deeper than the hub-motor sealing line |
| Surface bearing capacity / softness of the main path and headland | Ground-pressure target ≲ 50 kPa must not be exceeded and the surface must not rut progressively under repeated passes; very soft stretches of the **main path only** are listed for light levelling/compaction in Phase 0 (§10), which is the extent of civil site preparation |
| Obstacle inventory across the paths: drip laterals, fertigation hoses, film folds, cable runs, door sills | Clearance and crossing concept; fixed crossings get hose-crossing protectors, everything else must be cleared by the ≥ 80–100 mm clearance or mapped as a no-drive line |
| Gutter type and height (ground gutter vs hanging gutter), substrate slab pitch | Hanging gutters raise the canopy base from ~0.3 m to 0.6–1.2 m and reset the entire vertical work envelope |
| Row pitch, single vs paired plant rows, path width, row length, headland depth | Path geometry, pass length, in-row plant pitch (§2.6) |
| Overhead clearances: crop wire height, vine hooks/reels, irrigation headers, screen tracks, heating pipe drops, lamp rows | Mast height limit and collision set; the top of a high-wire crop is a cluttered volume, not free air |
| Door, corridor and cross-aisle dimensions; row-head space available as a hard turning zone | Row-change mechanism and time (§2.8). A skid-steer base needs a designated turning area at each row head; where the headland is narrow or filmed, the row change becomes a slow multi-point manoeuvre and the time in §2.8 goes to the top of its range |
| Row-end post availability for markers/tags | Absolute-fix fiducials for localisation (§2.6); row-end markers are a site-preparation item |
| Three-phase supply location/capacity, earthing quality, Wi-Fi/LTE coverage per bay | Siting of the **single dock at the head-house**, charge rate, edge-vs-cloud split (§8). The dock power point is the one unavoidable site-preparation item |
| House disinfection method used at crop change (steam, chemical fumigation, H₂O₂ fogging) | Robot evacuation vs survival (§2.14) |
| Crop, cultivar, planting density, training system, pollination method | Model scope and tool set |

### 2.3 Environmental and geometric envelope

| Parameter | Design range | Engineering implication |
|---|---|---|
| Relative humidity | 30–100% RH, **condensation expected** (Indian naturally ventilated houses sit at or near saturation on still nights) | Conformal-coated PCBs, no shared air path between inside and outside the electronics enclosure, heated camera windows, no upward-facing connectors |
| Air temperature — operating | 0–50 °C (full performance 5–40 °C; declared derating 40–50 °C) | Edge GPU/compute-module power modes capped above 40 °C ambient; battery charge inhibit above 45 °C cell temp; pass scheduling shifted to night in summer |
| Air temperature — survival / storage | −5 to 60 °C (north-Indian winter nights; summer under-roof peaks) | Heater on battery below 0 °C before charge; no electrolytics rated < 105 °C in the mast head |
| Thermal architecture | Single choice, not both | **Closed-loop sealed enclosure (IP66) with cold plate and external air-to-air heat exchanger; no filtered intake into the electronics volume.** A separate open, filtered duct cools only the motor/driver bay (IP54, declared 2-week filter service) |
| Enclosure class by zone | Chassis/electronics IP66; arm joints and tool interface IP67; wetted end-effector parts and chassis skirt washdown-compatible to IP69K intent; optics in heated, slightly positive-pressure shrouds | IP65/IP67 alone does not cover hot/chemical washdown or fine condensing mist with conductive cocopeat dust |
| Electrical safety in damp, high-EC environment | Leakage current and insulation | Class I bonding of all exposed metal, 30 mA RCD on the dock feed, continuous insulation monitoring on the traction bus, leakage budget ≤ 3.5 mA; cocopeat dust in condensate is conductive and salty |
| Condensation / dripping | Dew on canopy and robot at dawn; drip lines and leaks | No optical surface facing vertically up without a shroud and air knife; drain paths in every cavity |
| Dust / organic debris | Cocopeat dust, leaf litter, pollen, trimmings | Debris shedding from tyre tread and wheel arches; no debris trap in front of the hub motors; self-clearing taper on the tool-changer interface |
| Chemicals | Fertigation water (EC 2–4 mS/cm), foliar sprays, H₂O₂/peroxyacetic sanitiser, hypochlorite | Material compatibility list; no bare aluminium in the splash zone |
| Path width | 0.8–1.6 m between crop rows; headland 2–3 m | Chassis width **0.65–0.75 m**, set so the narrowest surveyed path (0.8 m) still leaves ≥ 100 mm clearance per side once a 60 mm crop-intrusion allowance for lowered stems, leaf stubs and drip lines is taken; wider paths are free margin. Wide tyres (≥ 90–100 mm section) are inside that envelope, not outside it |
| Driving surface and flotation | Loose sand, soil, gravel, tarpaulin / mulch film / ground cover, concrete, cocopeat spill, wet patches — all without surface preparation | 10–13 inch wide low-pressure pneumatic all-terrain tyres as the default (sand flotation), foam-filled/airless as the puncture-resistant option; **ground pressure ≲ 50 kPa**; non-marking compound and a tread profile chosen not to cut film; slip/traction control on sand |
| Ground clearance and crossings | ≥ 80–100 mm under the lowest chassis point | Must cross drip laterals, fertigation hoses and film folds without snagging; fixed crossings fitted with hose-crossing protectors (§2.2) |
| Turning behaviour | Surface-aware, from the farm map's surface tag | A skid-steer base scrubs when it pivots, which tears tarpaulin/mulch film and digs holes in sand: **pivot turns only at row heads and designated hard turning zones**; on film and sand, slow large-radius or multi-point manoeuvres; turning cost is booked in §2.8's row-change line |
| Speeds | Transit 0.8–1.0 m/s on main paths; in-row imaging 0.2–0.4 m/s; gradeability ≥ 8–10% | Sets pass time (§2.8) and sits under the shared-space ceilings in §2.15, which always dominate when people are present |
| Energy and docking | 48 V LiFePO4 pack, 10–12 h mixed duty; autonomous docking at a single head-house dock with self-aligning charge contacts, plus opportunity charging between missions | Pack sized for a full night window without an intermediate dock visit; dock interruptions are booked in §2.8 and the dock safety case in §2.12 |
| Canopy working band | Fruit/leaf work 0.3–2.2 m (0.6–2.5 m with hanging gutters); head zone 2.5–3.5 m; imaging to 4.0 m | Staged vertical envelope (§2.5): **no manipulation at all in Phases 1–2** (contact-free sensing only, full-height **imaging** via mast), and Phase 3 manipulation limited to ≤ 2.2 m |
| Plant density | Tomato 2.2–2.6 plants/m² = 2.2–2.6 stems/m²; capsicum 2.5–3.3 plants/m² × 2 stems after splitting = **5.0–6.6 stems/m²**; high-wire cucumber 1.4–2.5 plants/m² single stem | Capsicum roughly doubles stem density → worse occlusion, tighter stem pitch, longer cycle time; it is a distinct cycle-time case, not a variant of tomato |
| Light | 50–2000 µmol·m⁻²·s⁻¹ PAR, hard sun/shade stripes under gutters, plus night operation | Active controlled illumination mandatory for repeatable colour and morphology |
| Connectivity | Steel/poly structure, Wi-Fi dead zones common | Edge-first autonomy; the robot must complete a row and park safely with zero connectivity (§8) |
| Stability & force limits (requirement here, design in §3) | Tipping stability factor ≥ 1.5 at full arm extension (the arm is fitted in Phase 3; the Phase 1–2 machine carries the mast only, and the same case is run for the mast-at-height condition), worst slope **and soft/uneven ground**; max arm payload moment stated per configuration; crop-contact force limited to ≤ 30 N with ≤ 10 N on tissue within 150 mm of a growing point; mechanical hard stop above 2.5 m | A 0.7 m wide, 3.5 m tall machine with a multi-kg arm at height is a tipping and crop-damage problem first, and on tyres the ground itself is part of the stability case. Hence: batteries mounted lowest, wide stance, **driving only with the mast below ~1.5 m** (slow creep excepted), and for work above that the robot stops and deploys **4 electric stabiliser legs that level the chassis on the IMU and unload the tyres** before the mast rises. Enforced by interlocks in the safety controller, not by the planner |

### 2.4 Labour baseline, built from arithmetic

Every number below is an **engineering estimate derived in the open, to be replaced by the client's timesheets in Phase 0**. Basis: 1 ha, 25,000 tomato stems, paired plant rows on 1.6 m gutter pitch (≈ 12,500 m of plant line, ≈ 6,250 m of path), season-average week; peak weeks run 1.5–2× on harvest.

| Task | Rate assumption (the arithmetic) | Est. h/ha/week | Status |
|---|---|---|---|
| Harvest | 6–12 t/week ÷ 150–250 kg per picker-hour | **30–50** | Estimate — replace with timesheets |
| Leaf removal / de-leafing | 12,500 plant-ops/week (2–3 leaves, every 2nd week per plant) ÷ 450–700 plants/h | **18–26** | Estimate |
| Lowering / layering | 12,500 plant-ops/week ÷ 500–800 plants/h | **12–20** | Estimate |
| Side-shoot removal | 25,000 plants/week ÷ 1,500–2,500 plants/h | **10–16** | Estimate |
| Clipping / truss support | 12,500 ops ÷ 1,200–2,000/h | **6–10** | Estimate |
| Truss / flower pruning | 12,500 trusses ÷ 1,500–2,500/h | **4–8** | Estimate |
| Spraying / biological release | 1 ha blanket pass 4–8 h, 1–1.5 passes/week | **4–9** | Estimate |
| Crop-waste removal (leaves, stems, culls) | 1.5–3 m³/week handling | **5–10** | Estimate |
| Scouting (walk-by) | 6,250 m paths, 1–3 passes/week | **4–8** | Estimate |
| Data recording (registration plants, forecast inputs) | 10–20 plants × 15–25 min | **2–4** | Estimate |
| Climate/substrate manual checks | Daily rounds | **1–2** | Estimate |
| Pollination check (bumblebee activity) | Weekly | **1–2** | Estimate |
| **Total** | | **≈ 95–155 (planning mid-point ~125)** | ≈ 4,500–7,400 h/ha/yr |

This brackets published Dutch high-wire practice (~2,500–3,500 h/ha/yr) on the high side, which is the right direction for Indian hand operations and lower mechanisation. If the client's timesheets differ by more than ±25%, the business case in §11 is recomputed, not defended.

### 2.5 Staged automation: one source of truth

This table is the single source of truth for what happens when; §2.4's task list supplies the hours it is measured against. The decisive point is that **the robot does not touch the crop until Phase 3**: Phases 1 and 2 are contact-free sensing and AI, and every arm, tool and cutting or spraying task sits in Phase 3. Vertical envelope is staged with it: **Phases 1–2 = full-height mast imaging and no manipulation; Phase 3 = 0.3–2.2 m manipulation plus the same imaging; head-zone manipulation (2.5–3.5 m) is a separate, later variant.** The head zone is harder than harvesting, not easier: soft tissue millimetres from the growing point, amid support wire, hooks and reels, where an error costs the plant for the season rather than one fruit.

| Phase | Window | What the robot does | Target |
|---|---|---|---|
| **1 — See and learn** | M0–M8 | Drives the farm and images/measures every plant: RGB-D, thermal, multispectral, mast micro-climate, LiDAR navigation, plus the fixed bay sensors. Per-plant digital twin and records start; agronomists label, author rules and approve or reject recommendations; first models trained (head advance, leaf area, **chlorophyll index derived from imaging and calibrated against the agronomist's handheld meter**, leaf temperature, stem diameter from images, fruit/flower count and ripeness, symptom triage). Event engine in **advise** mode. **No arm, no plant contact.** Virus-suspect plants are flagged and mapped and the **leaf sample is taken by a staff member guided by the flag** | **0% of manual hours removed.** The deliverable is a per-plant record that does not exist today, plus a measured availability number. Coverage ≥ 95%, disease flagged 3–10 days earlier, plant-identity accuracy ≥ 98% |
| **2 — Sharper AI** | M8–M19 | **Still no arms and no plant contact.** Models retrained on the client's own seasons of data: higher accuracy, fewer false alarms, committed recall, growth/yield/disease-risk forecasts, and climate and fertigation advice moving from advise to **approve-to-act**. In parallel, arms and end-effectors are developed and bench- and trial-tested **off-crop or in a test bay**, including the tool-sterilisation validation gate, so they are ready for Phase 3 | **No hands-on crop hours removed.** What is released is **scouting, recording and decision time — 6–13 h/week of the 125** — and the headline outcome is that **one agronomist can oversee 100+ acres (≈ 40 ha)** because the AI checks every plant and the agronomist reviews only flagged ones. At that area the farm runs more robots or longer visit cycles (§2.8); the ratio is a target to be measured in the pilot and scale-up, not a committed number. Yield effect in this phase is information-driven only, and small |
| **3 — Hands** | M19–M36 | Two arms + tool changer and the **full tool set**: de-leafing, side-shoot and truss pruning, selective harvest, leaf-clip sensor (contact chlorophyll, leaf temperature, wetness), stem calliper, micro-sprayer, pollination head, leaf-punch lab sampler and the sterilisation station. Each task goes live only after it passes its own safety and plant-damage gate | De-leaf 80–92% per attempt with < 2% stem/truss damage; harvest 30–45% of *attempts* with < 5% fruit damage; **yield +2–6% cumulative vs control bays**; total 20–35% task-hour reduction |
| **4** | M36+ | Higher harvest share; head-zone variant if gated | **Conditional.** 40–60% task-hour reduction on the automated set |
| Human-retained throughout | — | Lowering/layering, crate and waste handling, exception handling, tank loading, crop change, roguing, and in Phases 1–2 all hands-on crop work | — |

Phase 4 is gated, not promised. The three measurable gates from Phase 3 that must be passed before Phase 4 is scoped: **(i)** damage-free, grade-acceptable per-attempt harvest success ≥ 75%; **(ii)** crop-damage incident rate ≤ 0.2% of plants touched; **(iii)** availability ≥ 75% sustained over 12 weeks. To be plain: **no one has demonstrated sustained parity with manual picking — on labour hours per tonne and on grade — for robotic harvesting in a production high-wire crop.** §11's commercial model is therefore built on Phase 1–3 value only, with Phase 4 as upside.

**Why partial harvest automation does not yield proportional labour savings.** Picker time decomposes into traverse + inspection (fixed per metre of row) and reach/cut/place (variable per fruit). If the robot takes 40% of the fruit from mixed rows, a human still walks every metre and inspects every truss, so the saving is the variable component only — **our estimate is 10–25% of harvest hours for a 40% fruit share**. The saving only approaches the fruit share under a **row-handover rule**: whole rows (or whole bays) are designated robot-only for a given maturity window, the robot completes them to a declared pick-completeness, and the crew is routed elsewhere. Rows not meeting completeness return to the crew queue. We also report two different success numbers and never conflate them: *per-attempt success* (literature 60–90%, occlusion-dependent) and *damage-free, grade-acceptable success*, which is materially lower and is the only one that enters the business case.

### 2.6 Plant addressing in a crop that moves

Every observation and action must bind to a stable identity or §7 has nothing to learn from. The hard part is that in high-wire tomato and cucumber the plant is **lowered and leaned along the row every 1–2 weeks**: the root stays in its slab, the head and the whole working zone migrate along the row. At 0.2–0.3 m per lowering over 20–25 lowerings, cumulative along-row offset is **3–8 m by end of season** — so the stem above slab *n* belongs to a plant rooted 6–16 slots away. Slot index alone as a primary key would silently mis-bind every per-plant time series from about week 8 onward.

- **Entity model:** a plant has two coordinates of the same identity — `root_position` (fixed `site/structure/bay/row/side/slot_index`, stable for the season) and `head_position(t)` (along-row, time-varying). `stem_id` handles capsicum stem splitting and replants.
- **Lean model:** per row, a `lean_direction` and a cumulative `lean_offset(t)`, updated at every **lowering event** (logged by the crew leader in the app, independently confirmed by vision tracking of clip positions, de-leaf scars and internode pattern). Resolution is `(row, side, along-row x, height) → plant` via the lean model, not by slot index.
- **Re-anchoring:** after each lowering the robot runs a reconciliation pass on the affected rows; disagreement between the logged offset and the vision estimate beyond ±0.15 m raises a row-level exception and freezes writes for that row until resolved. End-of-row offsets are re-anchored against infrastructure fiducials.
- **Stem-clip tags — recommended.** The lean problem is the strongest argument for them: a tag on the stem clip *travels with the plant*. Clips are applied anyway, so the only addition is a printed/laminated high-contrast fiducial on the clip — ≈ 25,000 of them per hectare. We recommend tagging every plant from Phase 2, and a 200–500 plant registration subset in Phase 1 to measure how much the lean model needs them.
- **Infrastructure fiducials — count and derived spacing.** Printed/laminated or retroreflective high-contrast fiducials (DataMatrix with a retroreflective border, AprilTag/QR on row-end posts), mounted above the splash zone on gutter posts. *Not* engraved ArUco — ArUco detection needs black/white contrast that engraving does not give. Count: 6,250 m of path, both walls, at spacing *s* → 12,500/*s* tags. The spacing comes from a drift budget, not a guess, and the budget is a **wheeled** one: fused LiDAR + IMU + wheel-odometry dead reckoning drifts ≤ 2% of distance travelled between absolute fixes on these surfaces (wheel slip on loose sand and on wet film is the dominant term), worst-case error at mid-span, target ≤ ±40 mm → *s* ≤ 4 m → **≈ 3,125 fiducials/ha**; accepting ±50 mm allows 5 m spacing and ≈ 2,500 tags. Row-end tags are additional and are a site-preparation line (§2.2).
- **No passive UHF RFID as a position source.** EPC Gen2 in a wet steel-and-poly structure with a dense water-filled canopy suffers heavy attenuation and multipath, and a read gives presence in an uncertain zone, not a position. Where an RF fallback is wanted we use **short-range HF/NFC read at a known mechanical standoff**, which is positional by construction.
- **Localisation accuracy, stated for a wheeled base.** There is no mechanically constrained path to encode against, so every number here is earned by sensing: 3D LiDAR + IMU + wheel odometry (optionally visual-inertial odometry) fused in an EKF, map-based localisation across the farm, LiDAR/stereo row-following that holds a lateral offset of **±2–3 cm** inside the row, and absolute fixes from row-end and gutter-post fiducials and plant-ID tags. Committed performance: **±3–5 cm anchored** along-row and lateral, with ≤ 2% drift between fixes, re-anchored every ≤ 4–5 m, plus explicit **wheel-slip detection** by disagreement between wheel odometry and the LiDAR/VIO solution (a slipping wheel on sand otherwise injects phantom travel straight into the plant index). Consequences for addressing: worst-case stem pitch is capsicum after splitting (≈ 210 mm on paired rows), and tomato single-row is ≈ 250 mm, so at ±30–50 mm **position alone does not reliably resolve a stem in either case** and depth-image stem detection is a *required* disambiguator, not a confirmation nicety. Only tomato on paired rows (≈ 500 mm) is resolvable from position, and even there the stem detector runs. This is also why the stem-clip tags above are recommended.

### 2.7 Observability: what a pass can and cannot see

"100% coverage" is not achievable and would be challenged on the first site visit. Two of the diseases that matter most hide exactly where a path-side drive-by cannot look: *Leveillula taurica* (the common tomato powdery mildew in hot protected cultivation) sporulates on the **leaf underside** and first appears above as diffuse chlorotic blotches, not white powder; *Botrytis* in high-wire tomato is predominantly a **stem/wound lesion** at de-leaf scar height and a flower/calyx problem deep in the canopy.

Viewing-geometry requirements follow directly, and we define coverage as a measurable, testable quantity:

| Observability metric | Phase 1 target | How |
|---|---|---|
| % of stem length in 0.3–2.2 m imaged per pass | ≥ 70% | Mast cameras at stem height from both flanking paths |
| % of stem imaged specifically at the de-leaf scar band | ≥ 80% of scars < 7 days old | Dedicated low, upward-angled stem camera; Botrytis lesion detection |
| % of leaves with **upper** surface imaged ≥ 1×/7 days | ≥ 85% | Multi-height mast capture |
| % of leaves with **both** surfaces imaged per 7 days | **5–15% (rotating sample)** | Upward-looking and pan-tilt-articulated mast camera heads — no arm is involved, since Phase 1 is contact-free; a full-plant underside look takes 8–15 s, so 100% weekly is 55–100 h and does not fit the available machine hours (§2.8). A 10%/week rotation gives every plant an underside look every ~10 weeks, **plus 100% underside imaging inside a declared hotspot zone on event** |
| % of trusses in 0.6–2.2 m imaged | ≥ 80% | Both-side capture |
| Expected occlusion loss (fruit/leaf not visible from either path) | 15–30%, measured in Phase 1 | Reported, not hidden |

Night imaging is not shadow-free — a robot carrying its own strobe into a dense canopy produces hard self-shadowing and specular highlights on wet leaves. The correct claim is **controlled, repeatable illumination**, with self-shadowing managed by multi-angle flash sequencing and cross-polarised channels for wet, glossy surfaces.

**Measurement accuracy we commit to (spec table in §5):**

| Variable | Requirement | Note |
|---|---|---|
| Leaf temperature | ±2 K absolute, **±0.5 K relative within frame**, with on-board temperature-controlled reference target in the field of view; emissivity assumed 0.96–0.98 | Uncooled microbolometers of the compact 160×120–640×512 class cannot resolve a 0.5–2 K leaf-air differential from absolute readings — we report **leaf-minus-air** and **leaf-minus-dewpoint margins** against concurrent air T/RH/PAR, never absolute leaf temperature |
| Stem diameter | ±0.3 mm at a defined reference height (200 mm below the growing point) | Repeatability matters more than accuracy; same geometry every pass. Measured **from images** in Phases 1–2; the contact stem calliper that tightens this is a Phase 3 tool |
| Chlorophyll / greenness index | relative index per plant, trended per plant; ≥ 0.8 rank correlation with the agronomist's handheld meter on a weekly calibration subset | Phase 1 delivers this **from multispectral imaging only**, calibrated against the handheld meter on registration plants. The contact leaf-clip sensor that gives an absolute reading arrives in Phase 3 |
| Daily height / head delta | ±3–5 mm against a 20–35 mm/day growth signal | Requires the lean model (§2.6) to compare the same plant |
| Truss count | recall ≥ 95% | In the 0.6–2.2 m band |
| Open-flower count per truss | recall ≥ 85% | §2.9 |
| Fruit count / colour stage | recall ≥ 90% of visible fruit; ±1 colour stage, ≥ 85% agreement with a human grader | Visible fruit only; occlusion loss reported separately |

### 2.8 Duty cycle, pass budget and what one robot covers

The pass is **multi-stop**, because a 0.3–4.0 m canopy cannot be captured by a fixed camera at constant speed, and travel dominates.

**Geometry (1 ha, 1.6 m gutter pitch, 100 m rows):** ≈ 62 paths × 100 m = **6,250 m of path**. In a paired-row layout each canopy wall is flanked by two paths, so **driving every path once gives two-sided coverage of every wall**.

**Full-coverage imaging pass, mast configuration A (4 fixed-height camera clusters at ~0.6/1.4/2.2/3.2 m plus one lift-mounted head for 3.2–4.0 m):**

| Component | Basis | Time |
|---|---|---|
| Travel | 6,250 m of in-row imaging travel at 0.4 m/s | 4.3 h |
| Stops | stop every 1.0 m (≈ 4 stems per stop), 2.5 s settle + multi-exposure + thermal + multispectral | 4.3 h |
| Row changes | 62 changes; wheeled row-head manoeuvre 40–70 s on a hard turning zone, 70–120 s where the headland is narrow or filmed and the pivot must become a multi-point manoeuvre (§2.3) | 0.7–2.1 h |
| Dock / charge / optics wipe | 2–3 interruptions × 20 min | 0.7–1.0 h |
| **Total per full-coverage pass** | | **≈ 10–12 h** |

**Mast configuration B (single sensor head on the lift):** two height passes or a lift traverse at each stop (+4–6 s/stop) → **≈ 20–28 h per pass**. We will specify configuration A and state what the extra camera clusters add to the bill of materials, because configuration B halves achievable pass frequency.

**Available machine hours, as a sensitivity rather than an assertion.** Scheduled window: 11 h/day outside crew hours (crew present 06:00–17:00; dock 20:00–22:00 sits inside the window) = 77 h/week, plus up to 6 h/day of shared-space work in bays the crew is not in = up to 42 h/week, so **≤ 119 h/week scheduled**. The crew-free window is **11 h/day**, which is what the crew's 06:00–17:00 presence and the 20:00–22:00 dock block leave.

| Availability | Productive h/week | Imaging passes/week (11 h each) | Residual hours — extra imaging cadence, targeted re-visits and underside rotation in Phases 1–2; acting hours from Phase 3 |
|---|---|---|---|
| 60% (plausible year 1) | 71 | 1 | ~60 |
| 75% | 89 | 1–2 | ~67 |
| 85% (year 2–3 target) | 101 | 1–2 | ~79 |

Availability is **contractually measured in Phase 1**, defined as: uptime = scheduled hours minus all hold/fault/recovery time; plus **mean distance between interventions (MDBI, m of path)** and **mean time to recover (MTTR, min)**. We will not argue these numbers; we will publish them weekly from the pilot.

**One robot, one continuous rotation — how the hours are allocated.** The design point of this proposal is that **a single robot serves a whole farm on its own.** More robots are an option that buys cadence, never a precondition. The scheduler is therefore not a fixed timetable but a **continuous, event-driven, priority-ordered rotation** over one machine's productive hours:

1. **Event interrupts** — suspected disease or virus symptom, alarm, watchdog or safety event, dripper-failure signature, climate excursion. These pre-empt everything in the same shift (§2.9).
2. **Work tasks that are due** — in Phases 1–2 this means due *imaging* work only: targeted re-visits, underside looks, phenotyping at fixed geometry, and sampling flags that a staff member then acts on. From Phase 3, when the arms arrive, it also means de-leafing windows, side-shoot and truss pruning, robotic leaf-punch sampling and harvest maturity windows — due-date driven, with the row-handover rule in §2.5 deciding what the robot is allowed to own.
3. **Scouting rotation** — the residual hours, spent so that every plant is imaged inside a declared cycle, with stratified sampling and risk weighting choosing the order rather than a lawn-mower sweep.

The honest consequence is that **imaging cycle time is a function of farm area, not a constant.** On the arithmetic above, one full-coverage imaging pass is ≈ 10–12 h per hectare and one robot has ~60–79 h/week left after that pass:

| Farm area served by one robot | Full-coverage imaging cycle | What the rotation looks like |
|---|---|---|
| ~0.5 ha | ≈ 5–6 h per pass → **drive-by imaging of every plant roughly daily** | Ample residual hours for acting tasks and for 100% underside imaging inside a hotspot zone |
| ~1 ha | ≈ 10–12 h per pass → **every plant every 1–3 days** at 60–85% availability | The case all numbers in this section are derived for; 1–2 passes/week of *full-coverage multi-sensor* capture plus daily lighter drive-by passes |
| ~2 ha | ≈ 20–24 h per pass → **every plant every 3–5 days** | Full-coverage passes drop to ~1/week; stratified sampling and risk-weighted prioritisation carry the rest |
| ~4 ha and above | **Every plant every 7–10 days or worse** | Full coverage is no longer the operating mode. Scouting becomes a risk-weighted sample (declared coverage %, not 100%), and the §2.11 discovery-delay claim degrades accordingly — we will say so rather than quote a cadence we cannot hold |

**What a second or third robot buys, stated plainly.** Nothing in the architecture, the data model, the safety case or the Phase 1–3 value depends on more than one machine. A second robot buys exactly three things: (a) **cadence** — halved imaging cycle time at the same farm area, which is what moves §2.11's symptom-to-discovery interval down; (b) **throughput** — more acting hours in the peak harvest and de-leaf weeks, where one robot is hour-limited rather than capability-limited; (c) **outage cover** — the degraded-mode exposure in §2.18 shrinks, because a single-robot farm has no redundancy by construction. A third adds the same, with diminishing returns once shared-space congestion and crate logistics bind. It buys **no new capability**, and we do not price Phase 1–3 value on it.

**Harvest-hour arithmetic, shown so it can be checked.** Peak 10 t/ha/week, 120 g mean fruit → **≈ 83,000 fruit/week**. Nominal detect–approach–cut–place cycle 10 s; at 75% first-attempt success with one re-attempt → ≈ 13.3 s per fruit *harvested*; plus inter-fruit travel, row-head manoeuvres and crate exchange (+20%) → **≈ 16 s per fruit delivered**, i.e. ≈ 225 fruit per productive robot-hour.

| Automation share of peak fruit | Fruit/week | Robot-hours/week required | Within one robot's acting hours (~60–79 h/week)? |
|---|---|---|---|
| 100% (not our plan) | 83,000 | ≈ 369 | No — not reachable at any availability |
| 45% (Phase 3 ceiling) | 37,000 | ≈ 166 | No at peak with one machine; needs a second robot or a non-peak week |
| 30% (Phase 3 entry) | 25,000 | ≈ 111 | No at peak; **yes in a ~6 t/week shoulder week** |
| 15–20% | 12,500–17,000 | ≈ 56–75 | **Yes** — this is what one robot delivers in a peak week |

So the defensible statement is: **one harvest-configured robot covers ~15–20% of peak-week fruit on a hectare, and the Phase 3 30–45% share is reached either in non-peak weeks or by adding a second machine** — not a fleet requirement. Imaging-only duty needs a fraction of one robot's hours, which is why Phases 1–2 are single-robot by design rather than by compromise — and also why the Phase 2 "one agronomist per 100+ acres" outcome is an *oversight* ratio: at 40 ha the farm is running several robots or accepting a longer visit cycle, exactly per the cadence table above.

**Harvested-product logistics, which is on the critical path.** 10 t/week ≈ 1.4 t/day. With a 70 kg on-board buffer that is **~20 crate exchanges/day at 2–3 min each = 40–70 min/day**, which is why operator time is split in §2.16. Options we will specify: on-board 70 kg buffer with crew-side exchange at the headland; or a towed 200 kg trailer (7 exchanges/day), which needs wider headland clearance and, on a skid-steer base, a tow hitch and turning discipline that make row-head manoeuvres slower and forbid pivoting with the trailer attached. Every crate carries a **lot ID linked to the set of `slot_id`s it was picked from**, which is the only way the pack-house grade feedback in §2.17 can be attributed per plant.

### 2.9 A day in the life

This is **one robot's day**, and the clock below is the default shape of its rotation, not a fixed timetable: the priority order in §2.8 (event interrupts → due work tasks → scouting rotation) always wins, so any block can be pre-empted and picked up later in the cycle.

```mermaid
flowchart LR
  A["22:00-04:00\nNight pass\nfull-coverage imaging, controlled strobe"] --> B["04:00-06:00\nDawn pass\nleaf temp vs dewpoint margin, dew presence, overnight growth delta"]
  B --> C["06:00-09:00\nCrew arrival\nrobot yields; works bays per labour plan or docks"]
  C --> D["09:00-17:00\nPhase 1-2: daytime imaging in bays the crew is not in\nPhase 3: harvest / de-leaf cycles, crate exchange\nshared space, speed-limited"]
  D --> M["11:00-14:00\nMidday stress pass\ncanopy temp vs air T, RH, PAR with reference target"]
  M --> D
  D --> E["17:00-20:00\nPhenotyping pass\nstem diameter, height delta, truss and flower count"]
  E --> F["20:00-22:00\nDock\ncharge, washdown, optics and filter service, data sync\n(blade service only from Phase 3)"]
  F --> A
  D -. "event interrupt" .-> G["Targeted re-visit\nunderside imaging, hotspot confirm,\nsample flag for a staff member (robot sampling from Phase 3)"]
  G --> D
```

- **Night (22:00–04:00):** highest-value window. No people, stable canopy temperature, controlled repeatable illumination. Full-coverage RGB-D + thermal + multispectral of the scheduled bays.
- **Dawn (04:00–06:00):** At dawn stomata are closed or barely opening and transpiration is near zero, so leaf-air differential carries almost no stress information; in a heated house the pre-dawn minimum-pipe regime couples the canopy *to* the heating system rather than decoupling it. The dawn pass is therefore for what it is genuinely good at: **leaf-temperature vs dewpoint margin (condensation and *Botrytis* risk mapping), dew presence and duration, and the overnight growth increment.**
- **Midday (11:00–14:00):** the **stress and transpiration window** — high light, high VPD — requiring concurrent air T, RH, PAR and an in-frame reference target, and reported as differentials (§2.7).
- **Crew hours:** shared-space mode (§2.15 numbers). Preferred behaviour is to work bays the crew is not in, from the day's labour plan imported from the farm's system (§8). In Phases 1–2 what the robot does in those bays is imaging and re-imaging; the harvest and de-leaf cycles that fill this block appear only in Phase 3.
- **Evening (17:00–20:00):** phenotyping at fixed geometry — stem diameter at reference height, head height, growth delta, truss and flower counts.
- **Event interrupts:** a high-confidence detection (suspected virus symptom, mildew cluster, wilt, dripper-failure signature, climate excursion from the fixed network) pre-empts the schedule for a targeted re-visit in the same shift. The re-visit is imaging; where the call needs tissue, the robot writes a **sample flag with a map and a photograph and a staff member takes the leaf sample** — the robotic leaf-punch sampler is a Phase 3 tool. Thresholds and the escalation ladder are in §7; models in §6.
- **Pollination, scoped honestly:** Phase 1 already delivers **flower counting and open-flower staging per truss**, because both come from imaging. Bumblebee bite-mark assessment on the staminal cone needs close, well-lit, near-normal views of a frequently occluded flower in the 2.5–3.5 m head zone; we will attempt it only on a **targeted close-range sample of 100–200 registration plants per week** with the mast camera, and we state the expected detection reliability as **unknown until the pilot measures it**. Any *mechanical* pollination — the pollination head — is Phase 3.

### 2.10 Detachment mechanics and tool hygiene — the de-leafing specification

De-leafing is a **Phase 3** task, performed by the arm and tool set that arrives with that phase; nothing in Phases 1–2 touches a leaf. The specification is stated here because it is a condition of entry to Phase 3, and because the bench and test-bay validation of the tool and its sterilisation cycle runs through Phase 2 (§2.5) so that the gate can be passed before anything cuts in the crop. Cut-and-drop de-leafing is not a low-risk first acting task: agronomically it is the opposite, and the specification reflects that:

1. **Stub control.** Leaves are snapped flush at the stem in practice precisely to avoid petiole stubs; a cut leaving a 10–30 mm stub is a classic *Botrytis cinerea* stem-canker entry point in exactly the high-RH, low-light conditions described above. Specification: **snap/break or flush shear with stub ≤ 5 mm**, verified in-process by a post-action close-range image of the scar on every plant acted on, with scar quality logged as a per-plant metric and the plant flagged if stub > 5 mm.
2. **Blade sanitation is a ConOps requirement, not a §9 footnote.** A single blade touching consecutive plants is a mechanical transmission vector for **ToBRFV, PepMV, ToMV and potato spindle tuber viroid** — growers already restrict knife use for this reason. Specification: **per-plant blade sanitation** by heated-blade cycle (≥ 2 s at ≥ 150 °C) or disinfectant dip with wipe, **budgeted at 1.5–3 s per plant** inside the de-leaf cycle time; UV alone is not accepted for a soiled blade. During a declared outbreak: **dedicated tooling per block**, per-row blade exchange, and a tool quarantine log. Cross-reference §9 for validation.
3. **Leaf collection, or the labour is booked.** "Cut and drop" puts inoculum on the floor and adds to the crop-waste removal hours the same table assigns to humans. Either the end-effector carries a **leaf catch bag (40–60 L, emptied at the headland with the crate exchange)** — our preference, and the basis of the §4 concept — or the additional floor-clearing labour (estimated 3–6 h/ha/week) is **subtracted from the claimed savings**. We will not claim both.
4. **Tyre and wheel hygiene at every block boundary — the one hygiene item that applies from Phase 1,** because the machine drives the farm from day one even though it touches nothing: drive-through wash/disinfection mat or brush-and-spray station at each bay entrance, logged; the robot's own tyres are otherwise a cross-contamination path between blocks and between crop cycles. This matters *more* on a wheeled machine than on any guided one: an all-terrain tread driven over soil, cocopeat spill and wet patches picks up and carries soil, and soil is the transport medium for *Fusarium*, *Ralstonia*, *Phytophthora* and nematodes. Specification: tread pattern chosen to shed rather than pack debris, no closed cavities in the wheel arches, and the wash station sized for the full tyre circumference.

### 2.11 Disease, virus and the limits of imaging

Pathogen set for the stated crops, against Indian/global reality:

| Crop | Priority pathogens and pests | Imaging-visible? |
|---|---|---|
| Tomato | ToLCV complex (begomoviruses), **ToBRFV**, PepMV, **GBNV / CaCV** (the dominant tospoviruses on Indian tomato — *not* TSWV *sensu stricto*), *Leveillula taurica* and *Oidium neolycopersici*, *Botrytis cinerea*, *Fusarium oxysporum*, *Ralstonia solanacearum*, *Tuta absoluta*, whitefly, thrips, root-knot nematode | Partially; mosaics and curl are non-specific, tospovirus necrosis late, *L. taurica* underside-first (§2.7) |
| Cucumber | **CGMMV**, **ToLCNDV** (primarily a cucurbit problem), downy mildew, powdery mildew, *Fusarium*, broad mite | CGMMV mottle detectable but non-specific; mildews good |
| Capsicum | ChiLCV, CMV, CaCV, *Leveillula*, *Phytophthora*, **broad mite**, thrips | Broad-mite distortion detectable; viral curl ambiguous |

**Latency vs discovery delay — the only honest split.** Begomovirus symptoms appear ~2–4 weeks after inoculation; the **latent period is not addressable by any RGB, thermal or hyperspectral sensor we will ship.** What the robot compresses is the **symptom-to-discovery delay**, from today's 5–15 days to **one tier-1 revisit interval plus one adjudication cycle after first symptom expression on an imaged upper surface — 3–5 days at the §1.2 committed 72 h cadence.** A <48 h claim is arithmetically unavailable at any cadence we commit to with a single robot, and §2.8 is explicit that the cadence — and therefore this interval — stretches with farm area: on ~2 ha served by one machine, expect **4–7 days**, and beyond that the claim becomes a sampled-coverage claim rather than a per-plant one. For **underside** pathogens (*Leveillula taurica*, cucumber downy mildew, *Passalora*) the binding constraint is the 5–15% weekly underside rotation in §2.7 and §5.5, so expected discovery lag is **7–14 days outside a declared hotspot zone**, falling to <48 h only inside a zone where 100% underside imaging has been triggered on event. We state the two separately rather than averaging them. We claim only that, and we say in the proposal that vector control and clean propagation material remain the primary defence.

**Confirmation mapped to pathogen class** — ELISA is not a universal answer and is unreliable for the begomoviruses:

| Pathogen class | Confirmation method |
|---|---|
| Tobamoviruses (ToBRFV, ToMV, PepMV), CMV | Lateral-flow strip on-farm; RT-PCR for first-in-house ToBRFV confirmation |
| Begomoviruses (ToLCV, ChiLCV, ToLCNDV) | **PCR / LAMP only.** ELISA is not a reliable diagnostic here and no general lateral flow exists |
| Tospoviruses (GBNV, CaCV) | ELISA (validated) or lateral flow where available; LAMP for species resolution |
| CGMMV | Lateral flow for screening, RT-PCR for confirmation |
| Fungal / bacterial / nematode | Microscopy, selective plating, lab referral |

**Two-track roguing policy** (per-plant lab confirmation before every removal is operationally impossible at outbreak scale and slower than vector spread):

- **Track A — first detection of a new pathogen in the house:** confirm-then-rogue. Flag → sample → lab/strip confirm → agronomist authorises → rogue. Hours-to-days. **Who takes the sample is phase-dependent:** in Phases 1–2 the robot flags and maps the suspect plant and a **staff member takes the leaf sample guided by that flag**; the robotic leaf-punch sampler with its sterilisation station is a Phase 3 tool, and only then does the sampling step itself become machine work.
- **Track B — established outbreak of a confirmed pathogen:** detect-pattern-then-rogue-immediately on the vision call, with a **confirmed subset (10–20% of removals, or 20 plants/week minimum)** sampled to keep the model's precision measured. False-positive cost (one plant) is accepted against vector-spread cost.
- **Roguing SOP, stated because it is where outbreaks are made worse:** bag the plant *in situ* before any movement, never drag it down the row, cut at substrate level, glove change and tool disinfection between plants, bagged material out of the house by the shortest route, and the removal written to the per-plant record with photographs. Roguing itself is **human-executed and never autonomous** in any phase we are proposing.

### 2.12 Preconditions for unattended operation

A 0.7 m wide, ~3.5 m tall machine with a lithium pack and unattended charging — and, from Phase 3, a powered arm — alone in the structure from 22:00 to 04:00, is the single most likely reason a safety officer or insurer blocks the pilot. The arm-specific clauses below bind from Phase 3; everything else binds from the first unattended Phase 1 night pass. Unattended operation is enabled only when **all** of the following are in place. §9 holds the detail; the constraint exists here.

- **Remote watchdog** with ≤ 5 s heartbeat to the dock and to our NOC; loss of heartbeat → auto-safe-stop with arm retracted and brakes applied within 2 s.
- **Tip/tilt and collision abort:** IMU-based tilt limit, bumper and current-spike abort, independent of the AI perception stack. On a tyred base two further interlocks are in the same safety-rated layer: **no travel with the mast above ~1.5 m** (slow creep excepted), and **no mast extension above that height unless the 4 stabiliser legs are deployed, loaded and the chassis levelled** — both enforced in hardware, because soft or rutted ground at night is exactly the condition under which a planner-level check is worth nothing.
- **Traction and slip abort:** sustained wheel slip, loss of odometry/LiDAR agreement, or a drive current signature consistent with a dug-in wheel triggers a hold and a call-out rather than further torque; the unattended failure mode we refuse to allow is a robot digging itself into wet sand for six hours.
- **Per-row crop-damage self-check (Phase 3, when there is an action to check):** post-action imaging compared with pre-action; anomaly rate above threshold within a row → automatic hold on the whole task class, not just the plant. This is what prevents six hours of systematic damage from one bad calibration. In Phases 1–2 the equivalent night self-check is a **contact check**: any unexpected canopy contact or brush-past on the chassis or mast raises a hold and a logged exception, because the Phase 1–2 promise is that the robot touches nothing.
- **Hard limits at night:** reduced travel speed throughout, and from Phase 3 a reduced arm force ceiling plus **no tool class enabled that has not completed 2 weeks of attended operation**.
- **Named on-call human** (farm side) with a contracted response-time target (we propose 60 min), reachable by automated call-out, with authority to stop everything.
- **Fire-separated dock** with battery thermal monitoring, cell-level temperature telemetry, charge inhibit outside 0–45 °C, smoke detection and a physical barrier from the crop; charging never unattended in the crop row.
- **Lone-worker rule** for the technician recovering a stuck robot at night: no solo entry, buddy or check-in protocol, lighting, and a documented lockout before any manual arm handling. This is a resourced line in §11, not an assumption.

### 2.13 Crop protection: regulatory and residue machinery

Spot spraying (Phase 3) cannot be scheduled as a robot capability alone. In India, application is governed by the **Insecticides Act and Rules and by label directions**, and re-entry intervals, PPE, spray records and export MRL compliance (GlobalG.A.P., EU MRLs) attach to every application. Requirements that are part of the operating concept:

- **Label compliance sets the dose, not the robot.** The AI may propose a target zone and a product from the approved list; it may never propose a dose outside label.
- **Automatic re-entry-interval enforcement:** treated zone locked out in the farm system for the label REI, with physical signage placed at the bay entrance (robot-deployed flag or an interlocked door indicator) and the crew leader's work map updated automatically.
- **Per-zone, per-plant electronic spray record** — product, batch, dose, volume, timestamp, operator/approver, weather and zone geometry — exportable for GlobalG.A.P. and MRL audit.
- **Robot wash-down before leaving a treated zone**, so deposit is not carried to the dock or to untreated bays; wash water handled per the farm's effluent practice.
- **Tank mixing and loading are human-only tasks** with PPE, and they are *not* inside the 20 min/day routine-attention budget; they are resourced with the crop-protection crew.
- **Approver:** spot spraying is enabled only with the client's crop-protection manager named as the approving authority for each product/zone class, and **never unattended at night in Phase 3**.

### 2.14 Crop cycle, interplanting and seasonality

| Period | Robot concept of operation |
|---|---|
| Crop 8–11 months | Normal operation; models pinned per crop and cultivar |
| Crop change, 2–4 weeks (clear-out, steam or chemical disinfection) | **Robot evacuated** — we will not claim survival of steam (> 70 °C) or formaldehyde/chemical fumigation. Stored in the service room; dock, paths and turning zones disinfected by the farm's normal regime. If the client uses H₂O₂ fogging only, the robot may remain with optics and vents sealed, subject to a materials test in Phase 0 |
| Return to service, 3–5 days | Full recalibration: camera intrinsics/extrinsics, thermal reference, wheel-odometry scale factors and IMU bias, and from Phase 3 tool-changer repeatability; **farm map re-surveyed, including surface tags and turning zones, because clear-out and disinfection change the floor** (fresh film laid, paths re-levelled, hose runs moved); fiducial and row-end tag map re-surveyed; new slot map loaded; per-plant history archived and a new season opened |
| Model handling at crop change | Crop/cultivar-specific heads reset; transfer from prior seasons as initialisation only, with a declared cold-start precision drop for the first 3–4 weeks |
| Interplanting (4–8 weeks, old and new crop together) | Stem density temporarily ~2×, paths congested, two addressing generations coexist. Robot restricted to **imaging only** in interplanted bays; no cutting, reduced speed, or halted if clearance falls below the surveyed minimum. In Phases 1–2 this is no restriction at all, since imaging is the whole operating mode; from Phase 3 it means the arm is disabled in interplanted bays |
| Utilisation consequence | **6–10 weeks/year of asset idleness** (crop change + recalibration), i.e. an 80–88% calendar ceiling before availability is applied. This belongs in §11's value case and in the asset-life basis |

### 2.15 Shared space and safety envelope (numbers here, detail in §9)

- **Speeds:** ≤ 0.3 m/s in a row shared with people; ≤ 0.6 m/s in a bay confirmed empty; ≤ 1.0 m/s in the headland with no person detected.
- **Protective stop:** speed-and-separation monitoring with a protective stop completing within ≤ 0.35 m of travel at 0.3 m/s (≈ 0.15 m braking + sensing and control latency); arm motion suspended and brought to a monitored stop before the platform stops.
- **Detection:** safety-rated scanner channels able to detect a 70 mm diameter test cylinder at ≥ 4 m along the row, plus a low scan plane for a person lying down.
- **Architecture:** the safety function is implemented in **safety-rated hardware and does not depend on the AI perception stack** — the perception models may only *add* caution, never grant permission. Target PL d / Cat 3 per ISO 13849-1.
- **Standards frame:** ISO 3691-4 (driverless industrial trucks / AGV layer), ISO 10218-1/-2 with ISO/TS 15066 (manipulator and collaborative operation), ISO 18497 (highly automated agricultural machinery), IEC 60204-1 (electrical), IEC 62443 (OT security, §8).
- Presence signalling: continuous audible tone and beacon whenever moving in shared hours; e-stops reachable from both sides of the chassis and at the dock.

### 2.16 How people and the robot share the farm

| Role | Interaction | Accountable for |
|---|---|---|
| **Agronomist (teach / approve / override)** | Labels images and symptoms, writes and tunes rules in agronomist-facing language, reviews the daily exception queue, and approves every new automated action class before it is enabled. Phase 1 is **advise mode** — the agronomist approves or rejects recommendations and every rejection is a training signal; Phase 2 moves climate and fertigation advice to **approve-to-act**, which is what makes the 100+ acre oversight ratio arithmetically possible; Phase 3 adds approval of each physical task class, one gate at a time | The crop. No new intervention type is ever enabled without a named agronomist's approval; every automated action traces to a signed rule/model version (§7, §9) |
| **Operator / technician (farm side)** | **Routine attention:** dock check, filter service, optics wipe, calibration check — target **≤ 20 min/day/robot**, with blade and tool service added from Phase 3. **Material handling, sized from throughput — a Phase 3 line, zero in Phases 1–2:** ~20 crate exchanges/day plus leaf-bag emptying = **40–70 min/day** at 10 t/ha/week. In Phases 1–2 the farm-side time is the routine-attention budget plus the **leaf samples a staff member takes against the robot's flags** (§2.11), which is minutes per week, not per day | Uptime and product flow. The two budgets are reported separately so neither hides inside the other |
| **Crew leader** | Receives the robot's daily work map (hotspot locations, plants flagged for sampling, rows needing de-leafing or picking by hand, rows the robot will occupy and when, and from Phase 3 re-entry lockouts) and logs lowering events | Crew productivity. The robot is a planning input, not a competitor for the row |
| **On-call (night)** | Call-out for watchdog loss or stuck robot, 60 min target, buddy rule (§2.12) | Unattended-hours recovery. A resourced line, not an assumption |

**Exception-queue capacity — a hard budget, because otherwise the system moves labour from the row to the office.** At even a 0.5% flag rate across 25,000 stems the raw queue is ~125 items/day. Design rules: triage into three tiers (act-now / observe-next-pass / log-only); **spatial and pathogen-class hotspot grouping**, so a 40-plant mildew cluster is one item with a map, not 40 items; a **hard cap of ≤ 30 reviewable items/day**. On exceeding the cap the system raises confidence thresholds for the lowest tier, surfaces a single "queue saturated — N items suppressed, here is the distribution" item, and never silently drops a detection. Queue volume, agronomist time-on-queue and the suppressed count are pilot KPIs (§10). **This budget is also the mechanism behind the Phase 2 outcome** that one agronomist can oversee 100+ acres (≈ 40 ha): the AI checks every plant, the agronomist reads a capped, grouped queue of flagged plants rather than walking the crop. The honest condition attached is that precision has to be good enough by then for the cap to hold at that area — which is exactly what Phase 2's retraining on the client's own seasons is for, and why we state the ratio as a target measured in the pilot and scale-up.

Two cultural points that decide pilot success: the robot must be **visibly subordinate to the crew** in shared hours — it yields, it does not negotiate — and the agronomist must experience the system as **their** knowledge amplified, with an override that always works and is always logged.

### 2.17 The operating loop

```mermaid
flowchart TD
  S["SENSE\nrobot: RGB-D, thermal, multispectral, stem gauge\nfixed IoT: T/RH, PAR, CO2, EC/pH, substrate WC"] --> M["MODEL\nper-plant state: growth rate, stress, disease risk,\ntruss load, maturity, phenotype history"]
  M --> D["DECIDE\nagronomist-trained policy + rules + thresholds\nproposes action, confidence, priority"]
  D --> G{"Autonomy gate\nclass approved for this crop stage?\nconfidence above threshold?"}
  G -- "yes" --> A["ACT\nPhase 1-2: re-image, sample flag, advice to a human\nPhase 3: harvest, de-leaf, prune, spot-treat, sample"]
  G -- "no" --> H["ESCALATE\nexception queue to agronomist / crew task list"]
  H --> Q{"Human decision\nagronomist or crew leader"}
  Q -- "approve" --> A
  Q -- "reject / defer / no action" --> R["RECORD DECISION\nreason code written to label store"]
  D -. "advisory only" .-> CC["Climate / irrigation advisory\nsetpoint RECOMMENDATION to grower\nno write access to the climate computer"]
  A --> O["OBSERVE OUTCOME\nnext-pass imaging, scar quality, yield + pack-house grade,\nlab confirmation of disease calls"]
  O --> L["LEARN\nlabel store, model retrain, threshold tuning,\nrule version bump with agronomist sign-off"]
  R --> L
  L --> M
  O --> S
```

Four properties of this loop are non-negotiable and shape §7–§9:

1. **Failing the autonomy gate never results in action.** Escalation routes to a **human decision node**; approve, reject, defer and no-action are all first-class outcomes, and the **rejection itself is a training signal** — reason-coded into the label store, which is how the system learns the agronomist's thresholds rather than only their positive labels.
2. **Climate and irrigation are advisory-only.** The Farm Brain's **default and Phase-1/Phase-2 behaviour is read-and-propose**: it issues setpoint recommendations and a human enacts them. **Bounded write access is a Phase-3 option**, as §1.4, §7.4.1, §7.8, §8.6 and §10.8 specify. Where the client grants it and the §10.8 cyber gate is passed, §7.4.1 permits L2 nudges inside the grower's deadband and L1 outside it, under the §7.8 guardrails: per-variable deviation and rate limits, a TTL and heartbeat on every written setpoint, hard envelopes configured in the climate computer *below* the AI and not writable by us, and watchdog reversion to the grower's own programme. **Fertigation EC/pH and CO₂ dosing remain advisory-only permanently** unless the client directs otherwise in writing, under separately negotiated indemnity. Phase-1 and Phase-2 value does not depend on any write access, and §7.4.4's actuator matrix is the test of whether the house can accept one at all. Most growers, and most climate-computer platforms, will not grant setpoint write access, and taking it would raise warranty and crop-liability questions we are not willing to carry. If the client later wants closed-loop control, it is a separate, separately-indemnified scope.
3. **Outcomes close the loop, not predictions.** In Phases 1–2 the scored outcomes are disease calls against lab confirmations (on samples a staff member takes), growth and yield forecasts against what the next pass and the pack-house actually show, and every agronomist approval or rejection against what the model proposed. From Phase 3 the physical actions join the same loop: harvest calls against pack-house grade data linked by crate lot ID to `slot_id` (§2.8), and de-leaf actions against measured scar stub. Without that the system becomes a confident oracle with no error bar.
4. **Learning is versioned and reversible.** Model and rule versions pinned per block, rolled out progressively, attributable. An agronomist can ask "why did it cut that leaf on 14 March" and get the inputs, the rule version, the confidence and the approver.

**Virus-driven plant removal is never autonomous, in any phase.** An RGB-only virus call is a flag for sampling, handled under §2.11's two-track policy.

### 2.18 Degraded-mode operations

The first question a CFO asks is what happens when the robot is down in peak harvest. The honest answer is that **the savings the farm can bank are only the portion it is willing to be exposed on**, so this is part of the operating concept, not a support footnote.

| Scenario | Plan |
|---|---|
| Robot down < 24 h, any phase | Crew absorbs; no action. Maximum acceptable outage: **Phase 1 ≤ 72 h and Phase 2 ≤ 72 h** — in both, nothing physical is delegated to the machine, so an outage costs record continuity and forecast quality, not crop work — and **Phase 3 ≤ 24 h in peak harvest**, where real task hours are being carried |
| Robot down > acceptable outage, Phase 1–2 | No task class to revert: the crew was already doing all hands-on work. What is lost is the per-plant time series (a gap is logged and marked in the record rather than interpolated), the discovery-delay guarantee in §2.11 for the outage window, and — in Phase 2 — the oversight ratio, so the agronomist returns to walking the flagged bays until the robot is back |
| Robot down > acceptable outage, Phase 3 | Farm reverts to manual for the affected task class. The farm **retains a standby arrangement** — our assumption is 30–40% of the released hours available as contract or redeployable labour within 24 h, held for the first two seasons |
| Stuck / bogged robot (wheeled-specific) | Self-recovery is attempted once under traction control, then the robot holds and calls out rather than digging in (§2.12). Recovery is a manual pull/lift with the mast lowered and the arm retracted; recurring bog points are written back to the farm map as no-drive lines or listed for light levelling of that stretch of path |
| Repeated failure of one subsystem | Field-replaceable module swap from an on-site spares kit (camera cluster, end-effector from Phase 3, **wheel/hub-motor-and-controller module**, stabiliser leg, battery) — target MTTR ≤ 4 h for a listed module. A hub motor and its controller are one line-replaceable unit, which is a direct benefit of the in-wheel drive choice |
| Platform-level failure | Swap-unit policy: from Phase 3 we hold one swap platform per 3 deployed units in-country, target on-site within 72 h. **Note the structural consequence of single-robot operation:** a farm running one machine has no on-site redundancy, so a platform-level failure is a full outage of the automated task classes until the swap arrives. That exposure is the honest price of the single-robot design, it is why the standby-labour arrangement above is contractual rather than advisory, and reducing it is one of the three things a second robot buys (§2.8) |
| Consequence for the business case | **§11's value case counts only hours net of the retained standby labour**, and the savings claim is capped at the exposure the client is willing to accept, stated explicitly in the contract |

Commercial figures will be provided separately on request.

### 2.19 Data, model and exit terms as an operating-concept matter

This section asks the client's agronomists to pour years of tacit knowledge into a label store. It would be dishonest to leave ownership unstated:

- **The client owns their data and their labels.** All raw imagery, sensor data, per-plant history and agronomist labels for the client's farm are the client's property, exportable at any time in open formats (per-plant records as Parquet/CSV, imagery as original frames with metadata).
- **The farm-specific trained model** — weights fine-tuned on the client's labels and crop — is licensed to the client in perpetuity for their own farms, and runs on-premise at the edge without any dependency on our cloud. Our generic, cross-customer base models and the platform code remain ours.
- **Cross-customer learning is opt-in and anonymised**, with the client's crop-protection and commercial sensitivities respected; it is never a condition of service.
- **On contract end:** the client keeps the per-plant history, the exported labels, the pinned model artefacts and a documented local inference and dashboard stack that runs without us; what stops is new model development, ongoing platform support and OTA updates. Full commercial terms in §11.

### 2.20 What has to be true for any of this to work

A compact statement of the preconditions, so the client can judge fit before engineering spend:

1. The surveyed site parameters in §2.2 fall inside the envelope in §2.3 — in particular path width, surface type and bearing capacity, slope, and overhead clearance.
2. The minimal site-preparation items are accepted and in place before Phase 1 imaging starts: **a dock power point at the head-house, row-end markers/tags, hose-crossing protectors at fixed crossings, and light levelling or compaction of the main path only where the survey finds it very soft.** No floor rebuild and no structural work.
3. The client accepts that imaging cadence scales with area for a single robot (§2.8), and either sizes expectations to the table there or chooses to add a machine for cadence.
4. The crop is trained to a consistent system, and **lowering events are logged** (§2.6). Without the lean model being fed, no per-plant time series survives mid-season.
5. A named agronomist commits 3–5 h/week to labelling and to the exception queue for the first two seasons.
6. The client accepts the shape of the value curve: **Phase 1 removes zero labour hours** and is bought for the per-plant record, the availability measurement and the model foundation; **Phase 2 removes no hands-on crop hours either** — what it releases is scouting, recording and decision time, and what it delivers is accuracy, forecasts, approve-to-act advice and the 100+ acre oversight ratio; **hands-on crop hours and the +2–6% yield effect only begin in Phase 3**, when the arms and tools arrive and each task passes its gate.
7. Unattended night operation is permitted subject to §2.12, with a named on-call human.
8. Baseline timesheets and yield data are shared in Phase 0 so §2.4's estimates can be replaced with facts before any savings number enters a contract.



## 3. Robot platform: mobility, chassis, lift, power & docking

This section specifies the mechanical and electrical platform that carries the sensing payload (Section 5) from Phase 1 and the manipulation subsystem (Section 4) from Phase 3. Design driver: a polyhouse is a fixed, surveyed, repeatable environment with very poor traction surfaces, 85–95% RH and a crop that is both the workpiece and the obstacle field. The platform is therefore a **tyre-based, four-wheel-drive skid-steer vehicle that drives on the farm's own floor — whatever that floor is — with no track, rail or guideway of any kind**, and a **single robot is specified to serve a whole farm on its own**.

That is a deliberate and binding decision, taken with the client, and it changes the engineering problem. A guided platform buys positioning repeatability cheaply and pays for it in infrastructure; a wheeled platform buys zero infrastructure and must then earn its repeatability from sensing, and must earn its stability from geometry and stabiliser legs rather than from being captured by something. Everything below is written to that trade.

Every number below that is not a published datasheet figure is an **engineering estimate to be closed in the site survey and on the Phase 1 prototype**. We have flagged the estimates rather than smoothing them, because the three variables that decide this project — **the floor condition and softness across the blocks, the achievable localisation accuracy on the client's own crop, and the productive hours per robot per day** — are all estimates today.

### 3.1 Design envelope and assumptions

| Parameter | Assumed value (to be confirmed in site survey) | Notes |
|---|---|---|
| Crop | High-wire tomato, coloured capsicum, cucumber on cocopeat slabs, drip fertigation | Rose/gerbera as Phase 3 (Section 10) |
| Row length | 40–100 m | Drives the row-head turning share of the duty cycle (3.6, 3.9) |
| Row pitch | 1.6 m typical (1.5–1.8 m) | 6,250 running metres of row per hectare at 1.6 m — now a **distance to be driven**, not a quantity of infrastructure to be installed |
| Plant index pitch along row | 0.25–0.33 m per stem (twin-row, 2.2–2.8 stems/m²) | Sets the localisation error budget (3.5) |
| Clear path width, narrowest point | 0.75–0.90 m clear between mature crop | Body width derived in 3.4, not assumed |
| Substrate gutter underside | 0.50–0.90 m above path | Sets the lower working limit and the lateral collision envelope |
| Crop wire | 3.5–4.2 m | Sets the mast upper hard limit |
| **In-row floor, by surface type** | Loose sand, graded soil, gravel/murram, tarpaulin / plastic mulch film / woven ground cover, bare concrete, loose cocopeat dust and spill, standing water in patches | **The single most important survey item.** Each is handled explicitly in 3.3; each block gets a surface tag in the farm map |
| In-row obstructions on the floor | Drip laterals (16–20 mm), lay-flat and garden hose (25–40 mm), film folds and overlaps, drain channels, slab edges, pegs | Sets ground clearance, approach/breakover angles and hose-crossing protectors (3.4) |
| Floor slope | 0–4% designed, up to 8–10% at ramps and block thresholds | Sets gradeability, brake sizing and the tilt interlock (3.7) |
| Floor flatness / softness | Unknown; expect ±30–60 mm over 3 m on soil and sand, with soft spots at drip leaks and shade edges | Decides the light levelling/compaction line in 3.10 and the suspension travel in 3.4 |
| Main/head-house path | Concrete or compacted soil, 2.0–3.5 m wide | The only place pivot turns are permitted (3.3) |
| Ambient | 12–50 °C (Indian polyhouse midday under film commonly 42–50 °C at canopy top), 60–95% RH, condensation, overhead drip, sulphur vapourisation, fogged pesticides | Sets IP, chemical compatibility and thermal design (3.6, 3.7) |
| Crop yield | **Use the client's own yield curve.** Benchmark columns in 3.9: client-current vs Dutch glasshouse | Harvest robot-hours scale linearly with yield; the Dutch figure is a benchmark upside, not a design input |

**Assumption stated plainly:** we assume the farm floor is *driveable* — i.e. that a wide, low-pressure, low-ground-pressure vehicle of 230–370 kg can traverse it without sinking, and that where it cannot, a modest levelling or compaction of the **main path only** fixes it. The survey must test this with a hand penetrometer and a loaded-trolley push test on the worst block, and we would rather find a 20 m soft stretch in the survey than in the pilot.

### 3.2 Mobility architecture: options trade-off

| Option | Positioning repeatability | Site modification | Traction / slope | Stability under arm load | Principal risk |
|---|---|---|---|---|---|
| **A. Pipe-rail trolley (guided)** | Lateral ±10–20 mm as-installed; along-row ±50 mm | **Rail in every row** | Excellent | Good, with positive rail capture | **Rejected.** See below |
| **B. Rubber-tracked (crawler) base** | ±40–80 mm pose, ±1.5° heading | None | Best flotation on loose sand; lowest ground pressure | Good (long footprint) | **Rejected:** a track scrubs sideways through its whole contact length in any turn — it is the most reliable way to tear tarpaulin and mulch film and to churn sand into ruts; also high rolling resistance and squeal on concrete, track de-railment on cocopeat and slab edges, and more drivetrain wear per hour than wheels |
| **C. 4WD skid-steer on wide low-pressure tyres, 4 BLDC hub motors (recommended)** | ±30–50 mm pose, ±0.5–1.0° heading with the sensing of 3.5; ±25 mm lateral in-row by row-following | **None beyond 3.10's minimal list** | Good on all surfaces of 3.3 with slip control; 8–10% gradeable | Adequate mast-down; **requires stabiliser legs for high work** (3.3) | Pivot scrub on film and in sand; localisation without a datum; tip-over with a 4 m mast on soft ground — each addressed explicitly below |
| **D. 4-wheel independent steer (4WS) on the same wheel modules** | Same or slightly better | None | Same | Same | **Deferred, not rejected.** Removes pivot scrub entirely and allows crab-walk lateral alignment, at the cost of four steering actuators, four more encoders, four more failure modes and a wider body at the wheel arches. Offered as a Phase 3 variant on the same chassis once the measured film damage and turn-time data from the pilot say whether it is worth it |
| **E. Overhead gantry / cable robot** | ±2 mm | Structural | n/a | Excellent | Rejected: load path through a 30–50 kg/m² polyhouse structure is not viable |

**Why rails are rejected.** Pipe rail on heating pipe is the standard mobility layer in Dutch glasshouses and it is genuinely excellent: it gives repeatable positioning, keeps all wheel load off the growing zone, and the grower already owns it. Indian NVPH and polyhouses have **neither heating pipes nor pipe rail, and there is no Indian pipe-rail standard**, so for this client rail would be entirely new infrastructure: two rails, supports and clamps along every running metre of every row, levelled to a tight tolerance, plus a lead-in or transfer arrangement at every row mouth. Installing that in a working client polyhouse is **not feasible and not economical**, and it makes the robot's value conditional on a farm-infrastructure project that must be justified on its own. The client's decision is therefore that the robot adapts to the farm, not the farm to the robot. Rails, rail retrofits, rail trolleys, transfer carriages and any hybrid rail-plus-path scheme are **out of scope for every phase of this proposal**, and no number, risk or site-prep line below depends on them.

**Recommendation: Option C.** Drivetrain, defined once: **four driven wheels, one industrial outer-rotor in-wheel ("hub") BLDC motor per wheel, skid-steer differential control.** The hub-motor layout is chosen because it deletes the entire mechanical transmission — no gearboxes, no chains, no differentials, no exposed couplings to seal against cocopeat dust and hypochlorite — and puts four independent torque sources under software control, which is what makes per-wheel slip control (3.3) possible at all.

| Drive parameter | Specification | Notes / consequence |
|---|---|---|
| Motors | 4 × outer-rotor in-wheel BLDC, 48 V class, 500–750 W continuous each, sealed **IP65+** at the shaft and cable gland, hall sensors **plus** incremental encoder | The "hoverboard/segway-style" architecture, in an industrial grade: sealed bearings, stainless shaft, potted stator, 90 °C winding class |
| Controllers | 4 × field-oriented-control (FOC) drives on **CAN**, torque-mode primary with velocity outer loop, per-wheel current and temperature telemetry | Torque mode is what slip control needs; velocity-only drives cannot do it |
| Continuous wheel torque | ≥ 55 N·m per wheel at the rim (direct drive, no reduction) | Sized in 3.3 from the worst-case sand-plus-grade start |
| Braking | Regenerative/electromagnetic service braking on all four; **spring-applied, electrically-released parking/holding brake on all four** | Direct drive means the holding brake sees full wheel torque — a real and expensive consequence, sized in 3.7 |
| Suspension | Trailing-arm, ±40 mm travel per wheel, progressive-rate elastomer, **hydraulically/mechanically locked out when the stabiliser legs deploy** | Without load equalisation a rigid 4-wheel base loses a wheel's traction on any 30 mm undulation; with it, a rigid platform for the mast is still available when working |
| Tyres (baseline) | 13 × 5.00-6 all-terrain / turf tread, ~125 mm section, **low-pressure pneumatic at 0.35–0.55 bar**, non-marking compound, rounded shoulder, no aggressive lug edges | Pressure is the ground-pressure control knob (3.3) |
| Tyres (options) | 10 × 4.00-4 for the narrowest houses; 15 × 6.00-6 for deep loose sand; **foam-filled / airless** version of either for puncture immunity | Foam fill costs flotation (higher effective stiffness) and adds ~2 kg/wheel — a declared trade |
| Speeds | Transit on main path **0.8–1.0 m/s**; in-row imaging **0.2–0.4 m/s**; manoeuvring and hose crossing ≤0.3 m/s; creep 0.1 m/s | In-row cap is a safety parameter too (3.7) |
| Gradeability | **≥8–10%** laden, 12% unladen short ramps | Brake and traction checks in 3.3 and 3.7 |

```mermaid
flowchart LR
  A[Dock at head-house] -->|path mode 0.8-1.0 m/s| B[Main path / head-house, pivot turns allowed]
  B -->|row lease granted + occupancy clear| C[Row head: AprilTag/QR post fix, surface tag read]
  C -->|align within +/-25 mm, enter straight| D[In-row: LiDAR/stereo row-following, 0.2-0.4 m/s]
  D -->|plant-ID tag fix every 5-10 m| D
  D -->|stop, legs down, level, mast up, work, mast down, legs up| D
  D -->|row-end marker| E[Reverse out, or exit to turning zone]
  E -->|pivot or multi-point turn, surface-aware| B
  B -->|usable SoC < 10 percent or job done| A
```

**Row entry and exit, the part that replaces row-mouth hardware.** There is no funnel, no ramp and no datum to seat into. The robot approaches a surveyed row-head pose, takes an absolute fix from the row-head marker (3.5), aligns heading to the row centreline, and then **drives in straight** under row-following control; lateral error is corrected continuously by the controller rather than once by a mechanical guide. Exit is either a reverse-out along the recorded in-row path (the default on film and in narrow rows, because it needs no turning space at the far end) or a forward exit where the far end opens onto a path. Entry is refused and `ROW_ENTRY_FAILED` raised to the Farm Brain (Section 7) if the marker fix is unavailable or the heading residual exceeds 3° after two attempts — an event, not a guess.

### 3.3 Ground interaction: surfaces, tyres, slip, turning and stability

This subsection is the engineering core of the wheeled platform. Four things have to be shown: that the vehicle moves on every surface, that it does not damage the surface, that it knows when it is slipping, and that it does not fall over with a 4 m mast up.

#### Surface-by-surface behaviour

Figures are engineering estimates for a 230–370 kg vehicle on 125 mm low-pressure tyres, to be measured on the prototype. µ is the usable traction coefficient; f is the rolling-resistance coefficient.

| Surface | f (est.) | µ (est.) | Tyre pressure | Speed cap | Turning rule | Principal risk and mitigation |
|---|---|---|---|---|---|---|
| **Loose dry sand** | 0.10–0.16 | 0.45–0.60 | **0.35 bar** (sand mode) | 0.6 m/s transit, 0.3 m/s in-row | **No pivot turns.** Rut and dig-in risk | Sinkage and ploughing. Flotation from wide tyre + low pressure; torque-limited starts; sinkage detected from wheel torque vs. ground speed and from pitch; on detection the robot **backs out along its recorded path** and flags the segment |
| **Graded / cultivated soil** | 0.08–0.12 | 0.50–0.65 | 0.45 bar | 0.8 m/s | Large-radius only in-row; pivot at heads | Soft spots after irrigation; compaction of a zone we do not want compacted — which is why in-row driving stays on the path, never on the substrate strip |
| **Gravel / murram** | 0.04–0.07 | 0.55–0.70 | 0.50 bar | 0.9 m/s | Pivot acceptable (surface already loose, no film) | Stone throw into the drivetrain; stone trapped in tread; shoulder-rounded tread and a wheel-arch guard, plus a tread inspection in the daily service |
| **Tarpaulin / plastic mulch film / woven ground cover** | 0.03–0.05 | 0.35–0.50 (0.2–0.3 wet) | 0.45 bar | 0.6 m/s, 0.3 m/s where film is loose | **Pivot turns prohibited.** Slow large-radius (≥1.5 m) or multi-point manoeuvres only | **Tearing and bunching.** Non-marking, rounded-shoulder tread with no sharp lug edges; torque rate-limited (no step torque); film tagged in the farm map so the planner never schedules a pivot there; loose film detected as a bunching event by the front-down camera and reported, not driven over again |
| **Bare concrete** | 0.015–0.02 | 0.60–0.80 | 0.55 bar | 1.0 m/s | Pivot turns allowed — this is the designated turning zone | Tyre scrub marks: non-marking compound is specified for exactly this |
| **Cocopeat dust / spill** | 0.05–0.09 | 0.30–0.45 | 0.45 bar | 0.5 m/s | No pivot (it glazes and packs) | Low-µ film over a hard surface; slip control; the spill itself is reported to housekeeping as a maintenance event |
| **Wet patches / standing water** | 0.04–0.08 | 0.20–0.35 | as per base surface | 0.3 m/s | No turns in the patch | Longest stopping distance (3.7 is sized on µ = 0.2), hidden depth, and the only case where we will refuse a segment: standing water deeper than **40 mm** is treated as an obstacle and the row is flagged, not entered |

Worst-case traction demand, stated once: a standing start up a 10% grade on sand, f = 0.16, laden at 370 kg. Resistance = 370 × 9.81 × (0.10 + 0.16) = **944 N**; at 0.165 m wheel radius that is **156 N·m total**, i.e. **39 N·m per wheel**, against the ≥55 N·m per wheel specified in 3.2 (1.4× margin), and against an available friction limit of 370 × 9.81 × 0.45 = 1,633 N (1.7× margin on µ). Both margins are thin by vehicle standards and are the reason sand mode exists: lower pressure, torque-ramped starts, no standing starts on grade where the planner can avoid them.

#### Traction and slip control

Four independently-torqued wheels and no mechanical differential make this a software function, and we specify it as one:

- **Slip estimation:** per-wheel speed from the hub encoders, compared pairwise (left/right, front/rear) and against an independent ground-speed estimate from LiDAR scan matching and the IMU (3.5). Slip ratio is held below **0.15** by torque back-off on the offending wheel; sustained slip above 0.25 on any wheel for 1 s raises `TRACTION_LOSS`.
- **Torque vectoring, not torque averaging:** on a diagonal loss of contact (one wheel in a drip channel, one on a film fold) the controller shifts torque to the loaded diagonal rather than spinning the unloaded wheel, which is what the suspension travel of 3.2 exists to make possible.
- **Rate limiting:** torque slew is capped so that no wheel can apply a step torque to film or sand. This costs acceleration and is accepted.
- **Dig-in and bog detection:** commanded torque high, ground speed low, pitch rising, current rising → stop, reverse out along the recorded path at 0.1 m/s, flag the segment in the farm map with a soft-ground tag, re-plan. If reverse-out fails, the robot stops, applies brakes and raises a rescue event (3.8) rather than digging itself in deeper.
- **Odometry trust:** wheel odometry is **demoted, not used, whenever slip is detected** — localisation then leans on LiDAR and visual-inertial odometry (3.5). This is the single most important coupling between mobility and navigation on a wheeled base, and it is why slip detection is a localisation requirement and not just a traction nicety.

#### Turning strategy — the part that protects the film

Skid steer turns by scrubbing. A pivot (zero-radius) turn drags every tyre sideways through its own contact patch, which on tarpaulin or mulch film can tear or bunch it and in sand digs four holes. The platform therefore has a **surface-aware turning policy**, driven by the surface tag carried in the farm map:

| Manoeuvre | Where permitted | Geometry | Notes |
|---|---|---|---|
| Pivot (zero radius) | Concrete and gravel turning zones only: head-house, row-head aprons, dock apron | Swept circle radius **0.70 m** (half the 1.20 × 0.665 m body diagonal) → needs **1.5 m clear**; the 2.0–3.5 m main path provides it | The only place a pivot is ever commanded |
| Large-radius arc | Soil, cocopeat, film with ≥1.5 m radius available | ≥1.5 m radius; inner-wheel speed ≥35% of outer | Scrub falls off sharply with radius; this is the default on film |
| Multi-point (K) manoeuvre | Film and sand where a radius is not available | 3–5 straight segments with **stopped, straight-wheel direction changes** | Zero sideways scrub at the cost of 15–25 s; this is what replaces the pivot in a tight film row head |
| Reverse-out | Any row whose far end has no turning space | Retrace the recorded in-row path | Default in-row exit; requires rear safety scanning (SF-02) and is why the rear scanner is not optional |
| Crab/lateral | Not available on the baseline | — | Would need the 4WS variant (Option D) |

**Consequence for the duty cycle:** turning time is a real, small, measurable cost — estimated at **30–70 s per row head (45 s nominal)**, made up of row exit, approach to the turning zone, the turn itself, and re-alignment on the next row-head marker. It is carried at 45 s in 3.6 and 3.9 and is a pilot measurement.

#### Ground pressure and crop-floor protection

Ground pressure on a pneumatic tyre is approximately the inflation pressure plus a carcass term, so **pressure is the design variable**:

| Configuration | Gross mass | Load per wheel | Tyre | Pressure | Contact patch (est.) | **Ground pressure** |
|---|---|---|---|---|---|---|
| Single-arm work build (Phase 3) | 230 kg | 564 N | 13 × 5.00-6 | 0.45 bar | ~125 × 100 mm | **~45 kPa** |
| Single-arm, sand mode | 230 kg | 564 N | 13 × 5.00-6 | 0.35 bar | ~125 × 130 mm | **~35 kPa** |
| Two-arm work build (Phase 3 option) | 370 kg | 908 N | 13 × 5.00-6 | 0.55 bar | ~125 × 135 mm | **~58 kPa** |
| Two-arm, sand option | 370 kg | 908 N | 15 × 6.00-6 | 0.40 bar | ~152 × 150 mm | **~40 kPa** |

Against the target of **≲50 kPa**: the scouting configuration meets it comfortably — and the **Phase 1 no-arm build at ~200 kg gross is lighter again, an estimated ~40 kPa at 0.45 bar and ~32 kPa in sand mode**, so the phase in which the robot drives every row of the farm every day is also the phase in which it presses on the floor least — and the two-arm work configuration **meets it only on the wider sand tyre** — stated rather than smoothed. For reference, a loaded manual picking trolley with a 50 mm wheel runs at several hundred kPa and a worker's heel at 200–400 kPa, so the robot is, measurably, the gentlest thing that moves on that floor. Even so: **the platform is not permitted on substrate-area floors.** Drip lines, drippers, drain channels and root mat occupy that strip; the robot drives the path between rows and nothing else, and a block whose slabs sit on the ground with no walkable path is **not a deployable block** and must be identified in the survey.

#### Stability with a mast on a wheeled base

On a free-ranging wheeled base this is solved by geometry plus legs plus interlocks, and by nothing else.

**Static check, mast down, on the wheels.** Gross 370 kg (two-arm build), track **540 mm** centre-to-centre, CoG height **0.42 m** with batteries on the floor pan and the mast retracted. Restoring moment = 370 × 9.81 × 0.270 = **980 N·m**. Worst lateral overturning with the mast at 1.5 m and the arm at 1.3 m lateral reach with 5 kg at the tool (6.5 kg·m) plus 33.5 kg arm mass at 0.5 m effective (16.8 kg·m) = 228 N·m, plus 52 N·m dynamic reserve at 1.5 m/s² deceleration, plus 95 N·m from a 4% installed slope = **375 N·m** → **margin 2.6×**. On a wheeled base that margin is not the whole story: tyre lateral compliance and one-sided sinkage into soft ground both shift the effective pivot inboard and tilt the chassis under load, and a tyre at 0.35 bar will deflect several millimetres per 100 N of lateral load. We therefore do **not** claim that mast-up work on tyres is safe, and we do not do it.

**Rules, which are interlocks and not guidance (3.7):**

1. **Driving is permitted only with the mast below 1.5 m and the arm stowed** (SF-10). Above that the drive is inhibited except a 0.1 m/s creep used for fine station alignment, itself limited to level, tagged-firm surfaces.
2. **Any work above 1.5 m mast height requires the four stabiliser legs deployed, the chassis levelled, and the tyres unloaded.**
3. **Tip-over is assessed per station**, from worst-case arm extension, the surveyed slope of that row, and the ground-firmness tag — not once for the vehicle.

**Stabiliser-leg deployment sequence**, specified step by step because this is now a routine operation performed hundreds of times a day:

| Step | Action | Proof / abort condition |
|---|---|---|
| 1 | Robot stops at the station; brakes applied; drive torque zeroed | Zero-speed proof from two encoder channels |
| 2 | Safety scanners confirm the leg footprints are clear of people and objects; audible and light warning | Any intrusion → sequence aborts |
| 3 | Suspension lock-out engages | Lock proof switch per corner |
| 4 | Four electric screw-jack legs extend at 15 mm/s to ground contact | Contact detected by per-leg load cell (≥200 N) |
| 5 | Legs continue until the **tyres carry ≤15% of gross mass** and the chassis is levelled to **≤0.5° pitch and roll** against the IMU | Per-leg load cells + IMU; levelling failure (a leg reaching full stroke, or a load-cell reading below 400 N indicating soft ground under that corner) → **retract, move 0.3 m, re-attempt once, then flag the station** |
| 6 | Mast permissive granted; mast raises | Permissive is a hard-wired condition of the leg-position and load-cell proofs (SF-12) |
| 7 | Work proceeds; leg load cells and IMU monitored continuously | Load shift >25% on any leg, or tilt deviation >0.5°, → arm stop and mast retract |
| 8 | Mast lowers below 1.5 m; legs retract; suspension lock releases; drive permissive restored | Leg-stowed proof is a condition of the drive permissive |

Deployment and retraction cost **12–18 s each way**, i.e. **~30 s per high-work station**, which is counted in the cycle times in 3.9 and is the main standing cost of high work on a wheeled base.

**Stability on the legs.** Leg footprint span **1.25 m lateral × 1.35 m longitudinal**, feet with 120 mm Ø swivel pads (ground pressure ~80 kPa per foot at 1 kN, acceptable for a stationary point, with 200 mm bog pads available for sand). Restoring moment = 370 × 9.81 × 0.625 = **2,269 N·m** against a worst-case overturning moment at full tall-mast extension (arm shoulder 2.95 m, 1.3 m lateral reach, 5 kg tool, plus a 4% slope and a 150 N accidental side push at the mast head) of **690 N·m** → **margin 3.3×**, and the near-side legs stay in compression throughout. Soft ground is handled by the step-5 load-cell test, which is the only honest way to know whether the ground under this particular leg, today, will hold.

### 3.4 Chassis, mass budget, lift and collision envelope

**Body width, derived not asserted.** Nominal clear path 800 mm − 2 × 60 mm crop-encroachment allowance (mature high-wire tomato and cucumber put leaves, trusses and dangling strings 50–150 mm into the path on each side) − 2 × 25 mm row-following tracking allowance (3.5) = **630 mm**. Specify **overall width over the tyres 665 mm** (wheel track 540 mm + 125 mm tyre section), within the 0.65–0.75 m envelope, with chamfered low-friction HDPE side guards, no snagging edges, no protruding fasteners, and all sensors inside the body envelope. Length **1,200 mm**. At the surveyed 750 mm narrowest point the in-row speed drops to 0.2 m/s and leaf brushing against the smooth guards is accepted; below 700 mm clear the row is flagged as non-deployable for this body and the 10-inch narrow-tyre variant (615 mm over tyres) is offered.

**Stowed height, as a stack-up:**

| Element | Height |
|---|---|
| Ground to chassis deck top (100 mm clearance + floor pan, hub-motor mounts, suspension arms, battery tray) | 275 mm |
| Retracted two-stage mast column, 1.75 m stroke (stroke/2 + 400 mm stage overlap + nut/motor/brake stack) | 1,150 mm |
| Mast cap, cable-track upper loop, beacon | 100 mm |
| **Stowed overall (arm folded downward alongside the mast, not above it)** | **1,525 mm; specify 1.58 m max** |
| Tall-mast variant (2.6 m stroke) | **1.95 m** — must be surveyed against doorways |

Checked against: doorways and sills 2.0–2.5 m clear (OK, tight for the tall variant), screen and vent motors 2.5–4.5 m, CO₂ ducting, crop wire hooks 3.5–4.2 m. **Mast-retracted and arm-stowed are a hard interlock on any transit motion** (SF-10, 3.7).

**Mass budget.** Two configurations. On a wheeled base mass is a first-class design variable: it sets ground pressure, tyre size, traction demand, brake torque and tip-over margin all at once.

| Subsystem | Single-arm work build, Phase 3 (1 arm) | Two-arm work build, Phase 3 option (2 arms) |
|---|---|---|
| Frame, floor pan, guards, wheel arches | 34 kg | 38 kg |
| 4 × hub-motor wheel module (motor, rim, tyre) + suspension arms | 26 (10–13 in) | 34 (13–15 in) |
| Battery pack (incl. enclosure, BMS, contactor, fuse) | 38 (85 Ah / 4.1 kWh) | 60 (150 Ah / 7.2 kWh) |
| Mast assembly (column, screw, motor, brake, carriage, cable track) | 32 | 40 |
| Arm A on the mast + mount plate + tool changer | 22 (xArm6 class) | 45 (UR10e class) |
| Arm B on fixed low mount + tool changer | — | 20 |
| Arm control boxes | 9 | 22 |
| Compute/electronics enclosure, DC-DC, FOC drives, thermal unit | 22 | 26 |
| Sensors, lights, wiring | 14 | 16 |
| Crate bay + load cells + eject | — | 10 (one crate) |
| **Stabiliser legs, 4 off, electric, with load cells** | 15 | 20 |
| Vacuum/blower, disinfection tank (8 L), dosing pump | 7 | 15 |
| **Kerb** | **219 kg** | **346 kg** |
| Payload (crate + tools + tank contents) | 11 | 24 |
| **Gross design load** | **230 kg** | **370 kg** |

**Declared deviation, because it matters.** The target envelope is 180–250 kg with arms. The **single-arm work configuration meets it at 230 kg**. The **two-arm work configuration does not: it lands at 370 kg**, because two collaborative arms plus their control boxes are 87 kg on their own and no amount of chassis optimisation recovers that. We state it rather than quietly re-defining the envelope, and we carry the consequences honestly: the wider sand tyre to hold ground pressure near 50 kPa (3.3), more brake torque (3.7), a lower tip-over margin on tyres (hence stabilisers for all high work), and a higher drive energy share (3.6). **This is a direct argument for the single-mast-arm baseline**: the second arm roughly doubles the mobility penalty for a modest gain in task coverage, and we recommend it only once the measured single-arm task cycle times from early Phase 3 justify it.

**The Phase 1 build carries no arm at all**, and that is worth stating in mass terms because it is the configuration the client actually receives first. Phase 1 is contact-free: camera mast, RGB-D, thermal, multispectral, LiDAR and the mast micro-climate head, and nothing that touches a plant. Deleting Arm A, its control box and the tool changer from the single-arm column takes kerb mass from 219 kg to **~188 kg**, and with only tank contents and no crate or tool set on board the gross design load is **~195–200 kg** — comfortably inside the 180–250 kg envelope, with the ground pressure, brake torque and tip-over margins of 3.3 and 3.7 all improved rather than strained. The arms are developed and bench-tested off-crop during Phase 2 on this same chassis geometry, which is why the mast, carriage, stabiliser legs and mount plate are specified to the two-arm load case from the start even though no arm is fitted in Phase 1: we are not asking the client to buy a second platform in Phase 3.

Frame: 40 × 40 mm 6063-T6 extrusion space frame on a 6 mm SS316L floor pan, with the battery tray at the lowest practicable point (CoG is now a mobility parameter, not a formality); all steel SS316L or hot-dip galvanised; **no mild steel and no anodised aluminium in the chemical wetted zone** (3.7); conformal coating on all PCBs; sealed M12/Deutsch connectors; downward cable glands with drip loops; wheel-arch liners and a sealed underbody pan so cocopeat and sand cannot collect on the drive or in the leg screws.

**Lift — mast specified from the mass budget.** We move **one arm only onto the mast; the second arm, where fitted, sits on a fixed low mount** at 0.55 m shoulder height, which halves the moving mass, lowers the CoG — now doubly important on tyres — and gives the low-work arm (stem diameter, root collar, substrate probes, crate handling) a stiffer base than a mast ever will.

Moving mass on the carriage, worst case: arm 33.5 kg (UR10e class) + mount plate and carriage adapter 8 kg + tool changer master and one spare tool 3.5 kg + eye-in-hand camera/light cluster and wiring 2.5 kg + moving cable-track portion 4 kg + payload at the tool 5 kg = **56.5 kg = 554 N static**.

| Mast parameter | Specification |
|---|---|
| Design thrust | 1.5 × static (831 N) + acceleration (0.33 m/s² over a 0.3 s ramp to 0.1 m/s = 19 N) + guide friction/side-load 8% → **1,200 N continuous, 1,500 N peak** |
| Stroke / shoulder travel | 1.75 m; shoulder 0.40 → 2.15 m (deck at 275 mm) |
| Ball screw | 25 mm Ø, 10 mm lead, ground C7, η ≈ 0.90, with a safety nut |
| Screw torque | 1,200 × 0.010 / (2π × 0.90) = **2.12 N·m continuous**, 2.65 N·m at peak |
| Motor | 48 V BLDC, direct drive, **2.5 N·m continuous / 7.5 N·m peak, 750 W**, absolute encoder; 900 rpm for 0.15 m/s |
| Brake | Spring-applied, electrically released, **5 N·m** holding (2.4× the peak screw torque; the 10 mm lead is backdrivable, so the brake is a safety function, SF-04) |
| Carriage | 4-roller recirculating carriage on two 25 mm hardened guide rails at 260 mm spacing, 400 mm top-stage overlap — this, not the screw, is the stiffness driver |
| Static deflection | **≤8 mm** at full extension with 5 kg at 700 mm reach, worst arm pose, **measured with the stabiliser legs deployed and the suspension locked** — the compliance of an unlocked tyre/suspension base would otherwise dominate and make the figure meaningless |
| **First natural frequency** | **≥9 Hz loaded and fully extended on deployed legs; ≥12 Hz retracted.** On tyres with the suspension unlocked the loaded mast-head mode drops to an estimated **4–6 Hz**, which is precisely why high work happens on legs |
| Settling | to ±2 mm within **0.8 s** after a 1.5 m/s² tool deceleration, on legs |

Dynamics are mitigated honestly, not wished away: jerk-limited trajectories (≤4 m/s³ at the TCP), a **settle-and-shoot** policy in which every image and every stem-diameter measurement is gated by a mast-head accelerometer quiet window (<0.05 m/s² for 100 ms), and an accepted **0.6–1.2 s penalty per imaging station** (longer, 1.0–1.8 s, for low-mast imaging taken on tyres without legs), which is counted in the cycle times in 3.9.

**Working envelope, derived per crop and task.** The arm tasks in this table are **Phase 3 capabilities** and each goes live only after it passes its own safety and plant-damage gate; what the table fixes now is the geometry the platform must reach, so that the Phase 1 machine is not re-designed when the arms arrive. In Phases 1 and 2 the same envelope is used for **contact-free sensing only** — camera, thermal, multispectral and LiDAR stations at the heights listed, with no tool entering the crop (a 2.15 m shoulder plus a UR10e's 1,300 mm *radius* yields roughly 0.9 m of usable vertical above the shoulder once the wrist must point the tool at a workable 30–60° approach, plus ~0.2 m of tool):

| Task / crop | Required height band | Standard mast (0.25–3.25 m) | Tall-mast variant (0.25–4.00 m) |
|---|---|---|---|
| Tomato high-wire (lowered): fruit, truss | 0.5–2.0 m | Covered | Covered |
| Tomato de-leafing | 0.4–1.6 m | Covered | Covered |
| Tomato/cucumber **head work** (topping, string winding, clipping at the wire) | 3.5–4.2 m | **Not covered — out of scope for v1** | Covered (marginal at the wire) |
| Cucumber high-wire (lowered): fruit | 0.6–2.0 m | Covered | Covered |
| Capsicum V-system (unlowered, 3.0–3.5 m canopy) | up to 3.25 m | Covered to 3.25 m; top 0.1–0.3 m needs the tall variant | Covered |
| Stem diameter, root collar, substrate, gutter underside | 0.25–0.90 m | Covered by the **fixed low arm**, on tyres, no legs needed | — |
| Rose/gerbera (Phase 3) | 0.3–1.4 m | Covered | — |

Work below **1.5 m is done on the tyres** with the suspension unlocked, which keeps the great majority of scouting and low-mast imaging — and, from Phase 3, de-leafing and low-fruit work — free of the 30 s leg cycle; work above 1.5 m pays for legs. That split, not the mast stroke, is what sets the cycle times in 3.9. The tall-mast variant (2.6 m stroke, shoulder to 3.00 m) costs +35 kg, +1.95 m stowed height, **mandatory legs for all work above 1.2 m**, a wider leg span, and a re-run of the 3.3 stability check — we offer it as a Phase 3 option once head work is proven worth automating, not as the baseline.

**Ground clearance, thresholds and hose crossing.** Minimum **100 mm** nominal under the floor pan, **85 mm** at the lowest fixed point (stowed stabiliser foot); approach 16°, departure 16°, breakover 12°. This is specified from the floor obstructions, not from a catalogue:

| Obstruction | Size | Crossing rule |
|---|---|---|
| Drip lateral / dripper line | 16–20 mm | Crossed freely at ≤0.5 m/s; never driven **along** |
| Lay-flat or garden hose | 25–40 mm | Crossed at **≤0.3 m/s, at ≥60° to the hose**; permanent crossings get a **ramped hose protector** (site-prep, 3.10) |
| Film fold / overlap | up to 60 mm | Crossed at ≤0.3 m/s straight-on; never turned on |
| Step, sill, kerb | ≤40 mm | Crossed at 0.1 m/s; above 40 mm a bolt-down ramp per threshold |
| Drain channel, grating gap | >70 mm open | Cover plate or lead-in required (site-prep) |
| Ramp | ≤8% laden (12% unladen, short) | Straight approach only, no turning on the ramp |
| Standing water | >40 mm deep | **Treated as an obstacle; row flagged, not entered** |

**Collision envelope against infrastructure, not just plants.** All of the following are surveyed into the digital twin (Section 7) as arm no-go volumes, body keep-outs and floor tags:

| Obstacle | Typical position | Treatment |
|---|---|---|
| Hanging gutter underside and support hoops | 0.50–0.90 m, hoops every 3–4 m | ≥60 mm lateral body clearance; arm no-go volumes; hoop feet are also a wheel obstacle and are mapped as such |
| Row-end posts, headers, block partitions | 0.15–1.2 m at row ends | Sets the row-end marker position and the in-row end stop; first and last 0.5–1 m of each row flagged as manoeuvring space |
| Drip lines, drippers, pegs | 0.5–0.9 m along gutter, plus on the floor | Arm no-go; floor-level items mapped for the wheels; vacuum end-effectors must not ingest pegs |
| Plant strings, clips, trusses | Full height | **The number-one snag risk.** Compliant tooling plus string detection (Section 6) plus a tear-away mast-head guard |
| Crop wire and hooks | 3.5–4.2 m | Mast upper software limit set 150 mm below the surveyed wire; hard limit switch below that |
| Screen/vent motors, CO₂ ducting | 2.5–4.5 m | Transit-route survey; stowed-height interlock |
| Doorways, sills, block partitions | 2.0–2.5 m clear | Stowed height ≤1.58 m; sill rule above |
| Loose film, tarpaulin edges, irrigation valves on the floor | Floor level | Front-down camera + floor tags; bunched film is an event, not an obstacle to push |

**Onboard cable and hose management** for 1.75 m of mast travel: a steel-reinforced energy chain (igus E2 micro / E4.1 class) in a vertical rolling loop with 1.0 m chain travel and a 2:1 pulley multiplier; bend radius ≥10× cable OD; **separate channels** for 48 V/50 A power, the arm's own factory umbilical (never spliced), flex-rated Cat6A, 6 mm PU pneumatics and the PP disinfectant line. Cables flex-rated to ≥2 million cycles; the mast makes ~1,500 strokes/day, so 2 M cycles ≈ 3.6 years — chain and cable inspection is on the PM schedule (3.10). The four hub-motor and four stabiliser-leg harnesses run inside the frame with service loops at each wheel arch, because a wheel harness on a vibrating, washed, dust-laden base is a known early failure.

**Crate handling:** rear bay for one or two 600 × 400 mm Euro crates on load cells (per-crate yield weighing feeding Section 7's yield model), with auto-eject onto a head-house buffer stand. Crate mass is also a CoG and ground-pressure input, so the bay is low and between the axles, not overhung at the rear.

### 3.5 Navigation and localisation without a guideway

There is no mechanical datum anywhere on the farm, so **all** positioning is sensed. This is the biggest single technical risk transferred onto our side by the mobility decision, and we treat it as such.

| Sensor | Part class / example | Role |
|---|---|---|
| Hub-motor encoders, 4 off | Integrated incremental + hall, per wheel | Wheel odometry; **and** the slip observable of 3.3 (pairwise comparison) |
| IMU + inclinometers | Bosch BMI088 or ADIS16505, plus two independent MEMS inclinometers | Heading, slip and dig-in detection, tilt safety function, chassis levelling on the legs |
| **3D LiDAR** | Livox Mid-360 class, roof-mounted | **Primary:** map-based localisation across the whole farm (head-house, paths and rows), plus obstacle and ground-plane sensing |
| Stereo / depth camera, forward | Global-shutter stereo pair | In-row row-following (plant-row and support-wire line extraction), film and hose detection |
| Downward camera, front | Rolling-shutter, LED-lit | Surface classification (sand / soil / film / concrete / water), slip ground-truth, bunched-film detection |
| Safety laser scanners | SICK nanoScan3 / Pilz PSENscan, PL d, **two: front and rear** | Safety zones in both directions (reverse-out makes the rear scanner mandatory); also a horizontal localisation layer in open areas |
| In-row presence radar | 60 GHz FMCW, 2 off | Foliage-tolerant human presence (SF-01) |
| Visual-inertial odometry (optional) | Fisheye pair + IMU, tightly coupled | Fallback ground-speed and relative-pose source when wheel odometry is demoted by slip |
| **Row-head / row-end markers** | **AprilTag (or QR) on each row-head and row-end post**, read by a dedicated camera | Absolute fix at entry and exit: position **and** yaw, plus machine-readable row ID |
| In-row absolute fixes | **Plant-ID tags (QR, RFID in Phase 2) every 5–10 m**, optionally supplemented by retro-reflective targets on gutter legs in dusty houses | Along-row drift reset; ties every measurement to a plant ID (Section 6) |
| Row-end stop | Magnet + reed switch at the end post, hard-wired into the drive permissive | Redundant end-of-travel, independent of perception |
| UWB (optional) | Qorvo DW3000 anchors, 4–6/ha | Only needed if more than one robot is deployed: coarse position for the dashboard and anti-collision; **never** for manipulation |

**Localisation stack.** An EKF (`robot_localization` class) fuses wheel odometry, IMU, LiDAR map-matching and, optionally, VIO; absolute fixes from row-head and plant-ID tags correct the filter. Three layers, with distinct jobs:

1. **Farm-level (path mode):** map-based LiDAR localisation against a surveyed point-cloud map of head-house and paths, with the safety scanners as a second horizontal layer. Target **±30–50 mm, ±0.5°**. Good enough to arrive at a row head.
2. **Row-level (in-row mode):** **row-following**, not map matching. The controller extracts the two plant rows / gutter legs / support wires from LiDAR and stereo and holds a commanded lateral offset to **±20–30 mm** and heading to ±0.5°. This is a local, relative, geometrically well-conditioned problem and it is the right tool for a long corridor.
3. **Plant-level:** along-row position from wheel odometry between absolute tag fixes every 5–10 m.

**Honest accuracy budget.** Along-row: wheel-odometry error on a slipping, deflecting tyre is **worse** than on a rail — budget 1.0–1.5% of distance travelled on soil and film (vs ~0.5% on a hard rail), i.e. 100–150 mm over a 10 m tag interval worst case, RSS with a 10 mm tag read error → **±40 mm (1σ), ±120 mm (99%)**. Tyre rolling-radius calibration per surface and per pressure, re-estimated online against the LiDAR and tag fixes, is what keeps this from being worse; it is a named development item. Against a plant index pitch of 0.25–0.33 m, half-pitch is 125–165 mm, so the budget closes — **but only just, and only with the tags**. Where a tighter index is needed (longitudinal growth tracking of individual stems), the Phase 2 per-plant RFID/QR gives **±15 mm absolute at the tagged plant**, and that is the only configuration in which we will quote ±15 mm. Lateral: **±20–30 mm** from row-following, which is comparable to what real installed rail delivers once as-installed gauge tolerance and pipe bow are counted, and it is **self-correcting**, which rail is not.

Overall platform localisation target: **±3–5 cm**. None of this needs to be millimetric: every pick, cut and probe is closed-loop on the arm's eye-in-hand camera (Sections 4 and 6), servoing to ±3–5 mm relative to the target. The platform's job is **drift-free plant indexing**, so that day-over-day height, stem-diameter and disease observations attach to the same plant. We treat mis-indexing as a correctness bug: any traverse whose odometry-to-tag residual exceeds **120 mm over a 10 m segment** has its data flagged `index_suspect` and withheld from the growth models.

**The degeneracy problem, stated rather than wished away.** LiDAR odometry alone (FAST-LIO2 class) in a long, repetitive, geometrically degenerate greenhouse corridor with moving foliage and lens condensation is a known failure mode: along-corridor drift and dynamic-point contamination. Our answer is not to pretend otherwise but to **never rely on a single modality along the row**: in-row longitudinal position comes from odometry plus tag fixes (both well-conditioned along the corridor), lateral and heading come from row-following (well-conditioned across it), and LiDAR map matching supplies the farm-level pose where geometry is rich — head-house, paths, row heads, block ends. Divergence detection (filter residual, IMU consistency, wheel-vs-LiDAR speed disagreement) demotes any diverging source and, if two of three are unavailable, **stops the robot and raises an event rather than guessing**. Tag and camera-window cleaning is weekly; a tag read-rate below 90% on a row raises a maintenance event.

Software: ROS 2 Jazzy, `ros2_control` for the four FOC drives, mast and legs, Nav2 for path mode with a custom in-row row-following controller and a surface-aware turn planner, `robot_localization` EKF. Telemetry over MQTT to the edge server (Section 8); the same channel carries the multi-robot coordination of 3.8 if and when a second robot is added.

### 3.6 Power, thermal and the duty-cycle budget

**Pack.** 15S LiFePO₄, 48 V nominal; operating window **45.0–54.0 V** (3.00 V/cell BMS low-voltage disconnect — a BMS setting, not a cell limit; cell absolute minimum 2.50 V is reserved for the BMS fault case; daily charge to 3.60 V/cell), prismatic cells, industrial CAN BMS, 100 A continuous, per-cell voltage and multi-point temperature telemetry to the Farm Brain. **Two-arm build: 150 Ah = 7.2 kWh, 60 ± 4 kg** (120 Wh/kg at pack level *including* steel enclosure, busbars, BMS, contactor and fuse — stated once, and deliberately not the optimistic cell-level figure). LFP over NMC for thermal-abuse safety in an enclosed, humid, high-value crop structure; over lead-acid for cycle life (≥3,000 cycles to 80% SoH) and mass. The pack sits in the floor pan as the lowest mass in the vehicle, which is a stability requirement (3.3) before it is a packaging convenience.

**Load budget for the wheeled base.** Each line is force/torque × speed ÷ efficiency, or a manufacturer figure, with margin labelled as margin. The drive line carries the heaviest penalty: rolling resistance on soil and sand is three to eight times that of a steel wheel on a rail, and it is paid on every metre of the 6,250 m per hectare.

| Load | Scouting avg | Harvest avg | Peak | Basis |
|---|---|---|---|---|
| Compute: AGX Orin 64 GB + carrier + NVMe + 10G switch + LTE | 95 W | 85 W | 125 W | Module 60 W MAXN (Section 6 stack runs near the cap) + carrier/NVMe 12 W + network 11 W, ÷0.88 DC-DC |
| Arm A (UR10e class, on mast) | 171 W | 235 W | 600 W | Manufacturer: control box 140 W idle, 350 W typical operating; 15% / 45% motion duty |
| Arm B (xArm6 class, fixed low mount) | 82 W | 106 W | 400 W | Manufacturer: 70 W idle, 150 W typical; same duties |
| Mast lift | 10 W | 18 W | 350 W | 554 N × 0.15 m/s ÷ 0.70 = 118 W raising; 8–15% duty; brake holds when parked (0 W) |
| **Drive: 4 hub motors + FOC** | **70 W** | **42 W** | **900 W** | 370 kg × 9.81 × f, f = 0.05 mixed-surface effective = 182 N; at 0.3 m/s in-row ÷ 0.72 (motor+drive) = 76 W; 55% / 30% travel duty; peak is a standing start up 10% on sand (944 N × 0.5 m/s ÷ 0.72 = 655 W, +margin) |
| **Stabiliser legs** | 3 W | 4 W | 250 W | 4 × 60 W screw jacks, 12–18 s per deploy/retract, ~1.5% duty; zero when parked (self-locking screws) |
| Vision illumination | 35 W | 25 W | 140 W | 120 W panels at 10% strobe duty + 15 W continuous fill |
| Vacuum / blower | 0 W | 35 W | 300 W | 250 W running, 12% duty (harvest only) |
| Thermal management (heat-exchanger + enclosure fans) | 50 W | 55 W | 70 W | Continuous — see below |
| Sensors + safety + I/O | 48 W | 43 W | 65 W | LiDAR 10, 2 × scanner 16, radar 6, stereo + downward camera 9, thermal 3, misc |
| **Total** | **564 W** | **648 W** | **~3.2 kW non-coincident** | Pack specified for **2.4 kW continuous, 4.0 kW for 2 s** |

Design point **600 W**. Usable energy: 85% operational DoD × 0.90 end-of-life fade × 0.93 converter/BMS → factor **0.711**; 7.2 kWh × 0.711 = **5.12 kWh usable**, giving **9.1 h at 564 W and 7.9 h at 648 W** on one charge.

**On the 10–12 h mixed-duty target, honestly.** One charge gives 8–9 h at the design point. The stated 10–12 h of mixed duty per working period is reached **with one opportunity charge**: 45–60 min on the dock mid-shift returns 1.7–2.2 kWh, i.e. **+3–4 h**, and the robot is scheduled to take it during the midday derating window (below) when it would be working at reduced capability anyway. We will not claim 12 h on a single charge, and we will not claim 24 h of continuous work from one pack.

**Charging / docking.** **A single dock at the head-house** serves the robot (a second dock is a resilience option, not a requirement). Charger **48 V / 50 A (2.4 kW)**; 5.12 kWh at 92% charge efficiency = **2.3 h plus ~0.3 h taper = 2.6 h** per full cycle. Dock design, now that there is no rail to guide the final approach: a **self-aligning passive dock** with a V-funnel of ±60 mm lateral and ±5° yaw capture (deliberately wider than a rail-guided dock, because the approach is sensed, not guided), spring-loaded **silver-graphite self-wiping contacts** (60 A rated, gold-plated pilot pins for handshake), approached under LiDAR map localisation plus a dock AprilTag, final 0.5 m at 0.1 m/s, contact engagement verified electrically before the contactor closes. **Main contacts never break current** — the contactor opens and the DC bus is pre-discharged before the robot moves — which removes the arcing risk. The dock apron is concrete or a compacted pad with a low kerb on three sides, which both constrains the approach and keeps the contacts out of the dust. In houses that vapourise sulphur, **inductive coupling is the default** (no exposed contacts to sulphide or clean; 90–93% efficient, so 2.4 kW in gives ~2.2 kW out), and inductive coupling also tolerates the wider final-position error of a wheeled approach better than contacts do — on a wheeled base it is close to a free upgrade.

**Return-to-dock thresholds, computed.** Worst-case transit from mid-row to dock: row exit by reverse-out 30 s + 120 m of path at 0.9 m/s (133 s) + dock approach and alignment 60 s ≈ **225 s at 650 W = 41 Wh**; × 3 for a re-attempt, a detour around a blocked path, or a soft-ground back-out = 123 Wh; + 150 Wh to hold brakes, legs and compute through a fault wait = **275 Wh reserve = 5.4% of usable**. Therefore: **refuse new rows below 18% usable, return to dock at 10%, hard reserve 6%.** Note the wheeled-base addition: the energy check is made against the **surface-weighted** return path, not a flat distance, because 120 m of sand costs roughly three times 120 m of concrete.

**Hot-swap option:** pack on a sliding tray with Anderson SBX175 + CAN, swappable by two people in under 2 minutes (**60 kg — the tray and a trolley are mandatory; no hand-lifting**). Justified where the duty-cycle table below needs more than ~16 productive hours, because the single dock is then not on the critical path.

**Solar:** explicitly **not** on the robot (film transmits 60–80% PAR, the robot is under canopy, roof area ~0.8 m²). If the client wants renewable supply we size rooftop/ground PV plus a hybrid inverter for the charger — a facilities project, not a robot feature.

**Thermal design.** Sealed enclosure dissipation at worst case: compute 125 W + FOC drives and motor drivers 75 W (four drives now, and they run harder on sand) + DC-DC losses 40 W = **240 W** into a 45–50 °C ambient. With a 60 °C maximum Jetson inlet the ΔT budget is 10–15 K, requiring **16–24 W/K** of conductance — far beyond a passive finned box. Specify a **sealed air-to-air heat exchanger** (30–60 W/K) or a **cold plate to an external finned surface with a shrouded fan**, 16–22 W/K, ~45 W fan power, filter-free (no mats to clog in a dusty, humid house). Active compressor or thermoelectric cooling is rejected as a 400–600 W parasitic load. The hub motors are **outside** this envelope and are air-cooled by their own rims; their winding temperature is telemetered and the drive derates above 100 °C, which in practice only happens on sustained sand climbs — a case the planner avoids by routing, and which is reported if it recurs.

Derating policy, stated so the client can plan around it: above 45 °C ambient or 60 °C internal, compute drops from MAXN to the 30 W mode and perception frame rate halves; above 65 °C internal, manipulation stops and the robot returns to dock. **Expect 2–4 h/day of derated operation in April–June midday**, which we schedule as the opportunity charge, crate logistics and low-mast transit work, and we shift heavy phenotyping imaging to **22:00–06:00** — better for controlled-lighting imaging anyway (Section 6), and the single most credible part of the round-the-clock value proposition.

Battery limits: LFP charge 0–45 °C (no charging below 0 °C), discharge −20 to +60 °C, cell-temperature target <50 °C. At 13 A average the I²R self-heating is ~1.2 W and negligible; the real constraint is 50 A charging, so **charge current is limited to 30 A when cell temperature exceeds 40 °C**, extending the charge to ~3.6 h. That hot-season penalty appears in the table below.

**Duty-cycle budget per 24 h** — the single table on which every claim in 3.9 depends. Contact-free scouting configuration (Phase 1–2), **one robot**, 1 ha, 100 m rows (62 rows), **one dock**. Row-head turning estimated at **45 s** (30–70 s range: row exit or reverse-out, approach to the turning zone, surface-aware turn, re-alignment on the next row-head marker) — to be measured in the pilot.

| Activity | Single pack, 1 dock | Hot-swap, 2 packs | Hot season (derated) |
|---|---|---|---|
| Productive work (in-row imaging and measurement in Phases 1–2; arm crop work added in Phase 3, including leg cycles) | **15.5 h** | **19.5 h** | **12.5 h** |
| Row-head turns and path transit (62 turns × 45 s) | 0.9 h | 1.1 h | 0.9 h |
| Charging (2.6 h / cycle; 3.6 h derated) | 4.7 h | 0.0 h (off critical path) | 6.6 h |
| Pack swaps (4 × 3 min) | — | 0.2 h | — |
| Dock travel (4 trips × 4 min) | 0.3 h | 0.3 h | 0.3 h |
| Daily clean, tool/tank service, tag and camera-window wipe, **tyre tread and pressure check** | 0.6 h | 0.6 h | 0.6 h |
| Planned maintenance, amortised | 0.4 h | 0.4 h | 0.4 h |
| Unplanned / recovery allowance (8% of productive) | 1.2 h | 1.6 h | 1.0 h |
| **Total** | **23.6 h** | **23.7 h** | **22.3 h** |

Headline numbers we will stand behind: **~15.5 productive hours/day** with one pack and one dock, **~19.5 h** with hot-swap, **~12.5 h** on a hot-season derated day. Two things are worth saying about where the rest of the day goes: row-head turning and path transit cost **0.9 h/day** on 62 rows at the nominal 45 s a turn, and the 30 s stabiliser-leg cycle at every high-work station plus the higher drive energy share of a wheeled base are the other standing deductions. Both are carried in the table above rather than assumed away, and both are pilot measurements. We make no claim of genuine 24 h duty: 4.7 hours on the charger is not opportunity charging, and no robot with one pack reaches 24 h.

### 3.7 Safety, electrical safety and compliance route

**Target standards.** ISO 3691-4 (driverless industrial trucks) for the platform; **ISO 13849-1 with an explicit PL per safety function**; ISO 18497-1/-2/-3 (agricultural machinery automation safety) for the agricultural context; EN ISO 10218-1/-2 and ISO/TS 15066 for the arms, backed by a documented ISO 12100 risk assessment; IEC 60204-1 electrical; ISO 13850 emergency stop; IEC 61000-6-2/-6-4 EMC; IEC 62619 and UN 38.3 for the pack and its transport. A free-ranging wheeled vehicle sits more squarely inside ISO 3691-4 than a guided one did, which is helpful: the standard's requirements for travel-path monitoring, personnel detection and braking performance are written for exactly this machine. The arm standards (EN ISO 10218 and ISO/TS 15066) engage with the **Phase 3** fitment of the arms; the vehicle, braking, presence-detection and stability standards above are in scope from **Phase 1**, which is deliberate — the hardest safety case on this machine is a 200–370 kg vehicle moving unattended among people, and that case is closed before any tool is added.

**Safety function table.** A single base-mounted 2D scanner cannot see a person standing in a 0.8 m row at torso height and will be smothered by foliage; and a vehicle that reverses out of rows cannot be protected by a front scanner alone. Layered functions — **SF-01 to SF-04 and SF-07 to SF-14 are commissioned and validated in Phase 1 because they are platform functions; SF-05, SF-06 and the arm reactions inside SF-01, SF-07 and SF-12 are commissioned with the arms in Phase 3**, and all of them are listed now so that the safety architecture is designed once rather than retrofitted:

| ID | Function | Sensing / means | Target PL | Reaction |
|---|---|---|---|---|
| SF-01 | In-row human presence | Two vertically-stacked safety scanners (150 mm for feet, 1,100 mm along-row) + 2 × 60 GHz radar + non-safety stereo torso classification as a supervisory layer | PL c (PL d where the foliage environment permits validation) | Reduce to 0.1 m/s, then stop drive + arm SLS |
| SF-02 | Path and reverse obstacle / person | Front **and rear** safety scanners, both active in the direction of travel, + compliant bumpers front and rear | PL d | Category 1 stop |
| SF-03 | Overspeed / runaway on a slope | Dual-channel speed from four independent hub encoders cross-checked against the IMU; safe speed and safe brake control; surface- and slope-dependent speed limit from the farm map | PL d | Spring brakes on all four wheels |
| SF-04 | Fail-safe holding brake | **Spring-applied, electrically released brakes in all four hub motors** and on the mast; dual-channel release in the safety circuit | PL d | Applied on any power loss or fault |
| SF-05 | Arm reach-envelope limiting | Safety-rated soft axis and space limits in the arm controller, parameterised per row from the digital twin | PL d | Arm stop |
| SF-06 | Speed and separation monitoring | Zone output of SF-01/02 → arm TCP safe limited speed | PL d | SLS 250 mm/s, then stop |
| SF-07 | Tilt / stability | Two independent inclinometers + IMU, with thresholds referenced to the surveyed slope of that row | PL c | Arm stop, mast retract |
| SF-08 | Emergency stop | ISO 13850: 4 mushroom buttons + wireless remote E-stop carried by in-house staff | PL d, Cat 3 | Category 1 stop |
| SF-09 | Row-occupancy lockout | See below | PL c + administrative control | Row entry refused |
| SF-10 | **Transit interlock** | Mast-below-1.5 m proof, arm-stowed proof, **stabiliser-legs-stowed proof** before any transit motion | PL d | Drive inhibit |
| SF-11 | Dock contact | Pilot-pin mate/de-mate sequence before contactor | PL c | No energisation |
| SF-12 | **Mast-height permissive / stabiliser proof** | Mast above 1.5 m permitted only with all four leg position switches made, all four leg load cells above threshold, suspension lock proof made and IMU level within 0.5° | PL d | Mast raise inhibited; on loss during work, arm stop + mast retract |
| SF-13 | **Leg deployment zone clear** | Safety scanner zones around the four leg footprints before and during extension | PL c | Leg motion inhibited / stopped |
| SF-14 | **Traction loss / dig-in** | Per-wheel slip estimate vs. LiDAR/IMU ground speed; wheel torque and current | PL c (functional, not personnel safety) | Torque limit, controlled reverse-out, event raised |

**Brake sizing (SF-04) — a real consequence of hub motors.** Direct drive means **no gear reduction between the brake and the road**, so a holding brake sees the full wheel torque instead of a twentieth of it. Worst case: 10% slope, gross 370 kg → gravity force 370 × 9.81 × 0.10 = 363 N; at 0.165 m wheel radius that is **60 N·m total**. Specify **25 N·m spring-applied brakes in all four hub motors = 100 N·m (1.65× margin)**; this is a bigger, heavier and more expensive brake set than a geared drivetrain would need, and it is counted in the mass budget. Traction check on wet film at µ = 0.2: available friction 726 N against 363 N required — 2.0×, acceptable but thin, which is why (a) the robot **does not park on slopes above 4%**, (b) **two mechanical wheel chocks live in the rescue kit** and are fitted before any maintenance on a slope, and (c) **the stabiliser legs are the parking brake of record for any stop longer than a work station** — four self-locking screw jacks on the ground hold the vehicle independently of tyre friction, which is a genuine advantage of the leg system beyond stability.

**Stopping distances**, computed on the worst surface rather than the best. Reaction allowance 150 ms (60 ms detect + 30 ms logic + 60 ms brake engage):

| Condition | Speed | Limiting decel | Braking distance | Reaction | **Total** | Specified |
|---|---|---|---|---|---|---|
| In-row, wet film | 0.3 m/s | µ 0.2 → 1.96 m/s² | 23 mm | 45 mm | **68 mm** | ≤150 mm |
| In-row, loose sand | 0.3 m/s | ploughing-limited, >2 m/s² | <25 mm | 45 mm | **70 mm** | ≤150 mm |
| Path, dry concrete | 1.0 m/s | stability-limited to 1.5 m/s² | 333 mm | 150 mm | **483 mm** | ≤600 mm |
| Path, wet concrete / cocopeat film | 1.0 m/s | µ 0.3 → 2.94 m/s², stability-limited 1.5 | 333 mm | 150 mm | **483 mm** | ≤600 mm |
| Path, 8% downgrade, wet | 0.8 m/s | 1.2 m/s² effective | 267 mm | 120 mm | **387 mm** | ≤600 mm |

Deceleration is **capped at 1.5 m/s² by stability, not by friction**, on a vehicle with a 0.42 m CoG and a 1.2 m wheelbase — so path speed and safety-zone depth are set together: the front protective field is sized at 600 mm plus the safety-margin terms of ISO 3691-4, and speed is reduced automatically where the mapped path is too narrow for that field.

**What happens when a worker is already in the row the robot wants.** There is no row mouth to put a mechanical key exchange on, so the function is carried by three layers, with particular weight on the middle one: (1) a **per-row occupancy service in the Farm Brain** (Section 7) fed by tablet/badge check-in, trolley RFID and a **physical row-head flag or tag that staff turn when entering** — the robot reads the flag with the same camera it reads the row-head marker with, and a flag turned is a hard refusal of the row lease; (2) a **portable row-mouth interlock beacon** (battery, wireless, PL c) that staff may place at a row head to make the refusal independent of the Farm Brain and of the camera, specified for blocks where crop work is continuous; (3) **onboard in-row detection (SF-01)** as defence in depth. We say plainly that optical in-row detection in dense foliage will nuisance-trip, that the correct response is never to mute it but to degrade to 0.1 m/s with arm SLS, and that with no mechanical key in the scheme the **administrative and beacon layers carry the greater weight** — which is why staff training (3.10) and the beacon are proposal line items rather than suggestions. In-row speed is capped at 0.3 m/s throughout; every worker carries a wireless E-stop.

**Tilt interlock.** Static slope (0–4% in-row, up to 8–10% at ramps) is surveyed per row at commissioning, stored in the digital twin, and compensated in the EKF and the mast-to-gravity calibration. The interlock fires on **deviation from the surveyed slope: >1.5° pitch change, >1.0° roll change, or >3°/s rate** → arm stop and mast retract. A separate **absolute hard limit of 10°** stops the drive. Thresholds are deliberately wider than a guided platform's, because a tyred vehicle genuinely does pitch and roll as it crosses a hose or a film fold, and an interlock that fires on a hose crossing would be disabled in the field within a week. The narrow thresholds come back on the legs: during leg-supported work, **0.5° of tilt deviation stops the arm** (SF-12), because there the chassis has no business moving at all.

**Permit to work.** Maintenance requires: robot at dock or on deployed legs with wheel chocks fitted, battery isolator locked out (LOTO), arm brakes engaged, DC-bus residual-energy check below 60 V after a 2-minute discharge, mast lowered or mechanically propped, **legs either fully stowed or mechanically propped (never resting on an un-powered jack under the chassis alone)**, and a signed permit. No work inside the pack or the arm by client staff (3.10).

**Electrical safety and installation.** Charger on a dedicated distribution board: 4-pole 30 mA **Type B RCBO** (DC leakage), IP65 enclosure with anti-condensation heater, TN-S earthing with a ≤1 Ω local electrode, and **equipotential bonding of gutters, structure and the dock pad**. There is no continuous metallic run along the rows to bond, so the bonding scope is the dock pad, the structure and the gutters and nothing else. Installation to CEA Measures Relating to Safety and Electric Supply, signed off by a licensed electrical contractor. On the robot: 48 V SELV/PELV throughout except inside the pack; an **insulation monitoring device** between the 48 V bus and chassis tripping below 500 Ω/V; Class T 200 A fuse at the pack terminal; each hub-motor harness individually fused and current-monitored at its FOC drive. Pack enclosure: steel, with a vented downward pressure-relief path directed away from crop and structure; **dock sited ≥1.5 m from crop rows and from the polyhouse film/structure**, on a non-combustible pad, with a smoke/heat detector that opens the charge contactor, a vermiculite bucket and a Class D extinguisher. **Unattended night operation and the LFP pack must be declared to the client's insurer before the pilot** — we will supply the technical file.

**Chemical and ingress ratings, stated per zone and per chemical:**

| Zone | Rating | Tested to |
|---|---|---|
| Electronics enclosure | **IP66** | Jet test, accredited Indian lab (ERTL/CPRI) on the Phase 1 prototype |
| **Hub-motor and wheel-bearing assemblies** | **IP65 minimum, IP66 target at the shaft seal and cable gland** | Manufacturer, plus our own submersion-free spray and dust test — these live in the splash and cocopeat-dust zone and are the most exposed moving parts on the vehicle |
| Stabiliser-leg screw jacks | IP66, with a bellows or scraper over the screw | Manufacturer + our assembly test |
| Mast and lift housings | IP66 | Manufacturer + our assembly test |
| Plant-contacting actuator housings | IP67 | Manufacturer |
| Arms | Manufacturer only — **UR e-Series arm IP65 / control box IP54; xArm IP54** | **The arms are the IP bottleneck.** Section 4 adds wash-down sleeves/bellows |
| Machine level | Low-pressure rinse (<2 bar) + wipe only. **No high-pressure washing of the arms, per manufacturer limit.** Wheels, arches and legs may be rinsed at ≤2 bar, and need to be, daily | — |

IP codes say nothing about chemicals or aerosols, so: avoid **anodised aluminium** where alkaline quats or hypochlorite land (use powder-coated steel or PP guards in the wetted zone); **SS304 pits under chlorides → SS316L or non-metallic** in the wetted zone; **silver and copper contacts sulphide in sulphur-vapourising houses** → self-wiping silver-graphite with a scheduled contact-resistance check, or inductive coupling as the default; **polycarbonate crazes in alcohols and ammonia** → glass camera windows; EPDM for hypochlorite service, FKM for general. Tyre compound is chosen for **hypochlorite and ozone resistance as well as traction and non-marking behaviour** — a natural-rubber tread that cracks after a season of chlorine spray would be a silly way to lose a wheel.

**Spray, fog and sulphur exclusion.** The robot is excluded from a block during application and until the label re-entry interval expires (typically 4–24 h; 12 h is common Indian practice for fogged products). Interlock: the Farm Brain holds a per-block `APPLICATION_ACTIVE` state fed by the spray schedule and, where we can wire it, a hard interlock from the fogger's own contactor; row leases in that block are refused. **Sulphur vapourisation at night: robot excluded and docked**, both because of contact sulphiding and elastomer attack and because nobody is in the house to rescue a stuck machine. Houses that vapourise routinely get the inductive dock and a gasketed dock cabinet.

**Conformity route for India, honestly.** No Indian mandatory certification currently applies to an off-road autonomous farm machine. Our route is therefore: our ISO 12100 risk assessment and SISTEMA PL calculations → **third-party functional-safety review** of the safety functions by TÜV SÜD / TÜV Rheinland / Bureau Veritas (India offices) → EMC pre-compliance scan at an accredited Indian lab → **CE-equivalent self-declaration with that third-party review attached** → FAT and SAT against a written protocol countersigned by the client's engineering team. We will not claim a certification that does not exist. Two items get particular attention in that review because they are new: the **stabiliser-leg permissive chain (SF-12/SF-13)** and the **braking performance of a direct-drive wheeled vehicle on low-µ surfaces (SF-03/SF-04)**.

### 3.8 Traffic, failure recovery and biosecurity as platform requirements

**Traffic, for one robot and for more than one.** With a single robot the traffic problem is trivial and we say so. It does not disappear, though, because a 0.8 m row is still a corridor two machines cannot pass in, and the farm will have people, trolleys and carts in it. The Farm Brain (Section 7) therefore runs a **resource-lease service** over rows, turning zones, the dock and the crate buffer from day one: leases are time-bounded with a heartbeat, and an expired lease triggers a supervisor check, never an automatic steal. This costs almost nothing with one robot and is what makes adding a second robot a configuration change rather than a redesign. Deadlock is prevented by a **total ordering of acquisition** (path segment → turning zone → row → dock) and by a rule that **no row lease is granted without a reserved return path and the surface-weighted energy to reach the dock** (3.6 thresholds). Main-path traffic is a one-way ring where geometry permits, otherwise a token per segment. Priority: safety/recovery > charge-critical > event-driven inspection > crop work > scouting rotation. If the robot fails mid-row, the row is flagged `ROW_BLOCKED` for human attention and the mission is re-planned around it on recovery.

**Failure recovery and manual rescue — the wheeled failure modes are different.** Derailment is gone; **bogging, wheel-in-channel and loss of localisation are the new ones.** Each robot carries a manual, spring-returned brake-release lever accessible at each wheel, a manual mast-lowering crank, a manual leg-retraction drive, and recovery eyes at both ends. One **rescue kit per farm**: two 1.2 m plastic traction/bog boards, two wheel chocks, a 1,000 kg ratchet puller with a tree/post strap and a soft shackle, a 24 V jump pack to release the four brakes and crawl the drive, a tyre pump and pressure gauge, a puncture plug kit, and a 4-point sling plus trolley for the 60 kg pack.

| Scenario | Method | Target (to be validated in the pilot) |
|---|---|---|
| Dead battery mid-row | Jump pack releases brakes, crawl out under its own drive, or push on the level | ≤15 min, two technicians |
| Bogged in soft sand or a wet spot | Traction boards under the driven wheels, lower tyre pressure to 0.3 bar, reverse out at 0.1 m/s; ratchet puller to a row post if that fails | **≤30 min**; the segment is then tagged soft in the farm map and the path re-planned around it |
| Wheel dropped into an uncovered drain channel | Chock, jack on the frame lift points, board under the wheel, reverse out | ≤30 min; the channel goes on the site-prep cover-plate list |
| Puncture in-row | Plug and inflate in place, or fit the spare foam-filled wheel | ≤25 min; houses with recurring punctures move to foam-filled wheels permanently |
| Localisation lost (tags unreadable, LiDAR degenerate) | Robot has already stopped and raised the event; technician drives it out on the manual pendant | ≤20 min; root cause goes to the maintenance list |
| Brake or drive fault on a slope | Chocks first, then legs down, then recover | Chocks before anything else, always |

**Row downtime SLA target ≤1 h.** Assume one rescue event per 300 robot-hours at pilot start, improving to one per 2,000 h — we have set the early figure **worse** than a guided platform's would be, because soft ground and punctures are real and we would rather over-provision the rescue kit and the training than discover this in month two.

**Biosecurity — a platform requirement, and a major one.** QACs and alcohols are **not reliably effective against tobamoviruses (ToBRFV, TMV/ToMV, PepMV)**, which are the dominant mechanical-transmission risk in tomato and capsicum and persist on tools, gloves and surfaces for weeks. A machine that touches every plant in the house, in sequence, is the most efficient virus vector one could design — and that is precisely why **plant contact is deferred to Phase 3**. The duty splits in two, and so does this subsection:

- **Phases 1 and 2 — no plant contact.** The robot images and measures; it does not cut, clip, probe or sample. Virus-suspect plants are flagged and mapped by the robot and the **leaf sample is taken by a staff member guided by the flag**, under the farm's existing hygiene protocol. The whole mechanical-transmission duty in these phases therefore sits on the **tyres, the body and the mast guards** — the parts that move between blocks — and on the clean-to-dirty scheduling rule below.
- **Phase 3 — tools touch the crop.** Cutting, clipping, harvesting, the leaf-clip sensor, the stem calliper and the leaf-punch sampler all add a tool-to-plant transmission path, and none of them goes live until the **tool-sterilisation protocol below has passed its validation gate** (swab-tested, with the client's plant pathologist signing off the chemistry and contact time). The sterilisation hardware is built and the protocol is validated off-crop during Phase 2 so that the gate is already closed when the arms arrive.

The wheeled base makes the Phase 1 picture **strictly worse in one specific way, which we will not hide**: the tyres now contact the farm floor in every block, and the floor carries soil- and water-borne pathogens (Fusarium, Pythium, Phytophthora, nematodes) as well as virus-contaminated debris. Driving on the farm's own floor removes an infrastructure requirement and adds a biosecurity duty. Therefore:

- **Validated chemistry only:** sodium hypochlorite at 1–2% available chlorine, freshly made, ≥1 min contact (10 min on soiled surfaces); or potassium peroxymonosulfate 1–2% w/v, 10 min; or a benzoic-acid surface disinfectant 2–4% at longer contact. **The client's plant pathologist signs off the product and the contact time**, and we validate in-field with ToBRFV lateral-flow swabs of the tool after a disinfection cycle.
- **Onboard tool-disinfection station (fitted in Phase 3, bench-validated in Phase 2):** 8 L HDPE tank, metering pump, a brush-collar dip cup for cutting tools and a two-nozzle spray plus silicone wiper for grippers. Cycle 8–12 s. Consumption estimate **~12 mL per cut-tool cycle → ~12 L per 1,000 cuts**, so the 8 L tank is a ~650-cut consumable, refilled automatically at the dock from a 50 L day tank with concentrate dosing.
- **Primary method for cutting tools is thermal:** an **induction-heated hot knife at 250–350 °C**, 3–5 s per cycle, 80 W, no consumable, no chlorides. Hypochlorite is the fallback and the method for grippers and non-cutting surfaces. Both are **Phase 3 hardware**, proven against a written protocol before any cutting task is enabled on the crop.
- **Wheel and tyre hygiene, specified as hardware — and the whole of the Phase 1–2 contact duty:** a **four-nozzle wheel-wash arch at the dock** (triggered on return and on every block change) with a brush bar for tread debris; a **shallow disinfection tray at each block entry** (client site-prep, one per block) that the robot drives through at 0.1 m/s; and a tread geometry chosen for **self-cleaning and shallow debris retention**, which is a biosecurity requirement as much as a traction one. Tread inspection is a daily-service item (3.6).
- **Block-order scheduling as the primary control:** the planner sequences blocks **clean-to-dirty** (youngest/healthiest crop first, known-affected blocks last, then a full wheel wash and tool cycle before the robot returns to a clean block) — on a single-robot farm this scheduling rule is the most powerful biosecurity tool available, and it is free.
- **Material compatibility re-checked for hypochlorite:** HDPE/PP tank and plumbing, PVDF pump head, EPDM/FKM seals, **SS316L or no stainless in the wetted zone** (SS304 pits under chlorides), no anodised aluminium in the spray path; tyre and bellows compounds per 3.7.
- **During a declared outbreak** the Farm Brain sets a **block quarantine flag**. On a single-robot farm the only fully safe response is to **serve the quarantined block last, every day, followed by a full wheel wash and tool cycle, or to suspend robot entry to that block entirely** and hand it back to manual work for the duration. We say plainly that a second robot dedicated to the quarantined block is the better answer where the client's virus history warrants it — and that is one of the few cases where a second robot is a **requirement rather than a throughput upgrade** (3.9).

Full biosecurity, hygiene and outbreak protocol is in Section 9; the tank, pump, hot knife, wheel-wash arch and materials are specified here because they are platform hardware.

**Food-safety and produce handling.** Crate bay and any produce-contacting surface: food-contact-compliant HDPE/PP (FDA / EU 10/2011) and 316L where metal is unavoidable; NSF H1 food-grade grease on the eject mechanism; smooth radii, no open fasteners, cleanable geometry; a drip tray under the bay; **no disinfectant line routed above the crate bay**; the crate bay is positioned and shrouded so that **nothing thrown up by a tyre can reach it**, which is a new requirement on a wheeled base; crates are the client's own washed crates (we do not wash crates on the robot). For GLOBALG.A.P. or the client's own audit we supply a cleaning SOP, a materials declaration and a hygienic-design drawing set. The robot's crate-level traceability (plant IDs → crate → weight → timestamp) is an audit asset.

**Connectivity as a platform requirement.** Link budget at 5.5 GHz: AP EIRP 20 dBm, client sensitivity −76 dBm at MCS7 → 96 dB; free-space loss at 40 m = 79 dB; plus ~25 m of wet canopy at 0.4–0.8 dB/m = 10–20 dB → the budget closes at roughly **40 m along a row**. Therefore **6–10 Wi-Fi 6 APs per hectare, IP65, mounted above the crop wire at 4.2–4.5 m on row centrelines, sealed PoE runs**, with the control plane on 2.4 GHz for range margin. Bandwidth: a full imaging pass generates ~25,000 plants × ~10 MB ≈ **250 GB of raw data**, which at 100 Mbit/s effective would take 5.5 h — so **raw data is never uploaded**. On-robot inference plus derived features and a 1-in-20 compressed frame sample for the training loop (Sections 6 and 8) gives **12–18 GB per pass, 25–35 min**. A 2 TB onboard NVMe holds ~8 passes as a store-and-forward buffer. No-link behaviour matters more with a single robot and a sensed-only localisation stack, so it is specified tightly: finish the current row, continue the standing mission plan for up to 4 h **using only the onboard map and markers**, then park at the dock and alarm; only new mission dispatch, teleoperation and the occupancy service require the link — and if the occupancy service is unreachable, **the robot restricts itself to rows whose row-head flag it can read and which the standing plan already cleared**. Grid cut: the dock DC bus can be fed from the farm DG/inverter; absent that, the robot runs the pack down and parks.

### 3.9 Single-robot coverage model, from the duty cycle rather than a slogan

The binding requirement is that **one robot serves a whole farm**. It does that not by covering everything every day, but by running a **continuous, event-driven, priority-scheduled rotation** whose cycle time is an honest function of farm area. The priority order, which is the whole mechanism:

1. **Event interrupts** — a suspected disease or virus hit from the last pass, an agronomist's or the Farm Brain's query, an alarm, a flagged plant to re-image. These pre-empt everything and are served within minutes to a couple of hours.
2. **Work tasks due** — scheduled against agronomic due-dates, not against a fixed route. What a work task *is* depends on the phase: in **Phases 1 and 2** it is a contact-free round (a targeted imaging or thermal/multispectral re-visit, a measurement series on sentinel plants, a flagged plant re-imaged for the agronomist, a plant marked for a staff-taken leaf sample); from **Phase 3** it also includes de-leafing, side-shoot and truss pruning, the leaf-clip and stem-calliper contact measurements, robotic leaf-punch sampling, micro-spraying and a harvest window on a prioritised block.
3. **Scouting rotation** — the background sweep that guarantees every plant is imaged within the cycle time below, filling all remaining time and yielding instantly to (1) and (2).

**Imaging-pass arithmetic.** In-row travel at 0.25 m/s average including settle-and-shoot stops = **1.11 h per 1,000 running metres of row**, i.e. **6.9 h per hectare** at 1.6 m pitch (6,250 m/ha). Row-head turns at 45 s. At **15.5 productive h/day** (3.6), with ~60% of the day's budget available to the scouting rotation after events and crop work in a typical mixed week. Read the two right-hand columns against the phase: in **Phases 1 and 2 there is no arm work competing for the day**, so the farm is close to the scouting-dominated column, with only event re-visits and contact-free targeted rounds taken out of it; the "typical mixed week" column is the **Phase 3** picture, once de-leafing, pruning and selective harvest claim hours of their own.

| Farm area | Rows (100 m, 1.6 m pitch) | In-row | Row-head turns | **Full pass** | **Full-coverage cycle, scouting-dominated day** | **Full-coverage cycle, typical mixed week** |
|---|---|---|---|---|---|---|
| 0.25 ha | 16 | 1.7 h | 0.2 h | **1.9 h** | up to **6 passes/day** | 2–3 passes/day |
| 0.5 ha | 31 | 3.5 h | 0.4 h | **3.9 h** | **~3.5 passes/day** | ~1.5 passes/day |
| 1.0 ha | 62 | 6.9 h | 0.8 h | **7.7 h** | **~2 passes/day** | **daily** |
| 2.0 ha | 124 | 13.8 h | 1.6 h | **15.4 h** | ~1 pass/day | **every ~1.5–2 days** |
| 4.0 ha | 248 | 27.6 h | 3.1 h | **30.7 h** | every ~2 days | **every ~3–4 days** |
| 8.0 ha | 496 | 55.2 h | 6.2 h | **61.4 h** | every ~4 days | **every ~6–7 days** |

Shorter rows cost turning time, and the penalty is small: at 40 m rows (156 rows/ha) turns add 1.95 h/ha instead of 0.8 h, taking the 1 ha pass from 7.7 h to **8.9 h** — a 15% penalty. **Short rows are therefore not a reason not to deploy**, which is one of the clearest operational properties of the wheeled base.

**What this means, said without hedging.** For **0.5–1 ha, one robot gives drive-by imaging of every plant daily or better**, plus the event work — and, from Phase 3, a daily targeted crop-work pass on top of it — which is the cadence the event-driven loop in Section 7 is designed around. For **2–4 ha, one robot gives a full pass every two to four days**, and the honest answer is not to pretend otherwise but to **change what a pass means**:

- **Stratified sampling:** every plant is imaged on the full cycle; a **20–30% stratified subsample** (fixed sentinel plants, block edges, doorways, last season's hotspots, vents and shade boundaries) is imaged **daily**, which is where new infections appear first.
- **Risk-weighted prioritisation:** the Farm Brain raises a block's visit frequency on any of: a positive or suspicious detection, a neighbour block's detection, a climate excursion favouring a known pathogen, a recent worker or trolley movement from an affected block, or a stale observation age. Visit intervals are an output of the model, not a fixed roster.
- **Observation-age as a first-class KPI:** the dashboard reports, per block, the age of the newest observation and the fraction of plants observed within the cycle target. A single robot on 4 ha is a **scheduling** problem with a measurable service level, and we report that service level rather than claiming uniform coverage.

**What a second and third robot actually buy.** They are **optional throughput, not a requirement** — nothing in the architecture needs them, and the lease service of 3.8 already supports them:

| Addition | What it buys | What it does not buy |
|---|---|---|
| **2nd robot** | Roughly halves the full-coverage cycle (a 2 ha farm goes from ~2 days to daily); allows **task specialisation** — one robot on the scouting rotation while the other does crop work, instead of the two competing for one robot's day; removes the single point of failure, so a breakdown degrades cadence instead of stopping observation; enables **block quarantine isolation** during an outbreak (3.8) | Any new capability; nothing in Sections 6–8 changes |
| **3rd robot** | Takes a 4 ha farm to a daily full pass, or adds meaningful selective-harvest hours on top of a daily scouting cadence on 1–2 ha | Linear scaling beyond the dock and path capacity: a shared single dock saturates at about two to three robots, so the third robot comes with a second dock |
| **Each further robot** | Proportional cadence and harvest-hour capacity | A reason to buy one before the measured per-task cycle times from the pilot justify it |

We recommend **starting with one robot on the pilot block and letting the measured numbers, not this table, decide the second one.**

**Selective harvest — a Phase 3 capability, with the cycle modelled explicitly** so that the platform is sized for it now rather than re-opened later. Terms: detect and plan 0.5 s effective (overlapped with the previous retract) + approach 3.0 s + grasp/cut 2.5 s + retract 2.0 s + place 2.0 s = 10.0 s; plus inter-plant travel and base-settle amortised at 2.4 s per fruit (0.25 m plant pitch, ~1.2 fruit/plant/round, and the settle time a tyred, suspension-borne base needs); plus mast reposition 1.0 s amortised; plus **stabiliser-leg cycles amortised at 1.5 s per fruit** (a 30 s leg cycle per high-work station, over ~20 fruit per station, and zero for fruit below 1.5 m); plus failed-attempt overhead — at a **70–80% first-attempt success rate** (consistent with the 60–90% range in the robotic-harvesting literature, Section 6) and a policy of up to two re-approaches from a different angle at 5.5 s each before abandoning, expected attempts = 1.31, so **+1.7 s**; plus 0.4 s amortised for quality rejects and de-stem decisions. **Effective ≈ 17.0 s per marketable fruit; we quote a range of 15–26 s**, with a 10 s stretch target later in Phase 3 and roughly **8% of fruit left unreachable for human pickers**. Published tomato and capsicum harvesting cycle times are generally 10–30 s per fruit including approach.

Three KPIs to be measured, not assumed, in the **Phase 3 harvest trials** (Section 10), each a gate the task must pass before it runs unattended on the crop: **mechanical damage rate** (target <2% of picked fruit downgraded), **ripeness classification error** (<5% off-spec), **unreachable/abandoned fraction** (<10%).

**Harvest capacity of one robot, against two yield columns.** Harvest robot-hours scale linearly with yield, so we show both and we will use the client's own curve from the survey:

| Yield basis | Peak t/ha/day | Fruits/day at 120 g | **One robot's daily harvest at 17 s/fruit and 15.5 productive h** | Share of one hectare's peak harvest one robot can take |
|---|---|---|---|---|
| **Client-current (typical Indian polyhouse high-wire, to be confirmed)** | 0.7–1.1 | 5,800–9,200 | **~3,280 fruits ≈ 0.39 t** | **36–56%** |
| **Dutch glasshouse benchmark (upside case)** | 2.0–2.5 | 17,000–21,000 | **~3,280 fruits ≈ 0.39 t** | **16–19%** |

The conclusion these honest numbers support is a firm one: **robotic harvest is not the business case for any phase of this proposal, and it does not exist at all before Phase 3.** One robot cannot take a hectare's peak harvest, and it is not being asked to. **Phase 1 value comes from contact-free scouting and phenotyping** — every plant imaged and measured, a per-plant digital twin and record series started, disease and virus symptoms triaged 3–10 days earlier than a walking scout finds them, and the chlorophyll index read from imaging rather than from a tool on the leaf. **Phase 2 value comes from the models trained on those records**: higher accuracy and committed recall, fewer false alarms, growth, yield and disease-risk forecasts, and climate and fertigation advice in approve-to-act mode — so that **one agronomist can oversee 100+ acres (≈40 ha)**, because the AI checks every plant and the agronomist reviews only the flagged ones. That is a target to be measured in the pilot and scale-up, and at that area the farm runs more robots or a longer visit cycle; the coverage table above is what sets which. **Phase 3 adds the hands**, and that is where harvest, de-leafing and pruning appear; where harvest is done it is **selective and prioritised** — night picking of flagged blocks, first-grade fruit on sentinel rows, and harvest-window work the Farm Brain ranks highest — with human picking retained for volume. Harvest share grows as the per-fruit cycle falls and, if the client wants it, as robots are added (Section 10).

**Pruning/de-leafing — Phase 3, and budgeted here so the day is known before it is promised:** 20–45 s per plant per intervention, with only 15–25% of plants targeted in a given week once the Farm Brain prioritises → **25–45 robot-hours/week/ha**, i.e. 3.5–6.5 h/day. Against the 15.5 h productive window on 1 ha that **fits alongside a daily imaging pass (7.7 h)** with 1–4 h of headroom for events and charging overruns, which is the Phase 3 configuration we recommend. On 2 ha it fits only if the imaging cycle relaxes to every other day. **We will not claim both a daily full pass and a full crop-work programme on 2 ha with one robot** — and the planner makes that trade visible, by reporting which priority class gave up time each day rather than silently dropping scouting.

Note what this says about the earlier phases: **through Phases 1 and 2 none of these hours are spent**, because there is no arm. The 15.5 h productive day goes to imaging, measurement and event re-visits, which is why the daily-or-better cadence on 0.5–1 ha is an easier promise in the phases where the client first sees it than in Phase 3, when crop work starts competing for the same day.

**Planning heuristic:** *one robot for a farm up to ~1 ha gives daily whole-farm imaging, plus a daily targeted crop-work pass once the arms arrive in Phase 3; one robot for 2–4 ha gives a 2–4 day full cycle with daily stratified sampling and risk-weighted prioritisation; add a second robot for cadence, task specialisation, outbreak isolation or redundancy — never because the architecture requires it.* One dock serves one or two robots; a second dock accompanies the third robot. One spare robot per five deployed where a client runs a multi-robot fleet (Section 9).

### 3.10 Platform bill of materials (structure), site prep, wear items and service

Scope note: the list below is the platform only. It **excludes the arms/payload of Sections 4 and 5**. It is also written for the fully-built two-arm machine, so a few lines on it belong to later phases: the **tool-changer base plate and tool rack, the onboard tool-disinfection set (tank, dosing pump, dip cup, spray head, induction hot knife), the vacuum/blower and pneumatics, and the crate bay** are **Phase 3 fitments**, and the Phase 1 build omits them. Everything else — chassis, wheel modules, drives, suspension, stabiliser legs, mast, pack, dock, wheel-wash arch, sensing, safety and compute — is **Phase 1 content**, because it is what drives and senses. Commercial figures will be provided separately on request.

| Item | Qty |
|---|---|
| AGX Orin 64 GB class module + production carrier | 1 |
| **Hub-motor wheel module: outer-rotor in-wheel BLDC, 48 V, 500–750 W, IP65+, hall + encoder, integrated spring-applied brake** | 4 |
| **FOC motor controllers, CAN, torque mode (ODrive Pro / Roboteq class)** | 4 |
| **Tyres: 13 × 5.00-6 low-pressure all-terrain, non-marking, + 1 spare (foam-filled option)** | 5 |
| **Trailing-arm suspension set with lock-out actuators and position proof switches** | 1 set |
| **Stabiliser legs: electric screw jack, load cell, position switches, swivel pad (+ sand bog pads)** | 4 |
| Mast: 1.75 m 2-stage, 25×10 ball screw, 1,200 N, brake, safety nut | 1 |
| Mast carriage + arm mount plate (machined) | 1 |
| Energy chain + flex cable set (mast) + in-frame wheel and leg harnesses with service loops | 1 set |
| LFP pack 48 V 150 Ah (7.2 kWh) + industrial BMS + contactor + fuse | 1 |
| Charger 48 V 50 A + **self-aligning dock with wheel-wash arch** (one per farm) | 1 |
| 3D LiDAR (Livox Mid-360 class) | 1 |
| Forward stereo/depth camera + **downward surface camera with LED** | 1 set |
| Safety laser scanners PL d, front + rear | 2 |
| In-row presence radar, 60 GHz | 2 |
| IMU (ADIS16505 class) + 2 inclinometers | 1 set |
| **Marker-reading camera + row-head AprilTag/QR reader optics** | 1 set |
| Safety controller, relays, E-stops, bumpers front and rear, beacon, horn, wireless E-stop | 1 set |
| **Portable row-mouth interlock beacons (SF-09 layer 2)** | 2 per block |
| Chassis fabrication: extrusion, SS floor pan, wheel arches and liners, frame lift points, recovery eyes, machining | 1 |
| Thermal: sealed air-to-air exchanger, cold plate, fans, battery-bay fan | 1 set |
| Enclosures, DC-DC (48→24/12/5), IMD, wiring, connectors | 1 set |
| Vision LED panels (4) + constant-current strobe drivers | 1 set |
| Vacuum pump/blower, venturi, valves, reservoir | 1 set |
| Pneumatics: compressor/receiver, FRL, manifold, tubing | 1 set |
| Tool-changer base plate + onboard tool rack (tools in Section 4) | 1 |
| Onboard disinfection: 8 L HDPE tank, dosing pump, dip cup, spray/wipe head, induction hot knife | 1 set |
| Crate bay + load cells + eject | 1 |
| Assembly, wiring and integration labour (240 h) | 1 |
| Commissioning spares kit (one wheel module, one FOC drive, tyres, seals, fuses, cable set, one leg jack) | 1 |

The **single-arm work** build is the same structure with a smaller pack and mast, one arm mount, no crate bay, no vacuum/pneumatics, 10-inch wheel modules and less assembly labour. The **Phase 1 delivered build is that structure with the arm mount left empty**: mast, carriage and mount plate fitted and rated, no arm, no tool changer, no tool rack and no tool-disinfection set, and the sensing payload of Section 5 in their place. The mount, the mast load rating and the leg and brake sizing are all carried from the start so that fitting an arm in Phase 3 is a bolt-on to a platform already certified for the load, not a rebuild. The mobility-specific content of the list is four hub-motor modules with their drives and brakes, the suspension and its lock-out, four stabiliser legs with load cells, the surface camera, the wheel-wash arch and a spare wheel. The Jetson is specified as module plus production carrier rather than the dev kit. A volume build (25+ units) mainly simplifies the chassis, mast and enclosure lines and reduces assembly hours, and allows qualifying a BMI088 plus better calibration in place of the ADIS.

**Items added per robot beyond the platform** (forward reference to Sections 4, 5 and 11), now split by phase: **Phase 1 adds the sensing payload only** — camera mast head, RGB-D, thermal, multispectral and the mast micro-climate sensors; **Phase 3 adds the arms, the tool changer and the tool set**. A fully-equipped two-arm robot is therefore materially more content than the platform alone, which is the clearest possible argument for the Phase 1 scope we actually recommend — **one sensing-only robot, one dock, minimal site prep** — rather than a multi-arm, multi-robot harvest configuration bought before the data exists to aim it.

**Site preparation, per farm and per hectare — now minimal, and that is the point.** There is no rail, no row-mouth hardware and no transfer infrastructure of any kind:

| Item | Scope |
|---|---|
| **Dock pad and power point** (concrete or compacted pad, low kerb, single-phase or three-phase supply, RCBO, earthing) | **1 per farm** |
| **Row-head and row-end markers**: post-mounted AprilTag/QR plates, plus the row-head occupancy flag | 2 per row |
| **Plant-ID tags** (QR; RFID in Phase 2) | every 5–10 m of row |
| **Hose-crossing protectors** (ramped covers) at fixed hose and cable crossings | per crossing identified in the survey, typically 2–6 per block |
| **Threshold/channel cover plates** where a floor gap exceeds 70 mm or a step exceeds 40 mm | per threshold identified |
| **Light levelling and compaction of the main path only, where the survey finds it very soft** | by exception, metres not hectares |
| **Turning-zone surface** at row heads and the dock apron (concrete or well-compacted murram, ~1.5 m clear) | where not already hard |
| Network: APs, PoE switch, sealed cabling | 6–10 APs/ha |
| Block disinfection trays | 1 per block |
| Rescue kit | 1 per farm |

First-year scope is therefore **one Phase 1 robot — platform plus sensing payload, no arm — plus the site preparation above**, and that site preparation is a weekend of work with hand tools and a few bags of cement rather than an infrastructure project. Section 11 carries that scope into the business case. We draw the client's attention to what that means: the robot's value does not depend on a farm-infrastructure investment being justified first, which removes the largest single obstacle to a pilot.

**Wear items and consumables:**

| Item | Expected life |
|---|---|
| **Tyres, 4 off (low-pressure pneumatic, non-marking)** | **1,500–2,500 h or 2 seasons**, whichever first; UV and chlorine ageing, not tread depth, is usually the limit |
| **Hub-motor bearings and shaft seals, 4 off** | 4,000–6,000 h; seals inspected quarterly, replaced on any dust ingress |
| **Hub-motor holding brakes, 4 off** | 500,000 applications (~3 yr); pad wear checked at PM |
| **Stabiliser-leg screw jacks and pads, 4 off** | 150,000 cycles ≈ 2.5–3 yr at ~150 cycles/day; pads and bellows annually |
| **Suspension bushes and lock-out actuators** | 3,000 h |
| Mast ball screw + nut | 8,000 h / 2.5 M strokes |
| Energy chain + flex cables (mast) | 2 M cycles ≈ 3.5 yr |
| **Wheel and leg harnesses** | 3 yr; vibration and wash exposure make these an inspection item, not a fit-and-forget one |
| Dock contacts, both halves | 2,000 mating cycles ≈ 2.5 yr |
| Seals, glands, camera-window wipers, **marker and tag plates** | 12 months (tags are a cheap, high-value consumable and are replaced on any read-rate drop) |
| Battery pack | 3,000 cycles at 1.5–2 cycles/day ≈ 4.5–5 yr to 80% SoH |
| Disinfectant and consumables | Consumed per plant-cycle; consumption rate in 3.8 |

**Tyre and floor wear, stated rather than discovered in year 2.** On a wheeled base the wear pair is tyre-against-floor, and we deliberately put the wear in the tyre: a non-marking, moderately soft compound with a rounded shoulder wears faster than an aggressive hard one but does not cut film, does not polish concrete and does not rut soil. Expect visible tread loss in the first season on gravel and murram, and plan a tyre set per two seasons; expect, and measure, the **inverse** effect on the floor — the pilot reports rut depth on soil and sand and any film damage, monthly, with photographs, because that measurement is the one the client will judge this decision by. Pressure is checked daily (it is on the service line in 3.6) because ground pressure, flotation, film safety and odometry scale factor all move with it; a slow leak is a localisation fault before it is a mobility fault.

**Maintenance and service model.** MTBF target 120 h mission-affecting at pilot start, 500 h by end of Phase 3. MTTR target 2 h on-site for a field-replaceable module (**wheel module, FOC drive, leg jack**, camera head, tool), 24 h for a mast or pack. The hub-motor layout is deliberately modular here: a wheel module is four bolts and one connector, and a client Level-1 technician can change one. Preventive maintenance 1.5 h/week (clean, **tyre pressure and tread**, wheel-arch and underbody clear-out, **leg screw and bellows check**, chain and screw inspection, lubrication, dock contact-resistance check, marker and camera-window wipe, calibration check) plus 8 h/quarter plus 24 h/year. Service: next-business-day on site in the Pune–Nashik–Bengaluru–Hyderabad belt, 48 h elsewhere, remote-first diagnosis from the telemetry in Section 8. Training: two client technicians to Level 1 (clean, swap tools, **change a wheel, plug a puncture, recover a bogged robot with boards and puller**, re-align, clear faults) in a 3-day course; one to Level 2 (module replacement, calibration, localisation diagnostics) in 5 days; **nothing inside the battery pack or the arm is client-serviceable**.

**What drives the per-robot-hour burden, stated qualitatively.** The denominator is utilisation: 15.5 h/day × 330 d = **5,115 robot-hours/year, ~25,500 over a 5-year platform life**, so every hour lost to derating, turning or downtime raises the burden per useful hour. The contributing drivers, in descending order of weight: platform depreciation over that hour count; the service and support arrangement; wear parts (the table above — tyres, hub seals and leg jacks are the significant ones); electricity at ~0.60 kW average (slightly higher than a guided platform because rolling resistance on soil is higher); preventive-maintenance labour (1.5 h/week plus 8 h/quarter plus 24 h/year); and consumables. With the Phase 1 sensing payload of Section 5 the burden is modestly above the platform-only figure; fully equipped in Phase 3 — arms, tool changer and tool set as well — it is roughly double it. Against that, the client's side of the ledger loses an entire infrastructure line, which is the dominant effect.

The honest consequence: **one robot-hour would have to displace several worker-hours of output to stand on labour substitution alone, and in Phases 1 and 2 it will not — because in those phases the robot does no hands-on crop work at all.** What it releases in Phase 2 is **scouting, recording and decision time**: the hours an agronomist and a supervisor spend walking rows, writing observations and deciding what to do, which is the mechanism behind the 100+ acres per agronomist target rather than any reduction in crop-work headcount. Hands-on labour substitution — de-leafing, pruning, picking — begins only in **Phase 3**, and even then as a partial share with human picking retained for volume. This is precisely why the business case in Section 11 is built on agronomic gain — earlier detection, better decisions, reduced chemical use, data continuity, and the Phase 3 yield and grade effect measured against control bays — with hands-on labour substitution as the last contribution to arrive, not the first. We would rather put that in front of the client now than have them find it after signing. Commercial figures will be provided separately on request.

**Decommissioning and upgrade path.** Battery replacement at year 4–5; compute refresh at year 3 (module swapped, carrier retained); wheel modules refurbished or replaced at year 3–4; arms are the long-lived asset at a rated ~35,000 h. The client-owned residue at the end of the pilot is now modest and deliberately so: the **dock pad and power point, the network, the markers and tags, the hose protectors and cover plates, and any path levelling** — useful, cheap, and useful to the farm whether or not they proceed, rather than a large capitalised structure they would be stuck with. The robot itself is proposed on a pilot arrangement with a pre-agreed transfer of ownership at the end of the pilot (structures in Section 11), so a failed pilot does not leave them holding an unsupported machine. **The upgrade paths designed into this chassis**, in order of likelihood: the 4WS variant (Option D) if measured film damage or turn time justifies it; foam-filled wheels if punctures recur; the wider sand tyre if ground pressure or flotation disappoints; hot-swap packs if productive hours bind; and the tall mast if head work proves worth automating. All five are changes to this platform, not a different platform.

### 3.11 Open items for the site survey (asks from the client)

1. Dimensioned block layout: row pitch, row length, row count per block, path widths at the narrowest point in mature crop, and **turning space at each row head and at block ends** (the wheeled base needs ~1.5 m clear to pivot, or a multi-point manoeuvre and more time).
2. **A floor-surface map per block** — sand, soil, gravel/murram, tarpaulin or mulch film, woven ground cover, concrete — with film type and thickness where present, plus **penetrometer or loaded-trolley push-test readings on the softest block** and the locations of any chronically wet or ponding spots. This is the single most decision-relevant item on the list.
3. **Measured floor slope per row and per path** (needed for the 3.7 tilt baseline and the 3.3 traction check), and the location and height of every ramp, sill, step and threshold.
4. **The locations of every hose, cable and drip-lateral crossing** the robot would have to traverse, and of every open drain channel or grating, so the protector and cover-plate list in 3.10 is complete rather than indicative.
5. Gutter height and support-hoop spacing and foot positions, crop-wire height, door sill and ramp heights, and whether blocks are connected under cover and on what surface.
6. **The client's own yield curve** by crop and month for the last two seasons — this, not a Dutch benchmark, sizes the harvest share in 3.9.
7. **The farm area the single robot is expected to serve**, and the client's required coverage cadence per block — because that pair, read against the table in 3.9, is what decides whether one robot meets the brief or whether a second is wanted for cadence.
8. Available 230/415 V supply point near the head-house for the charger and the preferred dock location, existing earthing arrangement and electrode resistance, and DG/UPS behaviour during grid cuts.
9. Spray and fog schedule, products and label re-entry intervals; whether sulphur is vapourised and in what window; the existing between-block biosecurity protocol, **including whether footwear/wheel disinfection trays already exist at block entries**; and **the plant pathologist's sign-off on the disinfectant product and contact time** in 3.8.
10. Existing Wi-Fi infrastructure, cable routes above the crop wire, and whether we may mount APs on the gable and truss structure, and tags and marker plates on row-head posts.
11. Virus history for the site (ToBRFV/TMV/PepMV/TSWV incidence) — it determines whether the clean-to-dirty block scheduling of 3.8 suffices or whether a second, block-dedicated robot is a Phase 1 requirement.
12. Confirmation of which 0.2–0.5 ha block is offered for the pilot, **and permission to run a half-day traction and film-damage trial on the worst surface in it before the design is frozen** — half a day with a ballasted test rig closes more of the open estimates in this section than any amount of further analysis.
13. A nominated client engineering owner and a nominated agronomy owner, plus the two technicians to be trained (3.10).


## 4. Manipulation: arms, end-effectors & tool changer

Manipulation is the hardest and most technically demanding subsystem on this robot, and it is where most agritech pilots fail. Driving a wheeled platform down a soil, sand, gravel or film-covered path is a tractable problem with known engineering answers (Section 3); reaching into a dense tomato canopy, finding a cut point, cutting it without bruising the fruit or snapping the node, and doing so tens of thousands of times a week without spreading ToBRFV is not.

**Where this subsystem sits in the phase plan, stated once and applied throughout this section.** The robot that arrives in **Phase 1 has no arm and makes no plant contact**: it is a wheeled sensing platform (camera mast, RGB-D, thermal, multispectral, LiDAR navigation, mast micro-climate) working alongside the fixed bay sensors, and every per-plant number it produces — growth and head advance, leaf size and area, chlorophyll index, leaf temperature, stem diameter, fruit and flower count, disease and pest symptom triage — is derived from imaging, calibrated against the agronomist's own handheld instruments. Where a plant is virus-suspect, the robot flags and maps it and **a staff member takes the leaf sample**, guided by that flag. **Phase 2 still has no arm**: it sharpens the models on the client's own seasons of data, commits recall and false-alarm figures, adds growth/yield/disease-risk forecasts and climate and fertigation advice in approve-to-act mode, and is where one agronomist can oversee 100+ acres because the AI checks every plant and the agronomist reviews only the flagged ones. In parallel through Phase 2, **the arms, end-effectors, tool changer and the sterilisation validation gate in 4.8 are developed and trial-tested off-crop, on the bench or in a dedicated test bay**, so they are ready to enter the client's house. **Everything in this section that touches a plant — de-leafing, side-shoot and truss pruning, selective harvest, leaf-clip sensing, stem callipering, micro-spraying, pollination and robotic leaf-punch sampling — goes live in Phase 3**, each task only after it passes its own safety and plant-damage gate. Phase numbers quoted in the tables below follow that placement.

Everything in this section is derived from the **reference farm fixed in Section 2** and stated here so the arithmetic is auditable:

| Reference farm parameter (Section 2) | Value |
|---|---|
| Crop area, primary case | 1.00 ha (10,000 m²) high-wire tomato, cocopeat, drip fertigation |
| Stem density | 2.5 stems/m² → **25,000 stems** |
| Gutter pitch / gutter length / row length | 1.6 m / 6,250 m / 50 m → 125 gutter runs, 62 working paths |
| Clear path width / path surface | 0.90 m typical (0.80 m worst case) / soil, loose sand, gravel, tarpaulin or mulch film, concrete at the head-house |
| Row-head turning zones | one per path end, 62 paths → 124 pivot turns per whole-house pass |
| Peak weekly yield | 10 t/ha/week; mean fruit 140 g → **≈71,000 fruit ≈ 12,000 trusses/week** |
| De-leafing demand | 2.5 leaves/stem/week → **62,500 leaf removals/week** |
| Side-shoot demand | ≈1.0 shoot/stem/week → **25,000 removals/week** |
| Crop lowering | weekly, ≈0.25–0.35 m of stem laid down per stem per week |

Secondary cases: coloured capsicum (2.5–3.0 plants/m², 2 stems each) and cucumber (1.8–2.2 stems/m², high-wire or umbrella). Cut flowers (rose, gerbera) are a Phase-4 extension and are not dimensioned here.

### 4.1 Throughput model and what one robot delivers (the number everything else hangs off)

Nothing in this section means anything without a closed cycle-time budget. The table below decomposes measured/estimated cycle times. The bench figures are measurements on our own prototype bay, taken off-crop during the Phase-1/Phase-2 development programme; the Phase-3 on-crop figures are **engineering estimates** and carry ±30%. No arm time is consumed on the client's crop before Phase 3.

The platform is a wheeled, 4-wheel-drive skid-steer base (Section 3), so two terms in this budget are specific to that choice and are stated before the table rather than buried in it:

- **No rail, tram or path-transfer term exists.** There is no trolley to lift, no transfer carriage to wait for and no rail-to-rail hand-off anywhere in the cycle.
- **Row-head turning is a real wheeled cost and sits inside the drive column.** Skid-steer pivoting scrubs the surface and would tear tarpaulin or mulch film, so pivot turns happen only in the designated hard turning zones at the row heads (Section 3). At ≈25 s per turn and 124 turns per whole-house pass that is ≈0.9 h per pass, amortised over the units of work done on each path: **+0.1–0.3 s per unit** depending on task density. The totals below include it.
- **Working above ~1.5 m needs a stationary chassis.** Above that mast height the robot stops, deploys and levels its four stabiliser legs, then raises the mast (Section 3). Deploy plus stow is **8–12 s per stance**, amortised across every unit worked from that stance (typically 6–15 units on a high-canopy harvest or de-leaf stance, i.e. **+0.6–2.0 s per unit**). Low work (below ~1.5 m) is done with the legs stowed and is unaffected. This is the single largest wheeled-platform penalty in the budget and it is counted, not waved away.

**Cycle-time decomposition (tomato, mid-season canopy, per unit of work):**

| Task | Drive + row-head turns + stance (amortised) | Lift/axis | Approach | Action | Retract | Place/park | Tool change (amortised) | Sterilise (amortised) | **Total/unit** |
|---|---|---|---|---|---|---|---|---|---|
| Truss harvest (success) | 2.8 s | 1.0 s | 2.5 s | 3.0 s | 1.5 s | 2.5 s | 0.8 s | 1.2 s | **15.3 s** |
| Truss harvest (failed attempt) | – | 0.5 s | 2.5 s | 2.0 s | 1.5 s | – | – | 1.2 s | **7.7 s** |
| Mean per **harvested** truss at 80% per-attempt success (1.25 attempts) | | | | | | | | | **≈17 s** |
| Same, late-season dense canopy (×1.4) | | | | | | | | | **≈24 s** |
| Leaf removal, blade head | 1.8 s | 0.6 s | 1.5 s | 1.0 s | 1.0 s | – | 0.1 s | 1.0 s | **7.0 s** |
| Leaf removal, snap/twist head (no blade) | 1.8 s | 0.6 s | 1.5 s | 1.2 s | 1.0 s | – | 0.1 s | 0.0 s* | **6.2 s** |
| Side-shoot removal | 1.5 s | 0.4 s | 1.3 s | 0.8 s | 0.8 s | – | 0.1 s | 1.0 s | **5.9 s** |
| Arm-based close inspection (both leaf surfaces, 1 plant) | 2.2 s | 1.0 s | 2.0 s | 3.0 s | 1.5 s | – | 0.2 s | – | **≈10 s** |
| Leaf-clip sensor measurement | 2.2 s | 1.0 s | 2.0 s | 5.0 s | 1.5 s | – | 0.3 s | 0.5 s | **≈12.5 s** |
| Stem caliper (weekly, sentinel) | 2.2 s | 1.0 s | 2.0 s | 2.5 s | 1.5 s | – | 0.3 s | 0.5 s | **≈10 s** |
| Leaf-punch sample (suspect plant) | 3.2 s | 1.0 s | 2.5 s | 6.0 s | 1.5 s | 3.0 s | 0.5 s | 18 s | **≈35 s** |

\* the snap head still needs per-plant contact-surface treatment; it is simpler because there is no blade edge to pre-clean (4.5).

**Monitoring is split into two tiers, which is what makes nightly whole-house coverage physically possible with a single robot.** Tier 1 is the mast-sensor drive-by and needs no arm, so it is the whole of the monitoring product in Phases 1 and 2 and carries the ≥95 % coverage, earlier-detection and plant-identity targets on its own. Tier 2 and the sentinel contact measurements are arm work and therefore **begin in Phase 3**; until then the close-look function is served by higher-resolution mast imaging on flagged plants and by the agronomist visiting the plants the robot flags.

| Pass | Method | Coverage per robot-night | Whole-house revisit (one robot) |
|---|---|---|---|
| Tier 1 — drive-by | mast cameras + LiDAR + thermal, chassis rolling continuously at 0.25 m/s with the mast low and the stabiliser legs stowed, no arm motion: plant height, canopy LAI proxy, upper-surface RGB, thermal, fruit load estimate | 6,250 m of gutter in ≈6.9 h + 0.9 h row-head pivot turns (124 turns) + 0.5 h docking/charging = ≈8.3 h for **100% of stems** | **nightly** |
| Tier 2 — arm close inspection | underside macro, per-leaflet imaging, cut-point verification; above ~1.5 m from a stationary, leg-levelled stance | 8 productive h ÷ 10 s = **≈2,900 stems** | **every 8–9 nights** |
| Tier 2s — sentinels | fixed 2% set (500 stems), close inspection + clip sensor + weekly caliper | 500 stems in ≈1.4 h | **daily** |

The honest statement of coverage, for **one robot on the 1 ha reference farm with the Phase-3 toolset fitted**, is: **every stem is measured nightly at drive-by resolution; every stem gets a close, both-surfaces inspection every 8–9 days; sentinels daily; any stem flagged by Tier 1 or by the Farm Brain is promoted to a Tier-2 visit the same night.** Tier-1 and Tier-2 compete for the same robot-hours, so the Tier-2 interval is a scheduler parameter, not a fixed property of the machine: relaxing it to every 12–14 days is what frees the arm-hours for contact work in the mixes below.

**Farm-size scaling of the monitoring cycle (one robot, no fleet assumption).** Tier-1 cycle time scales with gutter length, which scales with area:

| Crop area | Gutter length | Tier-1 drive-by cycle, one robot | Tier-2 close-inspection cycle | Scheduling consequence |
|---|---|---|---|---|
| 0.5 ha | ≈3,100 m | nightly, ≈4.3 h — spare capacity for contact work | every 4–5 nights | full census, no stratification needed |
| 1.0 ha (reference) | 6,250 m | nightly, ≈8.3 h | every 8–9 nights | full Tier-1 census; Tier-2 risk-ordered |
| 2.0 ha | ≈12,500 m | **every 2 nights** (half the house per night) | every 16–18 nights, or stratified | Tier-1 becomes a 2-night rotation; Tier-2 moves to a **stratified sample** (sentinels + risk-weighted blocks) rather than a full census |
| 4.0 ha | ≈25,000 m | **every 3–4 nights** | stratified only | Tier-1 on a block rotation, Tier-2 by risk weighting; a second robot is the normal answer if the client wants the 1 ha cadence back |

**Single-robot scheduling: one continuous, event-driven, priority-scheduled rotation.** There is no fleet and no shift pattern. One robot runs a single queue, pre-empted in this fixed order:

1. **Event interrupts** — a suspected disease or virus hit from Tier 1 or the Farm Brain, an alarm, a fluid leak, a human-in-row event, a client-raised inspection request. These jump the queue and are served the same night, with the non-contact toolset if the block is under an open virus suspicion (4.6).
2. **Work tasks due** — de-leafing, side-shoot removal, sampling and harvest windows whose agronomic deadline is nearest, each gated by its operating window in 4.6 (dry canopy, RH, dewpoint, PAR). A task whose window is closed is not retried in a loop; it is deferred to the next window and the robot drops to the next queue level.
3. **Scouting rotation** — the Tier-1 drive-by census and the Tier-2/sentinel inspection rotation, filling every remaining hour so that the whole-farm imaging cycle above is met.

Because the three levels share one machine, the published cadence is always a *function of farm area and of how much contact work the client wants*, and both are stated together rather than one being quoted without the other.

**Contact-work demand vs. supply, per hectare per week:**

| Work | Units/week | s/unit | Arm-hours/week |
|---|---|---|---|
| Truss harvest, 100% substitution | 12,000 | 17–24 | 57–80 |
| De-leafing, 100% | 62,500 | 6.2–7.0 | 108–122 |
| Side-shoot removal, 100% | 25,000 | 5.9 | 41 |
| Tier-2 inspection (weekly census) + sentinels + sampling | ≈25,000 + 3,500 + 150 | – | 78–83 |
| **Total if all four tasks were taken to 100%** | | | **284–326 arm-h/week** |

Supply for **one robot**: contact window 12 h/day (4.6 operating windows) × 7 d = 84 robot-h; × 2 arms = 168 arm-h; × utilisation 0.62 (charging, docking at the single head-house dock, crate exchange, re-calibration, stabiliser-leg deploy/stow already counted inside cycle times, faults, aborts) = **104 arm-h/robot-week**. Tier-1 drive-by consumes robot time but almost no arm time, which is why it survives alongside contact work.

**The design commitment is that ONE robot serves the whole farm.** It follows arithmetically that one robot cannot also take all four contact tasks to 100% on 1 ha — 284–326 arm-h of demand against 104 arm-h of supply — so the honest question is not "how many robots per hectare" but **"what does the one robot do with its 104 arm-h, and in what order"**. The scheduler in 4.1 above answers that; the mixes below are the ones we will quote, and **all of them describe Phase 3**, because arm-hours on the client's crop do not exist before it. In Phases 1 and 2 the same machine spends its whole night on Tier-1 monitoring, which is why coverage there is a full nightly census with no trade-off to declare:

| Mix (one robot, 1 ha) | Allocation | Arm-h/week | Fits 104 arm-h? |
|---|---|---|---|
| **A — Phase 3 entry, monitoring-complete** | Tier-1 nightly census (robot-hours, ~0 arm-h) + Tier-2 every 8–9 d + sentinels daily + sampling (78–83) + de-leaf 20% (22–24) | 100–107 | **yes, at the top of the budget**; harvest and side-shoots stay with the crew |
| **B — Phase 3 mature, monitoring-led** | Tier-1 nightly + Tier-2 relaxed to every 12–14 d + sentinels + sampling (46–52) + de-leaf 40% (43–49) + harvest 10% (6–8) | 95–109 | yes |
| **C — Phase 3 mature, harvest-led** | Tier-1 nightly + Tier-2 every 12–14 d + sentinels + sampling (46–52) + de-leaf 15% (16–18) + harvest 45% (26–36) | 88–106 | yes |
| **D — all four tasks at 100%** | full Tier-2 census + 100% de-leaf + 100% harvest + 100% side-shoots | 284–326 | **no** — would need ≈2.7–3.1 robots' worth of arm-hours |

**This is the central commercial fact of the proposal and Section 11's commercial model is built on exactly these numbers.** One robot does not replace a harvest crew. It replaces the scouting and measurement function entirely — nightly, every plant, on a single machine — and that substitution is delivered in Phases 1 and 2 with no arm at all: what is released there is scouting, recording and decision time, culminating in Phase 2's target of one agronomist overseeing 100+ acres. From Phase 3 the robot additionally spends whatever arm-hours remain on a measurable, client-chosen share of de-leafing and harvest. That mix is a dial the client sets per season, not a fixed product spec, and the trade is explicit: more contact work means a longer Tier-2 inspection interval.

**What a second or third robot buys — and what it does not.** Additional robots are **optional throughput, never a requirement**. They are not needed for coverage, for navigation, for redundancy of the farm map or for the Farm Brain to function; one robot is a complete, self-sufficient system that docks at one head-house dock and serves the whole farm. Adding machines buys exactly three things:

- **Cadence.** A second robot roughly halves the Tier-2 close-inspection interval (every 8–9 d → every 4–5 d at mix A) or restores the 1 ha cadence on a 2 ha farm.
- **Contact-work share.** Each added robot adds ≈104 arm-h/week, so a second robot moves mix C's harvest share from ≈45% towards ≈85–90%, or lets de-leafing and harvest run at a high share simultaneously instead of trading against each other.
- **Availability during service.** With one robot, an arm swap or a coupler service is downtime on the whole farm (MTTR figures in 4.11); with two, scouting continues through it.

Nothing else changes: same base, same dock design (a second dock bay is added at the head-house), same tool rack, same maps, same software. The decision to add a machine is therefore a pure throughput/cadence decision the client can take after the pilot, and Section 11 prices it as an increment rather than as a condition of the system working at all. Commercial figures will be provided separately on request.

### 4.2 Why two arms — stated as a hypothesis with a kill criterion

A single arm forces a serial workflow: look, replan, approach, grasp, retract, look again. In a high-wire canopy the dominant harvest failure is occlusion, not gripping. Two arms let us separate roles:

- **Arm A — assist/perception.** Eye-in-hand depth/RGB head plus a soft retractor gripper: pushes a leaf aside (≤5 N), supports a truss so its 0.6–1.2 kg does not load the cut site, holds a leaf flat for macro capture, keeps the target in view from an angle the tool arm occupies.
- **Arm B — tool arm.** Quick-change coupler; cuts, clips, sprays, samples.

We put no number on what this is worth in harvest success, because we have no evidence to support one, and the second arm roughly doubles the hardware in the most demanding subsystem, doubles IP/maintenance exposure, adds dual-arm self-collision and planning risk, lets the assist arm occlude the camera or damage the plant it holds, and **doubles contaminated plant contacts per visit** (each assist grip is a vector event requiring its own disinfection — a +35% load on 4.5's consumables).

**Decision gate (Phase 2 bench programme, before the Phase-3 build is frozen):** A/B off-crop on our prototype bay or the client's dedicated test bay, same 300 tagged plants, randomised order, single-arm vs assist+tool. Metric: *reach rate* and *per-attempt success* (4.9 KPI chain), plus cycle time and per-plant contact count. **Kill criterion: if assist+tool gains <6 percentage points of net harvested fraction, we ship the single-arm configuration** and put the freed resources into reach, stiffness, tool performance and reliability on the one robot — which the single-robot arm-hour budget in 4.1 says is worth more than a second arm that doubles complexity for a marginal share of a fixed 104 arm-h. (Adding a second *machine* remains an optional throughput step the client may take later; it is not a consequence of this gate and nothing in the design depends on it.) The single-arm fallback is a design deliverable of the Phase-2 bench programme, not an afterthought: it uses a tool-integrated leaf-sweep paddle and a passive truss cradle on the tool head.

Both arms mount on the vertical mast carriage (Section 3, 0.3–4.0 m working height) plus a short horizontal linear axis (±0.25 m, ball-screw, ≈0.4 m/s) per arm, fitted on the Phase-3 machine and proven on the Phase-2 bench. The axis is not cosmetic: it keeps the arm inside its good manipulability region instead of at full stretch, which is where both stiffness and the payload rating collapse (4.4).

On a wheeled base the mast height also sets the stability mode, and the manipulation subsystem inherits two hard interlocks from Section 3: **the chassis only drives with the mast below ~1.5 m** (above that, only slow creep is permitted), and **all arm work above ~1.5 m is done stationary, with the four electric stabiliser legs deployed and the chassis IMU-levelled so the tyres are unloaded**. The practical consequence for manipulation is that the planner batches work by *stance*: all targets reachable from one leg-down stance (typically 6–15 trusses or 10–25 leaves within the ±0.25 m linear-axis travel and the arm's 0.80–1.00 m reach) are planned and executed together before the legs stow and the robot moves on. Stance planning, not raw cycle time, is what keeps the deploy/stow penalty in 4.1 small, and the tip-over check (worst-case arm extension + slope + soft ground) is a Section 3 safety-controller function that this subsystem must publish its worst-case reach poses into.

### 4.3 Arm selection

Derived requirements: reach **0.80–1.00 m**; **continuous** payload ≥ 3.5 kg at 0.8 m extension with the CoG offsets in 4.4; repeatability ≤ ±0.2 mm (not the binding constraint — the perception+calibration error budget in 4.8 is); 6 or 7 DoF; wrist F/T sensing or ≥ 500 Hz joint-torque/current feedback; production-grade ROS 2 driver; field-serviceable in India.

Specs below are from manufacturer datasheets current at time of writing and are **to be re-verified against the datasheet revisions listed in the proposal's reference annex before design freeze**; we have deliberately not quoted continuous mid-range ratings that are not published, and those cells say so.

| Candidate | DoF | Reach | Payload (peak, at flange) | Continuous at 0.8 m ext. | Notes |
|---|---|---|---|---|---|
| Universal Robots UR5e class | 6 | 850 mm | 5.0 kg | derated by CoG chart; **to be confirmed from the published payload-vs-CoG curves** | Best ecosystem, mature ROS 2 driver, integrated F/T, certified safety functions (see 4.7 for why that is not sufficient here), IP54 |
| Doosan A0509 class | 6 | 900 mm | **5.0 kg** (M0609 is the 6 kg / 900 mm model) | as above; A-series is **IP54** — IP66 is an H-series/other-series claim, not this model | Good stiffness for its class; verify the exact IP rating in writing before design freeze |
| UFactory xArm 6 / xArm 7 class | 6/7 | 700 mm | 5.0 / 3.5 kg peak | materially lower; publishes no CoG chart we trust | Fastest to iterate with; reach is marginal → must pair with linear axis; IP54 at best |
| Kinova Gen3 class (7 DoF) | 7 | 902 mm | 4.0 kg **peak**; continuous mid-range materially lower | low | 7-DoF redundancy genuinely helps in foliage, but research-grade support and a peak-only payload figure make it **unsuitable as a production tool arm**; bench research seat only, during the Phase-2 development programme |
| Elephant myCobot Pro 630 class | 6 | 630 mm | 2 kg | – | Lab bench only; payload and stiffness insufficient for cutting |

**Recommendation.** For the off-crop bench and test-bay work that runs through Phases 1–2: **xArm 6 ×2** + linear axes (fastest iteration). For the Phase-3 machine that works the client's crop: **UR5e or Doosan A0509 class as the tool arm**, xArm on the assist arm. The tool arm does the force-controlled, safety-relevant work and needs the better F/T path, documented safety functions and field-serviceability. Selection is confirmed only after the mass/moment table in 4.4 is checked against each candidate's published payload-vs-CoG chart; mass alone does not size this arm. MTBF/MTTR and the spare-arm strategy are in 4.11.

**IP and environment — the honest plan.** Polyhouses in India run 70–95% RH, 18–45 °C, morning condensation, drip leakage and sulphur/pesticide residues. No collaborative arm on the market is greenhouse-rated. We do not use a pressurised bellows sleeve: a sleeve pressurises the sleeve, not the joint cavity; 2–5 mbar is negligible against any real leak path; forcing air into an OEM arm voids warranty; and a sleeve adds exactly the snag hazard a canopy punishes. Instead we **accept IP54 and design the duty cycle around it**:

- Hard interlock: no arm motion unless **dewpoint margin ≥ 2.0 K** at the arm housing (on-arm RH/T sensor + fixed network, Section 5). Below that the robot runs Tier-1 drive-by only.
- **Heated, dehumidified dock** (Section 3): arm parked warm, 35–40% RH, forced-dry 10 min after any wet-canopy excursion. Condition monitoring is by internal humidity and leakage current rather than by a weekly insulation-resistance self-test, which cannot be run on an energised arm without an isolation scheme.
- Splash protection only where it does not snag: a rigid shoulder/elbow shroud with downward drip edges, conformal-coated breakout boards, connectors on the underside with drip loops.
- Joint seals and dress-pack harnesses are **consumables** (12–18 months) covered by the service plan (Section 11).
- Health trending: joint friction and backlash estimated from current/torque signatures per shift-equivalent (robot-hours), logged to Section 9.

If the Phase-2 bench programme or in-house Phase-3 running shows condensation is the dominant failure mode, the option is a **custom sealed joint design or an OEM-agreed sealed variant with a stated leak rate and desiccant regeneration duty** — a funded engineering change, not a sleeve.

### 4.4 Mass, CoG and wrist-moment budget

| Tool (4.5) | Tool mass | + changer pair | + dress pack at flange | Payload held | **Total** | CoG offset from flange (x/y/z, mm) | **Wrist moment, static** | Dynamic (0.5 m/s², approach) |
|---|---|---|---|---|---|---|---|---|
| a1 Truss harvester | 1.70 kg | 0.45 kg | 0.20 kg | 1.20 kg truss | **3.55 kg** | 15 / 10 / 165 | **5.7 N·m** | 6.3 N·m |
| a2 Capsicum harvester | 1.75 kg | 0.45 | 0.20 | 0.25 kg | **2.65 kg** | 20 / 10 / 150 | 3.9 N·m | 4.3 N·m |
| a3 Cucumber cradle | 1.90 kg | 0.45 | 0.20 | 0.55 kg | **3.10 kg** | 10 / 15 / 180 | 5.5 N·m | 6.0 N·m |
| b De-leaf head (blade or snap) | 1.35 kg | 0.45 | 0.20 | – | **2.00 kg** | 25 / 5 / 140 | 2.7 N·m | 3.0 N·m |
| c Leaf-clip sensor | 0.60 kg | 0.45 | 0.20 | – | **1.25 kg** | 10 / 5 / 120 | 1.5 N·m | 1.6 N·m |
| d Stem caliper | 0.50 kg | 0.45 | 0.20 | – | **1.15 kg** | 10 / 5 / 110 | 1.2 N·m | 1.3 N·m |
| e1 Survey imaging head | 0.85 kg | 0.45 | 0.20 | – | **1.50 kg** | 30 / 10 / 130 | 1.9 N·m | 2.1 N·m |
| e2 Macro head (long barrel) | 1.15 kg | 0.45 | 0.20 | – | **1.80 kg** | 40 / 10 / 215 | **3.8 N·m** | 4.2 N·m |
| f Micro-sprayer (full cartridge) | 1.10 kg | 0.45 | 0.20 | – | **1.75 kg** | 35 / 10 / 160 | 2.7 N·m | 3.0 N·m |
| g Pollination vibrator | 0.40 kg | 0.45 | 0.20 | – | **1.05 kg** | 10 / 5 / 125 | 1.3 N·m | 1.4 N·m |
| h Leaf-punch sampler + 24-tube carousel | 1.30 kg | 0.45 | 0.20 | – | **1.95 kg** | 55 / 15 / 170 | **3.2 N·m** | 3.5 N·m |
| Assist retractor gripper | 0.75 kg | 0.45 | 0.20 | 1.2 kg truss | **2.40 kg** | 15 / 10 / 145 | 3.4 N·m | 3.7 N·m |

Worst case is **a1 carrying a full truss: 3.55 kg at a 165 mm CoG offset, 6.3 N·m dynamic**, in a near-full-extension pose. On every candidate arm's published payload-vs-CoG chart that is close to the limit at 0.8 m extension, which is why: (i) the linear axis is mandatory on the Phase-3 machine so the arm works at ≤0.65 m extension where the chart is kinder; (ii) **the assist arm, not the tool arm, carries truss weight during the cut**; (iii) a1 carries the vacuum generator and cutter supply on the chassis rather than on the tool, which holds its CoG offset at 165 mm; (iv) arm selection is finalised against the published payload-vs-CoG charts, not against mass. If no candidate clears 6.3 N·m continuous at the required pose, the fallback is single-fruit picking only on tomato (payload 0.18 kg) with truss picking deferred to a chassis-mounted truss catcher.

### 4.5 End-effector set

The whole tool set below is **Phase 3** on the client's crop: there is no arm, and therefore no end-effector, on the Phase-1 or Phase-2 machine. Each tool is designed in Phase 1, built and trial-tested off-crop through Phase 2 (bench or dedicated test bay, including the 4.8 sterilisation gate), and enabled on the crop one task at a time in Phase 3 as it passes its own safety and plant-damage gate. The "Phase live on crop" column records that, not the development order.

| # | Tool | Crops / task | Actuation & sensing | Mass | Cycle (4.1) | Phase live on crop |
|---|---|---|---|---|---|---|
| a1 | Truss / single-fruit harvester | tomato | ø20 mm **bellows/foam suction cup** at 25 kPa Δp + 2 compliant cage fingers + peduncle cutter (hardened shear **or** nichrome cauterising loop) + eye-in-hand D405 + wrist F/T | 1.70 kg | 14 s truss | 3 |
| a2 | Capsicum harvester | coloured capsicum | 3-finger **body cage** (no shoulder vacuum) + peduncle shear, cut leaves client-spec stalk length, **zero pull on the node** | 1.75 kg | 10–14 s | 3 |
| a3 | Cucumber harvester | cucumber | soft pneumatic 2-jaw cradle (≤8 kPa) + pedicel shear, short pedicel; fruit laid, never dropped | 1.90 kg | 9–12 s | 3 |
| b | De-leaf / side-shoot head | all vine crops | **primary: snap/twist roller pair** (flush petiole removal, no stub, no blade); **secondary: electric shear** 250–400 N with **counter-grip jaw** so the reaction is taken by the tool, not the stem; sweep paddle; pinch roller for shoots | 1.35 kg | 5.2–6.0 s | 3 |
| c | Leaf-clip sensor tool | all | ≤75 µm Type-T fine-wire TC, clip thermal mass <2 g, contact ≤0.3 N, **shielded air-reference TC**, Apogee SI-411-class narrow-FOV IR cross-check, 650/940 nm transmittance chlorophyll index, leaf-wetness electrode | 0.60 kg | 11.5 s | 3 |
| d | Stem caliper | tomato, capsicum | parallel jaws, linear encoder, closing force limited to **1.0 N** (a force, not a torque), jaw-height servo referenced to the head | 0.50 kg | 9 s | 3 |
| e1 | Survey imaging head | all, both leaf surfaces | 20 MP global shutter, **FOV 150 × 100 mm, GSD 27 µm/px, lens-limited resolution ≈60 µm → min. reliably detected object ≈0.25–0.30 mm**, f/8, DoF ≈8 mm, CRI>90 ring light, cross-polariser, motorised 180° wrist flip | 0.85 kg | 3 s/frame set | 3 |
| e2 | Macro/fluorescence head | flagged spots only | **FOV 24 × 16 mm, mag 0.47×, GSD 5 µm/px, f/11 → DoF ≈1.5 mm**, 365 nm excitation + **450 nm longpass barrier filter**, dark-hood; leaf held flat by assist arm | 1.15 kg | 6–9 s/spot | 3 |
| f | Micro-sprayer | spot treatment | 12 V diaphragm pump, 0.2–0.6 ml/shot, shrouded cone nozzle, 250 ml **sealed** cartridge, line-flush port, bunded tray | 1.10 kg | 2–3 s | 3 |
| g | Pollination vibrator | tomato | brushless eccentric, frequency/burst **set by a parameter sweep: bench sweep in Phase 2, confirmed on the client's variety in Phase 3**, soft pad applied to the **truss rachis and support wire**, not the long peduncle | 0.40 kg | 1.5–3 s | 3 |
| h | Leaf-punch sampler | virus/pathogen lab confirmation | 4 × 6 mm punches (≈20–25 mg FW) into a barcoded 2 ml tube **pre-charged with the lab's RNA-stabilising/extraction buffer**, 24-tube **actively cooled (≤8 °C) carousel with logged temperature**, resistive dry-heat punch sterilisation | 1.30 kg | 34 s | 3 |

**Detachment point, per crop, taken from the client's own packhouse spec — not from us:**

| Crop | Detachment point | Stub spec | Prohibited |
|---|---|---|---|
| Tomato, single fruit | **abscission knuckle**, calyx attached | **≤5 mm** | cutting 8–15 mm above the calyx — that stub punctures neighbours in the crate |
| Tomato, truss | cut on the **rachis** above the top knuckle; assist arm supports truss mass | per packhouse | tearing the rachis from the stem |
| Capsicum | **cut the peduncle** at the client's stalk length; grip the fruit body | per packhouse | any pull-off. Pepper nodes are brittle; a pull snaps the fork and costs several future fruit |
| Cucumber | **cut the pedicel short** | ≤10 mm | pulling; dropping |

**Force and pressure budgets — three separate limits, not one.** Tool-to-fruit holding force, net force transmitted to the plant and the F/T abort threshold are specified independently, because conflating them produces limits that contradict each other.

| Limit | Tomato truss | Tomato single | Capsicum | Cucumber | Basis |
|---|---|---|---|---|---|
| (i) Tool-to-fruit holding force | 14 N (cradle + fingers; cup assists only) | **7.9 N** (ø20 mm bellows cup at 25 kPa) = 4.4× fruit weight | 12 N (cage) | 10 N (cradle) | ≥3× fruit weight incl. 0.5 g acceleration margin; sized to *just exceed* need |
| (ii) **Net force transmitted to the plant** at peduncle/node | **≤0.35 × measured 5th-percentile crop-specific yield force** | same | same | same | measured **by hand, by our team, in Phase 1** on the client's own crop (no robot contact is involved in the measurement): tomato knuckle abscission force, tomato rachis yield, capsicum node break, cucumber pedicel shear, ≥60 samples per crop per season stage. **We will not quote a number before measuring it**; literature ranges are too variety- and turgor-dependent to design against |
| (iii) F/T abort threshold | limit (ii) + 1.5 N, with **tool + payload gravity and dynamics compensated** in the arm frame | | | | gravity compensation is what stops the threshold tripping on truss weight alone |
| Contact pressure budget | cup **≤25 kPa for ≤3 s** over ≥300 mm² bellows contact; fingers **≤15 kPa** over ≥300 mm²/finger; cradle **≤8 kPa** | | | | the suction cup is the highest-pressure fruit contact on the tool and is carried in the damage budget. Vacuum-cup rings are a known latent-bruise pattern on warm, soft tomato |
| Verification | destructive bruise audit weekly through the Phase-3 harvest pilot: **n=100 robot-picked vs n=100 hand-picked, assessed at 24 h and 72 h post-harvest**, blind to picker | | | | 4.9 |
| Assist gripper | leaf hold ≤5 N, truss cradle ≤15 N distributed, no point contact >10 kPa | | | | |

**Vacuum generation.** A venturi ejector at 6 bar draws 50–100 Nl/min, i.e. ≈350–700 W of compressor shaft power on a battery robot — an unbudgeted load we will not carry. We specify an **electric rotary-vane/diaphragm vacuum pump: 25–40 kPa, 6–10 Nl/min, 60–90 W, with a 0.5 l reservoir and a check valve so the cup holds through a power dip** (4.10).

**Cauterising loop power, derived not invented.** A ø0.5 mm nichrome loop, 25 mm active length, to 400 °C: steady-state loss ≈18–25 W; heat-up in 0.4 s needs ≈120–180 W peak. Supplying ≥10 A at 48 V (480 W) through the changer would exceed typical quick-change per-contact ratings and is some twenty times more than the loop needs. We run the loop from a **tool-side 30 F supercapacitor bank charged at ≤3 A through the coupler**, average draw <25 W at the planned duty cycle, peak current never crossing the coupler.

**Tool self-cleaning.** Tomato trichome resin, sap and fruit juice foul cups, jaws, clip electrodes and lenses within tens of cycles. Each tool carries a wiper/scraper for its working surface; lenses have a shielded hood plus a per-pass **sharpness and contamination self-check** (imaging a resolution/greyscale patch on the TCP check plate, 4.8) that fails the tool to the rack before it produces bad data or bad cuts. Cup leak-down rate and clip-electrode impedance are logged per cycle as fouling proxies.

### 4.6 Tool configuration, rack and operating windows

The rack, the job configurations and every contact row in the window table below describe the **Phase-3** machine. The Phase-1 and Phase-2 robot carries no arm, no tool rack and no fluids: its configuration is the sensor mast alone, and the only row of the window table that applies to it is the Tier-1 drive-by line, which is why it can work any hour and any canopy condition.

**Tool rack:** 8 slots on the chassis flank, **envelope 0.34 m wide × 0.62 m high × 0.70 m long**, carried *inside* the Section 3 chassis envelope (0.65–0.75 m wide) rather than projecting beyond it, so the loaded machine still clears a 0.90 m path with ≈0.08–0.13 m per side and remains driveable down the 0.80 m worst-case path; rack mass fully loaded 22 kg at 0.18 m lateral offset from the chassis centreline, mounted low and counterweighted per Section 3's CoG and tip-over budget — on a wheeled base an off-centre 22 kg is a stability term, not just a packaging one, and it is declared into the stabiliser-leg load case. Each slot is a bunded drip tray with a UV-C array and a dry-air purge. **Ten tools plus the assist gripper do not fit 8 slots**, so the fit is by job, not by wish:

| Job configuration | Tools fitted | Slots used | Tools left at depot |
|---|---|---|---|
| Night monitoring (all crops) | e1, e2, c, d, assist gripper | 5 | harvesters, b, f, g, h |
| Tomato harvest + de-leaf day | a1, b, e1, assist gripper (+a1 spare head) | 5 | a2, a3, c, d, f, g, h |
| Capsicum harvest day | a2, b, e1, assist gripper | 4 | – |
| Cucumber harvest day | a3, b, e1, assist gripper | 4 | – |
| Scouting + intervention day | e1, e2, f, h, c, assist gripper | 6 | harvesters, b |
| Pollination window | g, e1, assist gripper | 3 | – |
| Quarantine or suspect-virus zone | **non-contact only: e1, e2 and the assist gripper. No cutting, harvesting or contact-sensing tool may enter a block with an open virus suspicion** — hard interlock per §1.4, §7.6 and §9.4. A dedicated zone-resident a1′/b′/h′ set exists **only** for a *confirmed, established* outbreak under §2.11 Track B, enabled per block in writing by the client's plant-health owner | 3 | – |

Permanent residents: e1, assist gripper. Depot-swapped at the dock in ≤4 min by one operator, logged by tool serial.

**Operating windows — this is where the 24/7 claim gets stated honestly.** Working a wet canopy with blades is the classic mechanical spread route for *Botrytis cinerea*, bacterial canker and the mechanically transmitted viruses this section is otherwise careful about; and tomato pollen is not shed at high RH, so a night pollination pass is useless. Every task is gated by the fixed network in Section 5 (leaf-wetness sensors per compartment, dewpoint margin, RH, PAR) and by the robot's own on-arm RH/T.

| Task | Allowed window | Gating sensor / rule | Behaviour outside the window |
|---|---|---|---|
| Tier-1 drive-by imaging, LiDAR, thermal, height | **any time**, incl. wet canopy (non-contact) | arm dewpoint margin ≥2.0 K for arm motion only | runs — this is the night backbone |
| Tier-2 arm imaging (e1/e2) | leaf wetness = dry **or** light dew with no cutting | leaf-wetness sensor, dewpoint margin ≥1.0 K | defer to next dry hour |
| Leaf-clip sensor (c), caliper (d) | dry leaf; thermal measurements best pre-dawn and solar noon | leaf wetness dry | defer |
| **De-leafing, side-shoots, all cutting (b)** | **dry canopy only: leaf wetness dry for ≥60 min, RH ≤85%, dewpoint margin ≥2 K** | leaf wetness + RH; hard interlock | tool energy isolated; robot switches to monitoring |
| Harvest (a1/a2/a3) | dry fruit surface; RH ≤88%; fruit temp ≤30 °C to limit bruise | leaf wetness + fruit IR temp | defer |
| **Pollination (g)** | **RH 50–70%, typically 10:00–15:00, every 2–3 days per flowering truss** (not weekly) | RH + PAR + flowering-rate model (Section 7) | no value; skip |
| Spot spraying (f) | dry leaf, low air movement, outside re-entry/PHI windows | leaf wetness + Section 9 scheduler | skip |
| Leaf-punch sampling (h) | dry leaf; before 10:00 for best RNA integrity | leaf wetness + carousel temp | skip |

**Benefit:** continuous non-contact monitoring 24/7 (which humans genuinely cannot do), available from Phase 1, plus, from Phase 3, **extended — not unlimited — contact-work hours**: typically 12 h/day of cutting/harvest window in an Indian polyhouse, versus 8 h for a crew, with no shift changeover, no break coordination and no overtime structure. That is the claim we will defend; "zero manual work, zero time limits" is not.

### 4.7 Safety engineering

The arms stop being "collaborative" the moment a 400 °C wire, a 250–400 N shear, a 254 nm UV-C array or a pesticide nozzle is attached. Power-and-force-limiting under ISO/TS 15066 does not cover a hazardous end-effector: a cut or burn hazard is not a force-limitable contact. **This machine is a safeguarded machine with a restricted collaborative mode, and we will certify it as such.**

| Element | Approach |
|---|---|
| Risk assessment | **EN ISO 12100** hazard identification and risk reduction, documented per tool and per mode; ISO 14121 methodology; updated at each phase gate |
| Robot standards | **ISO 10218-1/-2** for the integrated cell; **ISO/TS 15066** applied **only to non-hazardous modes** (imaging, clip sensor, caliper, pollination pad) with measured force/pressure data |
| Agricultural machine | **ISO 18497** (highly automated agricultural machinery) for the autonomous-mobility aspects; EN 1553/EN ISO 4254-1 as applicable; Machinery Regulation (EU) 2023/1230 route for export units |
| Tool energy isolation | **ISO 13849 PL d / Cat 3**, dual-channel, for: hot-wire supply, shear motor drive, spray pump and valve, UV-C lamps. Two independent contactors + feedback; a single fault cannot energise a hazardous tool |
| Human-in-row detection | safety-rated laser scanners from Section 3 + thermal presence check; **any human detected in the row forces `TOOL_DISABLED_REDUCED_SPEED`: all hazardous tool energy isolated, speed ≤250 mm/s, arms to a retracted pose** — the robot keeps monitoring but cannot cut |
| Speed & separation monitoring | safety-rated SSM per ISO/TS 15066 §5.5.4 for non-hazardous modes only |
| E-stop | dual-channel, cat-0 for tool energy and cat-1 for drives; stations at both chassis ends, at the dock, and a wireless pendant for the crew |
| UV-C | lamps interlocked to the closed rack slot; no emission with any slot open; dosimetry logged |
| Hot tools | guarded loop, thermal sensor on the tool, auto-isolation on timeout, >60 °C surfaces shrouded, "hot tool" indicator, **cannot energise while any fluid line is open or the fluid tray level sensor reads a leak** |
| LOTO | documented lockout/tagout for rack service, fluid cartridge change and arm maintenance; keyed isolation at the chassis |
| Fire | **the open flame option is deleted. The 70% ethanol dip well is deleted.** No flammable liquid is carried. All fluids (hypochlorite solution, water/surfactant pre-clean, approved disinfectant, spray products as per label) are non-flammable, in sealed level-sensed cartridges with bunded trays and leak detection; dry crop-debris accumulation on the chassis is a documented daily-check item; fire risk assessment and a fluid flammability-class register are deliverables |
| Conformity | Phase-3 unit assessed with a notified body / accredited test house for the Machinery Regulation route (we will name the body at contract signature); Indian deployment per BIS/CE-equivalent declaration, with the client's EHS team as a named reviewer |

### 4.8 Biosecurity at the tool level, and its validation gate

ToBRFV, PepMV and CGMMV are mechanically transmitted and exceptionally stable. **A cutting robot is the most efficient disease vector you can put in a greenhouse.** The reference farm implies ≈62,500 leaf-removal contacts and ≈12,000 harvest cut contacts per hectare per week; a single contaminated blade can touch thousands of plants before anyone notices.

Chemistry selection: Virkon S / peroxygen and quat chemistries are **not** reliably virucidal against tobamoviruses and have no place in the ToBRFV protocol; 70% ethanol is essentially ineffective against tobamoviruses and is excluded (also for fire reasons); a wipe of a second or two is far below any validated contact time. Dry-heat blade sterilisation is the **primary** per-plant method, consistent with §3.8 and §9.4.1, because, as §11.6 shows arithmetically, no chemistry fits a per-plant cycle. Dry heat and flooded chemistry are carried as **parallel candidates into this single validation gate**, at a specification of **≥250 °C for ≥3 s at the coldest measured point on the contact surface, two-channel temperature confirmed**. The two known failure mechanisms are what the gate must disprove, not grounds for pre-emptive rejection: **carbonised sap insulating virus from the hot surface, and edge-only heating leaving the jaw flanks and hinge cold.** If neither candidate passes, the blade-free snap/twist head becomes the only permitted de-leaf tool and blade harvesting is deferred; UV-C specified as a *time* rather than a *dose*, into a bladed jaw that shadows itself, is not a control.

**Protocol (three tiers):**

| Tier | Steps | Contact time | Where |
|---|---|---|---|
| Per plant | (1) mechanical **pre-clean**: scraper + water/surfactant jet removes sap film (this step is non-negotiable; chemistry does not work through sap); (2) flooded application of **sodium hypochlorite at ≥10,000 ppm free chlorine**, or a disinfectant whose **label carries a specific tobamovirus claim** (product to be selected with the client's pathologist from currently registered products; we will not name a product whose claim we have not read); (3) rinse/dry | **≥60 s wetted, per label** — this is why it cannot hide entirely inside arm travel | on-tool, fluid fed from a sealed chassis cartridge |
| Per plant, blade-free alternative | **snap/twist de-leaf head**: no cut edge, flush petiole removal; surfaces still pre-cleaned and disinfected but the sap-on-edge transfer path is removed | as above | preferred primary for task (b) |
| Per row / per task | rack park: pre-clean, full immersion in the validated chemistry at label contact time, forced-air dry, then **UV-C as an adjunct: ≥100 mJ/cm² at the worst-case shadowed point** (measured with a mapping dosimeter on the actual jaw geometry, lamp output derated to 70% end-of-life) | 2–6 min, hidden behind other work | rack slot |
| Zoning | Farm Brain sequences clean → suspect, never the reverse; a suspect zone gets a **dedicated tool set that does not leave the zone until lab results return** (Section 9) | – | scheduler |

**The 60 s per-plant contact time changes the throughput model**, and 4.1's cycle times reflect it: it is why per-plant disinfection is amortised across a *dwell overlap* (the tool is disinfected on the next plant's approach, with a mechanically interlocked shield so a wet blade never touches tissue) rather than claimed as free. Where overlap is impossible, de-leafing is sequenced **block-wise with the snap head** and the blade reserved for tasks where a cut is unavoidable.

**Validation gate — a hard Phase-2/Phase-3 boundary condition.** The gate is run on the bench during Phase 2, while the arms and tools are still off-crop, and passing it is a precondition for Phase 3. Before any cutting tool touches a second plant in the client's house:

1. **Carrier tests on the actual blade and jaw geometry**, spiked with infective sap from the client's own isolates (ToBRFV, PepMV, CGMMV as applicable), at the design contact times, including a worst-case "sap-loaded, not pre-cleaned" arm.
2. Readout by **bioassay on indicator host plus RT-PCR**, with the pathologist's agreed interpretation of Ct-vs-infectivity (RT-PCR alone does not prove inactivation).
3. Acceptance: ≥4 log reduction in infectivity with no transmission in the bioassay arm, n≥20 per condition.
4. Negative/positive controls per run; protocol, raw data and sign-off co-owned with **the client's plant pathologist**, who holds veto.
5. **Until validated, a cutting tool is assumed to be a vector** and is scheduled accordingly: one block per tool set, tool sets quarantined between blocks, and no cutting at all in a compartment with an open virus investigation.
6. Every sterilisation event logged with tool serial, method, fluid batch, measured contact time, blade thermocouple trace, UV lamp-hours and fluid level. This log is the auditable artefact the client's biosecurity SOP is built on.

**De-leafing, ranked by risk.** De-leafing is not a low-risk automation target on the argument that a wrong cut costs one leaf and not one fruit. Agronomically it is the **highest-volume and highest-vector-risk operation on the machine** — it touches every plant every few days and creates an open wound in a 90% RH house. Leaving a petiole stub is a direct *Botrytis* stem-canker route, which is exactly why skilled crews snap the petiole flush. Therefore: **snap/twist is primary, blade is fallback, maximum residual stub 3 mm, per-plant disinfection is a hard gate not an optimisation, and wound-to-Botrytis incidence is a Phase-3 pilot KPI from the first de-leafing block onwards** (4.9). Where the shear is used, the counter-grip jaw must close first or the 250–400 N reaction is taken by the plant stem.

**Sampling tool — and how sampling works before it exists.** In Phases 1 and 2 the robot does not sample: it flags and maps the suspect plant, and **a staff member takes the leaf sample by hand**, guided by that flag, under the same tissue-selection, cooling, pooling and time-to-lab rules set out here. The robotic punch below replaces that manual step only in Phase 3, after the 4.8 gate. A single 6 mm punch is ≈3–6 mg FW — below what ELISA and most lab RT-PCR/RT-LAMP workflows expect. Specification: **4 punches ≈20–25 mg FW** (raised to the assay's stated requirement after the lab confirms), into tubes **pre-charged with the lab's buffer or an RNA-stabilising medium**, cooled carousel ≤8 °C with a logged temperature trace, **maximum 6 h to lab**, tissue-selection rule set by the pathologist (ToBRFV titre varies strongly with tissue age — young symptomatic leaf, not old), a declared **pooling scheme (max 5 plants/pool) with its dilution penalty stated**, punch dry-heat sterilisation between samples with a cross-contamination control, and **one negative-control tube per carousel**. No virus call is ever closed on imagery alone (Section 6).

### 4.9 Perception interfaces, calibration, motion planning and thin structures

**Interface from Section 6 to the manipulator** (contract, per target, in the robot base frame, latency ≤120 ms from capture):

| Field | Type / unit | Requirement |
|---|---|---|
| `target_id`, `plant_id`, `site_id` | stable IDs | survives crop lowering (see below) |
| `pose` | 6-DoF, mm / deg | positional 1σ ≤ 4 mm, orientation 1σ ≤ 8° |
| `cut_point` | 3-D point + approach cone | 1σ ≤ 3 mm along the peduncle axis |
| `semantic_class` | enum (fruit, truss, rachis, petiole, side-shoot, main stem, support wire, clip, dropper, gutter, irrigation line, hook, unknown) | main stem / wire / clip recall ≥0.995 (keep-out classes) |
| `ripeness` / `grade_class` | enum + scalar | with calibration date |
| `confidence`, `covariance` | 0–1, 3×3 mm² | used by 4.10 abort logic |
| `frame_id`, `capture_timestamp` | TF frame, PTP time | ≤2 ms clock error |
| `occlusion_map` | voxel/mask | drives assist-arm retraction plan |

**Interface from Section 7 to the manipulator** (task contract): `tool_id`, `plant_id`, `site_id`, `action`, crop-specific force limits (i)/(ii)/(iii), contact-pressure cap, allowed operating window and its gating sensor reading, required **sterilisation state and its validity timestamp**, zone/quarantine class, re-entry/PHI clearance, priority and deadline, and the abort policy.

**Plant and measurement-site identity across crop lowering.** In high-wire tomato and cucumber the stems are lowered and leaned weekly: a given plant's head translates metres along the row over a season, the lower canopy becomes bare lowered stem (there are **no leaves "in the bottom 40 cm"** — the de-leaf band moves with the crop), and re-finding the same internode is a genuinely hard association problem. Our approach: (i) **physical identity** — an RFID or QR clip fitted at the gutter/base position, which does not move, plus a second clip placed on the stem at the sentinel measurement site and re-read each visit; (ii) **geometric identity** — gutter index + distance along gutter + head height from the registration model (Section 6); (iii) **explicit re-association confidence** published with every measurement. **If re-association confidence <0.9, the caliper and clip data are tagged plant-anonymous trend data and are not written to that plant's history.** The de-leaf band is defined relative to the lowest harvestable truss and the current head height, read from the registration model, never as an absolute height.

**Dendrometry, split into two jobs.** A robot visiting a plant once a day cannot see the diurnal shrink/swell cycle — that needs a continuously logging instrument on the stem. So: (i) **20–30 permanently installed clip-on logging dendrometers** on sentinel plants (Ecomatik DD-S / Phytech class, 5–15 min logging) give the diurnal water-status signal; the robot only reads them wirelessly, checks placement and services them after lowering; (ii) from Phase 3, the **robot caliper gives a weekly absolute stem diameter** at a defined point below the head. Its uncertainty budget — instrument ±0.03 mm, jaw placement height ±0.15 mm, stem ovality ±0.15–0.30 mm, turgor/time-of-day ±0.10 mm, re-association ±0.05 mm — gives a realistic **run-to-run uncertainty of ±0.25–0.45 mm (1σ)** — an accuracy figure, not the instrument's resolution. The vision-based stem-width estimator (Section 6) is the only stem-diameter instrument in Phases 1 and 2, where it is trained and validated against **manual calliper readings taken by the agronomy team** on the sentinel plants; from Phase 3 the robot calliper takes over as its reference. Either way it is ±0.3–0.6 mm (our estimate); both are trend instruments, not absolute ones, and we will say so to the agronomy team.

**Leaf temperature.** A contact thermocouple is **not** absolute truth: clamping a thin leaf adds conduction error down the wire, shades the spot, and alters the boundary layer and transpiration, so a long dwell *biases* the reading rather than settling it. Type-T special limits of error are ±0.5 °C class; ±0.3 °C absolute needs individual calibration plus cold-junction compensation. Specification: **≤75 µm wire**, clip thermal mass <2 g, shielded air-reference TC on the same clip, dwell of **4–6 s justified by a measured settling curve** (a Phase-2 bench deliverable, before the clip tool goes on the crop in Phase 3), a documented radiation/conduction error budget, and calibration against a reference radiometer and a water-bath-validated plate. The tool delivers a **repeatable relative anchor with a stated, measured bias (expected within ±0.8 K)**, used from Phase 3 to correct the thermal camera's spatial field (Section 5). In Phases 1 and 2 that correction is made instead against the fixed network's reference sensors and the agronomist's calibrated handheld IR readings, which is the same arrangement used for the imaging-derived chlorophyll index against their handheld meter. An MLX90614 cannot validate anything at this level, so the cross-check is a narrow-FOV (≥10:1) calibrated IR spot with emissivity assumed 0.98 and reflected-ambient correction from the shielded reference.

**Hand-eye and arm-to-arm calibration** (the dominant term in the error budget):

| Item | Procedure | Expected residual | Re-calibration trigger |
|---|---|---|---|
| Camera-to-flange (eye-in-hand) | 30-pose AX=XB routine against a ChArUco target on the chassis check plate, 90 s automated | 0.6–1.2 mm, 0.3° | daily; after any collision; after 200 tool changes; after a >15 K temperature excursion |
| Tool TCP | machined cone touch-off on the check plate after every change and every suspected collision | 0.15 mm | every change; drift >0.5 mm raises a calibration alert instead of cutting blind |
| Arm-to-arm | shared target observed by both arms, 20 poses, 120 s | 1.0–1.8 mm | daily; after any arm service |
| Depth noise (D405-class at 0.15–0.30 m) | published + in-situ foliage characterisation | 1.5–3 mm 1σ | per build |

**Final placement error budget:** changer repeatability 0.15 mm ⊕ hand-eye 1.0 mm ⊕ arm-to-arm 1.4 mm ⊕ depth 2.5 mm ⊕ perception pose 4.0 mm ⊕ servoing convergence 1.5 mm ≈ **5.3 mm (1σ) open-loop, reduced to 1.5–2.5 mm after visual servoing convergence**. That is the number the tool geometry is designed to tolerate, and the **changer requirement derived from this budget is ≤0.15 mm repeatability**; demanding tighter changer repeatability than that buys complexity and no capability, because it is not the binding term.

**Control hierarchy with rates** (a shared 20–40 ms control cycle is one to two orders of magnitude too slow for admittance control, and CHOMP/STOMP are offline trajectory optimisers, not reactive controllers):

| Layer | Rate | Where it runs |
|---|---|---|
| Joint servo + **force/admittance control** | **500–1000 Hz** | on the arm's own controller (its native force-control firmware); never on the host |
| Contact detection (tactile + motor-current + F/T) | 500 Hz | arm controller + tool MCU |
| **Visual servoing (MoveIt Servo)** final 150 mm | 30–60 Hz | Jetson AGX Orin, **PREEMPT_RT** kernel, isolated cores |
| Planning (OMPL/BiTRRT; CHOMP/STOMP for **offline** trajectory refinement only) | 1–10 Hz | Orin, non-RT |
| Task scheduling | 0.1–1 Hz | Farm Brain (Section 7) |

**Thin structures — the real arm-killers.** OctoMap cannot represent 1–3 mm trellis wires, dropper strings, truss clips and hooks; they fall below any practical voxel resolution and are largely invisible in stereo depth. Mitigation, in layers: (i) a **prior geometric map** of the support-wire plane, gutter line, irrigation lateral and post positions, surveyed at install and re-verified weekly, expressed as **hard keep-out volumes** (wire plane ±60 mm, gutter ±50 mm) the planner cannot enter regardless of perception; (ii) a dedicated **line/wire segmentation detector** on the eye-in-hand RGB (high-contrast thin-structure model, recall target ≥0.98 on wires and droppers, a Section 6 deliverable) feeding dynamic keep-outs; (iii) **mechanical snag management** — smooth shrouding with no hooks or open loops, a frangible/compliant breakaway coupling on the tool with a 25 N release threshold, dress packs routed inside the arm shroud with no free loops, and a snag-release retract macro; (iv) **the last 70 mm**, where the D405 is below its minimum range and the tool occludes the view, is handled by a **predictive final move from the last good servo estimate plus contact sensing** — tool-tip tactile/proximity pads and motor-current contact detection at 500 Hz, with a 15 mm maximum blind travel and immediate abort on unexpected contact.

**Compliance limits per tool:** harvest net plant load per 4.5(ii), shear contact ≤15 N (plus counter-grip), caliper ≤1.0 N, leaf clip ≤0.3 N, leaf push-aside ≤5 N, assist truss cradle ≤15 N distributed. Any breach → immediate retract, log image + force trace + pose, re-plan or flag.

**Aborts are not labels.** An abort is an *unlabelled failure*, not a labelled training sample. Concretely: an abort triggers a snapshot (pre-approach frames, servo frames, force trace, pose, tool state); a named **Crop Data Reviewer** (client-side or ours per Section 10) reviews a stratified sample of **150 aborts/day at ≈40 s each ≈ 1.7 h/day**, assigning cause from a fixed taxonomy; the remainder are clustered and sampled. Arm aborts only exist from Phase 3, so that 1.7 h/day is a Phase-3 load; the same role exists earlier for a different job — image labelling, rule authoring and accept/reject decisions on the robot's flags, 0.5 FTE from Phase 1 through Phase 2. Expected annotation volume: Phase 1 ≈15k labelled imaging and flag events, Phase 2 ≈120k labelled events and advice decisions, Phase 3 ≈400k including arm aborts. That review is real labour and appears in Sections 10 and 11 rather than being hidden.

### 4.10 Fruit handling after the cut, failure modes and recovery

**Fruit handling** (it consumes real arm time and is the 2.5 s "place" column in 4.1):

| Item | Specification |
|---|---|
| On-board buffer | 4 × 20 kg crates (client's own crate standard), 2 per side, on a **levelling bed that descends as fill height rises** |
| Maximum drop height | **≤30 mm** onto fruit or onto a padded layer; truss laid, never dropped |
| Weighing | load cell per crate, 5 g resolution → per-truss mass by difference, logged against `plant_id` |
| Traceability | every fruit/truss record: plant ID, gutter + distance, timestamp, grade class, images, force trace, tool serial, crate ID → crate-level traceability to the plant, which is a genuine commercial asset for export buyers |
| Crate exchange | at the single head-house dock, 60–90 s plus the drive back from the working path (0.8–1.0 m/s transit, so 1–2 min each way on the reference farm), robot-initiated at 90% fill or end of path; **this is scheduled, not amortised into cycle time**, and with one robot it is a real interruption to the rotation rather than a hand-off to another machine — the scheduler therefore pairs it with the charging opportunity and with any due tool swap |
| Packhouse handover | crate ID carries the record set; grading feedback flows back as the damage/downgrade KPI below |

**Failure-mode and abort taxonomy:**

| Failure | Detection | Robot action | Manual recovery |
|---|---|---|---|
| Fruit not detached after 2 attempts | F/T + vision | flag for human queue, move on | crew picks from prioritised list |
| Fruit dropped in the row | mass-by-difference mismatch + down-camera | log position, flag; does not attempt floor retrieval | crew collects; counts against damage KPI |
| Tool stuck in canopy | joint current + pose divergence | compliant retract macro, then reverse-approach path, then **breakaway coupling releases tool**, robot parks and flags | operator frees tool, ≈3–8 min |
| Arm trapped behind a support wire | keep-out violation + torque | freeze, retract along the recorded entry path, re-plan from a different base position | operator assist if 2 attempts fail |
| **Power loss mid-cut with a blade closed on a stem** | supervised by the safety PLC | **blade drive is spring-open on de-energise** (fail-safe-open, PL d); vacuum holds via check valve + reservoir; arm brakes hold pose; UPS powers a controlled 3 s open-and-retract | operator check of the affected plant |
| Fluid leak onto the crop | tray level sensor + cartridge level | isolate pump and valves, hot-tool energisation blocked, robot exits the row, flags compartment | documented spill procedure; affected plants quarantined and logged |
| Tool fails to latch twice | latch sensor + EEPROM read | `TOOL_CHANGE_FAULT`, park, re-plan to tasks reachable with tools held; no indefinite retry | – |
| Fouled lens/cup detected | per-pass self-check | tool to rack for clean; if repeat, tool disabled | consumable replacement |
| Re-association confidence <0.9 after lowering | registration model | data tagged plant-anonymous; site clip re-fit task queued | crew re-fits clip |

**Tool changer.** Coupler: ATI QC-11/QC-21 class or OnRobot Quick Changer (Dual) for the bench programme and the first Phase-3 machines; a custom three-ball-lock coupler only above ~50 units/year. Magnetic-only couplers are rejected (they shed tools under lateral cut load). Targets: **<8 s per exchange, ≥20,000 cycles between service, ≤0.15 mm repeatability**, bench-burned to 20,000 cycles before entering the client's house. Tool-change rate in the harvest/de-leaf configuration is **2–4 changes/arm-hour**, costing ≈0.5% of arm time (already in 4.1). Pass-throughs, with per-contact ratings stated:

| Pass-through | Spec | Per-contact rating / note |
|---|---|---|
| 24 V tool power | ≤6 A, 2 contacts paralleled | 4 A/contact rated, 1.5× margin |
| Cauterising loop charge | **≤3 A at 24 V** into tool-side supercap (not 10 A at 48 V) | within single-contact rating |
| Camera data | **GigE (1000BASE-T) or GMSL2** — USB3 through a quick changer is marginal and is rejected | shielded pair, verified to 5 m |
| Tool MCU bus | 2 × CAN FD / RS-485 | 1 A contacts |
| Vacuum / pneumatic | ø6 mm, 25–40 kPa vacuum + 6 bar jaw air | – |
| Fluid | 1 × ø4 mm disinfectant, 1 × spray, both with dry-break couplings | – |
| ID | 1-Wire EEPROM: tool serial, cycle count, last sterilisation timestamp + method; controller refuses unrecognised, miswired or **unsterilised** tools | – |

```mermaid
flowchart LR
  T[Task from Farm Brain: tool, plant, limits, window, sterile state] --> W{Window gate: leaf wetness, RH, dewpoint}
  W -- closed --> M[Monitoring task instead]
  W -- open --> C{Correct tool held and sterile?}
  C -- yes --> X[Approach: plan 1-10 Hz, servo 30-60 Hz, force 500 Hz]
  C -- no --> P[Park tool in rack slot]
  P --> S[Pre-clean, validated chemistry at label time, dry, UV-C adjunct]
  P --> G[Grab required tool]
  G --> V[Verify EEPROM, latch, TCP plate, lens self-check]
  V -- ok --> X
  V -- fail --> F[TOOL_CHANGE_FAULT, re-plan]
  X --> K{Force and pressure limits OK?}
  K -- yes --> A[Action, place in crate, weigh, log]
  K -- no --> R[Retract, snapshot, human review queue]
```

### 4.11 KPI chain, consumables and bill of materials

**The KPI the farm is paid on is not "% success per attempt".** That is what the literature reports, and published robotic harvesting results across sweet pepper, tomato and cucumber do cluster at roughly **60–90% success per attempt** with cycle times of **6–30 s/fruit** — we will not promise better than the field has achieved. But the value to the farm runs on *harvest completeness at grade*:

**net harvested fraction = detection recall × reach rate × per-attempt success × (1 − damage/downgrade rate)**

The chain is a **harvest** KPI and therefore a **Phase-3** KPI: no fruit is picked by the robot in Phase 1 or Phase 2. The first row below is the off-crop bench stage of the Phase-2 development programme, where the detection half of the chain is measured on the client's imagery and the mechanical half on the test bay; the two Phase-3 rows are the stages on the client's crop.

| Stage | Detection recall | Reach rate | Per-attempt success | Undamaged at grade | **Net harvested fraction** | Fruit left to go overripe | Re-pick interval |
|---|---|---|---|---|---|---|---|
| Phase 2 bench / test bay, off-crop (to ≈M19) | 0.80 | 0.75 | 0.50–0.65 | 0.90 | **0.27–0.35** | – (supervised, not a farm figure) | – |
| Phase 3 entry, 1 compartment (≈M19–26) | 0.88 | 0.84 | 0.70–0.80 | 0.95 | **0.49–0.56** | ≤4% | 2–3 d, human completion |
| Phase 3 mature, full house (≈M26–36) | 0.92 | 0.88 | 0.80–0.88 | 0.97 | **0.63–0.69** | ≤2% | 2–3 d, human completion |

Measurement method: a **manual reference pick immediately behind the robot** on a randomised 2% of paths, counting every harvestable fruit the robot left, why it left it, and its grade — this is the only honest way to measure recall and reach, and it is budgeted labour in Section 10. Definitions: *harvestable* = meets the client's maturity spec on the day; *reach rate* = fraction of detected harvestable fruit for which a collision-free approach exists; *damage/downgrade* = packhouse Class-I→II reclassification attributable to the robot, measured against the blind hand-picked control.

**Subsystem-owned quality KPIs:** packhouse downgrade rate attributable to the robot (target ≤3% Phase 3); latent bruise rate at 24 h and 72 h vs hand-picked control (target ≤1.5 pp excess); stub length (tomato ≤5 mm, de-leaf ≤3 mm, 95th percentile); node/branch breakage (≤0.3% of plants/week); **wound-to-Botrytis incidence** on robot-de-leafed vs hand-de-leafed plots (no significant excess at p<0.05, pathologist-assessed); tool-change reliability; sterilisation compliance rate (100% of cut events with a valid sterile timestamp).

**Staged automation targets** (all traceable to 4.1 and the chain above):

| Capability | Phase 1 (M0–M8) — see and learn, no arm | Phase 2 (to ≈M19) — sharper AI, still no arm | Phase 3 (to ≈M30–36) — hands |
|---|---|---|---|
| Tier-1 drive-by monitoring | 1 bay, then the whole house: **≥95% of stems nightly**, plant-identity accuracy ≥98% | **100% of stems nightly**, autonomous, one robot | 100% nightly, one robot (robot-hours, not arm-hours, so it survives alongside contact work) |
| Imaging-derived per-plant measures (head advance, leaf size/area, chlorophyll index, leaf temperature, stem diameter, fruit and flower count, symptom triage) | first models trained; calibrated against the agronomist's handheld meter and manual callipers | retrained on the client's own seasons: higher accuracy, fewer false alarms, **committed recall**, plus growth, yield and disease-risk forecasts | unchanged, and now cross-checked by the contact clip and calliper where those run |
| Decision autonomy | event engine in **advise mode**; agronomists label images, author rules, approve or reject recommendations | **approve-to-act** climate and fertigation advice; target of **one agronomist overseeing 100+ acres (≈40 ha)**, because the AI checks every plant and the agronomist reviews only flagged plants (at that area the farm uses more robots or a longer visit cycle; the figure is a target measured in the pilot and scale-up) | same, plus each contact task gated by its own approval and safety gate |
| Disease and virus detection | symptoms flagged **3–10 days earlier** than routine scouting; suspect plants flagged and mapped | fewer false alarms, committed recall, risk forecasts | same, with contact confirmation tools available |
| Arm, tool changer and end-effectors | design only; no arm on the machine | **built and trial-tested off-crop** (bench or dedicated test bay), including the 4.8 sterilisation validation gate and the 4.2 dual-arm A/B | fitted and live on the crop, one task at a time behind its gate |
| Tier-2 close inspection | – (no arm; flagged plants get higher-resolution mast imaging and an agronomist visit) | – (no arm; bench development only) | **every stem every 8–9 d** at mix A, or every 12–14 d when arm-hours are shifted to contact work (mix B/C); 4–5 d only if the client opts to add a second machine |
| Sentinel clip + caliper | – (manual readings by the agronomy team) | – (bench validation of the clip settling curve) | 500 stems/night autonomous (clip), caliper weekly |
| De-leafing and truss/side-shoot pruning | – | off-crop trials only | de-leaf **15–40%** of target leaves depending on the mix the client selects, 80–92% success per attempt with <2% stem or truss damage; side-shoot 60–75% per-cut success where attempted — with one robot the arm-hours for 100% side-shoot work do not exist, so that task normally stays with the crew and is automated only on sentinel and trial blocks |
| Tomato/capsicum harvest (net fraction) | – | 0.27–0.35 on the bench, supervised, off-crop | 0.49–0.56 at entry rising to 0.63–0.69, autonomous; crew completes; 60–85% per attempt with <5% fruit damage. **Net fraction is a per-pass quality figure on the paths the robot actually harvests; the share of the farm's total harvest it covers is set by the mix in 4.1 (10–45% for one robot), not by this row** |
| Cucumber harvest | – | bench demo | per-attempt 65–80% |
| Spot spraying | – | recipes authored and approved on paper; no robot application | agronomist-approved recipes, autonomous execution inside the 4.6 window |
| Pollination | – | bench parameter sweep | live on the client's variety, benchmarked side by side against their bumblebee programme |
| Virus sampling | robot flags and maps the suspect plant; **a staff member takes the leaf sample**, guided by that flag | same, with better-targeted flags and fewer false positives | autonomous leaf-punch after the 4.8 validation gate |
| Labour released | scouting and recording time | scouting, recording and decision time — **not** hands-on crop work | the above, plus the client-selected share of de-leafing and harvest |
| Yield and grade effect | none claimed; information only | information and forecasts only, or a small effect — we will not claim a yield number here | **+2–6% cumulative against control bays**, from timelier intervention plus robot de-leafing and harvest |

**"Zero manual work" is not an honest Phase-1, Phase-2 or Phase-3 claim and we will not make it.** A single robot takes over 100% of measurement and scouting from Phase 1 (where it genuinely beats humans — tireless, consistent, every plant every night), sharpens that into forecasts and approve-to-act advice in Phase 2, and only then, in Phase 3, adds a **client-selected minority share of de-leafing and harvest**, bounded by the 104 arm-h/week in 4.1: 15–40% of de-leafing or 10–45% of harvest, traded against the Tier-2 inspection interval. Claiming "the majority of de-leafing" from one machine on a hectare would contradict the arm-hour arithmetic, so we do not claim it. Every miss, low-confidence case and abort goes to a prioritised human queue with image, force trace and plant ID attached. A small crew works that list instead of walking 25,000 plants. That is where the labour substitution comes from (Section 11), and it is defensible on day one: in Phases 1 and 2 it is scouting, recording and decision time that is released — up to one agronomist covering 100+ acres — and hands-on crop work is only touched from Phase 3.

**Consumables and maintenance duty (feeds Section 11; intervals in robot-hours or cycles, never "shifts" — this machine has no shifts).** Every line below is a **Phase-3** cost: the Phase-1 and Phase-2 machine carries no blades, no tools and no fluids, and its only consumable duty is the daily calibration routine and ordinary platform servicing.

| Item | Life | Consumption per 1,000 plants-worth of work | Annual duty at 1 ha / Phase 3 |
|---|---|---|---|
| Shear blade set | 25,000–40,000 cuts | 0.08 set | per cut volume above |
| Snap/twist rollers | 150,000 cycles | 0.02 set | per cycle count above |
| Nichrome loop | 30,000 heat cycles | 0.04 | per heat-cycle count above |
| Suction cups (bellows) | 60,000 cycles or 8 weeks | 0.05 | whichever limit is reached first |
| Disinfectant (NaOCl concentrate or label product) | – | **1.8–2.6 l per 1,000 plant-contacts** | the largest single consumable by volume, and a direct consequence of the 60 s contact time |
| Pre-clean water/surfactant | – | 1.2 l | – |
| Disinfection roller pads | 2,000 contacts | 0.5 pad | – |
| UV-C lamps | 8,000 h, derate to 70% | – | – |
| Sample tubes + buffer | single use | – | per suspect plant |
| Lab assay (ELISA / RT-PCR, pooled 5) | – | – | per investigation |
| Spray product | per label | – | client-supplied |
| Vacuum pump energy | – | 60–90 W × duty | ≈0.5 kWh/robot-night |
| Joint seals + dress-pack harness | 12–18 months | – | 1 set/arm/year |
| F/T sensor recalibration | 12 months | – | 2 arms/robot-year |
| Coupler service | 20,000 cycles | – | ≈2 services/robot-year |
| Calibration routine | daily, 4 min automated | – | 0.7% of robot time |
| Full tool-rack service + LOTO | 500 robot-hours | – | ≈14 interventions/year |

**MTBF/MTTR targets and spares strategy — and why single-robot operation makes spares *more* important, not less:** arm MTBF ≥4,000 robot-hours / MTTR ≤6 h with a **hot-spare arm held on the farm from Phase 3** and a pre-calibrated flange adapter so swap-out is ≤90 min including re-calibration; end-effector MTBF ≥1,500 h / MTTR ≤45 min (field-swappable, 1 spare of each fitted tool on the farm); coupler MTBF ≥20,000 cycles. Because one robot serves the whole farm, there is no second machine to absorb a failure: **one spare arm and one spare of every fitted tool are held on the farm per robot from Phase 3**, not shared across a fleet, and the degraded modes are designed explicitly — a failed tool arm leaves Tier-1 drive-by monitoring and assist-arm imaging fully available, a failed assist arm drops the robot to the single-arm configuration of 4.2, and a drive or stabiliser-leg fault parks the robot at the nearest turning zone with a recovery procedure in Section 3. Field service: 4 h remote response, next-business-day on-site in Phase 2–3, with the full event log available to our engineers (Section 8).

**Manipulation subsystem bill of materials (structure), per robot — this is the Phase-3 build; none of it is fitted to the Phase-1 or Phase-2 sensing machine, and the long-lead items are ordered during Phase 2 for the bench programme:**

| Item | Qty | Lead time | Make/buy |
|---|---|---|---|
| Tool arm (UR5e or Doosan A0509 class) | 1 | 8–12 wk | buy |
| Assist arm (xArm 6/7 class) | 1 | 6–10 wk | buy |
| Linear axes + mounts | 2 | 6 wk | make |
| Tool changer couplers + 8 tool-side plates | 1+8 | 8 wk | buy |
| a1/a2/a3 harvesters | 3 | 10 wk | **make** (no credible off-shelf head for these crops) |
| b de-leaf/snap head | 1 | 8 wk | make |
| c/d sensor tools | 2 | 8 wk | make (sensors bought) |
| e1/e2 imaging heads | 2 | 8 wk | make (optics bought) |
| f sprayer, g vibrator, h sampler | 3 | 10 wk | make |
| Tool rack, trays, UV-C, fluid system, cooled carousel | 1 | 10 wk | make |
| Vacuum pump, pneumatics, valves | 1 | 6 wk | buy |
| Safety PLC, dual-channel tool isolation, scanners share | 1 | 10 wk | buy |
| Arm controllers, RT compute share, dress packs | 1 | 8 wk | mixed |

Make-vs-buy position: **buy the arms, couplers, optics, sensors and safety hardware; build every end-effector ourselves.** No off-the-shelf tomato/capsicum/cucumber head meets the detachment-point, pressure-budget and disinfection requirements above, and the end-effector is where the crop-specific IP and the per-cut performance actually live. Section 11 takes this bill of materials, the **single-robot arm-hour budget and task-mix table from 4.1** (not a fleet size) and the consumables table as inputs; no quantity in this section is an input to Section 11 that is not derived here. The bill of materials is per robot and is complete for a farm served by one robot: there is no shared infrastructure item, no rail, no track and no second-machine dependency hidden in it. Commercial figures will be provided separately on request.

**Micro-sprayer compliance.** In India, pesticide use is governed by the Insecticides Act and the CIB&RC-approved label. **A 0.2–0.6 ml spot shot is not a labelled rate**, and "an agronomist-approved recipe" does not by itself make the application compliant. Therefore: each recipe is signed off by **the client's agronomist and, where required, the product registration holder**, with a documented label-rate interpretation for spot application; the scheduler enforces PHI and re-entry intervals (Section 9) as a hard gate; the line is flushed between products with a logged flush volume; **phytotoxicity trials run before the sprayer goes live in Phase 3** and before any product is used at scale; drift onto harvest-ready fruit is controlled by the shroud and by a no-spray rule within 48 h of a harvest pass on the same plant; and disinfectant carry-over from a wetted blade onto fruit-bearing tissue is prevented by the interlocked rinse/dry step in 4.8. Record format is designed for residue audits and export-buyer requirements, and any organic or residue-certification scheme the client operates under is an input we need well before the Phase-3 sprayer is enabled (4.12 asks).

**Leaf-underside targets, per crop and per surface** (powdery and downy mildew are not underside targets on tomato: *Oidium neolycopersici* sporulates predominantly on the **upper** surface, and downy mildew is a cucumber problem, not a tomato/capsicum one). To be confirmed with the client's pathologist:

| Surface | Tomato | Capsicum | Cucumber |
|---|---|---|---|
| Upper | powdery mildew (*O. neolycopersici*), early blight, virus mosaic/mottle/leaf-narrowing patterns | bacterial spot, virus mottle | angular leaf spot, virus mosaic |
| Underside | whitefly nymphs/eggs, thrips, two-spotted mite + eggs, *Tuta* eggs (both surfaces) | *Leveillula taurica* (sporulates on the underside), thrips, mites | **downy mildew sporangia (*Pseudoperonospora cubensis*)**, whitefly, mites |
| Stem/petiole | *Botrytis* stem canker, *Tuta* mines and frass, bacterial canker | node cankers | gummy stem blight |

Both surfaces must be imaged, which is why the Tier-2 per-plant frame budget in 4.1 is 9 s and not 3 s. Mite eggs (≈0.12 mm) are **not** resolvable by e1 at 60 µm lens-limited resolution; they require the e2 macro head on flagged spots, with the assist arm holding the leaf flat against the 1.5 mm depth of field. UV fluorescence at 365 nm with a 450 nm longpass barrier filter and a dark hood is treated as **an experiment to validate, not a claim — bench-trialled in Phase 2 and proven on the crop in Phase 3 with the macro head** — a cross-polariser alone does not make fluorescence imaging work.

**Pollination, honestly.** Frequency, amplitude and burst length are a **parameter sweep — swept on the bench in Phase 2 and tuned on the crop in Phase 3** against fruit-set and seed-count data on the client's variety; we quote no frequency band ahead of that sweep, because we have nothing to support one. Contact is on the **truss rachis or the support wire**, not the long peduncle, where transmission is poor. Visit frequency is set by the flowering rate (each truss within its receptive window, typically **every 2–3 days during flowering**, not weekly), inside the **RH 50–70% / mid-day window**, because tomato pollen is not shed at high RH. **Capsicum does not normally need mechanical vibration and is dropped from this tool's scope.** The benchmark is the client's current bumblebee programme, measured side by side; honest expectation is fruit set comparable to vibration-wand practice and generally **below** well-managed bumblebee pollination. This is a supplement and a fallback, not a replacement.

### 4.12 Residual risks and asks from the client for this subsystem

Because the arms and tools reach the client's crop only in Phase 3, every risk in this list is a **Phase-3 exposure that is bought down during Phases 1–2** on the bench and in the test bay, where a failure costs programme time rather than crop. Two risks sit earlier: the Phase-2 target of **one agronomist overseeing 100+ acres** depends on false-alarm rates coming down far enough that the agronomist really only looks at flagged plants, and is measured in the pilot and scale-up rather than promised; and the imaging-only measures of Phase 1–2 (chlorophyll index, leaf temperature, stem diameter) carry a wider uncertainty than the contact instruments that arrive in Phase 3, which is why they are presented as calibrated trend measures.

Carried into the Section 11 risk register: arm IP/longevity in 90%+ RH despite the duty-cycle plan; cutter and blade life (the consumables table is the sensitive line); cycle time in dense late-season canopy (1.3–1.8× early-season); latent bruising that only appears at the packhouse; the disinfection validation gate failing, which would force the blade-free de-leaf head and defer blade harvesting; the dual-arm A/B failing its kill criterion; **the stance penalty on a wheeled base** — if stabiliser-leg deploy/stow or re-levelling on soft ground runs materially above the 8–12 s assumed in 4.1, or if stances have to be re-taken more often than planned, the contact-work share one robot can deliver falls proportionally; **single-machine availability** — with one robot, an arm, drive or dock fault is farm-wide downtime, which is why the on-farm spares and degraded modes in 4.11 are a requirement and not an upsell; and the **task-mix conclusion in 4.1** (one robot = full monitoring plus 15–40% de-leaf or 10–45% harvest) not clearing the client's labour-substitution hurdle, in which case the honest options are a narrower mix, a longer Tier-2 interval, or the client's own decision to add a second machine for throughput.

Asks needed before Phase 1 design freeze: access to the **client's plant pathologist** for the 4.8 validation protocol and the target list in 4.11; measured **node/peduncle detachment forces** on their own varieties, taken by hand (we will run the test, we need the plants); their **crop-lowering SOP and leaf-count policy**; a **path-surface and clearance survey** — surface type per path (soil, loose sand, gravel, tarpaulin or mulch film, concrete), the narrowest path, the soft spots that need light levelling or compaction, the fixed hose and drip-lateral crossings that need protectors, and where a row-head turning zone can be established at each path end, since these set the stance positions and the turning overhead in 4.1; and their **EHS sign-off route** for the safety case in 4.7.

Asks needed before the Phase-3 tool design freeze, i.e. during Phase 2 while the end-effectors are still on the bench: the client's **packhouse detachment and stub specifications** per crop; the **crate standard and packhouse grading feedback feed**; their **residue and certification constraints**; the named **plant-health owner** who enables contact work per block; and written confirmation of the **control bays** the Phase-3 yield and grade comparison is measured against.

**Cycle-time basis.** Taking all four contact tasks to 100% requires **284-326 arm-h/week** (4.1). The cycle times decomposed above are **in-reach bench times plus the wheeled-platform terms** (row-head pivot turns in the designated turning zones, stabiliser-leg deploy/stow per stance); they contain **no rail, tram or path-transfer term, because the platform is wheeled and there are none**. §10.2's 11.5 s per cut and 16 s per fruit and §11.4's 10-15 s per cut and 8-12 s per attempt are the **effective** times, additionally including inter-target travel, registry alignment, re-approach at 1.25 attempts and amortised sanitation, and they differ from this table by 1.4-2.2x on leaf removal. **§10.2's effective cycle times are the single source of truth for every task-share and labour-hour figure in this document;** this table is the bench decomposition those effective times are built from, and the ~6.2 s snap-head figure is not a planning number. Applying §10.2's effective times raises the 100%-of-everything demand by 1.4-1.6x, so the **share one robot delivers falls by the same factor**: full nightly Tier-1 monitoring remains intact in every case (it is robot-time, not arm-time), while the contact-work shares in 4.1 become **de-leaf ~10-25% and harvest ~7-30%** at the Tier-2 intervals stated there. No figure anywhere in this document is expressed as "robots per hectare": one robot serves the farm, and the dial is the task mix, not the machine count.


## 5. Sensing payload & fixed IoT network

The robot alone cannot run a farm-wide model, and the fixed network alone cannot see an individual plant. The design is therefore two-layered: a **mobile, high-resolution, per-plant layer** on the robot (chassis in Section 3; arms and tools, which arrive in **Phase 3**, in Section 4), and a **fixed, continuous, low-spatial-resolution layer** across the house. Section 6 consumes both; Section 7 fuses them into per-plant and per-bay state.

Design rule held throughout: *the fixed network establishes the envelope, the robot establishes the individual.* Anything that must be known continuously (VPD, CO2, substrate WC/EC, drain) goes on a fixed node. Anything that must be known per plant (stem diameter, truss load, leaf temperature, lesion presence) goes on the robot.

**How this section is phased.** The sensing payload is deliberately split so that the whole of Phases 1 and 2 runs **contact-free**: every per-plant quantity this section promises in Phase 1 is obtained from the mast, the Z-lift close-up camera and the mobile climate profiler, with no arm on the machine and no part of the robot touching a plant. Phase 1 is see-and-learn — image and measure every plant, build the per-plant record, calibrate against the client's own handheld instruments and lab results. Phase 2 adds no hardware to the plant-facing payload: it is where the models trained on Phase 1 data become accurate enough to carry committed recall and forecasts, and where the arm-mounted tools in 5.1.6 and the sterilisation protocol in 5.1.7 are developed and validated **off-crop or in a test bay**. Phase 3 is when the arm, the tool changer and the contact and sampling heads go onto the machine and into the crop, each behind its own gate. Every arm-mounted sensor, contact measurement, robotic leaf sample and work pass below is therefore labelled **Phase 3**, and wherever a Phase 1 quantity has a contact-based counterpart, the contact-free route is the one the Phase 1 numbers are derived from.

### 5.0 Plant population and the two duty cycles

Every number in this section is derived from an explicit plant population. A single machine cannot deliver one or two robot visits per plant per day on a house this size, so no such cadence is assumed anywhere below. The platform decision of record (Section 3) is **one wheeled robot serving the whole farm**; additional robots are an option that raises cadence, never a requirement.

| Quantity | Design case (2 ha high-wire tomato) | Notes |
|---|---|---|
| Covered area | 20,000 m² | 1 ha and 4 ha variants scale linearly |
| Stem density | 2.5 stems/m² (tomato), 2.5-3.0 (capsicum), 1.4-2.0 (cucumber) | client to confirm from their own planting plan |
| Stem population | **~50,000** (tomato case) | the per-plant record count |
| Path pitch | 1.6 m (one path serves two gutter rows) | 0.8 m variant halves standoff, see 5.1.1 |
| Stems per metre of path | ~4.0 | 2.5 × 1.6 |
| Path length to drive | ~12,500 m | 50,000 / 4 |

Two duty modes, and they belong to different phases. **In Phases 1 and 2 the robot has only one mode: the scouting pass** — payload-only, no arm fitted, no plant contact. The second mode, the work pass, arrives with the arm in **Phase 3**, run by the **same** robot in a second configuration; the tool changer and arm stow (Section 4) are what then let one machine switch between the two within a day, so from Phase 3 onward the two modes compete for the same 20 h of machine time rather than running on separate vehicles. Both modes are described here because the payload, the day budget and the data volumes have to be sized for the end state, not re-derived at each gate.

**A. Scouting pass (imaging only; the whole of Phase 1 and Phase 2, and the arm stowed from Phase 3 onward).** Continuous capture while driving at the in-row imaging speed of **0.3-0.4 m/s** (Section 3; the wheeled base transits main paths at 0.8-1.0 m/s but images in row at the slower speed, which is also what the radiometry and the 1.6 m path standoff want). 12,500 m at 0.35 m/s = ~9.9 h of in-row driving. On wheels the row ends are no longer free: with ~100 m rows there are ~125 row-head manoeuvres, and because skid-steer pivoting is restricted to designated hard turning zones (Section 3), a row-head turn costs **20-30 s** rather than the few seconds a guided interchange would. That is ~0.9 h. Add ~0.7 h of row-start reference-panel and clarity checks (5.1.11) and ~0.1 h of headland transit at 0.9 m/s:

| Component | Time for one full-house imaging pass |
|---|---|
| In-row driving, 12,500 m at 0.3-0.4 m/s | 8.7-11.6 h |
| ~125 row-head manoeuvres at 20-30 s | 0.7-1.0 h |
| Row-start reference panel + clarity check, 125 × ~20 s | ~0.7 h |
| Headland transit between row heads, ~200 m at 0.9 m/s | ~0.1 h |
| **Machine time to image the whole house once** | **10-13.5 h (nominal ~11.5 h)** |

**B. Work pass (arm active) — Phase 3 only.** Selective harvest, de-leafing, side-shoot and truss pruning, contact sensing, micro-spraying, leaf-punch sampling. None of this runs in Phase 1 or Phase 2; in Phase 2 the same tasks are being bench- and trial-tested off-crop or in a test bay, including the tool-sterilisation validation gate in 5.1.7, so that the throughput figures below are credible when the arm goes live. Cycle time per intervention is 12-25 s (Section 4) — i.e. **144-300 interventions per hour of work-pass time** — plus the same row-head turning overhead, which is charged against the day budget below rather than against the per-intervention figure.

**The single-robot day budget (2 ha design case), stated for both phases.** One robot; the 48 V pack gives 10-12 h of mixed duty (Section 3), so a full 20 h day is two duty blocks with autonomous docking and opportunity charging between them, not one continuous shift.

| Activity | Phase 1-2 (no arm) | Phase 3 (arm fitted) |
|---|---|---|
| Dwell climate survey (one station × 4 heights × 24 bays, 5.1.8) incl. levelling and positioning | ~2 h | ~2 h |
| Dock calibration, optics cleaning, dock transit (tool-head indexing and tool disinfection cycles from Phase 3 only) | ~0.75 h | ~1 h |
| Scouting (imaging), whole-population rotation | ~3.5-4 h | ~3.5-4 h |
| Reference-block loop, flag-driven re-imaging, Z-lift close-up sampling, event interrupts | ~2.5-3.5 h | folded into the work-pass budget |
| Work pass (arm active) | **none** | ~13 h |
| **Total machine time** | **~9-10 h, one duty block** | **~20 h, two duty blocks** |

The whole-population scouting allocation is deliberately the **same ~3.5-4 h/day in both columns**, and that is a conservative choice we state rather than hide. In Phase 1 the machine is not competing with arm work, so it could in principle drive more path per day; we do not claim that, because (i) every derived figure in this section — the imaging cycle N, the growth-fit windows in 5.4.3, the detection latencies in 5.5 and the data volumes in 5.2.6 — is derived once from this allocation and must stay valid when the work pass lands in Phase 3, and (ii) the hours Phase 1 does not spend on the arm are what pay for the things Phase 1 actually needs: the reference-block loop, close-up Z-lift imaging on sampled plants, re-imaging of flagged plants ahead of a staff-taken lab sample, and absorbing event interrupts without slipping the cycle. The practical effect is that **Phase 1 runs the stated cycle with margin and a shorter day**, and Phase 3 runs the same cycle with the day full.

At ~3.5-4 h of scouting per day the robot covers ~3,100-3,500 m of path per day, so it closes a **full-house imaging cycle in 3-4 days**; we carry **N = 4** as the design-case figure so that event interrupts do not push the cycle past its stated value. From **Phase 3**, at ~13 h of work-pass time, it delivers **~1,900-3,900 interventions per 20 h day**. De-leafing alone at a weekly cadence needs ~7,100 plant-interventions/day across 50,000 stems, so one robot covers roughly **a quarter to a half of a weekly de-leafing round** on 2 ha. Even in Phase 3 it does **not** cover all crop work, and in Phases 1 and 2 it covers none of it: hands-on crop work stays with the crew throughout, the labour effect of Phases 1 and 2 is on scouting, recording and decision time, and Section 10 states staged automation targets rather than "zero manual work".

**How the one robot decides what to do next: a continuous, event-driven, priority-scheduled rotation.** There is no fixed per-plant visit timetable. Section 7's scheduler keeps a single priority queue and the robot works it continuously:

1. **Event interrupts** — a suspected disease or virus flag, a biosecurity trigger, a node or safety alarm, a grower-raised plant or block. These pre-empt everything and are served within the current duty block. In Phases 1 and 2 serving a flag means a close-up imaging revisit and a mapped, dashboard-raised sampling request that a **staff member** fulfils by hand; from Phase 3 it may additionally mean a robot-taken leaf punch.
2. **Tier-2 tasks that are due.** In Phases 1 and 2 these are sensing obligations only: the reference-block loop, scheduled Z-lift close-up imaging on the sampled subset, repeat imaging of plants under an unresolved flag, and the node-audit dwells of 5.3. From **Phase 3** this tier also carries the work tasks — de-leafing, pruning, truss work, contact sensing on the reference subset, and plants inside an open harvest window. Either way they are ordered by agronomic deadline and by block, so travel is amortised over a whole block rather than scattered.
3. **Scouting rotation** — the remainder of the day, driven so that every plant is imaged within the cycle time above, with risk-weighted ordering (blocks with rising trap pressure, leaf-wetness hours or an unresolved flag move forward in the rotation).

**Cycle time is a function of farm area, and we state it as one.** The imaging cycle is set by path length, not by ambition:

| Farm area (same crop and path pitch) | Path to drive | Full-house imaging cycle, one robot | Coverage model |
|---|---|---|---|
| ~0.5 ha | ~3,100 m | **~1 day** | every plant, every day, drive-by |
| ~1 ha | ~6,250 m | **~2 days** | every plant, every 1-2 days |
| **2 ha (design case)** | **~12,500 m** | **3-4 days** | every plant per cycle, plus a 2-day reference-block loop |
| ~4 ha | ~25,000 m | **6-8 days** | stratified sampling + risk-weighted prioritisation: complete coverage per cycle is retained, but per-plant *rate* fitting moves to the reference blocks and block aggregates |

On the 2 ha design case we additionally carry **two reference blocks (~4,000 stems in total, ~1,000 m of path, ~1 h per pass) on a 2-day loop**. These are the blocks that carry the dendrometer and weighing-gutter instrumentation (5.2.1) and the contact-sensing reference subset (5.1.7), and they are what preserves a short-window growth signal when the whole-population cycle is 4 days (5.4.3).

**What a second or third robot buys — and what it does not.** Nothing in this section *requires* more than one robot. A second robot halves the imaging cycle in any phase, and from **Phase 3** it also roughly doubles work-pass throughput (to ~4,000-7,800 interventions/day, i.e. a full weekly de-leafing round on 2 ha becomes reachable) — in Phases 1 and 2 the only thing a second machine buys is cadence, because there is no work pass to double. The cycle halving (4 days → ~2 days) restores the 7-day rate fit of 5.4.3 across the whole population; a third machine compresses it further toward daily imaging on 2 ha, or brings a 4 ha house to the 3-4 day cycle. Scaling is close to linear only until two shared resources bind: **the dock** (one dock, one set of self-aligning charge contacts — a second robot needs a second charge bay, and a third makes dock scheduling a real constraint) and **single-width paths** (two robots cannot pass each other in row, so the scheduler must allocate blocks, not rows). What more robots do **not** buy is any change to accuracy, detection limits or the acceptance gates in 5.7 — those are properties of the payload and are identical on one robot or three.

Consequences carried through the rest of this section: growth is reported on an **N-day cycle (N = 4 for the design case, 2 days on the reference blocks)** with per-plant trend fitting and block-level aggregation, **not** as a daily per-plant increment; thermal and lesion trends likewise; and the data volumes in 5.2.6 are derived from 12,500 plants imaged per day.

**Concentration risk, stated once here.** One robot means one point of failure for the whole sensing layer: a machine down for a day costs a quarter of an imaging cycle, not a quarter of a day's throughput shared across a group. That is why the fixed network in 5.2 is specified to stand alone for climate, substrate and trap pressure (it keeps reporting with the robot in the shed), why the on-site spares kit in 5.8 is part of the service contract rather than an option, and why Section 9's availability model treats robot downtime as a sensing-coverage event with a stated catch-up behaviour: on return, the scheduler serves overdue event interrupts and the oldest-imaged blocks first, and the affected plants' records carry a widened visit interval rather than an interpolated value.

### 5.1 On-robot sensing payload

#### 5.1.1 Optical budget (mast cameras)

The mast must cover a 0.3-4.0 m plant wall. Standoff is constrained by path width: on a 1.6 m path the sensor head sits 0.55-0.70 m from the plant wall; on a 0.8 m path, 0.30-0.40 m. Field of view is `FOV = standoff × sensor_dimension / f`, and ground sample distance is `GSD = standoff × pixel_pitch / f`.

| Option | Sensor | f | Standoff | V-FOV | GSD | Cameras for 3.7 m @ 15% overlap | DOF @ f/8, CoC 2 px |
|---|---|---|---|---|---|---|---|
| a | 2/3" 5 MP (2448×2048, 3.45 µm, 8.45×7.07 mm) | 12 mm | 0.60 m | 0.354 m | 0.17 mm/px | 12 | > 1 m |
| b | 2/3" 5 MP | 8 mm | 0.60 m | 0.53 m | 0.26 mm/px | 8 | > 1 m |
| c | 2/3" 5 MP | 6 mm | 0.60 m | 0.71 m | 0.35 mm/px | 6 | > 1 m |
| **d (recommended)** | **1.1" 12.3 MP (4096×3000, 3.45 µm, 14.1×10.4 mm)** | **6 mm** | **0.60 m** | **1.04 m** | **0.35 mm/px** | **4** | **> 1 m** |
| e | 1.1" 12.3 MP | 8 mm | 0.60 m | 0.78 m | 0.26 mm/px | 6 | > 1 m |
| f | 1.1" 12.3 MP | 8 mm | 0.35 m (narrow path) | 0.46 m | 0.15 mm/px | 9 | ~0.4 m |

Four 5 MP cameras cannot cover 1.1 m each at 0.35 mm/px: that combination needs a ~4 mm lens in 2/3" format with severe distortion. **Option (d)** is what we propose for production: four 12.3 MP global-shutter GigE cameras with 6 mm lenses spanning 0.30-3.85 m at 0.35 mm/px. Depth of field is not a constraint on the mast (metre-scale at f/8), which is why we accept the short focal length.

What each downstream task in Section 6 actually needs:

| Task | Required GSD | Served by |
|---|---|---|
| Canopy structure, plant separation, head detection | 1-3 mm/px | mast (4× margin) |
| Truss/fruit counting, size class, colour break | 0.5-1.0 mm/px | mast |
| Established lesion detection (late blight, powdery mildew colonies > 3 mm) | 0.3-0.5 mm/px | mast, at the edge |
| Early lesion / sporulation onset (< 1.5 mm features) | 0.08-0.15 mm/px | **not the mast** — Z-lift close-up camera (25 mm lens, 0.15 mm/px) on a sampled subset, which is mast-mounted and therefore available from Phase 1; wrist macro from Phase 3 |
| Insect adults and nymphs on leaf underside | 0.03-0.05 mm/px | wrist macro only (5.1.6) — **Phase 3**; in Phases 1-2 underside counts come from the trap network (5.6) and manual scouting |
| Virus symptom flagging (mosaic, leaf curl, chlorosis pattern) | 0.3-0.5 mm/px | mast (flag only, see 5.1.6) |

Early-lesion and insect claims are therefore **explicitly not** made for the mast. The mast is a structure, load, colour and gross-symptom instrument. Fine pathology splits by phase: in Phases 1 and 2 it is a sampled, **mast-side Z-lift** measurement at 0.15 mm/px plus a lab result on a staff-taken sample; the arm-positioned underside measurement, with its cycle-time cost, arrives in Phase 3.

#### 5.1.2 Mast imaging stack

| # | Sensor | Purpose | Reference part class | Key spec |
|---|---|---|---|---|
| 1 | RGB area cameras ×4, stacked | Plant-wall imaging 0.30-3.85 m; gross lesion detection, truss/fruit counting, canopy structure | Blackfly S BFS-PGE-123S6C (IMX304) class or Alvium 1800 **C** GigE equivalent; 6 mm C-mount | 12.3 MP global shutter, **GigE Vision + PoE**, hardware trigger input |
| 2 | RGB-D canopy | Row geometry, plant separation, head point, occlusion mapping | RealSense D435i class or OAK-D Pro W class | 0.3-6 m, ±2% depth; 87°×58° |
| 3 | Thermal radiometric | Leaf temperature, leaf-to-air ΔT | Boson+ 640 (24°) class **or** Pico640 Gen2 class module **or** an unrestricted 640 radiometric core | 640×512, NETD < 20 mK, ±2 °C absolute before correction |
| 4 | Multispectral | NDVI/NDRE/PRI, chlorophyll and N proxies | RedEdge-P class or CMS-C class / custom 6-band | 5-6 bands (475/560/668/717/842 nm typ.), 1.2-2 MP |
| 5a | Hyperspectral **push-broom** (R&D only) | Pre-symptomatic virus/nutrient spectral work | FX10 class, Nano-Hyperspec class | 224-448 bands, 5-7 nm FWHM; **requires constant scan velocity, line illumination, in-frame white reference** |
| 5b | Hyperspectral **snapshot** (R&D only) | Same, without scan-velocity constraint | ULTRIS X20 Plus class, snapshot-mosaic class | ~100-170 bands, lower spatial resolution, no scan constraint, needs stable broadband illumination |
| 6 | UV-A induced fluorescence **(R&D only)** | Mildew/Botrytis mycelium fluorescence research | 365-395 nm LED array + camera with 420 nm long-pass emission filter | Night pass only; see 5.1.4 for radiation safety |
| 7 | Perception LiDAR (**non-safety**) | Row following, canopy point cloud, height/LAI proxies | Livox Mid-360 class | 360°×59°, 200k pts/s, ±2 cm |
| 8 | **Safety laser scanner (safety-rated)** | Protective obstacle stop, safety-rated reduced speed | **UAM-05LP-T301 class**, nanoScan3 / microScan3 class, or SZ-V class | **IEC 61496-3 type 3, PL d / Cat 3**, 5 m protective field; wired to a safety relay (Flexi Soft / PNOZ class) → drive STO |
| 9 | Narrowband strobe set | Repeatable radiometry day and night | 5 narrowband heads (450/530/630/730/850 nm) + machine-vision strobe controller + capacitor bank | 50-200 µs pulse, camera-synchronised; matched bandpass filters on cameras |

**Export control on the thermal core.** A Boson+-class core is US EAR-controlled (6A003 class) and its import into India requires a licence, with a correspondingly long lead time; the 9 Hz export variant is technically usable (fewer frames to average, and no motion penalty — bolometer τ ≈ 10 ms → 3-4 mm smear at the 0.3-0.4 m/s in-row imaging speed). The alternative unrestricted cores named above avoid the licence, with lower SDK maturity as the trade-off.

**Safety rating of the scanning devices.** A general-purpose scanning rangefinder such as the Hokuyo UST-10LX is **not** a safety-rated device — no IEC 61496 type rating, no PL d capability — and cannot form the basis of a protective stop on a machine working near people, which is why the protective function is carried by item 8 instead. Livox and RealSense are perception-only and are never in a safety function. Achieved safety performance: **PL d, Category 3** for the protective stop and for safety-rated reduced speed (0.3 m/s inside a reduced field, 0.6 m/s in clear field, safety-rated standstill at dock). The complete safety function list, validation and ISO 13849 calculation are in Section 9.

**Camera stack vs single camera on the Z-lift.** The four-camera stack images the wall in one pass with no mechanical settling. A single camera on the Z-lift costs 8-12 s of lift/settle/capture per plant, which is incompatible with the scouting throughput in 5.0. Production units get the stack; the pilot unit gets a two-camera stack plus the Z-lift to keep the first build simple, and the Z-lift is retained on production units for the 0.15 mm/px close-up work in 5.1.1.

#### 5.1.3 Illumination: narrowband strobe, not brute force

Beating broadband ambient tenfold at 0.6 m from a modest LED set is not physically possible: ten times full broadband ambient over ~1 m² for a 100 µs pulse implies thousands of watts of optical output. We therefore use the standard machine-vision approach — **narrowband strobe plus a matched bandpass filter on each camera**, so the lamp only has to beat ambient *inside a 30 nm window*.

| Quantity | Value | Basis |
|---|---|---|
| Worst-case in-polyhouse solar spectral irradiance at 630 nm | ~0.6 W·m⁻²·nm⁻¹ | ~1.0 outdoors × 0.6 cover transmission |
| Ambient within a 30 nm band | ~18 W/m² | 0.6 × 30 |
| Target in-band contrast ratio | **5:1 at 0.6 m**, in-band rather than broadband | engineering target |
| Required in-band irradiance from strobe | ~90 W/m² over ~1.1 m² | 5 × 18 |
| Optical output needed during pulse | ~100 W in-band per illuminated zone | achievable: MV strobe heads deliver 100-300 W optical peak |
| Peak electrical, 5-head set | ~1.2-1.5 kW for 100 µs | from a 40-60 F / 20,000 µF-class capacitor bank, not the traction battery directly |
| **Average electrical, 5-head set at 2 Hz capture** | **~5-8 W** | 1.3 kW × 100 µs × 2 Hz × 5 heads / efficiency |
| Energy per 100 m row (250-330 s at 0.3-0.4 m/s) | ~1.6-2.1 kJ | negligible against Section 3's pack |
| Duty-cycle limit | ≤ 0.1% per head, thermal interlock on head NTC | protects LED junction |

Motion blur at the 0.4 m/s in-row imaging speed and 100 µs is 40 µm — about 0.11 px at 0.35 mm/px, so the robot never stops for imaging. Nor does it need to: the wheeled base's own ride motion is the harder term, and it is handled by the strobe, not by stopping — a 100 µs exposure freezes mast sway and tyre-induced pitch on soil or sand just as it freezes forward travel. What the wheeled base *does* impose is a tighter pose requirement rather than a blur one: each frame's extrinsics come from the EKF pose (Section 3) at the trigger instant, and frames captured while the slip detector flags a wheel-slip event are tagged and excluded by the data-quality gate in 5.3, because their pose, not their sharpness, is untrustworthy.

**Photoperiod and DLI.** Per pulse, in-band energy density on a leaf is ~10 mJ/m² ≈ 0.05 µmol·m⁻² at 630 nm. A plant is within range for ~3 s (6 pulses) per pass at the slower in-row imaging speed → ~0.3 µmol·m⁻² per pass, against a DLI of 15-25 mol·m⁻²·d⁻¹. This is six orders of magnitude below the daily light integral and is horticulturally irrelevant. The real photoperiod risk on a night pass is the *continuous* navigation lighting, not the strobe: we cap continuous on-robot illumination at < 0.5 µmol·m⁻²·s⁻¹, prefer green (520-540 nm) navigation light, and obtain written sign-off from the client's agronomy team before any night operation on photoperiod-sensitive cut flowers (rose, gerbera; Section 5 extension crops).

Full-spectrum colour radiometry (for a true colour-break/ripeness grade) and any fluorescence work run on the **night pass**, where ambient is negligible and a broadband 5600 K strobe can be used without the in-band budget above.

#### 5.1.4 Optical radiation safety

| Emitter | Hazard assessment | Controls |
|---|---|---|
| 365-395 nm UV-A array (item 6) | Assumed **IEC 62471 Risk Group 3** until measured; actinic UV and near-UV eye hazard | R&D use only; energised only with the house in no-entry state; door interlocks on the block, presence detection via the safety scanner + PIR, warning beacon, bilingual signage, louvred/skirted enclosure limiting emission to the canopy volume; UV-blocking PPE for the technician; measured RG classification by an accredited lab before pilot use |
| Narrowband / white strobe (item 8 of 5.1.2) | Blue-light hazard **RG2** expected at 0.2 m; **repetitive flash hazard** in the 3-70 Hz photosensitivity band | Capture rate held at **≤ 2 Hz whenever personnel may be in the block**; higher rates only with the block in no-entry state; louvred heads, no upward emission; maintenance mode forces single-shot with eyewear |
| Both | — | IEC 62471 / 62471-2 risk assessment filed with the Section 9 safety file; strobe and UV both interlocked through the same safety relay as the protective stop |

UV fluorescence and hyperspectral are both labelled **R&D** and are subject to the same promote-only-after-validation rule as in 5.7: no automated action is driven from either in Phase 1 or Phase 2.

#### 5.1.5 Thermal uncertainty budget

An in-FOV reference corrects detector drift and nothing else. The honest budget for leaf temperature at 0.6 m:

| Error term | Magnitude | Contribution to leaf T |
|---|---|---|
| NETD (20 mK), with 4-frame averaging | 20 mK | 0.01 °C |
| Detector/ambient drift, **uncorrected** | ±2.0 °C | — |
| Detector drift **after** in-FOV Peltier blackbody (ε > 0.95, PT100, ±0.1 °C) | — | **0.30 °C** |
| Leaf emissivity uncertainty (ε = 0.96 ± 0.015) | — | **0.40 °C** |
| Reflected LWIR from glazing, structure, heating pipes (unknown T_surr ± 10 °C, (1−ε) = 0.04) | — | **0.40 °C** |
| Leaf angle / directional emissivity, incidence > 40° | — | **0.35 °C** |
| Germanium window + lens transmission uncertainty | — | **0.20 °C** |
| Atmospheric path, 0.6 m at 90% RH | — | < 0.10 °C |
| **RSS, absolute leaf temperature** | | **± 0.75-0.80 °C (1σ)** |
| **Day-over-day trend, same plant, same pose, same calibration set** (common-mode terms cancel) | | **± 0.25-0.30 °C** |
| **Leaf-to-air ΔT** (RSS with aspirated air T at ±0.15 °C) | | **± 0.80 °C absolute, ± 0.30 °C trend** |

We therefore do **not** claim ±0.3-0.5 °C absolute leaf temperature, and we do not headline CWSI. CWSI was developed for advective field crops with VPD-based non-water-stressed baselines; in a humid, low-advection polyhouse it is weakly diagnostic without site- and crop-specific baselines plus wet and dry reference surfaces. Our production metric is **leaf-to-air ΔT interpreted against measured VPD and PAR at the same location and time**. Any CWSI baseline will be derived on site across a season, with wet/dry reference leaves mounted on the reference-plant stations, and **no irrigation action is driven from thermal data until the ΔT signal has been validated against the weighing gutters** (5.2.1, acceptance criteria in 5.7).

#### 5.1.6 Wrist / close-inspection cluster (arm-mounted, Section 4) — Phase 3

Everything in this sub-section rides on the arm and therefore belongs to **Phase 3**. It is specified here, in full, for two reasons: the cluster is developed and bench-validated during **Phase 2** off-crop or in a test bay, so its optical and force budgets have to be settled before then; and the Phase 1 payload is defined partly by what it deliberately does *not* include. For the avoidance of doubt, in **Phases 1 and 2** none of the following exists on the machine, and the contact-free substitutes are:

| Phase 3 contact measurement | Phase 1-2 contact-free route |
|---|---|
| Stem calliper at 1.00 N (±0.1 mm) | stem diameter from mast vision at ±0.6 mm, with the dendrometer-instrumented reference plants (5.2.1) as continuous ground truth |
| Contact leaf-temp probe | radiometric leaf temperature and leaf-to-air ΔT from the thermal core (5.1.5), cross-checked by the client's own handheld contact probe on the reference leaves |
| Chlorophyll / fluorescence clamp head | a **chlorophyll index derived from the multispectral bands**, calibrated plant-by-plant against the agronomist's handheld SPAD-class meter on the reference subset and reported as an index with its calibration, not as a claimed SPAD unit; light-adapted fluorescence is not available before Phase 3 |
| Leaf-punch sampler, 24-well cassette | the robot **flags and maps** the suspect plant and raises a sampling request in the dashboard; a **staff member takes the leaf sample** by hand, with the plant ID, flag and lab result written back against the per-plant record |
| Wrist macro, leaf-underside inspection | mast-side Z-lift close-up at 0.15 mm/px on upper surfaces, plus the trap network and manual scouting for underside pests |
| Micro-sprayer, pollination head, 6-axis F/T | not available; the corresponding tasks stay manual |

The Phase 3 cluster:

| Sensor | Purpose | Example part | Key spec |
|---|---|---|---|
| RGB-D short range | Fruit/peduncle pose for grasp and cut, calyx detection | Intel RealSense D405 | 0.07-0.5 m, ±1.4% at 0.2 m |
| Macro RGB + ring light + transparent platen | Leaf-underside inspection | 12 MP module, 35-45 mm working distance, see budget below | see below |
| Close-up camera on Z-lift (mast side) — **the one item here that is mast-mounted and live from Phase 1** | 0.15 mm/px lesion imaging on sampled plants | 12.3 MP + 25 mm lens at 0.6 m | 0.083 mm/px, DOF ~90 mm at f/8 |
| Stem calliper tool | Stem diameter | Linear-encoder calliper, **closed-loop force control at 1.00 ± 0.10 N**, force and timestamp recorded | ±0.1 mm repeatability at fixed force |
| Contact leaf-temp probe | Thermal validation on reference plants only | Thin-film NTC pad on compliant pad | ±0.2 °C |
| Chlorophyll / fluorescence head | SPAD-equivalent; **light-adapted** fluorescence | SPAD-502-class optics; OEM PAM module with defined actinic level | ±1 SPAD unit; Fq′/Fm′, ΦPSII, ETR, NPQ |
| 6-axis F/T | Compliance for cutting and pulling; firmness proxy | ATI Mini45 / Bota Rokubi | 0.1 N resolution |
| Punch sampler | Leaf disc for lab confirmation | **Single-use indexed tips**, 24-well cassette with per-well plant ID | chain of custody per sample |

**Macro optical budget** (15-25 µm/px is not achievable with usable depth of field or against diffraction, so the budget is set at 30-40 µm/px):

| Parameter | Value |
|---|---|
| Sensor | 12 MP, 1.55 µm pixel |
| Magnification | 0.04-0.05 (object pixel 31-39 µm) |
| Working f-number | f/4 (f/8 is diffraction-limited to ~70 µm object resolution, worse than the pixel) |
| Diffraction-limited object resolution at f/4 | ~35 µm |
| **Effective resolution** | **30-40 µm/px** |
| Depth of field (CoC 2 px, f/4) | **4-5 mm** |
| Required leaf positioning tolerance | **± 2 mm normal to the optical axis** |
| Stabilisation | leaf drawn flat against a transparent platen by the compliant end-effector, plus a 3-plane focus stack; no free-air macro imaging |
| Cycle time per leaf | 8-14 s (approach, capture, release) |
| Leaves imaged per plant per work pass | **1-2**, on a sampled subset — not every leaf |

Detection targets for the wrist macro, limited to the defensible set and claimed from **Phase 3** only: **adult whitefly and thrips, whitefly nymphs and pupae (~0.3 mm), two-spotted mite adults/colonies and webbing, powdery mildew colonies, downy mildew sporulation.** **Not claimed:** mite eggs (~0.12 mm, translucent) and thrips eggs (inserted in tissue, invisible to any camera). Those are inferred from adult counts and trap pressure, not imaged.

**Fluorescence, light-adapted by day (Phase 3).** Dark-adapted Fv/Fm requires 20-30 minutes of dark adaptation and **cannot** be obtained in a few-second daytime visit, so it is not part of the daytime payload. Daytime measurement is light-adapted only — Fq′/Fm′, ΦPSII, ETR, NPQ — with the actinic PPFD at the leaf recorded alongside each reading. True Fv/Fm is scheduled on the **night pass** on 20-40 reference plants using a dark-adapting clamp cuvette. For both fluorescence and SPAD, leaf selection is fixed by convention (5.7): the youngest fully expanded leaf, 3rd leaf below the head for tomato, mid-canopy sun leaf for capsicum, measured at the mid-lamina between the midrib and margin, avoiding veins. The same leaf convention governs the Phase 1 imaging-derived chlorophyll index and the handheld-meter readings it is calibrated against, so the Phase 1 series and the Phase 3 contact series are comparable rather than merely adjacent.

**Virus: flag, never diagnose.** RGB virus classification is unreliable — TYLCV, ToBRFV, CMV, PepMV, several nutrient disorders and herbicide injury look alike, and symptoms appear late. The contract is: *flag → sample → confirmation by lateral-flow, ELISA or RT-LAMP/PCR → confirmed label feeds the model and triggers the biosecurity workflow (Section 9).* Who takes the sample is a phase question, and the flag-only rule is not. In **Phases 1 and 2** the robot flags the plant, maps it, images it close-up and raises a sampling request; a **staff member takes the leaf sample** by hand, guided to the exact plant by the flag. **Robotic leaf-punch sampling is Phase 3**, behind the hygiene protocol in 5.1.7. The flag-only restriction on virus diagnosis holds permanently in every phase.

#### 5.1.7 Contact sensing is a disease vector: hygiene protocol (Phase 3, validated in Phase 2)

**Phase placement first, because it is the whole reason the Phase 1 payload is contact-free.** In Phases 1 and 2 the robot touches no plant, so the tool-borne transmission risk below does not exist and the only vector the machine presents is its tyres and chassis. The protocol is nonetheless specified now and **validated during Phase 2** — carousel timing, disinfectant contact time, material compatibility and the heat-sterilisation step for cutting blades are proven off-crop or in a test bay, and that validation is a **hard gate on Phase 3**: no contact or cutting tool goes into the crop until its sterilisation protocol has passed, and the gate is the client's biosecurity officer's to sign. From Phase 3 the following applies in full.

The calliper, the thermistor pad, the fluorescence clamp and above all the punch sampler touch sap on successive plants. Tobamoviruses (ToBRFV, TMV, PepMV) and *Clavibacter michiganensis* are mechanically transmitted and persist on tools and surfaces; one undisinfected calliper pass down a row is a textbook way to move ToBRFV through a crop. Protocol:

- **Disinfectant:** peroxygen (Virkon S class) or benzoic-acid formulation (Menno Florades class) at label concentration. **Ethanol and IPA are not effective against tobamoviruses** and are not used as the primary agent. Material compatibility and corrosion are a payload design input — stainless, PEEK and anodised surfaces only in the wetted path.
- **The contact-time problem:** label contact time for tobamovirus efficacy is **1-10 minutes**, not seconds. A single tool dipped between plants cannot meet it. Engineering answer: a **12-head indexed tool carousel** — each head is used for one plant (5 s of contact work), then parked in a soaking bath while the other eleven cycle. With 12 heads and 5 s per plant the soak time per head is 60 s; with 24 heads, 120 s. We size the carousel to the label time the client's biosecurity officer specifies.
- **Added cycle time:** indexing + rinse + air-blow = **4-6 s per plant** on top of the measurement. At 50,000 plants this is prohibitive for routine use.
- **Therefore, from Phase 3: routine contact sensing is restricted to a reference subset** — 200-400 designated plants (4-8 per bay), each block served by block-dedicated tool heads that never cross block boundaries. Whole-population stem diameter comes from vision (±0.5 mm) in every phase — calibrated against the dendrometer-instrumented reference plants (5.2.1) and the client's certified calliper readings in Phases 1-2, and against the robot's own contact subset as well from Phase 3.
- **Punch sampling:** single-use indexed tips only, never reused, one tip per plant, discarded into the cassette with the disc.
- **Suspect plants are scheduled last** in any pass, followed by a mandatory dock disinfection cycle before the robot re-enters a clean block. A confirmed-positive block puts the robot into a block-locked mode (Section 9).
- **Single-robot operation concentrates this risk, and the protocol is sized for that.** Because one machine visits every block on the farm, it is the only plausible mechanical vector between blocks, so the controls above are scheduler-enforced preconditions rather than good practice. In Phases 1 and 2 only the wheel-and-chassis controls apply, because there are no tools and no plant contact; from Phase 3 the tool controls apply on top. The block-dedicated tool heads live in a **dock magazine** and are indexed in and out at the dock when the robot changes block, the dock disinfection cycle is a hard precondition on the first clean-block task of a duty block, and a confirmed-positive block is served **last in the day** so that the only work that can follow it is the disinfection cycle itself. The wheeled base adds one vector a guided machine would not have: **tyres pick up and carry substrate, cocopeat spill and standing water between blocks**, which is a recognised route for *Pythium*, *Fusarium* and *Clavibacter*. The dock therefore includes a **wheel wash-and-disinfect tray** run on the same block-change and confirmed-positive triggers as the tool carousel, the tyre compound and tread are specified to shed rather than retain substrate (Section 3), and the wheel-wash event is logged against the block transition so an outbreak investigation can reconstruct where the machine had been.
- **Block-locked mode has a cost we state rather than hide:** with one robot, locking it out of a positive block does not merely idle a share of the group — it removes that block from the imaging rotation entirely. The scheduler's answer is that a locked block is still *scouted* from the path at a stated standoff with no contact work and no block entry beyond the designated path, on a dedicated set of wheel-wash and optical-cleaning steps on exit; only arm work and contact sensing are suspended — which from Phase 3 is a real restriction on what the machine can do in that block, and in Phases 1 and 2 means the lock costs nothing beyond block entry, since path-side imaging is all the robot does there anyway. Blocks under lock are flagged in the dashboard with their last-imaged date so the grower knows exactly what the system can and cannot currently see.

#### 5.1.8 Mobile climate profiler — with response times stated

Because the robot traverses every row, it is also the highest-leverage climate instrument on the farm. But sensor response time limits what driving measurement can deliver.

| Measurand | Sensor | Accuracy | Time constant τ (in aspirated shield) | Spatial resolution while driving at 0.35 m/s (3τ) |
|---|---|---|---|---|
| Air T | Sensirion SHT45 (HMP110 at top reference) | ±0.1 °C | 2-5 s | 2-5 m |
| RH | SHT45 with PTFE filter cap | ±1.0% RH | 8-15 s | **8-16 m** |
| PAR | Apogee SQ-500 | ±5% | < 1 s | ~1 m |
| CO2 | Vaisala GMP252 | ±(2 ppm + 2% rdg) | ~20 s (τ63) | 21 m |
| Air velocity | ultrasonic / hot-wire | 0.05-5 m/s | ~1 s | ~1 m |

The slower in-row imaging speed of the wheeled base helps here — every figure above is better than it would be at transit speed — but it does not change the conclusion: a driven pass yields a **bay-scale** T/RH/CO2 profile, not a per-metre one; PAR and air velocity are genuinely high-resolution. To obtain the vertical climate map at the quoted accuracy we take **stationary dwell readings: 4 points per bay × 45-60 s each (3-5τ for the slowest channel)**, at heights 0.5 / 1.5 / 2.5 / 3.5 m (the four points *are* the four heights, read at one station per bay). On the wheeled base the 3.5 m point is above the drive-with-mast-lowered limit, so each station follows the Section 3 sequence: stop, deploy the four stabiliser legs and level the chassis on the IMU (~20 s), step the mast through the four heights (3 steps × ~10 s), dwell 50 s at each, retract (~15 s). That is **4 × 50 s + ~65 s ≈ 265 s per bay**, and 24 bays plus inter-bay transit and row-head manoeuvres ≈ **~2 h of machine time**, which is the dwell line in the 5.0 day budget; it is scheduled once per day and interleaved with the scouting rotation. Stations are placed mid-bay on the path, and the levelling step is what makes the four heights comparable between bays on soft or uneven ground — an unlevelled tyred chassis would put a systematic height and tilt error into the vertical profile, so the measured chassis attitude is recorded with every dwell reading. Driven readings are retained but **labelled response-limited** with their effective spatial resolution attached, and are never used for a drift alarm.

A single dwell survey produces a vertical, per-bay climate map that exposes screen, fan and heating-pipe problems that two reference-bay sensors cannot see. This is engineering judgement on our part, to be quantified in the pilot — not a claimed saving.

#### 5.1.9 Survivability: sulphur, fogging, dust, condensation

Indian polyhouses run sulphur vaporisers against powdery mildew and hot/cold fogging for pest control. This is the single most underrated threat to a sensor payload.

| Threat | Effect | Design response |
|---|---|---|
| Sublimed sulphur | Films on optics; attacks silver — silver-plated connector contacts, silver-terminated thick-film resistors, exposed PCB silver immersion finish all corrode | Sacrificial, field-replaceable front windows (borosilicate / AR-coated fused silica; DLC-coated germanium for thermal — no silver-based IR coatings); **anti-sulphur resistors**, gold-plated or sealed contacts, conformal-coated PCBs, sealed relays; IP66 enclosures with gas-tight gland entries |
| Hot/cold fogging residue | Film on every surface, including LiDAR and scanner windows | Robot **excluded from the block during fogging and until the label re-entry interval expires** (typically 4-12 h); exclusion enforced by the Section 7 event scheduler reading the spray log, not by operator memory. Technicians servicing the robot after a fog event wear the same PPE as for crop re-entry; this is written into the service procedure (Section 9) |
| Dust (naturally ventilated houses, open sides) | Optics fouling, fan ingress | Filtered aspiration intakes (replaceable element, 2-week cadence), positive-pressure optical head |
| **Condensation / dew** | At 90-95% RH with 6-10 °C morning swings, windows fog and stay fogged for the first 1-3 h of the day — exactly the morning growth/thermal slot | **Resistive-film heated windows held 3 K above dew point** (dew point from the on-mast SHT45, closed loop); **dry-air purge** of the optical head via a membrane dryer/desiccant cartridge with a colour indicator; **dew-point-based scheduling** — the imaging pass is deferred while T_window < T_dew + 2 K; **automatic lens-clarity check** at every dock and at each row start (MTF/contrast on a fixed target), and frames below threshold are tagged `OPTICS_FOULED` and excluded by the data-quality gate in 5.3 |
| Cleaning cadence | — | Automatic air-blow at every row start; wet wipe of windows at dock, nightly; window replacement every 8-16 weeks in sulphur-vaporising houses (carried as a consumable in Section 11) |

#### 5.1.10 Interfaces, time synchronisation, onboard storage and payload power

**Interfaces.** A USB3 camera such as the Alvium 1800 **U**-500 cannot serve here: USB3 cameras have no PTP, and passive USB3 runs top out at 3-5 m on a 4 m mast. All mast cameras are **GigE Vision with PoE**, on a managed, PTP-capable industrial PoE+ switch (Netgear M4250 / Cisco IE-3400 class) with a 10 GbE uplink to the Jetson.

| Stream | Rate |
|---|---|
| 4 × 12.3 MP mono8 Bayer at 2 Hz | 4 × 24 MB/s = **0.77 Gb/s** |
| Thermal 640×512 × 16-bit at 9-30 Hz | 0.05-0.16 Gb/s |
| Multispectral, 1 capture / 5 plants | < 0.05 Gb/s |
| RealSense / Livox (USB3 / Ethernet) | 0.3 Gb/s |
| **Aggregate** | **~1.3 Gb/s against a 10 GbE uplink and switch backplane** — 13% utilisation |

**Time sync.** The Jetson AGX Orin's hardware-timestamping MAC is the **PTP grandmaster**; the switch runs as a **boundary clock**; GigE cameras, the Livox and the safety scanner's diagnostic channel are PTP slaves. Target skew < 50 µs network-wide. The four-camera stack is additionally wired to a **common hardware trigger line** from the strobe controller, giving intra-stack simultaneity < 1 µs independent of PTP. USB and serial sensors are timestamped at the driver with measured, documented offsets. **Commissioning verification:** a single strobe flash imaged by all four cameras plus a GPS-free round-trip PTP measurement, with the measured skew recorded in the commissioning report — we quote the measured number, not the datasheet one. Fixed IoT nodes use NTP via the gateway and need only ±1 s.

Every image and scalar carries: UTC timestamp, robot pose, bay/row/slot, plant ID, illumination state, calibration-set hash, and data-quality flags. This provenance is what makes the dataset usable in year three.

**Onboard storage.**

| Item | Spec |
|---|---|
| Capture rate, all frames kept (pilot / data-collection mode) | ~2.0-2.3 TB per full-house scouting pass — but that pass is now spread over 3-4 days, i.e. **~0.55-0.65 TB/day** |
| Retained after on-robot keyframe selection | ~215 GB/day (5.2.6) |
| Drives | 2 × 4 TB enterprise NVMe (1 DWPD, ≈ 7 PBW each), RAID 0 for data; separate 1 TB boot/log drive |
| Endurance check | 0.65 TB/day sustained × 3 yr = 0.71 PB written — within a single drive's rating with ~10× margin; a 600 TBW consumer drive would be exhausted inside the service life |
| Retention on robot at full rate | 12-14 days — the longer imaging cycle of single-robot operation makes the drives generous rather than tight, so a missed dock, a fogging exclusion or a day of downtime is comfortably not a data-loss event |
| Behaviour when full | graded shedding: R&D streams (hyperspectral, UV) → multispectral → full-res RGB downscaled to 3 MP → never the derived per-plant records or detection crops, which are < 1% of volume |

**Payload electrical load** (handed to Section 3; traction and arms are separate):

| Subsystem | Average W | Peak W |
|---|---|---|
| Jetson AGX Orin 64 GB (inference) | 55 | 75 |
| 4 × GigE cameras (PoE) | 16 | 24 |
| Thermal core + enclosure heater | 13 | 18 |
| Multispectral | 8 | 12 |
| RealSense + wrist macro + ring light (wrist items from Phase 3; ~4 W average in Phases 1-2) | 8 | 14 |
| Livox Mid-360 | 7 | 8 |
| Safety scanner | 8 | 10 |
| Narrowband strobe set | 7 | 1,400 (100 µs, from capacitor bank) |
| Heated windows + dry-air purge | 25 | 45 |
| Climate profiler (aspiration fans, PAR, GMP252, anemometer) | 12 | 18 |
| PoE switch + IO/trigger board | 15 | 20 |
| **Payload total** | **~175 W** | **~265 W continuous + strobe transient** |

Over the 20 h Phase 3 day this is ~3.5 kWh of payload energy; over the ~9-10 h single duty block of Phases 1 and 2 it is ~1.6-1.8 kWh. Both are first-order inputs to Section 3's pack sizing and dock scheduling, and the pack is sized on the Phase 3 figure so that no battery change is needed at the Phase 3 gate.

#### 5.1.11 Calibration, traceability and ownership

| Item | Method | Cadence |
|---|---|---|
| Colour / white balance | X-Rite ColorChecker on the dock, imaged automatically | every dock (2-6×/day) |
| **Flat-field / vignetting** | Per-camera, per-lens flat field on a uniformly illuminated dock panel; **lamp-decay and panel-soiling correction** | every dock; panel wiped and dew-checked daily, replaced quarterly |
| Radiometric reflectance | Spectralon-class 50%/18% panels at row start, **after** flat-field correction; panel condensation/soiling check gated by the clarity test | every row start |
| Thermal | In-FOV Peltier blackbody (continuous) + contact probe cross-check on 10 reference leaves — by the client's handheld probe in Phases 1-2, by the wrist probe from Phase 3 | continuous + daily |
| Geometric intrinsics / stereo extrinsics | ChArUco at dock / full re-calibration | monthly / quarterly |
| Hand-eye (arm-to-camera) — **Phase 3** | Target on gripper | monthly and after any crash or tool-changer event |
| Multispectral band registration | Dock target | monthly |
| Fixed-node audit | **Stationary** 60 s dwell beside each node, 3 repeats over 3 days | monthly |
| Travelling reference re-certification | **NABL / ISO 17025 accredited lab** | annual |

**Traceability and reference instruments.** Travelling references: Vaisala HMP155 (T/RH, factory certificate), Apogee SQ-500 with manufacturer calibration, certified 1,000 ppm CO2 span gas with analysis certificate, a traceable surface-temperature standard for the blackbody check, and a 0.01 mm digital calliper with a certificate for the stem-diameter reference. All travelling references are re-certified annually by an NABL-accredited lab and are never used as working sensors.

**Rotation pool.** 10% spare nodes of each type so a unit can be pulled for calibration without creating a data gap; the replacement inherits the slot ID and a calibration-transition marker is written to the time series.

**Recurring calibration and consumable load (2 ha), itemised so it is planned rather than discovered:** NABL re-certification of the travelling references, annually; inline pH electrode replacement, 2 per inline point per year across 6 points; PAR sensor recalibration every 2 years; CO2 span gas and field calibration, annually; sensor attrition of 5-8%/yr across 89 nodes; optical windows and filter elements on the cadences in 5.1.9. This recurring schedule is carried into Section 11 as a named, quantified line item rather than a sentence about cadence.

### 5.2 Fixed IoT network

#### 5.2.1 Node types, density and derived count

| Node | Measurands | Example sensors | Density rule | Count (2 ha) | Sampling | Power |
|---|---|---|---|---|---|---|
| Bay climate node | Air T, RH (→VPD), PAR, leaf wetness, (lux: legacy only) | SHT45 / HMP110, Apogee SQ-100, **METER PHYTOS 31** leaf wetness | 1 per 750 m² | **24** | 60 s local, 10 min uplink | 18650 ×2 + 5 W PV, or PoE |
| Bay climate + CO2 | as above + CO2 | **Vaisala GMP252** (±(2 ppm + 2% rdg)); **ASC disabled** | 1 per 5,000 m² | **4** | 60 s | **PoE / mains — not battery** |
| Vertical profile stack | T/RH/PAR/CO2 at 3 heights | as above | 2 reference bays | **2** | 60 s | PoE |
| Substrate node | WC, EC, substrate T | **Delta-T WET150** or **METER TEROS 12** (slab-compatible form factor) with **documented cocopeat calibration**; Grodan GroSens only where stone wool is used | 1 per 2 bays + 1 per valve group | **18** | 300 s | battery or wired |
| Drain / return node | Drain volume, drain EC, drain %, **drain pH (inline)** | Tipping bucket or flow sensor + inline EC + industrial glass pH electrode | 1 per irrigation section | **8** | per irrigation + 60 s | wired |
| Fertigation meter | Supply flow, supply EC/pH, per-valve shot volume, tank levels | Pulse meter, inline EC/pH, ultrasonic level | 1 per mixing unit | **2** | per shot | mains |
| Weighing gutter | Plant + substrate mass → transpiration, uptake | see spec below | 2-4 per house | **3** | 60 s, 15 min aggregate | wired |
| Reference-plant physiology | Stem micro-variation, sap flow, wet/dry thermal references | Ecomatik DD-S dendrometer (±2 µm), ICT/Dynamax sap flow | 4 plants per set | **2 sets (8 plants)** | 300 s | wired |
| Sticky-trap camera | Insect **morphotype** counts | ESP32-S3 + OV5640 or Pi Zero 2 W + HQ cam, backlit trap, **trap-ID barcode in frame** | 1 per bay | **24** | 1 image / 4 h | PV + battery or PoE |
| Outdoor weather station | T, RH, global radiation, wind, rain | Vaisala WXT536 or Davis Vantage Pro2 | 1 per site | **1** | 60 s | mains + battery |
| Climate-computer read gateway | Screen position, vent angle, pipe T, fan state, pump pressure, setpoints | **read-only** Modbus TCP / OPC-UA tap (5.2.5) | 1 per site | **1** | 60 s | mains |
| | | | **Total nodes** | **89** | | |
| LoRaWAN gateway | — | **RAK7289V2 (IP67)** or Kerlink Wirnet iStation — *not* the indoor-rated RAK7268 | 1 per 2-4 ha + 1 redundant | 2 | — | PoE |
| Wi-Fi AP | — | IP65 Wi-Fi 6, per 2 bays | 12 | — | PoE |

Weighing gutter, specified the way commercial units are actually built (load cells are rated in kg, not kg·m, which is torque; and 1 g on 500 kg would be 1:500,000 against an OIML C3 reality of 1:3,000-1:10,000):

| Parameter | Value |
|---|---|
| Plants per gutter | 5 |
| Total live load (plants + slab + water) | 60-150 kg |
| Load cells | 4 × 50 kg stainless shear beam, **OIML C3** |
| Achievable resolution after 60 s averaging | **5-10 g** (≈ 1-2 g/plant) |
| Transpiration resolution on a 15 min window | **5-10 g·plant⁻¹·h⁻¹**, against a peak rate of 100-200 g·plant⁻¹·h⁻¹ → **5-10% of peak** |
| Temperature compensation | cell-integrated + gutter-mounted PT1000, span/zero compensated, documented drift < 0.02% FS/°C |
| Zero drift | re-zeroed nightly on a known tare; creep bounded by cell spec |
| **Drainage handling** | drain water on the gutter corrupts mass: the gutter is **free-draining with a captive drain tray weighed separately** (or excluded), and mass data during and for 20 min after an irrigation shot is flagged `IRRIGATION_TRANSIENT` and excluded from transpiration fitting |

**pH, stated plainly.** In-slab ISE pH probes do not survive commercial fertigation service, and a 4-8 week recalibration interval is optimistic. We **do not** offer continuous in-slab pH. pH is measured **inline on supply and drain** with industrial glass electrodes (auto-clean where the mixing unit supports it), plus **weekly manual slab-squeeze sampling** per the standard WUR protocol, entered to the platform by the client's crop registration team. Substrate pH in the digital twin is therefore a weekly, sampled quantity with an explicit measurement type — not a continuous channel.

**Cocopeat calibration, with an owner.** Capacitance WC/EC sensors are factory-calibrated for mineral soil or stone wool. For cocopeat we perform a **10-point gravimetric calibration per coir lot**: samples packed to the client's own slab bulk density, oven-dried at 105 °C for 24 h, paired with sensor readings across the working WC range; EC calibrated against 1:1.5 volume extract measured on a certified bench meter. Performed by our applications engineer jointly with the client's agronomy team, repeated for each new coir lot or source, and the calibration curve ID is stored with every reading.

#### 5.2.2 Layer B scope: what is installed, and the two admissible scope levels

Each node type below is counted and each count carries its installation content (bracket, trunking, enclosure, commissioning), so the scope is unambiguous even before any commercial discussion.

| Node type | Qty | Installation content per unit |
|---|---|---|
| Bay climate node | 24 | bracket, trunking, enclosure, commissioning |
| Bay climate + CO2 (GMP252-class, PoE) | 4 | as above + PoE drop |
| Vertical profile stack | 2 | 3-height mast, PoE drop, commissioning |
| Substrate node (2 sensors + radio) | 18 | slab insertion per calibration protocol, enclosure |
| Drain / return node | 8 | plumbing tie-in, inline EC/pH cell, wiring |
| Fertigation meter tap | 2 | pulse meter, inline EC/pH, level sensor, wiring |
| Weighing gutter | 3 | 4 load cells, free-draining gutter mod, drain tray, wiring |
| Reference-plant physiology set | 2 | dendrometers, sap flow, wet/dry references, wiring |
| Sticky-trap camera | 24 | backlit trap frame, barcode, PV/PoE |
| Weather station | 1 | mast, lightning protection, wiring |
| Climate-computer read gateway | 1 | isolated one-way tap, VLAN, documentation |
| LoRaWAN gateway (IP67) | 2 | mast mount, PoE, antenna survey |
| IP65 Wi-Fi 6 AP | 12 | mount, PoE, VLAN |
| **Layer B total, 2 ha** | **89 nodes + 14 infra** | — |

**The full set above is a research-grade instrument count, and it is heavier than a first installation needs.** Two admissible scope levels, which Section 11 carries as alternatives: **(a) full Layer B as tabulated**, which supports every acceptance gate in 5.7; or **(b) a de-scoped pilot set** — bay climate nodes, substrate and drain nodes, one weather station, the fertigation tap, gateways and APs — with the weighing gutters, reference-plant physiology, vertical profile stacks and the 24 trap cameras reinstated as a separately scoped research option. **We recommend (b) for the pilot and state the deleted instruments explicitly, because three of §5.7's acceptance gates depend on them.** Commercial figures will be provided separately on request.

The recurring calibration, consumable and attrition schedule in 5.1.11 applies to this installed set and is carried into Section 11 alongside it.

#### 5.2.3 Connectivity, power and a real node energy budget

```mermaid
flowchart LR
  A[Bay climate nodes<br/>ESP32-C6 + SX1262 LoRa] --> G[Edge gateway<br/>x86 or Pi 5 + RAK7289V2 / Kerlink]
  B[Substrate & drain nodes] --> G
  C[Sticky-trap cameras<br/>Wi-Fi 2.4 GHz] --> W[IP65 Wi-Fi 6 APs<br/>per 2 bays]
  W --> G
  D[Weather station<br/>Modbus] --> G
  E[Climate computer<br/>READ-ONLY OPC-UA / Modbus TCP<br/>isolated VLAN] --> G
  R[Robot<br/>Wi-Fi 6 + dock 2.5 GbE] --> W
  R -. bulk data at dock .-> G
  G --> L[On-prem server:<br/>MQTT broker, TSDB, object store]
  L --> CL[Cloud: training, remote ops, dashboards]
```

- **Scalar telemetry: LoRaWAN** (IN865 / AS923), private network, **RAK7289V2 or Kerlink** outdoor IP67 gateway (the indoor-rated RAK7268 is unsuitable at 90%+ RH). Node MCU is **ESP32-C6 + SX1262** — the C6 has no LoRa radio of its own. Payloads 12-24 B, compact custom codec. Channel load: 89 nodes × 1 uplink / 10 min = 12,800 uplinks/day; at ~100 ms airtime (SF7-SF9 near gateway) that is ~1,280 s/day ≈ **1.5% channel occupancy** — comfortable, with staggered slots. We re-size per site rather than assume.
- **Node energy budget** (60 s local sampling with a 60 s uplink is radio-dominated and does not support a multi-year battery life, so the uplink is aggregated to 10 min):

| Node class | Local sampling | Uplink | Charge per day | On 2 × 18650 (6.5 Ah) | Verdict |
|---|---|---|---|---|---|
| T/RH/PAR/leaf-wetness | 60 s | **10 min, aggregated** | TX 0.5 mAh + MCU wake 0.3 mAh + quiescent 0.4 mAh ≈ **1.2 mAh** | ~0.45 Ah/yr → nominally > 10 yr | **limited by calendar life, not charge: 3-4 yr realistic** |
| Same, but **1 min uplink** | 60 s | 60 s | TX ~3.3 mAh + overhead ≈ **4.5 mAh** | ~1.6 Ah/yr | 3 yr theoretical, but radio-dominated and wasteful — rejected |
| **With SCD41 CO2 at 60 s** | 60 s | 10 min | SCD41 single-shot ≈ 0.8 J × 1440 = 1.15 kJ/day ≈ **97 mAh/day** | **~35 Ah/yr — 5× the pack per year** | **CO2 nodes must be PoE/mains.** Confirmed by arithmetic, not assertion |
| Substrate node | 300 s | 10 min | ~1.6 mAh | ~0.6 Ah/yr | 3 yr |
| Trap camera | 1 img / 4 h | Wi-Fi burst | ~25 mAh/day (Wi-Fi associate + 1.5 MB) | PV-assisted required | PV + battery or PoE |

- **High-temperature derating, stated.** A polyhouse node sees 45-55 °C in summer. Li-ion charging is blocked above 45 °C by any compliant charger, so a PV node simply stops charging on the hottest afternoons; calendar life at 50 °C is roughly one quarter of the 25 °C figure. We therefore specify **LiFePO4 (wider charge window, better calendar life at temperature)** or primary **Li-SOCl₂** cells for non-rechargeable nodes, mount every node in a **ventilated white enclosure under the gutter or on the north column face** rather than in direct sun, and plan a **36-month battery replacement cycle** on PV nodes and **48-month** on primary-cell nodes.
- **Image-bearing nodes: Wi-Fi.** IP65 Wi-Fi 6 APs per 2 bays on a dedicated VLAN; 2.4 GHz for nodes, 5 GHz for the robot where line of sight exists down the path. Wet canopy attenuates 5 GHz badly, so **the robot buffers everything locally and bulk-uploads over 2.5 GbE at the dock.** The robot never depends on Wi-Fi to do its job — only to report promptly.
- **PV reality:** inside a whitewashed polyhouse, PV yields roughly 15-30% of outdoor output. We size panels on **measured interior irradiance** at the actual mounting position, not datasheet figures, and assume battery-only operation through the monsoon.
- **Resilience:** nodes retain 24-72 h in flash and backfill after an outage; the gateway holds 30 days; MQTT QoS 1 with persistent sessions; the edge stack and the robot keep working with no internet link (Section 9).

#### 5.2.4 Network and node security

Several hundred radio endpoints and a tap into the system that holds the crop is a crop-level risk, not an IT one — a node that can be made to report false climate data can be made to drive a wrong irrigation decision.

- **LoRaWAN 1.0.4/1.1**, unique per-device AppKey/NwkKey provisioned at manufacture from a secure element (ATECC608B, or ESP32-C6 eFuse with flash encryption); **no default or shared keys**; on-prem join server; key rotation on rejoin and on RMA.
- **Firmware signing** (Ed25519) with A/B OTA slots, anti-rollback counters and a staged rollout (1 node → 10% → all); signing keys in an HSM/offline store, not in CI.
- **MQTT over TLS 1.3** with per-device client certificates and least-privilege topic ACLs (a node may publish only its own topic and subscribe to nothing).
- **Segmentation:** separate VLANs for nodes, robot/dock, climate-computer read tap, and office; no inbound WAN; remote support via an outbound-only, mutually authenticated tunnel with session logging.
- **Spoofing mitigation that actually limits damage:** cross-node median voting within a bay plus the data-quality gate in 5.3 — a single node deviating from its peers is quarantined automatically rather than acted on. This is the control that makes a compromised node an availability problem instead of a crop problem.
- Quarterly firmware/dependency CVE review; penetration test of the broker and gateway before go-live.

#### 5.2.5 Reading the grower's climate computer — read-only by construction

Wherever the client runs a Priva / Hoogendoorn / Ridder / Netafim NetBeat controller we **read from it rather than duplicate it**. Duplicating sensors the grower already trusts creates two versions of the truth. But this touches a system that holds the crop, so:

- **Read-only by construction:** read-only OPC-UA credentials where the controller supports role-based access; otherwise a **one-way gateway** (serial/Ethernet data diode or a receive-only RS-485 tap) so no write path exists physically.
- **Galvanic isolation** on every serial tap; separate VLAN; no shared power supply with the controller.
- **Written sign-off from the climate-computer manufacturer and from the grower** before commissioning, with the tap configuration documented in the handover pack.
- We add only what the existing system does not measure: vertical profiles, substrate detail at valve-group resolution, trap imagery, plant-level physiology. Integration detail is in Section 8.

#### 5.2.6 Data volumes

Derived from 5.0: **12,500 plants imaged per day** (50,000 stems on the 4-day full-house imaging cycle of one wheeled robot), plus — **from Phase 3 only** — ~2,900 arm interventions/day from the same robot (midpoint of 1,900-3,900). The imaging rows therefore hold in every phase; the single wrist-imagery row below is a Phase 3 addition, and the Phase 1-2 production total is correspondingly **~180 GB/day** rather than ~215. Imaging driving time is ~2.5 h/day (8,930 s), which is what sets the transient capture-buffer and raw-LiDAR rows. Per-frame byte sizes are shown so every row can be checked. Engineering estimates, not measured figures.

| Stream | Per-frame / per-unit size | Arithmetic | Retained per day |
|---|---|---|---|
| Fixed scalar telemetry | 30 B/point | 89 nodes × 8 ch × 1,440/day × 30 B | **0.03 GB** |
| Trap-camera images | 1.5 MB | 24 cams × 6 img × 1.5 MB | **0.22 GB** |
| Scouting RGB, **retained keyframes** | 12.3 MP JPEG q88 ≈ **2.0 MB** | 12,500 plants × 4 cams × 1 keyframe × 2.0 MB | **100 GB** |
| Scouting RGB, *capture buffer* (transient, on robot only) | 2.0 MB | 8,930 s × 2 Hz × 4 cams × 2.0 MB | *(~143 GB/day, ring buffer, not retained)* |
| Scouting RGB-D depth | 1.5 MB | 12,500 × 2 × 1.5 MB | **38 GB** |
| Thermal, radiometric 16-bit | 640×512×2 B = 655 kB raw → **0.40 MB** PNG-16 | 12,500 × 2 × 0.40 MB | **10 GB** |
| Multispectral (1 capture per 5 plants) | 1456×1088×2 B × 5 bands = 15.8 MB raw → **12.0 MB** compressed TIFF set | 2,500 captures × 12.0 MB | **30 GB** |
| LiDAR, **raw points** | 200k pts/s × 16 B = 3.2 MB/s | 8,930 s × 3.2 MB/s = 28.6 GB raw | *not retained raw* |
| LiDAR, **merged per-pass cloud** (5 mm voxel, canopy only) | — | decimated merge | **1.5 GB** |
| Wrist imagery, work interventions (**Phase 3 only**; zero in Phases 1-2) | 6 frames × 1.5 MB + depth ≈ 12 MB/intervention | 1 robot × ~2,900 × 12 MB | **35 GB** |
| **Production total (no R&D streams)** | | | **~215 GB/day for 2 ha, i.e. ~108 GB/day/ha, which is the full-retention figure and sits above §1.7's 10-15 GB/day/ha and §8.9's ~18 GB/day/ha.** The difference is the retention rule, not the capture rate: §1.7 keeps **one ~300 KB compressed keyframe per plant per pass** plus full multi-view for the 5-10% detail cohort and all flagged plants, while this table keeps a 2.0 MB keyframe from each of four cameras for every plant imaged. **§8.9's tiering is the policy of record** — hot: 7 days raw plus 30 days triaged; warm: 12 months derived and curated; cold: 5 years curated plus all records — giving **15-25 GB/day/ha retained, 8 TB/year/ha for sizing, a 40-60 TB on-site store for a 2-5 ha site, and 1-2 GB/day to the client's cloud tenancy.** The 215 GB/day figure stands only for the full-retention data-collection mode and is labelled as such in every sizing table; during the Phase 1 pilot, which is exactly that mode but without the Phase 3 wrist stream, the figure is ~180 GB/day. Note that this table is set by the visit cadence of single-robot operation: the per-plant payload is independent of robot count, and adding a second robot would roughly double these figures |
| Hyperspectral (R&D unit, when run) | push-broom line 1024 px × 224 bands × 2 B = 0.46 MB/line, ~1,000 lines/plant ≈ **460 MB/plant** | 200 plants × 460 MB | **~92 GB per R&D session** |

Every row above carries its per-frame basis so the arithmetic can be checked, including the 3.2 MB/s LiDAR point rate, the 12.3 MP JPEG size and the per-line size behind the hyperspectral row.

**Storage sizing from these numbers:** 215 GB/day → **full-resolution retention 30 days = 6.5 TB**; 3 MP downscaled copies of everything for 12 months ≈ 5.5 TB; detection crops, labelled frames and derived series indefinitely ≈ 2-3 TB/yr. A **20-30 TB usable** on-prem NAS/MinIO store covers the single-robot design case with headroom and sits inside the 40-60 TB envelope §8.9 sizes for a 2-5 ha site, so a client who later adds a second or third robot does not have to re-platform the store. Cloud egress: derived per-plant records (a few MB/day), thumbnails and detection crops (1-3 GB/day), and a curated training sample (2-5% of frames plus 100% of frames tied to a confirmed lab diagnosis or an agronomist correction). A **20-50 Mbps** uplink suffices. Full-raw cloud sync is not proposed; at the bandwidth realistically available on an Indian farm it would saturate the uplink and dominate the recurring operating burden for little model benefit.

Retention policy: full-resolution frames 30 days; downscaled frames 12 months; frames tied to any label, detection or incident, indefinitely; derived per-plant series indefinitely (small, and it is the asset); point clouds replaced by the extracted skeleton and height metrics after 30 days.

### 5.3 Fusion: how robot and fixed data meet

Fusion happens on two keys — **plant** and **bay** — resolving to a common farm ontology in the digital twin (Section 7).

**Plant identity.** Re-identification above 99% from clip colour plus stem-diameter continuity will not hold in a high-wire crop: clips are reused and not unique, printed tags soil and face away, plants are lowered and leaned weekly, plants die and are replaced, and vision stem diameter at ±0.5 mm cannot distinguish neighbours. We anchor identity **physically**:

- **Primary anchor: a printed DataMatrix or short-range HF/NFC tag at the fixed stem base, dripper or substrate slab** — the anchor specified in §1.7, §6.7 and §8.2. §2.6 rejects passive UHF RFID as a position source on stated grounds (EPC Gen2 in a wet steel-and-poly structure with a water-filled canopy returns presence in an uncertain zone, not a position), and anchoring to the **high-wire hook** is wrong in a lowered and leaned crop: the hook travels with the head while the per-plant history must stay with the root. A **stem-clip tag that travels with the stem** (§2.6) is the secondary anchor and is what resolves head-to-base association; vision embedding is the fallback, which travels with the stem through lowering and leaning. RFID needs no line of sight. Reader: ThingMagic M6e-Nano or Impinj R700 with a deliberately **near-field, tightly focused antenna, read range limited to 0.3-0.5 m** plus RSSI gating, so dense-population read collisions resolve to one hook.
- **Dual key retained:** `slot_id` (position in gutter) and `plant_id` (the stem/hook). Every measurement is written against both.
- **Measured, not promised:** re-identification rate is a **pilot output**, reported with its confusion structure, not a target asserted in a proposal. Our internal design goal is > 98% per pass; we will publish what we measure.
- **Failure behaviour, defined:** no hook read and no confident vision association → the measurement is attributed to `slot_id` only, `plant_id = NULL`, `confidence = LOW`. Such records are usable for block aggregates and excluded from per-plant trend fitting and from model training. On an **unresolvable identity break**, the per-plant history is *not* silently merged: the old plant record is closed with reason `IDENTITY_BREAK`, a new record is opened, and both are linked by a soft reference so an agronomist can reconcile them manually. We never fabricate continuity.

**Bay/zone identity.** Each robot measurement inherits the bay's environment record. For a measurement at time *t*, Section 7 attaches the bay's climate history over the preceding 1 h, 24 h and 7 days (T, RH, VPD, PAR sum/DLI, CO2, substrate WC/EC/T, irrigation events, drain %). The robot's own dwell climate readings are reconciled against the bay node and the residual is itself a feature.

**Cross-calibration both ways, done statistically.** The robot audits the fixed network using **stationary 60 s dwells beside each node, 3 repeats over 3 days**; a maintenance event is raised only when the median offset exceeds **0.5 °C or 3% RH with p < 0.05 across repeats** — not on a single drive-past reading, which would generate false alarms purely from the response times in 5.1.8. The fixed network in turn supplies the context the robot's snapshots are read against: a leaf 2.5 °C below air temperature means something very different at VPD 0.5 than at 2.5 kPa.

**Per-sensor data quality and graceful degradation.** Every channel carries a state, computed automatically:

| State | Trigger | What Sections 6 and 7 may do |
|---|---|---|
| `VALID` | in range, rate of change plausible, variance non-zero, within peer median ± 3σ, calibration in date | anything: actuation, alerting, training |
| `SUSPECT` | one check failed, or peer deviation 2-3σ, or `OPTICS_FOULED` marginal | monitor and alert only; **no actuation, no training** |
| `INVALID` | out of range, stuck value (variance ≈ 0 over 6 samples), failed clarity test, irrigation transient on a weighing gutter | excluded entirely; the derived metric is reported as missing, not imputed, to the grower |
| `STALE_CAL` | calibration set older than cadence × 1.5 | archived, excluded from training and actuation; reported as an operational fault |
| `MISSING` | no data for > 3 uplink intervals | node health alarm; Section 7 falls back to the bay peer median, and if the whole bay is dark, to the grower's own climate computer setpoints |

**Fail-safe rule:** no irrigation, climate or spray recommendation is issued from a feature set containing an `INVALID` or `STALE_CAL` input in the decisive channel; the system degrades to "insufficient data, grower decides" rather than guessing. Without this gate, the Farm Brain in Section 7 acts confidently on bad data — which is the single most likely way a system like this loses the client's trust.

**Derived per-plant record**, written once per visit, and extended to include the phenotypes growers actually steer on:

- Geometry/growth: head height above datum, stem elongation along stem, internode length, node count, new-node rate, leaf count and leaf area estimate.
- **Load and development (added): truss appearance rate, flowering truss position, fruit set per truss, set speed, abortion rate, fruit count and size class per truss, fruit load per plant, head thickness (stem diameter at the head), estimated colour-break date and harvest window, lowering amount since last visit.**
- Physiology: leaf temperature and ΔT to air (with the 5.1.5 uncertainty), NDVI/NDRE/PRI and the imaging-derived chlorophyll index with its handheld-meter calibration — all contact-free and present from Phase 1; contact SPAD and light-adapted fluorescence parameters are added to the same record from Phase 3.
- Health: disease and pest detections with confidence, sensor position (mast / Z-lift close-up in Phases 1-2; wrist additionally from Phase 3), crop-stage context, and sample/lab linkage if any — including, in Phases 1 and 2, the link between a robot flag, the staff-taken sample it triggered and the returned lab result.
- Quality: occlusion fraction, blur/MTF score, illumination state, calibration-set hash, per-channel quality states above.

Everything downstream in Sections 6, 7 and 10 reads this record, not raw pixels.

### 5.4 Growth and development phenotyping — by crop

Growth rate is **one** of the grower's steering signals, not "the single most actionable phenotype". For high-wire tomato the weekly steering set is head thickness, truss appearance rate, set speed and fruit load, with stem elongation as a supporting signal for the 24-hour temperature strategy. Height alone is a weak indicator, and it does not transfer to capsicum at all.

#### 5.4.1 Tomato and cucumber (single-stem, high wire)

1. **Z datum.** Each pass, LiDAR and RGB-D build a row cloud in the house frame. The datum is **never** taken from the robot's own running surface. On a tyred base the chassis height above ground is not a constant: tyre deflection changes with load and pressure, and the wheels sink differently in loose sand, wet soil, cocopeat spill and over mulch film, so any datum referred to the wheels carries exactly the error we are trying to measure. The datum is therefore always structural, surveyed into the house frame and independent of the robot:

| Datum source | Where available | Datum uncertainty (1σ) |
|---|---|---|
| **Permanent surveyed fiducial targets on columns** (recommended, and the default on every house) | any house | **4 mm** |
| Surveyed concrete centre path / gutter underside plane | concrete-path houses | **5 mm** |
| Gutter underside plane alone, fitted per bay from the LiDAR cloud | any house with a rigid gutter line | **6-8 mm** |
| Levelled reference bar + inclinometer on the robot only | fallback, when no structural datum is surveyed | **15-25 mm on soil, sand or film** |

Column fiducials at surveyed heights (total-station survey at commissioning, re-checked annually) are specified on **every** site, not only soft-path ones, because wheel sink and tyre deflection make an on-robot-only datum the worst case by a wide margin — and because the fiducials simultaneously serve as absolute pose fixes for the navigation stack (Section 3), so the survey earns its place twice. The chassis attitude from the IMU is recorded with every frame and the residual tilt is applied as a correction, but it is a correction to a structural datum and never a substitute for one.

2. **Head location.** A vision model on the mast cameras detects the growing point. **We present the weekly head marker as an option, not a requirement**, because placing or moving a clip on every plant each week is 50,000 × ~3 s ≈ **42 person-hours/week** — real manual labour in a document whose thesis is reducing it, plus a silent-corruption risk when a marker is mis-set. Two offerings:
   - **Marker-free (default):** vision head detection, validated against markers on a **reference subset of 400-800 plants only** (~0.5 person-hour/week).
   - **Marker-based (option):** unique coded clips (DataMatrix, each clip's code unique and logged), with an automatic mis-placement audit (marker height inconsistent with the stem skeleton → flag, exclude), and a defined degradation path to the marker-free estimator when a marker is missing.

3. **Two height quantities, because they differ.** (a) *head height above datum* — absolute geometry, affected by lowering/leaning; (b) *cumulative stem elongation* — head position measured along the stem from the last reference node, unaffected by lowering. **Daily growth rate must be computed from (b)**, or lowering weeks read as negative growth.
4. **Corroborating integers.** Internode length and new-node emergence from the stem skeleton; node count is an integer and is an excellent drift check on continuous height estimates.
5. **Same time of day — and how an event-driven single-robot rotation still delivers it.** Head position varies diurnally with turgor, so each row has a nominal visit slot held to ±30 min, and the actual capture time is recorded on every frame. With one robot on a priority queue (5.0), an event interrupt can displace a row's slot, so the slot is a scheduling *constraint* rather than a timetable: the scheduler treats "image row R within ±30 min of its slot" as a soft constraint it tries to satisfy by deferring the row to the next cycle rather than imaging it at the wrong hour, and a row imaged outside its slot is tagged `OFF_SLOT` with the time offset attached. Off-slot frames remain valid for detection, counting and health work; they are **excluded from elongation-rate fitting** unless the offset is small enough for the recorded turgor term in 5.4.3 to absorb it. This is the one place where single-robot scheduling genuinely costs accuracy rather than just cadence, and the reference blocks on the 2-day loop (5.0) are given first claim on their slots precisely because they carry the rate signal. Stem diameter likewise records measurement time of day, and from Phase 3 the applied force as well (5.1.6); the Phase 1-2 vision estimate records time of day only, since nothing touches the stem.

#### 5.4.2 Coloured capsicum (multi-stem — different method entirely)

Capsicum is a 2-4 shoot crop with no single growing point. Head height and head markers do not transfer. The grower steers on development and load:

| Metric | Method | Target accuracy |
|---|---|---|
| Shoot count per plant | mast RGB + skeleton | ±0 shoots (integer, > 97% correct) |
| Node appearance rate per shoot | node detection across passes, fitted over 14 days (4 visits on the 4-day cycle) | ±0.2 nodes/shoot/week |
| Flowering node position per shoot | flower/bud detection with node indexing | ±1 node |
| Fruit set and abortion per node | per-node fruit presence across consecutive passes | ±1 fruit per shoot per pass |
| Fruit load per plant (count × size class) | mast RGB, size from calibrated depth | ±1 fruit, ±1 size class |
| Shoot elongation (supporting) | skeleton length along shoot | ±10 mm per 14 days |

One honesty point the 4-day cycle forces: **set and abortion are counted between consecutive passes, so an event that both appears and resolves inside one cycle is not observed.** A flower that sets and aborts within four days registers only as "no fruit at this node", and the abortion rate is therefore reported as a *between-pass* rate with the cycle length attached, not as an event count. On the reference blocks (2-day loop) the same quantity is measured at half the interval, and the difference between the two is itself the measurement of what the longer cycle misses — which is the honest way to bound it rather than assume it away. Adding a second robot shortens the interval and closes the gap directly.

Cut flowers (rose, gerbera) are a later extension and would be phenotyped on bud stage, stem length and stem calibre, with bent-shoot handling — out of scope for the pilot.

#### 5.4.3 Uncertainty budget for growth metrics — random vs systematic

Random and systematic terms are budgeted separately, because they behave differently: a ±1 cm single-visit error cannot produce ±1.5 mm/day on a 7-day mean, and block averaging cannot drive systematic error to sub-millimetre.

**Random propagation.** The fit window follows the visit cycle, and with one robot the whole-population cycle is 4 days (5.0). A **14-day window** therefore contains 4 visits at days 0, 4, 8, 12 (Σ(x−x̄)² = 80), and the standard error of the fitted slope is `σ_slope = σ_visit / √80 = σ_visit / 8.94`. On the two reference blocks, which run a 2-day loop, a 7-day window still contains 4 visits at days 0, 2, 4, 6 (Σ(x−x̄)² = 20) and `σ_slope = σ_visit / 4.47`.

| Required output | Needed single-visit random σ |
|---|---|
| ±3.0 mm/day on a **14-day** fit (whole population, 4-day cycle) | ≤ 27 mm |
| **±1.5 mm/day on a 14-day fit** | **≤ 13 mm** |
| ±1.0 mm/day on a 14-day fit | ≤ 8.9 mm |
| ±1.5 mm/day on a **7-day** fit (reference blocks, 2-day loop) | ≤ 6.7 mm |
| ±1.0 mm/day on a 7-day fit (reference blocks) | ≤ 4.5 mm |

Two things follow, and they pull in opposite directions. The longer baseline is *kinder* to the random term: the whole-population ±1.5 mm/day target needs a single-visit σ of ~13 mm rather than the ~7 mm a 7-day fit would demand, which the 7-10 mm chain below meets with margin. But the signal arrives **two weeks late instead of one**, and that is the real cost of a 4-day cycle — a 24-hour-temperature decision taken on a 14-day fit is responding to the previous fortnight. This is why the reference blocks exist: they keep a 7-day fit (and its tighter ~7 mm σ requirement) on a representative subset, so the grower gets a fast block-level signal and a slower whole-population one, each labelled with its own window. We state the σ requirement as a design requirement on the measurement chain and will report the σ measured in the pilot for both windows. Adding a second robot halves the cycle to ~2 days and restores the 7-day fit across the whole population — this is the single clearest measurement benefit of a second machine, and it is a cadence benefit, not an accuracy one.

**Systematic terms**, which do **not** average down over hundreds of plants:

| Systematic term | Magnitude | How it is bounded or cancelled |
|---|---|---|
| Datum plane fit bias | 3-5 mm | cancels in differencing if the datum is re-fitted identically; bounded by annual survey |
| Head-point convention (apex vs first unfolded leaf) | 5-15 mm | cancels in differencing **only if the convention is applied identically**; fixed by the written convention in 5.7 and a frozen model version |
| Time-of-day turgor | 3-8 mm | cancels by the ±30 min visit slot; residual recorded |
| Marker placement (option B) | 5-20 mm | audit + exclusion; main argument for the marker-free default |
| Camera intrinsics drift between calibrations | 2-4 mm | monthly ChArUco; calibration-set hash on every record |
| **Chassis attitude and tyre-deflection residual** (wheeled base, soft or uneven path) | 2-5 mm | structural datum by construction (5.4.1); IMU attitude applied to the extrinsics per frame and recorded; cancels in differencing only because the datum is not referred to the wheels |
| **Off-slot visit offset** (event interrupt displaces a row's slot, 5.4.1) | 0 if in slot, up to 8 mm if tolerated | `OFF_SLOT` tag with the offset; excluded from rate fitting beyond the tolerated offset |

| Metric | Random (per visit, 1σ) | Random on the fit window | Systematic floor | Reported |
|---|---|---|---|---|
| Head height above datum | 7-10 mm | — | 7-13 mm | **±1.0-1.5 cm absolute** |
| Stem elongation rate, per plant, **14-day fit (whole population, 4-day cycle)** | — | 0.8-1.1 mm/day | 0.3-0.8 mm/day | **±1.5 mm/day, on a 14-day window** |
| Stem elongation rate, per plant, **7-day fit (reference blocks, 2-day loop)** | — | 1.5-2.2 mm/day | 0.3-0.8 mm/day | **±2.0-2.5 mm/day, on a 7-day window** |
| Stem elongation rate, **block aggregate (n ≈ 500)** | — | **< 0.1 mm/day** | **0.3-0.8 mm/day (does not average down)** | **±0.5-0.9 mm/day — not sub-millimetre-accurate, systematics-limited** |
| Internode length | 2 mm | — | 1 mm | ±2.5 mm |
| Stem diameter, contact at 1.0 N (**Phase 3**) | 0.1 mm | — | 0.2 mm (force/turgor dependent) | ±0.25 mm |
| Stem diameter, vision only (**the Phase 1-2 channel, whole population**) | 0.5 mm | — | 0.3 mm | ±0.6 mm |
| New nodes per week | — | — | — | ±0.2 nodes |

**Honest caveat on the 4-day cycle.** A single-cycle height delta is large relative to the noise: a plant growing 2-3 cm/day gains 80-120 mm between visits against a 7-10 mm single-visit σ, so the delta itself is a usable coarse check. The *rate* derived from two visits is not: `σ_rate = σ_visit × √2 / 4 days ≈ 3 mm/day`, against growers steering on changes of 2-4 mm/day. Two-visit rates are therefore too coarse to steer on, and raw single-visit numbers are never exposed as an action trigger. Section 7 acts on the 14-day whole-population fit, the 7-day reference-block fit, and block aggregates, where the **random** component is negligible but a **0.3-0.8 mm/day systematic floor remains** — which is adequate for a 24-hour-temperature decision (growers steer on changes of 2-4 mm/day) and is stated as such rather than claimed as sub-millimetre. Per-plant figures are retained for outlier detection (a plant that stops growing) rather than for steering.

**Reference instruments.** The 8 dendrometer-instrumented plants (±2 µm, 5 min cadence) give continuous ground truth for stem diameter and diurnal shrinkage; the 3 weighing gutters give continuous transpiration ground truth. These are how we prove the robot's measurements are *real* and not merely repeatable, and they are the fastest way to detect that something in the imaging chain has silently drifted.

### 5.5 What disease sensing can and cannot see from each sensor position

Stated plainly, because a path-side camera sees only the outer canopy's upper surfaces.

| Pathogen / disorder | Crop | Mast (0.35 mm/px) | Z-lift close-up (0.15 mm/px) | Wrist macro + underside access | Verdict |
|---|---|---|---|---|---|
| Powdery mildew (*Oidium neolycopersici*) | tomato | established colonies: yes | onset: likely | confirmatory | **in scope** |
| *Leveillula taurica* | capsicum | only diffuse chlorosis on the upper surface — **weak and late** | weak | **sporulation on the underside: yes** | **wrist-dependent — Phase 3** |
| Downy mildew (*Pseudoperonospora cubensis*) | cucumber | angular chlorosis, **late** | late | **underside sporulation: yes** | **wrist-dependent — Phase 3** |
| *Botrytis* on leaves/fruit | all | yes | yes | yes | **in scope** |
| *Botrytis* stem lesions, incl. **wounds created by our own de-leafing, from Phase 3** | all | partially occluded | yes if positioned | yes | **in scope, with a requirement that arrives with the arm in Phase 3: post-pruning stem-wound re-inspection at +24 h and +72 h on every de-leafed stem — this is a sensing obligation the robot creates for itself the moment it starts cutting (Section 4, Section 9), and it does not exist in Phases 1 and 2, where nothing on the machine wounds a plant**; on a single robot it is scheduled as a **block-level revisit** in the priority queue (tier 2 of 5.0), not as a per-stem detour: because de-leafing is worked block-contiguously, the +24 h and +72 h inspections are two short returns to the same block rather than 3,900 individual trips. Where the rotation cannot hit +24 h, the inspection happens at the next available pass and the **actual elapsed interval is recorded with the observation** instead of the nominal one |
| Gummy stem blight | cucumber | no | partial | yes | wrist-dependent — Phase 3 |
| Bacterial canker (*Clavibacter*) | tomato | non-specific wilt/marginal necrosis only | non-specific | non-specific | **flag only, lab confirmation mandatory** |
| Tobamoviruses (ToBRFV, PepMV, TMV), TYLCV, CMV, CGMMV | all | symptom patterns detectable, **not species-specific** | same | same | **flag only → ELISA / lateral flow / RT-LAMP / PCR (5.1.6)** |
| Fusarium / Verticillium wilt | tomato, capsicum | late, non-specific | late | late | flag only |
| *Pythium* / root rot, nematodes | all | **not visible** | no | no | **out of scope for imaging** — inferred from drain EC/pH, transpiration drop on the weighing gutters, and substrate sampling |
| Blossom-end rot, blotchy ripening, Mg/Ca disorders | tomato, capsicum | yes (fruit and leaf) | yes | yes | in scope |
| Interior-canopy disease | all | **not visible from the path** | no | only with interior access | **out of scope in Phases 1 and 2**, because both are path-side and contact-free; an interior-reach arm pose is a Phase 3 option, cross-referenced to Section 4 |

Two consequences we state up front: (i) the two economically important mildews in capsicum and cucumber are **underside** pathogens and therefore depend on the slow, sampled wrist inspection in 5.1.6, not on the fast scouting pass — which also means they depend on **Phase 3**: in Phases 1 and 2 the robot contributes risk flags from the upper surface, leaf-wetness hours and trap pressure, and the confirming underside look is a human one, so for these two pathogens the proposal claims decision support in Phase 1 and robotic detection only from Phase 3. From Phase 3 their detection latency is set by sampling intensity, which Section 7 schedules adaptively from trap pressure and climate (leaf wetness, VPD); (ii) **anything the mast cannot see is not claimed.** A third consequence follows from single-robot operation: for the **mast-visible** pathogens, detection latency is bounded by the imaging cycle — on the 2 ha design case an established powdery mildew colony is found within the 4-day cycle, sooner in blocks the risk weighting has moved forward, and within 2 days in the reference blocks. We state that bound explicitly rather than implying continuous surveillance, and the risk weighting is what makes it useful: leaf-wetness hours and trap pressure from the fixed network (which *is* continuous) are what pull a block forward in the rotation, so the fast layer tells the slow layer where to go.

### 5.6 Sticky traps, pollinators and biological control

**Sticky traps, limited to what is defensible.** Species-level identification of thrips from a 5 MP backlit trap image is not achievable — *Thrips parvispinus*, *Frankliniella* and *Scirtothrips* require microscopy or molecular ID. Output is **morphotype classes**: whitefly, thrips-like, leafminer, aphid/winged aphid, sciarid, parasitoid (counted separately as a biocontrol signal), other.

| Parameter | Spec |
|---|---|
| Trap | 10 × 25 cm yellow (plus blue traps for thrips in a subset), backlit |
| Change interval | 7-14 days, or on saturation |
| Imaging | 1 image / 4 h |
| **Count window reset** | on **trap-ID barcode change** detected in frame — not on a calendar date, so a late change does not corrupt the series |
| **De-duplication** | successive images are registered to the trap-ID fiducial; blobs are tracked and only **newly appeared** blobs increment the count, so the same insect is never counted twice |
| **Saturation** | coverage > 25% of trap area → `SATURATED` flag, counts marked censored, change request raised |
| Fouling | dust/condensation on the cover glass → clarity test as in 5.1.9; `INVALID` frames excluded |
| Output metric | **new catches per trap per day**, aggregated to a per-bay pressure index (catches·trap⁻¹·day⁻¹, 3-day and 7-day means) |
| Species confirmation | **periodic manual/entomologist verification** of sampled traps, feeding corrected labels back to the model (Section 6) and never bypassed |

**Pollinators and biological control — a genuine blocker if ignored.** Tomato and capsicum houses run bumblebee hives (where available; vibration pollination otherwise), and IPM programmes release predatory mites and parasitoids.

- **Hive exclusion zone:** 2 m radius around each hive, mapped in the digital twin as a no-stop zone; no strobe or UV emission inside it; the robot passes at reduced speed without imaging.
- **Scheduling around foraging:** bumblebees forage in daylight and are inactive at night. **All UV-A and all high-intensity broadband work is scheduled on the night pass**, which also happens to be when it works optically. UV-A is known to affect insect orientation; keeping it nocturnal and enclosed (5.1.4) protects both pollinators and flying beneficials.
- **Beneficials on the crop:** *Phytoseiulus persimilis*, *Amblyseius swirskii* sachets and *Encarsia formosa* cards hang on the wires. The robot must not brush them: sachet and card detection is added to the mast perception set, and each detected sachet becomes a **no-touch keep-out volume** in the farm map from Phase 1 (where it constrains only the mast and the chassis) and a hard keep-out for the arm from Phase 3 (Section 4). Mapping them from Phase 1 is deliberate: by the time the arm arrives, the keep-out layer has a season of data behind it rather than being introduced at the same gate as the tool that could damage them.
- **Decisions must respect the biocontrol programme.** Trap-count-driven recommendations in Section 7 take the client's **release log** as an input. A rising parasitoid count with a falling whitefly nymph count is biocontrol working, and the correct action is *no action*. A recommendation that would compromise an active release (an incompatible chemical) is blocked at the recommendation layer, with the client's IPM consultant's compatibility matrix encoded as hard constraints. This is a crop-protection correctness requirement, not a nicety.

### 5.7 Measurement conventions, and the acceptance criteria that gate Section 5's own claims

**Agreed conventions, in writing, before the pilot.** Head height, stem diameter position, leaf count, truss stage, node definition and ripeness class all have grower-specific conventions. Without written definitions the numbers get argued with rather than used, however accurate they are. We deliver a signed **Measurement Conventions Document** covering at minimum: the height datum and its survey; "head" definition (apical point vs first unfolded leaf, with a photograph); stem diameter position (e.g. between the 2nd and 3rd internode below the head) and applied force; leaf counted if lamina > 5 cm; truss stages (flowering / set / mature green / colour break / harvest class) mapped to the client's own packhouse grades; capsicum node and shoot definitions; which leaf is used for SPAD and fluorescence. Each convention carries the client agronomist's sign-off and a version number, and the version is recorded in every derived record.

**Pilot validation plan for the sensing chain itself** (scheduling, resourcing and commercial consequences in Section 10). The gates are phased the way the payload is: every row that can be measured contact-free is gated in **Phase 1**, which is what makes Phase 1 a measurable commitment rather than a data-collection exercise; the accuracy, recall-commitment and forecast gates are re-run on the client's own seasons of data in **Phase 2**; and the rows that need a tool on the plant are gated at **Phase 3**, alongside the de-leafing, harvest and plant-damage gates in Section 4. The manual references in the second column are taken by the client's crop registration team and agronomist in all phases — including the leaf samples, which in Phases 1 and 2 are taken by hand against a robot flag:

| Measurement | Manual reference | Sample | Frequency | Statistic | Acceptance to promote to production |
|---|---|---|---|---|---|
| Head height / elongation | tape + marked reference node, by the client's crop registration team using the agreed conventions | 200 plants (4 blocks × 50), **including 100 inside the reference blocks** so both fit windows are validated | weekly, 10 weeks | Bland-Altman bias + 95% limits of agreement; Lin's CCC for rates, computed on **matched windows** — the manual rate over the same 14 days (whole population) or 7 days (reference blocks) as the robot fit, never a 7-day manual rate against a 14-day robot rate | \|bias\| < 0.5 × target **and** LoA within ±2 × target, sustained over ≥ 3 consecutive non-overlapping 14-day windows (≥ 4 consecutive weeks on the reference blocks) |
| Stem diameter, **vision (Phase 1 gate)** | certified digital calliper at the agreed position and force, by the client's team; dendrometers as continuous reference | 200 plants + 8 dendrometer plants | weekly | Bland-Altman; dendrometer correlation | bias < 0.3 mm, LoA ±1.2 mm — the honest gate for a contact-free estimate reported at ±0.6 mm |
| Stem diameter, **contact calliper (Phase 3 gate)** | same references | 200 plants + 8 dendrometer plants | weekly | Bland-Altman; dendrometer correlation | bias < 0.15 mm, LoA ±0.5 mm |
| **Chlorophyll index from imaging (Phase 1 gate)** | the agronomist's handheld SPAD-class meter on the agreed leaf | 200 plants, reference subset | weekly, 10 weeks | Bland-Altman on the calibrated index; Spearman ρ against the meter | ρ > 0.75 and a stated, versioned calibration per crop and season **before the index drives any fertigation advice**; reported as an index, never as a SPAD unit |
| Leaf temperature / ΔT | contact probe + handheld IR with emissivity set; wet/dry references | 40 leaves | 2×/week | bias and LoA vs contact probe | bias < 0.4 °C, LoA ±1.0 °C **before** any thermal-driven irrigation action |
| Transpiration from ΔT | weighing gutters | 3 gutters, 15 plants | continuous | R² and residual structure vs gutter rate | R² > 0.6 on daily totals before Section 7 may act |
| Truss/fruit counts, size class, load | manual count and packhouse grade-out | 200 plants | weekly | MAE per plant; harvest-forecast error vs actual pick | fruit-count MAE < 1.0; weekly harvest-weight forecast error < 15% |
| Powdery mildew detection | agronomist scouting map + lab confirmation | one held-out block | weekly | recall at fixed precision | **recall ≥ 0.80 at precision ≥ 0.50** before an approve-to-act spray recommendation is issued to the agronomist (Phase 2), and the same gate re-passed on the client's own data before any robot micro-spray action in Phase 3 |
| Virus flagging | ELISA / lateral flow / RT-LAMP on every flagged plant plus a negative control set | all flags + 50 negatives | continuous | positive predictive value, reported | **no promotion — flag-only, permanently, until a validated assay-backed model exists** |
| Plant re-identification | manual hook-tag audit | 1,000 hooks | monthly | per-pass re-ID rate and confusion structure | **reported, not asserted**; < 95% triggers a redesign of the anchoring scheme |
| Trap morphotype counts | entomologist count on sampled traps | 24 traps | fortnightly | per-class MAE | MAE < 20% of count for whitefly and thrips-like classes |
| Hyperspectral, UV fluorescence, CWSI | lab-confirmed disease status, gutter data | R&D blocks | per session | — | **explicitly no promotion in Phase 1 or Phase 2** |

A measurement that fails its gate is reported to the grower as "research" in the dashboard and is **mechanically prevented** from driving any Section 7 action, through the same quality gate described in 5.3. This is the discipline that separates a working agritech system from a demonstration.

**What each phase is held to, summarised from the table.** **Phase 1** is gated on coverage and measurement truth: whole-population imaging coverage, plant re-identification, head height and elongation on the stated fit windows, vision stem diameter, leaf temperature and ΔT, truss and fruit counts, the imaging-derived chlorophyll index against the handheld meter, trap morphotype counts, and earlier disease flagging than the current scouting round achieves — with virus flag-only and all R&D channels explicitly unpromoted. **Phase 2** re-runs the same gates on the client's own seasons of data and adds the ones that only time can settle: a committed recall figure at a stated precision, forecast error on growth, harvest weight and disease risk, false-alarm rate per agronomist-week, and the operational target that **one agronomist can oversee 100+ acres (≈40 ha)** because the system checks every plant and the agronomist reviews only the flagged ones — stated honestly as a target to be measured in the pilot and scale-up, and on an area that size reached with more robots or longer visit cycles. No new plant-facing sensor is introduced at the Phase 2 gate. **Phase 3** adds the gates that need a tool on the plant: the sterilisation validation of 5.1.7, contact stem diameter, contact leaf temperature and fluorescence, wrist-macro underside detection, robotic leaf sampling with chain of custody, and the post-wound re-inspection obligation of 5.5 — each one a precondition on its own task going live, not on the phase as a whole.

### 5.8 Maintenance, spares and field serviceability of the payload

Estimates from our field experience with comparable sensor installations, not datasheet figures:

| Item | MTBF estimate | Serviceable by | MTTR |
|---|---|---|---|
| GigE mast camera | ~100,000 h | trained local technician (field-replaceable, calibration re-run at dock) | 30-45 min |
| Lens / optical window | consumable | local technician | 15 min |
| Thermal core | 20,000-30,000 h | **return to base** (our India facility; overseas for Boson+ warranty) | 3-6 weeks → **spare core held on site** |
| Multispectral unit | 25,000-40,000 h | return to base | 4-8 weeks → no on-site spare held; degraded operation accepted |
| Strobe LED head | L70 ≈ 50,000 h in pulse mode | local technician | 20 min |
| Safety scanner | 50,000 h; **requires recertification after replacement** | our engineer only (safety function validation per Section 9) | 1-2 days |
| Livox LiDAR | ~30,000 h | local technician | 20 min |
| Aspiration fan, filter element | 15,000-20,000 h; filter 2-weekly | local technician | 10 min |
| Jetson + carrier | ~60,000 h | local technician (imaged SSD swap) | 45 min |
| NVMe (at specified endurance) | 5+ yr | local technician | 30 min |
| Fixed node | 40,000-60,000 h; 5-8%/yr attrition | local technician from spares pool | 20 min |

**On-site spares kit (included in the service contract, Section 11):** 2 mast cameras, 3 lenses, 6 optical windows, 1 thermal core, 1 RealSense, 2 strobe heads, 1 safety scanner (sealed, for our engineer), 10% node spares of each type, 1 LoRaWAN gateway, full calibration target set, filter and desiccant consumables for 6 months.

**Payload availability estimate: 97-98%** with the on-site kit and a 4-hour local technician response, degrading to ~92% if the thermal core spare is not stocked (because its lead time is 3-6 weeks). This figure, and the reasoning behind it, feeds the availability model in Section 9 and the service-level terms in Section 11.

**With one robot, payload availability *is* sensing availability.** There is no second machine to absorb a fault, so every percentage point here converts directly into imaging-cycle slip: at 97-98% the expected loss is roughly half a day to a day of coverage per month, which the catch-up behaviour in 5.0 absorbs within one cycle; at ~92% it is two to three days per month, which pushes the effective whole-population cycle past the 4 days this section's numbers are derived from. That is the engineering reason the on-site spares kit — and specifically the thermal core spare — is written into the service contract rather than offered as an option. Two further mitigations follow from the same logic and are design requirements, not aspirations: (i) **graceful payload degradation** — a failed thermal core, multispectral unit or single mast camera must not stop the robot; the affected channels are marked `MISSING` by the 5.3 gate and the remaining passes continue with a reduced derived record, so a sensor fault costs channels rather than coverage; and (ii) **field-replaceability of everything on the critical path**, which is why the table above lists local-technician service for the cameras, lenses, windows, strobe heads, LiDAR, Jetson and drives, and reserves return-to-base only for the two units that can be run around in degraded mode. The one exception is the safety scanner: a protective-stop fault **does** stop the robot, by design, and is not degradable (Section 9).

### 5.9 The naturally ventilated variant (common in India)

Many Indian commercial polyhouses are naturally ventilated: no movable screens, no ground-tube heating, no CO2 enrichment, often loose soil, sand or gravel centre paths with tarpaulin or mulch film laid over part of them, and higher dust and insect pressure. This is precisely the condition set the wheeled platform of Section 3 was chosen for, and it is also why a track-guided machine was rejected: retrofitting guideways into houses like these is neither feasible nor economical, so the sensing design must tolerate a soft, uneven, variable running surface instead of assuming a prepared one. What changes in this section:

- **Datum:** surveyed column fiducials (5.4.1) at 4 mm, which is the default on every site anyway; soil, sand and film paths add wheel-sink and tyre-deflection error to any robot-referred alternative, which is why the fiducials are mandatory rather than optional here and the on-robot fallback (15-25 mm) is treated as a commissioning stopgap only.
- **Dropped diagnostics:** screen-position and heating-pipe-temperature features disappear from the structure telemetry node and from Section 7's feature set; the vertical climate map loses its screen-leak interpretation but gains value for vent-driven stratification.
- **CO2:** enrichment is absent, so CO2 nodes drop to **one reference-grade GMP252 instrument** for canopy-depletion research, not four. The instrument count falls accordingly.
- **Added sensing:** higher air-velocity node density (dead zones are the dominant Botrytis driver without forced circulation) and more leaf-wetness sensors (night condensation is the key risk); more frequent optics cleaning and filter changes; dust-rated enclosures.
- **PV:** sometimes viable where whitewash is not used — measured, not assumed.
- **Mobility, and what it costs this section's numbers:** loose soil, sand, gravel, tarpaulin and mulch film set the drive specification — wide low-pressure all-terrain tyres at a ground pressure low enough not to rut or sink, slip and traction control, and skid-steer pivoting confined to designated hard turning zones at the row heads so the base does not scrub through film or dig into sand. Three consequences land on sensing rather than on the chassis: (i) **imaging speed is held at the lower end of 0.3-0.4 m/s** on soft surfaces, so the full-house imaging pass sits toward the 13.5 h end of the 5.0 range and the whole-population cycle toward 4 days rather than 3; (ii) **row-head manoeuvres cost more** — a multi-point manoeuvre on film rather than a pivot — which is already carried in the 20-30 s figure but is the first thing to re-measure at the pilot site; and (iii) **wheel slip is a data-quality input, not just a control problem**: frames captured during a flagged slip event are excluded by the 5.3 gate because their pose is untrustworthy, and on sand that exclusion rate is itself a commissioning measurement. The surface map (which path segments are sand, soil, film, concrete) is a farm-map layer the scheduler reads, so turning behaviour and imaging speed are surface-aware rather than uniform. Cross-referenced to Section 3.
- **Site preparation stays minimal, and this is the point.** What the naturally ventilated variant needs installed for this section to work is: a power point and docking position at the head house, surveyed column fiducials, row-end markers and plant-ID tags, hose-crossing protectors where drip laterals or hoses cross the main path, and light levelling or compaction of the **main path only** where it is soft enough to rut. Nothing is installed in the crop rows and no guideway of any kind is laid. Section 11 carries this as the site-preparation scope.

A pre-pilot site survey (one day, our engineer plus the client's grower) fixes which variant applies, the actual plant population, path widths and surfaces, the row-head turning zones, datum availability, spray and sulphur regime, and the climate-computer interface — and all the numbers in this section are re-derived from that survey before the commercial proposal in Section 11 is finalised.



## 6. Perception & AI models (vision, disease/virus, phenotyping, growth)

This section specifies the perception stack that turns the payload of Section 5 into structured, per-plant facts, and the model lifecycle that keeps those facts accurate as the crop, cultivars and seasons change. The Farm Brain (Section 7) consumes only the structured outputs defined here; it never consumes raw pixels. That boundary matters: it lets us version, evaluate and roll back perception independently of agronomic logic.

Design principle: **the robot is a measurement instrument first and an actuator second.** That is not a hedge, it is the phase plan: for the whole of Phase 1 and Phase 2 the robot has no arm and never touches a plant, and a scan-only robot that produces reliable per-plant phenotyping and scouting data is already a commercially useful product on its own. Manipulation accuracy is gated by perception accuracy, not the reverse, so the arms arrive last.

**How this section maps onto the phases (Section 10 holds the gates and dates):**

- **Phase 1 (M0–M8) — see and learn, contact-free.** Everything in this section that is produced by imaging and fixed-bay sensing: the model inventory's perception models (M1, M2, M4, M6, M7, M8, M9, M10, M11, M12, M13, M14, M15), the per-plant digital twin and time series of 6.8, the agronomist labelling loop of 6.9, and the event engine running in advise mode. Chlorophyll index is derived **from multispectral imaging, calibrated against your agronomist's handheld meter** — there is no leaf clip in Phase 1. Virus-suspect plants are flagged and mapped by the robot; **the leaf sample is taken by a staff member guided by that flag**, not by the robot.
- **Phase 2 (to ~M19) — sharper AI, still no arms.** Retraining on your own seasons of data: higher accuracy, fewer false alarms, committed recall, the growth/yield/disease-risk forecasts of 6.8, and climate and fertigation advice moving from advise to approve-to-act. The acceptance thresholds in 6.2 and the gates in 6.9 are judged here. The arm-dependent models (M3, M5) and the tool-sterilisation protocol are developed and bench- or test-bay-tested off-crop in this phase so they are ready for Phase 3.
- **Phase 3 (to ~M30–M36) — hands.** Two arms, tool changer and the full tool set, and with them everything in this section that involves contact: M3 and M5 going live in the crop, the per-crop cut tolerances and error budgets of 6.3, the cutting windows of 6.6, the leaf-clip contact sensing, the stem calliper, the micro-sprayer, the pollination head and the robotic leaf-punch lab sampler. Each task goes live only after it passes its own safety and plant-damage gate.

Three framing statements before the specifications, because they are usually left out of pitches and all three change the design:

- **A contact robot is a disease vector, not just a disease observer.** ToBRFV and PepMV are mechanically transmissible through tools, gloves and surfaces. A cutting tool that works 300 plants down a row before anyone knows which plant was infected moves virus faster than any detector finds it. This is one of the reasons contact is held back to Phase 3: the perception-side consequences are specified in 6.4, they are not deferred to Section 9, and the sterilisation protocol must pass its validation gate in Phase 2 before any blade cuts a crop plant.
- **A contact-free robot has no such risk, and that is a Phase-1 advantage, not a limitation.** In Phase 1 and Phase 2 the robot's only interaction with the crop is light: no wounds, no tool-borne transmission, no plant-damage budget to defend. The whole of the data and advice product is earned before the first blade exists.
- **Round-the-clock operation is a scheduling gain, not an agronomic licence.** Some operations must not happen at 03:00 on wet foliage. Operating windows are in 6.6.

### 6.1 Coverage and cycle-time budget (what the rest of the section depends on)

Every temporal feature in 6.8 depends on a scan frequency, so we state the budget first. Assumptions: 1 ha block, double rows at 1.6 m path pitch, ~6,250 m of drivable path per full pass in ~62 path runs of ~100 m, 2.5 plants/m² ⇒ ~25,000 plants/ha (~27,500 at the pilot's stated 1.0–1.1 ha), ~0.25 m of path travel per plant. The platform is the wheeled 4WD skid-steer base of Section 3: it drives the existing farm paths (≥ 0.8 m clear width against a 0.65–0.75 m chassis) with no track, rail or guide structure installed, so the whole path network is drivable in whatever order the scheduler chooses.

The two columns below are two phases, not two options. **Scan-only is the Phase 1 and Phase 2 duty cycle** — the robot drives, images and measures, and nothing else. **Scan + harvest is the Phase 3 duty cycle**, once the arms and tool changer exist; it is shown here so the budget is honest about what the arms will cost in robot-hours when they arrive.

| Line item | Scan-only mode (Phase 1–2) | Scan + harvest mode (Phase 3) |
|---|---|---|
| Path length per full pass | 6,250 m | 6,250 m |
| Drive speed (in-row drive-by capture) | 0.35 m/s | 0.30 m/s |
| Pure driving time | 4.96 h | 5.79 h |
| Row-head manoeuvres (~62/pass, 25–40 s each: pivot in a designated hard turning zone, or slow multi-point where the headland is film-covered or soft sand) | ~0.6 h | ~0.7 h |
| Headland and main-path transit between row runs, at transit speed 0.8–1.0 m/s | ~0.1 h | ~0.1 h |
| Dock runs and opportunity charging at the single head-house dock (self-aligning contacts, no pack handling) | ~0.6 h | ~1.0 h |
| Stop-and-stare, rotation subset (see below) | 5,000 stares × 3.0 s = 4.17 h, **plus mast-raise and stabiliser-leg cycles for head-zone captures, amortised over clustered stares ⇒ ~+0.4 h** | same, interleaved |
| Harvest/prune actuation | — (no arm in Phase 1–2) | ~16,700 fruit-actions/day at 12–20 s ⇒ 56–93 h, i.e. 5–8 robot-days of actuation for a 100 % pick share |
| **Hours per full pass (observation only)** | **10.9 h** | **12.2 h observation** |
| **Robots required** | **One.** One robot, one observation pass per 24 h, charging opportunistically at the dock inside that same budget. This is the whole of the Phase 1 and Phase 2 duty cycle | **Still one.** The ~11.8 h of the day left after the observation pass buys ~2,100–3,500 fruit-actions ⇒ a **~13–21 % pick share** on one robot. The 20–40 % Phase-3 share (Section 10) is reachable on one robot only at the low end of that band; the upper end needs a second robot, which is an option, not a requirement |

The mast-raise line matters: on a wheeled base the robot drives with the mast at or below ~1.5 m and the wide-scan head covering canopy height optically, and anything needing the mast high in the head zone (M6 stem diameter 10–15 cm below the head, M9 macro on upper leaves, head-zone architecture views) is a stationary capture with the four stabiliser legs deployed and the chassis levelled. Those captures are therefore clustered per stop station so the deploy/level/raise cycle is paid once per station rather than once per measurement.

Consequences, stated plainly:

- **One observation pass per 24 h at the pilot's ~1 ha, on one robot.** At 10.9 h of observation per full pass, plus charging and manoeuvres, a second pass in the same 24 h does not fit the budget above.
- **The whole farm is served by a single robot.** There is no fleet requirement and no "N robots per hectare" figure anywhere in this section. The robot runs a continuous, event-driven, priority-scheduled rotation: (1) event interrupts first — a suspected disease or virus plant, an M15 degraded-bay condition, a safety or system alarm; (2) then due observation work — the stop-and-stare full workups below, re-images of open suspicions, and from Phase 3 the contact work tasks as well (pruning, de-leafing, robotic sampling, harvest windows), which is where the scheduler's spare capacity goes once the arms exist; (3) then the scouting rotation, so that every plant is imaged within a cycle that is a function of farm area, not a fixed promise. Concretely: at ~0.5–1.0 ha, daily-to-every-second-day drive-by imaging of every plant with the weekly full-workup rotation above; at ~2 ha, the drive-by cycle stretches to every 2–3 days and the full workup to 10–14 days; beyond that, the honest design is stratified sampling — every plant still visited, but on a longer cycle, with risk-weighted prioritisation (bays with history, bays near vents and entries, blocks adjacent to any confirmed positive, plants with an open suspicion) consuming the rotation budget first. The cycle time is an output of the schedule, reported to the grower, not an assumption.
- Measurements split into two cadences:

| Cadence | Measurements | Mode |
|---|---|---|
| Every pass (daily at the pilot's ~1 ha on one robot; one pass per rotation cycle in general) | Head/node position and stem-length increment (M7-lite), RGB canopy disease screen (M9 wide), fruit detection and stage (M1/M2), leaf temperature (M8), quality gate (M15), plant ID (M13) | Drive-by, strobed, no stop |
| 3–7 day rotation (~1/5 of plants per day, fixed cohort so every plant gets a full workup weekly) | Stem diameter (M6), multi-view point cloud and architecture (M7 full), leaf-underside pest imaging (M10), macro leaf imagery for lesion grading (M9 macro), multispectral stack (M12 inputs) | Stop-and-stare, 2.5–4 s dwell |
| Event-triggered (out of rotation) | Re-image of any plant with an open suspicion, any M15 reject, any neighbour of a lab-positive plant | Stop-and-stare, same pass or next pass |

- M12's 7/14-day change features therefore run on a **weekly-rotation baseline with daily RGB/thermal overlay**, not on daily hyperspectral-grade data. The feature definitions in 6.8 are written against that cadence.
- The cadences above are stated for the pilot's ~1 ha at a daily pass. On a larger farm the same single robot keeps the *ordering* (event interrupts, then due work, then rotation) and stretches the *intervals*; the feature definitions in 6.8 carry the actual observed interval per plant, so a stretched cycle degrades confidence explicitly instead of silently. **What a second or third robot buys, precisely:** shorter cycle time (more passes per plant per week, which is what the 2-pass persistence rule in 6.4 and the 7/14-day change features in 6.8 consume), faster response to event interrupts while a scouting pass is in progress, and — from Phase 3 only, since there is no arm before it — a larger harvest/prune share. It buys no new capability, no accuracy and no model that one robot cannot run — every model, gate and contract in this section is specified for a single robot, and additional robots simply share the same farm map, plant ids and work-order log. The scaling trade-off is in Section 11.

### 6.2 Model inventory

All "target metric" values are engineering targets for the pilot, not measured results; they are the acceptance thresholds we propose to be judged against. **The perception models — every row except M3 and M5 — are built and first trained in Phase 1 and judged against these thresholds at the end of Phase 2** (Section 10), since Phase 2 is precisely the phase in which they are retrained on your own seasons of data and held to a committed accuracy. **M3 (cut/pick pose) and M5 (side-shoot and de-leaf target selection) are the two arm-dependent models**: there is no arm in Phase 1 or Phase 2, so they are developed and evaluated off-crop on the bench or in a test bay during Phase 2, and their in-crop metrics are **Phase 3 gates**, measured only once the arms are installed. The `Phase` column states this per row. "Edge" = on-robot Jetson AGX Orin 64 GB; "Cloud" = farm server / our VPC.

A note on two measurands that are often assumed to need a touch: **chlorophyll status and leaf temperature are contact-free throughout Phase 1 and Phase 2.** The chlorophyll index is computed from the calibrated multispectral stack (M12 inputs, band set in 6.5) and anchored by periodic paired readings from your agronomist's handheld meter on a sample of leaves, so the index is reported in your meter's units with a stated residual. Leaf temperature (M8) is radiometric LWIR from the mast. The leaf-clip contact sensor that measures both directly is a Phase 3 tool, and when it arrives its role is to tighten and re-anchor the imaging index, not to replace it.

| # | Task | Input | Model family | Output | Target metric (pilot) | Unit of evaluation | Where | Phase |
|---|---|---|---|---|---|---|---|---|
| M1 | Fruit / truss detection | RGB-D (RealSense D405 close, D435i wide) | YOLOv11-m or RT-DETR-R50 | 2D boxes + ids, 3D centroid | mAP@50 ≥ 0.90; recall ≥ 0.93 on **operationally visible** fruit (≥ 30 % of fruit area unoccluded in the reference view, adjudicated by two labellers); **reported alongside** recall vs. exhaustive multi-view/destructive fruit count on n ≥ 200 plants, where we expect 0.70–0.85 | per fruit | Edge | 1 |
| M2 | Ripeness / size grading | Fruit crop + in-frame colour reference | ConvNeXt-Tiny, ordinal loss (tomato, capsicum); regression head (cucumber) | Tomato 6-stage, capsicum % colour break, **cucumber: length mm, max diameter mm, curvature class** | Tomato/capsicum: exact ≥ 80 %, ±1 stage ≥ 95 %, **reported against a 3-labeller adjudicated consensus plus colour-chart anchor and a destructive Brix/firmness sub-sample, with the human–human ceiling published next to it**. Cucumber: length ± 5 mm, diameter ± 2 mm, curvature class ≥ 90 % vs. your packhouse grade spec | per fruit | Edge | 1 |
| M3 | Cut/pick pose estimation | RGB-D crop | HRNet-W32 keypoints + local PCA on point cloud | Target structure pose, approach cone, clearance | Per-modality, see 6.3 | per attempt | Edge | **3** (bench/test-bay in 2) |
| M4 | Organ segmentation | RGB-D | YOLO11-seg (primary) or Mask2Former-lite; Mask R-CNN R50-FPN retained only as an offline reference model — ROIAlign/NMS plugins and INT8 mask degradation make it a poor TensorRT target. SAM 2 offline for label bootstrapping | Instance masks + organ class + plant id | mIoU ≥ 0.75; stem recall ≥ 0.95 | per instance (mask IoU ≥ 0.5) | Edge | 1 |
| M5 | Side-shoot & de-leaf target selection | M4 masks + plant 3D model | Rule layer + GBDT ranking over geometric features | Ranked removal targets with cut pose | ≥ 90 % of consensus targets found; error budget split by severity, see 6.3 | per target | Edge | **3** (bench/test-bay in 2) |
| M6 | Stem diameter | Scale-resolved monocular silhouette with projected pattern + known-baseline stereo pair; organ mask for ROI | Silhouette edge fit + regression CNN cross-check (RANSAC on smoothed depth is the fallback, not the primary) | mm with σ, plus measurement height and clock time | **Absolute ± 0.5–1.0 mm vs. digital caliper, n ≥ 50 stems**; short-interval repeatability ± 0.35 mm (3 passes within 30 min). Measured **10–15 cm below the head** per Dutch practice (confirm against your protocol); clips and side-shoot scars excluded by mask. **All stem readings taken in a fixed 2 h window** (diurnal shrink/swell is real and larger than the sensor error) | per plant per rotation | Edge | 1 |
| M7 | Architecture phenotyping | Multi-view point cloud fused by **visual bundle adjustment / ICP on the plant's own features**, pose used only as initialisation | Sparse-conv segmentation + Laplacian skeletonisation | Internode lengths, **stem length added**, leaf count, leaf area est., truss count/position, flowering node | Internode ± 8 mm (± 4 mm is not defensible under the pose budget in 6.5); leaf count ± 1 at ≤ 25 leaves, validated destructively on n ≥ 60 plants with a LI-COR-class leaf-area meter | per plant | Cloud nightly, Edge quick-look | 1 |
| M8 | Leaf temperature | **Radiometric LWIR: FLIR Lepton 3.5 or Boson+ radiometric variant** (standard Boson 640 SKUs are *not* radiometric) + **mast-carried controlled-emissivity reference target in every frame** (mast-mounted throughout Phase 1–2, since there is no arm; the Phase 3 arm can present it closer to the leaf but does not replace it) + shuttered NUC schedule | Fusion layer, no learned model: mask-weighted median, ε = 0.96, **background radiance from measured screen/film/gutter temperature probes** (there is no sky indoors) | Leaf T, leaf-minus-air ΔT in K, CWSI-style index | **± 1.5–2.0 K absolute; ± 0.3–0.5 K relative over ≤ 10 min.** Air T from aspirated fixed sensor at ± 0.3–0.5 K ⇒ **ΔT error budget ± 0.5–0.7 K (RSS)** — that is the number the Farm Brain must reason with | per leaf zone | Edge | 1 |
| M9 | Disease symptom detection | RGB macro leaf crops (flash) + multispectral tiles; **upper and lower leaf surface** | M4 mask → multi-label ConvNeXt/EfficientNetV2 at 384² | Class probabilities, lesion mask, severity % leaf area | Three-level metrics and the aggregation chain, see 6.4 | leaf crop → plant → bay-day | Edge detect, Cloud re-score | 1 |
| M10 | Pest & damage detection (**split, see 6.4**) | Underside leaf images, flower/growing-point images, trap station images | YOLO11-s tiled 1536 px + per-sub-task heads; trap counter | Per-sub-task counts and symptom classes | Per sub-task, see 6.4 | varies | Edge | 1 |
| M11 | Nutrient / abiotic disorder | Leaf crops + multispectral indices + fertigation context | Multi-label classifier + tabular fusion | Deficiency suspicion, BER, edema, tip-burn, leaf-roll | Flagging recall ≥ 0.75; **always advisory, never auto-dosing** | per plant | Cloud | 1 |
| M12 | Virus suspicion score | M9/M11 + multispectral + thermal + spatial statistics + 7/14-day change + **the contact/work-order sequence** (your crews' from Phase 1, the robot's own as well from Phase 3) | Gradient-boosted ensemble, isotonic-calibrated | Per-plant score 0–1 + evidence + suggested test | See 6.4 budget arithmetic | per plant per week | Cloud | 1 |
| M13 | Plant re-identification | **Substrate-slab / dripper / stem-base tag (RFID or printed code) as the identity anchor**; odometry + post fiducials and wire index as *derived, drifting* attributes; DINOv2 embedding as fallback | Deterministic anchor match + visual fallback | Stable `plant_id` | ≥ 99.5 % correct id across 30 days **measured specifically across a lowering/leaning event**, which is the stress case; wire-index-only identification is explicitly *not* claimed | per plant per pass | Edge | 1 |
| M14 | Growth-rate & trend | Time series of M6/M7/M8 | Event-aware state-space smoother + GBDT forecaster | mm/day stem-length addition, truss rate, harvest-date forecast | Stem-length growth ± 2.5 mm/day; harvest-week forecast ± 3 days | per plant | Cloud | 1 (forecasts committed in 2) |
| M15 | Image quality / abstain gate | Every frame | MobileNetV3 + blur/exposure/occlusion/condensation heuristics | keep / re-shoot / abstain | ≥ 95 % of unusable frames rejected on-robot | per frame | Edge | 1 |

M15 deserves emphasis. Most agritech field-AI failures are data-quality failures, not model failures: motion blur, specular wet-leaf highlights, backlight through film, condensation on the lens. The robot re-shoots before it reports, and every downstream record carries a quality score. M15 also emits the **wet-canopy/condensation flag** that gates cutting operations in 6.6.

### 6.3 Harvest and pruning: per-crop modality and asymmetric error budgets

**Scope note: this whole sub-section is Phase 3.** Nothing in it is attempted in Phase 1 or Phase 2, because there is no arm and no tool changer before Phase 3. What happens earlier is the preparation: the per-crop modality choices, tolerances and error budgets below are fixed in Phase 1 from the imaging data, and M3/M5 are trained and bench- or test-bay-tested off-crop through Phase 2, together with the tool-sterilisation protocol, so that Phase 3 begins with a specification that has already been argued out rather than discovered on a live crop. The tolerances are stated here, in the perception section, because they are the reason the perception specs are as tight as they are.

Harvesting is not one task, and peduncle cutting is not the right modality for all of it.

| Crop / product | Target structure | Modality | Accuracy requirement | Damage modes measured |
|---|---|---|---|---|
| Loose tomato, jointed types | Calyx abscission joint | Bend-and-detach (no blade) | Grip point ± 8 mm, bend axis ± 20° | Pull-off bruising, calyx loss, fruit drop |
| Cocktail / cherry tomato | Truss peduncle | Cut | **≤ 5 mm RMS, ≤ 10°** — this is the modality that drives M3's tight spec | Torn peduncle, lost berries, stem wound size |
| Coloured capsicum | Pedicel, close to but not into the shoulder | Cut | ≤ 4 mm RMS, ≤ 10°, stand-off ≥ 3 mm from shoulder | Shoulder cut, pedicel-less fruit (grade loss) |
| Cucumber | Stalk, quality-critical stub | Cut | ≤ 6 mm RMS; **stub length 10–15 mm, tolerance ± 4 mm** | Short/long stub, stalk split, skin scuff |
| De-leaf / side-shoot | Petiole base / shoot base | Cut | ≤ 8 mm, ≤ 15° | Stem bark wound area, snag length |

**M5 error budget, split by consequence.** A single aggregate "wrong-organ cut rate ≤ 0.5 %" is not acceptable: on the ~2,100–3,500 cut-and-pick actions one robot fits into a day (6.1), it permits ~10–18 wrong cuts every day, and a few of those end a plant's season — over a season, on one robot, that is hundreds of plants.

| Tier | Events | Budget | Control |
|---|---|---|---|
| Catastrophic | Growing point, main stem girdling, un-ripe truss severed | **Effectively zero.** Not defended by a classifier threshold | Hard geometric/kinematic interlock (keep-out volume around the head and main stem derived from M4 + M7 skeleton), mandatory pre-cut confirmation image, **two-model agreement required**, abort-on-disagreement |
| Recoverable | Wrong leaf, extra side-shoot, over-long snag | ≤ 0.5 % of cuts | Classifier threshold + post-cut verification log |

The consequence of a catastrophic cut (the plant's remaining season yield lost, plus a replant and gap-fill cycle) is what justifies the hard interlock rather than a classifier threshold; the value drivers are set out qualitatively in Section 11.

```mermaid
flowchart LR
  A[Row scan RGB-D + pose] --> B[M13 plant id via slab tag]
  B --> C[M1 fruit/truss]
  C --> D[M2 stage/size]
  D -->|at spec| E[M3 pose, per-crop modality]
  B --> F[M4 organ seg]
  F --> G[M5 prune targets]
  G --> H{Catastrophic keep-out + 2-model agree}
  E --> I[Reachability + collision check]
  H -->|pass| I
  H -->|fail| J[Abort, flag for human]
  I -->|feasible| K[Arm action, Sec 4]
  I -->|occluded| L[Defer, retry next pass]
  K --> M[Verify image + contact log]
  M --> N[Outcome: clean / drop / damage / wrong organ]
```

All of these tolerances are **eye-in-hand and base-independent**: the ≤ 5 mm RMS figures are measured in the camera frame at the moment of the pre-cut confirmation image, from a stationary base with the stabiliser legs deployed and the chassis levelled, with the servo loop closing on the target structure rather than on a commanded world position. A wheeled base cannot hold ±5 mm in world coordinates (6.5), so no cut is ever commanded open-loop from a map pose; if the base settles or the IMU reports movement between the confirmation image and the cut, the attempt aborts and re-acquires. One further consequence of skid-steer: pivot turns are not permitted inside a row (they scrub the surface and can tear mulch film), so a deferred target is retried on the next pass or on the return run of the same path, never by turning around in the row.

Two points of engineering honesty: **occlusion, not recognition, is the bottleneck** — published robotic-harvest results for high-wire tomato and sweet pepper land in a broad 60–90 % success-per-attempt band depending on canopy management, lower on dense capsicum — and **verification closes the loop**: every pick and cut is followed by a confirmation image whose outcome becomes a labelled example automatically. We will not quote a headline pick rate until the pilot measures it on your cultivar and your leaf-pruning regime.

**The Phase 3 gates these specs are judged against**, each task going live only after it passes its own gate: de-leafing **80–92 % success per attempt with under 2 % stem or truss damage**; selective harvest **60–85 % success per attempt with under 5 % fruit damage**; and, cumulatively, **yield +2–6 % against control bays**. That yield effect belongs to Phase 3 and to the hands-on work — timely de-leafing, side-shoot and truss pruning, and harvest at stage — not to Phase 2. Phase 2's own yield effect is the information effect: earlier detection, better forecasts and better decisions. It is real but it is small and hard to attribute, and we would rather say so than book the de-leafing gain twice.

### 6.4 Disease, pest and virus: classes, aggregation, and the arithmetic

**Priority classes per crop.** The list below is a proposal to be re-ranked against *your* three-season disease history in Phase 1, not against public-dataset availability.

| Crop | Priority classes | Imaging note |
|---|---|---|
| Tomato | *Alternaria* early blight; **Oidium-type powdery mildew (*O. neolycopersici*)** — superficial white colonies, upper surface; *Botrytis* grey mould incl. stem lesions and fruit ghost spot; leaf mould (*Passalora/Fulvia*) — upper chlorosis, **lower-surface sporulation**; bacterial canker/spot (refer-to-agronomist class); leaf-curl virus symptom complex → M12 | Lower-surface imaging mandatory for *Passalora* |
| Capsicum | **Leveillula-type powdery mildew (*L. taurica*)** — chlorotic upper blotches with **underside sporulation**; anthracnose (*Colletotrichum*); bacterial leaf spot (*Xanthomonas*); *Phytophthora capsici* stem/collar; *Botrytis* | **Splitting Oidium from Leveillula is not pedantry**: an upper-surface-only model systematically misses the class that dominates hot Indian conditions |
| Cucumber | **Downy mildew (*Pseudoperonospora cubensis*)**; **cucurbit powdery mildew (*Podosphaera xanthii* / *Golovinomyces*)**; gummy stem blight (*Stagonosporopsis*); angular leaf spot (*Pseudomonas syringae* pv. *lachrymans*) | Downy mildew requires underside sporulation view and angular-lesion-vs-vein geometry |
| Later (Section 10) | Rose/gerbera downy mildew, *Botrytis*, black spot | Photoperiod constraint, see 6.6 |

Late blight is deliberately **not** a top-5 class for Indian protected cultivation; *Alternaria*, *Leveillula*, bacterial wilt and the leaf-curl complex matter more. It remains in the taxonomy as a low-prior class.

**What the canopy cameras cannot see.** Stated plainly, because a large share of polyhouse loss sits here: *Fusarium* and *Pythium* crown/root rot, *Ralstonia* bacterial wilt, nematodes, in-slab EC and water content, internal fruit quality (Brix, firmness, internal rot), and seed-borne or latent infection before symptom expression. These are **inferable only indirectly** — wilt pattern and recovery dynamics, stem-base imaging, leaf-temperature/water-status anomaly against the bay baseline, growth-rate break — and always as "investigate the root zone of plant X", never as a diagnosis. We do not claim disease coverage; we claim coverage of the **symptomatic foliar and fruit set, plus indirect root-zone suspicion**.

**Required discrimination pairs.** Generic "confusion against look-alikes" is unenforceable. These named pairs carry acceptance thresholds (pairwise balanced accuracy on the golden set):

| Pair | Target | Why hard |
|---|---|---|
| Virus mosaic vs. Mg/Fe interveinal chlorosis | ≥ 0.85 | Both interveinal; pattern geometry and plant-position statistics separate them |
| Virus leaf-curl vs. phytotoxicity vs. heat/light stress | ≥ 0.80 | Needs spray log and climate context, not pixels alone |
| *Leveillula* chlorosis vs. nutrient chlorosis | ≥ 0.85 | Resolved only by underside sporulation imagery |
| *Botrytis* fruit ghost spot vs. thrips/mechanical scarring | ≥ 0.80 | Ring morphology at ≤ 0.08 mm/px |
| Downy vs. powdery mildew (cucumber) | ≥ 0.90 | Angular vein-bounded vs. superficial colony |

**Alert aggregation — the chain that makes the false-alarm budget enforceable.** A high per-class recall at leaf-crop level and a ceiling of ≤ 20 alerts/day cannot be reconciled at the level of the raw model output: at ~25,000 plants × ~12 leaf crops = **~300,000 crop inferences/day**, leaf-crop precision of 0.70 would produce thousands of alerts. The two numbers can only coexist through aggregation:

| Level | Rule | Target |
|---|---|---|
| Leaf crop | Raw model output, M15-gated | Recall ≥ 0.80, precision ≥ 0.45 |
| Plant | **k-of-n**: ≥ 2 positive crops of the same class on the same plant in one pass | Lifts precision, loses early single-lesion cases |
| Plant, confirmed | **Persistence**: positive on ≥ 2 consecutive passes (≤ 48 h) | Kills transient optical artefacts |
| Bay / alert | **Spatial clustering**: ≥ 3 affected plants within a 5-plant-radius neighbourhood, flagged by **Getis-Ord Gi\*** (a local statistic, since what matters is where the cluster is, not whether the farm as a whole is clustered), with neighbourhood and multiple-comparison handling stated | **Plant-level FP ≤ 8 × 10⁻⁴/day ⇒ ≈ 20 alerts/day at 25k plants.** Plant-level recall for *established* lesions ≥ 0.75; single-lesion first-day recall is explicitly lower |

We will **not** claim this FP rate follows from independent crop errors — it does not. Correlated causes (wet canopy, backlight hour, dirty optics) dominate, which is why M15 gating and persistence are load-bearing. The 8 × 10⁻⁴ figure is a **budget to be met empirically on the Phase-1 bench**, with thresholds tuned to it.

**Virus: suspicion, not diagnosis.** RGB alone cannot diagnose virus — mosaic, mottling, curl, marbling and bronzing overlap heavily with deficiency, phytotoxicity and heat stress. Any claim of reliable ToBRFV/ToLCNDV/TYLCV/CMV identification from a photo is overselling. M12 fuses symptom probabilities, multispectral red-edge/NIR change, thermal anomaly, **spatial pattern with a vector-aware prior** (whitefly-vectored ToLCNDV/TYLCV cluster near vents and entries; non-persistent CMV is scattered; **mechanically transmitted ToBRFV/PepMV spread row-directionally and follow the robot's and the workers' own work order**, which is why the contact sequence is an M12 covariate), and 7/14-day temporal change on a stable plant id.

Budget arithmetic, in one unit: **≤ 5 actionable virus alerts/day at ~27,500 plants = 1.8 × 10⁻⁴ FP per plant-day = 0.013 FP per 1,000 plants per day (≈ 1.3 per 1,000 per week).** That implies **per-plant specificity ≥ 99.98 %** at the alert level. Honestly: no single-pass model reaches that. It is reachable only post-aggregation (persistence ≥ 2 passes + Gi\* clustering + multispectral change confirmation) and only by accepting materially lower recall on isolated first-symptom plants. We state that trade-off rather than hide it.

The triage claim is stated as a **change in sampling basis**, not as a multiplier — today your scouts visually sample on the order of 0.5–2 % of plants per week and test a handful; one robot screens 100 % of plants on every rotation cycle — daily at the pilot's ~1 ha — and M12 hands back ~35 ranked plants/week for lateral-flow testing, with the evidence attached. The sampling-basis argument is what survives on a longer cycle too: even at a 2–3 day drive-by interval on a larger farm, 100 % of plants screened every few days against 0.5–2 % inspected per week is the same order-of-magnitude change in basis, with the cycle interval reported rather than hidden. We will measure the Phase-1 baseline (plants inspected/week, plants tested/week, days-to-first-detection) and report improvement against it.

A positive score triggers a **mandatory confirmation loop**, never an action: lateral-flow immunoassay on the suspect plant plus 2–4 neighbours, escalating to LAMP or lab ELISA/RT-PCR per your biosecurity SOP. **Who takes the sample is a phase question.** In Phase 1 and Phase 2 the robot flags and maps the suspect plant and queues the sample task with its plant id, bay position, evidence crops and suggested test, and **a staff member takes the leaf sample, guided by that flag** — the robot has no arm and no sampler, and the walk-up is short because the plant is located exactly. From Phase 3 the leaf-punch lab sampler on the arm can take the punch itself, under the same sterilisation protocol as every other tool, with the robot photographing the sampling. In every phase the lab result is written back as a hard label. Those confirmed labels are the only ground truth M12 trains on.

**Perception-side biosecurity rules (not deferred to Section 9).** Rules 1 and 2 bind the robot's own tools and therefore take effect in **Phase 3**, with the protocol written and validated as a **Phase 2 gate** — no blade touches a crop plant until that gate is passed. Rule 3 is live from **Phase 1**, because workers' hands and tools transmit virus whether or not a robot does.

1. **Default blade sterilisation cadence is per-plant** for any cutting tool on tomato/capsicum where ToBRFV/PepMV is in scope, degrading to per-N-plants only on your written agronomic sign-off. Suspicion is, by construction, discovered *after* contact, so sterilisation cannot be conditioned on it. In Phase 2 this is proven on the bench — heat-sterilisation dwell and temperature validated against a written protocol, with swab or bioassay evidence — before Phase 3 cutting goes live.
2. **Every tool contact is logged per plant** with timestamp, tool id and sterilisation event. A later lab-positive result yields a **contact-trace list of exposed plants** within seconds, which is a deliverable in its own right. From Phase 3 this covers the robot's tools; in Phase 1–2 the same log structure carries the **manual** work orders your staff record, which is where the transmission risk actually sits until the arms arrive.
3. **The work order is an M12 input feature** — your crews' row order from Phase 1, and the robot's own contact sequence as well from Phase 3 — so human- and machine-mediated spread is modelled rather than mistaken for natural clustering.

**Hyperspectral** (line-scan, 400–1000 nm) shows real pre-symptomatic promise in the literature but remains research-grade in a commercial polyhouse: light stability, data volume and calibration burden. Production sensor is multispectral (5–10 band), with an optional hyperspectral cart as a joint research track (Section 10).

**M10, split by detection mechanism** — a single underside-imaging pipeline is the wrong mechanism for three of the five pests, which are detectable only through damage symptoms, mines or trap counts:

| Sub-task | Mechanism | Required GSD | Metric |
|---|---|---|---|
| Whitefly adults + pupal scales | Direct detection, underside | ≥ 10 px across a 1 mm target ⇒ **≤ 0.10 mm/px** | Recall ≥ 0.80, count error ≤ 20 % vs. manual leaf count |
| Aphid colonies | Direct, colony-level | ≤ 0.15 mm/px | Colony presence recall ≥ 0.85 |
| Two-spotted mite | **Damage symptom** (stippling, webbing, bronzing) — a 0.4 mm mite is not the practical target | ≤ 0.05 mm/px | Infested-leaf recall ≥ 0.75; severity class ± 1 |
| *Tuta absoluta* | **Leaf/fruit mines** + **pheromone delta trap counts** | ≤ 0.10 mm/px for mines | Mine recall ≥ 0.80; trap count error ≤ 15 % |
| Thrips | **Flower/growing-point imaging + silvering damage + blue sticky traps**; adults are largely in flowers, not on undersides | ≤ 0.08 mm/px | Silvering recall ≥ 0.70; trap count error ≤ 15 % |
| Trap stations | Yellow (whitefly/aphid), blue (thrips), pheromone (*Tuta*) | fixed-mount | Count error ≤ 15 %, species split ≥ 0.85 |

### 6.5 Optics, pose and radiometric calibration budgets

**GSD, exposure and blur per camera** (there is no single blur figure for the payload: each camera has its own GSD, and the macro pipeline is the binding constraint):

| Camera | GSD | Mode | Exposure / strobe | Blur at speed |
|---|---|---|---|---|
| Wide scan RGB (D435i / OAK-D) | ~0.5 mm/px | Drive-by 0.35 m/s | 1–2 ms strobe | 0.7–1.4 px — acceptable |
| Fruit/truss close RGB-D (D405) | ~0.2 mm/px | Drive-by | 0.8 ms | ~1.4 px — acceptable |
| **M9 macro leaf** | **0.03–0.08 mm/px** | **Stop-and-stare**; where drive-by is unavoidable, **≤ 150 µs strobe** at 0.35 m/s ⇒ ≤ 1.8 px, requiring ~3–5× the flash energy and a controlled 90–140 mm leaf stand-off | 150 µs–1 ms | 1.8 px (stare) |
| Underside pest | 0.05–0.10 mm/px | Stop-and-stare, 60–120 mm | 300 µs | sub-px |
| Multispectral | 0.3 mm/px | Stop-and-stare, active strobed bands | per-band | sub-px |
| LWIR radiometric | 1.5 mm/px | Drive-by + stare | 9 Hz frame | n/a |

**Pose and calibration error budget** (this is why M7 internode is specified at ± 8 mm):

| Term | Estimate (1σ) |
|---|---|
| Base pose between fiducials — wheel odometry on loose sand/soil/film, fused with 3D LiDAR, IMU and optional visual-inertial odometry in the EKF; wheel slip detected by odometry-vs-LiDAR/VIO disagreement | **10–25 mm** (a wheeled base on a deformable surface is worse than a guided one; this is the dominant term and we size the rest of the budget around it) |
| Fiducial re-localisation (AprilTag on post, every 4–6 m) | 1.5–3 mm |
| Arm repeatability (Section 4 class; Phase 3 term only — no arm contributes to the Phase 1–2 budget) | 0.05–0.1 mm |
| Hand-eye calibration residual | 1.5–3 mm |
| Depth noise at 300 mm (stereo class) | 1–3 mm |
| **Raw odometry-fused multi-view** | **≈ 11–27 mm — larger than any millimetre-class phenotyping tolerance on its own** |
| **After visual bundle adjustment / ICP on plant features** | **≈ 2–4 mm relative within one plant** |

Multi-view fusion is therefore anchored on the plant's own features, with pose as initialisation only. This is not a refinement but a load-bearing design decision on a wheeled platform: because the base pose term is 10–25 mm rather than a few mm, **no phenotyping measurand is allowed to depend on base pose**. The consequences are already carried in the model specs: M7 internode at ± 8 mm, stem *length added* rather than absolute head height (6.7), M6 measured from a scale-resolved silhouette with a projected pattern and a known stereo baseline rather than from arm-plus-base kinematics, and M13 anchored to the slab/dripper tag rather than to distance travelled. Absolute localisation (± 3–5 cm from the EKF with AprilTag/QR fixes on row-end posts, Section 3) is used only to know *which* plant and *which* bay, never to measure it. Intrinsics/extrinsics are re-verified weekly on a carried target; drift beyond 1.5× the residual raises a maintenance alarm.

**Base motion and capture stability.** A tyred base crossing drip laterals, hoses and film folds pitches and rolls, so two rules: every stare capture is taken stationary — with the stabiliser legs deployed and the chassis IMU-levelled whenever the mast is up — and every drive-by capture is global-shutter and strobe-dominant (strobe-to-ambient ≥ 4:1, exposures of 0.15–2 ms per the table above), so the blur figures above are set by the strobe, not by chassis motion. A frame captured while the IMU reports angular rate above the stare threshold is rejected by M15 as a motion reject and re-shot.

**Colour and radiometric calibration.** Mixed daylight through hazy film plus HPS/LED supplement makes uncontrolled colour useless day-to-day. Therefore: a **colour checker and a reflectance reference panel carried on the sensor mast, in-frame on every stare capture** (mast-carried in Phase 1–2 because there is no arm; a Phase 3 arm may additionally present the panel at leaf stand-off, but no calibration depends on an arm existing); strobed illumination dominant over ambient (strobe-to-ambient ≥ 4:1) so white balance is a fixed, known condition; per-band **active strobed multispectral illumination with an in-frame reflectance panel**, because MicaSense-class aerial cameras assume a downwelling sensor and sunlit reflectance that do not hold at 100–300 mm indoors — a per-band-calibrated filter arrangement on a global-shutter mono sensor is the preferred build. Band set and rationale: 450 nm (pigment/absorption), 550 nm (chlorosis), 670 nm (chlorophyll absorption), 700–720 nm (red edge — earliest stress signal), 800 nm (NIR structure), 900–970 nm (water band). **Stability acceptance test: index drift on a fixed artificial target over 30 days must stay below 30 % of the smallest symptom effect size we intend to detect — concretely, NDRE drift ≤ 0.015 against a target effect of ≥ 0.05.** If we cannot hold that, the 7/14-day multispectral change features are dropped from M12 rather than reported as noise.

### 6.6 Operating windows: what 24×7 actually means

24×7 is a throughput argument, not a licence to prune at 03:00.

In Phase 1 and Phase 2 only the first and third rows of this table apply: all permitted work is non-contact, so the one gate is image quality, and the robot genuinely can work any hour of the night. The cutting row is a **Phase 3** constraint, written now because it sets how much of the day the arms will actually be allowed to cut in — a real limit on the Phase 3 throughput numbers, and one that is easy to leave out of a plan until it bites.

| Window | Permitted | Gate |
|---|---|---|
| Any hour (Phase 1 onward) | Non-contact scanning, imaging, phenotyping, thermal, trap reads | M15 quality gate only |
| Cutting operations (de-leaf, truss prune, cut-harvest) — **Phase 3** | Only on drying foliage | **Blocked when M15 flags condensation, when fixed-net RH > 85–90 %, or when the leaf-wetness estimate is positive; VPD must be rising.** Wounds opened on wet, high-RH foliage cannot dry and are a direct route for *Botrytis* stem lesions and bacterial canker — growers prune on drying foliage deliberately, and we will not override that |
| Night hours | Scanning and non-contact work (Phase 1 onward); bend-and-detach harvest permitted from Phase 3, subject to the same wetness gate | Enclosed, shielded, narrow-aperture strobes only; **no broad-spectrum area work lighting** — night light attracts lepidopterans including *Tuta absoluta* into the house |
| Cut-flower extension (rose/gerbera/chrysanthemum) | **Open item.** Photoperiod sensitivity must be assessed with your agronomists before any night operation in a photoperiod-managed crop | Section 10 gate |

### 6.7 High-wire crop operations as first-class events

In high-wire tomato and cucumber the crop is leaned and lowered weekly: head height drops abruptly by 200–400 mm and the stem's position along the wire drifts ~0.5–1.0 m/week relative to its slab. Two consequences for the measurands:

- **The growth measurand is stem length added, not absolute head height.** Head position is tracked relative to a marked node or the clip/lean datum; absolute height differencing produces large negative steps every lowering day.
- **Identity anchors to the slab/dripper/stem base, not the wire.** The wire index is a derived, drifting attribute. M13's target is stated against the slab tag and is tested across a lowering event.

These farm operations are logged events in the data model (Section 8) and are consumed as **known discontinuities** by the M14 smoother: lowering/leaning, de-leafing, truss pruning, clip placement, replanting, gap-filling, spray applications, screen/film changes, LED retrofits, and **the robot's own actions**. An unexplained discontinuity with no matching event is itself an alert ("did a lowering happen that nobody logged, or is this a plant collapse?").

### 6.8 From measurements to features: the per-plant time series

Every pass writes one row per plant (Section 8 schema):

`plant_id, slab_id, timestamp, stem_len_added_mm, head_offset_mm, stem_dia_mm, stem_dia_clock_time, internode_len_mm[], leaf_count, leaf_area_cm2_est, truss_count, flowering_node, fruit_count_by_stage[], leaf_temp_C, leaf_minus_air_K, leaf_minus_air_err_K, symptom_probs[], pest_counts[], virus_score, contact_events[], farm_events[], quality_flags, freshness_s, model_versions`

Derived features the Farm Brain reasons on:

- **Daily growth (mm/day)**: event-aware smoothed **stem length added**; typical high-wire tomato runs ~15–30 mm/day with light sum — the *deviation* from the bay's own rolling baseline is the signal.
- **Vegetative/generative balance**: stem diameter ÷ growth rate (same-clock-time readings only), internode trend, flowering node vs. head — the classic Dutch indicators, now on a weekly per-plant rotation rather than a 10-plant weekly sample.
- **Assimilate load**: stage-weighted fruit count and days-after-set against measured PAR integral.
- **Stress index**: leaf-minus-air ΔT vs. VPD, lagged 0–3 h against irrigation events, carrying its ± 0.5–0.7 K error.
- **Change features for M12**: 7/14-day deltas on calibrated colour/NIR indices, symptom-probability slope, **Getis-Ord Gi\* neighbour-contagion statistic on a 5-plant radius**, and work-order-sequence proximity to any confirmed positive.
- **Forecasts**: harvest week per truss, weekly kg/m² band, expected labour hours. These are a **Phase 2** deliverable: the features above are recorded from Phase 1, but a forecast needs your own seasons of data behind it before it is worth acting on, so Phase 1 reports the measured series and Phase 2 commits to forecast accuracy and moves climate and fertigation advice into approve-to-act.

### 6.9 Data strategy, labelling effort and validation

| Stage | Approach |
|---|---|
| Baseline first | **Before any target is judged, we measure current practice** in weeks 1–4: scouting sample fraction (% plants/week), days-to-first-detection by disease, historical false-call rate, agronomist hours/ha/week, plants lab-tested/week. Success is defined as improvement against those measured numbers. |
| Bootstrap | **PlantVillage is single-leaf, lab-background, uniformly lit; models trained on it collapse in a canopy** — weak initialisation only. We will name only datasets we can cite with a verifiable identifier and licence at contract time, with crop, domain and size stated. Arable and weed-phenotyping sets such as PhenoBench are out of scope here: they are not greenhouse vine crops. **For *Leveillula* underside sporulation, cucumber downy mildew at macro scale, and ToBRFV symptomatology, we are not aware of a suitable licensed public set — those classes start from your farm's data.** That is a stronger statement than a padded list. |
| Synthetic | Blender/Isaac Sim procedural vine crops with domain randomisation (leaf texture, truss load, lighting, film haze, wet leaves). Target: usable cold-start detection/segmentation by pilot week 4, tapering as real data accumulates. |
| Capture, retention and storage | 6 cameras, ~30 FPS, ~8 h capture ⇒ **~5 × 10⁶ raw frames/day**, of which M15 and the rotation schedule retain a curated subset. Retention: all stare captures (≈ 5,000 plants × 6 views = 30,000), plus diversity-sampled drive-by frames (and, from Phase 3, every arm-action verification frame) ⇒ **~50–80k retained frames/day/robot**, ~0.6 MB/frame ⇒ **30–50 GB/day on-farm, ~1.0–1.5 TB/month local**. Only evidence crops, thumbnails and structured records leave the farm: ≈ 60–80k crops/day at 60–120 kB ⇒ **~5–9 GB/day compressed, 15–40 GB/month egress**. Full-resolution frames stay on the farm NAS with a 90-day rolling window (365 days for lab-confirmed cases). |
| **Worker privacy** | Robot cameras continuously record aisles where people work. **On-edge person detection runs ahead of retention; face and body regions are blurred irreversibly before any frame is written to disk**, and any frame containing a person is retained at most 7 days unless it is an incident record. Worker notice and consent are the client's legal obligation under India's DPDP Act (and GDPR for any EU-linked entity); we supply the tooling, the retention controls and the DPIA inputs. Tenancy and data-protection terms are in Section 8. |
| Labelling | CVAT/Label Studio + SAM 2 pre-masks. **Your agronomists label the agronomic classes** — never offshore annotators. Agreement metric per task type: **Cohen's κ / Krippendorff's α for class labels (accept ≥ 0.7); mask IoU ≥ 0.75 and boundary F ≥ 0.7 for segmentation; matched-detection F1 at IoU 0.5 ≥ 0.8 for detection; mm error for keypoints (≤ 4 mm); absolute error ≤ 10 points for severity %.** Dual annotation on 15 % of items. Below threshold on a class means the class definition is wrong, not the labeller, and we rewrite the rubric with you. |
| Active learning and **honest agronomist time** | Queue split by effort, because the two kinds of item differ by more than an order of magnitude in the time they take, and a single aggregate figure would understate the agronomist's day: **(a) triage verifications** — accept/reject a pre-mask, confirm a class, 5–10 s each, 250–450/day; **(b) full annotations** — lesion masks, severity %, and (as off-crop preparation for Phase 3, not because anything is being cut) prune-target selection on images, 1–3 min each, 20–40/day. Derived agronomist time: **≈ 1.2–2.3 h/day in months 1–3, settling to 30–50 min/day from month 4** as the triage share rises. This is a real resource line, and it is in Section 11 alongside GPU training hours, annotation tooling, storage/egress and the model-maintenance retainer scope. |
| Per-farm fine-tuning | Shared backbone + per-farm adapter heads (LoRA-style). Your labels and images stay in your tenant; no cross-customer training without written permission (Section 8). |
| Cold start on change | A new cultivar, a new planting, a film/screen replacement or an LED retrofit all cause drift. Expected recovery effort per event (estimate): **detection/segmentation 150–400 new labels, 3–7 days to regain gate; disease classifiers 400–900 labels, 2–4 weeks; M2 stage grading 200–300 fruit, 1 week**. Responsibility is a contract term: cultivar and structural changes are a change-request line; drift we cause through model updates is ours. |
| Class imbalance | Focal loss, class-balanced sampling, hard-negative mining from the named look-alike pairs, plus **embedding-space anomaly detection** so an unseen symptom still surfaces as "unknown abnormality — scout it". |

**Statistical power for the rare classes that carry the value story.** This is the most important honest limitation in the section.

| Class | Expected confirmed positives, 1 ha × 1 season | Achievable 95 % CI on recall at that n | What is therefore testable in the pilot |
|---|---|---|---|
| *Alternaria*, powdery mildew, *Botrytis* | 10²–10³ affected plants | ± 3–8 points | **Yes — recall and precision are properly testable** |
| Downy mildew (cucumber) | 10²–10³ when it occurs; may not occur | ± 5–10 points if an outbreak happens | Conditional on an outbreak |
| Bacterial canker/spot | 10–50 | ± 15–25 points | Presence/absence usefully testable; recall is not |
| Virus (ToBRFV/ToLCNDV/TYLCV/CMV) | **0–15 confirmed** | ± 30–45 points, i.e. uninformative | **Recall ≥ 0.85 cannot be statistically established in one pilot season. We say so now rather than at the Phase-2 review.** |
| Late blight | ~0 in Indian protected cultivation | — | Not testable |

Phase-2 gates for the rare classes are therefore **proxies, declared as proxies**: (a) artificially inoculated sentinel plants in a physically isolated sentinel bay under a written biosecurity protocol with your plant-health officer's sign-off; (b) backfill from your own historical image and lab-result archive; (c) cross-site data pooling with other clients' written consent. The virus gate at Phase 2 is **"the triage pipeline demonstrably surfaced every lab-confirmed positive that occurred, within N days of first symptom, within the alert budget"** — a censored-observation claim, not a recall estimate.

**Evaluation protocol.** Held-out **bays**, not held-out images: random image splits leak badly because adjacent frames show the same plant. Two bays plus one later-planted block never enter training, with a frozen golden set of ~3–5k adjudicated images for release gating. Reporting is per-class precision/recall with CIs, the named discrimination pairs, and stratification by lighting hour, wetness and canopy density. Hard release gates: (a) no regression > 2 points recall on any priority class; (b) the false-alarm budget in 6.4 (≤ 20 disease alerts/day, ≤ 5 virus alerts/day at ~27.5k plants) — an alert stream your scouts stop reading is worse than no alerts. The budget is yours to change.

### 6.10 Edge inference budget

Single Jetson AGX Orin 64 GB, 60 W mode, TensorRT. Two operating points, both summed in one currency, both held to ≤ 80 % GPU for thermal headroom in a sealed IP65 enclosure at 40 °C ambient.

As in 6.1, the two right-hand columns are two phases: **scan mode is the Phase 1–2 load** (M3 and M5 contribute nothing to it, because there is no arm), and **harvest mode is the Phase 3 load**. The point of showing both is that the same single compute module carries either one — the Phase 3 arms do not force a compute upgrade.

| Pipeline | Res / batch | Precision | Throughput | Scan mode (Phase 1–2) | Harvest mode (Phase 3) |
|---|---|---|---|---|---|
| M1 detection | 1280×720 | INT8 ✔ validated | 30 FPS | 22 % / 7 W | 22 % / 7 W |
| M4 organ segmentation (YOLO11-seg) | 960×544 | INT8 ✔ | 12 FPS | 26 % / 8 W | 26 % / 8 W |
| M15 quality gate | 224², batch 8, **every frame** | INT8 ✔ | 180 FPS | 6 % / 2 W | 6 % / 2 W |
| M2 stage/size (batched crops) | 384², batch 16 | INT8 ✔ | 200 crops/s | 7 % / 2 W | 7 % / 2 W |
| M9 macro classifier (stare) | 384², batch 8 | INT8 ⚠ to be validated | 120 crops/s | 9 % / 3 W | 4 % / 1.5 W |
| M10 tiled pest (stare) | 1536 px, 6 tiles | INT8 ✔ | < 400 ms/leaf | 8 % / 2.5 W | 2 % / 1 W |
| M3 keypoints (per truss, **near-continuous in harvest**) | 320² | FP16 (transformer/keypoint INT8 not assumed) | < 25 ms | 0 % (not loaded) | 15 % / 5 W |
| M5 ranking + interlock geometry | — | FP32 CPU | < 40 ms | 0 (not loaded; the ranking runs offline on recorded data as Phase 3 preparation) | 2 CPU cores |
| M13 DINOv2 fallback embedding (on anchor-tag miss, ≤ 2 % of plants) | 224² | FP16 ⚠ ViT INT8 PTQ loses more than CNNs; QAT or mixed precision if needed | 60/s | 4 % / 1.5 W | 4 % / 1.5 W |
| M8 thermal fusion, M6 silhouette fit | — | CPU/VPI (**no precision entry — no learned model**) | < 30 ms | 2 CPU cores | 2 CPU cores |
| **Total GPU / power** | | | | **82 % / 21 W → trimmed to 76 % by halving M9 stare rate** | **76 % / 26 W** |

Precision commitments: INT8 PTQ is assumed only for CNN detectors and classifiers. **Transformer and ViT-class models are FP16 by default**; where we want INT8 we will earn it with QAT and publish a **measured accuracy-vs-precision table on the Phase-1 bench**, per model, before any INT8 engine ships. Mask R-CNN is used only as an offline reference model for exactly this reason.

Operating point: continuous drive-by at **0.30–0.35 m/s** with global-shutter capture and strobed illumination; stop-and-stare for M6, M9-macro, M10, M7 full and any M15 reject — and, from Phase 3, for M3 at every cut or pick attempt. Deep work (M7 full, M11, M12, M14, re-scoring) runs overnight on the farm server.

### 6.11 Contract to the Farm Brain, human loop, and pipeline integrity

**Freshness and confidence contract.** Every fact handed to Section 7 carries `measured_at`, `freshness_s`, `confidence`, `quality_flags`, `model_version` and `aggregation_level`. The Farm Brain must refuse to act on a stale fact:

| Fact class | Max age before stale | Degraded-mode behaviour |
|---|---|---|
| Fruit presence / stage | 24 h | Harvest-forecast figures marked low-confidence; from Phase 3, re-scan before dispatching a pick |
| Leaf temperature, ΔT | 6 h | Climate advice falls back to fixed-net sensors only |
| Disease alert | 48 h, 2-pass persistence required | Below 2 passes the alert is "watch", not "act" |
| Stem diameter, architecture | 7 days (rotation) | Balance indicators marked low-confidence |
| Virus score | 7 days | No quarantine recommendation on a stale score |

**Defined degraded modes**: if M15 rejection exceeds 25 % of frames in a bay (wet canopy, condensation, dirty optics), that bay's disease and pest outputs are suppressed rather than degraded, the Farm Brain is told "no observation", and a cleaning/dry-out task is raised. If a model is rolled back mid-day, all facts produced by the rolled-back version are re-scored overnight and any alert raised from them is re-evaluated; the audit trail shows both versions.

**Human-in-the-loop interface.** The scout's tablet view shows, per alert: plant id and bay map position, the evidence crops that drove it, the class probabilities, the look-alike alternatives considered, the suggested test, and the contact-trace list if a cutting tool touched the plant. In Phase 1 the two review actions are **confirm** and **dispute**; in Phase 2 the same screen carries the approve-to-act advisories, so a reviewed recommendation can be released as a work order for your staff in one tap. Two buttons: **confirm** and **dispute**. A dispute requires one tap for the correct class and becomes a labelled training item within the hour, tagged as field-disputed and weighted accordingly. Our side's SLA: a drift alarm or a dispute-rate spike above 2× baseline gets a response from our team within **1 business day**, a diagnosis within **3 business days**, and a corrective model or threshold change within **10 business days** — alarms route to us, not to your staff, and now with a clock on them.

**What the Phase 2 accuracy work buys in human terms: one agronomist overseeing 100+ acres (≈40 ha).** This is the Phase 2 outcome the whole of this section is pointed at, and it follows directly from the aggregation chain in 6.4 and the review interface above. The AI checks every plant; the agronomist reviews only the flagged ones. The arithmetic is the alert budget: an alert stream held to ~20 disease alerts and ~5 virus alerts per day per 25,000-plant hectare, each arriving with its evidence crops, its look-alike alternatives and its suggested test already attached, is minutes of expert attention per hectare per day rather than the days of walking that a scouting round costs. What makes it possible is Phase 2's accuracy and false-alarm work specifically: at Phase 1 precision the same area would bury one person. Two honest qualifications. First, **40 ha is not one robot's area** — at that scale the farm runs several robots, or accepts the longer visit cycles and stratified rotation described in 6.1, and the observed per-plant interval is reported rather than hidden. Second, this is **a target to be measured in the pilot and scale-up**, from the baseline we record in weeks 1–4 (agronomist hours per hectare per week, plants inspected, plants tested), not a result. And it is explicitly a release of **scouting, recording and decision time** — the expert's hours. It is not a release of hands-on crop work; that only begins with the Phase 3 arms.

**Pipeline integrity.** Model artefacts and TensorRT engines are signed; the robot verifies the engine hash against the registry at every boot and refuses to run an unsigned or mismatched engine. Camera feeds are authenticated per device with a per-frame sequence and periodic in-frame reference-target check, so a swapped or replayed feed is detected rather than silently believed. Every inference record stores model version and dataset snapshot (DVC/LakeFS), so any agronomic decision is reproducible months later, and rollback is a config change, not a rebuild. **Offline behaviour**: the robot operates fully autonomously for scanning and alerting — and, from Phase 3, for harvest and pruning as well — for **at least 14 days with no uplink**, buffering records locally and syncing on reconnection; only cloud-side models (M7 full, M11, M12, M14) degrade, and they degrade to explicit "unavailable", never to a guess.

Section 7 describes how these features drive agronomist-authored rules, calibrated advisories and event-driven responses; Section 9 covers the physical biosecurity, quarantine routing and safety interlocks that implement the rules in 6.4 and 6.6; Section 10 holds the staged automation targets and the pilot gates; Section 11 carries the perception programme's resource lines — GPU training hours, annotation tooling and agronomist hours, farm storage and cloud egress, per-robot compute, and the ongoing model-maintenance retainer. Commercial figures will be provided separately on request.



## 7. Farm Brain: agronomist-trained decision AI, digital twin & event-driven response

The robot (Sections 3–4) and the sensing layer (Sections 5–6) produce observations. The Farm Brain is the layer that turns observations into **decisions with provenance** — a decision that can be explained, approved, audited, reversed and improved. This is the part of the system that cannot be bought off the shelf, because it encodes *your* agronomists' judgement about *your* crop, varieties, substrate, climate and market windows. It is also the part we deliberately build conservatively: an AI that is confidently wrong about a 1.5 ha high-wire tomato crop can destroy a quarter's production in a week.

Three design principles run through this section:

1. **Separation of reasoning from acting.** Statistical and language models may *propose*; only a deterministic, versioned policy engine with explicit guardrails may *act*.
2. **Transmission route and legality are first-class.** A disease event is not meaningful until the Brain knows how the pathogen moves; a chemical or biological recommendation is not valid until it passes a registration/residue check.
3. **Safety is not in the Brain.** Human-presence interlocks, force/speed limits and emergency stop are on-robot, hard-wired, and specified in Section 9. The Brain never arbitrates a safety function and never appears in a safety-stop path.

### 7.1 Deployment, latency and failure domains

The Brain is split deliberately, because Indian polyhouse sites commonly have intermittent 4 G and we will not make crop decisions dependent on a cellular link.

| Tier | Runs | Hardware (estimate) | Behaviour when the link drops |
|---|---|---|---|
| **Edge node (on-site, in the pack-house office)** | Policy & event engine, twin materialisation, event store, the single robot's mission queue and priority scheduler (7.2), local dashboards, store-and-forward buffer | 1U / mini-tower, 16-core Xeon-D or Ryzen Embedded, 64 GB RAM, 2 × 4 TB NVMe (RAID 1), UPS 1.5 kVA, optional RTX A2000-class GPU for on-site inference re-runs | Full function. All S1–S3 agronomic logic, robot tasking and notifications to on-site staff continue. |
| **Cloud (region: India — Mumbai/Hyderabad)** | Model training, model registry, copilot LLM + RAG, long-term imagery archive, cross-site reporting | Managed Postgres + object storage + GPU training on demand | Degrades: no copilot, no retraining, no cross-site reports, no off-site push notifications except via SMS fallback. |
| **Robot** (one wheeled unit per farm, Section 3) | Real-time control, safety, navigation and localisation, local perception | Section 3/6 | Executes the last synced mission list, then returns to the dock. |

Latency budgets, measured end-to-end from sensor sample to event visible in the app: biosecurity/irrigation class **< 10 s**; climate/fertigation class **< 60 s**; vision-derived health class **< 5 min after pass completion**; forecast/plan class **< 30 min, batch**. Offline tolerance: **72 h** of full local operation with no cloud (sized by NVMe capacity at the imagery rates in Section 8); beyond that the edge node begins discarding raw frames while retaining embeddings, derived fields and the decision log.

Data governance: all personal data (operator identities, approval records, phone numbers) is stored in-region and handled as personal data under the **DPDP Act 2023** — named data fiduciary contact on your side, purpose limitation, role-based access (viewer / agronomist / approver / admin / our support engineer), MFA mandatory for any approver account, and a documented retention schedule (decision log and lab results 7 years; raw imagery 18 months default, configurable; operator location/time records 12 months). Our support access is break-glass, time-boxed and logged to the same immutable log as crop decisions.

```mermaid
flowchart TD
  A[Robot telemetry + vision<br/>Sec 3-6] --> B[Observation store<br/>time-series + object store]
  C[Fixed IoT sensors<br/>climate / substrate / traps] --> B
  D[Climate computer + fertigation<br/>read path] --> B
  B --> E[Digital twin<br/>per-plant / per-bay state]
  E --> F[Knowledge layer<br/>rules, SOPs, thresholds]
  E --> G[Crop models<br/>TOMGRO / Vanthoor priors]
  E --> H[ML predictors<br/>yield, risk, growth]
  F --> I[Arbitration + policy engine<br/>deterministic, versioned]
  G --> I
  H --> I
  I --> CC[Compliance gate<br/>CIB and RC label, PHI, MRL, REI]
  CC --> J[Action registry<br/>autonomy level per action type]
  J --> K[Robot tasks / control proposals / work orders]
  J --> L[Decision log<br/>append-only, hash-chained]
  L --> M[Agronomist review UI]
  M --> F
  M --> H
  E --> N[Copilot LLM + RAG<br/>read-only, untrusted-input sandbox]
  L --> N
  N --> M
```

The copilot has **no credential, API route or MQTT topic** that can command a valve, a setpoint or a robot arm, and cannot write a rule field directly (7.3(d)). Section 8 details network-level enforcement.

### 7.2 Digital twin: per-plant and per-bay state

Hierarchy: **farm → polyhouse → bay/compartment → row → plant/station → organ (truss, fruit, leaf)**. The design case is 1.5 ha of high-wire tomato at ~2.5 plants/m² ≈ **37,500 plant stations**. Each station has a durable physical ID — printed DataMatrix or UHF RFID clip on the gutter/wire at one tag per 4–8 plants — plus the robot's fused pose estimate (LiDAR/IMU/wheel odometry, ±3–5 cm per Section 3) and row index. Physical tags carry more weight here than on a guided platform: a wheeled base on sand or film slips, so wheel odometry alone cannot be trusted to count plant positions along a row, and the station ID is resolved from the nearest read tag plus the row-end AprilTag/QR fix rather than from distance travelled. We do not rely on vision-only re-identification either, which drifts after de-leafing and lowering.

Per-plant state vector (nullable, timestamped, with source and confidence on every field):

| Group | Example fields | Typical source | Cadence |
|---|---|---|---|
| Identity | station_id, row/bay, variety, rootstock, plant date, head position after lowering, cycle_id | commissioning + robot | on change |
| Phenotype | stem diameter (mm at head −15 cm, **non-contact**), internode length, head height, leaf count, leaf-area proxy, truss count, flowering node | robot stereo + laser line profile | per scouting pass (2–4 days at 1.5 ha, 7.2) |
| Growth | height increment (mm/day), truss appearance rate, set %, fruit-size distribution, days-to-harvest per truss | robot vision series | per scouting pass; growth rates fitted over the last 3–4 passes |
| Health | disease score per class, lesion area %, virus-suspicion score + transmission route, deficiency score, leaf−air ΔT, pest counts (station level) | RGB + thermal + traps | 1–7 days |
| Micro-climate | air T, RH, VPD, PAR/DLI at 3 canopy heights, CO₂, airflow, **dew-point margin on fruit/stem** | fixed nodes + robot mast | 1 min fixed / per pass mobile |
| Substrate & root zone | slab WC %, EC, temp, drain %, drain EC/pH, drip EC/pH, irrigation events, drain-water lab ions, root-disease sample results | sensors + fertigation telemetry + lab | 1–5 min / lab weekly |
| Treatments | sprays (product, reg. no., dose, operator, PHI, REI), pruning/de-leafing, pollination (hive status), quarantine flags, sample IDs, lab results | human work orders and lab in Phases 1–2; robot task logs added in Phase 3 | on event |
| Yield | fruit picked (count, mass, grade), loss reason, disorder class (BER, cracking, gold speck); the robot-vs-manual split appears only from Phase 3 | packhouse link (Phases 1–2), plus the harvest tool's own log from Phase 3 | per pick |

**Contact is a biosecurity cost, so the default is non-contact — and in Phases 1 and 2 it is the only option, because the robot carries no arm and never touches a plant.** Stem diameter is measured by stereo + laser-line profilometry at 40–120 mm standoff, target repeatability ±0.15 mm (engineering estimate, to be verified against manual calipers during commissioning). Leaf chlorophyll is likewise an **imaging-derived index** in Phases 1–2 — multispectral reflectance calibrated against your agronomist's handheld meter on a scheduled sample of plants, reported as an index with its calibration date and residual error, not as an absolute SPAD/µmol figure. The contact caliper and the leaf-clip chlorophyll/temperature/wetness sensor are **Phase 3 tools** that arrive with the arms and the tool changer; from Phase 3 they exist only as calibration instruments, used on a scheduled sample of plants with a sterilisation cycle between stations, and are **globally locked out** in any house with an open virus suspicion. Every twin field marked contact-derived is therefore null in Phases 1–2 and either modelled, imaged or entered from a human measurement, with the source field saying which.

**Thermal acquisition protocol** (otherwise leaf−air ΔT is noise): FLIR Boson 640 / Lepton-class radiometric core, 0.4–0.8 m standoff, nadir-to-45° view of sunlit upper-canopy leaves only, leaf emissivity 0.97–0.98 assumed, on-board shutter NUC plus a painted reference plate of known emissivity carried on the mast and imaged in every frame set. Acquisition is gated to two windows (09:30–11:00 and 14:00–15:30 local) and to PAR within a configured band, because the index is meaningless under fluctuating radiation. We report leaf−air ΔT and a **CWSI-style stress index only where a wet and dry reference are both available**; otherwise ΔT is reported raw with its gating conditions attached. Expected absolute accuracy ±1.0–1.5 K, relative (within a frame set) ±0.3 K.

**Leaf wetness** is not measured by plate sensors — in a tomato house condensation forms preferentially on fruit and stem, and plate sensors are notoriously unrepresentative. Instead we model **dew-point margin on fruit and stem surfaces** from robot-measured surface temperature (same thermal payload) against the local dew point from the nearest climate node, and report hours below a configured margin (default 0.5 K). This is a modelled field, labelled as such in the twin.

**Observation coverage** is a defined field, not a slogan. For station *s* and observation class *c*:

`coverage(s,c) = (viewpoints obtained within staleness window W(c)) / (viewpoints required by the class spec)`, scored 0–1, with a per-class staleness window.

| Observation class | Required viewpoints | Staleness window W, baseline rotation | W when the row is prioritised | Coverage gate for S1 | Gate for S2 |
|---|---|---|---|---|---|
| Canopy health (RGB) | 4 (2 heights × 2 sides) | 96 h | 36 h | ≥ 0.75 | ≥ 0.5 |
| Virus suspicion | 6 incl. 2 standoff oblique | 72 h | 24 h | ≥ 0.85 | ≥ 0.6 |
| Phenotype / growth | 2 | 120 h | 72 h | n/a | ≥ 0.5 |
| Fruit load / ripeness | 3 | 72 h (48 h inside an open harvest window) | 24 h | n/a | ≥ 0.6 |

Below gate, the Brain does **not** raise the severity — it raises an `insufficient_observation` task that re-queues the robot, and that task competes for robot time against everything else by the precedence below.

**One robot, one scheduler.** The design baseline is a **single wheeled robot serving the whole farm** (Section 3); additional robots are optional and only raise cadence. Observation cadence is therefore not a fixed "passes per row per day" handed down from the platform spec — it is the output of one continuous, event-driven, priority-scheduled rotation run on the edge node, in strict precedence:

1. **Event interrupts** — containment imaging on a suspected disease or virus, irrigation-failure follow-up, biosecurity tasks, alarm confirmation. These pre-empt whatever is running; the robot finishes the current *station*, not the current row, logs the pre-emption and leaves a resume point.
2. **Work tasks due in their window** — **in Phases 1 and 2 this tier holds only non-contact work**: targeted re-imaging against a flagged station, extra viewpoints to clear a coverage gate, mast micro-climate transects, trap imaging, and the imaging that a staff member's sampling task needs before and after the sample is taken. **From Phase 3**, when the arms and tool changer arrive, the same tier also holds de-leafing and side-shoot/truss pruning tasks, leaf-punch sampling against a sample ID, micro-spray tasks, pollination passes and rows inside an open harvest window.
3. **Scouting rotation** — the sweep that drives the staleness windows above, walked in risk-weighted order rather than row 1 → row *n*.
4. **Housekeeping** — docking and charging, calibration, reference-plate checks, and, from Phase 3, tool sterilisation cycles.

Cycle time is a function of farm area and we state it as one, rather than quoting a single cadence for every site. Because Phases 1 and 2 are sensing-only, the robot's whole duty period goes to observation, which is why the cadence tightens in those phases and then loosens again in Phase 3 once the same unit also does crop work:

| Farm area | Baseline scouting cycle with one robot | Basis |
|---|---|---|
| ~0.5–1 ha | every plant station drive-by imaged every **1 day** in Phases 1–2; **1–2 days** from Phase 3, when crop work shares the same duty period | sweep fits inside a single 10–12 h duty period, with time left for tasks once tools are fitted |
| **~1.5 ha (design case)** | **~1.5–2 days** in Phases 1–2 (scouting only); **every 2–4 days** from Phase 3, when the robot also carries crop work | ~9 km of in-row path travel per full sweep at 0.2–0.4 m/s imaging speed, 0.8–1.0 m/s on transit paths, plus row-head turning time, stabiliser-and-mast cycles for upper-canopy work, and charging |
| > 2 ha | no full per-plant daily cycle in any phase; **4–7 day baseline sweep of every row** plus stratified, risk-weighted intensification — nearer the lower end while sensing-only, nearer the upper end from Phase 3 | the sweep no longer fits the duty cycle, so sampling becomes explicit rather than implicit |

**Risk weighting is explicit and recorded.** Rows get a short-cycle priority when they carry a history of virus or root disease, a young crop, a position on a house boundary or next to vents and doors, an open event, or a crew touch since the last verified sterilisation. Everything else is sampled per block, with the sample size and the sampled station IDs written into that block's coverage record so a conclusion drawn from a sample is never displayed as a conclusion drawn from a census. Where the rotation cannot meet a class's staleness window, **the window widens and the UI says so** — we do not meet a window by lowering a gate.

**What a second or third robot buys.** Nothing in the Brain changes: no rule, model, gate or action type is a function of robot count, and one robot is never a precondition-by-omission for any decision path. What they buy is cadence and resilience — roughly proportional reduction in sweep time, scouting and crop work proceeding in parallel instead of in sequence, shorter staleness windows (and therefore more rows passing the S1 coverage gate), and cover for the single-robot outage case in 7.5. The scheduler assigns missions per robot with zone exclusion so two robots never share a path segment or a quarantine zone, and returns diminishing throughput once path contention and contention for the single dock dominate.

Storage: observations in TimescaleDB/ClickHouse, imagery in object storage with a frame→station index, twin state in Postgres bi-temporally (valid-time and ingest-time, so we can replay "what did the Brain know at 06:00 on 14 March"). **Volume estimate:** 37,500 stations × ~60 fields × ~3 updates/week ≈ **3.5 × 10⁸ field observations/year**. At 50–100 bytes/row with timestamp, source and confidence, that is **18–35 GB/year** of structured data before indexes; in a columnar per-field layout with delta/dictionary compression we expect **2–5 GB/year** and budget 50 GB/year of structured storage per house with indexes and replication. Imagery still dominates by two orders of magnitude (Section 8); the structured volume stays small relative to imagery, which is the only reason it matters for sizing.

**Honest limitation:** per-plant resolution is bounded by revisit rate, and with one robot the revisit rate is bounded by farm area. At the 1.5 ha design case health scores are typically **48–96 h stale** on the baseline rotation (24–36 h on prioritised rows), and occluded interior fruit and lower leaves are systematically under-observed. A fast-moving wet-requiring disease can progress materially between two passes of the same row — which is why the fixed-node climate and dew-point-margin channel (1 min cadence, no robot time required) carries the early-warning load for those classes and the vision channel confirms, localises and scores them, rather than the other way round. Interior canopy coverage will not reach parity with exterior coverage; we report it separately rather than averaging it away.

**Crop-cycle turnover.** At crop change the twin does not simply continue. Procedure: close the `cycle_id` and freeze its history read-only; retire station IDs logically but keep the physical tag mapped to a new station record (so "this gutter position" history survives while "this plant" history does not); record variety/rootstock change and re-scope every rule, threshold and model whose scope includes variety or stage; record substrate decision (reuse / replace) and slab age, which is an input to the root-disease risk model; record the hygiene break — house clean-out, surface disinfection, drain-line disinfection — and the Brain refuses to clear a prior tobamovirus quarantine without a logged hygiene break and a negative test on a defined sample. Cross-cycle continuity is preserved at bay and position level (yield per m², disorder incidence, root-disease history), not at plant level.

### 7.3 Knowledge layer: how your agronomists' knowledge gets in

Four representations. None of them is "just ask the LLM".

**(a) Structured rules, thresholds and SOPs.** Authored in a web UI as typed objects, versioned in Git behind the scenes, reviewable as a diff. A rule is `scope → condition → severity → action_type → evidence requirement`; the approval requirement comes from the action registry (7.4), never from the rule. Every threshold carries units, crop/variety/stage scope, a named owner and an effective date. Examples, with crop scope made explicit:

| Domain | Scope | Starting values (yours to set) |
|---|---|---|
| VPD band | tomato, production stage | 0.7–1.1 kPa day; night target *only on houses with heating and screens* — on naturally ventilated houses the night branch is advisory, see 7.4 |
| De-leafing | **high-wire tomato** | retain all leaves above the harvest truss; remove below to leave **no fewer than 14–17 functional leaves** on the stem; the "harvest truss +1" shorthand applies only once leaf number exceeds that floor. Metric name: **leaf area per fruit / fruit load**, not "leaf-to-truss ratio" |
| De-leafing | **capsicum** | no systematic de-leafing; selective removal of shaded/senescent leaves and fruit-load balancing by node; two/three-stem (Dutch) or bush training recorded per block |
| De-leafing | **cucumber** | per training system (umbrella / high-wire); leaf removal follows the harvest front, lateral pruning to node rules — entirely separate rule set, not a tomato parameter |
| Substrate | all | slab EC by stage and radiation sum; drain 20–35 % by DLI; WC floor by slab type |
| IPM | per crop/pest | trap thresholds (whitefly/yellow, thrips/blue), predator:prey ratios, release rates |

The crop-work rules above are authored and signed in **Phase 1** and run from then on as **work-order logic for your crew** — the robot measures leaf number, leaf area per fruit and harvest-truss position and tells the crew which rows are out of rule, while a human holds the knife. The same rule objects become the **execution parameters for the robot's own de-leafing and pruning in Phase 3**, unchanged: that is why they are written as numeric, scoped, versioned objects now rather than as guidance text.

**(b) Mechanistic crop models as priors.** TOMGRO/Vanthoor-class models give radiation-, temperature- and CO₂-driven expectations for dry-matter partitioning, truss appearance rate and water/energy balance. We use them as (i) a **sanity envelope** that can veto ML output, (ii) a what-if simulator, (iii) a feature source. Calibration needs 1–2 crop cycles of your data, per variety.

**(c) ML predictors.** Trained per farm with a global warm start.

- **Yield forecast**, 1–6 weeks ahead. Metric: **WAPE** (MAPE is unstable on low-volume and early-crop weeks), reported against two baselines — your growers' own forecast and a naive seasonal/last-4-week model. Target: **house-level WAPE beating the grower baseline by ≥ 20 % relative at 1 week and ≥ 10 % at 4 weeks** after one full cycle. Per-bay and per-grade forecasting is a **later milestone**, not a pilot deliverable; we will publish per-bay error but not contract to it. The contractual gate sits in Section 10 (7.12 states the Brain-specific version and the consequence if missed).
- **Disease risk**, split by water requirement because lumping them is wrong:
  - *Wet-requiring* (Botrytis, cucumber downy mildew, gummy stem blight): driven by hours of negative dew-point margin on fruit/stem, RH > 85 % duration, wound events after de-leafing/harvest (stem-wound age is an explicit feature, taken from crew work-order timestamps in Phases 1–2 and from the robot's own task log from Phase 3), and slab/air temperature differential.
  - *Non-wet* (tomato powdery mildew — *Oidium neolycopersici*, *Leveillula taurica*; capsicum powdery mildew): progresses at moderate humidity with no free water; risk is formulated on temperature-in-band hours, RH in a mid band, DLI and canopy density, explicitly **without** a wetness term.
  - *Incursion-driven* (cucumber downy mildew, thrips/whitefly influx): in-house climate sets *progression*, not *onset*. Onset depends on external inoculum and vector arrival, which we do not model. We expose an **external pressure input** — regional advisories, your other sites, neighbouring-farm reports, trap catch at the house entrance — as a manual or feed-driven term, and where no such input exists the model output is labelled "progression risk, onset unmodelled".
  - *Root zone* (Pythium, Fusarium, Phytophthora): substrate EC/WC sensing **cannot see root disease**. The pathway is modelled from slab temperature, WC extremes, drain %, slab age/reuse, drain-water EC/pH drift, drain-water lab results and plant-level wilt/ΔT signatures; plus drain-water disinfection status (UV dose or H₂O₂/peracetic dosing, logged) on recirculating systems. Any root-disease conclusion above S3 requires a lab result on a drain or root sample.
- **Abiotic and physiological disorders** as first-class classes: blossom-end rot (capsicum and tomato), fruit cracking, gold speck, silvering (capsicum), bitterness/curvature in cucumber, tip burn. These are scored from the packhouse grade stream plus robot fruit imaging and correlated to Ca/K balance, EC strategy, drain %, 24 h temperature and DLI swings — they are frequently the largest recoverable loss on a well-run house and are not a disease problem.
- **Growth stall / stress**: change-point detection on per-plant height and stem-diameter series with a canopy ΔT channel.
- **Spatial anomaly detection**: Gaussian-process / spatial-autocorrelation models to separate "this plant is sick" from "this corner is too dry".

**Nutrient decision content.** An EC/pH target is not a fertigation recommendation. The recommendation layer carries: target ion recipe (NO₃, NH₄, P, K, Ca, Mg, S, Fe, Mn, Zn, B, Cu, Mo) per stage and radiation band; measured **drip vs drain ion analysis** on a defined cadence (lab every 1–2 weeks in pilot, plus on-event when drain EC drifts); accumulation/depletion reasoning from drip-to-drain ratios per ion; antagonism and balance rules (K:Ca:Mg ratio bands, Ca uptake as transpiration-driven rather than concentration-driven, NH₄ share capped by root-zone temperature and pH control need, Fe chelate form vs pH, B toxicity ceiling); and the resulting A/B tank or injector channel change expressed as a bounded delta. Lab PDFs/CSVs are ingested with structured extraction and **human confirmation of every numeric field** before they enter the twin.

**(d) LLM agronomy copilot with RAG — treated as an untrusted-input system.** Retrieval over your SOPs, label/registration documents, past decision logs with outcomes, lab results, and read-only twin tools (`get_plant_state`, `query_timeseries`, `search_sops`, `list_open_events`). Used for: explaining a recommendation in plain language, drafting work instructions, "ask the farm" questions (7.15), and onboarding a new agronomist.

Hardening, because document ingestion is a live injection path into the system's own thresholds:

- All retrieved content is **data, never instruction**: imperative content in retrieved text is stripped/neutralised before it reaches the model context, and the model is run with a system contract that retrieved text cannot change tool use or policy.
- The copilot **cannot author a rule field**. It may only produce a *draft diff proposal*, rendered in the authoring UI as a field-level diff showing old value, new value, the retrieved snippet with its document and page, and the numeric provenance chain. A field with no provenance cannot be filled from retrieval.
- Draft-rule authoring is a **separate permission** from copilot chat, granted to named agronomists only, and every accepted draft carries the LLM's involvement as a flag in the decision log.
- **Translation of numbers is never free-form LLM output.** Operator instructions in Hindi/Marathi/Kannada containing a dose, concentration, volume, interval or PHI are rendered from **pre-approved human-translated templates with numeric slots**, with units fixed in the template. Free LLM translation is allowed only for narrative explanation with no actionable number in it.
- Every factual claim cites a retrieved document or a twin query; unsupported answers return "not in the knowledge base". We measure and report **abstention rate** and **unsupported-claim rate** against a monthly adversarial question set (7.12).

**(e) The feedback loop — "trained by your agronomists" in practice, with an honest hours estimate.** The commitment is more than the *labelling* effort alone. Realistic estimate:

| Activity | Phase / cadence | Agronomist hours (estimate) |
|---|---|---|
| Initial knowledge capture: structured interviews, rule authoring, threshold sign-off across 3 crops | **Phase 1**, months 0–4 | **60–100 h total**, in 2–3 h sessions |
| Image/organ labelling on robot-selected uncertain crops (active learning) | heaviest in **Phase 1**, continuing thereafter | 45–90 min/week |
| Recommendation triage (approve/reject/modify with reason code) | **Phase 1** advise mode, **Phase 2** approve-to-act, continuous | 20–40 min/day — see the human-factors budget in 7.11 |
| Outcome annotation | continuous | 20 min/week |
| Lab result entry against sample IDs — **the sample itself is taken by a staff member on a robot flag in Phases 1–2, by the leaf-punch sampler from Phase 3** | on event | 5 min per sample |
| Monthly model & threshold review | monthly | 2 h |
| Quarterly full threshold review | quarterly | 4 h |
| Reviewing flagged plants only, instead of walking the crop, as the Phase 2 accuracy gates are met | **Phase 2** onward | the load above does not grow with area, which is what makes the Phase 2 target of **one agronomist overseeing 100+ acres (≈40 ha)** arithmetically possible: the AI checks every plant and the agronomist reviews only what is flagged. Stated honestly, that area needs more robots or longer visit cycles than the 1.5 ha design case, and the figure is a target to be measured in the pilot and scale-up, not a commissioning promise |

**Personnel dependency.** A knowledge base authored by one person is a single point of failure for both you and us. Mitigations, written into the delivery plan: (i) every rule has a **named owner and a named second reviewer**, and no threshold reaches production on one signature; (ii) tacit knowledge captured in interviews is validated by a second expert — your second agronomist, or an independent consultant we jointly appoint — before it is promoted; (iii) the rule repository is yours, human-readable, exportable and documented, so a successor inherits an explicit rule set rather than a departed colleague's intuition; (iv) if your head agronomist leaves, the rule set keeps running unchanged and we flag every rule whose owner is no longer active for re-ownership within 30 days.

**Ownership.** Yours: raw data, labels, rule repository, farm-specific model weights, **plus the things that make weights usable** — the feature specification, preprocessing and inference code for farm-specific models, training configuration, label store, and the twin schema — exported on demand as Parquet + ONNX/TorchScript + Git repository + documented feature spec. Ours: pre-trained base models and platform code, licensed to you. **Source escrow** of the platform and training pipeline with a third-party agent, released on termination-for-our-breach, insolvency or discontinuation of the product, is offered as standard; commercial terms in Section 11. Use of anonymised data for base-model improvement is opt-in and off by default.

### 7.4 Action registry, arbitration and the compliance gate

#### 7.4.1 One place where autonomy is defined

Autonomy is a property of the **action type**, defined once in the action registry. Rules and events reference an action type; they never restate an approval flag. This table is the single source of truth.

The registry also carries the **phase** in which each action type exists at all, and the three phases differ in exactly that way:

- **Phase 1** — the event engine runs in **advise mode**. Every consequential action type is a recommendation an agronomist approves or rejects; the only things the system does by itself are observation scheduling, reporting, data quarantine and containment geofencing. No action type touches a plant, because the robot has no arm.
- **Phase 2** — the same registry, with the consequential advisory types promoted to **approve-to-act**: climate and fertigation advice, forecasts and work-order plans are generated as committed proposals with a one-tap decision and a recorded outcome, and the autonomy ratchet below governs any promotion. Still nothing that touches a plant.
- **Phase 3** — the arms, the tool changer and the attachments arrive, and the contact action types below are **added** to the registry, each one enabled individually only after it passes its own safety and plant-damage gate.

| Action type | Default level | Notes |
|---|---|---|
| Report, dashboard, analytics artefact | L3 | no side effects |
| Robot scan/photograph route, re-scan, trap imaging, charging/docking | L3 | scheduling only. The Brain orders missions; it does not author motion. Path choice, turning behaviour (pivot turns only in designated hard turning zones), speed by surface and the mast-lowered-while-driving interlock belong to the platform and the safety controller (Sections 3 and 9), and a schedule that cannot be driven under those rules is rejected by the robot and returned as a task, not silently re-planned |
| **Harvest plan generation** (advisory artefact: pick order, forecast, crate requirement) | **L3** | an artefact, not an action on the crop |
| **Harvest execution by robot** (powered cutting in a row) | **L2**, within approved rows and the open harvest window — **Phase 3 only; the action type does not exist in the registry before the arms are fitted** | preconditions below; defers to Section 9 for the safety case |
| **De-leafing and side-shoot/truss pruning execution by robot** | **L2**, within approved rows — **Phase 3 only**, and only after the task has passed its own safety/plant-damage gate | as above |
| **Micro-spray, pollination pass, leaf-punch sampling, contact leaf-clip or calliper measurement by robot** | **L2 or L1 per tool** — **Phase 3 only**, each live only after its own gate, and a spray order still clears the compliance gate (7.4.3) | the whole contact tool set arrives together with the tool changer |
| **Sample-for-test task assigned to a staff member** (robot flags and maps the plant, a human bags and labels the sample) | **L2** — this is the Phase 1–2 sampling path and remains available in Phase 3 | the task, the sample ID and the station mapping are the robot's; the hands are not |
| Data-stream quarantine, sensor fallback, calibration task | L2 | reversible, no crop effect |
| Quarantine geofence, robot re-routing, crew work-stop in zone, forced sterilisation of robot tools | **L2 — fires immediately on first suspicion** | containment is cheap; delay is not. In Phases 1–2 the containment set is geofence, route re-ordering, wheel-bath discipline and human work restriction, because the robot has no tool to lock out; the tool-lockout and tool-sterilisation members of the set become live in Phase 3 |
| Climate setpoint nudge **within deadband**, on houses with a validated write path | L2 after validation period, L1 before | veto window below |
| Climate setpoint change **outside deadband**; recipe/ion change; irrigation schedule change | L1 | |
| Emergency irrigation cycle at night | **L2 pre-authorised, bounded** (7.11) | one cycle, volume-capped, auto-logged |
| IPM / chemical / biological application order | L1 + **two-person rule** | must clear the compliance gate (7.4.3) |
| Plant removal (roguing), buffer removal | L1 + two-person rule, **and** a confirmatory species-level test (7.6) | never on a lateral-flow result alone |
| Notification to a plant-health authority | **L1, human-only execution, mandatory** | Brain prepares the dossier; a human sends it |

**L2 veto window**, numerically: 15 min for climate nudges, 30 min for robot cutting-task batches, 10 min for emergency irrigation (the action starts immediately and the window governs cancellation, not initiation), 0 min for containment actions — containment is never held pending a veto, it is reversed by a human if wrong. "Acts without notification" at L3 means **task-level reporting only**: it never applies to a safety event, a fault, a containment action or anything that reaches the compliance gate.

**Preconditions for any L2 powered-cutting autonomy** (a **Phase 3** question only — there is no powered cutting on the Phase 1–2 robot; full safety case in Section 9, stated here so the table is not read as a blanket grant): zone occupancy interlock with the bay-level presence detection system; on-robot human-presence detection with cutting actuation electrically inhibited, not software-inhibited, when a person is detected in the bay; speed and force limits per Section 9; access-controlled or signed row entry during unattended windows; and an audit entry per cutting batch. If a house cannot provide zone occupancy signalling, powered cutting stays attended and the autonomy level for those actions is capped at L1 for that house.

**Autonomy ratchet — promotion on outcomes, not on approval rate.** Approval rate measures rubber-stamping. An action type is promoted only on all of: (i) ≥ 4 weeks in **shadow mode** with agreement between the Brain's proposal and the human's eventual decision recorded; (ii) **outcome quality** measured on the action's own metric (e.g. for a climate nudge, did the controlled variable reach the predicted band without a disorder/quality regression); (iii) a minimum sample sized to the action's cost — high-frequency low-cost actions ≥ 200 instances, medium ≥ 100, rare high-cost actions are **not eligible for promotion at all** and stay at L1 permanently (chemical application, plant removal, out-of-deadband setpoints); (iv) monthly review sign-off. **Demotion is automatic** — any action type drops one level immediately on a defined regression (two consecutive weeks below its outcome threshold, one S1 incident attributable to it, or a precision breach per 7.12) and can only be re-promoted through the full procedure.

#### 7.4.2 Arbitration: what happens when the layers disagree

The rules, the crop-model envelope, the ML predictors and the copilot *will* disagree. Precedence is fixed, deterministic and logged:

1. **Hard safety and physical bounds** (Section 9, plus actuator min/max) — absolute. Nothing overrides them; a proposal that violates one is discarded and logged as a bounds violation.
2. **Compliance gate** (7.4.3) — a blocking check, not a warning.
3. **Hard rules** authored and signed by your agronomists — override model output. A model proposal contradicting a hard rule is suppressed and raised as a **rule-conflict review item** (because either the model or the rule is wrong, and someone should find out which).
4. **Crop-model sanity envelope** — vetoes ML output falling outside the physically plausible band. When the envelope vetoes, the system does **not** silently fall back: it emits the ML value, the envelope bound and a `model_out_of_envelope` review item, and acts on the envelope-clipped value only if the action type is L2/L3 and clipping is defined for it; otherwise it abstains.
5. **ML predictors** — propose within rules and envelope.
6. **Copilot** — never an input to an action, only to text.

Conflict handling: two proposals touching the same actuator, plant or work order within the same decision cycle **merge into a single event carrying both rationales** and are routed to a human for arbitration, never auto-resolved by score. Deterministic tie-break when arbitration is unavailable and an action is time-critical: the **more conservative** proposal wins, where conservatism is ordered as *do nothing > reversible containment > bounded reversible change > irreversible action*; ties beyond that resolve by lower rule ID for reproducibility. **Abstain path:** when coverage is below gate, a required input is stale, the envelope vetoes with no clipping rule, or arbitration conflicts remain unresolved past the SLA, the Brain abstains — it emits an `abstained` event with the reason, raises the observation or data task that would resolve it, and takes no action. Abstentions are a tracked metric; a rising abstention rate is a system health signal, not a hidden failure.

#### 7.4.3 Compliance gate on every chemical and biological order

No chemical or biological application order is *proposed* — not just not executed — until it passes, in order:

| Check | Source of truth | Failure behaviour |
|---|---|---|
| Product registered with **CIB&RC** for this crop **and** this target pest/pathogen | registration database maintained with your compliance owner, versioned | **hard block**, no proposal generated |
| Dose within the label range for the crop and application method | label record | hard block |
| **PHI** compatible with the harvest plan for the affected block | twin harvest plan | hard block; the Brain may propose an alternative product or a harvest-plan shift instead |
| **MRL** for the destination market(s) of that block (EU/UK/Gulf/domestic differ) | market profile per block/buyer | hard block on exceedance risk; warn with margin calculation when within 50 % of MRL |
| **REI** gating of human work orders **and** robot entry into the block | treatment log | block scheduling; robot entry is gated on the same REI as humans unless your SOP and the label support a shorter machine-only interval, logged as an explicit decision |
| Resistance management: FRAC/IRAC group rotation, max applications per group per season | rotation plan | hard block on rotation violation; propose an alternative group |
| **Pollinator safety**: active bumblebee hives in the compartment, product bee-toxicity class, hive isolation/removal requirement and duration | hive register in the twin | hard block until a hive action is scheduled and acknowledged |

A hard block is never overridable from the app. Overriding it requires a logged, named, out-of-band decision by your compliance owner, and the Brain records it as a compliance exception.

**Pollinator interaction more generally** (standard bumblebee hives in high-wire tomato): the twin holds a hive register — location, placement date, expected activity window, flight-hole status. Guardrails: no robot route passes within a configured standoff (default 1.0 m) of a hive at speeds above a walk pace; hive-area work is scheduled outside peak flight hours where practical; the Brain raises an event when climate moves outside the bee activity band (sustained house temperature above ~30–32 °C or VPD above the band specified for your hives) because poor set follows, and when robot-measured flower bruising/set % diverges from the hive-strength expectation; and hive isolation events generated by the compliance gate carry their own re-opening task so nobody forgets to re-open the flight hole.

#### 7.4.4 Actuator capability matrix — what your house can actually control

Most of the published greenhouse control literature assumes Dutch-grade glass. Several Indian commercial polyhouses are naturally ventilated with foggers and shade nets only. We commission this matrix per house before a single climate rule goes live, and the climate branch's autonomy is a function of it.

| Capability | Present? | If absent, the consequence |
|---|---|---|
| Roof/side vent actuation with position feedback | per house | without it, no vent strategy; ventilation is manual/fixed |
| Movable screens (energy/shade) | often absent | night VPD targets of 0.35–0.55 kPa are **unachievable**; night branch becomes advisory only |
| Pipe/air heating | usually absent | no night temperature control, no fruit-surface condensation control by heating; Botrytis strategy relies on venting and crop work |
| CO₂ dosing | usually absent | CO₂ setpoint actions are void; CO₂ is a monitored input only |
| Fogging / pad-and-fan | commonly present | a usable lever, with its own wetness risk |
| Irrigation/fertigation scheduling write path | commonly present (NetBeat, local controllers) | the most valuable write path we are likely to get |
| External setpoint **write** API on the climate controller | **often not supported at all** | Brain stays at **L0/L1** for climate; operator keys the change in; we log whether it was applied |

Stated plainly: **climate write access may remain unavailable for the entire pilot.** We do not treat that as a failure case. On such a house the Brain's real levers are irrigation and fertigation scheduling, fogging and shade where controllable, crop-work *timing* (de-leafing, fruit load, pruning) — issued as work orders to your crew in Phases 1–2 and executable by the robot itself from Phase 3 — harvest sequencing, IPM timing, and advisory climate guidance with measured hours-out-of-band reporting — and the pilot KPIs in Section 10 are set accordingly. We will not reverse-engineer or spoof a controller's write interface.

### 7.5 Event taxonomy

Every conclusion becomes a typed **event**: `{id, type, severity S1–S4, scope, transmission_route (where applicable), evidence refs, coverage, confidence, proposed action_types, approval state (from the registry), SLA, assignee}`. Events are persisted, deduplicated (same station + type within a window merges), clustered (see 7.12 on alert volume) and escalated on SLA breach.

Severity is **agronomic and operational only**: S1 = crop-threatening, act now; S2 = act today; S3 = act this week; S4 = routine. **Safety is not on this scale** — safety functions are hard-wired and on-robot per Section 9, run in real time, and are reported into the Brain as records after the fact, never arbitrated by it.

Read the action column with the phase in mind: the event taxonomy itself does not change between phases, but **who executes does**. In Phases 1 and 2 every action below is either an observation task for the robot, a containment or data action in software, or a work order for a human; the robot-executed contact actions (tool lockout, tool sterilisation, leaf-punch sampling, micro-spraying, cutting, picking) become available in Phase 3. An event that cannot be actioned by the robot in the current phase is still raised in full, with the human work order attached.

| Event | Detection source | Sev | Proposed action types (level from 7.4.1) | Notify | SLA |
|---|---|---|---|---|---|
| Disease hotspot, wet-requiring (≥3 plants, one cluster) | RGB lesion model + spatial clustering + dew-point-margin hours | S2 | re-scan (L3); hotspot map (L3); IPM order draft (L1+2P, via compliance gate); crop-work/venting mitigation (L1 or advisory per 7.4.4) | Crop manager, IPM scout | scan 2 h, decision 12 h |
| Disease hotspot, non-wet (powdery mildew) | RGB + mid-band RH/temperature exposure model | S2 | as above, with mitigation set excluding wetness measures | Crop manager, IPM scout | scan 2 h, decision 12 h |
| Cucumber downy mildew / gummy stem blight onset suspicion | RGB + external pressure input | S2 | re-scan (L3); IPM order draft (L1+2P); note "onset unmodelled" | Crop manager | 12 h |
| Capsicum bacterial spot suspicion | RGB lesion model + leaf-wetness proxy + work history | S2 | re-scan; restrict wet crop work in block (L1); copper/registered-product order draft (L1+2P) | Crop manager | 12 h |
| **Suspected virus — mechanical route** (ToBRFV, ToMV, PepMV, CGMMV) | RGB + multispectral + **along-row spatial pattern + crop-work timeline + contact history**; **no vector term** | S1 | immediate containment set (L2): along-row buffer quarantine, re-route last, crew work-stop in zone, wheel-bath on exit, and — from Phase 3 — harvest/pruning/calliper tool lockout and forced tool sterilisation; non-contact confirmatory imaging (L3); sample-for-test task (L2), bagged by a staff member on the robot's flag in Phases 1–2 and by the leaf-punch sampler from Phase 3 | Head agronomist (call + push), farm manager, compliance owner | containment immediate, lab sample 24 h |
| **Suspected virus — persistent whitefly route** (TYLCV) | RGB (leaf curl, interveinal yellowing) + **whitefly adult/nymph counts and trap trend** + spatial pattern | S1 | containment set (L2) **at compartment scale**; vector-control order draft (L1+2P); sample-for-test | as above | containment immediate, sample 24 h |
| **Suspected virus — aphid route** (CMV, PVY-group) | RGB + **aphid counts**, alate flight indicators | S1 | compartment-scale vector control draft (L1+2P); containment set (L2); sample | as above | immediate / 24 h |
| **Suspected virus — thrips route** (TSWV in capsicum) | RGB (ringspot, necrosis) + **thrips counts on blue traps**, weed-host check task | S1 | containment set (L2); thrips-control draft (L1+2P); sample; weed-host inspection work order | as above | immediate / 24 h |
| **Confirmed regulated pathogen** (e.g. ToBRFV, pospiviroids — per your jurisdiction's list) | **species-level RT-PCR/LAMP confirmation only** | S1 | **human-only handling**; notification dossier prepared for the designated plant-health authority (L1, human sends); evidence preservation hold; movement restriction on material and equipment; compliance owner engaged | Head agronomist, farm manager, **compliance owner**, management | notification per statutory deadline; containment already in force |
| Root-zone disease suspicion (Pythium/Fusarium/Phytophthora) | wilt/ΔT signature + slab temperature/WC/drain pattern + slab age | S2 | drain/root sample task (L2); irrigation strategy change proposal (L1); drain-disinfection check (L1) | Crop manager | sample 24 h |
| Physiological disorder trend (BER, cracking, gold speck, silvering) | packhouse grade stream + robot fruit imaging | S3 | correlate to Ca/K, EC, drain %, DLI/temperature swings; propose fertigation/climate investigation (L1) | Crop manager | this week |
| VPD / temperature out of band > 30 min | fixed nodes + robot mast | S3 | bounded setpoint proposal **if the house has the actuator** (L1→L2 after validation); otherwise advisory record with hours-out-of-band | Climate operator | 15 min |
| EC / pH / ion drift beyond deadband | fertigation telemetry + drain sensors + lab | S2 | bounded recipe correction (L1), ±0.3 mS/cm, ±0.3 pH, ion deltas per 7.3 | Fertigation operator | 30 min |
| Irrigation failure (no drain, slab WC falling) | substrate WC/EC + flow counters | S1 | alarm (L3); **pre-authorised bounded emergency cycle at night (L2, 7.11)**; log affected rows for stress follow-up | Farm manager, maintenance, on-call | 10 min |
| Pest count over threshold | trap imaging + robot scouting | S2 | scouting task (L2); biocontrol release draft (L1+2P via compliance gate) | IPM scout | 24 h |
| Fruit ready / harvest window | ripeness + yield model | S4 | **harvest plan artefact (L3)** — the deliverable in Phases 1–2, where the plan drives the human pick crew; robot pick queue execution (L2, within approved rows) **from Phase 3** | Harvest lead | next shift |
| Growth stall / stress | height & stem-diameter change-point + ΔT | S3 | correlate micro-climate/substrate; investigation task (L2) | Crop manager | 48 h |
| Pollinator event (hive isolation due, activity band breach, poor set) | hive register + climate + set % | S3 | hive action work order (L1); re-open reminder (L3) | Crop manager | 24 h |
| Sensor fault / drift | cross-sensor consistency, flatline, range | S3 | quarantine data stream, fall back to neighbour/robot sensor, calibration task (L2) | Maintenance | 24 h |
| Robot fault or coverage gap | robot health (Section 9) | S3 (operational); **S2 when the fault immobilises the only robot on site** | dock or recover the unit, reschedule missed passes, mark the coverage gap in the twin, and enter **degraded-observation mode**: staleness windows widen, affected classes are reported out of gate rather than silently stale, fixed-node climate/substrate sensing and the packhouse grade stream carry what they can, and manual scouting work orders are issued for the risk-weighted priority rows until the robot is back | Ops engineer (us + you), farm manager on the S2 case | next business day; same shift when it is the only robot; safety faults are handled on-robot in real time and are *not* on this SLA |
| Biosecurity breach (a tool used in a quarantine zone without sterilisation, or a crew entry against an open work-stop) | crew entry and zone logs in Phases 1–2; tool-changer plus zone logs **from Phase 3** | S1 | Phases 1–2: raise the crew-hygiene breach, flag every station the crew path touched since the last verified cycle (L3), re-survey task; **from Phase 3** additionally lock the tool out (L2) and force sterilisation (L2) | Head agronomist | immediate |
| Insufficient observation / abstention | coverage gate, staleness, arbitration deadlock | S3 | re-queue robot pass; flag that no conclusion was drawn | Crop manager | 24 h |

### 7.6 The virus and biosecurity branch, in detail

This is where being wrong is most expensive, so it is specified explicitly.

**Transmission route is a mandatory field on every virus event**, because the correct response differs completely:

| Route | Pathogens (examples) | Dominant spread mechanism | Response geometry | Vector counts relevant? |
|---|---|---|---|---|
| **Mechanical / contact** | ToBRFV, ToMV, PepMV (tomato); CGMMV (cucumber) | hands, clothing, tools, plant-to-plant contact, substrate/solution | **along-row contact buffer** + full tool/hygiene regime; route order change | **No** — a vector term would make the system blind to the fastest-spreading pathogen in a high-wire house |
| **Persistent, whitefly** | TYLCV | *Bemisia tabaci* adults, house-wide dispersal | **compartment/house-level** vector control + roguing; a 5 m geofence is epidemiologically meaningless | Yes |
| **Non-persistent, aphid** | CMV, PVY-group | aphid probing, very short acquisition | compartment-level; roguing + alate monitoring; insecticide alone is unreliable for non-persistent spread | Yes |
| **Thrips** | TSWV (capsicum) | *Frankliniella/Thrips* larvae→adults, weed hosts | compartment-level + weed-host elimination inside and around the house | Yes |

**Quarantine geometry, stated consistently.** At ~2.5 plants/m² with paired rows on ~1.6 m pitch, a row carries roughly **3–4 plants per metre of row**. Therefore:

| Route | Default zone | Plant count | Note |
|---|---|---|---|
| Mechanical | the affected row ± **5 m of row** either side of the suspect plant, plus the directly facing plants across the gutter | **≈ 30–45 plants** | the zone is measured along the row, not as a radius: a "5 m radius" would be ~78 m² and ~190 plants, while a zone of ~10 plants is only ~1.5 m of row and too small for a tobamovirus |
| Mechanical, high suspicion or multiple foci | whole row, then the work-crew's full touch path since the last verified sterilisation | 100s | derived from the crop-work timeline, not from geometry |
| Whitefly/aphid/thrips | **whole compartment** vector-control zone + a roguing decision on confirmed plants | compartment | plus trap intensification at compartment boundaries |

All defaults are yours to set; the Brain enforces whatever you set and records who set it.

**Order of operations: containment precedes investigation.** On *first* suspicion above the coverage gate, and before any revisit:

1. Quarantine geofence set per route; robot route re-ordered so the zone is visited last in the day.
2. **Tool lockout.** In Phases 1 and 2 there is nothing on the robot to lock out — it carries no arm and no contact tool, so the robot is inherently compliant with a non-contact-only zone and the lockout applies to the crew's hand tools under the human work order. **From Phase 3**, harvest, side-shoot/truss pruning, de-leafing, the leaf-punch sampler, the leaf-clip sensor and the contact calliper are disabled inside the zone by the action registry; only non-contact sensing is permitted.
3. Human work order: no crop work in the zone pending decision; crew reassignment.
4. Sampling task created with a bagged, labelled sample ID. In Phases 1–2 the robot flags the plant, maps it to a station ID and prints the sample label; **a staff member takes the leaf sample** following that flag. **From Phase 3** the leaf-punch sampler can take it, with a sterilisation cycle on exit.
5. Only then: **non-contact confirmatory imaging** — standoff optics (≥ 0.3 m), oblique and low-angle views, controlled illumination, and leaf-underside views obtained by a **mast-mounted air-jet leaf positioner**, which is the Phase 1–2 method and moves no tool into the canopy at all. The **compliant non-penetrating paddle that contacts only the petiole area and is sterilised on exit** is a Phase 3 addition for the cases the air jet cannot open up. In every phase: never a grasp of suspect leaf lamina, and never the same tool into the next station without a completed cycle.

**Sterilisation specification** (the robot must not become the vector). The tool half of this specification is a **Phase 3** requirement, developed and validated off-crop during Phase 2 as an explicit gate before any contact task goes live; the wheel and chassis half applies from day one of Phase 1, because a wheeled base carries debris whether or not it carries an arm. On exit from any suspect station, and on exit from the quarantine zone, the tool and any contacting surface runs a cycle of mechanical debris removal followed by chemical disinfection. Chemistry options, to be fixed with your biosecurity SOP and your tool material compatibility: 1 % Virkon S (potassium peroxymonosulphate) at **10 min contact time**, or 0.5–1.0 % sodium hypochlorite at 1–2 min with a rinse (corrosive to stainless over time), or a quaternary-ammonium/peracetic product per label. Tobamoviruses are notably robust — alcohol wipes alone are not adequate. **Throughput cost, stated honestly:** a 10 min dwell cycle per station makes per-station contact work inside a quarantine zone impractical, which is precisely why the default inside a zone is non-contact only. For the robot's own transit hygiene we use a dual-tool strategy (a dedicated "dirty" tool set that stays in the zone and is cycled at the dock) plus **tyre disinfection at a zone-boundary wheel bath/mat on exit**. The tyres matter: a wheeled base runs over soil, sand, cocopeat spill and ground-cover film and can physically carry infected debris out of a zone, so the boundary mat is a mandatory, logged step, the zone is visited last in the day, and the wheel-bath pass is recorded as part of the zone-exit event rather than assumed. Because one robot serves the whole farm (7.2), the cost of that regime lands on the farm's entire mobile capacity for the day rather than on one unit among several: expect a **20–35 % loss of the robot's usable work on any day with an open quarantine from Phase 3** — zone-exit cycles, the longer route that keeps the zone last, and the dock-side tool cycling. In Phases 1–2 the same day costs materially less, on the order of **5–15 %**, because only the route re-ordering and the wheel-bath pass apply and there are no per-station tool cycles. Plan the pick schedule and the scouting rotation for the figure that matches the phase you are in. Prioritised rows elsewhere keep their short cycle; the baseline sweep is what stretches.

**What a lateral-flow result may and may not trigger.** Generic tobamovirus lateral-flow devices do **not** discriminate ToBRFV from ToMV or PepMV, and false positives on stressed tissue are common. Therefore:

| Test state | Permitted decisions | Prohibited decisions |
|---|---|---|
| Vision suspicion only | containment set (quarantine, routing, tool lockout, sterilisation, sampling), vector control where route is insect-borne | removal, house-wide actions, buyer notification |
| **LFD positive, species-level test pending** | **interim containment state only**: no-touch, pick-last or no-pick (7.6 harvest policy), intensified vector control, buffer survey start, crew restriction | **plant removal, buffer removal, house-wide clean-out, authority notification** |
| **RT-PCR / RT-LAMP positive with species-level discrimination** | removal proposal (L1 + two-person rule), buffer policy, hygiene break planning, **and** regulated-pathogen path if the species is listed | silent destruction of sampled material — see evidence hold |
| Negative confirmatory test on a defined sample | de-escalation proposal, logged, with survey continuation per the window below | automatic clearance of the zone |

**Evidence hold.** On a confirmed or pending-confirmation detection of a potentially **regulated** pathogen, the Brain places an **evidence preservation hold**: it does not propose, schedule or permit destruction of sampled plants or the sample itself, and it blocks the removal action type until the compliance owner releases the hold. The notification dossier — detection timeline, images, GPS/house/row/station, test results and chain of custody, treatment and movement history — is assembled automatically and **sent by a named human**, never by the system. The Brain never auto-destroys material that may be required as evidence, and it never notifies an outside party by itself.

**Surveillance windows.** Latent periods to visible symptoms are commonly **2–4 weeks** for TYLCV and ToBRFV, and asymptomatic infection is routine.

| Route | Buffer re-survey window (default, yours to set from SOP) | Clearance condition |
|---|---|---|
| Mechanical (tobamovirus) | daily to twice-weekly survey **to crop end** for the affected row; minimum **6 weeks** for the wider buffer | **No clearance by surveillance alone.** Requires negative species-level tests on a defined sample (e.g. 30–60 plants, sampling plan set with your agronomist and lab) plus a logged hygiene break at crop change |
| Whitefly (TYLCV) | compartment survey + trap monitoring for **4–6 weeks** minimum | negative tests on a defined sample plus vector counts below threshold for 3 consecutive weeks |
| Aphid / thrips | **3–4 weeks** minimum | as above |

The UI states explicitly, on the zone status card, that **negative surveillance is not an all-clear** — and the system will not display "clear" without a test record.

**Quarantine harvest policy — the first question management asks.** Fruit in a quarantined zone is not automatically a write-off, and leaving the policy unstated is how it becomes one. One of three options is selected per zone at containment time, by your farm manager:

| Option | Mechanics | Yield consequence (1.5 ha, ~40-plant zone, estimate) |
|---|---|---|
| **Pick last, dedicated tooling** | zone picked at end of day with a dedicated tool set and dedicated crates that never leave the zone un-disinfected; crates tracked by ID. Picked by the crew in Phases 1–2, optionally by the robot from Phase 3 | throughput cost of the sterilisation and zone-exit regime — 5–15 % of the single robot's usable work on that day in Phases 1–2, 20–35 % from Phase 3 — plus the crew's own hygiene time; negligible fruit loss |
| **Divert to separate grade/market** | fruit kept in a separate lot, traceable, sold subject to any statutory movement restriction | grade/market consequence confined to that lot; forbidden once a movement restriction is in force |
| **No pick** | zone harvest suspended | at ~6–8 kg/plant/season on high-wire tomato, a 40-plant zone yields roughly **0.5–1.0 kg/plant/week in peak**, i.e. **~20–40 kg/week** of lost production, plus the labour to eventually clear it |

The third option is the only safe default under an active regulated-pathogen investigation; the first is usually correct for a contained mechanical suspicion. The Brain quantifies all three in the event card — yield at risk, throughput loss and labour hours — so the decision is made on numbers.

### 7.7 Suspected-virus event, end to end (mechanical route)

```mermaid
sequenceDiagram
  participant R as Robot
  participant P as Perception (Sec 6)
  participant T as Digital twin
  participant E as Policy engine
  participant A as Agronomist app
  participant L as Lab
  R->>P: RGB + multispectral, station R12-S084
  P->>T: suspicion 0.78, mosaic + bulletin features
  T->>E: neighbours, along-row pattern, crop-work log, coverage 0.9
  E->>E: Rule VIR-MECH-01 route=mechanical, no vector term
  E->>R: CONTAIN FIRST: quarantine row +/-5 m, visit last
  E->>A: Crew work-stop in zone, robot tool lockout applies from Phase 3
  E->>A: S1 event, containment already in force, evidence
  E->>R: Non-contact re-scan, standoff optics, mast air-jet underside
  R->>T: Confirmatory frames, score 0.84, wheel-bath on zone exit logged
  E->>A: Sample-for-test task for staff, robot flag and station map, bag label VIR-2026-0147
  A->>E: Confirm containment, assign sampling to a staff member, pick-last policy
  L->>E: LFD positive, species-level RT-PCR pending
  E->>A: Interim containment only, removal BLOCKED pending PCR
  L->>E: RT-PCR positive, ToBRFV
  E->>A: Regulated pathogen, evidence hold, notification dossier ready
  A->>E: Compliance owner notifies authority, approves removal (two-person)
  E->>R: Post-removal hygiene by crew, survey to crop end, no clearance without tests
  E->>T: Log decision chain, outcome pending, training sample flagged
```

The walk-through above is the **Phase 1 flow**, drawn deliberately with no arm in it: detection, containment, flagging and the station map are the robot's, and the sampling and the removal are human. From Phase 3 the only lines that change are who takes the sample and which tools the lockout touches — the decision chain, the evidence requirement and the removal authority are identical, which is the point of defining them in software first.

Two points of honesty: vision gives a **suspicion**, never a diagnosis — the species-level molecular test is the decision of record, and the system is designed to make sampling cheap and fast rather than to replace it. And containment has a real cost, so zone geometry, harvest policy and removal authority are all your parameters, not ours.

### 7.8 Guardrails on control actions

Enforced in the policy engine, not in model code.

- **Bounded changes**: hard min/max per setpoint and a max delta per step (temperature ±1.0 °C, EC ±0.3 mS/cm, pH ±0.3, CO₂ ±100 ppm *where dosing exists*).
- **Rate limits**: at most N changes per parameter per day; cooldown between changes; blackout windows (pre-harvest, spray REI, pollination peak).
- **Lag-aware verification instead of a naive watchdog.** Greenhouse processes have long lags and large exogenous disturbances; transient wrong-direction movement is normal, and an auto-reverting loop stacked on the climate computer's own loop invites fighting and oscillation. So: every written setpoint has a **minimum dwell time** per parameter (e.g. air temperature 30 min, EC/drain response 2 irrigation cycles, CO₂ 10 min); an **expected-response model** that is disturbance-compensated using outside radiation, temperature and wind; revert **only on sustained divergence outside the predicted band** for a configured multiple of the lag; and a **hard interlock — the Brain issues no new change on a parameter while a verification window is open.** When a revert fires, it fires once and the parameter drops to L1 pending review.
- **TTL on every written setpoint.** Each change carries a time-to-live and a heartbeat; if the Brain stops heartbeating, the change **expires back to the controller's own programme** rather than staying latched. The dead-man clause below covers the no-write case; the TTL covers the far more dangerous already-written case.
- **Dead-man behaviour**: loss of connectivity to the Brain leaves the climate computer and fertigation controller running their own last-known-good programme. The Brain is an advisor over the top of a system that is safe without it. Firm architectural commitment.
- **Two-person rule**: chemical/biological orders, plant removal and regulated-pathogen actions require two distinct authenticated approvers in different roles (agronomist + farm manager), each with MFA, each identity bound to a named individual — shared accounts are rejected at provisioning, and an approval from the same device within 60 s of the first is flagged for review.
- **Immutable decision log, with a stated mechanism**: append-only tables with `UPDATE`/`DELETE` grants revoked for all application roles; every row carries a SHA-256 hash chained to its predecessor; the chain head is anchored hourly to an off-site WORM object-storage bucket with object-lock retention; evidence (images, lab PDFs) stored content-addressed by hash and referenced, not copied; nightly verification job that re-walks the chain and alarms on mismatch; export signed for audits and for GlobalG.A.P./residue traceability. We can demonstrate tamper detection during acceptance.

Integration with existing controls (transport detail in Section 8): read-and-propose via Modbus TCP, OPC-UA, BACnet or the controller APIs of Priva-, Ridder-, Hoogendoorn- and Netafim/NetBeat-class systems and common local Indian controllers. Where a controller exposes no safe, supported write path, we stay at L1, the operator keys the change in, and the Brain logs whether and when it was applied. We will not reverse-engineer or spoof a controller's write interface.

### 7.9 Cold start: what the Brain is worth in months 0–6

Before your labels, incidence records and 1–2 cycles of calibration data exist, the Brain cannot be a farm-specific oracle. What it *is* worth:

All three windows below sit inside **Phase 1 (M0–M8, see and learn)**, where the robot senses and never touches the crop.

| Phase 1 window | Available | Not yet available |
|---|---|---|
| **Months 0–2 (instrument & baseline)** | per-plant twin populated, coverage reporting, growth and height curves, micro-climate mapping at 3 canopy heights (usually the first surprise: the house is not uniform), substrate/drain telemetry, trap counts, sensor-fault detection, daily brief | any trained disease/virus model on your varieties; any yield model; climate write access |
| **Months 2–4 (knowledge capture & shadow)** | rule set authored and running in **shadow mode** (proposals generated, logged, never acted), base disease models running with your labelling loop active, crop-model priors uncalibrated but useful for envelope bounds, physiological-disorder tracking from the packhouse stream | validated precision figures; autonomy above L1 for anything |
| **Months 4–6 (first autonomy)** | L2/L3 for scan scheduling, containment, data quarantine and harvest-plan artefacts; L1 for everything consequential; first yield model with WAPE measured against the grower baseline; biosecurity regime fully live from day 1 (it is rule-based, not learned) | per-grade/per-bay forecasting; calibrated crop model; any cutting, de-leafing, spraying or robotic-sampling action type at all, because those arrive with the arms in Phase 3 and each needs its own validated safety case |

**And what the later phases add.** Phase 2 (to ~M19) is where the models are retrained on your own seasons of data: higher accuracy, fewer false alarms, a committed recall figure, growth/yield/disease-risk forecasts, and climate and fertigation advice moving from advise mode into **approve-to-act** — plus the oversight-scaling target of one agronomist covering 100+ acres. Still no arm. Phase 3 (to ~M30–M36) is where the arms, the tool changer and the remaining attachments arrive and the Brain's existing action registry gains its contact action types, each gated individually.

Honest framing for your board: in months 0–6 the system's value is **instrumentation, uniformity diagnosis, biosecurity discipline and labour displacement on scouting**, not AI-driven yield uplift. The decision AI earns its keep from roughly cycle 2, and that Phase 2 value is **information, forecast accuracy and released decision time** — the yield and grade gains that come from doing the crop work itself belong to Phase 3, where they are measured against control bays. Anyone promising otherwise is selling you the second year's results in the first year's contract.

### 7.10 On-call, escalation and pre-authorised night actions

The product promise is round-the-clock operation. A system where every S1 waits for a human defeats that promise at 02:00. So:

- **Roster**: a named on-call agronomist and a named on-call farm/maintenance person per 24 h, held in the twin, with contact channels and a handover record. Our ops engineer is on-call for robot and platform faults on an agreed support window (Section 10/11).
- **Delivery and its failure modes**: push notification (app, needs data and the phone awake) → SMS (needs cellular, no delivery guarantee) → **voice call via a telephony provider with automated retry** (most reliable for night) → siren/strobe in the pack-house and a hard-wired annunciator in the farm office for irrigation and biosecurity S1 (works with no internet at all). Every channel's delivery/acknowledgement state is logged; an unacknowledged S1 is itself an event.
- **Acknowledge timeouts and escalation chain**: S1 ack 5 min → escalate to the second on-call → 10 min → farm manager → 20 min → management plus our on-call. S2 ack 30 min, one escalation step. Escalation is automatic and logged.
- **Pre-authorised night actions** (L2, bounded, standing authorisation renewed quarterly, each auto-logged with a morning report entry):

| Night action | Bound | Rationale |
|---|---|---|
| One emergency irrigation cycle on a confirmed irrigation-failure signature | volume ≤ one standard cycle for that valve group, once per valve group per night, only if slab WC is below the floor and drain is zero | an unanswered call must not become a wilt event |
| Containment set on a virus suspicion | as 7.6 | containment is reversible; delay is not |
| Robot safe-stop, mast lowered and stabilisers retracted, return to dock, route suspension | always | fail-safe; an unattended wheeled robot is left in its most stable configuration, not stopped mid-row with the mast up |
| Data-stream quarantine and sensor fallback | always | prevents a bad sensor driving a bad decision |

Everything else waits for a human, and the Brain's job overnight is to make the human's 5-minute decision possible: one page, the evidence, the two or three options with their consequences.

### 7.11 Human factors: the approval path must be survivable

The whole safety argument rests on humans actually reading proposals. So it is specified as a budget, not an aspiration.

| Parameter | Target |
|---|---|
| Proposals requiring an agronomist decision | **≤ 12/day steady state**, ≤ 25/day during an incident |
| Triage time budget | ≤ 90 s per routine proposal, ≤ 10 min per S1 |
| Total daily triage load | ≤ 30 min/day for one agronomist |
| UI latency: event card with evidence images loaded | ≤ 2 s on site Wi-Fi, ≤ 5 s on 4 G |
| Decision ergonomics | one screen: conclusion, confidence, coverage, the two or three options with their consequences, one-tap approve/reject/modify with a reason code; no scrolling to find the number |
| Batching | like proposals (e.g. 14 stations, same deficiency) clustered into one decision with per-station opt-out |

**Approval fatigue is measured, not assumed**: we track time-on-card, approve-without-expanding-evidence rate, and approval latency distribution. A rising approve-without-review rate is treated as a system defect — too many proposals, or proposals of too little value — and triggers a threshold review, not a reminder to the agronomist. If the load exceeds budget for two consecutive weeks we reduce proposal volume (raise thresholds, increase clustering, demote noisy rules) before asking for more human attention.

### 7.12 Acceptance criteria for the decision layer

Section 10 holds the programme-level KPIs; these are the Brain-specific gates, measured against lab results, scout ground truth and packhouse data, on a rolling 8-week window, reviewed monthly. They are **Phase 1 and Phase 2 gates** — every one of them is measurable on a sensing-only robot, which is deliberate: the decision layer has to be proven right before anything is allowed to act on a plant. The Phase 1 exit gates that sit alongside them are farm coverage ≥ 95 % of plant stations, disease flagged **3–10 days earlier** than the current scouting routine, and plant-identity accuracy ≥ 98 %. The gates for the arms and tools — de-leaf success and stem/truss damage rate, harvest success and fruit damage rate, and cumulative yield against control bays — are **Phase 3** gates and are stated in Sections 4 and 10, not here.

| Metric | Gate (pilot exit) | Measurement |
|---|---|---|
| S1 precision (all S1 agronomic events) | **≥ 0.80** | confirmed by lab or senior-scout adjudication; no cap on the number of true S1 alerts |
| S2 precision | ≥ 0.65 | as above |
| Virus-suspicion recall against lab-confirmed cases found by any route | ≥ 0.70 at the chosen operating point | blind comparison with scout-found cases |
| Irrigation/sensor-fault detection recall | ≥ 0.95 | injected and naturally occurring faults |
| Yield forecast, house level, 1 week | **WAPE ≥ 20 % relative improvement over the grower's own forecast** | held-out weeks, both forecasts frozen before the week |
| Yield forecast, house level, 4 weeks | ≥ 10 % relative improvement over grower baseline | as above |
| Copilot unsupported-claim rate | ≤ 2 % on a 100-question monthly adversarial set | human adjudication |
| Copilot abstention when the answer is not in the knowledge base | ≥ 90 % correct abstention | as above |
| Observation coverage, exterior canopy | ≥ 0.75 median per station **within the staleness window set for the site's area** (96 h at the 1.5 ha design case; 36 h on risk-weighted priority rows) | computed, published daily, with the window stated on the same card as the figure |
| Decision-log completeness and chain integrity | 100 % | nightly verification job |
| **Phase 2: committed virus/disease recall** at the agreed operating point, after retraining on your own seasons | the Phase 1 figure above becomes a **contracted** floor, with the false-alarm rate per S1/S2 class falling against the Phase 1 baseline | same adjudication method, frozen operating point, rolling 8 weeks |
| **Phase 2: agronomist oversight ratio** | one agronomist reviewing only flagged plants across **100+ acres (≈40 ha)** of instrumented area, at or below the 7.11 triage budget | measured in the scale-up from triage load per hectare, with robot count and visit cycle stated alongside; a target, not a commissioning promise |
| **Phase 2: approve-to-act performance** on climate and fertigation advice | proposal accepted without modification ≥ 70 %, with outcome quality per 7.4.1(ii) | decision log plus controlled-variable response |

**Alert volume is managed by clustering, not suppression.** We set no cap on the number of high-severity alerts per house per week, because a cap creates an incentive to hide true positives during exactly the outbreak where many alerts are correct. What governs instead is a **precision floor** at each severity with **no cap on true alerts**, plus volume management by deduplication, spatial clustering and digest scheduling for S3/S4.

**Consequence if a gate is missed** (contract mechanics in Section 11): the affected action type is demoted one autonomy level immediately; a remediation plan with a 6-week window is agreed; licence fee for the affected module is suspended from the month of the breach until the gate is met for two consecutive review cycles; two consecutive missed cycles on an S1 precision gate is a defined termination-for-cause trigger on that module, with data and rule-set handover per 7.3 ownership.

### 7.13 Model and rule governance

- **Registry**: every model version carries training data snapshot ID, feature spec version, code commit, metrics on a frozen evaluation set, and the reviewer who signed it off.
- **Promotion path**: offline eval → **shadow** (runs on live data, decisions logged, not acted) for ≥ 2 weeks → **canary** on one bay or one row block (typically 5–10 % of stations) for ≥ 2 weeks with side-by-side metrics → full deployment. Rule changes follow the same path: shadow diff showing which events would have changed, then canary scope.
- **Rollback**: the previous model version stays loadable in the edge node; rollback is a single operation targeting a version ID, takes effect within one decision cycle, and is itself logged. Thresholds roll back by Git revert of the effective-dated rule object. Rollback does not retroactively alter past decisions — it creates a new effective period, so the audit trail stays truthful.
- **Model-caused bad-decision incident procedure**: (1) demote the action type to L0/L1 and halt the model; (2) freeze the inputs, model version and decision chain for the affected window; (3) replay the twin at the decision time to reproduce; (4) identify every other decision made by that version in the window and list the affected stations/blocks; (5) joint incident review with your agronomist within 5 working days and a written report with root cause, blast radius, crop impact estimate and corrective action; (6) re-promotion only through the full shadow/canary path. The same procedure applies to a bad rule.
- **Monthly scorecard** signed by a named agronomist before any promotion: precision/recall per class, forecast error, abstention rate, approval-fatigue indicators, open rule conflicts, autonomy change requests with their evidence.

### 7.14 Compute, platform resource footprint and liability

**Platform resource footprint of the Brain** (estimates, to be firmed in Section 11's commercial model; per house of ~1.5 ha):

| Item | Monthly resource estimate |
|---|---|
| Edge node (over a 5-year service life) + UPS | one 1U / mini-tower node per house, continuously powered |
| Cloud: managed Postgres, object storage (imagery at Section 8 rates, 18-month retention), egress | storage dominated by imagery retention; structured data per 7.2 |
| Periodic retraining GPU (on-demand) | ~20–40 GPU-hours/month across models |
| Copilot LLM inference (retrieval-heavy) | ~1,500–4,000 agronomist/operator interactions per month |
| Telephony (voice/SMS escalation) | per-escalation volume only, dominated by S1 frequency |
| Monitoring, backup, WORM anchoring | continuous, negligible compute |

Section 11 states the commercial model (capex plus support, or robotics-as-a-service, with a pilot credited to rollout) as a structure built on these resource lines, not as a hidden margin. Commercial figures will be provided separately on request. Two levers are yours: imagery retention (the largest single variable — dropping raw-frame retention from 18 to 6 months roughly halves the cloud storage footprint) and copilot usage. Both are configurable without touching the decision logic.

**Liability and failure ownership** (heads of terms; the enforceable version is Section 11):

| Scenario | Ownership |
|---|---|
| A proposal was approved by your staff and the outcome was bad | your decision; our liability limited to defect in the information presented — specifically, if the decision log shows we presented wrong data or a mis-stated number, that is our defect |
| An **L2/L3 auto-action** outside its stated guardrails caused loss | **ours**, as a product defect, up to the agreed cap |
| An L2/L3 auto-action within its stated guardrails caused loss | shared per the agreed risk-sharing schedule; the guardrails and levels were jointly approved, and the demotion/remediation mechanics of 7.12 apply |
| A missed detection (false negative) within the published recall figures | not a defect — the figures are contractual and published in advance; below the published figures it is a gate breach under 7.12 |
| A compliance-gate failure that led to a residue or registration breach | ours if the registration/label data we maintained was wrong; yours if the override path in 7.4.3 was used |
| Regulated-pathogen notification failure | yours as the legal duty-holder; our duty is to surface it, block silent destruction and prepare the dossier, which is auditable in the decision log |

Liability is capped (on the customary basis of a defined recent period of charges for the affected module, with a separately negotiated higher cap for defect-caused crop loss), we carry professional indemnity and product liability cover with you named as an interested party, and we will not accept uncapped consequential-loss exposure on a biological system with many non-robotic failure causes. We would rather say that plainly now than argue it after an incident.

### 7.15 Reports and "ask the farm"

- **Daily brief (06:00)**: yesterday's coverage and data quality by class, new S1/S2 events with current state, abstentions and why, per-bay growth vs plan (mm/day, truss rate), disease/pest map deltas by pathogen class, climate hours-out-of-band, open quarantines with their harvest policy and weekly yield impact, 7-day harvest forecast, today's robot plan with the rotation state (which rows are due, what yesterday's event interrupts pre-empted and what consequently slipped), and the human work orders the robot cannot do or cannot reach in time — which in Phases 1 and 2 is all hands-on crop work, since the robot's plan is an observation plan.
- **Weekly crop report**: yield actual vs forecast with error attribution, WAPE vs both baselines, growth curve vs crop-model prior per bay, physiological-disorder incidence from the packhouse stream, labour hours displaced (in Phases 1–2 reported strictly as scouting, recording and decision time released, never as hands-on crop work, which only the Phase 3 tools can take over), disease incidence trend, open quarantines and survey status, threshold changes made and by whom, rule conflicts and arbitration outcomes, model scorecard, and an explicit **"what the Brain got wrong last week"** section with the false positives and the misses.
- **Monthly review pack**: KPI table against 7.12 and Section 10, autonomy change requests with outcome evidence, demotions that fired, retraining and canary summary, precision at each severity, approval-fatigue indicators, compliance exceptions.
- **"Ask the farm" chat**: natural-language access to the twin and logs — "which bays are below plan on truss set and what do they have in common?", "show every plant we quarantined in March and what the lab said", "what did we do the last time drain EC drifted in House 3?". Answers are grounded in twin queries and cited documents, rendered with the underlying numbers and a link to the raw series, read-only by construction, and subject to the retrieval-hardening rules in 7.3(d). Web plus a phone-first PWA for in-house use, in the operator languages — with any numeric instruction rendered from approved templates, never free-translated.

Every report and chat answer is generated from the same twin and decision log the policy engine uses, so there is one version of the truth — not a dashboard that disagrees with the alert that disagrees with the robot.



## 8. Software, data platform & integration architecture

This section defines the software stack that makes the robot (Sections 3–4), the sensing payload (Section 5), the perception models (Section 6) and the Farm Brain (Section 7) behave as one system. Four design rules govern everything below.

1. **Offline-first, with two separate outage domains.** *Robot-to-edge* is a LAN dependency: the robot must keep working through an AP failure, and the fallback is a second on-site AP/SSID (or private LTE where the client wants it) — never a public 4G path, because routing robot traffic through the internet to reach an on-premise broker defeats the whole point. *Site-to-cloud* is the one that may be down for 7+ days with no operational impact; cloud carries training, fleet analytics, OTA and off-site backup only.
2. **The plant is the primary key, and plant identity is time-varying.** Every observation, measurement, decision and action attaches to a stable plant (or truss/stem) identity, so a 12-month per-plant history exists. In high-wire tomato and cucumber the stem is lowered and leaned weekly and migrates along the row over a 9–11 month cycle, so the plant-to-position relation is modelled as a time range, not a field (8.2).
3. **Everything that moves a motor is an auditable task, and irreversible actions are gated before they happen.** A cut truss, a de-leafed stem and a mis-picked fruit cannot be rolled back. The protection is therefore *pre-commit gating*, not recovery: per-action abstain thresholds, a second confirming view from a different pose before any cutting action, a hard daily cap on irreversible actions per row, and a configurable human-approval mode for destructive task types. The decision lineage we keep is forensics — it explains a bad cut afterwards, it does not prevent one. **Timing note:** the robot carries no arm and makes no plant contact in Phase 1 or Phase 2 — sensing only — so in those phases the only motion to audit is driving, mast and sensor-head movement. The gating machinery described here is built, tested and exercised in simulation and on the test bay through Phases 1–2, and becomes load-bearing in Phase 3, when the arms and the tool set go on the robot.
4. **Safety is hardware, not software.** The protective functions are not implemented in Linux, Python or this event bus. Target is **ISO 13849-1 PL d / Category 3** for the mobile base and protective stop, with **ISO 18497** (automated agricultural machinery) as the application standard and **ISO 10218-1/-2 + ISO/TS 15066** applied to the arm where collaborative operation is claimed. Implementation is a **certified safety controller** (Pilz PNOZmulti 2, Sick Flexi Soft, or a Phoenix PSRmodular / safety PLC) with dual-channel E-stops, safety-rated laser scanners and safe speed/standstill monitoring. The STM32 on the robot is a **non-safety supervisor** — it sequences, reports and requests; it is not part of any rated channel and we will not describe it as SIL- or PL-rated.

### 8.1 Layered architecture

```mermaid
flowchart TD
  subgraph R["On-robot (per unit)"]
    SC["Certified safety controller<br/>ISO 13849-1 PL d / Cat 3 (Pilz/Sick/Phoenix)"]
    MCU["STM32 supervisor (non-safety)<br/>power, tool latch, 1 kHz motor loop, CAN"]
    RT["Rust services<br/>telemetry agg, store-and-forward, watchdog"]
    ROS["ROS 2 Humble (JetPack 6.x / L4T 22.04)<br/>Nav2 · MoveIt 2 · BehaviorTree.CPP"]
    PER["Perception (Jetson AGX Orin)<br/>TensorRT: detect · disease · thermal · phenotyping<br/>grasp/cut-point models from Phase 3"]
    BUF["Local store<br/>SQLite WAL + 2 TB NVMe spool + rosbag2 ring"]
  end
  subgraph E["Farm edge server (IP55 cooled cabinet, head house)"]
    MQ["EMQX (MQTT 5, birth/death, LWT)"]
    FM["Mission manager (Go/Rust; multi-unit capable)"]
    FB["Farm Brain services (Section 7)"]
    TS["TimescaleDB (telemetry, measurements)"]
    PG["PostgreSQL (registry, tasks, decisions, authz)"]
    MO["MinIO (versioned: images, clips, artefacts)"]
    TR["Triton Inference Server (batch re-inference)"]
    OBS["Prometheus · Grafana · Loki · OTel · chrony"]
    BK["pgBackRest + nightly dumps → 2nd disk"]
  end
  subgraph C["Cloud (multi-farm, ap-south-1)"]
    LBL["CVAT / Label Studio + agronomist review queue"]
    TRN["Training (Kubeflow/Argo) + MLflow registry"]
    OTA["Signed OTA / staged model rollout"]
    DR["Off-site backup + cold archive"]
  end
  SC --- MCU --- RT --- ROS --- PER --- BUF
  BUF <-->|"MQTT 5 / gRPC over Wi-Fi 6 (2nd AP fallback)"| MQ
  MQ --- FM
  MQ --- FB
  FB --- PG
  FB --- TS
  PER -->|"bulk media at dock (2.5 GbE)"| MO
  MO -->|"curated batches, nightly"| LBL
  LBL --> TRN --> OTA -->|"canary robot → 25% → installed base"| BUF
  MQ <-->|"OPC-UA / Modbus TCP (read-first)"| CC["Climate: Priva / Hoogendoorn / Ridder"]
  MQ <-->|"Modbus / native API"| FG["Fertigation: Netafim NetBeat / Hortimax"]
  PG <-->|"REST · CSV · Tally XML/ODBC gateway"| ERP["ERP + packhouse (Odoo / SAP B1 / Tally)"]
  PG --> APP["Worker mobile app (Flutter, offline SQLite)"]
  PG --> WA["WhatsApp Cloud API / DLT SMS (rate-limited)"]
  BK --> DR
  MO --> DR
```

**On-robot platform.** JetPack 6.x / L4T is Ubuntu 22.04-based; there is no supported Jetson L4T on 24.04, and NVIDIA's RT-kernel option is a separate, feature-restricted build. So: **ROS 2 Humble on JetPack 6.x**, with ROS 2 Jazzy available in a container on the 22.04 host if a dependency forces it. **Hard real-time is not on the Jetson at all.** The loops with real latency bounds live on the MCU/drive side: motor current/velocity loop at 1 kHz with <1 ms jitter and a hardware watchdog, tool-latch and E-stop reaction in the safety controller's own scan (typically <20 ms channel response), CAN/CANopen cycle 1–2 ms. Linux-side budgets are soft: perception 50–150 ms/frame, planning 150–300 ms, behaviour-tree tick 20 Hz.

Nav2 for in-row and headland navigation — which, with the mast and sensor head, is the whole of the robot's motion in Phases 1 and 2. The arm stack below is built and proven off-crop and on the test bay in parallel, and goes on the farm robot in **Phase 3**. **MoveIt 2 with OMPL (RRTConnect / BIT\*) or STOMP/TrajOpt for in-canopy reaches**, against a live collision scene built from an octomap/depth fusion of the current canopy, with Cartesian approach-cone and tool-axis constraints. The Pilz industrial motion planner is used only where it belongs: analytic PTP/LIN free-space moves between plants and the fixed retract path — it does no collision-aware search and is the wrong tool for reaching between leaves and wires. Planning budget 150–300 ms; on no-plan, the behaviour tree re-approaches from one alternate base/arm pose, then abstains, logs `no_plan` with the collision scene snapshot, and moves on. Abstention is a normal, counted outcome, not a fault.

BehaviorTree.CPP makes the Phase 1–2 sensing sequence — "drive to plant → confirm identity → multi-pose capture set → quality check → re-capture or flag → publish" — an inspectable tree with explicit fallbacks, and in Phase 3 the same mechanism carries the manipulation sequence "approach truss → verify ripeness → second confirming view → plan grasp → cut → place → verify". DDS is confined to loopback plus one on-board interface. **No ROS 2 domain crosses Wi-Fi and no cross-robot DDS discovery exists**; a single bridge node translates to MQTT/gRPC at the robot boundary.

**Edge server and its enclosure.** Single-node k3s (Docker Compose acceptable in Phase 1), ~16 cores / 64 GB / 4 TB NVMe + 1 GPU (NVIDIA L4 or RTX 4000 Ada) for batch re-inference and nightly phenotyping. This box does **not** go in a crop compartment: polyhouse ambient regularly hits 35–45 °C with condensing humidity and dust, and a GPU at 70–130 W cannot be fanless in that envelope. It goes in the packhouse or head house in an **IP54/IP55 air-conditioned or heat-exchanger cabinet**: filtered intake, inlet-air target <30 °C, cabinet temperature/humidity/dew-point monitoring on the same IoT network it serves, UPS with a clean-shutdown hook, and no spinning disk in a crop-side location. Warm-tier HDD/NAS sits in the same cabinet. Cabinet, UPS and (if the client has no DG set) battery sizing are specified in Section 11.

### 8.2 Data model

Core entities (PostgreSQL / TimescaleDB; `*` = hot, indexed).

| Entity | Key fields |
|---|---|
| `site` / `compartment` / `row` / `slot` | geometry, crop cycle id, substrate, drip zone, row length, path width, **surface tag** (loose sand / soil / gravel / tarpaulin-or-mulch-film / ground cover / concrete / wet-prone), traction class, designated turning-zone id, lateral/hose crossing positions |
| `plant` | `plant_id*` (stable UUID + **human code anchored to the plant**, e.g. `TOM-2026-014873`), planting date, variety, rootstock, grafted flag, head lineage (double-head / head replacement), status, `twin_rev` |
| `plant_placement*` | **time-ranged**: `plant_id`, `slot_id`, `valid_from`, `valid_to`, `source` (`robot_reid` / `human_tag` / `lowering_batch`), `confidence` |
| `organ` | `organ_id`, plant, type (truss, fruit, leaf, growing point), position index, first_seen, state |
| `observation*` | `obs_id`, plant/organ, robot, pose, `capture_ts_ms`, `clock_quality`, sensor set, media refs (MinIO keys + version id), capture quality score, model versions used |
| `measurement*` | **`measurement_id`**, `obs_id`, **`plant_id` (denormalised)**, metric (`stem_diameter_mm`, `leaf_temp_c`, `head_advance_mm_week`, `plant_height_cm`, `leaf_area_cm2`, `chlorophyll_index`, `truss_count`, `fruit_diameter_mm`, `ndvi`, `leaf_angle`), measurement path (`imaging` in Phases 1–2, `leaf_clip` / `calliper` only from Phase 3), value, unit, uncertainty (σ or CI), method, `model_version`, `inference_run_id` |
| `classification*` | categorical outputs split out of `measurement`: `class_probabilities` JSONB + argmax `class` + calibration rev (e.g. `ripeness_class`) — a σ on a class label is meaningless |
| `env_series` | Timescale hypertable: `sensor_id`, ts, metric (air T/RH, VPD, PAR/lux, CO₂, substrate EC/WC/T, drain EC/pH, **pipe temperature**), value, calibration rev |
| `detection` | obs, class (**crop-specific**: `leveillula_tomato`, `podosphaera_cucumber`, `oidium_capsicum`, `tuta_damage`, `virus_suspect_tobrfv`, `virus_suspect_tylcv`), score, mask ref, model id, `confirmation_method` (`lateral_flow` / `LAMP` / `ELISA` / `PCR`, from a per-pathogen lookup), kit lot, operator, **status**: `suspect → sampled → lab_confirmed / lab_negative / ruled_out / resample_required` |
| `tool` | `tool_id`, type, serial, blade/cutter revision, install date, cycle count, `last_sterilised_at`, assignment (shared / quarantine-dedicated) |
| `tool_sterilisation_event` | `tool_id`, ts, method (`hypochlorite_dip` / `quat_wipe` / `heat_60s` / `UV-C`), dwell seconds, operator-or-robot, verification (`timed` / `sensor`) |
| `tool_service` / `consumable_wear` | blade changes, gripper pad replacement, hours-since-service, predicted remaining life |
| `quarantine_zone` | scope (plant / row / compartment), pathogen, `opened_at`, `closed_at`, trigger (detection id / human), entry policy (`no_entry` / `last_in_sequence` / `dedicated_tools`), sterilisation policy |
| `event` | `event_id`, type, severity, scope, source, payload, dedupe key, state machine (`open/ack/acting/resolved/suppressed`) |
| `task` | `task_id`, type (`scout`, `harvest`, `deleaf`, `prune`, `sample_collect`, `photo_series`, `sterilise_tool`, `recalibrate`), target set, priority class, window constraints, required tool, estimated duration, assigned robot, lease, state |
| `action` | atomic executed step: task, plant/organ, **`tool_id` (mandatory)**, result (`success` / `fail_reason` / `abstain_reason`), cycle time, force/torque summary, pre/post media, damage flag, `irreversible` flag |
| `decision` | Farm Brain output: input snapshot hash, rule/model id, recommendation, confidence, agronomist rule provenance, human approval (who/when) or `auto` |
| `inference_run` | model id + version, dataset/weights hash, scope re-inferred, started/finished, `supersedes` — so a mid-season model change is a recorded event, not a silent shift in the data |
| `outcome` | links decision → measured effect over a horizon (yield kg, spread rate, labour hours, rejects) |
| `yield_record` | harvest crate/lot, plant set, grade, weight, Brix sample, packhouse lot id |

**The schema is complete from day one; the phases differ in which rows get written.** Phase 1 and Phase 2 populate `plant`, `plant_placement`, `organ`, `observation`, `measurement`, `classification`, `env_series`, `detection`, `event`, `decision`, `inference_run`, `outcome` and `yield_record` — the contact-free sensing record, the per-plant digital twin, the agronomist's labels and rule provenance, and the advice trail. In those phases `measurement` carries the imaging-derived metrics (head advance and plant height, leaf size and area, chlorophyll index from multispectral imaging calibrated against the agronomist's handheld meter, leaf temperature from thermal, stem diameter from images, fruit and flower counts and ripeness class) and `task` carries only the non-contact types `scout`, `photo_series`, `recalibrate` and `sample_collect` — where `sample_collect` in Phase 1–2 is a **task for a staff member**, raised by a robot flag, carried out with the worker app's photo-plus-tag workflow, with the human's name in the operator field. The arm-dependent task types (`harvest`, `deleaf`, `prune`, `sterilise_tool`) and the `action`, `tool`, `tool_sterilisation_event`, `tool_service` and `consumable_wear` entities are defined and migrated from the start so that no schema change is needed later, but they take their first production rows in **Phase 3**, when the arms, the tool changer and the sterilisation station arrive. Through Phases 1–2 they are exercised by the off-crop bench and test-bay trials, whose runs are tagged as non-production so they never enter the client's agronomic history. `quarantine_zone` is live from Phase 1, but its entry and sterilisation policies then govern **staff and robot transit**, not robot tooling.

**Plant re-identification across lowering.** Three sources, fused: (a) a physical tag — RFID button or laminated QR clip at the stem base, moved with the stem during lowering; (b) the robot's fused pose — wheel odometry plus LiDAR map-based localisation, re-zeroed on the row-end AprilTag/QR markers, giving ±3–5 cm absolute and ±2–3 cm lateral in-row — mapped onto the row's slot map; (c) matched stem geometry (base diameter profile, internode spacing, graft-union signature). Target **<1% mis-assignment per lowering cycle**, measured in the pilot by auditing 200 tagged plants per compartment per cycle. Mismatches surface in the worker app as a "confirm plant identity" card with the robot's two candidate IDs and their photos; a human confirmation writes a new `plant_placement` row with `source = human_tag` and supersedes the robot's guess. Head replacement and double-heading are recorded as lineage on `plant`, so a replaced head inherits the history rather than creating a new plant.

**Immutability discipline.** `observation`, `measurement`, `classification`, `action`, `decision`, `tool_sterilisation_event` are append-only; corrections are new rows with `supersedes`. `plant`, `plant_placement` and the twin (Section 7) are versioned, so "what did we believe about plant `TOM-2026-014873` on 12 March, and with which model generation" is answerable.

### 8.3 Event bus, schemas & time

MQTT 5 on EMQX (Mosquitto for a single-robot pilot). Topic grammar `<site>/<domain>/<entity>/<id>/<signal>`:

```
farmA/robot/r03/telemetry/pose              QoS0, 10 Hz, not retained
farmA/robot/r03/state/health                QoS1, retained, LWT set  <- stall trigger
farmA/robot/r03/task/current                QoS1, retained
farmA/obs/plant/TOM-2026-014873/measurement QoS1
farmA/event/compartment/C2/disease_suspect  QoS1
farmA/event/compartment/C2/quarantine_open  QoS1, retained
farmA/cmd/robot/r03/task_assign             QoS1 (+ .../task_ack)
farmA/env/sensor/t-204/reading              QoS1, 1/min
```

- **Schemas:** Protobuf in a schema registry (backward-compatible only) inside a CloudEvents-style envelope (`id`, `source`, `type`, `time`, `subject`, `traceparent`, `schema_ver`). **ROS 2 → Protobuf:** a single generated bridge node holds the IDL-to-Protobuf mappings and is versioned and released alongside the registry, so the compatibility guarantee does not stop at the robot boundary. CI fails a build whose ROS message change has no corresponding registry revision.
- **QoS:** QoS0 for high-rate telemetry (also in rosbag), QoS1 wherever a record must survive, QoS2 nowhere — QoS1 plus idempotency is lighter and more predictable over flaky Wi-Fi.
- **Idempotency:** deterministic ids — UUIDv5 over `(producer_id, stream, sequence)`, or for observations `(robot, plant_id, capture_ts_ms, sensor)`. Consumers upsert. Replay after a dropout means duplicates are normal.
- **Time architecture** (the idempotency key, sensor fusion and mTLS validity all depend on it): battery-backed RTC (DS3231-class) on every robot and gateway; **chrony on the edge box as the site time source**, itself GNSS/PPS- or upstream-NTP-disciplined when available; target **edge-to-robot offset <10 ms over NTP**, and PTP (IEEE 1588, hardware-timestamped NIC) or a camera hardware trigger where stereo/thermal/multispectral fusion needs <1 ms. Internal durations use the monotonic clock; wall-clock is mapped at publish and every event carries `clock_quality` (`rtc_only` / `ntp_locked` / `ptp_locked`) so a post-power-cut window is identifiable rather than silently wrong.
- **Commands:** request/ack/result with a deadline; an unacked deadline triggers mission-manager re-planning, never a blind re-send to a possibly-executing robot.

### 8.4 Mission planning, scheduling & event-driven interrupts

| Class | Example | Preempts |
|---|---|---|
| P0 integrity | E-stop recovery reported to the scheduler, blocked path, low battery return-to-dock, quarantine state change | everything |
| P1 time-critical | fruit inside its harvest window, confirmed hotspot re-scan, climate-triggered leaf-temp sweep | P2, P3 |
| P2 scheduled | full-row scouting pass, weekly stem-diameter/height cycle, de-leafing plan | P3 |
| P3 opportunistic | extra photo series, calibration targets, mapping refresh, battery top-up | — |

**Which classes are populated when.** The queue above is the full, final shape, but the work in it arrives with the phases. In **Phase 1** the live classes are P0 integrity, P1 event-driven re-scans (suspect disease or virus, climate-triggered leaf-temperature sweeps), P2 scouting and the measurement cycle, and P3 opportunistic imaging, calibration and mapping; the only arm-shaped entry, de-leafing, is absent, and `sample_collect` dispatches to the worker app rather than to the robot. **Phase 2** adds no new motion: it adds forecast-driven and risk-weighted priorities — re-scan this block first because the disease-risk model says so, hold the deep sample on these rows because the growth forecast is drifting — and routes climate and fertigation recommendations to the agronomist in approve-to-act mode. **Phase 3** is where harvest-window tasks, de-leafing and pruning plans, selective harvest, leaf-clip and stem-calliper contact measurement, micro-spraying, pollination, robot leaf-punch sampling and `sterilise_tool` actions begin to consume robot-hours, each task type switched on only after it passes its own safety and plant-damage gate.

**Safety is not in this queue.** Safety events are *reported to* the scheduler so missions can be re-planned; the protective stop itself is executed in hardware by the certified safety controller, independently of this queue and of the Linux scheduler's liveness.

**Single-robot rotation.** The baseline deployment is **one robot serving the whole farm**. It does not run a fixed shift pattern; it runs a continuous, event-driven, priority-scheduled rotation over the queue above: P0 integrity first, then event interrupts (suspected disease/virus, alarms), then work tasks that are due inside their window — in Phase 1–2 the measurement and deep-visit cycle, and from Phase 3 also harvest, de-leafing, pruning and robot sampling — and whatever robot-hours remain go to the scouting rotation, so every plant is imaged inside a cycle time that is a function of farm area (8.5). Additional robots are **optional throughput**, never a requirement: a second or third unit shortens the scouting cycle and enlarges the block on which manipulation tasks can be held to their agronomic cadence — it does not add a capability. Everything the architecture needs for more than one unit (row leases, dock contention in the CP-SAT model, per-robot identity and telemetry) is in place from day one, so adding a unit is a configuration change, not a redesign.

**Daily plan.** A CP-SAT model (OR-Tools) sequences rows and tasks for the robot over the next 24 h — and assigns across robots where a client runs more than one — minimising travel, row-head manoeuvres and dock contention subject to: battery/charge windows, tool-change counts, **row leases** (lease id + TTL in PostgreSQL, so a human crew and the robot, or two robots where a second is deployed, never work the same 40–100 m row simultaneously), and the following real operating constraints — each tied to the signal we read:

| Constraint | Signal read | Behaviour |
|---|---|---|
| Path / aisle occupancy | shared path-segment lease table, fed by the client's labour plan (app or CSV import): crews, hand carts, harvest trays, parked crates | robot yields the segment; replans to another row rather than negotiating a blocked aisle |
| Soft, wet or film-covered surface | `surface tag` from the farm map plus live **wheel-slip detection** (wheel odometry compared against LiDAR/VIO) | transit speed capped, traction control engaged; **pivot turns suppressed** on film, ground cover and loose sand (large-radius or multi-point manoeuvres, pivoting only in designated hard turning zones); segments that keep slipping are flagged for light levelling/compaction of the main path |
| High-mast work on a wheeled base | commanded working height, IMU attitude, slope and surface tag | driving is allowed only with the mast lowered (below ~1.5 m) except slow creep; above that the robot stops, deploys and levels its 4 stabiliser legs, and only then raises the mast — interlocked in the safety controller, so the scheduler treats stabiliser deployment/retraction as explicit task time, not overhead it can wish away |
| Pipe temperature | `pipe_temp_c` from the climate computer (or our own pipe-clamp sensor) | above an agronomist-set limit (commonly 45–80 °C on heating), thermal measurement near the heating pipe run is blocked (hot pipes bias leaf-temperature readings) and arm/mast poses that would bring the tool or sensor head close to the pipes are excluded |
| Spray re-entry interval | spray log entry (app) + product label REI | compartment hard-excluded until REI expires |
| CO₂ enrichment | enrichment state from climate computer | gas-sensing tasks deferred; others unaffected |
| **Wound hygiene** | VPD / RH forecast from Section 5 sensors or climate computer | **cutting tasks only in windows with VPD above the agronomist-set threshold and assured post-cut drying** — fresh pruning and de-leafing wounds made at high night-time RH are a classic *Botrytis cinerea* / *Didymella* entry route. Night work is restricted to non-wounding tasks: scouting, imaging, measurement, mapping |
| **Quarantine** | open `quarantine_zone` rows | hard routing constraint: `no_entry`, or scheduled **last in sequence**. In Phase 1–2 this governs routing and transit order only, since nothing on the robot touches a plant; from Phase 3, a dedicated tool set applies and a `sterilise_tool` action is mandatory **between plants** inside a suspect zone, with method and dwell time logged |

The wound-hygiene constraint is written into the scheduler from day one but has nothing to bind in Phase 1 or Phase 2: with no arm and no cutting tool, the robot makes no wounds, so night hours in those phases are fully available for scouting, imaging, measurement and mapping. It becomes a real limit on usable robot-hours in **Phase 3**, when de-leafing, pruning and harvest cuts start.

Note the deliberate consequence: the 24×7 claim is about *labour-hour freedom*, not about doing every task at 03:00. Round-the-clock operation buys roughly 2.5–3× the task-hours of a single human shift. In Phase 1–2 that is all non-contact work and can run at any hour; from Phase 3 it splits into non-wounding work at night and wounding work in hygienic windows.

**Per-crop cadence constraints** are first-class scheduler inputs, not defaults. In Phase 1–2 they set how fresh the robot's information has to be — the imaging pass must reach a cucumber row before the human crew picks it, or the ripeness and fruit-load record is useless for the forecast. From Phase 3 the same numbers become the cadence the robot's own harvest and de-leafing visits have to hit:

| Crop | Harvest cadence | Notes |
|---|---|---|
| Cucumber | **daily** | fruit oversizes in 1–2 days; a missed day is a grade loss |
| Tomato (loose/truss, high-wire) | **every 2–3 days** | ripeness window is short; truss harvest is stricter than loose |
| Coloured capsicum | **weekly** (2× weekly at peak) | slow colour development |
| De-leaf / lowering support | weekly, tied to the client's lowering plan | wound-hygiene window applies |

**Event-driven interrupts.** Section 7 emits an event; the mission manager maps event type → task template → priority and either splices the task into the current row's remaining work or queues it with a deadline. The interrupt budget is capped at a configurable **20% of available robot-hours per rolling 24 h** (not "of a shift" — there are no shifts) so alert storms cannot destroy coverage. Suppression/dedupe windows (e.g. one `disease_suspect` per plant per 24 h) are mandatory: a 25,000-plant farm otherwise generates thousands of near-duplicate alerts.

### 8.5 Capacity arithmetic (what cadence one robot actually sustains)

Every cadence claim above and every storage figure below rests on these numbers, so they are stated explicitly. Assumptions: 1 ha high-wire tomato, ~2.5 plants/m² → ~25,000 plants; **one wheeled robot**; ~1.6 m row pitch → ~6,250 m of drivable path per hectare; ~100 row ends, i.e. ~100 row-head manoeuvres per full traverse at 45–60 s each on film or sand (no pivot-in-row), which is the wheeled platform's structural overhead and is carried explicitly below.

Two visit types must be distinguished, because conflating them is where unrealistic cadences come from:

- a **drive-by imaging pass** — the robot moves continuously at 0.2–0.4 m/s, RGB/stereo only, no stop, no arm: enough for detection, suspect flagging, fruit load and coverage age;
- a **deep per-plant visit** — the robot stops, takes the multi-pose capture set (RGB + depth + thermal + multispectral) and derives per-plant phenotyping metrics.

| Quantity | Assumption | Result |
|---|---|---|
| Available robot-hours/day | 24 h − charging (3 cycles × ~1.5 h, opportunity-charged at the single dock) − tool change/maintenance/blackout windows (~2.5 h) | **~17 robot-h/day → ~119 robot-h/week** |
| Drive-by imaging pass, whole farm | 6,250 m at 0.3 m/s ≈ 5.8 h + ~100 row-head manoeuvres ≈ 1.5 h | **~7–8 robot-h per full-farm pass → a daily pass is affordable (~45% of a day)** |
| Deep per-plant visit | 10 s/plant incl. inter-plant creep (8–12 s band) + row-head manoeuvres | 25,000 plants = **~71 robot-h per full deep pass** |
| Deep pass cadence | 71 h against 119 h/week | **a weekly deep pass alone is 60% of all capacity**; with a daily drive-by pass also running, the sustainable base cadence is a **full deep pass every 10–14 days** |
| Rotating deep sample | 10% = 2,500 plants × 10 s + manoeuvres ≈ 7.2 h; run every second day | **~25 robot-h/week = 21% of capacity**; each plant lands in the sample roughly every 20 days |
| Harvest visit (tomato, peak) — **Phase 3 only** | 25–40 s/plant-visit incl. 1–3 fruit at 60–90% per-attempt success | **~210 robot-h per full-farm harvest visit at 30 s** |
| Phase 1–2 budget (sensing only, no arm) | 119 − 52 (daily drive-by) − 36 (deep pass amortised over 14 days) = **~31 robot-h/week**, and nothing on the robot competes for it | funds the rotating 10% deep sample (~25 robot-h/week) with ~6 h/week of slack for interrupts; where a client wants it the other way round, the same hours tighten the full deep pass from 14 days toward **~10 days** instead of running the rotating sample |
| Phase 3 budget (arms fitted) | the same ~31 robot-h/week is what manipulation has to come out of — it is not new capacity | at 30 s/plant-visit and a 2–3 day harvest cadence (≈2.8 visits/plant/week), 31 h sustains **~1,300–1,500 plants ≈ 0.05–0.06 ha of robotic harvest and de-leafing**, not 1 ha; the rotating deep sample or the deep-pass cadence gives way to make room |

The interrupt budget (20% of robot-hours per rolling 24 h, 8.4) is drawn from the *same* 119 h, not added to it. The documented degradation order when interrupts approach the cap is: the manipulation block first once it exists in Phase 3, then the rotating deep sample, then the deep-pass cadence stretches from 14 days toward 21; the **daily drive-by pass is the last thing sacrificed**, because coverage age is what the disease case rests on.

This is the honest headline for Section 10's staging, and it is now phased:

- **Phase 1 (M0–M8), no arm.** At 1 ha, one robot delivers *complete* daily drive-by scouting coverage of every plant and *fortnightly* per-plant phenotyping of the whole farm, with a rotating 10% deep sample every second day on top. All of it is contact-free: imaging, depth, thermal, multispectral and the imaging-derived chlorophyll index. Where a leaf sample is needed, the robot flags and maps the plant and a staff member takes the sample. Every hand on the crop is still a human hand.
- **Phase 2 (to ~M19), still no arm.** The same robot-hours and the same cadences — what improves is the quality of what comes out of them: models retrained on the client's own seasons, fewer false alarms, committed recall, growth, yield and disease-risk forecasts, and climate and fertigation advice in approve-to-act mode. The capacity arithmetic above does not move in Phase 2, because nothing new consumes robot-hours; what moves is the **agronomist's** load, which is why the oversight ratio in 8.12 is a Phase 2 outcome and not a Phase 1 one.
- **Phase 3 (to ~M30–M36), arms fitted.** Manipulation starts drawing on the ~31 robot-h/week above, so at 1 ha one robot supports *demonstration-scale* robotic harvest, de-leafing and pruning on a defined block of **~1,300–1,500 plants**, with humans doing the rest of the manipulation. Full-hectare robotic harvest at a 2–3 day cadence needs ~583 robot-h/week — i.e. roughly **five robots at 30 s/plant-visit, or two at a cycle time under ~12 s/plant-visit**. Both are roadmap items beyond Phase 3, not commitments, and both are capacity, not capability.

**Cycle time scales with farm area, and we state it that way.** The drive-by pass is dominated by path length, which is linear in area: ~7–8 robot-h/ha. So one robot sustains a **daily** full-farm imaging pass up to ~1–1.5 ha; at 2 ha the honest claim is every second day; at 4–5 ha it is a 3–4 day cycle, and beyond that the scouting rotation stops being exhaustive and becomes **stratified and risk-weighted**: every plant still enters the cycle, but suspect neighbourhoods, young blocks, previously flagged rows and compartments downwind of an open quarantine zone are re-visited inside 24–48 h while clean, stable blocks stretch to the far end of the cycle. The cycle time per plant is a reported, monitored figure (`coverage age` in 8.7), not an assumption — if it drifts past the agronomist-set limit for a block, the scheduler raises it to P1 rather than letting coverage silently decay.

**What a second or third robot buys:** proportionally more robot-hours in exactly the same architecture — a shorter deep-pass cadence (weekly rather than fortnightly at 1 ha), a larger manipulation block once Phase 3 fits the arms, and headroom so an alert storm does not push coverage out. It does not unlock any task the single robot cannot do, and nothing in this section is conditional on having more than one.

**Consequence for growth tracking:** per-plant height/stem/truss curves are **fortnightly**, from the full deep pass. **Daily** figures are farm- and row-level — fruit load, suspect density and coverage from the drive-by pass, plus growth metrics from the rotating deep sample (each plant roughly every 20 days). The dashboard labels these differently (8.7) — we do not draw a daily per-plant growth curve from fortnightly data. Raising per-plant phenotyping to weekly or daily means re-planning robot-hours, battery cycles and storage (≈2× for weekly, ≈14× for daily) or adding a second robot; the lever exists and is scoped in Section 11, but it is not in the base plan.

### 8.6 APIs & integrations

- **Climate computer (Priva / Hoogendoorn / Ridder):** read-first via OPC-UA or Modbus TCP, or the climate computer's own SQL/CSV export. Phase 1 read-only (setpoints, measured climate, pipe temperature, screen/vent state, irrigation events). **Phase 2 stays read-only on the wire:** climate and fertigation recommendations are produced and delivered in approve-to-act mode — the agronomist or grower sees the proposed change with its reasoning and confidence, and makes it on the climate computer themselves, with their accept or reject recorded as a `decision` and fed back as a label. Machine **write-back of setpoints is Phase 3 only**, through a bounded, rate-limited, human-approved adapter with the climate computer retaining ultimate authority.
- **Fertigation (Netafim NetBeat / Hortimax):** a separate system class from climate — irrigation shots, EC/pH recipe, drain volume and EC.
- **Fallback assumption the client must confirm at survey:** many Indian polyhouses have **no** climate computer (manual vents, foggers, timer fertigation). In that case our fixed sensor network (Section 5) is the authoritative climate source, the pipe-temperature interlock comes from our own clamp sensors, and the climate-integration scope item drops out of Section 11 entirely. We will not design around a Priva that does not exist.
- **ERP / packhouse:** REST plus nightly batch for harvest lots, grades, rejects and labour hours. Odoo and SAP B1 over REST; **Tally Prime via an XML-over-HTTP / ODBC gateway** (Tally does not expose a REST API). Yield reconciliation — robot-counted vs packhouse-weighed — is the single most valuable integration for proving the system's agronomic performance.
- **Worker mobile app:** Flutter, offline-first SQLite, syncs over the farm LAN. Functions: task list, "robot flagged this plant" sampling workflows with photo + plant-tag scan — **the sampling path for Phases 1 and 2, where every leaf sample is taken by a staff member working from the robot's flag and map, the robot's own leaf-punch sampler arriving only in Phase 3** — manual observations, plant-identity confirmations, spray log, and confirm/reject of model suggestions (the training-label path, Section 6). **Conflict policy:** human confirmations are append-only facts and are never overwritten by a later sync or by a model; the server assigns authoritative ordering from a per-device monotonic sequence plus server receipt time; genuine contradictions (two agronomists disagreeing on one detection) are not auto-merged — they surface in the UI as an unresolved pair for the lead agronomist. Silent last-write-wins is explicitly forbidden, because it would corrupt labels.
- **Messaging, with a volume cap:** WhatsApp Business Cloud API (pre-approved templates) plus DLT-registered SMS fallback. These channels are **individually permissioned and volume-constrained in India** and template approval has lead time, so the notification service enforces per-channel rate limits and a monthly message allowance: digest-first, escalate only on severity and only to the on-duty person. Expected volumes: P0 0–2/day, P1 5–15/day, P2 one digest/day/recipient — ~60–100 messages/day across 4–6 recipients, capped at 4,000/month with an alert at 80% of the allowance. Recurring message volume, DLT registration and 4G data are scope items in Section 11.
- **Outbound:** REST + GraphQL read API and signed webhooks, so the client's own BI can use the data without our dashboards.

### 8.7 Dashboards

- **Farm map / heat-map:** per-row and per-plant overlays — ripe-fruit load, suspect density, growth-rate deviation, leaf-temp/VPD stress index, coverage age ("when was this plant last seen"), **open quarantine zones**.
- **Per-plant timeline:** image strip, measurements with uncertainty bands, every action (with the tool used), every decision and outcome, placement history across lowering cycles. Target load **<2 s at 25,000 plants × 12 months**, verified by the acceptance test in 8.11.
- **Growth & forecast:** *fortnightly* per-plant head advance, stem diameter and truss appearance rate from the full deep pass; *daily* row- and farm-level fruit load and suspect density from the drive-by pass, and row/farm growth from the rotating deep sample, labelled as sample-derived with its n; 1–3 week harvest forecast with prediction intervals against the agronomist's target bandwidth. Every curve carries a **model-generation band** and a marker at each `inference_run`, and a curve will not silently mix two phenotyping model versions — the phenotyping model is frozen for a crop cycle and a mid-season change triggers a recorded backfill (8.9) before the chart switches.
- **Operations:** robot status (and a fleet view where more than one unit is deployed), cycle times split into in-row, row-head manoeuvre, stabiliser-deploy and dock time, wheel-slip and traction events by surface tag, interrupt budget consumption, scouting cycle time against its agronomist-set limit, capture-quality and re-capture rates, alert queue, model-version banner on every inferred figure. The **manipulation panels** — per-attempt success and abstain rates, damage flags, tool-change and sterilisation counts, irreversible-action cap usage — are built with the rest but stay empty until **Phase 3**, and the dashboard says so rather than showing a zero that looks like a failure.
- Grafana for ops/telemetry; a purpose-built React app for agronomy views; one SSO/RBAC layer.

### 8.8 Security, identity & observability

**Device identity.** Per-robot and per-gateway X.509 from a farm-scoped intermediate CA; private keys in a secure element (ATECC608B / NXP SE050; Jetson fuse-backed keystore on the compute module). mTLS for MQTT and all gRPC. **Certificate lifetime 12 months with a 30-day rotation window**: short-lived certs plus automated rotation cannot be reconciled with a device that may be offline, and an expired cert on a robot in the middle of a row is a self-inflicted outage. A documented manual rotation path exists (signed bundle applied at the dock over USB/2.5 GbE).

**Revocation is local.** CRL/OCSP are not viable on an air-gapped site, and "revoked centrally" does not propagate to an on-prem broker with no internet. Authorisation is an **allowlist/denylist in the EMQX authz source backed by PostgreSQL**: a stolen or decommissioned unit is denied by the local broker immediately, with cloud revocation as a secondary, eventually-consistent control.

**OTA.** Bundles (containers, ROS packages, model artefacts, MCU firmware) signed with Ed25519, keys in HSM/KMS; A/B partitions with automatic rollback on health-check failure; staged rollout 1 canary robot → 25% of the installed base → all units. Safety-controller program changes require physical presence, a signed release note and a re-validation record — they are never shipped OTA.

**Access control & audit.** RBAC: `viewer`, `agronomist`, `grower_manager`, `robot_operator`, `admin`, `vendor_support` (time-boxed break-glass, fully logged). Any change to an auto-acting rule needs `agronomist` + `grower_manager`. Hash-chained append-only audit log for config, threshold edits, model deployments, manual overrides and exports; retained 3 years.

**Data ownership.** Client owns all farm data, plant records, labels and derived agronomic models; our licence covers anonymised aggregate model improvement only, revocable, opt-out. Primary storage on-premise, cloud copies in `ap-south-1`, encryption at rest with a customer-managed key. DPDP Act 2023: worker-identifiable data minimised, automatic face blurring on any image leaving the farm, full export (Parquet + media + schema) on demand and on exit.

**Observability — push, not scrape.** A Prometheus server cannot reach a roaming or docked-and-asleep robot, so robot health is **pushed**: OTel/remote-write or an MQTT→Prometheus bridge, with a heartbeat on the retained `state/health` topic and the broker's **LWT as the stalled-robot trigger**. Scraping is kept for the fixed edge workloads only. Robot telemetry is explicitly tiered: ~40 signals at 10 Hz (motor currents, joint load, pose), ~200 at 1 Hz (temperatures, frame rates, inference latency, spool backlog, RSSI), ~260 at 0.1 Hz (SoH, cycle counters, calibration drift) ≈ 626 values/s ≈ **1.3–1.6 GB/day/robot** batched Protobuf, downsampled to ~150 MB/day for retention. Loki for logs; OTel traces spanning event → decision → task → action, so a bad cut traces to the exact model version and input frame. A rosbag2 ring (last 10 min, all sensor topics) is frozen and uploaded on any safety stop or above-threshold grasp failure.

**Connectivity engineering.** A wet, dense canopy is a hostile RF environment; water-filled leaves attenuate 5 GHz heavily. Plan for 1 ha: **8–12 Wi-Fi 6 APs**, mounted on the centre path and head-house at 3.5–4 m, spaced 25–30 m, with directional coverage down the rows. 5 GHz / 80 MHz carries data; 2.4 GHz is management and fallback only (longer range, but a shared, noisy band). Targets at the worst row mid-point with a full canopy: **RSSI ≥ −65 dBm, SNR ≥ 25 dB, sustained uplink ≥ 80 Mbps, loss < 0.5%, 802.11r/k/v roam < 150 ms** with no mid-row task abort on roam. These are verified by an as-built RF survey at full canopy, not at planting. Fallback on AP failure is a second AP/SSID on an independent switch port and, where the client prefers, on-site private LTE — never public 4G into the on-prem broker.

**SLOs we will commit to in the pilot** (Section 10 defines measurement):

| SLO | Target | Condition |
|---|---|---|
| Edge platform availability | **99.5% monthly** *if* the site has a DG set or a 4–6 h battery behind the cabinet; otherwise **99.0%** with a documented degraded mode | stated power dependency; a 30-min UPS does not survive Indian multi-hour cuts |
| Committed-record durability | **zero loss of committed records**; **p99.9 durability for spooled records once fsync'd** | the split between committed and spooled records is deliberate: NVMe wear, SQLite corruption on a hard cut and a dropped robot are real |
| Loss visibility | nightly **reconciliation report** flags every sequence gap by producer, with a measured loss budget | this, not a zero claim, is what is auditable |
| Event ingest → decision | p95 < 5 s | |
| Alert delivery | p95 < 60 s | within message budget |
| Stalled-robot detection | < 2 min via LWT + heartbeat | |
| Degraded mode | the robot completes the current leased row and parks; no new destructive tasks | see 8.10 |

### 8.9 Storage volumes, retention & schema/model evolution

Per-capture payload for a **deep per-plant visit** (this is where "7 MB/plant" comes from): 4 × 5 MP RGB JPEG q90 ≈ 4 × 1.2 MB = 4.8 MB; depth 16-bit PNG (1280×720) ≈ 0.9 MB; thermal (Boson 640, 16-bit) ≈ 0.1 MB; 5-band multispectral (1.2 MP, 12-bit) ≈ 0.9 MB → **≈ 6.7 MB/plant**. A **drive-by imaging pass** is much lighter — ~2 RGB views plus a sampled stereo-depth frame per plant, captured in motion ≈ **1.8 MB/plant**. Action clip: 2 s stereo, 15 fps, H.265 ≈ **8 MB**.

Volumes follow the single-robot cadence in 8.5: daily drive-by pass, full deep pass every 14 days, rotating 10% deep sample every second day, and — **from Phase 3 only, once the arms are fitted** — ~1,000 manipulation actions/day (≈4.4 manipulation-h/day at ~15 s/action). The table below is therefore the **Phase 3** steady state; in Phases 1 and 2 the action-clip row is zero and everything else is unchanged, because the imaging and measurement cadence is the same in all three phases.

| Stream | Raw rate | Kept after edge triage | Annual kept (per ha) |
|---|---|---|---|
| Daily drive-by imaging pass | 25,000 × 1.8 MB ≈ **45 GB/day** | 0.2 MB/plant (crops around detections, thumbnails, fruit-load and coverage metrics) ≈ 5 GB/day | **~1.5 TB** (300 productive days) |
| Full deep per-plant pass, every 14 days | 25,000 × 6.7 MB ≈ **167 GB/pass**, ≈ 12 GB/day amortised | 1.2 MB/plant (crops, masks, thumbnails, metrics) ≈ 30 GB/pass | **~0.63 TB** (~21 passes) |
| Rotating 10% deep sample, every 2nd day | 2,500 × 6.7 MB ≈ 17 GB/run | ~3 GB/run | **~0.45 TB** (~150 runs) |
| Flagged / suspect plants | — | full 6.7 MB set, held to lab outcome; 1–3% of plants | **~0.18 TB** |
| Action clips (~1,000 actions/day) — **Phase 3 only; zero in Phases 1–2** | 8 GB/day | **all failures + 2% success sample.** At the per-attempt success rates we concede (Section 6): **25% failure in the first year of arm operation** → 250 clips = 2 GB + 0.12 GB sample ≈ **2.1 GB/day**; **12% once the tools mature** → ≈ **1.1 GB/day**. Band **~1–2.5 GB/day** | **0.63 TB (first arm year) → 0.33 TB (mature)** |
| Robot telemetry | 1.3–1.6 GB/day/robot | 1 s downsample ≈ 150 MB/day/robot; full rate kept 7 days | **~0.05 TB** |
| Fixed IoT env (~200 points, 1/min) | ~100 MB/month | all, Timescale-compressed ~10–20× | **~0.25 GB** |
| Derived measurements, tasks, decisions, audit | small | all | **< 5 GB** |

**Reconciliation of the headline.** These rows sum to **≈ 2.8 TB/year/ha through Phases 1 and 2** (no action clips, because there is no arm), **≈ 3.5 TB/year/ha in the first year of Phase 3** and **≈ 3.2 TB/year/ha once the tools mature**, for the one-robot base cadence. **We size the platform for 6 TB/year/ha from day one**, as the with-headroom planning figure, and Section 11 uses the sized number, not the steady-state one: the headroom is deliberate, because it is what absorbs the step into Phase 3 with no storage change, plus a second robot (telemetry and, in Phase 3, manipulation clips roughly double), a weekly instead of fortnightly deep pass (+0.6 TB/year), or a client who wants raw media held longer. Cold-cloud push is ~1–1.5 TB/year/ha (curated media + all records).

**Retention tiers.** **Hot** on the 4 TB edge NVMe, defined precisely: 30 days of *triaged* media (~10.7 GB/day ≈ 0.32 TB) + **7 days of raw** (7 drive-by passes 315 GB + one deep pass 167 GB + 3 rotating samples 51 GB + 7 days of action clips 56 GB, the last applying from Phase 3 only ≈ 0.59 TB) + databases and indexes (~0.3 TB) ≈ **1.2 TB, against 4 TB** — 30 days of *raw* drive-by media alone would be ~1.35 TB and is deliberately not kept hot. **Warm** 12 months on cabinet RAID HDD/NAS (derived + curated media, compressed Timescale chunks). **Cold** 5 years in cloud object storage (Glacier-class) for curated media, all measurements and all decision/audit records — note that Glacier *retrieval* of a 5-year archive someone will eventually read is a non-trivial operation with its own latency and volume implications, and is listed in Section 11. **Gold**: training sets and lab-confirmed disease imagery retained indefinitely with dataset version hashes.

**On-robot spool sizing.** The robot generates ~4–6 GB/h raw while working (~70–100 GB/day across drive-by, deep and action capture). A 2 TB usable NVMe spool covers **~20–28 days of untriaged raw** or well over two months of triaged upload payload — against a worst credible LAN outage of 24–48 h (AP failure plus spare-AP deployment) plus one docking cycle. Bulk media moves at the dock over 2.5 GbE, not over Wi-Fi.

**Backup, DR and RPO/RTO.** The whole digital twin currently sits on one node and one NVMe; that is addressed explicitly, not deferred.

| Control | Detail |
|---|---|
| Postgres/Timescale | continuous WAL archiving (pgBackRest) + nightly logical dumps to a **second on-site disk** and to cloud |
| MinIO | versioning on, site-to-cloud replication for non-curated originals (not only curated batches) |
| **RPO** | **15 min for records, 24 h for media** |
| **RTO** | **4 h to a cold-spare mini-PC** (no GPU) able to run registry + scheduler + broker + app sync in degraded mode — the robot keeps scouting and non-destructive work; heavy re-inference waits |
| Verification | a **documented restore drill during the pilot** (Section 10 KPI): kill the primary, restore to the spare, prove the robot resumes, publish the measured RTO |

**Schema & model evolution across a 10-month cycle.** Protobuf registry is backward-compatible-only; DB migrations are forward-only with expand/contract. Every measurement and classification carries `model_version` and `inference_run_id`. A mid-season model change does **not** retroactively alter history: the new version is deployed, then a **recorded backfill** re-infers the affected scope from archived media as a new `inference_run` with `supersedes` links, and dashboards either pin a generation or show a version-change marker — never silently splice two generations into one growth curve. Where media was triaged away and backfill is impossible, the gap is labelled as such in the UI rather than interpolated.

### 8.10 Software failure-mode catalogue

| Failure | Robot/system behaviour |
|---|---|
| Edge broker down mid-task | Robot completes the **current atomic action** only, then finishes non-destructive work in its leased row from the locally cached task bundle, spools everything, and parks at row end or dock. No new irreversible task starts without a live lease renewal. |
| Task lease expires with the arm in the canopy — **Phase 3** | The arm executes its pre-planned **retract path** (Pilz LIN, no planning needed), stows, the mast lowers and the stabiliser legs retract in that order, and the robot holds position; the mission manager must not reassign the row until the robot reports `arm_stowed` *and* `legs_retracted`. Lease TTL is set longer than the worst-case single-action duration plus retract, mast-down and leg-retract time. |
| Registry and physical plant disagree after lowering | Robot abstains from destructive actions on the ambiguous plants, continues imaging, writes a low-confidence `plant_placement` candidate, and raises a `plant_identity_conflict` event to the worker app. |
| Quarantine state disagrees with the robot's cached copy (or between two units, where a second is deployed) | Quarantine is resolved by a single writer (Farm Brain) and distributed as a **retained** topic; on any version mismatch the robot adopts the **most restrictive** state and stops, until the retained value is re-read. Fail-closed, never fail-open. |
| Traction loss: wheel slip, sinking into loose sand or a wet patch, or a tyre spinning on film | Slip ratio (wheel odometry vs LiDAR/VIO) over threshold stops drive within the current command cycle before the tyres dig in or tear film; the robot attempts a bounded straight-line extraction at reduced torque in the direction it came from, never a pivot. On failure it declares `immobilised`, stows the arm, lowers the mast, holds the row lease, keeps imaging what it can see, and raises a P0 recovery event with its pose, the surface tag and the last 10 min of rosbag. The segment is written back to the farm map as degraded, so the planner avoids it and it appears on the levelling/compaction list. |
| Localisation quality degrades (dust, fog on the LiDAR, missing or obscured row-end marker) | Localisation covariance over threshold → in-row row-following continues on LiDAR/stereo only while plant-ID tags keep confirming identity; without an absolute fix inside a configured distance the robot stops at the row end rather than entering the next row, flags the missing/obscured marker as a maintenance task, and destructive actions are blocked because plant identity cannot be asserted. |
| Lab result arrives after the robot already worked the zone | **Phase 1–2:** nothing of ours touched the plants, so the chain traced is the visit and transit order plus the staff sampling log, and the affected plants are re-flagged for a staff resample. **Phase 3:** the contact chain is queried from `action.tool_id` + `tool_sterilisation_event` to produce the exact ordered list of plants that tool touched after the suspect plant; those plants are auto-flagged for sampling and the tool is quarantined. |
| Model confidence collapses (sensor fouling, lens condensation) | Abstain-rate monitor trips, the robot drops to its most reliable sensing only, requests a lens-clean task, and alerts ops. In Phase 1–2 the consequence is that measurements are published with raised uncertainty or withheld, and no advice is issued from them; from Phase 3, degraded models are never allowed to keep cutting. |
| Clock unresolved after power cut (`rtc_only`) | Observations are published with `clock_quality = rtc_only` and quarantined from training sets until the offset is reconciled; destructive scheduling that depends on windows (REI, VPD) is blocked. |
| NVMe nearing capacity or wear threshold | Triage tightens automatically (success-sample rate → 0, raw retention → 24 h), then the robot refuses new capture-heavy tasks and alerts before any data is dropped silently. |

### 8.11 Acceptance tests for this section

Without these the SLOs above are unauditable. Each is run with the client's engineer present. **A1–A7, A9 and A10 are run in the Phase 1 pilot**, since they test the platform, the records, the network and the biosecurity trace, none of which needs an arm. **A8 is a Phase 3 gate**: it is run off-crop and then on the test bay during Phase 2 as part of readying the tools, and must pass on the farm before any cutting task is allowed to go live.

| # | Test | Pass criterion |
|---|---|---|
| A1 | **Offline-first (site-to-cloud):** pull the WAN for 7 consecutive days | all plant-affecting loops, dashboards, scheduling and alerting continue; nothing in the scouting and measurement cadence degrades — nor, from Phase 3, in the harvest cadence; full catch-up on reconnect with no duplicate records |
| A2 | **Robot-to-edge outage:** power down the primary AP for 24 h | the robot continues on the fallback AP/SSID, or completes and parks per 8.10; spool backlog clears within one docking cycle |
| A3 | **Committed-record loss:** hard-power-cut a robot mid-row 20 times | reconciliation report shows zero loss of committed records and accounts for every sequence gap; no SQLite corruption requiring manual repair |
| A4 | **Per-plant timeline performance:** 25,000 plants × 12 months of synthetic-plus-real data | p95 page load < 2 s; p95 API < 500 ms |
| A5 | **OTA rollback:** deploy a deliberately failing bundle to the canary | automatic rollback within 10 min, no loss of a working robot, event logged |
| A6 | **DR restore drill:** destroy the primary edge node | registry + scheduler + broker running on the cold spare within the stated 4 h RTO; data loss within the 15 min / 24 h RPO |
| A7 | **Biosecurity trace-back:** inject a simulated lab-confirmed ToBRFV result | the visit/transit and staff-sampling chain returns the correct ordered plant list within 60 s and quarantine routing takes effect on the next dispatch cycle (Phase 1); re-run in Phase 3 with the tool-contact chain, where sterilisation actions must also appear in the task queue |
| A8 | **Pre-commit gating (Phase 3 gate):** present 100 adversarial/occluded cut targets | abstain rate meets target; zero cuts executed without a second confirming view; daily irreversible-action cap enforced |
| A9 | **Time sync:** measure edge-to-robot offset over 72 h incl. a power cut | < 10 ms when `ntp_locked`; `clock_quality` correctly degrades and recovers |
| A10 | **RF as-built survey at full canopy** | 8.8 targets met at every row mid-point; no mid-row task abort across 200 roams |

### 8.12 Human-in-the-loop operating load and stack dependencies (handover to Sections 10 and 11)

This is an operations commitment, not just software, and the client's management should see it as such. Commercial figures will be provided separately on request.

- **Labelling / review queue, and how it changes by phase.** At 1–3% of 25,000 plants flagged weekly, **250–750 reviews/week**. In a keyboard-driven triage UI with pre-ranked, pre-cropped candidates we measure 8–15 s/review → **~20–30 min/day typical, hard target under 60 min/day of agronomist time**. The queue degrades gracefully: unreviewed items age out into a sampled backlog rather than blocking the pipeline. This is an explicit ask on the client in Section 11.
  - **Phase 1** is the heaviest, and deliberately so: on top of the triage queue the agronomist labels images, authors the rule set, approves or rejects the event engine's recommendations while it runs in advise mode, and calibrates the imaging-derived chlorophyll index against their own handheld meter. Expect the upper end of the band, plus the agronomist time Section 10 books for rule authoring and for the staff-sampling workflow the robot's flags trigger.
  - **Phase 2** is where that load falls per unit area. Models retrained on the client's own seasons cut the false-alarm rate, the committed-recall figure replaces guesswork, and the agronomist stops looking at plants the AI is confident about and reviews only flagged ones plus a small audit sample. This is what the **"one agronomist oversees 100+ acres (≈40 ha)"** outcome rests on, and it is stated as a target measured in the pilot and scale-up, not as an already-proven number: at that area the farm runs more robots or a longer visit cycle, so the agronomist's review volume, not the robot's hours, is the quantity being scaled. The labour released in Phase 2 is **scouting, recording and decision time** — not hands-on crop work, which is still done by people in Phase 2.
  - **Phase 3** adds a different kind of load, not more of the same: per-task sign-off while each tool passes its safety and plant-damage gate, review of damage-flagged actions and abstentions, and the tool-sterilisation records. It is bounded by the daily irreversible-action cap, and it falls as each task type clears its gate.
- **Day-to-day ownership:** one nominated farm IT/maintenance person owns the cabinet (UPS state, inlet temperature, disk alerts, monthly restore-drill checklist, ~2–3 h/week). We own the stack remotely.
- **On-call and support hours:** our rotation covers P0/P1 within a stated response window during the pilot; break-glass `vendor_support` access is time-boxed and logged. Exact hours and escalation path are a contractual item in Section 11.
- **Software/stack dependencies handed to Section 11** (listed here so none is forgotten): EMQX tier (open-source vs Enterprise authz/clustering), Grafana licensing if beyond OSS, Odoo/ERP connector licences, cloud storage + **egress and Glacier retrieval** for a 5-year archive, WhatsApp utility-template and DLT SMS message volumes, 4G/Starlink data for site-to-cloud, the **IP55 cooled cabinet**, UPS, and the DG-set-or-4–6 h-battery dependency that the 99.5% availability SLO is conditioned on.




## 9. Safety, biosecurity, reliability & 24x7 operations

This section defines how the system is made safe for people, safe for the crop, and dependable enough to run with no one in the house at night. Everything below is engineering intent for the build as a whole. Numbers labelled **[est]** are our engineering estimates and are to be replaced by measured values; items marked **[legal review]** must be confirmed with your compliance counsel and, where stated, an accredited test house before the move to unattended operation. Section 10 carries the acceptance tests that gate each stage.

**What is in scope when — read the whole section against this.** The safety, biosecurity and reliability design is written once, for the finished machine, because the architecture has to carry the end state from day one. But the hazards are not all present from day one, and we are explicit about that rather than letting the reader assume a pilot robot with blades on it:

| Phase | What the robot physically does | Which parts of section 9 are live |
|---|---|---|
| **Phase 1 (M0–M8) — see and learn** | Drives the farm and images and measures every plant. **No arms, no tools, no plant contact of any kind.** Camera mast, RGB-D, thermal, multispectral, LiDAR navigation, mast micro-climate sensors, plus the fixed bay sensors. Leaf samples for the lab are taken **by your staff, guided by the robot's flags** — the robot maps and flags, it does not sample | Mobility and stability (9.1 SF-1, SF-3, SF-5, SF-6, SF-7, SF-8), the whole speed/separation and aisle-occupancy model (9.2), the substrate/water and insect-vector biosecurity modes and the wheel-wash and zone-order rules (9.4), environment, wash envelope, thermal, site infrastructure, availability, spares and recovery (9.6), cyber and the actuation envelope (9.7), the operating model and staffing (9.8), and the conformity evidence that gates unattended night running (9.9) |
| **Phase 2 (to ~M19) — sharper AI** | Same machine, same contact-free sensing. The change is in the models: retrained on your own seasons, committed recall, forecasts, climate and fertigation advice in approve-to-act mode, and one agronomist overseeing a far larger area. Arms, end-effectors and the tool-sterilisation protocol are **developed and tested off-crop or in a dedicated test bay**, not on the production crop | As Phase 1, plus the write-authority limits in 9.7 doing real work (approve-to-act advice is the live path), plus the off-crop validation that builds the Phase 3 evidence: blade-sterilisation efficacy, food-contact residue, tool-changer and cut-accuracy testing |
| **Phase 3 (to ~M30–M36) — hands** | Two arms, tool changer and the full tool set: de-leafing and side-shoot/truss pruning, selective harvest, leaf-clip contact sensor, stem calliper, micro-sprayer, pollination head, leaf-punch lab sampler, sterilisation station | Everything above **plus** the manipulation domain (9.1 SF-2, SF-4), the crop-actuation rules in 9.2, the wounding-window interlocks (9.3), sap- and tool-borne biosecurity and per-plant blade hygiene (9.4, 9.4.1), food-contact hygiene (9.4.2) and spray safety (9.5). Each task goes live only after its own safety and plant-damage gate passes |

Where a rule below concerns an arm, a blade, a gripper, a cut, a wound, a spray or a robot-taken sample, it is a **Phase 3** rule, and it is specified now so that the Phase 1 machine is built with the interlocks, wiring, zone model and evidence trail already in place. Nothing in Phase 1 or Phase 2 touches a plant.

### 9.1 Functional safety concept

The robot is a **free-ranging wheeled machine** — a tyred 4-wheel-drive skid-steer base, not a guided one — carrying a sensing mast in Phase 1 and 2, and powered arms and cutting tools on that mast from Phase 3, operating in a structure that contains people, water and high humidity. That it is unguided matters for safety and we say so up front: nothing mechanical constrains where it can go, its stopping distance is set by tyre grip on whatever surface it is standing on, and it can tip. We treat it as three interlocked safety domains — **mobility** (an AMR under ISO 3691-4, on unprepared indoor terrain), **stability of the wheeled base and mast** (9.1, SF-8) and **manipulation** (arms under ISO 10218 / ISO/TS 15066) — plus a fourth domain that most systems omit: **actuation authority over the crop** (9.7).

**Which domains are live when.** In Phase 1 and Phase 2 the live domains are mobility, stability and actuation authority over the crop: a machine with no arm is still a 0.75 m wide powered vehicle sharing 0.8–1.6 m aisles with people, still able to tip with a raised mast, and still able to propose a climate or fertigation setpoint that could damage the crop. The manipulation domain becomes live in Phase 3. We design and certify the mobility and stability domains against the end-state machine — the mast, arm mass and reach envelope of the Phase 3 build — so that fitting the arms later does not reopen the mobility case.

| Domain | Standards we design against | Notes |
|---|---|---|
| Industrial / collaborative arms | ISO 10218-1/-2 (2025 revision), ISO/TS 15066 | Power-and-force-limited motion only in assist modes; cutting work only in robot-exclusive state. **Phase 3** — no arm is fitted before then, and the conformity work against these standards is done during Phase 2 on the off-crop test rig |
| Driverless industrial trucks / AMRs | ISO 3691-4 | Protective fields, speed vs. stopping distance, manual modes, test body |
| Positioning of protective equipment | **ISO 13855** | Basis of the field-depth calculation in 9.2 — the whole zone model derives from it |
| Emergency stop | **ISO 13850** | Stop categories, actuator type, reset behaviour, span of control |
| Safety-related control systems | ISO 13849-1/-2; **IEC 62061** for the programmable logic | PL per function from Annex A (S/F/P), not a blanket number — see table below |
| Electrical equipment of machines | IEC 60204-1 | Stop categories, disconnect means, bonding. (IEC 60204-33 is semiconductor-fab equipment and does **not** apply.) |
| Agricultural autonomy | ISO 18497 series | Risk framing for "highly automated agricultural machinery", person/obstacle detection expectations |
| Lasers / optical sources | IEC 60825-1 Class 1 for all LiDAR and structured-light projectors | Staff will be within 1-2 m of the unit |
| Battery / pack | **IEC 62133-2** (cells), **IEC 62619** (industrial lithium systems), **UN 38.3** (transport); IEC 63056 cell-level where applicable | AIS-156 is an Indian automotive L/M/N-category EV standard and does **not** apply to an industrial AMR pack |
| EMC / radio | CISPR 11/12 class A, India WPC/ETA approval for Wi-Fi/LoRa/5G modules **[legal review]** | Pre-certified modules only |
| Industrial cyber security | IEC 62443-3-3 / -4-2, zones and conduits | Segmentation from the climate computer, 9.7 |

**Performance level per safety function.** PL is determined per function per ISO 13849-1 Annex A from severity (S), frequency/duration of exposure (F) and possibility of avoidance (P). We do not claim a single blanket level.

**Phase 1 ships SF-1, SF-3, SF-5, SF-6, SF-7 and SF-8** — the vehicle, stability, battery, link, mode and stop functions. **SF-2 (arm safe-limited speed and separation) and SF-4 (blade de-energise and isolate) are Phase 3 functions**; their logic, wiring, safe inputs and reserved PLC channels are nonetheless built into the Phase 1 safety architecture and left unpopulated, and SF-3 and SF-7 are written now with their Phase 3 behaviour so that the e-stop chain and the teleop mode do not have to be re-validated when arms arrive. In Phase 1 and Phase 2 the blade rows of SF-3 and SF-7 are satisfied trivially: there is no blade on the machine. The references below to the arm retracting or the tool guard closing likewise take effect in Phase 3; in the earlier phases the equivalent action is to stow the mast.

| SF | Function | S/F/P | Target | Sensor | Logic | Actuator / stop category |
|---|---|---|---|---|---|---|
| SF-1 | Protective stop on person in travel path | S2/F2/P2 | PL d, Cat 3 | 2x safety 2D LiDAR (SICK microScan3/nanoScan3, Pilz PSENscan) | Safety PLC (Pilz PNOZmulti 2 / SICK Flexi Soft) | **Stop Category 1 on traction** — safe controlled deceleration, then STO; brake drop (Cat 0) on any fault in the deceleration monitor |
| SF-2 | Safe-limited speed / separation for arms | S2/F2/P2 | PL d, Cat 3 | Safety field + safe encoder feedback (SLS) | Safety PLC + arm safety controller | Arm SLS ≤ 250 mm/s TCP, then Cat 1 stop |
| SF-3 | Emergency stop | S2/F2/P2 | PL d, Cat 3 | Mushroom actuators (4 corners), rated wireless e-stop, ops-centre stop as *additional* | Hard-wired safety relay chain | Cat 1 on arms and traction, **Cat 0 on blades** |
| SF-4 | Blade / cutter de-energise and isolate | S2/F1/P2 | PL d, Cat 3 | Tool-presence + tool-changer interlock, dual-channel blade state | Safety PLC | Pneumatic dump valve + blade brake + mechanical guard close |
| SF-5 | Battery overcurrent / thermal protection | S2/F1/P2 | **PL d, Cat 3** | BMS channel **plus an independent cell-temperature monitor** (separate MCU, separate harness) | Two-channel: BMS + independent comparator | Hard-wired trip of the main contactor from **either** channel; the BMS is not both sensor and sole logic |
| SF-6 | Loss-of-link safe halt | S1/F2/P1 | PL c | **Heartbeat terminated in the safety PLC's own channel** (discrete pulse line from the vehicle controller); ROS 2 is *not* the sensing channel of a rated function | Safety PLC | Cat 1 stop, brakes applied, arms hold |
| SF-7 | Teleop mode constraints (9.6) | S2/F1/P2 | PL d for tool isolation, PL c for speed/latency watchdog | Mode select key + latency watchdog in the PLC | Safety PLC | Blades mechanically isolated for the whole session; Cat 1 stop on watchdog expiry |
| SF-8 | Stability envelope of the wheeled base: mast height vs. motion, outrigger state, slope and arm reach | S2/F2/P2 | PL d, Cat 3 | Safe mast-height encoder, four outrigger deploy/load switches, dual-channel IMU inclinometer | Safety PLC | Traction inhibited above the mast travel limit (~1.5 m) except monitored creep; mast lift inhibited unless all four stabiliser legs are deployed and loaded and chassis tilt is inside the levelled window; Cat 1 stop + arm retract on tilt or outrigger-load loss |

**Human detection — three layers, one of them rated.**

1. **Safety-rated 2D LiDAR**, front and rear, scan plane at 120-150 mm. This is the only layer that carries the rating and the only one the protective stop depends on.
2. **3D volumetric occupancy** (OAK-D Pro / RealSense D435 + person model, plus a voxel occupancy map) for early slowdown, overhead-reach detection the 2D plane misses, and the crouched/leaning case. Temperature-independent.
3. **mmWave presence / vital-sign radar** (60 GHz, e.g. TI IWR6843-class) for the **stationary or prone person** who neither moves nor contrasts thermally. This case is covered by radar, not by thermal.
4. **Thermal** (prefer **FLIR Boson 320/640 with radiometry**, NETD ≤ 50 mK, over Lepton 3.5) as a supporting layer only. Honest limitation: in a 30-45 °C house, clothed skin surface sits at roughly 33-36 °C, sun-warmed structure can exceed it and transpiring foliage is cooler than both, so apparent ΔT collapses or inverts. The detector needs ≥ 2.5 K apparent ΔT **[est]**; above about 32 °C ambient thermal is unreliable and we do not lean on it. We claim no recall figure for this layer until it is measured: recall is a **design goal measured across an ambient sweep** (20/30/40/45 °C, wet and dry crop, standing / crouched / prone subjects, 10 subjects, reported as recall with CI) in the section 10 test plan.

**Scanner mounting geometry and nuisance trips.** On a wheeled base the scan plane at 120-150 mm sees grow-bag and cocopeat slab edges, drip laterals and hoses crossing the path, film folds and ground-cover wrinkles, row-end posts, gutter legs, dropped fruit, hanging leaves, loose sand ridges and standing-water reflections — and, because the chassis pitches and rolls on soft and uneven ground instead of being held at a fixed height by a guideway, the plane itself moves: a few degrees of pitch over a 4 m look-ahead is tens of centimetres of plane height. The mounting therefore has to tolerate that. Deliverable before design freeze: a **bay cross-section drawing** (D-SAF-002) giving nominal plane height **with its tolerance band under the worst-case pitch/roll and tyre-deflection case**, static-structure blanking windows referenced to the row and post pitch, field shape per path/aisle type **and per surface class**, the declared **ISO 3691-4 test body** (70 mm diameter x 400 mm cylinder) with measured detection result **on each surface class including loose sand and reflective plastic film**, and a separately reported prone-person result (the standard test body does not cover it — we state this rather than imply coverage). Blanking is **not** allowed to be used to suppress ground returns caused by pitch; instead the plane is referenced to the chassis with an IMU-compensated field selection, and a persistent ground return is treated as a fault, not as noise. We commit to a **measured nuisance-trip rate in a reference bay, per surface class**, as an acceptance figure, not an assumed one. On a scanner **contamination fault during unattended running** the robot executes a Cat 1 stop, parks at the nearest headland if it can reach one on the contaminated-but-degraded channel, and waits for the morning crew. That is an availability cost and we count it in 9.4 rather than hiding it.

**Stability is a safety function on a wheeled machine (SF-8).** A track-guided machine cannot tip sideways; a tyred skid-steer base with a mast reaching 0.3-4 m working height can. The concept: batteries and the heaviest assemblies mounted lowest, a wide wheel stance, and a hard rule that the machine **drives only with the mast below its travel limit**, with anything above that requiring the robot to stop, deploy its four electric stabiliser legs, level the chassis against the IMU and unload the tyres before the mast rises. Tip-over is evaluated for the worst case of full arm extension at full reach, maximum mast height, the steepest permitted slope, one wheel or one leg on soft or subsiding ground, and the dynamic case of an emergency stop with the mast at the travel limit; the resulting envelope is enforced by the interlocks in the row above and validated by a physical stability test in section 10, not by calculation alone.

### 9.2 Speed, separation and aisle occupancy

**Field depth is calculated, not asserted.** Per ISO 13855 / ISO 3691-4:

S = v·(t_scan + t_logic + t_brake_eng) + v²/(2a) + Z_s + Z_r + C_g + C_f

with pilot design values: t_scan = 0.08 s (2 scans at 25 Hz), t_logic = 0.06 s (PLC + CAN), t_brake_eng = 0.15 s, a = 1.0 m/s² (worst case: loaded, **and traction-limited rather than brake-limited** — on wet plastic ground cover or loose sand the tyres break away long before the electromagnetic/regen brakes do, so this is a surface figure, not a brake figure), Z_s = 0.05 m + 10% of braking distance (brake wear/temperature **plus tyre-to-surface variation**), Z_r = 0.09 m (scanner measurement tolerance at low reflectivity), C_g = 0.15 m (ground-clearance/foot allowance), C_f = 0.05 m (surface unevenness, hose and drip-lateral crossings, film folds).

| Speed step v (m/s) | Latency term (m) | Braking v²/2a (m) | Z_s (m) | Z_r + C_g + C_f (m) | **Required field S (m)** | Where this speed is permitted |
|---|---|---|---|---|---|---|
| 1.5 | 0.44 | 1.13 | 0.16 | 0.29 | **2.02** | **Not permitted. Platform speed is capped at 1.0 m/s on the main path and 0.3 m/s in every crop aisle, per §2.15 and §3.7** — the 0.7 m/s and 1.5 m/s steps are retained in this table only as the ISO 13855 calculation that *justifies* the cap, because the required 2.02 m and 0.82 m protective fields do not exist in a 0.8-1.6 m aisle or on a typical 2.0-3.5 m main path. Stopping distance at the 0.3 m/s cap is **≤150 mm specified against ~90 mm computed (§3.7)**; stopping distance and protective-field depth are distinct quantities, and the 0.49 m entry in this table is the **field depth**, which includes the ISO 13855 allowances, not the stopping distance |
| 1.0 | 0.29 | 0.50 | 0.10 | 0.29 | **1.18** | Main path, firm surface only (concrete, compacted soil or gravel) and only where 1.18 m of field actually fits |
| 0.7 | 0.20 | 0.25 | 0.08 | 0.29 | **0.82** | **Not permitted.** Retained only as the ISO 13855 basis for the aisle cap — 0.82 m of field does not fit a 0.8-1.6 m aisle |
| 0.5 | 0.15 | 0.13 | 0.06 | 0.29 | **0.63** | Main-path approach to a bay head, firm surface only. **Not permitted inside a crop aisle**, where the cap is 0.3 m/s |
| 0.3 | 0.09 | 0.05 | 0.06 | 0.29 | **0.49** | Shared mode on the main path, and the only step permitted inside a crop aisle (in-row imaging runs at 0.2-0.4 m/s); also the cap for loose sand, wet film and ground cover at any location |
| 0.15 | 0.04 | 0.01 | 0.05 | 0.29 | **0.39** | Docking, manual-accompanied mode |

Fields are **dynamically switched by commanded speed** through the safety PLC, with the switch validated by safe speed feedback. **Top speed is capped by the largest field the geometry allows**, not the reverse: where the forward sightline or aisle entry geometry does not permit the field above, the speed step is not available.

**Speed is additionally gated by surface, because the deceleration term is a tyre term.** Every path segment in the farm map carries a surface tag (concrete / compacted soil / gravel / loose sand / tarpaulin or mulch film / ground cover / known wet patch), and each tag carries its own measured deceleration and therefore its own permitted speed step. The table above is computed at a = 1.0 m/s²; any surface that measures below that loses the corresponding step, and the on-line **wheel-slip estimate** (odometry against LiDAR/visual-inertial motion) demotes the robot one step and re-selects the larger field when measured slip exceeds the value assumed for that tag — a slipping machine has a longer stopping distance than its field assumes, and that is a safety condition, not a navigation nuisance. Measured brake performance (deceleration, stopping distance at each step, hot and cold, laden and unladen, **on each surface class, wet and dry, and with the mast at its travel limit**) is an **acceptance test in section 10**, and the measured figures replace the table values before unattended operation. Where a measured surface cannot support even the 0.3 m/s step, the segment is marked non-traversable in autonomous mode and is either relaid or compacted as a site-prep item (9.6).

**Turning is a separate hazard case.** A skid-steer base scrubs its tyres through a pivot turn: on tarpaulin, mulch film or ground cover that can tear the covering, and in loose sand it digs in and can bury a wheel. Pivot turns are therefore permitted **only at row heads and designated hard turning zones** marked in the map; elsewhere the robot uses slow large-radius or multi-point manoeuvres, and the turning mode is selected from the surface tag. Because a pivot turn sweeps the chassis corners outside the forward protective field, it is executed at the lowest speed step with the omnidirectional 3D occupancy layer required to be healthy, and a turn is not started while any human claim exists in the compartment.

**Aisle occupancy, not concentric zones, in crop aisles.** A concentric 4 m / 2 m / 1 m zone model is geometrically impossible here: your paths are 0.8-1.6 m wide between crop, 40-100 m long, with no lateral escape. A person 3 m ahead in a 1.0 m aisle cannot be passed at any speed — "warning" and "slow" states just degrade into a stall, and "collaborative, contact possible" has no measurable field at all. We therefore treat the aisle as a resource:

- A **bay/aisle is a mutually exclusive resource**, claimed by either the robot or people, never both. Claims are held by the mission scheduler (section 7) and mirrored in the safety PLC via a hard-wired bay-head signal. With a single robot there is only ever one machine claim outstanding, which makes the claim table trivial; the mechanism is nonetheless built as a general resource lock so that adding a second or third robot later changes only the number of claimants, not the safety logic.
- **Head-of-aisle interlock**: badge/key action at the bay head transfers the claim. Taking a human claim on a robot-held aisle commands the robot to a defined **yield behaviour** — in Phase 1 and 2, stop the imaging pass, stow the mast, reverse or advance to the nearer headland at ≤ 0.3 m/s, and park clear with a steady green "safe to enter" indicator; from Phase 3 the same behaviour with the current cut finished first and the arm retracted and the tool guard closed before the machine moves. Entry is not permitted until that indicator is lit.
- **Occupancy sensing at both ends** of every aisle in scope (overhead ToF/mmWave pairs plus the bay-head reed/badge event), so the system can tell an empty aisle from an unverified one. The robot never claims an aisle whose occupancy state is `unknown`.
- Distance-zone behaviour is retained **only on the main path and headland**, where lateral clearance exists. Minimum clear width for a legal pass: robot body up to **0.75 m** (the wheeled envelope, §2 — the wide low-pressure tyres needed for sand flotation set the width, and we size the rule on the top of that range, not the bottom) + person lateral envelope 0.60 m + 2 x 0.15 m buffer = **1.65 m measured between crop/structure at 0-1.8 m height**. Below that, the main path is also treated as an occupancy resource. Note that a tyred base cannot be assumed to hold a fixed lateral line the way a guided machine does: the passing rule is checked against the measured lateral tracking error (±2-3 cm held by row-following) plus a slip allowance, and a segment whose clear width is marginal is locked rather than passed.
- **Non-negotiable rule (Phase 3, when tools exist):** cutting and de-leafing tools never run while any human claim exists in the compartment. Either the bay is robot-exclusive (interlock + bay-head signal) or blades are mechanically isolated. The rule is written into the interlock logic from Phase 1, where it is satisfied by there being no tool to run.

**E-stops and reset.** On-robot mushroom actuators at four corners per ISO 13850, with the span of control marked on each. The rated **wireless e-stop** is specified as a subsystem, not a convenience: PL d / Cat 3 channel, maximum reaction time ≤ 500 ms including loss-of-link detection, loss-of-link timeout 1.0 s, stated range with margin, documented pairing/binding procedure, and an indicator on each fob and on the robot showing whether that fob currently commands it. Fobs have a **defined parked state in a charging cradle at the bay head** that unbinds them, so an uncarried or charging fob does not generate nuisance stops; at night no fob is bound to the robot and the bay-head hard-wired e-stop is the local means. Because a wheeled machine is not confined to a guideway, the e-stop must also hold it where it is on a slope: the stop applies the **parking brake** after the controlled deceleration, and roll-away after a Cat 0 brake drop on the maximum permitted gradient is a measured acceptance item, not an assumption.

**Reset policy — three distinct cases.** A blanket "always manual, always local" rule is incompatible with unattended night running, so reset authority is defined per case:

| Case | Reset | Conditions |
|---|---|---|
| (a) **Protective stop**, field clear | **Automatic resumption**, permitted under ISO 3691-4 | Field confirmed clear for ≥ 2 s; aisle occupancy state `robot-claimed` and no human claim pending; audible + visual warning for ≥ 3 s before motion; restart at the lowest speed step for the first 2 m; event logged with the triggering field data |
| (b) **Emergency stop** | **Manual, local only.** Never from the dashboard | Operator at the machine, aisle visually confirmed clear |
| (c) **Fault stop** (non-safety) | **Remote diagnostic reset permitted**, from an explicit allow-list | Allow-list: navigation localisation loss, path-plan failure, grasp/pick abort, tool-ID read failure, network/store-and-forward fault, image-pipeline fault, non-safety motor fault with torque below hold limit. Everything else — any safety-channel fault, scanner contamination, blade state mismatch, battery fault, tilt limit, tool-changer latch fault — requires local intervention |

The false-stop budget in 9.4 therefore applies to **case (a) auto-resumable events**, which cost 10-20 s each, not to human call-outs; case (b) and (c) events are counted and targeted separately.

### 9.3 Night work, wounding windows and light

Night operation is the core economic argument, but two constraints bound it.

**In Phase 1 and Phase 2 only one of the two constraints applies.** All robot work in those phases is contact-free sensing — imaging, phenotyping, leaf temperature from thermal, chlorophyll index from imaging, stem diameter from images, fruit and flower count, disease and pest symptom triage — so there are no wounds, no cuts and no humidity interlock to respect. The whole 24 h is available, night included, and night is the preferred window because the house is empty, the lighting is controlled and the aisle claim is uncontested. The only binding constraint in these phases is the **light budget** below. The wounding table, its interlocks and the morning-window throughput consequence all take effect in **Phase 3**, when the arms and cutting tools arrive.

**Wounding operations do not belong in the night window (Phase 3).** At night in a closed polyhouse with screens shut, RH is typically 85-95% and VPD approaches zero. De-leaf, side-shooting and truss-pruning wounds made under those conditions stay wet for hours and are the classic entry route for *Botrytis cinerea* and *Didymella* stem infection. Commercial high-wire tomato and cucumber practice is to wound in the morning so wounds dry before evening, and not to work a wet crop. We therefore split the night by task:

| Task class | Phase | Window | Interlock |
|---|---|---|---|
| Non-contact sensing: imaging, phenotyping, stem diameter from images, leaf temperature, chlorophyll index from imaging, height/growth-head advance, thermal/multispectral | **Phase 1 onward — the whole of the Phase 1 and Phase 2 workload** | Any time, including night | None beyond safety |
| Harvest (fruit cut at the pedicel/abscission layer) | **Phase 3** | **Not permitted at night.** Harvest wounds fruit and pedicel tissue and therefore runs only inside the same drying window as de-leafing and pruning (§1.4, §11.5). Night cutting of pedicels is a wounding operation, and wounding at 90% RH is a *Botrytis* and *Didymella* invitation, so no night harvesting is permitted anywhere in this proposal. The fruit-pulp-temperature quality argument is real and is captured by harvesting at the **start** of the morning window, not at 03:00 in a saturated house. This is also why the contact-capable day is **9-10 h (§10.2, §11.5)**, and every throughput figure in this document uses 9-10 h | VPD interlock applied at a relaxed threshold; blade hygiene per 9.4 |
| **Wounding: de-leaf, side-shooting, truss pruning, stem cuts** | **Phase 3** | **Morning low-RH window** (typically 08:00-13:00, screens opening, before the afternoon RH rebound) | **Hard interlock: no wounding operation above 85% RH or below 3.0 g/m³ absolute humidity deficit at canopy height, or while the energy/blackout screen is closed.** Thresholds are set by your agronomists and are a configuration item, logged per cut |

Throughput consequence from Phase 3 onward, stated plainly rather than left for your agronomy review to find: wounding work is confined to roughly a 5-hour daytime window, in **shared mode by occupancy claim**, so its robot-hours are a fraction of harvest/imaging hours. Section 10's throughput model uses the split windows for Phase 3, and the full 19-hour day for the contact-free sensing workload of Phase 1 and Phase 2.

From Phase 3, with **one robot serving the whole farm**, that window is the binding constraint on the contact work, and we state the consequence rather than hide it: the single machine's roughly 5 h of wounding-capable time per day has to be allocated across the farm by the priority scheduler (9.8), so de-leafing and pruning are delivered **on a rotation with a stated return interval per row**, not everywhere on the same morning. That is agronomically acceptable — de-leafing and side-shooting are weekly-cadence jobs per plant, not daily ones — but it does mean the wounding window, and not night-time capacity, is what sets the largest area one robot can keep in specification. Non-contact sensing has the whole 24 h and is not constrained this way. Adding a second robot buys wounding-window capacity almost linearly (the two machines work different compartments under separate aisle claims) and nothing else that matters here; it does not relax the window itself.

**Night light — the real risks.** Tomato, capsicum and cucumber are **day-neutral**: flowering is not photoperiodically controlled in these crops, so low night light does not shift flowering or internode behaviour in tomato. What we actually guard against:

- **Photo-oxidative leaf injury / interveinal chlorosis** in tomato under continuous or greatly extended light.
- **Disturbance of the dark respiration period** and assimilate partitioning.
- **Insect phototaxis** — light at night pulls whitefly, thrips and moths toward openings and through screen doors.
- **Light-pollution / screen-closure obligations** to neighbours and any local rule **[legal review]**.

Photoperiod sensitivity is a genuine issue for **chrysanthemum and some cut flowers**, and it is addressed in the cut-flower extension (section 6/10), not here.

**Light budget, specified as physical quantities** (irradiance, PPFD and a photon integral over the dark period, each a measurable quantity):

| Parameter | Design value |
|---|---|
| Navigation / most machine vision | 850 nm NIR, continuous, peak irradiance ≤ 2 W/m² at canopy |
| Colour imaging flash: peak PPFD at target | ≤ 300 µmol·m⁻²·s⁻¹ |
| Flash duration | ≤ 3 ms, strobed with global-shutter camera |
| Flashes per plant per night | ≤ 40 |
| **Resulting nightly photon integral per plant** | 300 x 0.003 x 40 ≈ **36 µmol·m⁻² = 0.036 mmol·m⁻²**, against a daytime DLI of 15-25 mol·m⁻²·d⁻¹ — roughly 1e-6 of the daily integral |
| Budget cap we design to | ≤ 1 mmol·m⁻² per plant per dark period |
| Spectral distribution | High-CRI white LED, SPD curve supplied; **no deliberate emission in 700-800 nm** (phytochrome-active far red) |
| NIR emitter long-wavelength skirt | 850 nm emitters specified with ≤ 1% of radiant power below 800 nm, manufacturer SPD on file — "IR is invisible to plants" only holds well above ~800 nm |

Any night-lighting regime still goes through a replicated trial with a dark control block (section 10) before farm-wide use, and the system carries an IR-only kill-switch.

### 9.4 Biosecurity: the robot as a vector

A robot that touches thousands of plants with the same blade and gripper is, by construction, an efficient inoculation machine. The design assumes infection is present somewhere on the farm and prevents amplification. Controls are routed **per transmission mode**, not per product list.

**Which transmission modes the robot actually opens, by phase.** This matters, and it is one of the clearer advantages of starting without an arm. In **Phase 1 and Phase 2** the robot makes no plant contact at all, so it cannot move sap between plants: the sap and tool-borne route — the ToBRFV, *Clavibacter*, viroid route that worries every tomato grower — **is not a route the machine opens in those phases**. What it does open from day one is the **substrate, water and debris** route on its tyres and skirt, and the **insect-vector** route as a moving object crossing compartment boundaries. Those two are therefore the real Phase 1 biosecurity programme, and the wheel wash, zone ordering and door discipline below are live from the first day the robot enters the crop. The sap and tool-borne controls, and the per-plant blade hygiene of 9.4.1, become live in **Phase 3**, with their efficacy evidence produced off-crop during Phase 2 so that it exists before the first cut.

| Transmission mode | Phase in which the robot opens this route | Organisms (non-exhaustive) | Primary control |
|---|---|---|---|
| Sap / tool-borne | **Phase 3 only** (no plant contact before then) | ToBRFV, ToMV/ToMMV, PepMV, PSTVd and other viroids; **Clavibacter michiganensis subsp. michiganensis** (bacterial canker — the classic pruning-knife pathogen in tomato) | Dry-heat blade sterilisation per plant (9.4.1), tool rotation, zone-ordered routing |
| Water / substrate / debris | **Phase 1 onward — the platform's main biosecurity cost from the first day** | *Fusarium oxysporum*, *F. solani*, *Pythium* spp. in cocopeat fines and drain water | **This is the mode the wheeled platform makes harder, and we treat it as the platform's main biosecurity cost**: an all-terrain tread driving on soil, sand and cocopeat spill picks up and carries substrate between zones in a way a guided wheel on a clean raised path does not. Controls: tread pattern chosen for **self-cleaning and shallow water-carrying volume** (no deep closed lugs that hold mud), a four-wheel brush-and-flood wash at every zone change, skirt wash-down, no debris carry-over, drip-tray under the chassis at the dock, routes that avoid drain channels and standing water, and a **wheel-wash compliance check** (wash cycle completed and logged) as a precondition for the next zone claim |
| Airborne spores | Phase 1 onward for the air-movement and surface controls; the wounding-window interlock from Phase 3 | *Botrytis* conidia, powdery mildew | No forced-air exhaust toward canopy; filtered compute-bay vent; surface wipe-down at zone change; wounding-window interlock (9.3) |
| Insect-vectored | **Phase 1 onward** | Whitefly/TYLCV, thrips/TSWV | Screen and door discipline (below), no warm sheltered harbourage on the chassis, sticky-trap monitoring at the dock, IR-only night lighting as the default |

**Zone model.** Bay or block granularity, each with state `clean` / `watch` / `suspect` / `quarantine`. The scheduler in section 7 is hard-constrained: routes are ordered **clean → watch → suspect**, never the reverse within a shift; a `quarantine` zone is serviced **by hand, or by the robot on a dedicated quarantine tool set as the last task of a shift**, and the robot does not cross out of quarantine without a full L4 decontamination and technician sign-off. This is sharper with a single robot than it would be with a fleet, and we say so: there is no spare machine to dedicate to quarantine, so a quarantine zone costs the robot a decontamination cycle (L4, scheduled downtime) every time it enters one. The scheduler therefore treats quarantine work as **batched and end-of-shift**, and the default recommendation is that quarantine zones are handled manually by your staff until the zone is released, with the robot entering only when a specific task justifies the decontamination cost — in Phase 1 and Phase 2 that means a confirmation imaging pass, and the leaf sample itself is taken by a staff member who is already in that zone, guided to the exact plant by the robot flag; from Phase 3 it may also mean a robot leaf-punch sample on the dedicated quarantine tool set. A zone enters `suspect` on a decision-AI flag, a positive lateral-flow, or a scout entry; it leaves only on lab confirmation (section 6 on why image-only virus calls are insufficient).

**Compartment transit and screens.** A robot cannot use a human double-door airlock. Each insect-screened compartment boundary in scope gets a **robot-sized interlocked sliding door pair** with a short vestibule: outer door closes before inner opens, interlocked in the safety PLC, maximum open time 8 s, with an air-curtain or negative-pressure vestibule where your entomology team requires it. The door pair is sized for the wheeled envelope with margin — body width up to 0.75 m plus wheel-path and lateral-tracking allowance, and a flush or gently ramped sill the tyres can cross at creep speed without a step that would unseat the scan plane. Transits are logged per boundary, and the mission scheduler minimises boundary crossings as a scheduling cost term — a term that matters more for a single robot covering the whole farm, since one machine's route necessarily visits every compartment.

**The single dock at the head-house is the farm's highest-traffic cross-contamination node** — every zone-change wash and charge passes through it, and every tool exchange once tools exist in Phase 3, and with one robot serving the whole farm *all* of that traffic passes through *this* dock — and it is designed as such: physically separated **dirty side** (four-wheel wash with tread brushes, skirt wash-down, bunded drain to the farm's waste-water route, used-tool return) and **clean side** (sterilised tool magazine, self-aligning charge contacts, calibration target, crate handling). One-way flow between them. Dock surfaces, trays and brushes are on the L4 schedule. **The robot is quarantined on first delivery and after any return from off-site repair** before it re-enters the crop: full strip-and-clean of contact parts **including tyre treads and wheel pods**, replacement of pads/brushes/filters, swab RT-PCR on contact surfaces, and a documented release by your agronomy lead. With a single machine this is unavoidable lost availability, so it is scheduled as planned downtime inside the evening/maintenance window wherever the repair timing allows.

#### 9.4.1 Tool hygiene — dry heat as the primary method (Phase 3, validated in Phase 2)

Nothing in this sub-section is live before Phase 3: there is no blade on the Phase 1 or Phase 2 machine. It is specified here, and its efficacy evidence is produced during Phase 2 on the off-crop test rig, because the **tool-sterilisation validation gate is one of the gates that Phase 3 cannot start without** — we are not willing to put a blade into your crop and then find out whether the protocol works. Chemical contact time is the binding constraint, and the arithmetic shows chemistry alone cannot meet a per-plant cycle. Tools required in rotation N ≥ (plants per hour) x (required dwell in hours):

| Scenario | Plants/h | Required dwell | Tools needed |
|---|---|---|---|
| Tobamovirus-rated chemistry, 10 min label contact | 150 | 0.167 h | **25** |
| Same, 1 min contact (not a tobamovirus claim) | 150 | 0.017 h | 3 |
| What a 6-tool carousel actually supports at 10 min dwell | **36** | 0.167 h | 6 |

A 6-tool carousel therefore caps chemically-sterilised wounding at roughly **36 plants/h** — about a quarter of target. The engineering answer is **dry heat**:

- **Induction-heated blade sterilisation between plants**: the cutting edge is brought to a sustained **> 200 °C** surface temperature for **≥ 2 s** in a shielded heating station on the arm, verified by an edge-mounted thermocouple/pyrometer with a two-channel temperature confirmation before the next cut is permitted. Cycle cost ~2.5 s, overlapped with arm transit. This is the only method that gives per-plant hygiene inside a per-plant cycle time. Efficacy against tobamoviruses and *Clavibacter* on a dry, sap-fouled edge is **validated by swab RT-PCR plus an infectivity bioassay on a representative soiling load** — we do not assume it from temperature alone.
- Blades are specified for repeated thermal cycling (tool steel or cermet-coated, not plated), with a cycle-count-based replacement model.

| Level | Trigger | Method | Cycle time |
|---|---|---|---|
| L1 | **Every plant**, cutting tools | Mechanical debris removal (wiper + air blast) **for debris only — this carries no disinfection claim**, followed by induction dry-heat sterilisation > 200 °C for ≥ 2 s with temperature confirmation | ≈ 2.5 s, overlapped with transit |
| L2 | **Every 100 plants** (one 40 m row at 2.5 stems/m = 100 plants; a 100 m row = 250 plants, so 2-3 L2 events per long row) | Tool shank and gripper pad immersion dip at full label contact time, off-line, with carousel rotation; blade re-heat on return | Overlapped; see rotation arithmetic above |
| L3 | **Every zone change** | Full carousel cycle in the dock disinfection station; all four tyres brushed in the tread + flooded tray + rinse, with the wash cycle logged as a precondition for the next zone claim; chassis skirt and wheel-pod wash-down; vent filter check | 8-15 min at dock |
| L4 | Quarantine exit / weekly / after any repair | Manual deep clean per written protocol, consumables replaced, swab verification | Scheduled downtime |

**Chemistry by pathogen class, not by brand list.** For the sap-borne group the actives differ materially in efficacy:

| Active | Tobamovirus / viroid activity | Use here |
|---|---|---|
| Potassium peroxymonosulfate (e.g. Virkon S class) | Demonstrated at label strength with extended contact | Acceptable for immersion (L2/L3) at label concentration and full label contact time |
| Sodium hypochlorite, 10,000-20,000 ppm available chlorine | Effective, but highly corrosive and rapidly inactivated by organic load | L3/L4 only, on 316L or compatible surfaces, **mandatory rinse** |
| Benzoic-acid-based surface disinfectants (e.g. Menno-class) | Label claims for tobamoviruses, long contact times | Dock surfaces, trays, structure |
| Hydrogen peroxide / peracetic acid blends | Effective with contact time | Dock surfaces, water-contact parts |
| **Quaternary ammonium compounds; alcohols (IPA/ethanol)** | **Largely ineffective against tobamoviruses and viroids** | **Not acceptable as the primary virucide for cutting tools.** Permitted only for non-crop-contact housekeeping |

#### 9.4.2 Food-contact hygiene and residue control (Phase 3)

Selective harvest is a Phase 3 capability, so this regime goes live with it, and its first swab and residue results are produced on the Phase 2 off-crop rig so the evidence pre-dates the first picked fruit. The harvest gripper touches fruit going into crates for human consumption. Disinfectant residue on that path is a label-use, residue and buyer-audit exposure (GLOBALG.A.P., retailer schemes), and some actives above have **no food-contact clearance without rinse**. We therefore separate the two chemistries entirely:

- **Two hygiene domains, physically separate**: *cutting-tool domain* (dry heat primary, strong chemistry at L2-L4) and *fruit-contact domain* (harvest gripper, fruit chutes, crate interfaces). Tools never cross between domains in the carousel; the fruit-contact magazine is on the dock's clean side.
- **Fruit-contact surfaces are sterilised by dry heat or treated with rinse-free, food-contact-approved actives only** (e.g. a food-contact-cleared peroxide or chlorine formulation used at a no-rinse concentration per its label), with a **defined rinse-and-dry step before the first fruit contact after any chemical treatment** and a dryness confirmation.
- **Materials**: fruit-contact surfaces specified food-grade (FDA 21 CFR 177 / EU 10/2011 compliant silicone, UHMW-PE, POM, 316L), smooth, no fabric, no blind pockets, sacrificial replaceable pads with a cycle-count replacement rule.
- **Verification**: swab **residue testing** (chlorine/peroxide/QAC residue and ATP hygiene swabs) on fruit-contact surfaces at agreed intervals, plus fruit-surface residue testing at pilot start and after any chemistry change. Results are filed into your certification scheme's records. Crate hygiene and crate-handling surfaces are included in the same regime.

**Verification and attribution.** In Phase 1 and Phase 2 the swab programme targets what the machine actually contacts — tyre treads, wheel pods, chassis skirt, underbody and the dock trays and brushes — with RT-PCR and *Fusarium*/*Pythium* culture on a sample basis, because the substrate and water route is the live one. From Phase 3 swab-and-test of grippers and blades (RT-PCR for ToBRFV, *Clavibacter* culture/PCR on a sample basis) is added and proves the tool protocol works. We keep *zero robot-attributable zone-to-zone transmission events* as a KPI in every phase — in Phase 1 and Phase 2 it is tested against the substrate, water and insect-vector routes only, since those are the only routes the machine opens, and from Phase 3 it additionally covers the sap and tool-borne route — but only with a **pre-agreed attribution protocol**, because attributing a spread event to the robot rather than to staff, hand carts, seed or insects is epidemiologically hard: baseline swab and plant sampling before first robot entry; a fixed zone sampling grid with sentinel plants at defined positions; swab schedule on the robot, on staff tools and on staff carts and picking platforms alike; sequencing where available; and a **named adjudication panel** (your agronomy lead, our engineering lead, one agreed independent plant pathologist) whose decision is final. The commercial consequence of a confirmed attributable event — service credit, remediation obligation, liability cap — is specified in section 11 as a structure. Note for your risk team: **crop loss attributed to the equipment provider's negligence is typically excluded from standard equipment policies**, so the insurance line needs checking against the actual wording, not merely extending.

### 9.5 Chemical and spray safety (Phase 3)

The micro-sprayer is part of the Phase 3 tool set, so none of this is live in Phase 1 or Phase 2 — the robot carries no chemistry, applies nothing and creates no re-entry interval in those phases. What Phase 1 and Phase 2 do contribute is the targeting evidence: the per-plant pest and disease record that makes a spot application defensible in the first place, and in Phase 2 the approve-to-act advice that says where a treatment is warranted, with your staff applying it by their existing method. When the spray tool arrives:

- **In-canopy applicator exposure is eliminated** — no person inside the structure during application, no PPE-in-40 °C problem, no in-row drift inhalation. That is the real and defensible benefit. **Residual exposure is not zero**: it moves to tank mixing and loading (in practice the highest-exposure step), nozzle cleaning, tank and line rinsing, handling a residue-wetted robot after application, and bund/dock cleaning. Controls for those: **closed transfer system with an induction bowl** at the dock, no open pouring; dedicated PPE store and **emergency eyewash/shower at the dock**; rinse-water captured to a bunded tank with a defined disposal route; a documented "wet robot" handling rule (minimum stand-off time, gloves, no dry-wipe) and a wash-down before maintenance.
- **Re-entry intervals are system-administered and physically backed.** A software lock, a red light and an access log do not prevent entry, and we do not claim they do. The measures that give REI teeth: label-driven countdown held per zone; bay-head indicator red; **lockable bay access or a physical barrier chain at the bay head**; printed signage per label with product, time of application and expiry; authenticated override recorded with user, time and reason. Final enforcement rests on **your access control and supervision**, and the SOP says so.
- Application records (product, batch, dose, water volume, area, robot ID, authorising certified operator, environment at application) written immutably for residue traceability and buyer audits.
- Dose control by flow metering and pressure feedback, anti-drip, tank-rinse cycles; the spray tool is stored in a sealed, bunded, ventilated dock position on the dirty side.
- **[legal review]** Indian pesticide use is governed by the Insecticides Act 1968 / Rules 1968 (Pesticide Management Bill still pending as of this writing). Whether a robot can be the "applicator" and what certification is required must be confirmed. Until then the spray tool ships **supervised-only**: a certified human initiates and remains responsible for each application, the robot being the delivery device.

### 9.6 Reliability, environment and site infrastructure

Polyhouse interiors are hostile: 60-95% RH, 15-45 °C, dawn condensation on every cold surface, water on floors, cocopeat fibre, and ammonia/sulphur from fertigation chemistry.

| Area | Specification |
|---|---|
| Enclosure | Chassis electronics bays IP65; connectors IP67 (M12 / Deutsch DT); drains at low points. See wash envelope below |
| Condensation | Gore-type pressure-equalising vents + desiccant cartridges; low-power trickle heating on optics and camera windows to hold them above dew point; no "sealed cold box" designs |
| PCBs | Conformal coating (acrylic, parylene on critical boards), flux residues removed, gold-plated contacts, IPC-A-610 class 2 |
| Corrosion | Salt-spray-tested fasteners, dissimilar-metal isolation, glands rated for the 9.4 actives |
| Vibration/shock | A tyred base on farm ground sees far more vibration and shock than a guided machine would, and continuously rather than at transitions: uneven soil, sand ridges, gravel, hose and drip-lateral crossings, hose-crossing protectors and door sills all input shock through the wheels, and skid-steer scrub adds lateral loading. Specified accordingly: strain-relieved connectors, industrial SSD/eMMC, no socketed modules, vibration-isolated mounts for compute, optics and the LiDAR head, locking hardware on the drive and mast assemblies, and a **random-vibration and shock profile measured on the pilot site's own surfaces** used as the qualification input for sensor and compute mounting (a plant-row-following stack is only as good as the pointing stability of what it is mounted on) |
| Optics | Heated hydrophobic-coated windows, optional air purge, automatic contamination self-check against a dock contrast target |

**Wash envelope and IP by cleaning method.** A single blanket IP figure cannot describe a machine whose surfaces are cleaned in different ways, so the required rating is stated per surface against the cleaning method permitted on it. Deliverable D-SAF-003 is a drawing showing, per surface, which cleaning method is permitted:

| Cleaning method | Required rating | Applied to |
|---|---|---|
| Wipe-down with damp cloth only | IP54 | Arm bodies, teach-pendant interfaces, tool-changer top plate |
| Directed low-pressure spray | IP65 | Chassis skirt exterior, wheel pods, fruit chute exterior |
| Hose jetting | IP66 | Wheel wash zone, hub-motor and wheel-bearing seals, underbody, dock trays |
| High-pressure / hot water | IP69K | **Nothing on the robot.** Dock floor and bund only |

COTS collaborative arms (UR, xArm, Kinova class) are typically **IP54 and not rated for chemical wash-down at all**. This becomes a live problem in Phase 3, and the compatibility work is done in Phase 2 on the test rig rather than discovered on a production machine. Where a COTS arm is used it is fitted with a **sacrificial chemical-resistant protective sleeve/boot** (PU-coated aramid or welded FKM-compatible film), with stated chemical compatibility, a defined replacement interval (**indicative 3 months or 500 wash cycles [est]**), and the boot and its spares listed in section 11's bill of materials (structure). A **materials compatibility matrix** (material x active x concentration x contact time x cycles, with pass/fail criteria) is a test deliverable, and material choices are made against it rather than by preference. **PMMA is not a good camera window where alcohols are in scope** (it crazes readily and is brittle) — the default is **coated chemically-strengthened glass, field-replaceable**; and hypochlorite pits both 304 and 316, so where hypochlorite contact is unavoidable we specify **316L with a mandatory rinse step**, and avoid anodised aluminium in that splash zone entirely (coating defects pit under hypochlorite and alkaline cleaners).

**Compute-bay thermal budget** (the hardest thermal problem in the build):

| Item | Value |
|---|---|
| Dissipation: Jetson AGX Orin (60 W power mode) | 60 W |
| Arm controller, drives logic, networking, BMS, sensors | 50 W |
| Total sealed-bay dissipation | **110 W** |
| Ambient design point | 45 °C house + 5 K solar/structure gain on the enclosure = **50 °C** |
| Orin module limit / target | T_j max 105 °C; design target T_case ≤ 85 °C |
| Allowable rise, module to ambient | 35 K at 60 W → **R_th,total ≤ 0.58 K/W** for the Orin path |
| Budget split | module→cold plate 0.10, cold plate→external fin 0.08, **fin→ambient ≤ 0.40 K/W** |
| Natural convection feasibility | 0.40 K/W by natural convection needs roughly 0.5-0.7 m² of black-anodised fin area — not practical on this chassis |
| **Decision** | Sealed bay with **external forced convection**: IP66-rated fan on the dirty side blowing over external fins only, no air path into the bay. 0.10 m² fin area + ~30 CFM gives ~0.15-0.20 K/W **[est]**, with margin for fin fouling |
| Throttling policy | T_case > 80 °C: drop model cadence (disease/multispectral inference first, then phenotyping), halve frame rate. > 85 °C: imaging and inference suspended — and from Phase 3 harvest and tool work with them — navigation only, robot returns to dock. > 90 °C: Cat 1 stop and safe park. Every step logged and surfaced as an availability KPI, because thermal throttling is an availability loss, not a free safety net — and with a single robot a throttling episode is a farm-wide cadence loss, not a reduction in fleet capacity, which is why the thermal design carries margin rather than relying on the throttle |

**Site infrastructure prerequisites (client scope, our specification).** A 95% availability figure means nothing without these stated:

| Item | Requirement |
|---|---|
| Dock supply | **One dock, one charge point** at the head-house: dedicated feeder sized for the 48 V charger at full derated current + 25% headroom, provisioned so that a second charge position can be added later without re-pulling the feeder; separate DB with RCD (30 mA for maintenance circuits, 300 mA S-type upstream) and documented earthing per IS 3043 |
| Lightning / surge | IEC 62305 risk assessment for the steel structure; **Type 1 SPD** (I_imp ≥ 25 kA, 10/350) at service entry, **Type 2** (I_n ≥ 20 kA, 8/20) at the dock DB, **Type 3** at edge equipment, coordinated per IEC 61643-12; shield-earthed, bonded cable routes for long sensor runs |
| UPS | Network core, edge gateway, dock controller and bay-head interlocks on UPS, ≥ 30 min autonomy |
| Genset | Auto-changeover; dock charging on a load-shed group (charging is deferrable for the length of one pack's remaining run time, the climate and interlock loads are not) |
| **Site preparation (deliberately minimal)** | A dock power point; row-end markers and AprilTag/QR plant-ID tags surveyed and fitted; hose-crossing protectors at the fixed crossing points; light levelling and compaction **of the main path only, and only where it measures too soft to hold the 0.3 m/s step** (9.2); surveyed and marked storm parks and hard turning zones. Nothing is installed in the crop rows and no track, guideway or structural work is required — this is the point of the wheeled platform, and it is what makes the install reversible and portable between houses |
| **Charge derating vs dock ambient** | LFP pack: full 0.5C up to 35 °C dock ambient; linear derate to 0.2C at 45 °C; **charge inhibited above 45 °C cell temperature**. A 45 °C dock therefore stretches a 2 h charge to ~5 h, which is why we specify a **shaded, ventilated or actively cooled dock** — otherwise summer duty cycle collapses. With one robot and one charge position there is no second machine to cover a stretched charge, so the duty plan is built on a 10-12 h mixed-duty pack plus **opportunity charging in the gaps between missions and inside the evening window**, and the dock's thermal condition is treated as an availability input and monitored as one |
| Fire | Bunded, ventilated, smoke-detected charging area; local fire-safety clearance **[legal review]** |
| Assumed site availability | Grid ≥ 97% of scheduled hours, site LAN/WAN ≥ 99% |

**Availability, defined before it is targeted.** Availability = (scheduled robot-hours − downtime hours) / scheduled robot-hours, where scheduled = 19 h/day (the 18:00-22:00 maintenance window is **excluded** from the denominator), and downtime includes corrective repair, assist wait, thermal/contamination stops and unscheduled charge extension, but **excludes loss of site power or site network beyond 2 h/month** and excludes planned maintenance inside the excluded window.

Worked model for the **Phase 1 machine** (contact-free sensing, no arm), 570 scheduled h/robot/month. It is deliberately the easier case: a machine with no arm, no tool changer and no blade has fewer things on it that can jam, and the fault budget below reflects that. Phase 3 adds arm, tool-changer, blade and grasp faults, so the availability figures are **re-baselined at the Phase 3 gate** with the measured Phase 1 and Phase 2 assist rate as the starting point rather than carried over unchanged:

| Component | Calculation | Hours/month |
|---|---|---|
| Mission-stopping faults | 570 h ÷ MTBF 150 h = **3.8 faults** | — |
| Remotely recoverable (target **≥ 75%**, a stated assumption with its own KPI) | 2.85 faults x 0.25 h | 0.7 |
| Local intervention (25%) | 0.95 faults x mean 5 h (2 h day, ~8 h when the robot parks safe and waits for 07:00) | 4.8 |
| Assist wait (dominant term) | 1 assist/robot/h x 570 h x 3 min mean queue wait | 28.5 |
| Thermal / contamination / weather stops | **[est]** | 6 |
| **Total downtime** | | **40** |
| **Availability** | 1 − 40/570 | **93%** |

**What availability means when there is one robot.** With a single machine serving the farm, availability is not a capacity percentage that can be absorbed by the rest of a fleet — it maps directly onto the scouting and work cadence of 9.8. 93% of 570 h is ~40 h/month of no coverage at all, so the schedule is built with that slack in it: the imaging rotation is planned to complete its cycle in the available hours rather than in the scheduled ones, work tasks carry a due-window rather than a due-time, and anything that cannot slip (a wounding window, a harvest window) is given priority over scouting when hours are lost. The recovery levers are consequently weighted towards **getting this machine back**, not towards redundancy: the remote-recovery fraction, the on-site spares holding and the manual fallback plan below. Adding a second robot is the only real redundancy, and that is a commercial decision stated as an option in section 11, not a requirement of this design.

This is why the ≥ 90% pilot target is set where it is: intrinsic availability from MTBF/MTTR alone would be ~98.7%, and the real driver is **assist wait and remote-recovery fraction**, not hardware reliability. The 3.8 faults/month also reconciles with ≤ 1 unplanned truck roll/month **only** because of the 75% remote-recovery target — we state that dependency explicitly rather than leaving the two numbers to contradict each other.

| Metric | Phase 1 pilot target | Phase 2 target |
|---|---|---|
| Availability (as defined above) | ≥ 90% | ≥ 95% |
| MTBF, mission-stopping faults | ≥ 150 operating h **[est]** | ≥ 500 h |
| Remote-recovery fraction (KPI) | ≥ 75% | ≥ 85% |
| MTTR, on-site spares, daytime | ≤ 2 h | ≤ 1 h |
| MTTR, night fault | **park-safe + repair at 07:00 (no night target)** | ≤ 4 h if a night technician is funded |
| Unplanned truck rolls / robot / month | ≤ 1 | ≤ 0.25 |
| Auto-resumable protective stops / 8 h (case (a), 10-20 s each) | ≤ 5 | ≤ 1 |
| Stops requiring human attendance / week | ≤ 1 | ≤ 0.25 |

Phase 3 targets are set at the Phase 3 gate, once the arm and tool fault modes have measured numbers behind them from the Phase 2 off-crop rig and the first supervised in-crop trials. We will not quote an availability figure for a machine configuration that has not run yet, and the Phase 1 and Phase 2 figures above are not a promise about the Phase 3 machine.

**Maintainability.** Every wearing item is a field-replaceable unit swappable in under 20 min with hand tools. The Phase 1 list is the camera and sensor head, battery pack, hub-motor wheel module and its controller, stabiliser-leg actuator and the mast assembly; the arm, tool-changer and end-effector items join it in Phase 3. The full list: end-effector assembly, blade cartridge, camera head, battery pack, **hub-motor wheel module (motor, bearing, seal and tyre as one unit) and its FOC controller**, stabiliser-leg actuator, tool-changer plate, arm boot. Tyres are themselves a consumable with a wear-depth replacement rule, since tread depth is a traction figure and traction is a safety figure (9.2). Each FRU carries a QR/NFC ID so the machine record tracks serial and cycle count. **Predictive maintenance** on the section 8 telemetry pipeline: hub-motor current signatures and per-wheel torque imbalance, joint torque residuals vs. learned baseline, blade cycle-count wear model, battery SoH (capacity fade, DCIR trend), wheel-bearing and hub vibration RMS/kurtosis, **slip-ratio trend per surface class as a tyre-wear and surface-degradation indicator**, tyre pressure (where pneumatic) with a slow-leak detector, stabiliser-leg deploy time and load trend, cut-force trend, camera focus self-test, dock charge-current anomalies. Alerts tiered `watch` / `plan` / `act now`; target ≥ 70% of replacements done as planned work by month 9.

**Spares (on-site, for the single robot), indicative.** In Phase 1 and Phase 2 the holding is the sensing machine's list: 1 camera and sensor head, 1 battery pack, 1 complete hub-motor wheel module plus 1 spare controller and a full set of spare tyres, 1 stabiliser-leg actuator, connector and cable set, desiccants, cleaning consumables, 1 pre-imaged edge compute module. The Phase 3 holding adds the arm and tool items, and the full list is: 2 complete end-effectors of each type, 20 blade cartridges, 1 camera head, 1 battery pack, **1 complete hub-motor wheel module plus 1 spare FOC controller and a full set of spare tyres**, 1 arm joint module, 1 stabiliser-leg actuator, 4 arm boots, connector/cable set, desiccants, disinfectant consumables, 1 pre-imaged edge compute module. The holding is deliberately deeper per machine than a fleet deployment would need, because there is no second robot to borrow a part from: anything whose failure stops the machine and which can be swapped in under 20 min is held on site. Deeper spares at our facility with a committed dispatch SLA (section 11).

**Black-box recorder, sized.** 4 cameras at 1920x1200, 10 fps, H.265 at ~8 Mbit/s each = 32 Mbit/s, plus state/command/CAN logs at ~2 Mbit/s → **~15 GB per rolling 60 min**. Implementation: 1 TB industrial SSD, 60 min rolling compressed proxy + 60 s rolling **raw** ring for the frames that matter; write load ~285 GB/day = **0.28 DWPD** on a 1 TB drive, within a 1-3 DWPD industrial part's endurance over 5 years. Upload is **event-windowed (±60 s around the trigger, ~500 MB)**, not whole-buffer — a full 15 GB buffer at a 20 Mbit/s site uplink would take ~1.7 h and is pulled only on request, overnight, rate-limited. Retention: event windows 12 months, rolling buffer overwritten continuously, safety-relevant events archived for the life of the contract.

**Storm, hail, power-cut and structural events.** On a severe-weather or structural alarm (met feed, structure vibration, screen-motor fault, hail sensor) or a mains loss exceeding UPS hold: the mast is lowered and stowed and, from Phase 3, the arms retract and park within the chassis envelope with their tools guarded first; and the robot drives to the **nearest designated storm park** — on the main path, on firm ground that will not soften or be undermined by run-off, clear of gutters, screen-motor drop lines and any film span that could fail — applies its parking brake and powers down to a low-draw state with the pack at a storage-safe SoC. Storm parks are surveyed and marked during commissioning, and the survey includes a ground-condition check, because a tyred machine left standing on saturated soil can settle, sink or be moved by sheet flow. If the robot cannot reach one, it parks at the designated end-of-row marker with the mast stowed and the brake applied.

**Mid-aisle failure** is a production risk, not just a repair ticket: a dead robot blocks a 40-100 m row, and with one robot it also stops every other automated task on the farm until it is cleared. In Phase 1 and Phase 2 the cost is a gap in the imaging rotation and a row of plants whose record is a day stale, plus the row being obstructed for your staff — real but recoverable. From Phase 3 the same failure inside a harvest or wounding window costs picking or wounding work that cannot be moved, which is why the clearance target and the recovery kit are specified now rather than when the arms arrive. A wheeled machine is easier to get out than a guided one — it can be pushed in any direction and does not have to be lifted off anything — but it is also heavier to move on soft ground, and a bogged or sunk wheel is a failure mode of its own. Mitigations: every mission plan keeps a **recoverable-retreat state** (brakes releasable mechanically, a documented manual-push mode with a 2-person push force **[est] ≤ 300 N on firm ground, rising to [est] ≤ 500 N on loose sand** — the figure is measured per surface class in section 10, and if it exceeds the two-person limit on any surface in scope, a hand winch and anchor point become part of the recovery kit); a mechanical **free-wheel / brake release accessible from outside without opening sealed bays**, clearly labelled, usable with the machine unpowered; recovery **lifting eyes and a tow/pull point rated for a bogged pull**, plus boards or mats in the recovery kit to get traction under a sunk wheel; and a target **≤ 30 min to clear a blocked row manually, daytime**. If a second robot is ever added, the scheduler keeps one robot per aisle so that a failure cannot trap the other machine; with one robot that rule is trivially satisfied, but the aisle-claim mechanism that enforces it exists from day one.

**Remote diagnostics and updates.** Firmware and models are signed, A/B partitioned with automatic rollback, staged canary-first, and never applied mid-mission or to a robot in a quarantine zone. Remote sessions are gated by client-side approval, time-boxed credentials, full session recording, and **no ability to disable a safety function remotely**.

### 9.7 Cyber security and the crop-safety actuation envelope

A faulty setpoint can destroy a crop faster than any arm can, so the AI's write authority is constrained in the safety section, not just in section 7. **This is the one crop-safety domain that is fully live from Phase 1**, and it is the reason the envelope is specified here rather than being left to the phase in which arms appear. The authority itself is staged: in **Phase 1** the event engine runs in **advise mode** — every output is a recommendation an agronomist accepts or rejects, and nothing is written to the climate or fertigation controller at all. In **Phase 2** the climate and fertigation advice moves to **approve-to-act**: the model proposes, a named person approves, and only then does the proposal reach the controller through the single audited write path below. At no point does the system acquire the authority to change an envelope limit.

- **The Farm Brain proposes; the climate/fertigation computer enforces.** Hard min/max envelopes for temperature, RH, CO₂, EC, pH, irrigation volume and frequency are configured **in the Priva/Hoogendoorn-class controller by your grower** and are **not writable by the robot system** under any credential.
- **Rate-of-change limits** on any accepted setpoint change (e.g. ≤ 1 °C/h, ≤ 0.2 mS/cm EC per irrigation event, ≤ 10% change in shot volume per day), enforced on the controller side.
- **No write path exists in Phase 1.** The integration is read-only in both directions of trust: the system reads the climate computer and the fertigation records, and writes nothing. The first write path is opened in Phase 2, for climate and fertigation setpoints only, under the approve-to-act rule above.
- **Read-only by default.** Any write path is individually listed in an integration register, authenticated, logged with the proposing model version and its confidence, reversible by a single operator action, and revocable. Nothing is enabled implicitly by an upgrade.
- **Network segmentation per IEC 62443** zones and conduits: robot zone (sized for more than one machine from the start), edge/analytics zone, climate-computer zone, business zone, each separated by a conduit with an explicit allow-list — **no flat farm network**. Robot-to-climate traffic traverses a single audited gateway with mTLS and no inbound path from the robot zone to the controller's configuration interface.
- **SBOM** for every shipped image, CVE monitoring against it, a stated patch SLA by severity, no default credentials, unique per-device identity in a secure element, and signed boot.
- Corresponding FMEA row **F-15**.

### 9.8 24x7 operating model

**Phase 1 and Phase 2 — a contact-free day, and the whole 24 h is usable.** With no arm and no wound, no humidity interlock applies, so the day is split only by who is in the house:

```mermaid
flowchart LR
  A["Night 22:00-06:00<br/>robot-exclusive<br/>imaging + phenotyping<br/>no plant contact"] --> B["Dawn 06:00-08:00<br/>dock: wheel wash, charge,<br/>upload, self-test"]
  B --> C["Morning 08:00-13:00<br/>shared mode by claim<br/>confirmation imaging of<br/>flagged plants; staff take<br/>lab samples on the flags"]
  C --> D["Afternoon 13:00-18:00<br/>shared mode<br/>scouting, phenotyping"]
  D --> E["Evening 18:00-22:00<br/>excluded window<br/>calibration, maintenance"]
  E --> A
  F["Remote Ops Centre<br/>24x7"] -. telemetry / assists .-> A
  F -. escalate .-> G["On-site technician<br/>FTE per 9.8"]
```

**Phase 3 — the same rotation with the wounding window carved out of it.** Adding the arms adds a constraint the earlier phases do not have: the wounding work has to sit in the morning drying window, in shared mode, and night work becomes non-wounding only:

```mermaid
flowchart LR
  A["Night 22:00-06:00<br/>robot-exclusive<br/>imaging only<br/>NO wounding, NO harvest"] --> B["Dawn 06:00-08:00<br/>dock: clean, charge,<br/>upload, self-test"]
  B --> C["Morning 08:00-13:00<br/>shared mode by claim<br/>harvest, then de-leaf, prune<br/>VPD interlock ON"]
  C --> D["Afternoon 13:00-18:00<br/>shared mode<br/>scouting, phenotyping"]
  D --> E["Evening 18:00-22:00<br/>excluded window<br/>tool swap, calibration"]
  E --> A
  F["Remote Ops Centre<br/>24x7"] -. telemetry / assists .-> A
  F -. escalate .-> G["On-site technician<br/>FTE per 9.8"]
```

**One robot, one continuous rotation.** The farm is served by a **single robot**, and the operating model is therefore a continuous, event-driven, priority-scheduled rotation rather than an allocation of machines to areas. The priority order is fixed:

1. **Event interrupts** — a suspected disease or virus find needing confirmation imaging, a safety or climate alarm, an operator-raised task. In Phase 1 and Phase 2 the robot's part in a virus suspicion ends at the flag and the confirmation image: it marks and maps the plant, and a staff member takes the leaf sample. From Phase 3 the leaf-punch sampler can take it instead.
2. **Work tasks that are due in their window** — in Phase 1 and Phase 2 this means confirmation imaging and re-checks with a deadline, and the measurements that feed a dated record. From Phase 3 it also means wounding work inside the morning window (9.3), harvest inside its window, and robot sampling tasks.
3. **Scouting rotation** — drive-by imaging of every plant, run in whatever hours the first two leave, so that the imaging cycle is the elastic term that absorbs lost availability (9.6) rather than the work tasks. In Phase 1 and Phase 2 the first two categories are light, so the rotation gets most of the day and the coverage target of ≥ 95 % of plants is comfortably within reach; from Phase 3 the rotation competes with contact work for the same machine, which is the main reason the achieved cycle time per zone is published as a KPI.

**Cycle time is a function of farm area, and we state it as one.** For roughly 0.5-1 ha the rotation supports drive-by imaging of every plant on a **daily to every-few-days** cycle. In Phase 1 and Phase 2 that cycle sits at the fast end of the range, because there is no contact work competing for the machine; from Phase 3 the wounding and harvest windows take hours out of the same day and the cycle sits at the slower end unless a second robot is added. Beyond that the honest answer is that the cycle lengthens in proportion to area and path length, and the design response is not to pretend otherwise but to **stratify**: full imaging of a risk-weighted subset every cycle (zones in `watch` or `suspect`, young plantings, historical hotspots, the zones nearest doors and vents) plus a rolling complete pass whose period is stated per site at commissioning. The scheduler publishes the actual achieved cycle time per zone as a KPI, so the farm can see where coverage is thinning rather than discovering it after an outbreak. Section 10's throughput model derives these numbers from path length, the 0.8-1.0 m/s transit and 0.2-0.4 m/s in-row imaging speeds, **row-head turning time on wheels** (a pivot or multi-point manoeuvre at each row end, which a guided machine would not pay) and the dock cycles for charging and L3 hygiene.

**What a second or third robot buys, stated plainly.** It buys cadence and window capacity, nothing structural: in Phase 1 and Phase 2, a shorter scouting cycle and therefore a fresher record per plant, plus genuine redundancy against the availability loss in 9.6; from Phase 3, additionally more plants wounded inside the same 5 h morning window and more harvest inside the picking window. It does not change the safety model (the aisle-claim lock already generalises), the biosecurity model (each machine carries the same zone-order constraint and its own wash obligation) or the site preparation. It does add a charge position at the dock, dock-time contention for wheel wash and tool exchange, and one more machine to keep out of the quarantine order — which is why we treat additional robots as an option to be taken once the measured assist rate and cycle time from the single-robot pilot are in hand.

- **Night = robot-exclusive.** In Phase 1 and Phase 2 this is where most of the imaging work happens: the house is empty, the lighting is controlled and nothing competes for the aisle. From Phase 3 it stays non-wounding and non-harvest work only (9.3). Bays signposted and interlocked; entry during night mode requires a key/badge action that transfers the aisle claim and brings the robot to its yield state.
- **Morning.** In Phase 1 and Phase 2: shared mode, confirmation imaging of flagged plants while your staff are in the house and can act on a flag the same morning. From Phase 3: the **wounding window**, in shared mode by aisle claim, with the VPD/RH/screen interlock active.
- **Afternoon = shared, non-contact** work alongside staff, in every phase.

**Who supervises the crop, and how that changes by phase.** The robot's effect on your people is not the same in each phase, and we separate the two kinds of work rather than quoting one labour figure:

- **Phase 1** adds agronomist time rather than releasing it. Your agronomists label images, author the rules the event engine applies, and accept or reject every recommendation it makes; they also take the leaf samples the robot flags. That review work is what trains the models, and we ask for it openly in the pilot commitment rather than presenting Phase 1 as a labour saving.
- **Phase 2** is where supervision load falls, because the models are retrained on your own seasons of data and the engine moves to approve-to-act with a committed recall. The target we are working to is that **one agronomist can oversee 100+ acres (≈ 40 ha)**, since the AI checks every plant and the agronomist reviews only the flagged ones. Two honest qualifications: at that area the farm runs more than one robot, or accepts a longer visit cycle per plant, because one machine cannot physically drive 40 ha on a short rotation; and the figure is a **target to be measured in the pilot and scale-up**, not a delivered result. What Phase 2 releases is **scouting, recording and decision time** — walking rows to look for trouble, writing it down, and deciding what to do about it. It does not release hands-on crop work, because the Phase 2 machine still has no hands.
- **Phase 3** is the first phase that touches hands-on crop labour, and it does so task by task as each tool passes its gate, at the per-attempt success rates stated for de-leafing and harvest rather than as a wholesale replacement.

**Remote operations staffing, with the queueing arithmetic.** Sustainable operator load is ~0.65 operator-hours per hour (the rest is logging, handover, monitoring and breaks). A real assist — acquire context from camera feeds, diagnose the problem, act, verify, hand back, log — is 2-10 min; we plan on a **5 min mean handling time [est]**. The *kind* of assist differs by phase: in Phase 1 and Phase 2 it is a localisation loss, an occluded row-end tag, an obstructed aisle or an image-quality fault, and the rate should be at the low end because there is no manipulation to go wrong; from Phase 3 it is additionally a wedged tool, a failed latch or an ambiguous pick, which is where published assist rates in robotic harvesting come from. The 1 assist/robot-h planning figure below is the figure we carry into Phase 3; the Phase 1 measured rate is one of the numbers the pilot exists to establish.

robots ≤ 0.65 / (assists per robot-hour x MHT in hours)

| Assist rate | MHT | Robots per operator |
|---|---|---|
| 1.0 /robot/h | 5 min | **7** |
| 1.0 /robot/h | 3 min | 13 |
| **1.0 /robot/h (pilot planning figure, with margin)** | 5 min | **5-6** |
| 2.0 /robot/h | 5 min | **3-4** |
| 2.0 /robot/h | 10 min | 1-2 |

A ratio of 8-12 robots per operator would imply one assist every 5-7.5 min continuously at 100% utilisation, which is not a sustainable load. The ceiling is therefore **5-6 robots per operator at the pilot assist rate**, with the 2 assists/robot/h sensitivity shown, because assist rate is the single most load-bearing assumption in robotic harvesting economics.

**For this deployment the relevant arithmetic runs the other way.** A single robot at 1 assist/robot-h and a 5 min MHT generates 1 x 0.083 = **0.083 operator-hours per robot-hour, about 13% of one operator's sustainable load** — even at the pessimistic 2 assists/h and 10 min MHT it is ~0.33, a third of a post. One robot therefore does **not** justify a dedicated 24x7 operator post of its own; it is carried as one machine on a shared monitored pool, with the farm's own staff and the escalation path below as the real response capability. The ratios above matter because they determine when a *second* operator post becomes necessary if robots are added, and because they are the figure we will measure and publish from this pilot. The commercial arrangement for shared monitoring is a section 11 structure.

**Local staffing in FTE, with the night decision made explicitly.** A continuously covered post requires **4.8-5.0 FTE** (168 h/week ÷ 40 h, plus leave, training and relief). Our recommendation for the pilot:

| Post | Coverage | FTE |
|---|---|---|
| Robot technician, day (07:00-19:00, 7 days) | 2 shifts x 7 days | **2.4 FTE** for continuous day cover. A single robot does not fill that post: the realistic pilot arrangement is **one trained technician as the named owner (1 FTE) with a trained backup drawn from existing staff**, which accepts that a fault arriving on the owner's day off waits for the backup or for the next morning. Full 2.4 FTE day cover becomes worthwhile at around 6-8 robots, or earlier if the farm wants the availability |
| Robot technician, night | **Not staffed in the pilot.** Night faults park safe and are repaired at 07:00, so there is no night MTTR target (9.6) | 0 |
| Optional night technician (Phase 2 onward, if assist/fault rate justifies it) | 24x7 post | +2.4 FTE, specified as an option in section 11 |
| Remote operator (our side) | 24x7 monitored pool; one robot consumes ~13% of one post at the pilot assist rate, so it is pooled rather than dedicated (a dedicated post is justified at 5-6 robots) | 4.8 FTE per full operator post; a fraction of one post for this deployment |
| Farm-side safety and zone-state owner | Named individual, part of existing role | — |

A daytime-only crew, a 30-minute night response and a ≤ 2 h MTTR cannot all hold together; this design chooses **degraded night MTTR with a safe park**. **[legal review]** Night-shift deployment of some categories of worker is restricted under several state rules in India; if a night technician post is later funded, that needs legal confirmation before rostering.

**Escalation.** L1 automatic recovery (retry, re-plan, abort-plant-and-continue). L2 remote operator assist. L3 on-site technician (daytime 30 min; at night, next-morning unless the farm elects to call out). L4 our engineering on-call (2 h). Plus a written **crop-protection fallback**: if the robot is down, the farm reverts to a manual plan your production manager has agreed in advance, with a stated trigger and named responsibilities for the work the robot would have done. The trigger differs by phase: in Phase 1 and Phase 2 it is a fault expected to exceed one working day, and the fallback is that your staff scout the affected zones by their existing method while the record has a gap in it; from Phase 3 it is additionally any fault landing inside a harvest or wounding window, and the fallback has to cover crop work that cannot wait. We will put that in writing, and with a single machine we put it more strongly than we would for a fleet: **one robot is by definition a single point of failure for the automated work**, so the manual fallback is a standing, rehearsed part of the operating model and not a contingency annex. It is rehearsed at least once during commissioning so the first real use is not the first use.

**Night entry by a human.** A technician entering a closed house at night faces hazards that have nothing to do with the robot. The procedure:

- **Gas monitoring interlocked to the bay-head indicator** where direct-fired/flue-gas heating or CO₂ dosing is present: fixed CO (alarm 35 ppm), CO₂ (alarm 5,000 ppm) and O₂ (alarm < 19.5%) at canopy and at head height, plus a **personal multi-gas monitor** carried by the entrant. A gas alarm blocks the entry permit.
- **No solo night intervention.** Either two-person entry, or a **man-down/check-in device** with automatic escalation on no-motion or missed check-in, and a mandatory call-in to the ops centre on entry and exit.
- **Task lighting** provided for the human (IR is useless to them) under the 9.3 light budget, with the flash regime disabled during occupancy.
- **Bay-head LOTO** before any contact work, and a defined **safe-park state the robot must reach and confirm** (mast lowered and stowed, arms retracted from Phase 3, stabiliser legs either fully retracted or fully deployed and loaded — never mid-travel, tools guarded and mechanically isolated, drives STO, parking brake applied, steady green) before the entry permit is issued.
- Ventilation/screen state is logged with the permit.

**Teleop as a specified safety mode (SF-7).** Teleop exists from Phase 1, where it is used to recover a stuck or mislocalised machine and nothing else; the arm and blade rows below take effect in Phase 3, and in the earlier phases they are satisfied by there being no arm or blade to command. A remote operator cannot confirm by eye that an aisle is clear, so teleop may not be used to reset a safety function and may not drive arms in an unverified bay; it is bounded by the same occupancy logic as autonomous operation:

| Requirement | Specification |
|---|---|
| Tool state | **Blades mechanically isolated for the entire session** — guard closed and pneumatically dumped, verified dual-channel. No cutting of any kind under teleop |
| Occupancy | Confirmed by the **same sensing stack and aisle-claim logic** as autonomous operation; `unknown` occupancy blocks the session |
| Speed | Hard limit: 0.15 m/s traction, 100 mm/s TCP, enforced in the safety PLC, not in software |
| Latency | Round-trip ≤ 150 ms for arm jog; **watchdog at 300 ms → Cat 1 controlled stop**; session ends on 3 expiries |
| Loss of link mid-motion | Immediate Cat 1 stop with the arm holding position; no "continue last command" behaviour |
| Accountability | Named responsible person per session, client-side approval, time-boxed credentials, full session recording retained 12 months |
| **Not permitted remotely at all** | Any e-stop reset; any safety-function reset; clearing a jam with a tool fitted; tool-changer recovery; battery or pack intervention; anything requiring motion toward an unverified region; any override of the VPD or REI interlocks; **any mast raise or stabiliser-leg deploy/retract, any pivot turn, and any traction command on a segment tagged loose sand, film or ground cover** — the remote operator cannot see whether a leg is on firm ground or whether the tyres are about to tear the covering, so stability-relevant and surface-relevant motion stays with the autonomous stack and its interlocks |

**Noise at night.** Target ≤ 60 dB(A) at 5 m inside the house for worker exposure during shared mode, and compliance at the site boundary with the CPCB Noise Pollution (Regulation and Control) Rules 2000 night limits for the applicable area category (residential 45 dB(A) night) **[legal review]**. Design levers: brushless hub drives with soft-start and smooth FOC commutation (no audible switching tonality), low-pressure pneumatic tyres whose compliance is itself the main noise and vibration damper, no cooling-fan tonality above 2 kHz, pneumatic exhaust silencers, and a dock enclosure for charging-fan noise. The wheeled platform also has noise sources a guided machine does not: tyre noise on gravel and tread slap on hose-crossing protectors and door sills, and the scrub of a pivot turn — which is a further reason to confine pivot turns to designated zones, kept away from any boundary that faces housing, and to run the lower speed steps at night. Measured at commissioning, on each surface class present.

**Decommissioning / end of life.** Battery packs returned to us for reuse or routed to an authorised recycler under the Battery Waste Management Rules 2022 **[legal review]**; e-waste under E-Waste (Management) Rules 2022; unused disinfectant and rinse water disposed via the farm's agreed waste route with records; **documented data deletion** (crop imagery, any frames containing workers, telemetry) on return of equipment or contract end, with a deletion certificate.

### 9.9 Documentation, conformity evidence and legal notes (India) — **all need legal confirmation**

"As applicable" is not an answer your insurer or auditor will accept, so we name the deliverables, the issuer, and which ones gate unattended operation. There are two distinct gates and they fall in different phases: **unattended night operation of the sensing machine**, which is a Phase 1 gate, and **first plant contact**, which is a Phase 3 gate. A deliverable that gates the second does not hold up the first, and we say which is which so that nothing is either skipped or waited on unnecessarily.

| Deliverable | Issuer | Gates unattended night operation (Phase 1)? | Gates first plant contact (Phase 3)? |
|---|---|---|---|
| ISO 12100 risk assessment + hazard log with traced mitigations and verification tests | Us | **Yes** | Yes |
| Safety requirements specification (per SF) + ISO 13849-2 validation records | Us | **Yes** | Yes — re-issued for SF-2 and SF-4 |
| Measured brake/stopping-distance report and field-depth validation (9.2), **per surface class present on the site** | Us, witnessed by client | **Yes** | Yes — re-measured with the arms fitted |
| **Stability and tip-over validation report** (worst-case reach x mast height x slope x soft ground x outrigger state, plus the dynamic stop case) and the SF-8 interlock validation (9.1) | Us, witnessed by client | **Yes** | Yes — re-validated at the Phase 3 mass and reach |
| **Traction, slip and surface-damage report**: measured slip and deceleration per surface class, sand flotation and ground-pressure check, and evidence that the specified tread and turning rules do not cut or tear tarpaulin, mulch film or ground cover | Us, witnessed by client | Yes | Yes |
| Person-detection test report incl. ambient sweep and prone case (9.1) | Us, witnessed | **Yes** | Yes |
| Third-party functional-safety assessment of the safety functions | Accredited test house (TÜV / UL class) | **Yes**, for SF-1, SF-3, SF-5, SF-6, SF-7 and **SF-8** — the functions the Phase 1 machine has | **Yes**, extended to **SF-2 and SF-4**, which are assessed here because they do not exist earlier |
| Safety scanner and safety-PLC certificates | Component manufacturers | Yes (prerequisite) | Yes (prerequisite) |
| Blade-sterilisation efficacy report (swab RT-PCR + bioassay) | Independent plant-pathology lab, on samples from the Phase 2 off-crop rig | No — there is no blade on the Phase 1 machine | **Yes — this is the gate** |
| Food-contact residue swab report (9.4.2) | Accredited food lab, first results from the Phase 2 rig | No — nothing touches fruit before Phase 3 | **Yes — this is the gate** |
| UN 38.3 test summary, IEC 62133-2 / 62619 certificates | Pack manufacturer + us | Yes | No change |
| WPC/ETA radio approvals | Module manufacturers | Yes | No change |
| IEC 62443 architecture review and SBOM | Us | No (but before any climate-computer conduit is opened) | No |
| Operator/technician manuals (English + Hindi/Marathi/Kannada as required), LOTO procedure, biosecurity SOP, night-entry procedure, emergency procedures, training register | Us | Yes | Yes — re-issued for the tool set |

Responsibility allocation for third-party assessment and lab work is a section 11 line item, not an assumption. Commercial figures will be provided separately on request.

| Area | Note |
|---|---|
| Pesticide application | Insecticides Act 1968 / Rules 1968; label compliance, REI, records. Autonomous unsupervised application legality unsettled — supervised-only until confirmed |
| Electrical | IEC 60204-1 for the machine; BIS and CEA Safety Regulations plus IS 3043 earthing for the installation. Dock, LV distribution, earthing, SPD and RCD are the client's electrical contractor's scope, to our specification |
| Machinery conformity | India has no mandatory CE-equivalent machinery route; the evidence pack above is what actually gets produced, and we recommend the client's insurer reviews it before unattended operation |
| **Data protection** | **DPDP Act 2023 and the DPDP Rules 2025.** Crop imagery that is **truly anonymised** is out of scope; **pseudonymised or blurred footage that remains re-identifiable is still personal data**, and de-identification short of irreversible anonymisation does not take it out of scope. Therefore: on-device person detection and irreversible blurring before any frame leaves the robot, no face recognition, raw frames containing people retained ≤ 7 days then deleted, role-based access, audit logs. Any frame that may contain identifiable workers is treated as personal data with a **documented lawful basis, a notice in the workers' own language** (employee monitoring needs more than signage — a written notice, a purpose limitation and a grievance route to a named data protection contact), and a data-principal grievance mechanism. **There are no microphones on the robot**; no audio is captured or stored. Data ownership, model IP and cross-border transfer are commercial terms in section 11 |
| Worker safety law | The Factories Act / state rules do not limit a machine's hours but do govern the humans supervising it. "No labour-hour limits" applies to the robot, not your staff; night-shift restrictions for some worker categories need legal review (9.8) |
| Insurance | Public liability and equipment cover extended to autonomous machinery; **check the crop-loss and provider-negligence exclusions specifically** (9.4) |

### 9.10 FMEA

Scale: **S** 1 = no effect, 10 = safety/catastrophic crop loss. **O** 1 = < 1 per 10 robot-years, 4 ≈ monthly, 7 ≈ weekly, 10 = every shift. **D** 1 = certain detection before effect, 5 = detected by periodic check, 10 = no detection. RPN = S x O x D. Pre-mitigation scores are our engineering judgement, to be re-scored with your agronomy team at design review. **Severity is never reduced by mitigation**, so rows with S ≥ 9 are gated on a **pass/fail validation test**, not on an RPN number.

**Which failure modes exist in which phase.** A failure mode that needs an arm, a blade or a gripper cannot occur on a machine that has none, and we do not pad the Phase 1 risk picture with hazards the Phase 1 machine does not have. The rows are therefore allocated:

| Phase in which the mode becomes possible | Rows |
|---|---|
| **Phase 1** — vehicle, stability, platform, data and biosecurity-by-tyre modes | F-01 (scanner obscured), F-05 (traction loss), F-07 (acting on an image-only virus call — in these phases the action is taken by your staff on the robot's flag, which is exactly why the confirmatory workflow is mandatory), F-08 (battery), F-09 (comms loss), F-10 (night lighting), F-12 (model drift), F-13 (water ingress), F-14 (unauthorised remote access), F-17 (mid-aisle block), F-19 (insect vector carried between compartments), F-22 (tip-over), F-23 (tyre scrub damages ground cover), F-24 (loss of localisation — in these phases the consequence is driving into crop or structure and attributing data to the wrong plant; the wrong-plant-cut consequence is added in Phase 3) |
| **Phase 2** — the same set, with two changes of weight | F-12 becomes the most load-bearing row in the whole table, because Phase 2 *is* the model-accuracy phase and a silent accuracy loss there is a direct hit on the committed recall and on the agronomist-oversight ratio. F-15 (out-of-envelope climate or fertigation setpoint) becomes possible for the first time, because Phase 2 is when the first write path is opened under approve-to-act — in Phase 1 there is no write path and the mode cannot occur |
| **Phase 3** — the manipulation and crop-contact modes | F-02 (arm strikes a worker), F-03 (blade stays energised), F-04 (tool transmits ToBRFV or *Clavibacter*), F-06 (wrong stem cut), F-11 (tool changer fails to latch), F-16 (disinfectant residue on fruit), F-18 (wounding at high RH), F-20 (loss of link during teleop with a tool in motion), F-21 (fruit crushed or dropped). Each is re-scored with your agronomy team at the Phase 3 design review, on the evidence from the Phase 2 off-crop rig rather than on engineering judgement alone |

| ID | Failure mode | Effect | S | O | D | Pre-RPN | Detection | Mitigation | O' | D' | Post-RPN | Gate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| F-01 | Safety LiDAR obscured by condensation/dust | Person not detected → injury | 10 | 4 | 4 | 160 | Scanner contamination warning, dock self-test against target | Heated window, purge, contamination fault = Cat 1 stop + wait; 3D + mmWave independent layers | 2 | 2 | 40 | **Pass/fail** |
| F-02 | Arm strikes worker leaning in above the scan plane | Injury | 9 | 4 | 5 | 180 | 3D volumetric occupancy, mmWave, joint torque anomaly | Aisle-claim exclusivity, overhead zone monitoring, no cutting with a human claim, SLS | 2 | 3 | 54 | **Pass/fail** |
| F-03 | Blade remains energised after stop command | Laceration during intervention | 10 | 2 | 2 | 40 | Dual-channel blade state feedback | Dump valve + brake + guard close, PL d SF-4, LOTO | 1 | 2 | 20 | **Pass/fail** |
| F-04 | Blade/gripper transmits ToBRFV or *Clavibacter* between zones | Multi-bay crop loss, crop-cycle scale | 10 | 5 | 7 | 350 | Periodic swab RT-PCR, zone infection-pattern analytics, sentinel plants | Dry-heat per-plant sterilisation with temperature confirmation, zone-ordered routing, dedicated quarantine tooling | 2 | 4 | 80 | **Pass/fail** |
| F-05 | **Traction loss on the wheeled base: wheel bogs or sinks in loose/wet ground, or the machine slides off the intended line into a gutter, drain channel or crop row** | Downtime, blocked row, crop/structure damage; a stopping distance longer than the protective field assumes | 7 | 5 | 3 | 105 | Wheel-slip estimate (odometry vs. LiDAR/VIO), per-wheel torque imbalance, IMU tilt and sink detection, lateral tracking error against the row-following setpoint | Surface-tagged map with per-surface speed steps and field selection, slip-triggered speed demotion and larger field (9.2), traction control, ground-pressure limit and wide low-pressure tyres, geofenced no-go margin around gutters and drain channels, tilt-limit stop, creep speed at hose and sill crossings with fitted crossing protectors, recovery kit with mats and a rated pull point | 2 | 2 | 28 | — |
| F-06 | Wrong stem cut / growing head removed (high-wire) | **Plant lost from a 9-11 month production cycle** | 9 | 6 | 6 | 324 | Cut-force signature, post-cut verification image, per-plant audit sampling | Confidence thresholds with skip-and-flag, conservative de-leaf rules, per-cultivar validation, head-exclusion zone in the motion planner | 3 | 3 | 81 | **Pass/fail** |
| F-07 | Virus flagged from RGB alone and acted on | Healthy plants destroyed, or outbreak missed | 9 | 6 | 4 | 216 | Mandatory confirmatory workflow in SOP | No destructive action without lab/lateral-flow confirmation; AI output is a *sampling instruction* (section 6) | 2 | 2 | 36 | **Pass/fail** |
| F-08 | Battery thermal event at dock | Fire, structure loss | 10 | 2 | 3 | 60 | BMS + independent cell-temp channel, dock current anomaly, smoke detection | LFP, two-channel SF-5 trip, bunded ventilated dock, derated charge, cell fusing, detection + suppression | 1 | 2 | 20 | **Pass/fail** |
| F-09 | Network/comms loss mid-mission | Mission halt, delayed data | 4 | 6 | 2 | 48 | PLC heartbeat channel | Full local autonomy, store-and-forward ≥ 48 h, SF-6 halt only if safety-relevant | 3 | 2 | 24 | — |
| F-10 | Night lighting injures leaves / disturbs dark period | Chlorosis, growth disorder, yield impact | 7 | 4 | 6 | 168 | Replicated trial blocks with dark control, growth-rate divergence alert | IR-first imaging, flash budget in mmol·m⁻², no 700-800 nm, agronomist-approved regime, IR-only kill-switch | 2 | 3 | 42 | — |
| F-11 | Tool changer fails to latch | Tool dropped onto crop/floor | 6 | 4 | 3 | 72 | Latch position + presence sensors, tool-ID read-back | Positive mechanical lock, no motion until latch confirmed, drop tray | 2 | 2 | 24 | — |
| F-12 | Model drift after cultivar/season change | Silent accuracy loss, bad advice | 7 | 7 | 7 | 343 | Confidence-distribution monitoring, weekly human-labelled audit set | Scheduled re-validation, shadow mode, auto fallback to last-good model (section 8) | 4 | 3 | 84 | — |
| F-13 | Water ingress into compute bay | Robot dead, data loss | 6 | 3 | 4 | 72 | Internal humidity/leak sensor | IP65 bay, wash envelope D-SAF-003, drains, equalising vent, leak alarm → safe shutdown | 2 | 2 | 24 | — |
| F-14 | Unauthorised remote access | Safety override attempt, data breach | 9 | 2 | 6 | 108 | Session audit log, anomaly alerts, conduit monitoring | Time-boxed client-approved access, signed firmware, safety functions not software-overridable, mTLS, secure element, no default credentials | 1 | 3 | 27 | **Pass/fail** |
| **F-15** | **Decision AI writes an out-of-envelope climate/fertigation setpoint** | **Crop damage farm-wide within hours** | 10 | 3 | 5 | 150 | Controller-side limit rejection log, setpoint diff alarm | Hard limits enforced in the climate computer and not writable by us; rate-of-change limits; read-only default; listed, logged, reversible write paths; IEC 62443 segmentation (9.7) | 1 | 2 | 20 | **Pass/fail** |
| **F-16** | **Disinfectant residue transferred to fruit by the harvest gripper** | **Residue non-compliance, buyer audit failure, recall exposure** | 8 | 5 | 8 | 320 | Swab residue + ATP testing, periodic fruit-surface residue analysis | Separated hygiene domains, food-contact-approved rinse-free actives or dry heat on fruit-contact surfaces, mandatory rinse-and-dry step, food-grade materials (9.4.2) | 2 | 3 | 48 | **Pass/fail** |
| **F-17** | **Robot fails mid-aisle and blocks a 40-100 m row at harvest peak; with a single robot all automated work stops until it is cleared** | **Lost picking day on that row, plus farm-wide loss of automated cadence** | 7 | 4 | 1 | 28 | Immediate — it is visible | External mechanical brake/free-wheel release + 2-person manual-push mode measured per surface, mats and rated pull point for a bogged wheel, ≤ 30 min clearance target, deep on-site spares (no second machine to borrow from), rehearsed manual fallback plan for the work the robot would have done (9.8) | 2 | 1 | 14 | — |
| **F-18** | **Wounding performed at high RH → Botrytis/Didymella stem infection** | **Stem loss, spread within the bay** | 8 | 6 | 7 | 336 | Scouting, lesion detection in section 6 vision, wound-age vs. infection correlation | Hard VPD/RH/screen interlock on all wounding tools, morning-only wounding window, per-cut logging of climate at time of cut (9.3) | 2 | 4 | 64 | **Pass/fail** |
| **F-19** | **Insect vector (whitefly/thrips) carried between compartments on the machine** | **TYLCV / TSWV introduction to a clean compartment** | 7 | 6 | 8 | 336 | Sticky traps at dock and compartment boundaries, vector counts per zone | Interlocked robot door pair with vestibule, 8 s max open, IR-only night lighting, no warm harbourage, minimised boundary crossings as a scheduling cost | 3 | 5 | 105 | — (monitored KPI) |
| **F-20** | **Loss of link during teleop with a tool in motion** | **Uncontrolled tool motion, crop or equipment damage; injury if occupancy was wrong** | 9 | 3 | 2 | 54 | Latency watchdog in the safety PLC | SF-7: blades mechanically isolated for the whole session, 300 ms watchdog → Cat 1 stop, hold position, no command replay, occupancy verified by the rated stack | 1 | 2 | 18 | **Pass/fail** |
| **F-21** | **Gripper crushes/bruises fruit; dropped fruit recovered from the floor** | **Quality downgrade; food-safety non-conformance if floor fruit is packed** | 5 | 6 | 5 | 150 | Force feedback per grasp, post-grasp image, crate-level QC sampling | Force-limited compliant gripper with per-cultivar force maps, drop tray, **dropped fruit is routed to a reject bin and never to a product crate** (hard rule), crate hygiene on the L3 schedule | 3 | 3 | 45 | — |

| **F-22** | **Tip-over or instability of the wheeled base: mast raised with a stabiliser leg on soft or subsiding ground, or an arm extended at reach while driving, or an emergency stop with the mast near its travel limit** | **Machine overturns — crushing injury if anyone is in the compartment, loss of the only robot, crop and structure damage** | 10 | 3 | 3 | 90 | Dual-channel inclinometer, per-leg load cells and deploy confirmation, safe mast-height encoder, arm-reach vs. stability-envelope check in the motion planner | SF-8 interlocks (drive only with the mast stowed; mast only on four deployed and loaded legs with the chassis levelled); batteries and heavy assemblies mounted lowest; wide stance; legs seated on spreader pads with a load-stability check before the mast moves; reach envelope limited by measured slope and surface tag; validated by physical stability test, not calculation | 1 | 2 | 20 | **Pass/fail** |
| **F-23** | **Tyre scrub in a pivot turn tears tarpaulin, mulch film or ground cover, or digs a rut in sand** | **Damaged ground cover (weed and water-management loss), ruts that then degrade traction and localisation for every later pass; remediation work for the farm** | 4 | 6 | 2 | 48 | Surface tag vs. commanded turn-mode audit in the log, slip signature during turns, periodic path-condition imaging from the robot's own cameras | Pivot turns only in designated hard turning zones at row heads; surface-aware turn-mode selection (large-radius or multi-point elsewhere); non-marking tread chosen not to cut film; ground-pressure limit; path-condition trend reviewed as a maintenance item so a developing rut is repaired rather than deepened; a 4-wheel-steer variant remains the engineering option if measured damage is unacceptable | 2 | 2 | 16 | — |
| **F-24** | **Loss of absolute localisation on an unguided base — map/LiDAR degeneracy in a long featureless path, occluded or missing row-end tag, accumulated odometry error on slipping wheels** | **Robot drives into crop, substrate or structure, or works the wrong plant/row and attributes data and cuts to the wrong plant ID** | 7 | 5 | 3 | 105 | EKF innovation and covariance monitoring, disagreement between odometry, LiDAR and visual-inertial estimates, tag-fix staleness timer, row-following lateral error, per-plant ID read-back before any cut | No cut and no work task without a fresh absolute fix (tag or plant-ID read) inside a stated staleness limit; degrade to creep then stop-and-ask when localisation confidence falls below threshold rather than continuing on dead reckoning; geofenced no-go margins around crop rows and structure; redundant row-end markers so a single occluded tag is not a single point of failure; slip-aware odometry weighting (9.2) | 2 | 2 | 28 | **Pass/fail** |

**Design gates.** There are two gates, matching 9.9. Phase 1 does not move to unattended night operation until every **Pass/fail** row that is live in Phase 1 — F-01, F-07, F-08, F-14, F-22 and F-24 — has a passed validation test with a written record, countersigned by your safety owner and agronomy lead. Phase 3 does not begin plant contact until the **Pass/fail** rows that arrive with the arms — F-02, F-03, F-04, F-06, F-16, F-18 and F-20 — have passed in the same way, together with F-15 for the write path opened in Phase 2. The enumerated tests, owners and pass criteria are in section 10's acceptance plan; the conformity evidence that gates each transition is listed in 9.9.




## 10. Delivery roadmap, pilot plan, KPIs & team

This section defines how the system in §3–§9 gets built and proven on your farm. The structure is deliberate: **every phase ends at a gate that retires a specific technical, agronomic or operational risk**, and no phase is funded until the prior gate's numbers are measured on your crop, in your bays, against your own agronomists' judgement. We do not propose an 18-month build with a demo at the end; that pattern fails in agritech because the hard variables (occlusion, canopy architecture, wet foliage, dust, biosecurity, labour workflow) only reveal themselves in the house.

Two things sit at the honest core of the plan:

1. **The throughput arithmetic is published (§10.2).** It shows that one robot cannot displace a meaningful share of tomato *contact* crop work at achievable cycle times, even though one robot **is** enough to scout, register and phenotype a whole farm on its own. The labour KPIs are therefore stated as **hours delivered per robot per week** and as the **area one robot serves at a stated cadence**, with that scope limit carried into §11 — not as flattering percentages. The system is designed and priced around **a single wheeled robot serving the whole farm**; a second or third robot is an option that raises cadence and contact throughput, never a precondition for the system to work.
2. **Biosecurity and wet-canopy restrictions gate every contact task, and both are settled before Phase 3 opens.** Phases 1 and 2 are contact-free — the robot senses at standoff and never touches a plant — so the tool-hygiene question is retired on the bench and in a test bay during Phase 2 rather than in your crop. From Phase 3, a machine that contacts 10,000 plants per pass is a more efficient mechanical vector for ToBRFV/ToMV/PepMV than any crew, and the standard protected-cultivation rule that you do not work a wet crop removes a large part of the night from contact tasks. Both constraints cost cycle time and are built into the model below.

All durations are engineering estimates based on comparable embedded/edge fleet and robotics programmes, not guarantees. They assume the staffing in §10.9, the long-lead times in §10.4 and the client commitments in §10.10.

### 10.1 Definitions (single source for every number in this document)

All KPIs in §10.6, §10.7 and §10.12 quote these definitions verbatim; the dashboard (§8) shows the definition on hover. Where §1 or §11 cite a number, it is this number.

| Term | Definition |
|---|---|
| **Robot-hour** | One robot powered, in-house, under autonomous task execution. Excludes charging, docking, tool-change queueing, sanitation soak and fault time. |
| **Uptime** | Autonomous productive robot-minutes achieved / robot-minutes scheduled, per 7-day window. (One definition only; "scheduled passes completed" is reported separately as *pass compliance*.) |
| **MTBI** | Mean autonomous robot-hours between human interventions, where an intervention is any event requiring a person to touch the robot, the house or the console. |
| **Remote-recovery rate** | Faults cleared without a person entering the house / total faults. |
| **Contact task** | Any task where a tool, gripper or sensor touches plant tissue (cut, clip, grip, contact thermometry, stem caliper, sampling). |
| **Non-contact task** | Navigation, imaging, thermography at standoff, trap-card imaging, environmental logging. |
| **Dry-canopy window** | Leaf-wetness sensor dry **and** canopy-surface temperature ≥ dewpoint + 1.5 °C for ≥20 min, per §9 interlock. |
| **Harvest completeness** | Fruit harvested intact by robot / all harvest-ready fruit present in the zone, where the denominator is established by a human sweep of the same rows within 24 h. **This is the gate KPI.** |
| **Harvest success per attempt** | Fruit harvested intact / grasp attempts. Diagnostic only, not a gate. |
| **Registry coverage** | Plants with a current, de-duplicated registry record / plants in zone. Gate value **≥95%** in all phases of this document. |
| **ID persistence** | Plants whose registry ID is unbroken across the measurement interval / plants in zone. Gate value **≥98%**, interval stated per phase. |
| **Touch labour** | Crew hours in direct crop work (de-leaf, side-shoot, lowering/clipping, harvest, spraying, scouting). Excludes packhouse, maintenance, admin. |

### 10.2 Capacity model (why scope and cadence, not percentages)

This is the arithmetic to check first. All inputs are in the assumption register (§10.13) and are to be replaced with measured values at P0.

**Work volume per 1,000 m² per week** (high-wire tomato, peak period):

| Task | Driver | Operations / 1,000 m² / week |
|---|---|---|
| De-leafing | 2,500 plants × 2.5 leaves/plant/wk | 6,250 cuts |
| Side-shooting | 2,500 plants × 1.5 shoots/plant/wk | 3,750 cuts |
| Harvest | 50 kg/m²/yr ÷ 0.12 kg/fruit ÷ 46 wk | ~9,000 fruit |
| Imaging | 2,500 plants × 3 passes | 7,500 plant-views |

Capsicum (3.0 pl/m²): minimal de-leafing (~0.5/plant/wk), heavy early side-shoot work (~2/plant/wk for the first 8 weeks), ~3,300 fruit/1,000 m²/wk. Cucumber (2.0 pl/m²): 4–6 shoot/tendril/fruit-set operations per plant per week and ~4,000 fruit/1,000 m²/wk. These are three different task profiles, not one "pruning" task (§10.5).

**Arm cycle budget** (engineering estimate for the Phase-3 arm; bench-measured values replace these at Gate 2 and in-crop values at Gate 3):

| Element | Leaf cut (s) | Fruit pick (s) |
|---|---|---|
| Approach & pose | 2.0 | 2.5 |
| Perceive, confirm cut/detach point | 1.2 | 2.0 |
| Actuate | 1.0 | 2.5 |
| Release / place in crate | 1.0 | 2.0 |
| Retract & verify | 0.8 | 1.0 |
| **In-reach subtotal** | **6.0** | **10.0** |
| Re-approach allowance (1.25 attempts/success) | +1.5 | +2.5 |
| Inter-target travel, registry alignment, amortised row-head manoeuvre | +2.5 | +3.0 |
| Amortised sanitation (§10.3) | +1.5 | +0.5 |
| **Effective per completed operation** | **~11.5** | **~16** |

The inter-target line carries **all** between-target motion on a wheeled base: in-row creep at 0.2–0.4 m/s between adjacent targets, and the amortised cost of reaching the end of a row, manoeuvring in the designated row-head turning zone (slow pivot on hard ground, or a slow large-radius / multi-point manoeuvre where the floor is film or loose sand, §4) and re-acquiring the next row's line. At ~100 m rows and a ~0.3 m target pitch that row-head component is **≲0.3 s per completed operation** — real, included above, and small, because the robot does hundreds of operations per row traverse. There is no vehicle-transfer or hand-off step anywhere in this budget: the robot drives from the dock to any row and into the row on its own wheels, so the only non-productive motion is the travel and turning accounted for above.

**Robot-hours available per day.** Main paths are ≥0.80 m at the narrowest point (§10.12 envelope); a robot and a picking crew cannot share a path (§10.8 path allocation). Transit between zones runs at 0.8–1.0 m/s on the main paths, so inter-zone travel on a 1–2 ha farm costs minutes, not a work window. Net of crew windows, charging at the single dock, tool sanitation soak and the dry-canopy interlock, we plan **9–10 contact-capable robot-hours/day** and **4–6 additional non-contact (imaging/navigation) hours/night**. At 90% uptime: **~63 contact robot-hours/week**. Those contact hours are a **Phase-3 figure**: through Phases 1 and 2 there is no tool to soak and no contact to gate, so the same machine spends its whole available day and night on imaging and navigation, which is why the P1/P2 served areas below are the large ones.

**Resulting capacity per robot per week:** ~19,700 leaf-cut-equivalents, **or** ~14,200 fruit picks, **or** proportional mixes.

| Scope per robot per week | Area covered |
|---|---|
| De-leafing + side-shooting only | ~1,900 m² |
| Tomato harvest only | ~1,575 m² |
| Full imaging + scouting only (3 passes/plant/wk) | ~12,000–16,000 m² |
| Drive-by imaging only, 1 pass/plant/wk | ~36,000–48,000 m² |

**What one robot covers, by phase and scope.** The same arithmetic read the way it matters for a single-robot deployment — the area one robot serves on its own at the stated cadence:

| Phase | Scope | Area one robot serves |
|---|---|---|
| P1 | Imaging, registry, phenotyping, trap reading — **contact-free, no arm** | **1.2–1.6 ha** at 3 passes/plant/week; **3.6–4.8 ha** at 1 pass/plant/week |
| P2 | The same physical scope, still contact-free; what improves is model accuracy, forecasting and advice quality, not throughput | **Unchanged from P1** — 1.2–1.6 ha at 3 passes/plant/week, 3.6–4.8 ha at 1 pass/plant/week. The Phase-2 oversight target (one agronomist covering 100+ acres of crop, §10.7) is reached by adding robots or lengthening the visit cycle over that area, never by raising one robot's area |
| P3, arms live, crop work only | Above + **50%** of de-leaf/side-shoot volume | ~0.33–0.40 ha |
| P3, full scope | Above + **40%** of harvest volume as well | ~0.18–0.22 ha |
| Hypothetical "all crop work + all harvest" at P3 cycle times | — | **~0.09–0.12 ha** (one robot would cover ~10% of a hectare of full-scope contact work; we do not propose full-scope contact work, with one robot or any number) |

**How one robot serves a whole farm: a continuous, priority-scheduled rotation.** The robot is never assigned to a fixed route. It runs one continuous mission loop, re-prioritised every time the event engine (§7) updates, in this strict order:

1. **Event interrupts** — a suspected virus or quarantine-class disease flag, an alarm from a fixed node (§5), a safety or climate exception. The robot abandons the current task at a safe point, drives to the plant or zone and executes the targeted protocol (confirmation imagery, posed underside views, sampling per §10.6).
2. **Work tasks due** (Phase 3, when the arms and tools come in; in Phases 1–2 this slot holds only scheduled posed-view, trap-card and phenotyping tasks) — de-leafing, side-shoot work, robot leaf sampling and harvest windows, each with a due-by date from the agronomist's envelope (§10.5) and each only inside its permitted operating window (dry canopy, no crew in the path, §10.8).
3. **Scouting rotation** — the background task that fills every remaining minute, sweeping rows in a stratified order so that no plant goes unimaged longer than the cycle time for the farm's size.

**Scouting cycle time, as a function of farm area** (from the capacity rows above, at 90% uptime, one pass per plant):

| Farm area served by one robot | Drive-by imaging cycle (every plant imaged within) | Scouting mode |
|---|---|---|
| ~0.5 ha | ~1 day | Full census every pass; 3 passes/week achievable on the whole area |
| ~1 ha | ~1.5–2 days | Full census; 1.5–3 passes/week depending on contact-task load |
| ~2 ha | ~3–4 days | Full census, slower; contact work restricted to a declared share of rows |
| ~5 ha | ~7–10 days full census | Risk-weighted prioritisation: high-risk blocks (screen edges, gables, previous hotspots, young plantings) on a short cycle, remainder on **stratified sampling** with the sampled fraction and its confidence stated in the dashboard |

Cycle time is therefore a published, measured output of the schedule, not a claim. The scheduler reports, per zone, *time since last imaged* and *time since last contact task*, and raises an event when either exceeds the agreed envelope — which is the honest way for a single robot to be held to a coverage promise on a large farm.

**What a second or third robot buys.** Nothing about the architecture changes: both run the same farm map, the same registry and the same dock protocol (an additional robot needs an additional charge bay, no other site work). What they buy is purely cadence and contact throughput — roughly linear until paths saturate: a second robot halves the scouting cycle in the table above, or doubles the share of de-leaf/side-shoot/harvest volume taken off the crew; a third does it again. Traffic management on shared paths (pass-and-wait at row heads, path reservation) is in scope from P3 only if you choose to add a robot, and is **not** on the critical path for the single-robot system. Our recommendation is to prove the single robot through Gate 3 and add capacity only against measured demand.

**Human comparison, stated plainly.** A trained worker de-leafs at ~3 s/leaf including movement and picks at ~5–8 s/fruit. At P3 cycle times one robot delivers the equivalent of roughly **0.25–0.35 FTE of tomato crop work**, offsetting that against ~63 h/week of machine availability versus ~45 h/week of a crew member. Halving effective cycle time (the P4 engineering target) moves that to ~0.5–0.6 FTE. Any proposal that implies one robot replaces one worker is wrong by a factor of three or more.

The value case therefore rests on **partial-scope contact work** — a defined share of de-leafing, side-shooting and harvest, agreed per season — plus labour scarcity, night-window work, consistency of crop work, per-plant data value and early detection, where a single robot already delivers whole-farm coverage. It does not rest on hour-for-hour parity with a crew member. §11 carries the single-robot scope and cadence from these tables; §10.7 derives the labour KPIs from them.

### 10.3 Biosecurity: a Phase-2 bench gate that Phase 3 cannot open without

Phases 1 and 2 never touch a plant. Stem diameter comes from a structured-light/stereo profile, leaf temperature from radiometric IR at standoff, and the chlorophyll index from multispectral imaging calibrated against your agronomist's handheld meter — so the first plant-to-plant contact in this programme happens in Phase 3, with a protocol that has already been proven off-crop. That sequencing is a deliberate biosecurity decision, not an omission. Tobamoviruses (ToBRFV, ToMV/TMV, PepMV) transmit mechanically on tools and clips; effective virucidal disinfection needs a defined agent at a defined dwell time (~1% available-chlorine NaOCl, or a quaternary-ammonium/peroxygen product per label, **≥60 s contact**), which cannot sit inside an 8–16 s cycle. The protocol is therefore built and validated during Phase 2, on the bench rig and in a test bay alongside the arm and end-effectors, and a passing validation is a pre-condition for every Phase-3 contact task.

**Engineering answer (Phase-2 deliverable, shipped as part of the Phase-3 tool set):** a **multi-tip carousel** — 8 contact tips per tool head. A tip contacts a defined number of plants, then rotates into a heated soak cell for ≥60 s while the next tip works; a wipe-and-air-knife stage prevents drip-through onto the crop. Policy options, selected with your agronomists:

| Policy | Sanitation time per operation | Use case |
|---|---|---|
| Per-plant tip change | ~1.5 s amortised (8 tips, 60 s soak) | Default for every Phase-3 contact tool and cutting task in any house with virus history |
| Per-row | ~0.2 s amortised | Only where a randomised PCR survey (§10.6) shows zero tobamovirus prevalence |
| Non-contact fallback | 0 s | **The whole of Phases 1–2**, and the permanent fallback for any Phase-3 tool that fails validation. Stem diameter by structured-light/stereo profile; leaf temperature by radiometric IR at standoff; chlorophyll index from multispectral imaging against the handheld-meter calibration |

**Validation test (Phase-2 gate, scored before any Phase-3 contact is permitted):** tool tips and blades spiked with ToMV and ToBRFV inoculum; RT-PCR swabs before and after the sanitation cycle (n≥30 per agent/dwell combination); plus a **sentinel-plant trial** — virus-free indicator plants contacted by sanitised tools after a known-positive plant, assayed at 14 and 28 days.

**Gate condition.** If the protocol does not validate to **zero sentinel transmission and ≤2% tool-swab positive rate**, the leaf-clip contact sensor and the stem calliper stay **permanently on the non-contact fallback** — which is in any case what Phases 1–2 run — and Phase-3 cutting tasks are restricted to per-plant tip change only.

**KPIs:** tool-swab positive rate (bench rig in Phase 2, in-crop from Phase 3); new-infection incidence (adjudicated, lab-confirmed) in robot zone versus control; sanitation cycle compliance rate.

### 10.4 Phase structure, gates and schedule

| Phase | Scope | Duration (est.) | Exit gate |
|---|---|---|---|
| **P0** Discovery, survey & baseline | Bay metrology, **path and floor-surface survey** (width at the narrowest point, surface type per path — sand, soil, gravel, tarpaulin/mulch film, concrete — cross-slope, soft or waterlogged patches, drip-lateral and hose crossings, row-head turning space), **minimal site-prep list** (dock power point, row-end markers/tags, hose-crossing protectors, light levelling or compaction only where the main path is very soft), crop calendar, labour baseline, network/power audit, **climate/fertigation controller API audit**, safety walkthrough, **published throughput model (operations/ha/week vs robot-hours, plus single-robot scouting cycle time for your area)** | 4–6 weeks | Signed ConOps (§2); dimensional + interface spec frozen; **surface-tagged farm map and traction/turning-zone plan agreed**; pilot bay selected; baseline labour, yield and grade data in hand; throughput model with sensitivities published; controller API terms and licence conditions known |
| **P1** See and learn (no arm, no plant contact) | Fixed IoT network (§5); **the robot** — wheeled skid-steer base, camera mast carrying RGB-D, thermal, multispectral, LiDAR navigation and a mast micro-climate head, **no arm and no plant contact**; **map-based localisation and in-row row-following across every floor surface on the site**; autonomous docking; plant registry and per-plant digital twin; detection v1 and first phenotyping models (head advance, leaf size/area, **chlorophyll index from imaging calibrated against the agronomist's handheld meter**, leaf temperature from thermal, stem diameter from images, fruit/flower count and ripeness, symptom triage); dashboards; agronomist labelling and rule-authoring loop; event engine in **advise** mode; **virus-suspect plants flagged and mapped, with the leaf sample taken by a staff member the flag directs (§10.6)**; **safety case v1** | 6–8 months, spanning one crop cycle | Detection gates passed on 95% CI lower bound (§10.6); lead time proven (disease flagged 3–10 days earlier than the scouting baseline); registry coverage ≥95% / ID persistence ≥98% over 8 weeks; uptime ≥90%; **localisation ±3–5 cm and in-row lateral hold ±2–3 cm demonstrated on every surface class in the P0 survey, with no tarpaulin/film damage and no bogging**; **autonomous dock-and-charge success ≥99%**; **safety case signed off before any unattended night running** |
| **P2** Sharper AI & advice at scale (still no arm) | Models retrained on your own seasons of data — higher precision, **committed recall**, fewer false alarms; growth, yield and disease-risk **forecasts**; climate and fertigation advice in **approve-to-act** mode (recommendation plus a one-click approval, still no write access to the controller); L1/L2 events; the **agronomist-oversight trial** — the AI checks every plant and the agronomist reviews only flagged plants, measured against the target that **one agronomist oversees 100+ acres (≈40 ha)**. In parallel and **off-crop**: arm, tool changer and end-effectors built and trialled on the bench and in a test bay, and the **tool-sterilisation protocol validated (§10.3)**, so Phase 3 starts with proven hardware | 6–12 months | Detection precision/recall and forecast gates (§10.7); false-alarm reduction at equal or better recall; recommendation quality and acceptance gates (§10.7); **agronomist review time per flagged plant measured and the 100+ acre oversight ratio demonstrated or honestly bounded, with the robot count and visit cycle that area needs stated**; registry ≥95% / ≥98% over a full crop cycle; **sterilisation protocol validated on the bench (§10.3)**; arm and each end-effector passing its bench and test-bay safety and plant-damage criteria; uptime ≥93%; reportable injuries 0 with near-miss channel demonstrably working |
| **P3** Hands: arms, tools and harvest | **Two arms + tool changer and the full tool set, in the crop for the first time** — de-leafing, per-crop side-shoot/truss pruning, selective harvest (tomato/capsicum/cucumber), leaf-clip contact sensing, stem calliper, micro-sprayer **after the compliance gate (§10.8)**, pollination head, leaf-punch lab sampler, sterilisation station; **the single robot running the full §10.2 rotation over the whole farm area under one priority scheduler**; guardrailed L3 within envelopes (§7, §9); write access to climate/fertigation **after the cyber gate (§10.8)**; multi-robot traffic management built **only if you elect a second robot** | 12–24 months | **Each task goes live only after it passes its own safety and plant-damage gate:** per-crop task success and defect gates (§10.5); head/truss removal defects ≤0.05%; wound-related disease incidence not elevated vs control; **spray compliance package signed**; **harvest completeness** ≥ gate (§10.7); grade-out damage ≤3%; gleaning labour quantified; **yield +2–6% cumulative versus control bays**; **throughput model validated to ±25% by measured cycle times** (not "beats manual"); **whole-farm rotation trial passed — 4 weeks continuous single-robot duty with measured scouting cycle time, event-interrupt response time and zero coverage-envelope breaches**; MTBI ≥40 h |
| **P4** Scale & extend | Further bays/sites, cut flowers (rose, gerbera), multi-farm federation (**subject to §10.11 consent**), third-party tools, **optional additional robots for cadence** | Rolling | Commissioning of a new bay **by configuration only within the stated dimensional and surface envelope** (§10.12) |

Phases overlap: the contact-free robot is in the house imaging and learning through Phases 1 and 2 while the arm, tool changer and end-effectors are on the bench and in the test bay, and that arm retrofits to the same chassis when Phase 3 opens (§3, §4).

**Crop-calendar anchoring.** Phase starts are tied to crop events, not month numbers. A P1 that straddles crop termination, the steam/chemical sanitation window and replanting would lose its registry evidence and would require the robot to be removed from the house. Nominal dates below assume a kickoff in April and an August transplant; they shift with your actual calendar.

```mermaid
gantt
    title Programme anchored to the crop calendar (nominal dates; shift with actual transplant)
    dateFormat YYYY-MM-DD
    axisFormat %b %y
    section Crop calendar
    Cycle A transplant              :milestone, 2026-08-01, 0
    Lowering starts                 :milestone, 2026-10-20, 0
    Peak harvest A                  :2026-11-15, 2027-05-15
    Crop termination A              :milestone, 2027-06-10, 0
    House sanitation (robot out)    :crit, 2027-06-10, 2027-07-10
    Cycle B transplant              :milestone, 2027-08-01, 0
    section Long-lead items
    Long-lead order and import      :2026-04-15, 2026-08-15
    section Phase 0
    Discovery, survey, baseline     :2026-04-01, 2026-05-15
    section Phase 1
    Fixed IoT network               :2026-05-01, 2026-07-15
    Rev A chassis build and bringup :2026-05-01, 2026-08-15
    Registry, dashboards, labelling :2026-08-15, 2026-11-15
    Detection v1 and blinded trial  :2026-09-01, 2026-12-01
    Safety case v1 and sign off     :2026-09-15, 2026-11-30
    Gate 1 review                   :milestone, 2026-12-15, 0
    section Phase 2
    Retrain on your own season data :2026-11-01, 2027-07-01
    Forecasts and approve to act    :2027-02-01, 2027-10-01
    Agronomist oversight trial      :2027-06-01, 2027-10-15
    Rev B arm and tools on the bench:2026-11-01, 2027-08-01
    Sterilisation validation rig    :2027-01-01, 2027-06-01
    Gate 2 review                   :milestone, 2027-11-15, 0
    section Phase 3
    Rev B arm in crop pruning trials:2027-11-15, 2028-04-01
    Spray compliance package        :2027-12-01, 2028-03-01
    Rev C harvest head              :2028-01-01, 2028-06-01
    Cyber review and pen test       :2028-01-01, 2028-03-15
    Whole farm rotation trial       :2028-04-01, 2028-09-01
    Gate 3 review                   :milestone, 2028-10-15, 0
```

**Sanitation-window plan.** Before steam or chemical house disinfection the robot, dock, chargers and all fixed nodes with non-sealed enclosures are removed to the service bay; **fixed localisation furniture — row-end marker posts with their AprilTag/QR targets, plant-ID tag anchors and hose-crossing protectors — is left in place and re-surveyed after, since the farm map and in-row navigation depend on it**. Budget 5 working days out, 5 days back including re-calibration, **map and surface-tag re-survey (a steamed or re-laid floor changes traction and turning behaviour)** and registry re-initialisation. Registry ID evidence restarts at replanting — hence the risk statement in §10.12.

**Long-lead items and hardware revisions.** Indian import of an industrial arm, Jetson-class compute and depth/thermal cameras runs 10–18 weeks door-to-door including customs clearance, and thermal cores can require end-use documentation. Long-lead items are committed in P0, before the chassis design is frozen, against the §4/§5 technical shortlist.

| Item | Lead time (est.) | Revision tested at |
|---|---|---|
| Collaborative/industrial arm (UR/xArm/Kinova class) | 10–16 wk | Rev A bench, Rev B bench and test bay in P2, in-house from P3 |
| Jetson AGX Orin + carrier | 8–14 wk | Rev A |
| RealSense D405/D435, OAK-D | 6–10 wk | Rev A |
| FLIR Boson/Lepton radiometric core | 12–18 wk (end-use docs) | Rev A |
| BLDC hub-motor drive units, FOC controllers, all-terrain tyres | 8–14 wk | Rev A, re-tested per surface class |
| Chassis fabrication, mast/lift, stabiliser legs | 8–12 wk local | Rev A → B → C |

Three prototypes: **Rev A** (contact-free scouting through P1 and P2, Gate 1), **Rev B** (arm, tool changer and end-effectors, built and validated off-crop during P2 for Gate 2, then in the crop from P3), **Rev C** (P3 harvest head + whole-farm rotation, Gate 3). Gate tests are run on the revision named here, not on a lab mule.

### 10.5 Per-crop task definitions and defect classes

One "pruning success" KPI across three crops hides three different tasks and three different failure economics. Over-deleafing in high-wire tomato reduces fruit size and sugars and exposes trusses to sunscald; stubs and torn epidermis are classic entry points for *Botrytis* stem lesions and *Didymella*; removing a head or a truss is a total or near-total plant loss.

These are Phase-3 tasks. The criteria and defect classes below are agreed with your agronomists in Phase 1, used to score the bench and test-bay trials in Phase 2, and then applied task by task as each one goes live in Phase 3.

| Crop | Robot tasks (Phase 3) | Success criteria | Separate near-zero-tolerance defects |
|---|---|---|---|
| Tomato (high-wire) | De-leaf below truss N; side-shoot removal | Cut within 5 mm of stem collar; **stub ≤3 mm**; no epidermis tear >2 mm; no contact with truss or head; leaf count/plant stays within agronomist envelope | Head removed; truss removed or severed; stem girdled |
| Capsicum | Early side-shoot removal to 2–3 stems; selective lower-leaf removal only | Shoot removed at base, stub ≤3 mm; no damage to retained stems or nodes | Retained stem removed; flower/fruitlet knocked |
| Cucumber | Shoot/tendril removal, fruit-set management per client SOP | Correct node identified; no tendril left wrapped on wire; no damage to retained fruitlet | Growing point removed |

**Leaf-area envelope.** Your agronomists state the permitted leaves-per-plant / LAI band by crop stage and radiation level. The robot's de-leaf planner treats this as a hard constraint and will stop and raise an event rather than breach it. Leaf removal tuned for robot reachability is **not** permitted to breach it — the P3 reachability benefit is taken only where the agronomy allows it, and we will report whether it materialises rather than assuming it.

**Wound-disease KPI:** incidence of wound-associated *Botrytis*/*Didymella* stem lesions per 1,000 plants, robot zone versus control, adjudicated weekly.

### 10.6 Detection scope and the statistical analysis plan

**Scope, split by what is actually observable.** Treating "whitefly/thrips pressure" as a precision/recall problem is the wrong metric type and partly the wrong physics.

| Category | Classes | Metric type |
|---|---|---|
| **A. Vision-detectable canopy symptoms** | Tomato: *Tuta absoluta* mines, late blight, powdery mildew (*Oidium neolycopersici*), *Botrytis* stem/fruit lesions, Ca/Mg/K deficiency patterns. Capsicum: *Leveillula taurica* chlorosis (flag only), bacterial leaf spot, blossom-end/sunscald, broad mite distortion. Cucumber: downy & powdery mildew, *Fusarium* crown wilt symptoms (flag only), gummy stem blight | Precision / recall, per class |
| **B. Trap- and tap-mediated pest pressure** | Whitefly, thrips, leafminer, aphid — the robot images yellow/blue sticky cards on a fixed schedule in every phase; flower-tap sampling at fixed quadrats is **done by a scout in Phases 1–2, on the robot's schedule and at the quadrats it names, because tapping is plant contact**, and moves onto the robot in Phase 3 | **MAE and Pearson/Spearman correlation vs manual card counts**, not precision/recall |
| **C. Underside / stem / growing-point classes** | *Leveillula* sporulation, whitefly scales, thrips in growing points — require a posed view. In Phases 1–2 that pose comes from the mast's upward-looking pan-tilt camera at standoff, which can look under an unobstructed leaf but cannot move one; the classes that need the leaf itself lifted wait for the **Phase-3 leaf-flip tool** | Precision/recall on posed views only, with pose attempt rate reported, and the standoff-only subset reported separately in Phases 1–2 |
| **D. Explicitly out of scope — not vision-detectable** | Root-knot nematodes, *Pythium*/*Phytophthora* root rot, *Fusarium oxysporum* and *Verticillium* vascular wilts, bacterial wilt (*Ralstonia*), root-zone nutrition/oxygen problems, substrate EC stratification below probe depth | Human and lab diagnosis; robot contributes only spatial clustering of secondary wilt symptoms |

Category D bounds the "knows every plant" claim in §1 and §7 and must be read with it.

**Statistical analysis plan.** Precision targets of 0.85 vs 0.90 vs 0.92 cannot be distinguished from a 200-event sample, so:

- **Pre-registered class list** (above) frozen at the P1 gate; classes added later are reported separately and do not count toward the gate.
- **Per-class sample size** from a power calculation: to show precision ≥0.85 with a 95% CI lower bound above 0.80 requires ~250 adjudicated positives per class; the adjudication queue is sized for that (and drives the agronomist hours in §10.10).
- **Gates pass on the lower bound of the 95% Wilson CI**, not the point estimate.
- **Two independent adjudicators**, with **Cohen's κ ≥0.70** required between them; below that, the labelling protocol is revised before the gate is scored.
- **Recall ground truth** comes from an **independent intensive reference sweep**: 20 fixed quadrats (10 plants each) swept destructively/lab-confirmed on a 2-weekly cycle by a scout who does not see robot output — not from the scouts being benchmarked.
- **Censored lead times:** detection is interval-censored by pass frequency. We report **interval-censored survival analysis** (median lead time with CI, both arms), plus the non-censored statistic **detection rate at 7 days** for each arm. Cases detected by neither arm before the reference sweep are retained as right-censored, not dropped.

**Virus pathway — two separate KPIs.** The robot's role is **flagging, directing the sample and spatial epidemiology, not diagnosis**. In Phases 1 and 2 the robot flags and maps the suspect plant and **a staff member takes the leaf sample that the flag directs**, with the registry ID printed on the bag label; the robot's own leaf-punch sampler arrives in Phase 3 and removes the walk, not the lab step.

| KPI | Definition | P2 | P3 |
|---|---|---|---|
| Confirmation precision | lab-confirmed / robot-flagged suspicions sampled (staff-taken in P1–P2, robot leaf-punch from P3) | ≥0.40 | ≥0.60 |
| Detection sensitivity | robot-flagged (or robot-sampled-positive) / positives found by a **randomised RT-PCR survey of asymptomatic plants** (n=200/month) | report | ≥0.50 |

Diagnostic ladder: field lateral-flow as triage only (tobamovirus strips cross-react within the genus — they identify the group, not ToBRFV versus ToMV/TMV); **RT-PCR or LAMP for species identification**; begomoviruses (TYLCV) are not covered by common strips at all and go straight to PCR/LAMP. Sampling protocol (staff-executed on the robot's flag in Phases 1–2, robot leaf-punch sampler from Phase 3, same protocol either way): youngest fully expanded leaf plus one symptomatic leaf, two plants either side of the flagged plant, bagged and labelled with registry ID, chain-of-custody logged, **lab turnaround target ≤72 h**. On confirmation: your roguing/destruction SOP executes (plant and neighbours bagged in situ, tools quarantined, zone flagged for per-plant tip change), plus any statutory notification your agronomy head identifies as applicable.

### 10.7 Pilot design and KPI table

**Site.** One contiguous bay of **2,000–4,000 m²**, single crop (preferred: high-wire tomato or coloured capsicum), uniform row length and trellis height, representative of your estate — not your best house. 10–15 m² serviceable area for dock, bench and spares.

**Zoning (randomised block).** Robot zone and control zone each **≥1,000 m² / ≥2,500 plants**, arranged as **4 randomised blocks per treatment** with **2 buffer rows** between blocks, interleaved across any known gradient (gable/gutter, screen edge). The robot does **not** drive control-zone paths during P1–P2 except on a declared, logged schedule, because its passes are themselves a disturbance and a potential vector.

**What a single bay can and cannot prove.** Pests and pathogens cross buffer rows; the same crew works both zones; agronomists cannot unlearn robot-derived advice.

| Endpoint | Attributable in one bay? |
|---|---|
| Labour hours by task, cycle times, robot-hours delivered | **Yes** |
| Detection precision/recall and lead time vs adjudicated ground truth | **Yes** |
| Tool-swab positive rate, sanitation compliance | **Yes** |
| Wound-related lesion incidence (direct mechanical effect) | **Partly** — reported with the confound stated |
| Disease incidence, virus spread, yield, quality uplift | **No** — the Phase-3 yield target of +2–6% is *measured* against the control bays in this pilot and reported as an indicative in-bay result, but attributable proof is deferred to a multi-compartment P4 trial (separate climate compartments, ≥2 per arm), with a stated minimum detectable effect; we will not claim these from the pilot |

**Baseline period.** 4–6 weeks before intervention: scouting hours and date-first-seen per incident; de-leaf/side-shoot hours; lowering/clipping hours; harvest hours and kg; grade-out and damage; spray events and volumes; climate and fertigation logs. Hard prerequisite. Baseline **absolute** hours (our estimate, to be replaced by measurement) per 1,000 m²/week, tomato peak: harvest 14–20 h; de-leaf + side-shoot 6–9 h; lowering/clipping 5–8 h; misc 3–5 h; spraying 0.5–1 h; **scouting 0.5–1.5 h**. Scouting is 2–4% of touch labour — so "60% of scouting labour displaced" is **0.3–0.9 h/1,000 m²/week** in absolute terms, and we state it that way.

**Blinded scouting comparison.** First 8 weeks of P1: scouts and robot cover the same rows independently, neither seeing the other's output before submission.

**KPI table.** Definitions per §10.1.

| KPI | P1 | P2 | P3 |
|---|---|---|---|
| Detection precision, Cat A classes (95% CI lower bound) | **≥0.70** — aligned to §1.6's committed Phase-1 figure. Recall in P1 is **reported with its CI but is not a gate**, per §1.3's statistical argument (bounding recall at 0.80 ±0.10 needs ~60 confirmed positives, and at 2% prevalence random sampling to find them needs ~3,000 tests); the ≥0.70 recall gate shown in the next row is therefore **exploratory in P1 and becomes committed at P2** once prevalence and test volume are measured. The diagnostics volume is **120-180 confirmation tests plus ~40/month negative-arm tests in P1 (§1.7), rising to ~200 assays/month in P2-P3 (§10.6, §10.11)** — the two figures are sequential, not alternatives, and both are carried in §11.9 | ≥0.85 | ≥0.88 |
| Detection recall vs reference sweep (CI lower bound) | ≥0.70 | ≥0.80 | ≥0.83 |
| Trap-count agreement (MAE / correlation vs manual) | report | ≤25% / r≥0.8 | ≤20% / r≥0.85 |
| Detection rate at 7 days, robot vs scouts | report both | +15 pp | +20 pp |
| **False alarms per 1,000 plants imaged per week** (the Phase-2 headline: retraining on your own seasons has to cut the noise, not just raise precision on paper) | report, sets the baseline | **≤50% of the P1 rate at equal or better recall** | ≤40% of the P1 rate |
| **Forecast error, 4-week horizon** (weekly head extension and truss-set / yield) | n/a — forecasts are not a P1 deliverable | ≤15% MAPE on head extension and truss-set; ≤12% MAPE on yield, vs measured | same or better, re-fitted on a second season |
| **Disease-risk forecast, 7 days ahead** — lift over the zone's base incidence rate | n/a | report with CI | ≥2× base rate |
| **Agronomist review time per flagged plant / area one agronomist can oversee** | report (the robot checks every plant; the review load is measured from week 2) | ≤90 s per flagged plant, and **a 100+ acre (≈40 ha) equivalent review load demonstrated** — stated together with the robot count and visit cycle that area needs, because one robot does not cover 40 ha | sustained over a full crop cycle at Phase-3 flag volumes |
| **Approve-to-act: recommendations approved and actioned inside their due-by window** | n/a — P1 is advise-only | ≥80% | ≥85% |
| Registry coverage / ID persistence | ≥95% / ≥98% over 8 wk | ≥95% / ≥98% over full cycle | same |
| Weekly head extension agreement (Bland-Altman) | bias ≤0.5 cm, LoA ±2.5 cm | ±2.0 cm | ±2.0 cm |
| Stem-diameter agreement (fixed locus, fixed time window) | bias ≤0.2 mm, LoA ±0.6 mm | ±0.5 mm | ±0.5 mm |
| Robot-delivered crop-work hours (human-equivalent) | n/a — no arm | n/a — no arm | ≥20 h/robot/wk |
| Absolute labour hours displaced per 1,000 m²/wk (and % of named denominator) | 0.3–0.9 h (≥60% of scouting) | 0.5–1.2 h — **scouting, recording and decision time only; Phase 2 releases no hands-on crop-work hours, because there is no arm.** Read with the oversight ratio above, which is where the Phase-2 labour value actually sits | 12–18 h (≥35% of **harvest + crop work**) — **within the robot's served area per §10.2, i.e. ~0.18–0.22 ha at full P3 scope; the farm-wide figure is this times the served fraction, and we report both** |
| Task success per §10.5 criteria | n/a | bench and test-bay criteria only, per task, as its go-live evidence | ≥85% at each task's go-live, ≥92% at Gate 3 |
| Crop damage rate (excl. defect classes) | n/a | bench only | ≤2% at go-live, ≤1% at Gate 3 |
| Head/truss/growing-point removed in error | n/a | bench only | ≤0.05% at go-live, ≤0.02% at Gate 3 |
| **Harvest completeness** (gate) | n/a | n/a | **≥60% committed, ≥75% stretch** — consistent with §4.11's net harvested fraction of 0.63-0.69 at Phase 3 and §1.6's 50-75% harvest rate against ripe fruit present. A ≥75% *gate* would sit above the design target and would fail a correctly performing machine at its first gate review |
| Left-behind ripe fruit rate / over-ripe or dropped loss | n/a | n/a | ≤20% / ≤3% |
| Gleaning labour hours per 1,000 m²/wk | n/a | n/a | report, ≤4 h |
| Harvest success per attempt (diagnostic) / attempt rate | n/a | n/a | ≥80% / report |
| Cycle time (effective, incl. travel & sanitation) | n/a | bench-measured only, reported against the §10.2 budget | ≤11.5 s/cut and ≤16 s/fruit, measured in crop |
| **Yield uplift versus control bays (cumulative)** | n/a | information and forecast effect only — reported, not gated, and expected to be small | **+2–6%** |
| **Scouting cycle time** — every plant in the served area imaged within | report, target ≤2 days at pilot-bay scale | ≤2 days | ≤2 days at pilot scale, and **published as a measured function of served area** per §10.2 |
| Coverage-envelope breaches (zone exceeding its agreed time-since-last-imaged / time-since-last-contact-task) | report | ≤2 / month | 0 |
| Event-interrupt response (flag raised → robot at the plant, inside its permitted window) | report | ≤4 h | ≤2 h |
| Localisation accuracy / in-row lateral hold | ±3–5 cm / ±2–3 cm | same | same |
| Autonomous dock-and-charge success | ≥99% | ≥99.5% | ≥99.5% |
| Unplanned immobilisations per 100 robot-hours (bogged, wheel-slip stall, lost localisation) | ≤1 | ≤0.5 | ≤0.2 |
| Floor-covering damage events (tyre scrub tear or rut in tarpaulin/mulch film, sand dig-in) per 100 robot-hours | **0** | **0** | **0** |
| Uptime | ≥90% | ≥93% | ≥95% |
| MTBI | ≥8 h | ≥20 h | ≥40 h |
| Remote-recovery rate | ≥50% | ≥70% | ≥85% |
| Unattended autonomous hours per night / time-to-safe-state | ≥3 h / ≤10 s | ≥5 h / ≤10 s | ≥6 h / ≤10 s |
| Recommendation volume per 1,000 m²/wk | report | report | report |
| Recommendation acceptance (with rejection-reason taxonomy) | ≥60% | ≥70% | ≥80% |
| Non-obvious recommendations ("agronomist did not already know") | report | ≥25% | ≥30% |
| Flagged condition resolved within 7 days of accepted action | report | ≥60% | ≥70% |
| Time-to-notify / time-to-decision (business-hours clock) / time-to-act, L2 | report | ≤15 min / ≤8 bus-h / ≤4 h | ≤10 min / ≤4 bus-h / ≤2 h |
| L1 autonomous closure time (no approval needed) | ≤2 h | ≤1 h | ≤30 min |
| Reportable injuries / near-misses logged per 100 robot-hours | 0 / ≥1 | 0 / ≥1 | 0 / ≥1 |
| Tool-swab virus-positive rate / sanitation cycle compliance | n/a — nothing contacts the crop | ≤2% / ≥99% **on the bench rig (§10.3)** | ≤1% / ≥99.5% in crop |
| Beneficial-insect population index, robot vs control zone | n/a | n/a — no spraying in P2 | ≥0.9 |
| Data completeness (sensor-minutes received/expected) | ≥98% | ≥99% | ≥99.5% |

Phenotyping note: absolute "plant height" stops being meaningful once lowering starts, and manual tape repeatability is itself 1–2 cm. The agronomic quantity is **weekly head extension and internode length**, measured on **50 physically tagged plants/week** (numbered clip tags, read by the robot's camera as the registry anchor — row/position alone is not survivable in a lowered and leaned crop), stem diameter at a fixed locus **10–15 cm below the growing point** within a fixed 2-hour daily window to control for diurnal shrinkage. Agreement is reported as bias plus Bland-Altman limits of agreement against the stated reference and its own repeatability.

### 10.8 Operating-window, safety, spray and cyber gates

**Dry-canopy policy (24×7, split by task).** You do not work a wet crop. In a closed polyhouse the canopy sits near dewpoint at night, and de-leafing, side-shooting or harvesting wet foliage is a recognised route for *Botrytis*, *Didymella* and bacterial spread through fresh wounds; condensation also fouls optics.

| Window | Permitted |
|---|---|
| Night, canopy wet | Navigation and non-contact imaging only, with heated/purged optics. Thermal passes serve **condensation-risk and absolute leaf-temperature mapping** — CWSI-type water-stress inference needs daytime radiation and VPD and stays on day passes. |
| Night, after an active dehumidification window, dry-canopy interlock satisfied | Contact and cutting tasks permitted — **from Phase 3; in Phases 1–2 there are no contact tasks, so the interlock governs only optics and the imaging schedule** |
| Day, crew present in bay | Robot excluded from crew rows (path allocation below) |

The interlock (leaf-wetness sensor plus T/RH dewpoint margin, §9) is a hard gate in the scheduler, not advisory. Its duty cycle is what reduces contact-capable hours to 9–10/day in §10.2 once Phase 3 begins; through Phases 1–2 the night is fully available for imaging and navigation.

**Path allocation (pilot).** Crew window 07:00–16:00 in harvest rows; robot gets non-crew rows by block rotation during the day and the whole bay 19:00–06:00. The schedule is published weekly and is the input to the robot-hours figure in the capacity model. Deviations are logged as capacity loss, not as uptime loss.

**Unattended-operation escalation.** At P1 (MTBI ≥8 h, uptime ≥90%) expect 2–3 interventions per 24 h, most at night. Faults are classified by recoverability; unrecoverable faults trigger fail-safe park (mast lowered, drives disabled, strobe on, dock-return attempt; from Phase 3 the arm is retracted and braked as part of the same park) and an alert to the on-call rota: our field engineer on site Mon–Sat, with a named client duty person for nights and Sundays whose only task is to confirm the robot is safely parked. **No one is required to enter the house at night to recover a robot** — maximum acceptable overnight stoppage is the remainder of the night, and the SLA is recovery by 08:00 next working day.

**Safety case: a pre-condition gate before any unattended operation.** Not a KPI — a gate. Required and independently signed off before the first unattended night run of the contact-free robot in Phase 1, and **re-run and re-signed before the first arm movement in the crop at the start of Phase 3**, before the first spray, before the first high-mast work on stabiliser legs, and before any second robot is introduced:

- Hazard analysis to **ISO 12100**, with the hazard log closed out.
- Functional safety for stop and speed-and-separation functions rated and **verified by test** to **PL d / Cat 3** (ISO 13849-1) or equivalent.
- **ISO 18497**-style autonomy and safety assessment for the agricultural-machine context, plus the driverless-industrial-truck requirements relevant to a wheeled base (speed-and-separation on shared paths, warning means, emergency stop reachable from the ground, parking brake on power loss).
- **Stability case for the wheeled base, verified by test:** tip-over margin at worst-case arm extension × path cross-slope × soft/sandy ground; the interlock that permits driving only with the mast lowered (except slow creep); mandatory stabiliser-leg deployment and IMU levelling before high-mast work; behaviour on a detected wheel-slip or one-wheel sink event.
- Electrical and **EMC conformity for India** (BIS/CE-equivalent test reports), IP-rating evidence for washdown and humidity.
- House access control and lockout: interlocked door sensors, occupancy detection, posted operating windows, physical key/lockout for maintenance.
- Independent sign-off (your safety officer plus our compliance engineer) recorded in the gate minute.

**Reporting culture.** "Zero safety incidents" with no denominator discourages reporting. The gate is **zero reportable injuries plus ≥1 near-miss logged per 100 robot-hours** to prove the channel works, with all incidents normalised per robot-hour. **No-blame clause:** no crew member is penalised for reporting robot-caused damage or a near-miss, and the pilot carries a per-report recognition scheme agreed with your farm manager. Damage reported by crew is credited to the crew, not held against them.

**Spot-spray compliance gate (before any chemical is loaded).** Autonomous application sits under the Insecticides Act and **CIB&RC label conditions**: approved crop–pest–dose combinations only. The micro-sprayer is a Phase-3 tool, so this package is prepared alongside the Phase-2 bench work and signed before any Phase-3 spraying:

- Approved product list with label-conformant doses, countersigned by your agronomy head **per product**.
- **Re-entry interval enforced in the scheduler** — treated zones locked, re-entry time posted at the door and on the dashboard, override requires a named authoriser.
- House-occupancy interlock and lockout; no spraying with any person detected in the house or with a door unlocked.
- Drift and deposition test (water-sensitive papers, target vs adjacent-row deposition) with a pass criterion agreed at the gate.
- Operator and crew PPE and training records; residue-traceability logging to the standard your buyers audit (batch, product, dose, zone, timestamp, applicator).
- **IPM compatibility:** most commercial polyhouses run *Encarsia*, *Amblyseius*, *Orius*. Only beneficial-safe products are permitted; exclusion zones are maintained around release points; the beneficial-population index (§10.7) is monitored in robot versus control zone and a drop below 0.9 suspends spraying pending review.

**Cyber gate (before any write access to climate or fertigation, P3).** Threat model and data-flow diagram; OT/IT network segmentation with a one-way read path by default; per-service authentication and credential rotation; signed OTA with rollback; **third-party penetration test** with findings closed; documented manual-override and failback procedure that your grower can execute without us; setpoint rate-limits and absolute clamps enforced in two independent places (§7, §9). Write access is granted per-variable, revocable from the dashboard.

**Shadow mode, defined properly.** "Advise-only with logged counterfactuals" cannot prove a rejected recommendation would have worked, because the outcome is never observed. Shadow mode therefore measures: (a) **agreement rate** between the AI recommendation and the grower's independent action taken without seeing it; (b) **divergences with the grower's stated reason**, coded into a taxonomy; (c) where crop risk allows, **alternate-week A/B on low-risk setpoints** (e.g. night-temperature ramp rate, EC within an agreed band) in paired comparable compartments, which is the only part that yields real outcome data. Minimum 3 months and ≥40 decision events, accumulated through Phase 2's approve-to-act operation, before the P3 write gate.

**Controller dependency (P0 task).** Priva/Hoogendoorn/Ridder-class controllers expose limited, licensed APIs. P0 delivers: brand and firmware inventory for the site, documented read/write capability, licence conditions, contractual terms, and a written fallback (Modbus/OPC-UA gateway, or read-only plus human execution) if write access is unavailable or not permitted. This is a long-lead contractual item, not an engineering detail.

### 10.9 Our team and effort

The phases now load the team differently: Phase 1 is sensing, navigation and data, Phase 2 is model and forecasting work in the house with mechanical work on the bench, and Phase 3 is where the manipulation effort lands.

| Role | P1 FTE | P2 FTE | P3 FTE | Responsibility |
|---|---|---|---|---|
| Programme lead / solution architect | 0.4 | 0.4 | 0.4 | Gates, interfaces, §8 architecture, client interface |
| Mechanical / robotics engineer | **1.2** | 1.6 | 2.0 | Wheeled chassis and drivetrain (hub motors, tyres, suspension), mast/lift, stabiliser legs; from P2 on the bench: arm integration, end-effectors, tool changer, sanitation carousel, FEA and tip-over analysis |
| Motion-planning & controls engineer | 0.3 | 1.0 | 1.2 | Mast and pan-tilt pointing in P1; arm trajectory, compliance control and cut/grasp execution developed against the P2 bench rig and taken into the crop in P3; calibration throughout |
| ROS 2 integration engineer | 0.8 | 0.8 | 1.0 | Nodes, TF/URDF, navigation and localisation stack, row-following, mission/priority scheduler (multi-robot coordination only if a second robot is elected) |
| Embedded / IoT engineer (×2) | 2.0 | 1.6 | 1.5 | Node firmware, Rust edge services, CAN/EtherCAT, power & docking, OTA |
| Electrical / harness designer | 0.5 | 0.4 | 0.4 | Power distribution, EMC, harness, enclosure sealing |
| Fabrication technician | 0.8 | 0.8 | 0.8 | Build, rework, Rev A/B/C assembly |
| CV / ML engineer (×2) | 1.5 | **2.2** | 2.0 | Detection and phenotyping in P1; in P2 the retraining, forecasting and false-alarm work that is the phase's whole point, plus drift monitoring; cut/grasp-point models for P3 |
| Backend / data engineer | 1.0 | 1.0 | 1.0 | Time-series + registry stores, MQTT/ROS 2 bridges, dashboards, controller integration |
| Test / QA engineer | 0.4 | 0.6 | 0.8 | Test plans, gate evidence, regression on every Rev |
| Data-labelling operations | 0.5 | 0.8 | 0.6 | Queue management, QA of labels, κ monitoring, tooling |
| Horticultural technician (ours) | 0.5 | 0.6 | 0.8 | Tagging, reference sweeps, sampling chain; crop-work calibration for the P3 tools |
| Agronomy liaison | 0.5 | 0.7 | 0.5 | Translating your agronomists' rules into the §7 knowledge base; in P2, the approve-to-act review loop and the oversight trial |
| Field service engineer (resident) | 1.0 | 1.0 | 1.0 → 1.5 | Daily ops, preventive maintenance, incident logging, operator training |
| Safety / compliance engineer | 0.4 | 0.3, spiking at the bench gates | 0.4, spiking at each task go-live | ISO 12100/13849 work, §9 safety case, spray compliance, acceptance testing |
| Statistician / data scientist (part-time) | 0.2 | 0.3 | 0.2 | SAP, power calculations, gate statistics, forecast-error and oversight-ratio analysis, Bland-Altman |

**FTE-month roll-up** (feeds the §11 effort build-up directly): P0 ≈ 6 FTE-months; P1 (7 months) ≈ **90 FTE-months**; P2 (9 months) ≈ **135 FTE-months**; P3 (18 months) ≈ **290 FTE-months**. Total through Gate 3 ≈ **520 FTE-months**, plus hardware per §11. The field engineer is resident from first robot delivery through each gate; remote-only support is not credible for a first-of-kind machine in a humid, dusty house.

### 10.10 Client-side commitments

| Role | Commitment | Why |
|---|---|---|
| Lead agronomist | **8 h/week in P1**, **6–8 h/week in P2**, 5 h/week in P3 | Labelling, adjudication, rule authoring. P2 does not reduce this: approving or rejecting recommendations, checking forecasts against what the crop actually did, and running the oversight trial is the work that makes the phase's accuracy gains real. The adjudicated sample sizes in §10.6 set this number; the model's ceiling is this time. |
| Second agronomist / scout | 3–4 h/week | Independent adjudication (κ measurement) and reference sweeps |
| Farm manager | 2 h/week + gate attendance | Zone discipline, path allocation, labour-log accuracy |
| Crop workers (named 2) | Training + incident reporting (incentivised, no-blame) + **taking the leaf samples the robot's virus flags direct, to protocol, through Phases 1–2 (≈1–2 h/week in a flagging week)** | Dock discipline, **keeping main paths clear and passable (no loose crates, hoses coiled onto the fixed crossing protectors, torn floor covering reported)**, honest damage reporting |
| Maintenance / site services | **Minimal site preparation, per the P0 list (§10.4):** one power point at the dock location in the head-house, row-end marker posts installed where we mark them, hose-crossing protectors fitted at the fixed crossings, and light levelling or compaction of the main path only at the patches the survey finds very soft | This is the whole of the civil work. There is no rail, track or structural installation, and nothing is cut into or fixed to the house structure beyond the marker posts |
| Night duty contact | On-call confirmation only | Confirm safe park; **no night house entry required** |
| IT / OT contact | 8 h in P0, then on-call | VLAN, controller access, firewall rules, pen-test support |
| QA / packhouse | Grade data per harvest batch | Damage, grade-out and completeness KPIs |
| Agronomy head | Sign-off per spray product (before Phase-3 spraying); roguing SOP from P1 | Regulatory and biosecurity gates |

### 10.11 Service, data, IP and workforce

**Service and consumables (pilot).** On-site spares kit: one spare hub-motor drive unit with its FOC controller, **one spare tyre/wheel set** (and the airless/foam-filled alternative for comparison), one compute module, two camera sets, and — from Phase 3, when the tools reach the crop — one tool head plus consumable blades and tips. A single-robot deployment has no second machine to fall back on, so the spares kit and the response commitments below are the availability plan — which is also the strongest operational argument a client can make for electing a second robot later. Response: field engineer on site Mon–Sat; next-working-day on-site for any stoppage; 5-working-day replacement for a failed long-lead item from our stock (not from a fresh import). Consumable lines carried in §11: blades and contact tips, disinfectant, filters, sticky cards, flower-tap kits, **lab tests (RT-PCR/LAMP at ~200 assays/month in P2–P3)**.

**Liability.** Robot-caused crop damage is capped per incident and per phase — a cap that matters most from Phase 3, since nothing touches the crop before then and the Phase-1/2 exposure is driving and mast movement only — and and is carried by us within that cap; above the cap it is shared per §11. We carry public liability and equipment insurance naming your site; your crop insurance is not expected to cover robot-caused loss and should not be assumed to.

**Data, model and IP.** Your raw imagery, sensor data and agronomist labels remain **your data**. We receive a licence to use them to build and operate your system. Weights fine-tuned on your data are **exclusive to you for the pilot and for a stated exclusivity period**. **Multi-farm federation in P4 requires separate, explicit, written consent**, is opt-in per data class (imagery, labels, rule base, outcomes), uses a stated de-identification and aggregation method, and carries a commercial benefit back to you (structured as a fee reduction or a revenue share). No federation happens on the strength of this document.

**Workforce impact.** The programme targets displacing hours, and we are asking the same crop workers to report robot damage honestly; those two facts must be reconciled openly rather than ignored. Joint plan to be agreed at P0: the 2 named workers are trained and recognised as robot operators/supervisors (a distinct, higher-skilled role, not the same grade); displaced hours are first absorbed by reduced overtime and reduced contract-labour peaks rather than headcount cuts within the pilot period; any headcount change is your decision, announced by you, and not a pilot KPI.

**Training, documentation and handover, per phase.** P1: operator SOP, daily checklist, dashboard training (2 sessions), node maintenance manual, biosecurity SOP addendum, **flag-directed leaf-sampling SOP for the staff who take the samples**. P2: event-approval and approve-to-act workflow training, how to read and challenge a forecast (horizon, confidence, what drives it), false-alarm feedback loop, the review routine behind the oversight ratio, label-and-rule maintenance guide. P3: tool-change and sterilisation SOP, spray SOP with re-entry procedure, pruning-envelope configuration guide, per-task go-live checklists, mission-and-rotation scheduling guide (priorities, due-by windows, coverage envelopes, how to read time-since-last-imaged), path and surface-map maintenance guide (re-tagging a re-laid floor, adding a crossing protector), manual-override and failback runbook, full maintenance manual with service intervals, spares catalogue. Acceptance test at each gate: **a named member of your staff runs a full day's operation unaided**, which is the real handover criterion.

### 10.12 Governance, gate commercials and change control

- **Weekly ops review (45 min, video)** — uptime, MTBI, incidents and near-misses, adjudication queue, labelling throughput, path allocation for next week.
- **Monthly steering (90 min)** — KPI pack against §10.7, risk burn-down, capacity-model refresh with measured cycle times.
- **Gate review (half day, on site)** — formal pass/fail against §10.4 with measured numbers and raw data available, statistics per §10.6, safety sign-off where applicable.
- **Change control** — any change to scope, dimensional envelope, KPI definition or gate criterion goes through a written change request with effort and schedule impact, decided by a **two-person change board** (your farm/operations director and our programme lead); KPI-definition changes additionally require the statistician's note that the gate remains testable. No verbal scope change is actionable.
- **Shared artefacts** — one risk register, one KPI dashboard, one decision log, continuously visible to both sides.

**Gate-linked commercials** (detailed in §11; stated here so the gates have teeth):

| Gate | Milestone trigger | Phase cap / stop-loss |
|---|---|---|
| P0 signed | Discovery milestone, fixed scope | Capped at the agreed discovery scope |
| Gate 1 | Milestone on measured P1 KPIs | P1 capped; overrun beyond the cap is ours |
| Gate 2 | Milestone on P2 KPIs (model accuracy, forecast error, oversight ratio, approve-to-act) + validated sterilisation protocol and bench-passed arm and tools | P2 capped |
| Gate 3 | Milestone on harvest completeness + per-task go-live gates + spray/safety sign-off + validated throughput model | P3 capped |

Commercial figures will be provided separately on request.

**Failed gate.** A failed gate triggers one 4–8 week remediation sprint and a re-test, **carried by us where the failure is in our scope** (hardware, software, model performance, reliability) and shared where it is in agreed shared scope (e.g. agronomist labelling hours not delivered). If the re-test fails, either party may exit. **Exit/decommission clause:** we remove the robot, dock and non-fixed nodes within 15 working days and restore the house; fixed sensor nodes transfer to you or are removed at your choice; **all your data plus a documented export and the trained weights for your site are handed over**; software licences wind down with a 6-month read-only grace period on your historical data. Maximum client exposure at any point is the sum of milestones already paid plus the current phase cap.

**P4 commissioning claim.** Path width and surface, gutter height, trellis geometry and substrate systems differ house to house, so "no bespoke engineering" is not a claim we will make. The claim is **configuration-only commissioning within a stated dimensional, surface and traction envelope**:

- **Path width** ≥0.80 m at the narrowest point (the base is 0.65–0.75 m wide; wider paths are always fine).
- **Floor surface** any of: loose sand, soil, gravel, tarpaulin / plastic mulch film / ground cover, concrete, cocopeat spill, damp patches — surveyed and tagged per path at commissioning, because the turning policy is surface-dependent.
- **Cross-slope** ≤2% on paths driven with the mast up; **longitudinal gradient** within the ≥8–10% gradeability limit; no step or sill above the ground clearance (≥80–100 mm) other than drip laterals, hoses and film folds, which are crossed, or fixed crossings, which get protectors.
- **Row-head turning space** sufficient for a pivot or a slow multi-point manoeuvre at the end of each row, and a hard or compacted turning zone where the floor is film or loose sand.
- **Gutter height** 3.0–5.5 m, **row length** ≤100 m, **headland** ≥1.6 m.

Houses outside that envelope — paths narrower than the base, standing water or peat-soft ground that will not take ~50 kPa, steps, or row heads with no room to turn — require a mechanical variant (a narrower base, a 4-wheel-steer variant, or local site work) and are scoped as engineering work, not as a configuration.

### 10.13 Assumption register (check our arithmetic)

| Assumption | Value used | Source / to be replaced by |
|---|---|---|
| Plant density, tomato / capsicum / cucumber | 2.5 / 3.0 / 2.0 plants per m² | Your planting plan at P0 |
| Leaves removed per tomato plant per week | 2.5 (range 2–3) | P0 labour log + agronomist envelope |
| Side-shoots per tomato plant per week | 1.5 | P0 labour log |
| Tomato yield / mean fruit mass | 50 kg/m²/yr / 120 g | Your last 2 seasons |
| Harvest weeks per cycle | 46 (tomato) | Your crop calendar |
| Human effective rate: de-leaf / pick | 3 s per leaf / 5–8 s per fruit | P0 time study |
| Effective robot cycle incl. travel + sanitation | 11.5 s/cut, 16 s/fruit | Bench-measured during P2; measured in crop at Gate 3 |
| Robots in the capacity model | **1** | Single-robot baseline by design; a second or third robot is optional and only scales cadence (§10.2) |
| Row-head manoeuvre + row re-entry, amortised per operation | ≲0.3 s (100 m rows, ~0.3 m target pitch) | Measured at Gate 2, per surface class |
| Transit speed on main paths / in-row working speed | 0.8–1.0 m/s / 0.2–0.4 m/s | Measured in P1 on each surface class |
| Floor surfaces present and their share of path length | Per the P0 surface survey | P0 path and floor-surface survey |
| Area served by the one robot | Pilot bay 2,000–4,000 m², then per the §10.2 coverage table | Your farm map, agreed at P0 |
| Contact-capable robot-hours per day | 9–10 | Path allocation + dry-canopy interlock duty cycle, measured in P1 |
| Non-contact robot-hours per night | 4–6 | Measured in P1 |
| Uptime used in capacity model | 90% | Measured |
| Attempts per successful operation | 1.25 | Measured |
| Imaging passes per week | 3 | Agreed at P0 |
| Lab assays per month, P2–P3 | ~200 | §10.6 sampling plan |
| Adjudicated positives required per class | ~250 | Power calculation, §10.6 |

### 10.14 Risk burn-down by phase

| Risky assumption | Retired by | How it is tested |
|---|---|---|
| Robot fits and navigates your paths on **every floor surface** all season — loose sand, soil, gravel, tarpaulin/mulch film, concrete, cocopeat spill, wet patches — incl. dense canopy, and crosses drip laterals and hoses without snagging | P0 + P1 | Surface survey, then scheduled passes at three crop stages with clearance, traction, slip and localisation-error logging per surface class; film and sand inspected after every turning cycle |
| Skid-steer turning does not tear floor covering or dig into sand | P1 | Turning trials per surface class at row heads; floor-covering damage events per 100 robot-hours (gate: 0); surface-aware turning policy frozen in the farm map at the P1 gate |
| The wheeled base is stable enough for mast work to 4 m | P1 (safety-case gate, mast only) → **P3 (with the arm extended)** | Tip-over margin verified by test at worst-case arm extension × cross-slope × soft ground, on the bench and tilt rig during P2 and re-verified in house before the first Phase-3 arm movement; stabiliser-leg levelling and the drive-with-mast-lowered interlock tested as safety functions |
| **One robot can serve the whole farm on its own at a useful cadence** | **P1 (served-area scouting cycle) → P3 (full rotation)** | Measured scouting cycle time vs area, event-interrupt response time, coverage-envelope breaches, 4-week continuous single-robot rotation at P3 |
| **The robot does not amplify mechanical virus transmission** | **P1 by design (contact-free) → P2 (bench validation gate) → P3 (in crop)** | Phases 1–2 carry no tool contact at all; then spiked ToMV/ToBRFV swab efficacy (n≥30/condition) and the sentinel-plant trial on the P2 rig, which must pass before Phase 3 opens, and in-crop tool-swab rate plus robot-zone vs control new-infection incidence from P3 |
| Per-plant identity survives lowering and leaning | P1 (8 weeks) → **P2 (full cycle)** | Registry audit at weeks 1, 4, 8 against physical clip tags; full-cycle audit in P2; registry re-initialises after sanitation window |
| Detection reaches useful precision/recall on *your* cultivars and light | P1 | Blinded comparison + independent reference sweeps, CI-based criteria, κ≥0.70 |
| Your agronomists supply labels and rules at the required rate | P1 | Weekly labelling throughput, reviewed from week 2; sample-size burn-down chart |
| Night operation is agronomically acceptable | P1 (imaging) → P3 (contact work on a dry canopy) | Dry-canopy interlock duty-cycle logging from P1; wound-lesion incidence vs control once cutting starts in P3 |
| **Retraining on your own seasons of data actually raises accuracy and cuts false alarms** | **P2** | Held-out evaluation on a second season, precision/recall against the frozen P1 class list on CI lower bounds, false-alarm rate per 1,000 plants at matched recall |
| **Forecasts (growth, yield, disease risk) are accurate enough to act on** | **P2** | Rolling-origin backtesting plus prospective 4-week-horizon error against measured head extension, truss-set and yield; disease-risk lift over base rate |
| **One agronomist can oversee 100+ acres because only flagged plants need review** | **P2** | Measured review time per flagged plant, flag volume per hectare, extrapolated and then tested against the oversight target, reported with the robot count and visit cycle that area requires |
| **Approve-to-act advice is accepted and acted on, not quietly ignored** | **P2** | Acceptance rate with rejection-reason taxonomy, actioned-within-due-by rate, agreement/divergence coding per the shadow-mode method (§10.8) |
| Unattended night operation is safe and recoverable | P1 (safety-case gate) | ISO 12100/13849 verification, time-to-safe-state tests, remote-recovery rate, night escalation drill |
| Cutting works in canopy without unacceptable damage | P2 (bench and test bay) → **P3 (in crop, per task go-live)** | Per-crop task criteria (§10.5), defect classes, wound-disease KPI; each task passes its criteria off-crop before it is allowed near your plants |
| Spot spraying is legal, safe and IPM-compatible | **P3 (compliance gate)**, package prepared during P2 | Label conformance review, re-entry enforcement test, drift test, beneficial index |
| Virus pathway is operationally useful | P1–P2 with staff-taken samples → P3 with the robot's own leaf-punch sampler | Confirmation precision + sensitivity vs randomised PCR survey; in P1–P2 also the time from flag raised to sample bagged by staff |
| **Robot leaf-punch sampling is as clean and as representative as a staff-taken sample** | **P2 (bench) → P3 (in crop)** | Paired sampling trial, robot punch vs staff-taken leaf from the same plant, PCR concordance; sterilisation compliance per punch |
| Climate/fertigation integration is available, safe and delegated | P0 (availability) → P3 (cyber gate) | Controller API audit and licence terms; pen test; shadow-mode agreement + A/B on low-risk setpoints |
| Selective harvesting is **as throughput-predictable as modelled** | P3 | Harvest completeness, left-behind and loss rates, gleaning hours, cycle time; **throughput model validated to ±25%** |
| The single-robot priority rotation holds up under real event load (interrupts do not starve the scouting cycle or the work queue) | P3 | **4 weeks continuous single-robot duty over the whole served area**, with scheduler logs: cycle time achieved, interrupts served, tasks deferred past due, coverage-envelope breaches, intervention count |
| A second robot, if elected, adds throughput without path deadlock | Only if a second robot is elected (P3/P4) | Two-robot path-reservation and pass-and-wait trial, 2 weeks; measured against the single-robot baseline. Not on the critical path for the proposed system |
| 24×7 operation is sustainable (thermal, dust, condensation, charge cycles) | P3 | 30-day continuous run, MTBI and uptime, teardown inspection |
| Platform generalises to another crop/house | P4 | New-bay commissioning time within the §10.12 dimensional, surface and traction envelope; fine-tune-only model path |
| Disease, virus and yield **benefits** are real | **P4, multi-compartment** | Separate compartments, ≥2 per arm, pre-stated minimum detectable effect |

**On the brief of "no manual work": we will not claim it, and the arithmetic in §10.2 is why.** At P3 cycle times one robot delivers roughly 0.25–0.35 FTE-equivalent of tomato crop work, i.e. the full Phase-3 contact scope of §10.4 (half the de-leaf/side-shoot volume plus 40% of harvest, all of it arriving in Phase 3) over ~0.18–0.22 ha, or full-scope contact work over only ~0.09–0.12 ha. Displacing a large share of touch labour across a whole hectare is therefore **out of reach of this machine at these cycle times** — not something to be fixed by promising more machines. What one robot *does* cover on its own is the whole farm's sensing and decision layer plus an agreed, bounded share of the contact work; that is the proposal, and §11 carries exactly that scope. What we do claim: scouting at a density and consistency no crew can sustain, 2–3 days of detection lead time, per-plant records on every plant, work in night windows that labour law and crew availability close, and a defined share of de-leafing and harvest taken off the crew's peak. Round-the-clock operation is real but **task-split** — non-contact work through the night, contact work only on a dry canopy. Full elimination of manual labour is not real, and a proposal that promised it would not deserve your trust.

#### 10.2.1 Capsicum and cucumber capacity — derived separately, not scaled from tomato

§2.3 states that capsicum after stem splitting runs at **5.0-6.6 stems/m², roughly double tomato**, with worse occlusion and a ~210 mm stem pitch that position alone cannot resolve, and that it is "a distinct cycle-time case, not a variant of tomato". Because §11.10 scopes **3.0 ha of capsicum against 2.0 ha of tomato**, 60% of the modelled deployment area turns on that case. Capsicum and cucumber are therefore both derived here and carried into §11, in the same single-robot terms as §10.2: **area one robot serves at full Phase-3 scope**, and the scouting cycle it can hold over the whole crop area.

| | High-wire tomato | Coloured capsicum | High-wire cucumber |
|---|---|---|---|
| Stems/m² (§2.3) | 2.2-2.6 | **5.0-6.6** after splitting | 1.4-2.5 |
| Stems per 1,000 m² | 2,500 | **5,500** | 2,000 |
| Dominant contact task | de-leaf 2.5 leaves/plant/wk | **side-shoot ~2/stem/wk in the first 8 weeks**, minimal de-leaf | shoot/tendril/fruit-set, 4-6 ops/plant/wk |
| Contact operations / 1,000 m² / wk | ~10,000 | **~13,000** | ~10,000 |
| Effective cycle penalty vs tomato (occlusion, stem pitch, node fragility) | 1.0x | **1.25-1.45x** | 1.10-1.25x |
| Harvest | ~9,000 fruit/1,000 m²/wk | ~3,300 | ~4,000, **daily cadence** |
| **Area one robot serves at full Phase-3 scope** | **0.18-0.22 ha** | **0.13-0.17 ha** | **0.20-0.25 ha** |
| Scouting cycle one robot can hold over 1 ha of the crop (imaging + trap reading, no contact work) | ~1.5-2 days | ~2-3 days (more posed views: stem pitch, occlusion) | ~1.5-2 days |

Three consequences to carry forward. **(i)** Capsicum is the *worst* crop for this platform per unit area of contact work covered, not the easiest, and §11.10's 3 ha of capsicum should be re-weighted, or the contact-work share the one robot commits to on capsicum should be reduced accordingly. **(ii)** Cucumber's daily harvest cadence (§8.4) collides with the 9-10 h contact window: one robot cannot harvest a hectare of cucumber daily, so cucumber harvest is offered at Phase 3 only as a **declared share of rows on a declared cadence** (the rows are named in the schedule and the remainder stays with the crew), with a second robot as the optional way to raise that share. We will not describe it as whole-area cucumber harvest. **(iii)** Capsicum node brittleness (§4.5: a pull snaps the fork and costs several future fruit) makes the catastrophic-defect budget in §6.3 tighter on capsicum than on tomato, and §10.5's defect gates are stated per crop accordingly.

### 10.9.1 Our track record, and what the client should verify before signing

This document asks a commercial grower to put a first-of-kind machine into a 9-11 month commercial crop cycle, so it owes them a basis for believing we can build it. §11.16 discloses our own viability *risk*; this subsection sets out the evidence of capability alongside it, because that is the question a buyer's leadership will ask first and we would rather answer it unprompted.

**What we have built and can demonstrate:** embedded and edge fleets in production (ESP32 and Raspberry Pi device fleets with Rust edge services, LiDAR-based volumetric measurement, sensor networks and operator dashboards running unattended on industrial sites), including the specific capabilities this system depends on — signed OTA with staged rollback, store-and-forward through multi-day connectivity loss, device event logging and clock recovery after power cuts, and per-device telemetry at fleet scale. These are the parts of §8 and §9 we have shipped before.

**What we have not built:** a crop-work manipulator, a validated tool-hygiene protocol, a selective harvesting end-effector, or any ISO 10218 / ISO 3691-4 safety case. All of that — the arms, the tools, the hygiene protocol and the harvest head, now gathered into Phase 3 with Phase 2 used to prove them off-crop first — is new engineering for us, which is precisely why §10.4's gates are structured as stop-losses with phase spend caps and why §11.8(c) keeps the pilot asset on our balance sheet.

**What the client should ask for, and what we will provide before the LOI:** three reference sites with named contacts for the embedded/edge work, with permission to visit; the two senior hires named in §1.7's schedule-credibility paragraph (horticultural robotics and plant pathology) either made or offered, with CVs, since the roadmap is explicitly predicated on them; a bench demonstration of the §4.2 assist-arm A/B and the §4.8 hygiene rig before Gate 1 funding is released; audited accounts, runway and the escrow terms of §11.16; and the name of the third-party test house that will assess §9.1's safety functions. **If any of those cannot be produced, the honest reading is that this programme is not yet de-risked enough to leave Phase 1.**


## 11. Commercial model, value drivers, risks & asks from client

### 11.0 Basis of this section, and the one conclusion to read first

All quantities, specifications and benefit percentages below are **engineering estimates for planning**, built bottom-up from component classes we have specified and built on comparable embedded/robotics programmes. They are not commitments. No third-party figure is cited as fact; where we give a benefit percentage it is our estimate and it is labelled as one. Commercial figures will be provided separately on request.

Two principles govern how this commercial section is built, and we have applied both:

1. **We work from the price the client would pay, not from our build cost.** Every value case below is stated on the client's side of the transaction.
2. **We run the payback on cash out, not on ex-works.** Indian horticultural produce is nil-rated/exempt, so a polyhouse company generally **cannot claim input tax credit on GST on capital goods or on services**. Our terms are delivered-duty-paid (customs and freight on imported arms, cameras and safety scanners sit inside them, and we carry the landed uplift). GST is not inside them. So **client cash capex carries non-creditable GST on top of the delivered price**, and the same applies to a robotics-as-a-service fee. If the client's registration does permit input tax credit on capital goods, every payback below improves materially; we ask the question in 11.23.

**The honest headline.** We built this model to make the case and it does not make the case at the scale on the table today. On our assumptions, a single full-platform robot serving the 5 ha on the table **cannot pay back on Indian polyhouse crop economics at any scale** — the labour-economics assumptions that commercially available greenhouse robots are designed against are Northern European ones and do not hold in an Indian polyhouse, where crop labour is abundant and the crew is already on site. The business case does not live in labour substitution. It lives in **agronomic decision quality** — the yield and grade that a complete, per-plant, round-the-clock data layer protects. That single number, which we call the agronomic uplift and express as a percentage of crop revenue, decides everything: the platform needs roughly **6% of revenue** to clear a 14% cost of capital, and our conservative bottom-up estimate is **2.5-4.5%**. Measuring that number on your crop, on your records, is the primary purpose of the pilot in 11.8(c). We would rather tell you this now than discover it in year three of a rollout.

### 11.1 Bill of materials (structure), full platform (dual-arm pilot build, 1-5 units)

Configuration specified: dual-arm "Config B" of Sections 3 and 4 — tyre-based 4-wheel-drive skid-steer base, 0.3-3.2 m lift (0.3-4 m working height at the sensor head), two 6-DoF collaborative-class arms, tool changer with 5 tool-side units, full sensing payload of Section 5, plus in-row fruit logistics. The base is wheeled throughout: there is no rail, no rail retrofit and no rail-to-path transfer element anywhere in this bill of materials, and nothing in this section is priced against one.

| # | Subsystem | Reference parts / class |
|---|---|---|
| 1 | Mobility base: skid-steer chassis, 4× BLDC outer-rotor in-wheel hub motors (48 V class, sealed IP65+, hall sensors + encoder), FOC motor controllers on CAN, electromagnetic/regen braking + parking brake, 10-13 inch wide (≥ 90-100 mm) low-pressure all-terrain tyres with a foam-filled/airless option, suspension, hose-crossing protectors | geared BLDC wheel-drive units at the simpler end; sealed industrial outer-rotor hub motors with washdown-rated FOC CAN controllers and traction/slip control at the higher end |
| 2 | Vertical lift / mast (0.3-3.2 m, 25 kg payload, ball-screw or belt, counterweight, fail-safe brake) **plus 4× electric stabiliser legs / outriggers with IMU levelling, load sensing and a mast-height drive interlock** | profiled linear-guide and servo screw; screw-jack or electric-cylinder legs |
| 3 | Two 6-DoF arms | xArm 6 / myCobot Pro 630 / Kinova Gen3 Lite class pair at the simpler end; UR3e/UR5e-class pair with safety-rated firmware at the higher end |
| 4 | End-effector set + tool changer (5 tools: harvest gripper-cutter, pruning shear w/ 3-cartridge blade index, thermal contact probe, camera-wand, non-contact stem profiler) | ATI QC-11 / Schunk SWS / Stäubli-class robot-side ×2; Robotiq/OnRobot-class sensing fingers |
| 5 | Compute & control | Jetson Orin NX 16 GB + industrial carrier, single safety relay group, CANopen drives at the simpler end; AGX Orin 64 GB + x86 ROS 2 node + Pilz PNOZmulti / Siemens 1200F-class safety PLC + EtherCAT drives at the higher end |
| 6 | Cameras & sensors | 2× RealSense D405-class (in-hand), D435i/OAK-D-class (nav), FLIR Lepton 3.5 or Boson 320-class radiometric, snapshot multispectral (Silios CMS / MicaSense-class), **3D LiDAR for map-based localisation plus 2× 2D LiDAR for row-following and safety, IMU, wheel encoders and an AprilTag/QR reader for row-end-post and plant-ID fixes** (UWB/RFID row-ID optional), onboard T/RH/CO2/PAR, controlled LED + diffusers |
| 7 | Battery, BMS, charge dock | 48 V LFP 150-200 Ah, IEC 62619 cells, certified BMS, contact dock + 3-6 kW charger |
| 8 | Safety hardware | 1× safety laser scanner + safety-rated 3D sensor + dual-channel E-stop + bump strips + relays at the simpler end; 2× nanoScan3 / OS32C-class scanners + safety PLC at the higher end |
| 9 | Enclosure, harness, washdown cabinets, machining, cable management (IP54-65, Section 9) | — |
| 10 | **In-row fruit logistics**: 2× 20 kg crate cradles, load cells, crate ID, powered cradle lift/lower so the robot sets crates down at a row-head buffer itself (**no row-end transfer carriage and no transfer mechanism of any kind**) | — |
| 11 | Integration: assembly, calibration fixtures, FAT/SAT labour (per unit; NRE excluded) | — |

Notes that move the build:

- **Arm choice is the largest single lever in the bill of materials — and it is a Phase-3 line, not a Phase-1 or Phase-2 one.** Phases 1 and 2 ship **no arm and no plant contact at all**: the robot that goes on site in Phase 1 is the sensing configuration of 11.2, and Phase 2 adds model accuracy and forecasts to the same machine, not hardware. Arms and end-effectors are developed, bench-tested and trial-tested off-crop (or in a dedicated test bay) across Phase 2 so that they are ready to be fitted at the Phase-3 step. A safety-rated UR-class pair sits several capability tiers above the simpler pair on line 3, and the build scales with it. Our recommendation for the **Phase-3** field configuration is **one** mid-capability arm; the dual-arm bill of materials above is the pilot build against which that choice is measured.
- **The wheeled base moves cost out of the client's capex and into ours.** Four sealed hub drives, FOC controllers, traction control, the 3D-LiDAR/IMU/odometry localisation stack and the four stabiliser legs are a larger on-robot build than a guided base would be, and they are the reason the mobility and compute lines are what they are. In exchange the client buys **no track, no civil work and no structural retrofit** — the site-preparation line in 11.12 collapses to markers, hose protectors, a dock point and spot compaction. That trade is strongly in the client's favour and it is why we made it.
- **Tyres and traction are a wear and duty item, not a one-off.** Wide low-pressure all-terrain tyres at a ground-pressure target of ≲ 50 kPa, in a non-marking compound chosen not to cut mulch film, are consumables on a 5 ha duty cycle; the foam-filled/airless option trades rolling resistance and sand flotation for puncture immunity. Both options are carried in the consumables line of 11.9.
- **No spray module is in this bill of materials. Spot spraying is a Phase-3 option, scoped separately — it is not out of scope.** §2.5, §2.13, §4.5 (tool f), §9.5 and §10.4/§10.8 all carry it as in-scope **from Phase 3 only**, behind a compliance gate — there is no robotic spraying in Phase 1 or Phase 2, where crop protection is crew-applied and merely better targeted by the robot's diagnostics. Consequences carried forward: a spray hardware package plus its own NRE; the CIB&RC label-conformance, re-entry-interval enforcement, drift-deposition test, PPE and closed-transfer package in §9.5 and §10.8, which is **one-time compliance work incurred if the option is taken up, as §11.19 records**; and the §9.5 dock requirements (induction bowl, bunded rinse capture, eyewash and shower). **No benefit line in §11.11 derives from robotic spraying** — the crop-protection input saving there is crew-applied and diagnostics-driven only. If added later: 60 L tank, 8-bar diaphragm pump, 4-6 shrouded air-induction nozzles at VMD 150-250 µm, drift skirt, operator-exclusion interlocks, plus CIB&RC label compliance, documented re-entry intervals, an exclusion regime during and after application, PPE and a decontamination bay. Scoped separately and not in any value case below. **No benefit line in this section derives from robotic spraying.**
- **Phase-3 single-arm field configuration** (one arm, 3 tools, full sensing, fruit logistics) is a materially smaller build at a 20+ unit run, with a further design-to-cost target at 50 units/year (a target, not a commitment).
- **Volume vs scope.** The step from the pilot dual-arm build to a like-for-like dual-arm at 20+ units comes from volume pricing, sheet-metal instead of machined parts and in-house drive electronics; the further step to a single-arm 3-tool configuration at 20+ units is **scope removal, not volume**. Of the total reduction, roughly three-fifths is volume and design-to-cost and two-fifths is de-scoping.
- NRE (mechanical, controls, perception, Farm Brain, integration) is addressed in Section 10; the pilot in 11.8(c) covers a defined share of it.

### 11.2 Bill of materials (structure), non-contact scouting variant (the lean path, and our recommended first step)

No arms, no cutting, no plant contact of any kind. 2-DoF sensor mast, non-contact stem profiling, full imaging and climate payload, with the chlorophyll index derived from the multispectral imaging and calibrated against the agronomist's handheld meter rather than from a contact probe. **This is the Phase-1 and Phase-2 configuration**: it is what goes on site at the pilot and what carries the whole data layer and decision loop through Phase 2, and arms are fitted to it only at the Phase-3 step. It is the configuration whose economics come closest to closing today, and it is the smallest build in the family. Commercial figures will be provided separately on request.

| Subsystem |
|---|
| Mobility base (skid-steer, 4× BLDC hub drives, FOC controllers on CAN, all-terrain tyres) |
| Lift/mast to 2.6 m + 4 stabiliser legs |
| 2-DoF pan-tilt sensor head |
| Compute (Orin NX 16 GB + carrier) |
| Cameras & sensors (as line 6 above, less in-hand pair; 3D LiDAR, IMU, encoders and tag reader retained in full — localisation is not optional on a wheeled base) |
| Battery, BMS, dock |
| Safety (1 scanner + safety-rated 3D + relays + bump) |
| Enclosure, harness |
| Integration, FAT/SAT |

### 11.3 Fixed IoT network, edge and software

| Item | Scope |
|---|---|
| Climate nodes (ESP32 + SHT45 + PAR/lux + NDIR CO2, PoE or solar/LoRa) | 6-10 per ha |
| Substrate & irrigation sensing (WC/EC/temp, drain flow+EC, tank pH/EC) | 4-6 clusters / ha |
| **Leaf-wetness + canopy IR pairs** (required for the contact-window interlock of 11.5) | 3-4 per ha |
| Outside weather station + radiation sensor | 1 / site |
| Gateways, LoRaWAN/Wi-Fi 6 APs mounted on structure trusses along the main paths, conduit, cabling, UPS | per ha |
| **Row-end marker posts with AprilTag/QR targets, plant-ID tags, hose-crossing protectors** (the robot's only fixed infrastructure) | per ha, per 11.12 |
| Edge server (Farm Brain node: A4000/L4-class GPU, NVMe, UPS) + commissioning, network hardening | **1 per 10 ha — a 20-25 ha site needs 2-3** |

In-house node manufacture at volume is the main lever on the per-hectare IoT build. Fixed overhead camera lines on gantries (optional, Section 5) are an addition to the base case and are not included in it. Commercial figures will be provided separately on request.

### 11.4 Throughput derivation — one robot serves the whole farm, and what that costs in cycle time

**One robot is the unit of deployment.** A single wheeled robot can reach every row of the farm on its own, because it is not confined to any installed guideway — it drives the main paths, enters any row, and returns to a single dock at the head house. There is no "N robots per hectare" requirement anywhere in this proposal. What farm area changes is **not whether the farm is served, but how often each plant is seen**. Additional robots are optional and buy cadence and contact hours only; what they buy is quantified at the end of this subsection.

Cycle time must be derived, not asserted. Geometry assumed: 5 ha, path pitch 1.6 m → **31,250 m of drivable aisle**; mean row run 65 m → **≈ 480 row traverses per full pass**; 2.5 plants/m² → **125,000 plants**. Availability factor **0.80** on a 17.5 h operating day (10 h non-contact + 7.5 h permitted contact), after charging (2 × 35 min at the dock's self-aligning contacts, plus opportunity charging between missions), tool changes (8 min), dock wheel-wash and tool-station replenishment (20 min) and fault recovery (25 min) — fault recovery explicitly including wheel-slip and bogged-wheel recoveries on soft sand. **Row-head turning is not in the availability factor; it is counted inside the task cycles below**, which is the single largest arithmetic change from a guided base.

| Task | Unit cycle (incl. approach + disinfection indexing) | Gross rate | Effective (×0.80) | Human comparator |
|---|---|---|---|---|
| In-row drive-by canopy pass (non-contact RGB + height/growth), at the imaging speed the cameras need | 0.3-0.4 m/s | 1,260 m/h in-row | — | — |
| Main-path transit between blocks and to/from dock | 0.8-1.0 m/s | — | — | — |
| **Row-head turn / re-entry manoeuvre** (pivot only in a designated hard turning zone; slow large-radius or multi-point manoeuvre on tarpaulin, mulch film or loose sand) | 25-40 s per turn | ≈ 480 turns/pass ⇒ **+16% on the pass** | — | — |
| Drive-by canopy pass, net of turning | — | **1,085 m/h** | **870 m/h** | — |
| Stop-and-measure phenotyping (multi-view RGB, thermal, non-contact stem profile; outriggers deployed only where the mast must go above ~1.5 m) | 14-18 s/plant | 225 plants/h | 180 plants/h | — |
| Triage visit to a flagged plant (close multi-view RGB and thermal at the flagged plant; **in Phases 1-2 the robot flags, maps and photographs, and a staff member takes the leaf sample guided by the flag** — the robot's leaf-punch sampler is a Phase-3 tool) | 35-60 s | 70 plants/h | 56 plants/h | — |
| De-leaf / prune cut (**Phase 3**) | 10-15 s/cut | 280 cuts/h | 225 cuts/h | 250-350 cuts/h → **0.8× human** |
| Harvest attempt (capsicum / tomato cluster), 70-80% success (**Phase 3**) | 8-12 s/attempt | 360 attempts → 270 picked/h | 215 picked/h | 700-1,100 fruit/h → **0.25× human** |
| Crate set-down at a row-head buffer (2 × 20 kg; the robot carries and lowers the crates itself — no transfer carriage) | 120-180 s per 40 kg, incl. the drive to the row head and the turn | — | — | ~15-20% of harvest time |

Two honest consequences of the wheeled base, both already inside the table: turning costs about **16% of every tier-1 pass** (480 turns at 25-40 s on top of 25 h of driving), and the crate run is longer than a mechanised row-end hand-off would be, because the robot does the carry itself. Against that, **no transfer time is ever spent getting on or off a guideway, and no part of the farm is unreachable.**

**Consequence: per-plant weekly phenotyping of a 5 ha site is not achievable, and we will not claim it.** 125,000 plants at 180 plants/h would need 694 robot-hours per pass. The sampling design we will actually deliver, out of a budget of **17.5 h × 0.80 = 14 effective robot-hours/day, 98 effective robot-hours/week**:

| Tier | Cost per cycle | Revisit, one robot, 5 ha, data layer only (Phases 1-2, no arm) | Revisit, one robot, 5 ha, contact work added (Phase 3) |
|---|---|---|---|
| 1 — drive-by canopy pass: 100% of plants imaged, canopy anomaly + height/growth curve | 31,250 m aisle ÷ 870 m/h = **36 h**, incl. turning | 98 h/wk ÷ 36 h ⇒ **every 3 nights** | ~49 h/wk left after contact and tiers 2-3 ⇒ **every 5 nights** |
| 2 — stop-and-measure on a marked sample (~2,000 plants, 1.6% of population), stratified by block/row/position | 11 h/week | **weekly** | **weekly** (protected in the scheduler) |
| 3 — triage visits to plants flagged by tier 1 (300-600/week) | 5-11 h/week | **within 24-48 h of flag** | **within 24-48 h of flag** (protected) |

**The scheduler, not a robot count, is what makes one robot sufficient.** Farm Brain runs the single robot as a continuous, event-driven, priority-scheduled rotation:

1. **Event interrupts first** — a suspected virus or disease flag needing a sample, a safety or climate alarm, an operator call-out. These pre-empt everything and are why tier-3 response is 24-48 h even when the scouting rotation is stretched.
2. **Then work tasks due** — pruning, de-leafing, robotic sampling and harvest windows, all of them **Phase-3 work**, all confined to the contact window of 11.5 and released only by its interlock. **In Phases 1 and 2 this queue carries no contact work at all**; it holds only the protected tier-2 measurement runs and the tier-3 triage visits, so the whole 98 effective robot-hours a week go to sensing, which is why the data-layer-only column above is the faster one.
3. **Then the scouting rotation** — tier-1 drive-by imaging, which absorbs whatever time the first two priorities leave and is the line that lengthens as farm area grows.

**Cycle time as a function of area, stated honestly** (one robot, Phase-3 duty with contact work, 98 effective robot-hours/week):

| Farm area | Tier-1 pass cost | Tier-1 revisit, one robot | What we commit to |
|---|---|---|---|
| 0.5-1 ha (pilot block) | 4-7 h | **daily** | daily drive-by imaging of every plant |
| 2.5 ha | 18 h | **every 2-3 nights** | 3-night revisit |
| 5 ha | 36 h | **every 5 nights** (3 nights on data-layer-only duty) | 5-night revisit, weekly tier 2, 24-48 h tier 3 |
| 10 ha | 72 h | **every 8-10 days**, with stratified tier-2 sampling raised and tier-1 risk-weighted | 10-day revisit, or a 2nd robot for 5-night |
| 20 ha | 144 h | **every 20-21 days** on a flat rotation — too slow, so tier 1 goes **risk-weighted**: blocks on virus watch, young plantings and historically hot blocks are visited 3-4× more often than the farm mean | a risk-weighted cadence by block class, not a flat farm-wide figure, or robots added for cadence |

At and above roughly 10 ha a flat rotation stops being the right design even in principle, and the honest answer is the one above: **stratified sampling plus risk-weighted prioritisation**, with the block classes and their target cadences written into the contract. We commit to cadence and response, not to a hectare figure — the contract states tier-1 revisit period **per block class**, tier-2 sample size and tier-3 response time.

Contact work (pruning, de-leaf, harvest) is confined to the window in 11.5 and yields **7.5 contact hours/robot-day at 0.80 availability**; in Phase-3 duty at 5 ha we budget **30 of those hours per week** to contact tasks and leave the rest to the rotation, which is what produces the 5-night tier-1 figure above.

**What a second or third robot actually buys.** Nothing about reachability, and nothing about the tier-2 or tier-3 commitments, which a single robot already meets. Specifically:

- a **2nd robot** roughly halves the tier-1 revisit period (5 nights → 3 nights at 5 ha) **and** roughly doubles the weekly contact hours, so the pruning and harvest lines of 11.11 roughly double while the scouting line barely moves, because scouting displacement is already at 90%;
- a **3rd robot** mainly buys contact throughput and peak-window capacity during a harvest peak, with diminishing cadence benefit;
- robots are **interchangeable and hot-swappable** — any robot can take any work order, so a second unit is also the availability answer to risk 10, which is why a multi-robot site can run a smaller spares buffer per robot;
- the cost is linear in robots and the benefit is not, which is why every base case in this section is built on **one robot** and treats additional units as an option the client exercises against measured uplift.

### 11.5 Night operation is not free — the contact window

Standard protected-cultivation practice is to avoid handling, de-leafing and pruning wet plants: open wounds and mechanical contact on wet tissue spread *Botrytis cinerea*, bacterial canker and spot, and tobamoviruses, and wounds need drying conditions to callus. A robot cutting through the night in a closed polyhouse at high RH is an active disease-spread mechanism. We will not sell that.

**Farm Brain enforces a hard interlock on tool actuation** (Section 7): cutting and contact are permitted only when VPD ≥ 0.45 kPa **and** the leaf-wetness sensors in that block have read dry for ≥ 30 min **and** canopy temperature ≥ dew point + 1.5 K. In a closed Indian polyhouse this is typically **09:30-18:30, about 9 h/day**, from which the 7.5 effective contact hours above are derived. Non-contact work — imaging, thermography, climate mapping, non-contact stem diameter, growth tracking — runs any hour, and that is where the "no shift limits, no labour-hour boundary" claim legitimately applies. **In Phases 1 and 2 the interlock binds nothing, because there is no tool to actuate and nothing the robot does touches a plant: all 17.5 operating hours are available to sensing.** The interlock becomes a live constraint only at Phase 3, when arms and cutting tools are fitted, and it is the reason the Phase-3 cadence in 11.4 is longer than the Phase-1-2 cadence on the same machine. The missed-harvest-window benefit is therefore rebuilt as *harvest-timing optimisation inside the permitted window*, folded into the single revenue line in 11.10, not as a night-picking benefit.

### 11.6 Tool disinfection — protocol, cycle time and consumable consequence

| Pathogen class | Agent | Concentration | Contact time | Validation |
|---|---|---|---|---|
| Tobamoviruses (ToBRFV, ToMV, TMV), CGMMV, viroids | Sodium hypochlorite | 1% available chlorine (10,000 ppm) | **60 s** | tool swab + RT-PCR on 5% of cycles |
| Same, metal-sparing alternative | Potassium peroxymonosulfate (Virkon S class) | 1-2% w/v | 10 min | as above — **not** blade-cycle compatible |
| Bacteria (*Clavibacter*, *Pseudomonas*, *Xanthomonas*) | Hypochlorite / 70% ethanol | 0.5-1% / 70% | 30 s / 15 s | culture plate |
| Fungi (*Botrytis*, *Fusarium*, *Oidium*) | 70% ethanol or QAC | 70% / 0.5% | 15-30 s | culture plate |
| General physical | Mechanical wipe + UV-C 254 nm, 40 mJ/cm² | — | 8 s | **inadequate against tobamoviruses — not offered as a virus control** |

A 60 s hypochlorite dwell cannot sit inside a 10-15 s cut cycle. Design response: **three blade cartridges indexed on the tool changer**, each cycling through dwell → rinse → forced-air dry while the other two work. Effective per-cut overhead is the 4-6 s indexing already inside the cycle times in 11.4, not 60 s. Consequence: hypochlorite cuts blade and seal life from ~40,000 to roughly **8,000-12,000 cuts** (estimate), and attacks bearings and load cells, so cartridges, disinfectant, seals and load-cell replacement are budgeted annually per robot inside the consumables line of 11.9.

**When this applies.** Everything in this subsection is **Phase-3 scope**, because nothing cuts and nothing touches a plant before Phase 3. The protocol, the dwell times, the three-cartridge indexing and the sterilisation station itself are developed and validated on the bench and in a test bay during Phase 2, and **the tool-sterilisation validation gate must be passed before any cutting task goes live** — tool swab plus RT-PCR on the sampling rate in the table, on a protocol agreed with your plant-health lead. The consumable and blade-life consequences below therefore enter the operating cost at Phase 3, not before.

**Policy tiers, declared** (all from Phase 3): per-cut disinfection in blocks under virus watch or quarantine; **per-plant in normal operation**; per-row as the contractual minimum. Residual risk at per-plant level is real and is accepted jointly — the robot's traceability log (which tool touched which plant, Section 9) exists precisely so that an outbreak can be traced and bounded.

### 11.7 Economic life, residual, refurbishment

| Asset | Economic life | Mid-life refurbishment |
|---|---|---|
| Robot (full platform) | **6 years** | at 36-42 months: arm remanufacture, LFP pack, harness, bearings, blade assembly, **hub-motor bearing and seal service** |
| Tyres (set of 4) and stabiliser-leg feet | **1.5-2 years** at 5 ha duty, shorter on gravel and concrete, longer on sand and film | replaced as a set to keep rolling radius matched for odometry |
| Scouting variant | 7 years | at 48 months: pack + harness |
| Edge server | 5 years (GPU-driven) | — |
| Fixed IoT nodes | 7 years | sensor-head replacement at 36-48 months |
| LFP pack | 1.5 cycles/day at ~11 kWh/robot-day on a 9.6 kWh pack → **~4 years** | sinking fund |

Depreciation is straight-line over the lives above with a residual at end of life, and the LFP pack is carried on a sinking fund.

### 11.8 Commercial structures

Three structures, described here without amounts. Commercial figures will be provided separately on request.

**(a) Capex purchase + AMC.** Phase-3 single-arm configuration, delivered duty paid, GST extra; a volume-commitment structure is available **only against a firm commitment of 20 units within 36 months**, and no value case below assumes it. The scouting variant is available from 5+ units. Fixed IoT and edge are supplied at cost plus an integration margin. **The AMC is a percentage of delivered hardware value per year, and it subsumes:** platform licence, Farm Brain and dashboard updates, seasonal model retraining, firmware, remote operations, 2 preventive visits, 48 h on-site response. **Not subsumed:** cloud training compute (pass-through), consumables, battery and LRU replacement, insurance, crop-damage deductible — all itemised in 11.9.

**(b) Robotics-as-a-service — built up from our own cost, and currently not offered at 5 ha.** The per-robot-month fee is built from: hardware amortisation over the 6-year life net of residual; cost of capital on average capital employed; field service, LRU pool, spares and consumables; remote operations, model retraining and platform allocation; insurance (asset + liability); and logistics, deployment amortisation and recommissioning — with a gross margin on top. The fee therefore sits above our own cost. A per-hectare basis is not coherent once one robot serves the whole farm, so **we quote one basis — per robot-month, with the cadence and response commitments of 11.4.** Against that fee, the Phase-3 benefit of a single robot at 5 ha supports only a fraction of it even at zero return to the client — roughly a **2.5-3× gap** — so we are not offering open-ended RaaS at this site size. RaaS becomes offerable at ≥15 ha and after the cost-down milestones of Section 10. The scouting variant on the same basis is a far smaller monthly commitment.

**(c) Pilot — our hardware, bounded exposure, milestone-paid.** 9 months (Section 10), and it is **Phase-1 scope: one sensing robot, no arm, no plant contact**. Virus-suspect plants are flagged and mapped by the robot and sampled by your staff member following the flag; the chlorophyll index comes from the imaging, calibrated against your agronomist's handheld meter. Covers one robot on site — which on a 1 ha block means **daily drive-by imaging of every plant**, the densest data the platform can produce, per 11.4 — fixed IoT on 1 ha, edge server, agronomist-knowledge capture, labelling of your crop, and quantified KPI reporting. Payment 25% at kickoff / 25% at month 3 (data layer live, baseline measured) / 25% at month 6 (phenotyping KPIs) / 25% at month 9 (KPI report).

- **Asset ownership during and after the pilot:** the robot and the edge server **remain our property** and are removed at close, or purchased — the robot at the then-current price less a defined credit for part of the pilot fee, the edge server at a discount to list. **The fixed IoT on the pilot hectare becomes client property on final payment** and stays whatever happens.
- **KPI failure outcome:** if fewer than 60% of the agreed KPIs are met, the client pays a reduced share of the fee and we elect either to extend 3 months at our cost or to withdraw. Decommissioning and removal are at our cost in all cases.
- **In both outcomes the client keeps** the labelled dataset and the fine-tuned model weights, exported per 11.20.
- **Credit:** a defined majority share of the fee paid is credited against a rollout order placed within 6 months of pilot close.

### 11.9 Annual operating scope — itemised, 5 ha Phase 3 (one robot), capex route

| Line | Basis |
|---|---|
| AMC / service contract (subsumes platform licence, retraining, firmware, remote ops, 2 PV visits, 48 h response) | percentage of delivered hardware value |
| Cloud / model-training compute | pass-through |
| Consumables (blades & cartridges, gripper pads, filters, **disinfectant and pre-clean fluid**, seals, **tyres and stabiliser-foot pads per 11.7**) | **§4.11 bottom-up, per hectare of Phase-3 duty: disinfectant is the largest single consumable, a direct consequence of the ≥60 s contact time in §4.8, followed by disinfection roller pads, shear blades, suction cups, and nichrome loops and snap rollers.** |
| **Lab diagnostics** | ~200 pooled assays/month per §10.6 and §10.11 |
| **Crop Data Reviewer** (§4.9: **0.5 FTE from Phase 3**, to adjudicate the ~150 tool aborts/day that only exist once arms are fitted; a **0.25 FTE** share from Phase 2 for flag and recommendation review in approve-to-act mode, where there are no aborts to adjudicate) | 0.5 FTE in Phase 3, 0.25 FTE in Phase 2 |
| Battery + LRU sinking fund | pack, plus arm / hub drive / FOC controller / tool, per robot-year |
| Insurance: asset + public/product liability rider | percentage of asset value plus rider |
| Energy | 1 × 11-13 kWh × 330 d — the upper end where a high share of the duty cycle is on loose sand or wet soil, which raises rolling resistance and therefore drive energy |
| On-site spares kit | amortised over 5 years, per risk 9 commitment; includes a **spare tyre/wheel-motor set**, since a single-robot site has no second machine to fall back on |
| **Crop-damage allowance / policy deductible** | KPI ≤0.3% of contacted plants; plant replacement plus lost yield per plant |
| **Ground-cover and film repair allowance** | tarpaulin / mulch-film patching where turning or slip has scuffed it, per 11.17 risk 17 |

**The Phase-3 operating scope for 5 ha is a material one**, because it carries lab diagnostics, the Crop Data Reviewer and consumables at the §4.11 bottom-up quantum; §11.12 and §11.14 both carry this scope. Commercial figures will be provided separately on request.

**A single-robot site is cheaper to run and more exposed.** Phase 3 at 5 ha carries one robot's energy, consumables, sinking fund and insurance rather than two, which takes a material slice out of the lines above; but there is no redundancy, so the spares kit, the MTTR target of risk 10 and the availability remedy of 11.20.1 carry more weight, and a client who wants redundancy buys it as the optional second robot of 11.4 rather than as a coverage requirement. **Phases 1 and 2 run on a materially shorter list.** With no arm and no plant contact, they carry no blade cartridges, no gripper pads or suction cups, no disinfectant or roller pads, no sterilisation-station consumables, no crop-damage allowance and no policy deductible for contact damage; the tool-related share of the sinking fund falls away too. What they do carry in full is AMC, cloud training compute, lab diagnostics, energy, tyres and stabiliser-foot pads, insurance, the spares kit, the ground-cover and film repair allowance, and the 0.25 FTE reviewer share above. The step up to the Phase-3 operating scope is therefore a real one and should be budgeted at the Phase-3 gate, not at the start. Availability: Section 9's SLA is 95% monthly; service credits accrue **per percentage point below 95%, as a share of annual AMC and subject to a cap**, and the 0.80 availability factor of 11.4 already sits inside every benefit line.

### 11.10 Operating baseline assumptions — split by crop

| | Coloured capsicum | High-wire tomato | Site |
|---|---|---|---|
| Area | 3.0 ha | 2.0 ha | 5.0 ha |
| Cycle | 10 months | 11 months | — |
| Marketable yield | 90 t/ha | 180 t/ha | — |
| Direct crop workers | 8/ha → 24 | 10/ha → 20 | **44** |
| Working hours | 208 h/worker-month | same | **2,112 crop labour-hours/week** |

Packhouse labour is excluded. **All of these are to be replaced with the client's own records (11.23.3 and 11.23.9).**

**Task buckets — defined once, non-overlapping, summing to 100%** of 2,112 crop labour-hours/week:

| Bucket | Share | h/week |
|---|---|---|
| Harvest + in-row fruit movement | 38% | 803 |
| Prune / de-leaf / train / clip / pollination | 24% | 507 |
| Scouting + recording (recording is **inside** this bucket) | 9% | 190 |
| Hygiene, fertigation checks, crop change, cleaning, other | 29% | 612 |

### 11.11 Benefit build-up — hours released vs posts removed

**Hours released, derived from 11.4, not assumed:**

All three cases below are **one robot**. The contact-hour budget is the 30 h/week of 11.4, inside the permitted window of 11.5 — Phase 2 draws none of it, being non-contact, and Phase 3 and the target case each spend all 30 h.

| | Phase 2 (1 robot, non-contact) | Phase 3 (1 robot, contact work added) | Target case (2030, 1 robot, cycle times halved, 85% success) |
|---|---|---|---|
| Scouting displaced | 70% × 190 = 133 h/wk | 90% × 190 = 171 | 171 |
| Pruning (robot ≈ 0.8× human, from 11.4; 1.6× human once cycle times halve) | 0 (no contact work in Phase 2) | 20 contact-h × 0.8 = 16 | 20 contact-h × 1.6 = 32 |
| Harvest (robot ≈ 0.25-0.35× human; 0.7× at halved cycle time and 85% success) | 0 | 10 contact-h × 0.35 = 4 | 10 contact-h × 0.7 = 7 |
| **Hours released** | **133 h/wk = 6.3%** | **191 h/wk = 9.0%** | **210 h/wk = 9.9%** |
| **Hours bankable, at a 60% realisation factor** | **80 h/wk** | **115 h/wk** | **126 h/wk** |
| *Memo: with the optional 2nd robot of 11.4* | *n/a* | *≈ 211 h/wk released, 127 bankable* | *≈ 249 h/wk released, 149 bankable* |

**What Phase 2 releases, and what it does not.** Phase 2 fits no hardware to the robot of 11.2: it is the phase in which the models are retrained on your own seasons of data, so accuracy rises, false alarms fall, recall becomes a committed number, and growth, yield and disease-risk forecasts plus climate and fertigation advice move into **approve-to-act** mode. **Every hour released in Phase 2 therefore comes from scouting, recording and decision time — not from hands-on crop work**, which is why the pruning and harvest rows above are zero and why the Phase-2 column is the scouting line alone. The commercial consequence we are prepared to be held to is a span-of-control one rather than a crew-size one: with the AI checking every plant and the agronomist reviewing only flagged plants, **one agronomist can oversee 100+ acres (≈40 ha)**. Stated honestly: that is a Phase-2 **target to be measured in the pilot and the scale-up**, not a result in hand; it is a statement about how far one agronomist's judgement reaches, not about coverage by one machine — at 40 ha the farm runs either more robots or the longer, risk-weighted visit cycles of the area table in 11.4; and at the 5 ha on the table here the span-of-control gain shows up as better decisions from the same agronomist, not as a reduced agronomy headcount, so no value case in this section banks it as a saving.

**One robot's contact-hour budget is the binding constraint on these figures, not its reach:** the scouting line is close to its ceiling because one robot already displaces 90% of scouting, while pruning and harvest scale roughly in proportion to the robot count. The memo row shows what buying the optional second robot adds; the base case does not bank it.

**Hours released is not payroll removed, and the value case uses only the bankable hours.** Harvest is peak-demand and quality-critical: automating 30% of annual harvest hours does not let you shed 30% of the peak crew. We model **attrition-only, no backfill** — roughly **1 post per year not refilled**, capping at about **3 FTE by year 4** at 5 ha on one robot (the bankable 115 h/week of the table above is about 2.4 FTE at the 208 h/worker-month of 11.10) — and apply a **60% realisation factor** to the task-hour saving (sensitivity at 40% and 80% in 11.15). **This is the same statement we make to the farm manager and to risk 8 in 11.17: no retrenchment, two to three workers retrained with a pay uplift, and the headcount reduction comes only from posts not refilled as people leave.** The value case banks nothing else.

**Revenue protection and uplift — one line, decomposed, built bottom-up.** Disease-loss avoidance, grade uplift and missed-window losses all draw on the same revenue pool, so they are carried as one decomposed line rather than summed as if independent. Phase-3 decomposition, as % of crop revenue — **our engineering estimates, not a literature range**:

| Problem class | Current detection lag | With one robot (5-night tier-1 revisit, Phase-3 duty per 11.4) | Intervention available? | Loss delta |
|---|---|---|---|---|
| Nutrient / climate disorders (blossom-end rot, cracking, flower abortion, fruit set) — from continuous VPD, leaf temperature, stem-diameter and growth curves | days to weeks, often unnoticed | continuous — this line comes from the fixed IoT layer and the tier-2 sample, so it is **unaffected by the drive-by cadence** | yes: fertigation + climate correction, immediate | 1.2% |
| Thrips, whitefly, mite hotspots | 7-14 days | 4-6 days | yes: targeted biologicals / crew-applied spot treatment | 0.5% |
| Powdery mildew | 5-10 days | 3-4 days | yes | 0.4% |
| *Botrytis* / stem canker | 4-8 days | 3-5 days | partly: RH/VPD control + removal | 0.35% |
| Harvest-timing and ripeness targeting (within the permitted window) | — | — | yes | 0.6% |
| Virus (TYLCV, ToBRFV, TSWV, ChiLCV, CGMMV) — **no curative treatment**; value is earlier rogueing and vector control only, and spread is largely pre-symptomatic or tool/hand-borne, so detection speed ranks behind netting, resistant varieties and hygiene discipline | 7-21 days | 5-12 days | removal + vector control only | 0.15% |
| *Fusarium* / root disorders — weak non-contact signal | — | marginal | limited | 0.1% |
| **Sum** | | | | **3.3%** |
| **De-overlap adjustment** (same revenue and quality pool) | | | | **−0.1%** |
| **Phase 3 used** | | | | **3.2% of crop revenue** |

**What sets this total at 3.2% is the single-robot cadence, not the platform.** A 3-night tier-1 revisit is held by a lone robot at 5 ha only on non-contact duty; once contact work takes its 30 h/week the rotation stretches to 5 nights, and on that 5-night cadence the three cadence-sensitive lines (pest hotspots, mildew, *Botrytis*) each carry about 0.1 point less than they would at 3 nights. The nutrient and harvest-timing lines, which together are more than half the total, are insensitive to cadence, because they come from the fixed IoT layer and the protected weekly tier-2 sample. **Buying the optional second robot of 11.4 restores the 3-night cadence and with it roughly 0.3 points** — and that is the honest shape of the multi-robot upside: it is small, it is in the cadence-sensitive lines only, and it is the client's option to exercise after the pilot measures the real number.

Phase 2 uses **2.5%** — the same detection set on a 3-night non-contact rotation, less harvest-timing (0.6%) and less intervention speed. **All 2.5 points of it are information-driven**: with no arm on the machine before Phase 3, Phase 2 protects revenue only by seeing problems earlier and forecasting them better, and the crew still does every intervention. **No yield or grade gain from crop work is claimed in Phase 1 or Phase 2** — the gains that come from de-leafing to a prescription, from truss and side-shoot pruning and from ripeness-targeted selective picking belong to Phase 3, where they are measured as **cumulative yield +2-6% against control bays** and gated on the de-leaf and harvest damage KPIs, not asserted in advance. Target case **4.5%**, on one robot: halving the cycle times of 11.4 shortens the tier-1 pass enough to restore a 3-night rotation **while** carrying 30 contact hours a week, which is the single biggest reason the target case is worth pursuing before extra robots are. **No benefit is claimed from gentler handling.** Skilled pickers damage tomato and capsicum less than today's end-effectors do; capsicum needs a clean peduncle cut without tearing the branch and loose tomato needs calyx-intact detachment at a specific colour stage, and damage is a primary published failure mode alongside the 60-90% per-attempt success rate. We instead carry a **damage-neutrality KPI: robot-picked grade-out within 1-2 percentage points of hand-picked**, measured in the pilot.

**Input savings — no sprayer, so no spray-application saving:**

| | Phase 2 | Phase 3 | Target |
|---|---|---|---|
| Fertigation tuning (share of the fertiliser input baseline) | 8% | 10% | 12% |
| Crop protection better targeted **by the crew**, driven by robot diagnostics (share of the crop-protection baseline) | 8% | 11% | 15% |

**Gross and net, 5 ha — the benefit stack:**

| | Phase 2 | Phase 3 | Target (2030) |
|---|---|---|---|
| Bankable labour hours released | 80 h/wk | 115 h/wk | 126 h/wk |
| Revenue protection & uplift | 2.5% of crop revenue | 3.2% | 4.5% |
| Input savings | 8% fertiliser / 8% crop protection | 10% / 11% | 12% / 15% |
| Less added technicians | −1 FTE | −1 FTE | −1.5 FTE |
| Less the lab-diagnostics and Crop Data Reviewer lines of 11.9 (0.25 FTE in Phase 2 — flag review only, no tool aborts to adjudicate; 0.5 FTE from Phase 3) | −0.25 FTE | −0.5 FTE | −0.5 FTE |

Note that the technician line **does not scale with hectares, it scales with robots**, and one robot needs one technician; a client who adds a second robot for cadence adds roughly half a technician, not another one. Even so, at 5 ha the added technician plus the Crop Data Reviewer consume most of the 2.4 FTE-equivalent of labour hours released, and the case rests almost entirely on revenue protection and input savings. Commercial figures will be provided separately on request.

### 11.12 Investment case at 5 ha — the result we are not hiding

The 5 ha capex stack — **one sensing robot through Phases 1 and 2, and the same single robot in Phase 3, re-fitted with arms and tools rather than joined by a second machine** — comprises: the robot at the small-order price; the arm and tool retrofit at the Phase-3 step; fixed IoT across 5 ha; edge server and commissioning; and **site preparation, which every value case in §11 carries**:

| Item | Basis |
|---|---|
| **Dock bay: power point, self-aligning charge contacts, wheel-wash, civil slab** | §3.10, one per site, not per hectare |
| **Row-end marker posts with tags, plant-ID tags** | §3.10, per hectare |
| **Hose-crossing and drip-lateral protectors at fixed crossings** | §3.10, per crossing; a survey item, not a blanket per-hectare item |
| **Light levelling and compaction of the main path only, and only where the survey finds it very soft** | §3.10, per metre of main path treated — expected to be a minority of the path network |
| Network and reflectors, disinfection trays, rescue kit | §3.10, per hectare |
| **Site-preparation subtotal, 5 ha** | sum of the above |

**There is no rail retrofit line, because there is no rail.** Indian polyhouses have neither heating pipes nor pipe rail, and a rail retrofit across 5 ha would put site preparation on the same order as the robot and IoT spend put together. Installing rail in a client polyhouse is neither feasible nor economical, so the platform is wheeled (Section 3) and **site preparation collapses to markers, tags, hose protectors, spot compaction and a dock bay — a small fraction of the robot and IoT spend, and almost all of it reusable if the robot is ever removed.** No structural modification is made to the client's polyhouse at all.

Site preparation must still be carried in the quoted capex, on which non-creditable GST then applies, but it is not a determinant of the result. On the opex of 11.9 and the benefit stack of 11.11, **net annual cash is negative in both Phase 2 and Phase 3, simple payback is never, and NPV at a 14% discount rate over 7 years is clearly negative even crediting the end-of-life residual.** The volume-commitment structure (which requires a 20-unit, 36-month commitment and is therefore not available on this order) does not change the sign: it lowers capex and leaves net annual cash unchanged. Price is not the problem at 5 ha; the benefit base is. **The required agronomic uplift for NPV = 0 on the 5 ha full platform is about 20% of crop revenue** — that is with the collapsed site-preparation line and a one-robot Phase 3, and it is still some five to six times our own estimate of what the uplift actually is. **It is not investable and we are not proposing it.** Commercial figures will be provided separately on request.

### 11.13 Where it does close — the envelope, and the comparator table

Working the arithmetic backwards from a 20 ha operation at a 14% WACC over 7 years gives the envelope the product must hit on installed capex per hectare and on recurring cost per hectare per year. Today's 5 ha full platform sits roughly **two to three times above that envelope** — that is with site preparation at the minimal list of 11.12 and Phase 3 on one robot rather than two, and it is still outside it. The 2030 target configuration (single-arm wheeled robot at the design-to-cost target, IoT at the in-house-manufacture target, robot count set by the cadence the client wants rather than by coverage) lands just outside it on an unsubsidised basis and **inside it** after a capital subsidy on the ~70% of capex we expect to be subsidy-eligible (11.19).

| Configuration | Labour + input benefit | **Agronomic uplift required for NPV = 0 @14%/7 yr** | NPV at our base uplift |
|---|---|---|---|
| **Data layer only — the Phase-1-2 configuration, no arms** (IoT + 2 edge + 2 scouting robots bought for a 5-night cadence across the site), **20 ha** | positive, modest | **≈ 5.6% of revenue** | negative at 2.5%; **positive at 7%** |
| **Full Phase-3 platform, 20 ha, 2030 cost targets** (4 robots for cadence, 2 edge servers, subsidised) | strongest of the three | **≈ 6.0% (≈7% after phasing)** | negative at 4.5%; **positive at 6.5%** |
| **Full Phase-3 platform, 5 ha, today's price** (one robot) | negative (the technician and reviewer exceed the labour saving) | **≈ 20%** | clearly negative |

Scale build-up, Phase-3 2030 target configuration, subsidised. **Read the robot column as a cadence choice, not a coverage requirement**: in every row below, one robot would reach the whole site, at the longer tier-1 revisit period given in 11.4. The counts here are the ones that hold a 3-5 night revisit across the site.

| Site | Robots **for a 3-5 night cadence** (one robot serves the whole site at the longer cycle shown) | Edge servers | Net annual cash |
|---|---|---|---|
| 5 ha | 1 (5 nights) | 1 | slightly negative |
| 10 ha | 2 — or 1 at an 8-10 day cycle | 1 | positive; positive but thinner on one robot |
| 20 ha | 4 — or 1 at a ~20-day risk-weighted cycle | **2** | strongly positive; best capex per hectare |
| 25 ha | 5 — or 1 at a risk-weighted cycle only | **3** | strongly positive; capex per hectare rises slightly with the third edge server |

**The single-robot option is genuinely available at every size in this table, and for a cost-constrained client at 10-20 ha it is often the better first move**: it buys the whole data layer and the whole decision loop at one robot's capex, accepts a longer and risk-weighted scouting cycle, and defers the cadence decision until the measured uplift of the pilot is in hand. Multi-robot economies **assumed** where extra robots are bought: the service-contract rate falls at ≥4 robots; one shared spares kit per site; 2 technicians cover up to 5 robots. Economies **not assumed**: no reduction in per-hectare IoT, no benefit-side scale effect, no sharing of robots between non-contiguous sites, and **no coverage credit for a second robot** — it buys cadence and contact hours, nothing more. Commercial figures will be provided separately on request.

### 11.14 Seven-year phasing, aligned to Section 10 (20 ha, 2030 target config, subsidised)

| Year | Capability (Section 10) | Investment and benefit shape |
|---|---|---|
| 0 | Pilot, 1 ha — **Phase 1: see and learn, sensing only, no arm and no plant contact**; per-plant digital twin started, agronomist labelling and rule authoring, first models trained, event engine in advise mode | pilot outlay; benefit negligible |
| 1 | **Phase 2 (sharper AI, still no arms)**, half area; IoT + 2 edge + **1 robot, which already reaches the whole instrumented area at a long cycle** | largest outlay year (IoT and edge dominate it), partly offset by the pilot credit; benefit begins, and it is information benefit only |
| 2 | Phase 2 full 20 ha; models retrained on your own seasons, forecasts and approve-to-act advice live, the 100+ acres per agronomist target measured; **+1-3 robots bought to pull the tier-1 cadence in to 3-5 nights, against the year-1 cadence actually observed**. Arms and end-effectors are being bench- and trial-tested off-crop in parallel, including the tool-sterilisation validation gate | further robot outlay, and the first genuinely optional outlay in the plan — it can be deferred a year at the cost of cadence; benefit roughly doubles |
| 3 | **Phase 3 ramp: arms, tool changer and the remaining attachments fitted** — de-leafing and side-shoot/truss pruning, selective harvest, leaf-clip sensor, stem calliper, micro-sprayer, pollination head, leaf-punch lab sampler, sterilisation station; each task released only after it passes its own safety and plant-damage gate | tool kit and arm retrofit outlay, plus the step up to the Phase-3 operating scope of 11.9; benefit approaches breakeven against opex |
| 4 | Phase 3 steady | no capex; first clearly positive year |
| 5 | Phase 3 steady; mid-life refurb ×2 | refurbishment outlay against steady benefit |
| 6 | Phase 3 steady; mid-life refurb ×2 | as year 5 |
| 7 | Phase 3 steady; residual | no capex; residual credited |

Because robots are a cadence choice rather than a coverage obligation, **the year-2 robot outlay is the one line in this plan the client can throttle without breaking the commitment set** — the tier-2 sample, the tier-3 response time and the whole decision loop are delivered by the year-1 single robot, and only the tier-1 drive-by period moves. That is a materially better risk shape than a plan whose first-year outlay is fixed by a hectares-per-robot rule.

**WACC 14%** (Indian agri-business, stated assumption). **NPV(7) is negative at the base uplift. IRR ≈ 10.4%. Discounted payback: beyond 7 years — simple payback falls in year 9-10.** At the 6.5% uplift case, NPV(7) turns positive and IRR ≈ 16%. We will not claim that RaaS is "cash-positive from year one": on these figures it is not.

### 11.15 Sensitivity (20 ha, 2030 config, subsidised)

| Variable | Low | Base | High | Discounted payback, yr @14% |
|---|---|---|---|---|
| **Agronomic uplift, % of revenue** | 3.0% | 4.5% | 6.5% | >20 / ~14 / **~5.6** |
| Harvest success per attempt | 60% | 75% | 85% | ~19 / ~14 / ~11.5 |
| Crop gross margin | −20% | base | +20% | >20 / ~14 / ~8.2 |
| Labour realisation factor | 40% | 60% | 80% | >20 / ~14 / ~6.6 |
| **Tier-1 drive-by cadence held across the site** (robot count, and therefore capex, moves with it — never coverage, which one robot already provides) | 2-3 nights (6 robots) | 3-5 nights (4) | 6-8 nights (3) | >20 / ~14 / ~9.5 |
| **Soft-ground and film share of the path network** (drives tyre and energy consumption, turning time, and the levelling/compaction line of 11.12) | high: most paths loose sand or film | mixed | low: mostly firm or compacted paths | ~17 / ~14 / ~12 |
| Capital subsidy | 0% | 40% of 70% of capex | 50% of 85% | >20 / ~14 / ~9.0 |

At 60% harvest success the crew must run a **human finish pass** over flagged plants; that is already netted inside the 0.25-0.35× human factor of 11.11 and is the main reason the harvest line is small. **Agronomic uplift dominates every other variable combined.** That is the measurement the pilot exists to make.

### 11.16 No-robot counterfactual, and make vs buy

Before committing to robots, the same investment can go to the alternatives below, listed in rough order of labour-hours saved per unit of investment:

| Alternative | What it delivers | Our view |
|---|---|---|
| Scouting app with phone imaging + disciplined records + the fixed IoT layer only | most of the detection-lag benefit without a mobile robot | **Do this first regardless.** It is the floor the robot must beat. |
| Wheeled picking trolleys, tidier main paths, better crop-training layout | 10-18% labour productivity, immediate | Do this first. The path tidying also helps the robot: firmer, clearer main paths cut its turning and energy overhead, which is the only site-side work it benefits from. |
| Fixed overhead camera lines on gantries (no mobile robot) | continuous canopy imaging, no manipulation, no occlusion control | Complement, weaker phenotyping |
| **A commercial de-leafing robot** (Priva Kompano class) | proven single task, designed for EU labour economics, no Indian service presence or agronomist-trained decision layer | Evaluate seriously if your structure fits — and check the mobility assumption before anything else, because machines designed for Dutch glasshouses generally assume an installed guideway your structures do not have and cannot economically be given |
| **A commercial scouting platform** (Ecoation / Plantalyzer class) | proven scouting, no Indian support, no local model | Evaluate; our data layer can ingest from it |
| Contract labour at peak | flexibility, no capex | The real competitor |
| **A commercial harvesting platform** | pre-commercial | Not yet a credible option |

**Make vs buy, our recommendation:** take the proven de-leafer if it fits; build the data layer and the scouting variant with us, where the differentiator is the agronomist-trained decision layer and Indian service presence; **defer harvesting until our cost-down and cycle-time milestones are met.** We will say the same thing in a board meeting that we say here.

**Our own viability.** We are a young company and that is a real risk to you. Disclosure: balance sheet, revenue, runway and customer references go into the data room before the LOI. Mitigations: (i) **escrow of firmware, platform source and the bill of materials** — released on a defined test, not on judgement: insolvency or winding-up filing; two consecutive months below 80% of contracted availability with no accepted remediation plan; failure to patch a critical CVE within 60 days; or written notice of product discontinuation; (ii) a **named second-source service partner** trained at rollout; (iii) a **24-month spares buffer** funded at rollout and held at your site; (iv) commodity, dual-sourceable component classes throughout.

### 11.17 Risk register

L = likelihood, I = impact.

| # | Risk | Type | L | I | Mitigation |
|---|---|---|---|---|---|
| 1 | Harvest success stalls at 60-75%; labour saving under-delivers | Technical | **High** | Med | Harvest is Phase 3; Phase 1-2 benefits stand alone; per-attempt success as a contractual KPI; retry logic + human finish pass (already carried in 11.11); crop-training changes co-designed with your agronomists |
| 2 | **Robot damages plants, trusses, clips, wires, drippers, drip laterals or ground cover** — the driving and ground-cover half of this risk is live from Phase 1; the cutting and handling half arrives only with the arms at Phase 3 | Operational / commercial | Med | **High** | Force-limited arms, compliant end-effectors, hard speed limits in contact mode; ground clearance ≥ 80-100 mm and hose-crossing protectors at fixed crossings so laterals are crossed, not crushed; non-marking tread chosen not to cut film; KPI ≤0.3% of contacted plants with reportable damage; **an agreed damage schedule (per plant, per truss, per clip, per wire-metre, per square metre of ground cover) measured in the pilot and settled without dispute**; a crop-damage allowance inside opex; a crop-damage sub-limit per event and in aggregate under our public/product liability policy; your crop insurance endorsed for mechanised operation |
| 3 | Virus detection false negatives — RGB cannot reliably see pre-symptomatic infection | Technical / agronomic | High | High | RGB inference is never a diagnosis; robot produces a **suspicion score and a located, mapped sample request**, and its role ends there — **in Phases 1 and 2 the leaf sample itself is taken by a staff member guided by the robot's flag**, and only from Phase 3 does the leaf-punch sampler take it; confirmation per 11.18 before any rogueing; hyperspectral labelled research-grade (Section 6) |
| 4 | False positives cause unnecessary plant removal | Agronomic | Med | High | Two-stage gate: model flag → agronomist review → lab confirm → removal work order. **No autonomous plant removal, rogueing, chemical application or whole-plant destruction without agronomist approval and, for virus, lab confirmation.** Routine harvest and de-leaf cutting remain autonomous inside approved work orders **from Phase 3**; in Phases 1 and 2 the robot has no actuator of any kind, so every action on a plant is a human one and the gate is unavoidable by construction |
| 5 | Robot acts as a disease vector between rows and blocks | Agronomic | Med | **High** | Protocol, agent, concentration and contact time per 11.6; per-block zoning; separate tool sets for quarantined blocks; **tyre and stabiliser-foot wash at the dock and at block boundaries, which matters more on a wheeled machine running on soil, sand and cocopeat spill than it would on a guided one — tyres are a soil-borne vector route for *Fusarium* and bacterial wilts, and the tread pattern is specified to shed soil rather than hold it**; routing that keeps a quarantined block last in the rotation; full tool-to-plant traceability log; **residual risk at per-plant disinfection declared, not denied** |
| 6 | Night contact work spreads *Botrytis* / bacterial disease on wet tissue — **a Phase-3 risk only; nothing touches a plant in Phases 1-2** | Agronomic | Med | **High** | Contact window interlock of 11.5 enforced by Farm Brain; night work restricted to non-contact tasks; duty cycle and tier-1 cadence in 11.4 already derived from the reduced contact hours |
| 7 | Labelling bottleneck — agronomist time to annotate | Operational | **High** | High | Active learning; model pre-labelling with accept/reject; 4-6 h/week of nominated agronomist time written into the pilot agreement; dedicated annotation team on our side for bulk geometry |
| 8 | Worker resistance, fear of job loss, tampering | Operational | Med | Med | **Attrition-only, no-backfill headcount path, stated identically to leadership and to the workforce (11.11)**; 2-3 workers retrained as operators/technicians with a pay uplift; joint launch communication with HR; tamper logging without individual surveillance |
| 9 | Connectivity gaps | Operational | High | Low-Med | Edge-first: all control and inference local; store-and-forward; cloud for training and reporting only; dual SIM + optional Starlink |
| 10 | Maintenance and spares turnaround at a rural site — **sharper on a single-robot site, which has no second machine to fall back on** | Operational | Med | High | Modular LRUs swapped not repaired; funded on-site spares kit including a spare tyre/hub-drive set; remote diagnostics; 2 trained client technicians; target MTTR < 8 working hours; the optional second robot of 11.4 is also the redundancy answer for a client who wants one |
| 11 | **Path width, turning-zone or surface incompatibility found late** — paths narrower than the 0.65-0.75 m envelope plus clearance, no usable row-head turning zone, or ground too soft for the ≲ 50 kPa ground-pressure target | Technical | Med | High | Mandatory site survey and LiDAR scan before contract, **with path widths, row-head space, surface type and firmness recorded per block and loaded into the farm map as surface tags**; go/no-go gate in Section 10; tyre and chassis variant chosen from the survey (11.24) |
| 12 | Import, customs and lead-time slip on arms and safety scanners | Commercial | **High** | Med | Long-lead orders at pilot kickoff; two qualified options per component class; a stated escalation clause for currency and duty movement |
| 13 | **Agronomic uplift lands below 5% of revenue and the business case fails** | Commercial | **High** | **High** | This is the dominant risk. Pilot measures it against your own records before any rollout capex; pilot fee credited to rollout; staged purchase; data layer first, robots second |
| 14 | Safety incident with humans in aisles — **a free-ranging wheeled machine is not confined to a predictable guided path, so its hazard zone is the whole aisle network** | Safety | Low | **Very High** | Safety-rated scanners sized for the 0.8-1.0 m/s transit speed, speed-and-separation monitoring with speed reduced on blind row-head approaches, certified E-stops, electromagnetic and regenerative braking plus a parking brake, ISO 12100 risk assessment, ISO 3691-4 principles, third-party review before unsupervised operation (Section 9) |
| 15 | Model drift across seasons, varieties, crop changes | Technical | High | Med | Versioned per-variety fine-tunes; monitored confidence distributions; seasonal retraining inside AMC |
| 16 | **We fail as a company** | Commercial | Med | **High** | Escrow with defined release tests, second-source service partner, 24-month spares buffer, commodity component classes, balance-sheet disclosure (11.16) |
| 17 | **Soft ground, wheel slip, bogging and ground-cover damage** — loose sand, wet patches and cocopeat spill cost traction; skid-steer pivots scrub and can tear tarpaulin or mulch film and dig into sand | Technical / operational | **High** | Med | Wide low-pressure all-terrain tyres at ≲ 50 kPa ground pressure, non-marking compound chosen not to cut film; traction and slip control, with slip detected by comparing wheel odometry against LiDAR and visual-inertial odometry; **surface-aware turning — pivot turns only at row heads or designated hard turning zones, slow large-radius or multi-point manoeuvres on film, driven from the surface tags in the farm map**; light levelling and compaction of the worst main-path stretches only (11.12); the film-repair allowance in 11.9; self-recovery behaviours and, failing those, a recovery call-out inside the 0.80 availability factor of 11.4 |
| 18 | **Tip-over or instability with the mast raised on a wheeled base** | Safety / technical | Low-Med | **Very High** | Batteries mounted lowest, wide stance; **drive only with the mast below ~1.5 m except a slow creep**; for high work the robot stops, deploys four electric stabiliser legs that level the chassis on the IMU and unload the tyres, then raises the mast; tip-over margin checked for worst-case arm extension plus slope plus soft ground; all of it interlocked in the safety controller, not in application software |

### 11.18 Virus confirmation matrix — the robot's role ends at the flag and the sample

**Who takes the sample, by phase.** In Phases 1 and 2 the robot flags the suspect plant, maps it, records the images behind the score and raises the sample request; **the leaf sample is taken by a staff member following the flag**, which is why no sampling hardware appears in the configuration of 11.2. The **leaf-punch lab sampler is a Phase-3 tool**, and from Phase 3 the robot can take the sample itself under the sterilisation protocol of 11.6. In every phase the screening and confirmatory steps below, and the rogueing decision, are human and unchanged.

| Crop | Suspected pathogen | Screening | Confirmatory | Turnaround | Rogueing decision |
|---|---|---|---|---|---|
| Tomato | **ToBRFV** | robot suspicion score + tool/plant trace; lateral flow **detects tobamoviruses generally and cross-reacts with TMV/ToMV — a positive strip does not identify ToBRFV** | **RT-PCR or RT-LAMP with ToBRFV-specific primers** | 24-72 h | Agronomy head + plant-health lead, written order |
| Tomato | TYLCV, ToLCV | symptom + whitefly count | PCR / qPCR | 48-72 h | as above; vector control runs in parallel |
| Tomato / capsicum | TSWV | symptom + thrips count | ELISA (unreliable at low titre in early infection) → **RT-PCR** | 48-72 h | as above; **no curative treatment** |
| Capsicum | **ChiLCV** | symptom + whitefly count | PCR | 48-72 h | as above |
| Cucumber | **CGMMV** | symptom; tobamovirus strip (non-specific) | **RT-PCR with CGMMV primers**; seed-lot trace | 48-72 h | as above |
| All | **Viroids (PSTVd, CEVd class)** | none visual-reliable | RT-PCR / hybridisation | 3-7 days | as above |

### 11.19 Regulatory, compliance and financing

**One-time compliance work** (NRE, amortised across the first build run; not in the per-robot bill of materials): ISO 12100 risk assessment file and ISO 3691-4 gap assessment plus third-party safety review; CE technical file if export is contemplated; Indian electrical safety and panel compliance; LFP pack UN 38.3 test report, IEC 62619 cells, transport and on-site storage compliance. CIB&RC pesticide-label and re-entry-interval compliance **is incurred if the Phase-3 spray option is taken up** (11.1).

**Financing and subsidy — to be confirmed jointly:**

| Route | Structure | Effect |
|---|---|---|
| Outright capex | — | worst cash profile, best NPV if input tax credit is available |
| Hire purchase / equipment loan | 48-60 months, with margin money | smooths cash; adds financing cost to the total |
| Operating lease (we arrange) | term lease | off balance sheet; lessor may not fund novel robotics without our buy-back undertaking |
| **MIDH / state horticulture mission, protected-cultivation automation** | commonly a substantial share of eligible cost, with per-unit ceilings | **the single largest lever after uplift** — moves discounted payback by ~5 years in 11.15 |
| NABARD AIF / agri-infrastructure term loan | interest subvention on eligible protected-cultivation infrastructure | reduces financing cost |

We will not assert eligibility for you. **Ask 11.23.10** is for your finance team to obtain a written eligibility view on robotics and IoT under the applicable scheme, because the base case in 11.14 depends on it. Commercial figures will be provided separately on request.

### 11.20 IP, data ownership and contract terms

- **Client owns**: all raw and derived farm data (images, sensor streams, phenotype records, yield and work-order history), all agronomist knowledge supplied, and the **fine-tuned model weights trained on their data**, for perpetual internal use. Exported in open formats (Parquet / JSON / ONNX) on request and on exit.
- **We own**: robot design, firmware, ROS 2 stack, Farm Brain platform, base and pre-trained models, generic improvements. Licensed perpetually for use with the delivered systems (capex) or for the term (RaaS).
- **Co-developed agronomic rulesets** — decision rules, thresholds and work-order logic elicited from your agronomists: **jointly owned**. You may use them without restriction, including with another provider. We may use them only in **de-identified, generalised form** and not with any competitor you name in a schedule of up to 10 companies, for 3 years.
- **Model handover on exit**: fine-tuned weights, label schema, feature definitions and an ONNX runtime handed over within 30 days of termination for any reason, including non-payment, and including mid-term exit.
- **RaaS asset ownership**: robots and edge servers remain ours throughout and are removed at end of term. **Fixed IoT nodes, gateways and cabling are the client's assets from installation.** End-of-term options: renew, or buy the robots at the greater of a defined share of the original price and written-down value.
- **Termination**: either side on 90 days' notice after month 18. Early termination before month 18 — a defined share of remaining fees to month 18, subject to a cap in months' fees. No early-termination fee if we miss the availability SLA in any 2 consecutive months.
- **Liability**: cap at 100% of fees paid in the preceding 12 months, **with a separate crop-damage sub-limit per event and in aggregate** per risk 2. We carry public and product liability; you endorse your crop insurance for mechanised operation. Neither side liable for consequential loss, except that crop damage directly caused by the robot is expressly **not** treated as consequential.
- **Improvements**: anonymised, de-identified aggregate learnings (no images, no farm-identifying data) may improve our base models **only on written opt-in**; opting out does not change commercial terms.
- **No third-party sharing**, no training of other customers' crop-specific models on your data, no public use of your name or results without written consent. Data residency in India; encryption in transit and at rest; RBAC; audit log of every export. Full terms in the DPA with the pilot agreement.
- **Escrow** per 11.16, with the defined release tests.

### 11.21 One-page commercial summary

| | (a) Capex + AMC, 5 ha, today's price (one robot) | (b) RaaS, 5 ha | (c) **Pilot → data layer, 20 ha** | (d) Full platform, 20 ha, 2030 targets |
|---|---|---|---|---|
| Structure | purchase + AMC, GST non-creditable | per-robot-month fee | pilot, then staged purchase of IoT + edge + scouting robots, starting at one | staged purchase, subsidy-assisted, robots added for cadence |
| Net annual cash, base case | **negative** | **negative** | **positive** | **positive** |
| Simple payback | never | never | ~29 yr at 2.5% uplift; **~4 yr at 7%** | yr 9-10 at 4.5%; **yr 5 at 6.5%** |
| NPV @14% / 7 yr | clearly negative | clearly negative | negative at 2.5%; **positive at 7%** | negative at 4.5%; **positive at 6.5%** |
| Required agronomic uplift for NPV = 0 | ≈20% | n/a | **≈5.6%** | ≈6.0-7.0% |
| **Our recommendation** | Do not buy | **Not offered at this size** | **Start here, after the pilot** | Gate on the Section 10 cost-down milestones |

Commercial figures will be provided separately on request.

Decision rule we are proposing: **a bounded pilot now (11.8c — our hardware, milestone-paid, KPI-failure terms defined), to measure the one number the whole case turns on — and no rollout capex until it reads above 5.5%.**

### 11.22 Cut-flower extension (rose, gerbera) — indicative only, not scoped in this proposal

A Phase-4 variant for cut flowers: bed layout with 1.0-1.2 m paths — comfortably wider than the 0.65-0.75 m wheeled envelope, so no narrow-body variant is needed — non-contact stem counting and bud-stage grading, bed-level climate and botrytis-risk mapping. Bed ends are often tighter than vine-crop row heads, so the turning-zone survey of risk 11 matters more here, not less. Harvest requires a stem-length cut at a node plus sleeve handling, which is a different end-effector and a different logistics problem from fruit crates. Indicative scope: a dedicated NRE package, a robot variant without fruit logistics but with a stem-cut tool and sleeve magazine, and fixed IoT comparable per hectare. We would not commit to this until the vine-crop platform clears its Phase-3 KPIs. Commercial figures will be provided separately on request.

### 11.23 Asks from the client

1. **Site survey access** — 2 days, two structures, LiDAR scanning of paths, gutters, headlands, row-head turning space, power and network points. **Including a surface and trafficability walk**: surface type per path (loose sand, soil, gravel, tarpaulin, mulch film, ground cover, concrete), the soft and wet spots, path widths at their narrowest, and every hose and drip-lateral crossing — these set the tyre choice, the turning behaviour, the compaction line of 11.12 and the cycle times of 11.4.
2. **Nominated agronomist** — a named lead plus one assistant, 4-6 hours/week for 9 months, for knowledge capture, label review and decision-rule sign-off. **The single highest-risk dependency.**
3. **Historical data**, 2-3 seasons: climate logs, fertigation recipes and drain EC, **scouting records, disease and rogueing history**, yield and grade-out per block, labour time records, spray diary. Any format, including paper scans. The rogueing and scouting history is what lets us rebuild the 11.11 uplift table bottom-up from your farm instead of our estimates.
4. **Operational baseline** — permission for a 2-week time-and-motion study, so the task buckets of 11.10 are measured.
5. **Your total protected-cultivation area and 3-year expansion plan.** 11.13 shows the case does not close at 5 ha. If your portfolio is 15 ha or more, say so now, because it changes the configuration we propose. Note that it changes the **cadence and robot-count** decision, not whether one robot can serve the area. **With it, tell us the tier-1 cadence you actually want per block class** — which blocks justify a 3-night drive-by and which can sit on a 10-day risk-weighted cycle. That single answer is what sets robot count, it is yours to set rather than ours, and 11.4 turns it into a number; our default proposal is one robot on the cadence table there.
6. **Pilot infrastructure** — one 1 ha block ring-fenced, 230 V/415 V supply, a lockable 3×3 m dock bay with a power point for the charge dock and a drain for the wheel-wash, internet drop, accommodation and transport support during deployment weeks. **No rail, track, structural modification or civil work in the crop area is required of you** — the fixed infrastructure the robot needs is row-end marker posts, plant-ID tags and hose-crossing protectors, which we install.
7. **Named client-side owners** — project sponsor, operations owner, IT/network contact.
8. **Two technicians** for training, from the existing team.
9. **Confirmation of the 11.10 inputs** — workers/ha by crop, working hours, task-bucket shares, yields, and your fertiliser and crop-protection programmes — so the model becomes yours.
10. **A written view from your finance team** on (i) whether your GST registration permits input tax credit on capital goods and on services, and (ii) eligibility of robotics and IoT under the applicable MIDH / state horticulture / NABARD scheme. Items (i) and (ii) together move the discounted payback by roughly 5-6 years.
11. **Decision authority** — a signed pilot LOI with the KPI set, measurement method, data terms, the credit mechanism and the KPI-failure terms of 11.8(c).

### 11.24 Next steps

```mermaid
flowchart LR
  A["Week 0<br/>NDA + data room"] --> B["Week 1-2<br/>Site visit + LiDAR survey"]
  B --> C["Week 3<br/>Baseline time study<br/>+ records review<br/>+ surface &amp; path map"]
  C --> D["Week 4<br/>Uplift model rebuilt<br/>on client's own data"]
  D --> E["Week 5<br/>Pilot SOW, KPIs, LOI"]
  E --> F["Week 6<br/>Kickoff<br/>long-lead orders"]
  F --> G["Month 3-9<br/>Instrumented pilot<br/>(Section 10)"]
  G --> H["Month 10<br/>Measured uplift %<br/>go / no-go"]
```

| Step | Owner | By |
|---|---|---|
| NDA, mutual data-sharing terms, our balance-sheet disclosure | Both | Week 0 |
| Site visit, survey report, **tyre and chassis variant decision from the measured surfaces and path widths**, surface tags loaded into the farm map | Us | Week 2 |
| Baseline economics and task buckets confirmed against client records | Client finance + us | Week 3 |
| **11.11 uplift table rebuilt from the client's scouting and rogueing history** | Us + client agronomy | Week 4 |
| Input tax credit and subsidy eligibility view | Client finance | Week 4 |
| Pilot SOW with KPI table, commercial terms, credit and KPI-failure terms | Us | Week 5 |
| Pilot LOI signed, agronomist nominated, PO raised | Client | Week 5 |
| Kickoff, long-lead procurement, labelling pipeline live | Us | Week 6 |

We would rather sign a bounded 9-month pilot that could tell us the uplift is 2% — and that this product should not be built for your farm yet — than a rollout built on the estimates in this section.

### 11.20.1 Warranty, delivery, acceptance and remedies — the terms a procurement team will ask for first

Section 11.20 covers IP, data and termination; the commercial mechanics of taking delivery of a machine, which a buyer's procurement and legal functions look for first, are set out here. Proposed heads of terms, to be reflected in the contract:

| Term | Proposal |
|---|---|
| **Warranty** | 24 months from SAT on the platform, mast, stabiliser legs, hub drives and their controllers, enclosure and our electronics; **tyres are wear items and carry a tread-life undertaking rather than a warranty**; **pass-through of the arm, compute and sensor manufacturers' warranties** (typically 12-24 months) with us as the single point of claim. Excludes consumables and wear items per §3.10 and §4.11, and excludes damage from chemistry outside the §9.6 compatibility matrix |
| **Delivery** | Ex-works to site within the §10.4 long-lead windows; **the client bears none of the consequences of our schedule slip**. Import duty, freight, insurance and clearance are inside our DDP terms (§11.0) |
| **Acceptance** | FAT at our facility against a written protocol, then **SAT on the client's own crop** against the §10.7 KPI table and the §8.11 acceptance tests (A1-A10), countersigned by the client's engineering and agronomy owners. **Payment milestones attach to SAT, not to shipment** |
| **Liquidated damages** | A per-week share of the affected milestone, subject to a cap, for our delay beyond an agreed grace period — with the corresponding client obligation that agronomist hours (§10.10) and site readiness (§3.11) are delivered, since those are on the critical path and their absence is the likeliest cause of slip |
| **Availability remedy** | Service credits per §11.9: a share of annual AMC per percentage point below the 95% monthly SLA, subject to a cap, plus the §11.20 right to exit without an early-termination fee after two consecutive months of breach |
| **Spares and parts availability** | Spares price list fixed for 24 months, then indexed; **10-year parts-availability undertaking** on the mast, hub drives and FOC controllers, stabiliser legs, tool changer and harness, with drawings released into escrow if we discontinue a part. Tyres, in a commodity size and in both pneumatic and foam-filled form, are deliberately specified so the client can source them locally without us |
| **Transfer of title and risk** | Title on final payment per machine (capex route); risk on delivery to site, with our insurance covering the asset until SAT |
| **Assignment and change of control** | The client may assign to an affiliate; our assignment requires consent, and a change of control triggers the §11.16 escrow release test |


## 12. Glossary

Terms are defined as this document uses them, not in the abstract. Where a term carries a number elsewhere in the document, the controlling section is named.

| Term | Expansion | Meaning in this document |
|---|---|---|
| **VPD** | Vapour pressure deficit | Drying power of the air, in kPa, derived from temperature and RH (never sensed directly). Gates every wounding operation: VPD ≥ 0.45 kPa with a modelled drying horizon (§1.4). Also the window in which thermal stress indices mean anything (§1.7) |
| **PAR / PPFD / DLI** | Photosynthetically active radiation / photosynthetic photon flux density / daily light integral | PAR is the 400-700 nm band; PPFD is its instantaneous flux in µmol m⁻² s⁻¹; DLI is the daily total in mol m⁻² d⁻¹. This document reports PPFD and DLI, never lux (§1.7) |
| **EC** | Electrical conductivity | Nutrient strength of the irrigation or drain solution, mS/cm. Supply and drain EC are the primary root-zone signals; §1.4 keeps EC changes advisory-only permanently |
| **Drain %** | — | Share of applied irrigation volume leaving the slab. With drain EC, the main lever for root-zone control (§5.2.1, §7.3) |
| **CWSI** | Crop water stress index | Thermal water-stress index derived from leaf-air temperature difference. Developed for advective field crops; reported here **only** where VPD ≥ 0.8 kPa and wet/dry references exist, and never headlined (§1.7, §5.1.5) |
| **High-wire / lowering and leaning** | — | Training system in which an indeterminate tomato or cucumber stem is dropped and slid along the support wire weekly. The head migrates 3-8 m along the row over a season while the root stays put — which is why plant identity anchors at the stem base, not the wire (§2.6, §5.3, §6.7) |
| **De-leafing** | — | Removal of senescent leaves below the harvest truss. Highest-volume and highest-vector-risk contact task on the machine; stub ≤3 mm, blade-free snap/twist preferred (§2.10, §4.8, §10.5) |
| **Roguing** | — | Removal and destruction of a diseased plant. Always human-executed, never autonomous, and never on a lateral-flow result alone (§2.11, §7.6) |
| **Tobamovirus** | Genus incl. ToBRFV, ToMV/TMV, PepMV | Mechanically transmitted, exceptionally stable on tools and surfaces, and unaffected by alcohols or quats. The reason tool hygiene is a platform requirement rather than a procedure (§4.8, §9.4) |
| **ToBRFV** | Tomato brown rugose fruit virus | Tobamovirus, regulated in several jurisdictions. A positive generic lateral flow does **not** identify it — species discrimination requires RT-PCR or LAMP (§11.18) |
| **Begomovirus** | Genus incl. TYLCV, ToLCV, ChiLCV, ToLCNDV | Persistently whitefly-transmitted, 2-4 week latent period. Response is compartment-scale vector control, not a removal radius; ELISA is not a reliable diagnostic (§1.3, §2.11, §7.6) |
| **ELISA / lateral flow** | Enzyme-linked immunosorbent assay / immunochromatographic strip | Antibody screening tests. Fast and simple to run, but genus-level at best and unreliable for begomoviruses — triage only (§11.18) |
| **LAMP / RT-PCR** | Loop-mediated isothermal amplification / reverse-transcription polymerase chain reaction | Nucleic-acid tests giving species-level identification. The decision of record before any removal or notification (§7.6, §11.18) |
| **Digital twin** | — | The per-plant and per-bay state store: identity, phenotype, growth, health, microclimate, root zone, treatments and yield, bi-temporally versioned so \"what did the system know at 06:00 on 14 March\" is answerable (§7.2) |
| **Farm Brain** | — | Our name for the decision layer: digital twin plus agronomist-authored rules, crop-model envelope, ML predictors and a deterministic policy engine. It proposes; a versioned policy engine with guardrails acts; safety never passes through it (§7) |
| **L0-L3 autonomy** | — | Autonomy is a property of the *action type*, defined once in §7.4.1: L3 acts and reports, L2 acts inside a veto window, L1 requires human approval, L0 is advisory. Chemical application and plant removal are permanently L1 |
| **ROS 2** | Robot Operating System 2 | Middleware for the robot's navigation and manipulation stack (Humble on JetPack 6.x). No ROS 2 domain crosses Wi-Fi; a single bridge translates to MQTT at the robot boundary (§8.1) |
| **SLAM** | Simultaneous localisation and mapping | Used here in the map-based sense: the farm is mapped once, and the robot thereafter localises against that map rather than building a new one each run. A long repetitive polyhouse corridor is geometrically degenerate, so pose comes from 3D LiDAR, IMU and wheel odometry (optionally visual-inertial odometry) fused in an EKF, with AprilTag/QR fixes on row-end posts; in-row lateral position is LiDAR/stereo row-following, not a guideway (§3.5) |
| **EKF** | Extended Kalman filter | The fusion stage that combines LiDAR map matching, IMU, wheel odometry and marker fixes into one pose estimate, holding ±3-5 cm absolute localisation and ±2-3 cm lateral offset in-row; disagreement between wheel odometry and LiDAR/VIO is how wheel slip on sand is detected (§3.5) |
| **Skid-steer** | — | The baseline drive arrangement: four independently driven hub motors, steering by left-right speed difference with no steered axle. Pivot turning scrubs the surface, so pivots are confined to row heads and designated hard turning zones and turning behaviour is driven by the surface tag in the farm map (§3.5) |
| **Outriggers / stabiliser legs** | — | Four electric legs deployed when the robot is stationary to level the chassis and unload the tyres before the mast is raised for high work; driving is permitted only with the mast lowered, and the interlock sits in the safety controller, not in the AI stack (§3.5, §9.1) |
| **GSD** | Ground sampling distance | Millimetres of plant per image pixel. Sets what each camera can and cannot detect: 0.35 mm/px on the mast for gross symptoms, 0.03-0.08 mm/px on the macro head for mildew colonies and whitefly nymphs (§5.1.1, §6.5) |
| **Red edge / NDRE** | — | 700-720 nm reflectance transition and the index built from it; the earliest optical stress signal, and the reason multispectral needs an in-frame reflectance panel indoors (§6.5) |
| **PL d / Cat 3** | Performance level d, Category 3 (ISO 13849-1) | The functional-safety target for the protective stop, speed-and-separation monitoring and tool energy isolation. Implemented in rated hardware; the AI perception stack may only *add* caution, never grant permission (§2.15, §9.1) |
| **MTBI / MTTR** | Mean time between interventions / mean time to recover | MTBI counts **any** event needing a person to touch the robot, house or console — not just mission-stopping faults, which is the separate MTBF figure in §9.6. §10.1 holds the controlling definitions |
| **PHI / REI / MRL** | Pre-harvest interval / re-entry interval / maximum residue limit | Label-derived constraints on any application. Enforced as hard gates in the scheduler, with the robot subject to the same REI as people (§2.13, §7.4.3) |
| **CIB&RC** | Central Insecticides Board & Registration Committee (India) | Sets the approved crop-pest-dose combinations. The AI may propose a target zone and a registered product; it may never propose a dose outside label (§2.13, §11.19) |
| **Scouting rotation** | — | The lowest-priority mode of the single robot's continuous duty cycle: event interrupts (suspected disease or virus, alarms) pre-empt everything, then work tasks that are due, then the rotation that drives by and images every plant. Cycle time is therefore a function of farm area, not a fixed interval — drive-by imaging every day to every few days at roughly 0.5-1 ha, longer cycles with stratified sampling and risk-weighted prioritisation above that. One robot serves a whole farm; additional robots are optional and buy cadence, not coverage (§7.4, §10.1) |
| **RaaS** | Robotics as a Service | A per-robot-month subscription structure in place of purchase. Described structurally in §11.8(b) and **not offered at 5 ha**, because at that scale the benefit base is too small to support the service structure |
| **WAPE** | Weighted absolute percentage error | Forecast error metric used instead of MAPE, which is unstable on low-volume and early-crop weeks. Yield forecasts are judged against the grower's own forecast, not a naive baseline (§7.3, §7.12) |
| **Getis-Ord Gi\*** | — | Local spatial-autocorrelation statistic used to turn scattered per-plant flags into one bay-level hotspot alert. Used in place of global Moran's I, which is the wrong tool for locating a hotspot (§6.4) |
| **Bland-Altman** | — | Bias plus limits-of-agreement method used for every phenotyping gate, because correlation alone hides systematic offset (§5.7, §10.7) |
| **DPDP Act 2023** | Digital Personal Data Protection Act (India) | Governs worker-identifiable imagery. Blurring that remains re-identifiable is still personal data, so person detection and irreversible blurring run on-device before any frame is written (§8.8, §9.9) |

Commercial figures will be provided separately on request.


