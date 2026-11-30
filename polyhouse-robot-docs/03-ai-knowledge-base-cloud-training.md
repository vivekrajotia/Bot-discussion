# AI, Knowledge Base, Cloud & Training — Polyhouse Multi-Tool Robot

---

## 0 Document control & scope

| Field | Value |
|---|---|
| Document | 03 — AI, Knowledge Base, Cloud & Training |
| Status | Technical proposal annexe, issued for client engineering + agronomy review |
| Audience | Client engineering, agronomy and leadership; our own build team |
| Date | 30 November 2026 |
| Assumed project start | **1 February 2027** (all month numbers in §13 and all regulatory dates in §12 are anchored to this) |
| Companion documents | 00 Technical proposal, 01 Mechanical design & materials, 02 Electronics, motors, sensors, cameras & power |
| Crops in scope | High-wire tomato, coloured capsicum, cucumber on cocopeat/hydroponic substrate with drip fertigation |
| House geometry in scope | Rows 40–100 m, paths 0.8–1.6 m; path surfaces of loose sand, soil, gravel, tarpaulin / plastic mulch film / ground cover, concrete and wet patches |
| Platform in scope | One wheeled robot: tyre-based 4-wheel-drive skid-steer base on four BLDC hub motors, mast 0.3–4.0 m working height, stabiliser legs for high work, autonomous docking at a single head-house dock |
| Environment in scope | 15–45 °C, 40–95 % RH, condensation, dust, fertigation water, disinfectants (Virkon, hypochlorite, quats), pesticide sprays |

**In scope of this document:** every software layer above the sensors and below the actuators — perception models, the per-plant digital twin, the knowledge base and rule engine, the decision engine and LLM copilot, the training programme run jointly with the client's agronomists, the cloud and edge platform, MLOps, and data governance.

**Out of scope:** mechanical design, arm kinematics, tool design, electrical and power design, and the functional-safety layer. The safety layer appears here only where it constrains the AI, which it does absolutely: **no model, rule or language model in this document has a path to motion.** Motion is owned by the safety MCU/PLC and safety LiDAR, independent of everything described below.

**Also out of scope, by the client's instruction:** suppliers, vendors, distributors and all commercial figures. Where a specific product, model or technology is named below it is named as a **technical reference example** so that an engineer can reproduce or check the claim, never as a purchasing recommendation.

**Three conventions used throughout, because they decide whether this document is useful or merely impressive:**

1. **Verified / estimate / unverified.** Every number is labelled. Published results are cited. Numbers we derived are marked *(our estimate)*. Claims we could not confirm against a primary source are marked *(unverified)* and are not used as design commitments.
2. **No commercially claimed benefit percentages are adopted as our targets.** Where competing systems claim chemical reduction or labour savings, we do not reprint the figure at all; we commit instead to measurable process metrics (coverage, lead time, agreement with agronomist ground truth).
3. **Shipped vs research-only.** Every model and dataset carries an SPDX licence identifier and a shipped/research flag. Licensing, not accuracy, is the sharpest constraint in this stack.

**The honest summary, stated once, up front.** The best published cut-point performance in a comparable system is **peduncle detection F1 ≈ 0.78** after a two-stage crop-and-segment pipeline [19], and published pruning-point recognition is **85.5 %** [21]. Commercially claimed de-leafing effectiveness sits in the mid-80 % range (a commercial claim, not adopted and not reprinted as a figure here). Lab-to-field accuracy for disease classification collapses from **95–99 % in the lab to 70–85 % in the field** [29], and PlantVillage-trained models fall to **~31 %** on field imagery [16]. We will not commit to numbers above that band. What we will commit to is a system in which the gap is measured, visible, and closed with the client's own data and the client's agronomists' own judgement.

---

## 1 AI system overview

The system is a loop, not a pipeline. Sensors produce observations; perception turns observations into typed facts about named plants; the digital twin holds state between visits; the Farm Brain decides; a deterministic rail authorises or escalates; the agronomist approves, rejects or edits; and that approval record is simultaneously the audit trail and the training label. The design centre is **provenance and reversibility**, not accuracy — because what the client is buying is their own agronomists' judgement made executable, auditable and transferable to new staff.

```mermaid
flowchart TD
  A[Sensors: RGB-D close, mast camera stack, thermal, multispectral, mast micro-climate, LiDAR/IMU] --> B[On-robot edge perception: detection, segmentation, cut-point, phenotyping heads]
  N[Fixed IoT bay nodes: T/RH/VPD/PAR/CO2, leaf wetness, substrate EC/pH/moisture, drain, dendrometers, sticky-trap cameras] --> M[Local MQTT broker]
  B --> M
  M --> C[Per-plant digital twin: Postgres + TimescaleDB, graph queries over the plant hierarchy]
  C --> D[Farm Brain: crop growth model, risk predictors, agronomist rules, LLM copilot RAG]
  D --> E[Deterministic execution rail: ALLOW / DENY / REQUIRE_APPROVAL / TRANSFORM]
  E --> F[Robot task queue - native constraint re-check on robot]
  E --> G[Agronomist approval queue - durable workflow checkpoints]
  G --> F
  G --> H[Label and feedback store]
  F --> I[Safety MCU/PLC + safety LiDAR - independent, owns motion]
  I --> A
  H --> J[Labelling: CVAT / Label Studio + SAM 3 proposals on edge server]
  J --> K[Training: cloud India region / burst GPU]
  K --> L[MLflow registry, shadow mode, canary OTA]
  L --> B
  C --> H
```

Four structural decisions follow from the evidence and are treated as requirements, not optimisations:

- **Two-scale perception is mandatory.** Full-image peduncle detection scored mAP@50 **0.435**; detecting the fruit first, inflating the box by 50 %, cropping and running a dedicated peduncle segmenter on the crop scored **0.741** with F1 **0.781** [19]. The mast camera stack and the close RGB-D views are one coarse-to-fine pipeline, not two subsystems.
- **Foundation models live on the edge server, never on the robot.** SAM 3 is 848 M parameters at ~30 ms per image on an H200-class GPU [4]; it is a labelling and offline-analysis engine. The robot runs small heads.
- **The approval queue and the label queue are the same artifact.** A tool marked `requires_approval` raises a typed checkpoint carrying a complete serialisable snapshot of state; the reviewer approves, rejects or edits arguments and the run resumes under a preserved run ID. **This is our design, not a cited result**; we implement it on a durable-execution workflow engine with first-class human-in-the-loop signals and replayable event histories [58], because hand-rolling durable checkpoints across a multi-day approval latency is the kind of thing that works in a demo and loses state in a dusty control room. That snapshot is the training signal.
- **Offline-first is a hard requirement.** Local broker, local time-series store, local object store are the source of truth; the cloud is a replica. Every write path must survive several days disconnected and reconcile without operator action. What the **robot** does when the **edge server** is unreachable is a different failure from a cloud outage and is specified separately and explicitly in §9.4.

---

## 2 Deployment scale, optical budget and data inventory

### 2.1 The reference deployment — stated first, because every number below depends on it

Every data-volume, storage and effort number below depends on how big the farm is and how many robots work it, so the deployment is stated here explicitly before any of them. **These are our working assumptions for a mid-sized commercial polyhouse operation; the client replaces them with their own survey and every number in §2 and §11 re-derives mechanically.**

| Quantity | Reference value | Basis |
|---|---|---|
| Protected area under one management | **6.0 ha** | mid-point of the 2–10 ha commercial band |
| Houses | **4** (mixed path surfaces: soil/sand, gravel, ground-cover film, concrete) | reflects the Indian installed base |
| Bay definition | 8 rows × 70 m, row spacing 1.6 m → **896 m² ≈ 0.090 ha** | §0 geometry |
| Bays | 6.0 / 0.0896 = **67 bays** (20/20/14/13 across H1–H4) | arithmetic |
| Plant density | 2.5 plants/m² high-wire | typical high-wire spacing |
| Plants | 67 × 896 × 2.5 ≈ **150,000 plants**, ~2,240 per bay | arithmetic |
| Fixed bay nodes | 1 per bay = **67** | §9 diagram |
| Sticky-trap camera nodes | 2 per bay = **134** | §4.2 |
| Dendrometer reference plants | 15 per house = **60** | §5 |
| **Robots** | **1** (additional robots optional, §2.1a) | the baseline is a single robot serving the whole farm |

**One robot serves the farm.** This is a design commitment, not a fallback: the robot runs a **continuous, event-driven, priority-scheduled rotation**, and the software stack described in this document is what makes a single machine sufficient. Scheduling priority, highest first:

1. **Event interrupts** — a suspected disease or virus observation, a lab result arriving, an alarm, an operator request.
2. **Work tasks due** — pruning, de-leafing, sampling, spot spray, harvest windows (P2/P3), each with a due-by date from the twin.
3. **Scouting rotation** — the background sweep that keeps every plant's state fresh, pre-empted by the two classes above and resumed where it left off.

**Imaging cycle time, derived — it is a function of farm area, not a fixed promise.** The unit of work is a full plant-wall scan of one bay:

- Path length per bay-scan = 8 rows × 70 m × 2 sides = **1,120 m**
- Average in-row progress including stops and strobe sync = **0.25 m/s** *(our estimate)* → 4,480 s = **1.25 h**
- Row-head turning on wheels: skid-steer pivots are confined to designated turning zones at the row heads, and on film or loose sand the manoeuvre is a slow multi-point one, so **8 × 120 s = 16 min** *(our estimate)* → **~1.5 h per bay-scan**
- 9 h operating day with two dock/charge windows inside it → **6 h productive** → **4 bay-scans/day**
- 6 operating days/week → **24 bay-scans/week**

So the **full-wall imaging cycle is ≈ 2.8 operating days per hectare** (11.2 bays/ha ÷ 4 bay-scans/day):

| Farm area | Bays | Full-wall cycle, one robot | Practical scouting pattern |
|---|---|---|---|
| **0.5 ha** | 6 | **~1.5 operating days** | every plant imaged at full resolution roughly daily |
| **1.0 ha** | 11 | **~3 operating days** | every plant every 2–3 days |
| **2.0 ha** | 22 | **~5.5 operating days** | weekly full-wall cycle, comfortably |
| **6.0 ha (reference)** | 67 | **~17 operating days ≈ 2.8 calendar weeks** | **fortnightly coverage-only sweep of every bay** (§2.2, 2 frames/m at up to 0.4 m/s → ~1.05 h/bay → ~36 bay-scans/week) **plus a weekly full-wall scan of the risk-weighted subset** the twin flags |

**Stated plainly, because it is the honest version:** on a 0.5–1 ha farm one robot images every plant every one to three days and a weekly full-wall gate is easy. At the 6 ha reference the same robot cannot give every bay a full-wall scan every week, and this document does not pretend otherwise. What it gives instead is a **two-tier rotation** — a light coverage-only sweep of everything on a fortnightly cycle, and full-wall scans concentrated by risk weight (bay history, climate risk score, trap counts, time since last visit, crop stage) — plus stratified sampling so the farm-level state estimate stays unbiased even where visits are sparse. P2 and P3 intervention work consumes the same robot-hours and pushes the scouting cycle out further; the schedule is explicit about this and the realised cycle time is a tracked KPI (§8.6), not an assumption.

### 2.1a What a second or third robot buys

Additional robots are a **throughput option, never a requirement**. They are identical machines on the same edge server, the same twin and the same model registry; nothing in §3–§12 changes except the arithmetic.

| With | Full-wall cycle at 6 ha | What it unlocks |
|---|---|---|
| **1 robot (baseline)** | ~2.8 weeks | risk-weighted full-wall scans + fortnightly light sweep; P2 intervention work displaces scouting hours |
| **2 robots** | ~1.4 weeks | a weekly full-wall cycle at 6 ha, or one robot dedicated to intervention shifts while the other scouts |
| **3 robots** | ~0.9 weeks | a weekly full-wall cycle **and** a continuous intervention shift, with slack for charging and maintenance |

Roughly: each additional robot buys **one more weekly full-wall pass or one intervention shift** at the reference scale. Multi-robot scheduling, cross-robot deconfliction in a shared path and the per-robot model-promotion channel are P3 items (§13); nothing in P1 or P2 depends on more than one robot existing.

**Narrow-path sensitivity, stated because it changes the cycle time.** §2.2 shows that paths below ~1.1 m force a two-pass capture. Bays on 0.8–1.0 m paths therefore take **2× the scan time** and produce **2× the imagery per scan**. With one robot the robot-hours are fixed, so the consequence is a **doubled cycle time rather than a doubled data rate**: if all 67 reference bays were narrow-path, the full-wall cycle at 6 ha stretches to ~5.6 weeks, and the light sweep from fortnightly to monthly. The client's path-width survey is consequently a planning input, not a detail, and it is listed in §14.2.

### 2.2 Optical budget — the numbers the imaging claims actually rest on

Before any imaging claim is made, the capture geometry has to be shown physically possible in a 0.8 m path. 12 MP = 4,000 × 3,000 px. Mast stack = 4 cameras covering the 0.3–4.0 m working height = 3.7 m of plant wall.

| Quantity | 1.6 m path | 0.8 m path |
|---|---|---|
| Robot centreline to plant wall | 0.80 m | 0.40 m |
| Camera standoff (mast offset 0.15 m) | **0.65 m** | **0.25 m** |
| Vertical coverage needed per camera (4 cameras, 10 % overlap) | 1.02 m | 1.02 m |
| Required vertical FOV | 2·atan(0.51/0.65) = **76°** | 2·atan(0.51/0.25) = **128°** — not usable |
| Ground sample distance at the wall (3,000 px over coverage) | **0.34 mm/px** | 0.34 mm/px (two-pass) |
| Horizontal coverage per frame | 4,000 × 0.34 = **1.36 m** | 1.36 m |
| Overlap at 4 frames/m (0.25 m advance) | **82 %** | 82 % |
| Stereo baseline (mast pair) | **0.12 m** | 0.12 m |
| Focal length | 1,500/tan(38°) ≈ **1,920 px** | 1,920 px |
| Depth σ at 0.65 m, σ_disparity 0.3 px | 0.65²×0.3/(1920×0.12) = **0.55 mm** | at 0.25 m: **0.08 mm** |
| Depth σ at 1.0 m (far side of a wide canopy) | **1.3 mm** | — |

Four consequences, all of them design commitments:

1. **A 4-camera mast cannot cover 3.7 m in one pass from a 0.25 m standoff.** On paths < 1.1 m the capture is **two passes with the mast at two heights**, each pass covering 1.85 m at a usable 76° FOV. This doubles frames and scan time for those bays (§2.1).
2. **4 frames/m is chosen for multi-view reconstruction and occlusion recovery, not for coverage.** Coverage alone is satisfied at 0.75 frames/m. A coverage-only scan mode at 2 frames/m halves stream 1 and is offered as an operating mode for low-risk weeks.
3. **Stereo is not the limit on height accuracy.** Sub-mm depth noise at these standoffs means the ±10 mm height budget (§5) is dominated by **plant-wall registration and the fiducial reference**, not by the stereo pair. That is where the P1 effort goes.
4. **Lesion-scale detail is not a mast-stack job.** 0.34 mm/px is a routing resolution. Early lesions, mycelium and mite stages need the macro tool at 60–80 mm standoff (~20 µm/px), which is exactly the division of labour in §4.1 — and which makes the abaxial imaging pose a mechanical requirement (§4.1, flagged to document 01, mechanical design).

### 2.3 Wheeled capture on real farm surfaces — the AI consequences, not just the mechanics

The platform is a tyre-based 4WD skid-steer base, so **every** capture in this system is wheeled capture on an uncontrolled surface. There is no rail anywhere in the design: rail-and-trolley systems are standard in Dutch glasshouses and were considered and rejected for this project, because installing pipe rails in the client's polyhouses is not practical. The consequence is that the capture geometry is a measured per-frame quantity rather than a fixture of the vehicle, and the perception stack is built around that from the start. The table states the gap honestly by comparing against the rail-borne capture the published literature usually assumes.

| Aspect | What a rail-borne capture would give (the literature's baseline) | What our wheeled base actually gives, and how we handle it |
|---|---|---|
| Localisation | 1-D constraint; plant address from carriage position + a fiducial every 10 m | 2-D: 3D LiDAR + IMU + wheel odometry (+ optional VIO) fused in an EKF, map-based localisation, LiDAR/stereo row-following holding ±2–3 cm lateral offset, AprilTag/QR fixes on row-end posts and plant-ID tags. Wheel slip reaches ~10 % on loose sand and is **detected** by comparing odometry against LiDAR/VIO. **≤ 10 cm plant addressing met with fiducials every 5 m, row-head tags and headland loop closure** |
| Imaging standoff | fixed by the gauge, ±10 mm | varies ±80 mm with path crown, ruts, tyre sink on sand and film folds → **per-frame standoff from depth is mandatory**, never assumed |
| Height datum | the rail plane | the ground is not a datum on sand or film; height references gutter and high-wire fiducials only. For mast work above ~1.5 m the robot stops and deploys its stabiliser legs, which also levels the chassis against the IMU and gives a repeatable datum for that pose |
| Motion blur | low and constant | higher and variable; strobe duration and mast damping are sized for the worst surface, not the average one |
| Capture trigger | constant speed → uniform 4 frames/m | **distance-triggered from fused odometry, never time-triggered**, because speed is not constant on sand or across a hose crossing |
| Turning | not applicable | pivot turns are confined to row heads and designated hard turning zones; on tarpaulin, mulch film and loose sand the manoeuvre is slow and large-radius or multi-point, because a scrubbing pivot tears film and digs in. Turning behaviour is driven by the **surface tag in the farm map**, and the turn time is in the §2.1 cycle arithmetic |
| Calibration | one calibration per house | per-house **and** per-surface-class calibration |

**Consequence carried into the data model:** every observation is written with `(standoff_mm, blur_metric, localisation_mode, path_width_class, surface_class)`, the twin's estimator down-weights accordingly (§7.1), and every labelled frame is tagged with its surface and path-width class so that a model is never trained across, say, concrete-path and loose-sand capture without that being visible in the model card (§8.7).

### 2.4 Data inventory

Rates and sizes below are design estimates derived from the sensor set, the §2.1 deployment and the §2.2 geometry; they are the sizing basis, not measured facts.

**Basis for imagery:** mast stack captures the plant wall at 4 frames/m/side at 12 MP (~2.5 MB JPEG q90, i.e. **0.21 MB/MP** — the bytes-per-megapixel figure used consistently below). One plant-wall scan of one row side = 70 × 4 = 280 frames ≈ 700 MB. Both sides = 1.4 GB/row. 8 rows = **11.2 GB per bay-scan**. At 4 bay-scans/robot/day → **44.8 GB/robot/day** *(our estimate)*. Note that this rate is set by **robot-hours, not by farm size**: the same robot generates the same daily volume on a 1 ha farm as on the 6 ha reference, and what changes with area is the cycle time (§2.1), not the data rate.

**Streams are split into per-robot and site-wide**, so that the per-robot figures stay valid if the client later adds a second or third robot (§2.1a) and the site-wide figures are not multiplied by mistake.

**(A) Per-robot streams**

| # | Stream | Source | Rate | Volume/robot/day | Hot retention | Cold retention |
|---|---|---|---|---|---|---|
| 1 | Mast RGB plant-wall frames | 4× 12 MP mast cameras | 4 bay-scans/day | **44.80 GB** | 30 d full-res | crops + sampled frames, 5 y |
| 2 | Close RGB-D colour+depth | 2× RGB-D on arms | ~4,000 events/day @ ~6 MB | **24.00 GB** | 30 d | detection crops only, 5 y |
| 3 | Radiometric thermal | 1 radiometric camera | 1 scan/day, 640×512 × 2 B | **0.60 GB** | 45 d | per-plant ΔT values, 5 y |
| 4 | Multispectral | ~10-band head | 2 scan days/week | **3.00 GB on scan days** (0.86 GB/day amortised) | 45 d | index rasters, 5 y |
| 5 | Hyperspectral (R&D payload, fitted when the transect is scheduled) | 1 transect/week | **20.00 GB on transect days** (2.86 GB/day amortised) | 90 d | retain all, R&D |
| 6 | Macro/UV tool imagery | arm macro tool | ~300 leaves/day @ 8 MB | **2.40 GB** | 60 d | all, 5 y (disease evidence) |
| 8 | Mast micro-climate | T/RH/PAR/CO₂ at 4 heights | 1 Hz while moving | **0.035 GB** | 1 y raw | 10 y compressed |
| 11 | LiDAR + IMU navigation logs | nav LiDAR, IMU | 10 Hz, ring-buffered | 18 GB generated, **1.50 GB kept** (kept is the figure used in every total) | 7 d | incident segments only |
| 12 | Safety LiDAR events | safety layer | event-driven | **<0.001 GB** | 2 y | 10 y (safety record) |
| 13 | Robot task attempts | task executor | every attempt, success **and** failure with cause | **0.005 GB** | 5 y | 10 y |
| 14 | Tool telemetry (cut forces, spray volumes, sterilisation cycles) | tool controllers | 50 Hz during use | **0.120 GB** | 1 y | aggregates 10 y |
| 15 | Model inference records (model_id, version, confidence, uncertainty) | on-robot runtime | one per inference | **0.080 GB** | 1 y | 10 y (audit) |
| **20** | **Human-adjacent frames (person detected)** | all cameras | ~3 % of streams 1+2 | **2.06 GB — a carve-out of streams 1–2, NOT an addition** | **7 d, India-resident, excluded from training** | not retained |

Per-robot typical day (streams 1, 2, 3, 6, 8, 11-kept, 12, 13, 14, 15) = 44.80 + 24.00 + 0.60 + 2.40 + 0.035 + 1.50 + 0.001 + 0.005 + 0.120 + 0.080 = **73.54 GB**.

**(B) Site-wide streams**

| # | Stream | Rate | Volume/day | Hot | Cold |
|---|---|---|---|---|---|
| 7 | Sticky-trap camera frames | 134 nodes × 2 frames/day @ 2.5 MB (see below) | **0.67 GB** | 90 d | all + counts, 5 y |
| 9 | Fixed bay node telemetry | 12 ch × 67 nodes × 1,440 × 24 B | **0.028 GB** | 2 y raw | 10 y |
| 10 | Dendrometers | 60 plants, 1/min | **0.002 GB** | 5 y | 10 y |
| 16 | Approve/reject decisions + edits | event-driven | **0.002 GB** | immutable, 10 y | 10 y |
| 17 | Rule-engine decision log | every evaluation | **0.040 GB** | 1 y | 10 y (audit) |
| 18 | Lab confirmation results (lateral flow / LAMP / PCR) | event-driven | **<0.001 GB** | permanent | permanent |
| 19 | Copilot conversations + retrieved chunks | event-driven | **0.010 GB** | 1 y | 2 y |

Site-wide total = **0.75 GB/day**.

**Stream 7 is specified by pixel size, not by copying a research camera.** The requirement is **≥ 80 µm/px at the trap face** [30]. A 100 × 250 mm trap at 80 µm/px needs 1,250 × 3,125 px = **3.9 MP minimum**; we specify a 12 MP node camera at the trap working distance, giving ~55 µm/px with margin, at 0.21 MB/MP → **2.5 MB/frame**. 134 × 2 × 2.5 MB = **0.67 GB/day**. Specifying the node by the µm/px requirement rather than by copying a research paper's sensor keeps the frame size consistent with this document's own bytes-per-megapixel basis.

**(C) Totals, with every contribution shown — one robot (§2.1)**

| Case | Arithmetic | Total |
|---|---|---|
| Typical day, no multispectral or hyperspectral | 73.54 + 0.75 | **~74 GB/day** |
| Weekly average (multispectral 2 d/wk, hyperspectral 1 transect/wk) | 74.29 + 3.00×(2/7) + 20/7 = 74.29 + 0.86 + 2.86 | **~78 GB/day** |
| Peak day (multispectral + a hyperspectral transect on the same day) | 73.54 + 3.00 + 20 + 0.75 | **~97 GB** |
| Imagery share of the weekly average | 44.80 + 24.00 + 0.60 + 2.40 + 0.86 + 2.86 + 0.67 | **~76 GB (97 %)** |
| Human-adjacent carve-out | 3 % of 68.80 | **2.06 GB/day, carved out of streams 1–2** |

**If the client adds robots (§2.1a),** multiply the per-robot column of table (A) by the robot count and add the unchanged site-wide 0.75 GB/day: two robots give ~149 GB/day typical, three ~221 GB/day. Hyperspectral stays a single R&D payload and is not multiplied. The §9.3 edge sizing and the §11.2 storage table are derived for one robot and both scale linearly in the per-robot streams.

Multispectral and hyperspectral are **in** the weekly average and **in** the peak, amortised as shown; they are out of the "typical day" line, which exists so the client can see the floor. WAN egress is budgeted **first**, at **120 GB/week for the site**, and the active-learning sampler is fitted inside it — not the other way round. Only four classes of imagery cross the WAN: per-plant crops around detections, hard negatives and high-uncertainty frames chosen by the sampler, a fixed random sample for drift monitoring, and everything linked to a lab-confirmed disease or virus event.

Imagery never travels over MQTT. The message ceilings alone make this clear — 256 KB device-to-cloud on a comparable managed broker, and 1 MB only on a newer connection profile that is **in preview and limited to one hub tier** [68]. Telemetry goes over MQTT; imagery goes to an S3-API object path with a signed-URL handshake announced on MQTT. This also makes offline operation trivially correct: the object store is local and the announcement replays.

---

## 3 Perception model catalogue

### 3.1 On-robot heads

| Task | Model choice | Dataset bootstrap | Target metric (P1 acceptance) | Edge FPS budget |
|---|---|---|---|---|
| Fruit/truss **box** detection (plant wall) | **RF-DETR small**, Apache-2.0 code and COCO weights [2][3] | COCO-pretrained → generic tomato set → client fine-tune [20] | **box mAP@50 ≥ 0.80** at visibility > 50 % *(our target, to be confirmed in P1)* | 10 FPS sustained at 1280 px |
| Fruit/truss **instance mask** | same trunk, mask head | as above | **mask mAP@50 ≥ 0.65** at visibility > 50 % *(our target, to be confirmed in P1)* | shares the 10 FPS budget |
| Ripeness grading (5 classes/cultivar) | RF-DETR classification head, FP16 | agronomist-labelled client crops; Laboro Tomato and BUTom21 **benchmark only** [10][12] | per-class recall ≥ **0.85 × the measured inter-agronomist ceiling** for that class; confusion only between adjacent stages. **Provisional until the first κ report (§8.2)** | 15 FPS on crops |
| Peduncle / cut-point segmentation | dedicated head on 50 %-inflated crop, 96×96–192×192 | synthetic capsicum + public pepper sets, then client labels [19] | F1 ≥ 0.75, **cut-point 3D error ≤ 4 mm** (inside §8.2's 5 mm consensus band, so a model at target is validatable against the labels) | 20 FPS on crops |
| Side-shoot / sucker segmentation | DINOv3 ConvNeXt trunk + light seg adapter [6][7] | sucker seg prior art [22] + client labels | pruning-point accuracy ≥ 0.80, skip-if-uncertain ≥ 0.15 initially | 8 FPS |
| De-leafing candidate leaf | same trunk, second adapter | PhenoBench leaf instances + visibility [14] | leaf selection agreement with agronomist ≥ 0.85 | 8 FPS |
| Disease lesion detection/seg | transformer-backbone segmenter (SWIN-class; 88 % vs 53 % for CNNs on real-world imagery [29]) | **client-house labels only** — see §3.2; every public disease set in the register is benchmark-only or licence-blocked | **client-house F1 only**; no published number quoted | 5 FPS |
| Pest + beneficial ID on trap frames | **BioCLIP 2** embeddings + linear head [8][9] | **our own captures from the client's own trap type** (per-trap-type models are mandatory anyway, §4.2); public corrected trap set only after licence clearance [31] | **overall** external mAP@50 ≥ 0.80; **per-species floor reported separately and set after the first external evaluation**, lower for thrips | batch, off-row |
| Person / blocked-view detector | small CNN | COCO person + client site | recall ≥ 0.99 — a **safety and ignore-logic** target. **It is not the privacy control**; that is the second-stage edge screen in §12.2 | 30 FPS |
| Navigation obstacle detection | YOLO-class CNN, DLA | site capture | **design objective** miss rate at 0.5 m ≤ 1e-4. Not an acceptance gate: demonstrating 1e-4 at useful confidence needs of order 10^5 labelled near-range events, which P1 will not produce. P1 reports the measured rate on the events we do have, with the event count and the confidence interval | 30 FPS |
| Stem/leaf point-cloud organ seg | point-cloud seg on Pheno4D pretrain [13] | Pheno4D + client caliper-verified scans | stem IoU ≥ 0.80 | 2 Hz |

**Edge budget, honestly derived.** Official Jetson benchmarks at 640 px with TensorRT put a nano-class detector on AGX Orin 64 GB at **2.62 ms FP16 (≈382 FPS)**, a small at **3.76 ms (≈266 FPS)**, a medium at **6.24 ms (≈160 FPS)** [1]. **Those figures are for a YOLO-family model, not for RF-DETR**, and they are not the constraint. The constraint is the full loop: the best-documented comparable system ran pepper+peduncle detect-and-localise at **~100 ms mean**, viewpose at **5 Hz**, pose updates at **10 Hz**, grasp/cut-pose at 100 Hz — on a desktop Core i7 + RTX 4070 mobile, **not a Jetson** [19]. We therefore budget the whole chain (capture → strobe sync → detect → crop → segment → 3D fit → IK) and promise frame rates the manipulator can consume.

**Per-engine compute placement.** Published "N streams per DLA" figures are verified wording for specific reference pipelines at a given resolution, codec and model [28]; they are not a general camera budget, and our quantisation policy below leaves only three DLA-eligible nets. Placement is therefore stated explicitly, per head:

| Head | Precision | Device | Input | Budgeted ms | Cadence |
|---|---|---|---|---|---|
| Fruit/truss box + mask | FP16 | GPU | 1280 px | **35** | every plant-wall frame |
| Ripeness head | FP16 | GPU | 192 px crops, batch 8 | **12** | every frame with fruit |
| Peduncle / cut-point | FP16 | GPU | 192 px crops | **10** | on demand (P2+) |
| Side-shoot + de-leaf adapters (shared DINOv3 trunk) | FP16 | GPU | 512 px | **25** (trunk 18 + 2 × 3.5) | every 2nd frame |
| Disease lesion seg | FP16 | GPU | 640 px | **60** | 2 FPS, off the motion loop |
| Point-cloud organ seg | FP16 | GPU | — | **400** | 2 Hz, off-row |
| Person / blocked-view | INT8 **if measured to help**, else FP16 | DLA0 | 640 px | **8** | every frame |
| Navigation obstacle | INT8 **if measured to help**, else FP16 | DLA1 | 640 px | **8** | every frame |

Derived GPU occupancy: in the worst case where the four plant-wall heads all fire on one frame inside a 100 ms (10 FPS) window, GPU-resident inference is 35 + 12 + 10 + 25 = **82 ms, i.e. 0.82 occupancy**; at the sustained 8 FPS design point with the disease head at 2 FPS and point-cloud work off-row, occupancy is **~0.65** *(our estimate; measured in P1)*. The number is derived from the placement table above rather than asserted as a headline percentage.

**What actually caps camera count is decode and ISP, not DLA slots.** At 0.25 m/s and 4 frames/m the mast stack produces 1 frame/s/camera = **4 × 12 MP/s = 48 MP/s** of ISP and JPEG-encode load, plus 2 RGB-D streams at 30 FPS 1080p and one thermal stream. That ISP/encode budget, measured in P1, is the number that decides whether a fifth mast camera is possible.

**Quantisation policy.** INT8 is widely assumed to buy a large multiple over FP32, and on this class of part the published evidence does not support it. What the cited benchmark page shows for a nano detector is TensorRT **INT8 at 1.52 ms against FP32 1.90 ms — about 1.25x** — and INT8 **slower than FP16 at 1.39 ms**, while losing about 0.05 mAP (0.4797 → 0.4273) [1]. Policy therefore: **FP16 by default everywhere**, including grading, disease and cut-point heads; **INT8 adopted only where it is measured to help on the actual target part**, which today is nowhere until we measure it. Measuring FP32/FP16/INT8 for the navigation, obstacle and person heads on AGX Orin 64 GB is a **named P1 deliverable** (§13) alongside the latency benchmarks, with per-client INT8 calibration and per-class validation before any head is promoted. This matters more than it looks: the person head sits in a safety and ignore-logic chain, and it must not be sized on an unmeasured speed-up.

**No published Orin latency exists for RF-DETR, SAM 3, DINOv3 or BioCLIP 2.** Measuring them is a named P1 deliverable (§13). Anyone quoting an Orin FPS for these today is fabricating it.

**Declared upgrade path.** AGX Orin **64 GB** is the specified part and remains the correct, best-supported choice today on JetPack 7.2 (Orin joined the JetPack 7 line at 7.2: Ubuntu 24.04, kernel 6.8, CUDA 13, preemptible RT kernel, MIG) [71][72]. A TOPS headline is deliberately not quoted: it carries no design weight, and the figures in circulation are for the 32 GB module, which is not the part being proposed. The Thor-class part is claimed at ~7.5x the AI compute at ~3.5x better energy efficiency (**a vendor claim, not adopted**) and is stated here as the declared upgrade path rather than left for the client to discover.

### 3.2 Dataset register with licences

Every entry carries an SPDX identifier or is explicitly blocked. "Open" and "permissive" are not licence identifiers and are not used in this register; the §10.2 CI gate ("licences declared", "no non-commercial dataset in a shipped lineage") can only run against this column.

| Dataset | Content | Licence (SPDX) | Shipped? | Role |
|---|---|---|---|---|
| **PhenoBench** [14] | 1,407 train / 772 val at 1024², semantics + plant & leaf instances + **pixel-wise visibility/occlusion 0–255**, plus a large unlabelled SSL pool | `CC-BY-SA-4.0` (ShareAlike is viral on derived **datasets**) | Pretrain only, pipeline isolated | Occlusion is our dominant failure mode and almost nothing else labels it |
| **Pheno4D** [13] | 77 labelled tomato + 49 maize registered point clouds, per-point soil/stem/leaf + leaf instances, multi-day | **NOASSERTION** — "freely accessible", no licence text; written permission required before use | **Blocked pending licence** | Best available 3D organ-seg and daily-growth pretrain |
| **Laboro Tomato** [10] | 804 instance-seg images, 2 size × 3 ripening classes | `CC-BY-NC-SA-4.0` | **No — never in shipped weights** | Benchmark comparison only |
| **BUTom21 / BUTom-ST21** [12] | robot-acquired commercial tomato, pixel-level ripeness | `CC-BY-NC-ND-4.0` (no derivatives → no fine-tuning) | **No** | The most on-point set in existence and the licence forbids using it. Validation reference |
| **tomatOD** [11] | fruit localisation + ripening, simulates a soilless-greenhouse arm | **NOASSERTION** *(unverified)* | **Blocked pending licence** | Closest in intent to P3 |
| **PlantVillage** | 54,306 lab images, 14 crops, 38 classes | **NOASSERTION** — stated as `CC0-1.0` on some mirrors, not confirmed against an authoritative release *(unverified)* | Sanity check only, pipeline-isolated | See caveats below |
| **PlantDoc** [17] | 2,922 field samples, 27 classes | **`CC-BY-NC-SA-4.0`** to the best of our reading of the repository terms — **to be confirmed against the repository before the P1 code freeze** | **No — benchmark only** (non-commercial implies unshippable under §10.2) | Benchmark and error analysis. It is **not** what the shipped disease head is trained on |
| **AgriPath-LF16** [18] | 111k images, 16 crops, 41 diseases, explicit lab-vs-field split | **NOASSERTION** *(unverified)* | **Blocked pending licence** | Best-designed disease benchmark found; the paired split is how we would prove robustness |
| **TFDD** [26] | 288 tomato fruit-disease images, Bangladesh field/market | Mendeley Data per-dataset terms — to be read and recorded as SPDX before use | **Blocked pending licence** | Closest capture conditions to Indian polyhouses |
| Roboflow `cucumber-dataset-eklqo` [25] | 1,566 images, YOLO instance seg | **`CC-BY-4.0`** | **Yes** | Rare licence-clean cucumber seg data |
| Yellow sticky trap (corrected) [31] | 284 images at 5184×3456, 8,114 boxes, incl. *Macrolophus pygmaeus* and *Nesidiocoris tenuis* | **NOASSERTION on the mirror**; the upstream release is reported `CC-BY-4.0` *(unverified)* | **Blocked pending licence** | Biocontrol-vs-pest discrimination. Until cleared, the trap head cold-starts on our own captures from the client's own trap type |
| Synthetic capsicum | used to train a stem segmenter in prior art [19] | **NOASSERTION** *(unverified)* | **Blocked pending licence** | Synthetic was good enough for the **stem** class — our intended cold-start for capsicum |
| **GrowliFlower** [15] | per-plant time series, ~14,000 plant coordinates, 740 plants with traits | **NOASSERTION** — no licence stated | No | Method reference for per-plant time-series tracking |
| **Client-site dataset (P1 deliverable)** | our capture: 4 houses × 3 cultivars × 2 plantings/year | client-owned, our processing rights per contract | **Yes — primary, and for disease the only one** | The only asset that makes accuracy claims survive contact with Indian polyhouses |

**What this register means for the shipped models, stated plainly.** Seven of fifteen entries are blocked pending a licence, and both disease sets are either non-commercial or unresolved. Therefore: **the shipped disease head is fine-tuned on client-house labels only**, with PlantDoc and PlantVillage used for benchmark comparison and error analysis in a pipeline-isolated environment, and AgriPath-LF16 added only if its licence clears. The shipped cucumber segmentation lineage is `CC-BY-4.0` [25] plus client labels. The shipped trap lineage is client-trap captures plus BioCLIP 2 embeddings. Any dataset without an identified licence is blocked by the §10.2 CI gate before it can reach a shipped model, which is why the register carries an explicit shipped/blocked column rather than a prose note. A licence-clean, peduncle-labelled cucumber set is still being sought (§14.2).

**The PlantVillage caveats, stated in the proposal because they will otherwise be discovered later.** PlantVillage-trained models fall to **~31 %** on field images; a model trained on only a small fraction of **background pixels** performs far above chance, which means the label is partly predictable from the capture background — significant capture bias [16]. Both PlantVillage and PlantDoc are dominated by solanaceous crops, which happens to favour tomato and capsicum but leaves **no transfer evidence for cucurbits**. Consequence: **every disease-accuracy number we quote to the client comes from the client's own houses.** This is also the technical justification for the agronomist labelling loop and for the hard virus guardrail in §4.

**Geography gap, named as a risk and a moat.** Almost all greenhouse perception data is Dutch, Japanese or EU glasshouse. Indian polyhouse conditions — 15–45 °C, 40–95 % RH, condensation on optics, dust, concrete or soil paths, different cultivars and light — are represented in **no public dataset** except marginally [26]. The client-site dataset is therefore a P1 deliverable in its own right, and **condensation and dust on optics belong in the failure-mode list, not only in the IP rating.**

---

## 4 Disease, pest and virus pipeline

### 4.1 What each modality is allowed to claim

| Modality | Allowed claim | Not allowed |
|---|---|---|
| RGB-D + strobed LED at fixed working distance | lesion detection and segmentation once symptoms are visible | presymptomatic diagnosis |
| Macro / UV arm tool | **adult and mobile juvenile** mite, thrips and whitefly stages; **abaxial whitefly and mite colonies, whitefly pupae and mite eggs on the leaf underside**; early mycelium and conidiophores | species-level virus ID; **thrips egg counts** — thrips oviposit *inside* leaf tissue and are not countable by surface macro imaging at any resolution; whole-plant egg or pupa totals extrapolated from a few leaves |
| Multispectral (<20 bands) | anomaly **routing** — where to send the macro tool | diagnosis; indices confound disease with water and nutrient stress |
| Radiometric thermal | ΔT = T_leaf − T_air, wilt and root-zone/irrigation flags, dew-point validation | lesion detection |
| Hyperspectral (R&D payload, one robot) | band **selection** for the production multispectral stack; building a presymptomatic evidence base | a Phase-1 deliverable. Presymptomatic cucumber downy mildew at 24–48 h post-inoculation reached only **~81.5 % accuracy / ~72 % precision / ~73 % recall** [39], and sensor-based detection is documented as "more challenging" at low severity [38] |

**The abaxial imaging pose is a mechanical requirement, not a software wish.** The stages that matter — whitefly eggs and pupae, mite eggs and colonies — sit on the **leaf underside** at 0.1–0.3 mm. Imaging them needs the arm to present the macro tool **under** a leaf at a fixed short standoff of 60–80 mm with its own illumination, hold it steady against canopy movement, and do so inside a 0.8–1.6 m path. That requires a wrist pose envelope, a leaf-support or gentle-lift feature, and condensation management on the macro optics at 40–95 % RH. **This is flagged to document 01 (mechanical design — arms, tools and end-effectors) as a requirement, and "leaf-underside access in a 0.8–1.6 m path" is listed in §14.2 as an open question**, because if it is not achievable the macro tool's allowed claims shrink to adaxial symptoms and adult counts only. §2.4's macro stream (~300 leaves/day) is accordingly specified as **~200 abaxial + ~100 adaxial poses per robot-day**.

**Strobed LED at fixed working distance is the highest-leverage engineering decision in this section.** It converts a field problem back toward the lab problem that the published 95–99 % numbers were measured in [29] — which is the only legitimate way to narrow the 70–85 % field gap without pretending it does not exist.

### 4.2 Pest counting on sticky traps — the strongest Phase-1 claim

Species-level detection of thrips and whiteflies on yellow sticky traps is largely a solved problem at commodity-camera resolution. The anchor result: four species (*Frankliniella occidentalis*, *Echinothrips americanus*, *Bemisia tabaci*, *Trialeurodes vaporariorum*), **5,105 internal 640×640 patches at 3.2 × 3.2 mm each** (i.e. captured at ~5 µm/px), evaluated on an **external test set of 246 patches**, with **per-model overall mAP@50 of 79–89 % and F1@50 74–87 %**; a nano-class model at 2.6 M parameters reached overall mAP@50 80 % / F1@50 77 % externally and the best model 89 % / 87 % [30].

**Read the two resolution figures together, because they look contradictory and are not.** Models were trained on **5 µm/px** native captures; the paper's own downsampling study then identified **80 µm/px** as the coarsest resolution that still holds its ~70 % feasibility threshold. 80 µm/px is therefore the *specification floor* derived from 5 µm/px *data*, not a second measurement [30].

Three design rules follow, and they are requirements:

1. **80 µm/px at the trap face is the spec**, not a goal — above it, performance drops sharply and worst for the smaller thrips [30]. This sizes both the fixed trap-node camera (§2.4, stream 7) and the robot's trap-imaging pose, and it mandates **own illumination at fixed working distance**, not ambient greenhouse light.
2. **Insect residence time and decay matter more than model accuracy.** Counts are modelled as **new catches per interval with decay** (*B. tabaci* wings decay fast), never as cumulative blobs, and trap rotation is an SOP step in the pipeline. This is the commonest silent failure in trap dashboards.
3. **Biocontrol-agent discrimination is a requirement, not a detail.** The public corrected dataset labels *Macrolophus pygmaeus* and *Nesidiocoris tenuis* precisely because growers release them [31]. Counting the client's own biocontrol releases as pests will destroy agronomist trust faster than any accuracy shortfall.

**What we therefore commit to, and what we do not.** The commitment is **overall external mAP@50 ≥ 0.80**, which the smallest cited model reached. A **per-species floor is reported separately and set after the first external evaluation**, and it will be lower for thrips: the cited paper's own resolution analysis makes *F. occidentalis* the weak, resolution-limiting class. **We do not commit to a per-species ≥ 0.80 floor including the smallest thrips**: that is stronger than the evidence supports, and the external set is 246 patches, so the confidence interval on any per-species number from it is wide and will be printed alongside it.

Models are **trained per trap type**: a change of brand, colour or glue invalidates the model. Per-species accuracy is quoted per species or not at all — the variance is real and is visible inside the cited work itself, where thrips and whitefly classes do not perform alike [30].

### 4.3 Risk models first, ML second

The simplest and most auditable layer runs on the fixed bay nodes alone, with no robot and no neural network, and ships in Phase 1:

| Model | Inputs | Output and evidence |
|---|---|---|
| Cumulative effective infection time, *B. cinerea* | T and RH at 10-min intervals, mycelial growth-temperature response | three-level index (safe/caution/dangerous). In the cited trial, first disease occurrence was confirmed **3 days after the third "dangerous" judgement** [35]. **This is one retrospective observation at one site reported in society proceedings, not established predictive performance.** We ship the index in P1 as a scouting router and commit to local validation against the client's own confirmed outbreaks before it drives any advice |
| RH > 90 % duration warning | duration of RH > 90 %; nocturnal **ventilation** as the lever | risk levels by RH > 90 % duration. The leaf-wetness and ventilation evidence we can cite is [36][37]; the specific "unheated Mediterranean house" risk-level table in circulation **could not be re-sourced against a primary reference and is marked *(unverified)***. The qualitative conclusion — that duration of RH > 90 % is the actionable variable in an unheated house — is what we ship, with thresholds set from the client's own first season |
| Leaf wetness from leaf temperature vs dew point | modelled leaf temperature at several canopy heights vs dew point | wetness/dryness duration, co-optimising ventilation and grey-mould prevention [36]; directly justifies the mast micro-climate stack at several heights plus radiometric leaf temperature |
| Wetness-from-RH substitution | RH in place of leaf-wetness sensors | recommended because RH sensors are far easier to standardise and calibrate [37]. **Design consequence: no action ever depends on a single leaf-wetness sensor** |
| Powdery mildew temperature-hours index | hourly canopy T | *(unverified — to be adapted and locally validated, not quoted)* |

In an unheated Indian polyhouse the controllable lever is **ventilation and air movement timing**, not heating pipes. The botrytis logic therefore outputs ventilation and screen advice.

### 4.4 Virus: suspicion only, lab confirmation mandatory

**Imaging cannot call a virus.** Hyperspectral discrimination of tomato yellow leaf curl disease from healthy tissue is established [40], but no method separates ToBRFV from ToMV/ToMMV/TMV by imaging — and antibody-based lateral flow does not discriminate within the tobamovirus group either *(cross-reactivity is reported in supplier-published assay data; peer-reviewed confirmation is outstanding and is listed in §14.2)*. Therefore the model's output classes are **symptom syndromes**: "tobamovirus-like mosaic/rugose", "begomovirus-like curl/yellowing", "CMV-like mosaic" — with a suspicion score. This is scientifically honest and legally safer: a false ToBRFV call can trigger crop destruction and trade consequences.

```mermaid
flowchart LR
  A[Imaging: symptom syndrome + suspicion score] --> B[Twin event: virus-suspicion, plant ID, autonomy forced to L0/L1]
  B --> C[Leaf-punch sample, per-sample sterilisation, chain-of-custody ID]
  C --> X[Nucleic-acid extraction + per-run positive and negative controls]
  X --> D[Tier 1 on-farm antibody lateral flow - screen only]
  D -->|positive| E[Tier 2 on-farm isothermal RPA/LAMP at single temperature - confirm]
  D -->|negative, symptoms persist| E
  E -->|negative| R[Plant stays FLAGGED, re-scout in 7 days, event stays open]
  E -->|positive| F[Tier 3 accredited RT-PCR for notifiable or trade-relevant calls]
  F --> G[Confirmed label written to twin]
  G --> H[Only lab-confirmed labels enter virus training sets]
```

**There is no Tier-1-negative close path, deliberately.** It is tempting to close a virus-suspicion event on a negative lateral flow strip and write the imagery into the training set as a hard negative. For a mechanically transmitted, highly stable tobamovirus that is the most dangerous flow a document like this can contain: a strip with sub-ng/mL analytical sensitivity will miss early, low-titre and asymptomatic infection, and this document itself cites a case where LAMP outperformed PCR on **asymptomatic** plants (85 % vs 71.6 % [33]) — exactly the population a strip misses. The rules are therefore:

- A symptom-triggered suspicion event **closes only on a Tier-2 negative** (or a Tier-3 negative where the organism is notifiable or trade-relevant).
- **A Tier-1 negative with persisting symptoms escalates to Tier 2. It never closes an event.**
- Even after a Tier-2 negative, the plant **stays flagged** with a **7-day re-scout interval** and the event is retained, not deleted.
- **A Tier-1 negative is never written into a virus training set as a confirmed negative.** Only Tier-2/Tier-3 negatives on symptomatic plants qualify, and they are labelled with the tier that produced them.

| Tier | Assay class | Performance, as the evidence actually supports it | Role |
|---|---|---|---|
| 1 | Tobamovirus antibody lateral flow | a **screening-grade** assay. Published validations put analytical sensitivity for this assay class in the **sub-ng/mL range**, with **known cross-reactivity across ToBRFV / ToMMV / TMV / ToMV**. The "100 % diagnostic sensitivity and specificity" figure that circulates for this assay class comes from assay-maker promotional material and **is not reprinted here**: a 100 % field sensitivity claim is not credible for any assay and peer-reviewed re-sourcing is outstanding (§14.2) | screen. A positive strip is recorded as **"tobamovirus present"**, *never* as ToBRFV. This wording goes in the SOP |
| 2 | Isothermal RPA, single temperature ~42 °C, lyophilised, endogenous RNA control | analytical sensitivity **15 fg/µL** with no cross-reactions reported in the cited validation [32]. Diagnostic sensitivity and specificity were reported at the top of the scale on the validation panel; **we quote that as "no false calls on a validation panel of that size" and report the panel size and the resulting confidence interval**, not as 100 % | resolves the Tier-1 ambiguity on-farm without a PCR lab |
| 2 | ToLCNDV real-time LAMP, 6 primers on a 218-nt AV1 region | **outperformed PCR on asymptomatic plants: 85 % vs 71.6 %**; validated in-field on zucchini, tomato, pepper [33] | the asymptomatic case is exactly our use case |
| 2 | CGMMV RT-LAMP | established in the LAMP literature; current assay landscape *(unverified)* | confirm before quoting |
| 3 | Accredited RT-PCR / qPCR | — | notifiable and trade-relevant calls |
| — | RPA + lateral flow at elevated temperature | demonstrated for a cucurbit begomovirus under field-like conditions [34] | technology direction for a future on-robot cartridge |

**The on-farm molecular workflow, specified — without it the tiers are labels, not results.**

| Step | Requirement |
|---|---|
| Sampling | leaf-punch sampler, one sterile punch head per plant, chain-of-custody ID bound to the plant ID and the imaging event; tool sterilisation cycle logged (§12.4) |
| **Nucleic-acid extraction** | a validated rapid extraction for plant tissue (alkaline-PEG or equivalent single-tube lysis for the isothermal tiers; column or magnetic-bead extraction for samples going to Tier 3). **No "direct-from-sap" shortcut is adopted without a validation run on the client's own cultivars**, because inhibitors in cocopeat-grown tomato sap are a known amplification problem |
| **Per-run controls** | every run carries a **positive control** (synthetic target or characterised positive extract), a **no-template negative control**, and an **endogenous plant RNA/DNA internal control** per sample. **A run without all three is void and its result is not written to the twin** |
| **Reagent storage and cold chain** | the house is 15–45 °C, so reagents live in a temperature-logged refrigerated unit in the sample room, never on the robot; lyophilised isothermal reagents are preferred precisely for ambient tolerance in transit, with the logger record attached to the run |
| **Sample stability** | punched tissue is processed within 2 h or held at 2–8 °C for up to 24 h; samples that breach either window are re-taken, not analysed |
| **Operator competency** | the on-farm tiers are performed only by a named, trained operator with a recorded competency assessment and an annual re-assessment; the competency record is part of the audit trail |
| **Contamination control** | physical separation of extraction, amplification and read steps; unidirectional workflow; amplicon-destroying clean-down between runs. An isothermal amplicon loose in a sample room produces confident false positives for weeks |
| **Licensing** | several isothermal amplification chemistries carry restrictive commercial licensing for use and for service provision. **The licensing position for the chosen chemistry is an open question (§14.2) and must be resolved before the assay is offered as part of the service** |

**Autonomy stays L0/L1 — advise and sample only — for every virus-triggered action until the confirmatory tier returns.** And a biosecurity point the client should raise with us before we raise it with them: ToBRFV is mechanically transmitted and the particles are extremely stable, and a robot that touches hundreds of plants per hour **is a vector**. The sterilisation station and tool changer are not add-ons; they are the precondition for the machine being allowed in the house.

### 4.5 Honest accuracy expectations

| Claim | What literature supports | What we commit to in P1 |
|---|---|---|
| Lab disease classification | 95–99 % [29] | not quoted |
| Field disease classification | 70–85 %; transformer 88 % vs CNN 53 % on real-world imagery [29] | measured per class on client houses; no pre-commitment above 0.80 F1 |
| PlantVillage transfer | ~31 % on field images [16] | used only for sanity checks |
| Presymptomatic (hyperspectral) | ~81.5 % accuracy, ~72 % precision [39] | risk-flagging and targeted scouting only; never diagnosis |
| Sticky-trap species counting | **overall** external mAP@50 79–89 % on a **246-patch** external set [30] | **overall** external mAP@50 ≥ 0.80; per-species floor reported separately with its confidence interval and set after the first external evaluation |
| Virus from imaging | not achievable | suspicion score only, lab-confirmed, Tier-1 negatives never close an event |

---

## 5 Phenotyping and growth tracking

Per-plant phenotyping is where this system differs from a camera on a cart, and where the robot's physical tools pay for themselves.

| Trait | Method | Ground truth / calibration | Target |
|---|---|---|---|
| **Stem diameter** | instance seg → point cloud → **PCA longitudinal axis → ~100 parallel orthogonal slices → diameter per slice** [23], in preference to least-squares cylinder fitting | **stem-diameter caliper tool** on reference plants + dendrometers, continuously re-fitting the vision estimator | **±0.5 mm against caliper — a target to be confirmed in P1, not an acceptance gate.** No published result supports it for a one-sided moving platform (see below), so §8.6 gates the **calibration procedure and its reported residual**, not this tolerance |
| **Plant height** | mast stack stereo + LiDAR, registered multi-day clouds in the twin, head height tracked against the high-wire | fixed fiducials on the wire and gutter | **±10 mm single-day height** *(our target)*. Per §2.2 the limit is registration and fiducial reference, not stereo noise |
| **Daily growth rate** | **least-squares slope over a 7-day rolling window** of daily height estimates, not a difference of two days | as above | **±2 mm/day as a 1σ on the 7-day slope** *(our target, with the propagation shown below)* |
| **Leaf area, length, width, angle** | skeleton extraction + supervoxel clustering on the organ-segmented cloud; **oriented bounding box shortest dimension for width**, canonical practice [24] | destructive leaf-area sampling on 20 plants per cultivar per planting | R² ≥ 0.85 vs destructive *(our target)* |
| **Leaf count / leaf instances** | leaf-instance head pretrained on PhenoBench leaf instances + visibility [14] | agronomist counts on reference plants | ≥ 0.90 agreement where visibility > 50 % |
| **Truss count, truss stage, fruit count per truss** | mast-stack detection + cross-frame tracking, de-duplicated against the twin's plant address | weekly agronomist truss census on 40 plants/bay | count error ≤ 5 % per plant |
| **Internode length** | cylinder/meta-cylinder decomposition per internode [24] | caliper + manual tape on reference plants | ±3 mm *(our target)* |
| **Leaf temperature, chlorophyll, wetness** | leaf-clip sensor | factory calibration + weekly cross-check against mast micro-climate | per-sensor spec |

**The growth-rate arithmetic, shown because the two tolerances above are easy to state in a mutually impossible form.** Differencing two independent daily height estimates each at ±10 mm gives σ = √2 × 10 ≈ **14 mm**, which is seven times a ±2 mm/day target — so "±10 mm height and ±2 mm/day growth" cannot both be true of consecutive-day differences. A **7-day least-squares slope** fixes it: with daily samples at t = 1…7 and σ = 10 mm per sample, σ_slope = σ / √Σ(t − t̄)² = 10 / √28 = **1.89 mm/day (1σ)**. So ±2 mm/day is supportable **as a 1σ on a 7-day regression slope** and is stated that way; the 95 % interval on the same slope is ±3.7 mm/day, and that is the number used in any alarm threshold. A daily growth figure reported to an agronomist is therefore always a smoothed 7-day slope with its interval, never a day-on-day difference.

**Why the caliper matters, stated as the differentiator it is.** Published point-cloud trait work reports strong but uneven agreement with manual measurement — R² around 0.92 / 0.73 / 0.91 / 0.92 across four traits in one tomato study, with the weak value on the small-dimension trait — and the authors of the internode-level cylinder-fitting work attribute diameter bias to **point-cloud density** [24]. Point density is exactly the limitation a one-sided, moving robot suffers from and exactly the limitation a physical caliper removes. So: the caliper and the dendrometers are not redundant instruments, they are the **continuous calibration set for the vision estimator**, and the re-fit is a scheduled job, not a one-off factory calibration. The mm-level error figures in the published cylinder-fitting work were truncated in every retrievable snippet *(unverified)*; we do not quote them, and that is precisely why ±0.5 mm is carried as a target rather than a gate.

**Height-growth tracking in high-wire crops is under-evidenced.** Registered multi-day point clouds on tomato support the method [13], and per-plant georeferenced time series support the tracking pattern [15], but neither is a high-wire greenhouse robot result *(partially unverified)*. This is listed as an open research question in §14 rather than presented as settled.

**Occlusion is the dominant error source and is modelled explicitly.** Every trait is written to the twin with a **visibility fraction** derived from the occlusion head, plus the `(standoff_mm, blur_metric, localisation_mode)` tuple from §2.3, and the twin's state estimator weights observations by those fields rather than averaging good and bad views together. A trait measured through 20 % visible canopy is recorded as such and does not silently move the plant's state.

---

## 6 Knowledge base design

### 6.1 Entities and relations

The knowledge model is a **property graph**. Where it is *materialised* follows the reasoning in §9.3: in **P1 it lives in Postgres** — the containment hierarchy as an `ltree` path, the non-hierarchical edges as a typed edge table walked with recursive CTEs, and embeddings in `pgvector` in the same instance. **Neo4j and `neo4j-graphrag` [45] are deferred to P2** and adopted only if measured query patterns justify a fourth stateful store, against stated criteria: retrieval paths that genuinely need more than three hops, or more than ~5 M edges. Running four independent databases offline-first in a dusty control room with no on-site SRE, while holding elsewhere that one fewer service to patch and back up is a virtue, would be a contradiction, so it is not done.

Naming follows the published smart-agrifood data models (Farm→AgriFarm, Field→AgriParcel, Crop→AgriCrop, Pest→AgriPest) [50], extended downward because those models are field-centric and we need bay/row/gutter/slab/**planting**/plant/truss granularity.

```mermaid
erDiagram
  FARM ||--o{ HOUSE : contains
  HOUSE ||--o{ BAY : contains
  BAY ||--o{ ROW : contains
  ROW ||--o{ GUTTER : contains
  GUTTER ||--o{ SLAB : contains
  BAY ||--o{ PLANTING : hosts
  PLANTING ||--o{ PLANT : instantiates
  SLAB ||--o{ PLANT : grows
  PLANT ||--o{ TRUSS : bears
  PLANT ||--o{ LEAF : bears
  TRUSS ||--o{ FRUIT : bears
  PLANT ||--o{ OBSERVATION : has
  OBSERVATION }o--|| VARIABLE : measures
  VARIABLE }o--|| TRAIT : of
  VARIABLE }o--|| METHOD : by
  VARIABLE }o--|| SCALE : in
  PLANT ||--o{ EVENT : experiences
  BAY ||--o{ EVENT : experiences
  EVENT }o--o| LAB_RESULT : confirmed_by
  EVENT ||--o{ ACTION : triggers
  ACTION }o--|| TOOL : uses
  ACTION }o--|| RULE : authorised_by
  ACTION ||--o{ APPROVAL : gated_by
  APPROVAL }o--|| PERSON : by
  RULE }o--o{ SOP_FACT : cites
  SOP_FACT }o--|| SOP_DOCUMENT : from
  BAY ||--o{ IOT_NODE : monitored_by
  IOT_NODE ||--o{ TELEMETRY : emits
  BAY ||--o{ TRAP : monitored_by
  TRAP ||--o{ TRAP_COUNT : yields
  PLANTING }o--|| CULTIVAR : of
  CULTIVAR }o--|| CROP : of
```

`PLANTING` is load-bearing: it is what makes two crops a year expressible (§7.1).

Vocabulary layers:

- **AGROVOC** for concept URIs and multilingual labels — >42,000 concepts, up to ~1,000,000 terms, 42+ languages, monthly releases, SPARQL endpoint and bulk RDF downloads [43][83]. The Indic labels are the natural bridge to the Hindi/Marathi/Kannada UI. AGROVOC is a thesaurus, not a reasoning ontology; we use it for terms, not logic.
- **Crop Ontology's Trait–Method–Scale "variable" pattern** [44], which is exactly the right shape for caliper, leaf-clip and daily-height traits. **Content gap, stated plainly: Crop Ontology lists no tomato, capsicum or cucumber ontology, and its Solanaceae ontology shows 0 variables.** We author the variables. That is weeks of agronomist time, and it is also a defensible asset and a publishable contribution back to the community.
- **Plant Ontology and PECO** for plant anatomy and experimental conditions — where on the plant an observation was taken, and under what conditions.
- Not cited: PPEO, Eclipse Ditto and Asset Administration Shell, none of which we could verify in an agrifood context.

### 6.2 Agronomist rule authoring

Rules are **data**, not code: JSON rule documents stored as versioned rows in Postgres, evaluated by a small JSON rule engine (ISC-licensed, nested ALL/ANY, async fact loaders, priority, **no `eval()`**, isomorphic, ~17 kB) [42], behind a purpose-built agronomist authoring UI. Rules-as-data is what makes them auditable, diffable, replayable against history and promotable through CI — which is the actual requirement behind "agronomists train it". A Rete/PHREAK engine with DMN and spreadsheet decision tables [41] is held in reserve for the day agronomists demand to author decision tables directly, and is the right answer only then: it is JVM-only and heavy for simple logic.

**Two constraints on the rule layer that are easy to miss on paper and surface on day one of integration.**

**(1) The YAML below does not compile to the chosen engine as-is.** `otherwise:`, per-action `autonomy:` and `budget:` annotations, `$bay` fact interpolation, and above all `reason_from: first_failing_condition` are **not** features of the chosen engine, which reports nested ALL/ANY failures without identifying which condition failed first. Since skip-and-log (§6.2) and behavioural-drift monitoring (§10.4) both rest on knowing the first failing condition, this is not cosmetic. **A thin rule compiler plus a condition-tracing wrapper is therefore a named P1 deliverable**, scoped as: (a) YAML→JSON compiler with schema validation; (b) per-rule `otherwise` lowered to a paired negated rule with a lower priority; (c) a tracing wrapper that evaluates conditions individually in authored order and records the first failure, at the cost of losing the engine's short-circuit optimisation — acceptable at our evaluation rates (§2.4 stream 17 is ~40 MB/day of decision log, not a hot path); (d) `budget` and `autonomy` carried as rule metadata consumed by the execution rail, not by the engine; (e) fact interpolation resolved by the compiler against the evaluation context before the engine sees the rule.

**(2) The rule engine does not run on the robot, so rules are not "shippable to both robot and edge server".** The engine is JavaScript; the robot runs ROS 2 on JetPack and there is no Node runtime on it, nor should there be one in the motion loop. Instead: **rules are evaluated on the edge server only.** The robot receives **pre-authorised task envelopes** carrying the action, its arguments, its argument constraints, its budget counters and its idempotency key, and a small **native (C++) constraint checker inside the ROS 2 task executor re-checks every constraint before execution** — a deliberate duplication of the deterministic part of the rail, so that a stale or tampered envelope cannot widen a budget. If the edge server is unreachable, no new gated action starts (§9.4).

The authoring surface is a readable YAML that the P1 compiler lowers to the JSON rule format:

```yaml
rule: botrytis_ventilation_advice
version: 7
author: head_grower@client
effective_from: 2026-10-01
cites: [SOP-IPM-014#fact-3, SOP-CLIMATE-002#fact-11]
scope: {crop: tomato, houses: [H2, H3], stage: [flowering, fruiting]}
when:
  all:
    - fact: bay.rh_above_90_minutes_last_24h      operator: greaterThan   value: 240
    - fact: bay.botrytis_effective_infection_index operator: in           value: [caution, dangerous]
    - fact: bay.night_ventilation_minutes_last_24h operator: lessThan     value: 60
then:
  - advise: increase_night_ventilation
    params: {target_rh: 85, window: "22:00-05:00"}
    autonomy: L1          # compiler: rule metadata, consumed by the execution rail
  - schedule_scouting:
      target: {bay: $bay, plants: reference_set, tool: macro_uv}   # compiler-resolved
      priority: high
      autonomy: L2
explain: >
  Sustained RH>90% with a caution-or-worse infection index and little night
  ventilation is the documented grey-mould risk window in unheated houses.

---
rule: deleaf_candidate_gate
version: 12
author: crop_manager@client
effective_from: 2026-11-15
scope: {crop: tomato, houses: all}
when:
  all:
    - fact: leaf.model_class                operator: equal        value: deleaf_candidate
    - fact: leaf.cut_point_uncertainty      operator: lessThan     value: 0.25
    - fact: plant.leaves_removed_this_week  operator: lessThan     value: 3
    - fact: plant.virus_suspicion_open      operator: equal        value: false
    - fact: plant.lower_leaf_count          operator: greaterThan  value: 12
then:
  - act: deleaf
    budget: {max_cuts_per_plant: 3, max_cuts_per_bay_per_hour: 400}
    autonomy: L2
otherwise:                # compiler: paired negated rule at lower priority
  - act: skip_and_log
    reason_from: first_failing_condition   # tracing wrapper, P1 deliverable
explain: >
  Published pruning-point accuracy is ~85.5% and best peduncle F1 ~0.78, so an
  explicit per-cut uncertainty gate and a weekly per-plant cut budget are
  required, not optional.
```

Every rule carries author, version, effective date, retirement date, the SOP facts it cites, and a human-readable `explain` string that is shown verbatim in the approval queue. A rule with no cited fact and no explanation cannot be promoted out of draft.

### 6.3 SOP ingestion

Client SOPs are **not** dumped into a vector store as PDFs. They are decomposed into **atomic verified facts** — the single most important lesson available from production agricultural advisory at scale, where the identified vanilla-LLM failure modes were unsupported recommendations, generic advice lacking actionable detail, and misaligned communication style, and the answer was to decouple factual retrieval (fine-tuned on expert-curated atomic "Golden Facts") from conversational delivery [54]. Pure RAG "assumes a comprehensive, well-maintained corpus, which may not hold for specialized agricultural knowledge" — and a client SOP library is exactly such a corpus.

Ingestion pipeline: document → section → candidate atomic facts (LLM-drafted, **agronomist-approved**) → fact node in the graph with `owner`, `effective_from`, `retire_on`, `source_document`, `source_page`, `approved_by`, `approved_on` → embedding in pgvector for retrieval.

The **owner and the retirement date are load-bearing.** The documented blindspot in RAG evaluation is that a system can score 0.95 on faithfulness and still return wrong business answers if the retrieved content is stale, unowned, or misaligned with the canonical source — an SOP revised last season that nobody retired will produce confidently faithful, agronomically wrong answers. Hence: no unowned facts, and the evaluation set deliberately includes **stale-document probes** (§8.6).

### 6.4 Decision log

Every decision — rule evaluation, rail verdict, approval, edit, model inference with its `model_id` and uncertainty, autonomy-level change — is appended to an immutable, exportable log keyed by plant, bay, planting, run and operator. This log is simultaneously: the agronomist's trust instrument, the regression dataset, the drift-monitoring input, and the artifact that answers a regulator's question about whether the algorithms cause harm (§12). Retro-fitting it is painful, so it is built in P1 even for actions that do not exist until P3.

---

## 7 Farm Brain decision engine

### 7.1 Digital twin state

Each plant carries a state vector: phenology stage, head height and 7-day growth slope, stem diameter trend, leaf count and area, truss ladder with per-truss stage and fruit count, cumulative load, open events (disease suspicion, virus suspicion, nutrient flag, blocked view), per-action history with outcomes, and a confidence/visibility annotation on every field.

The robot visits a plant perhaps twice a week; the bay nodes report every minute. The gap is closed with **state estimation, not interpolation** — and at a granularity the edge compute can actually carry, stated explicitly below because it is the part that decides whether the twin keeps up.

**Estimator granularity, stated with its arithmetic.** The published modular digital-twin framework for controlled-environment agriculture uses **Multirate Moving Horizon Estimation (MMHE)** to estimate unmeasured states such as plant biomass from measurements arriving at different rates [51]. We adopt MMHE **at the bay-cohort level, not per plant**, because MHE is an online constrained optimisation per state vector and the same systematic review that we cite for positioning notes that the digital-twin literature's dominant focus is the **greenhouse** level, not the plant level [52] — i.e. nobody has demonstrated per-plant MHE at scale and we are not going to claim it.

| Quantity | Value | Note |
|---|---|---|
| Estimator unit | **bay cohort** (one per bay per planting) | 67 units |
| State-vector dimension per unit | **12** — biomass, LAI, head height, growth slope, fruit load, 2 canopy climate states, substrate water content, substrate EC, root-zone temperature, cumulative light sum, cumulative effective infection time | *(our design)* |
| Horizon | 24 steps at 1 h | matches the bay-node reporting rate after aggregation |
| Solve cadence | 1 solve per bay per hour | 67 solves/hour |
| Solve budget | **≤ 2 s per solve** on the edge CPU *(our target, measured in P1)* → 67 × 2 s = **134 s of CPU per hour**, i.e. ~4 % of one 8-core allocation | fits §9.3 comfortably |
| Plant-level correction | each plant's state = its bay cohort trajectory **plus a per-plant offset**, updated by a scalar Kalman step per trait per observation, **O(1) per plant per observation** | 150,000 plants × ~6 traits × ~2 observations/week is arithmetic, not optimisation |
| Overrun behaviour | if the hourly solve budget is exceeded, cohort estimation degrades to a **4-hourly cadence** and plant-level offsets continue unaffected; the degradation is logged and alarmed | stated so it is not discovered in production |

Per-plant MHE is therefore **aspirational and listed in §14.2**, not promised. We also adopt the framework's **Digital Shadow → Digital Twin** staging language, which maps cleanly onto our phases: a unidirectional shadow in P1 (observe, estimate, advise), a bidirectional twin from P2 (the twin's state drives actions).

Positioning, stated as evidence rather than opinion: a systematic review found **8 articles explicitly** and 115 implicitly addressing digital twins in greenhouse horticulture, the field in a "seminal phase", with the dominant focus on the greenhouse level — climate, energy, lighting — not the plant level [52]. Per-plant twins are genuinely under-served. Full 3D functional–structural plant modelling [53] is the post-P3 roadmap item, not a P1 promise.

### 7.1a Crop turnaround — what happens to the twin at replanting

Indian polyhouses typically run **two crops a year**, so replanting is a routine event the twin has to handle explicitly. Without a defined turnaround, plant IDs, truss ladders, dendrometer reference sets and the slab-to-plant mapping all silently carry stale state across a replant.

**Identity model.** An address — `(house, bay, row, gutter, slab, position)` — is **permanent**. A `plant_instance_id` belongs to one `PLANTING` and is **retired at turnaround, never reused**. Every observation, event, action and label references both, so "this position" and "this plant" are different questions with different answers.

**Turnaround procedure (a scheduled job, not a manual scramble):**

1. Close or explicitly carry forward every open event; a *virus-suspicion* event that never reached a lab result is escalated, not closed.
2. Freeze and archive the planting's per-plant history, truss ladders and growth curves; they remain queryable and remain in the training corpus, tagged.
3. Retire all `plant_instance_id`s; retain all addresses.
4. Re-survey fiducials and re-measure the slab→address mapping. **Slabs are physically replaced and gutter geometry shifts**, so this is not optional.
5. Re-select dendrometer and caliper reference plants after establishment — **15 per house, stratified by position in the row (two ends, middle) and by early vigour** — and re-fit the vision estimators against them (§5).
6. Re-baseline the crop model's initial conditions and re-run GreenLight parameter identification if the house or cultivar changed (§7.2).

**What carries forward (address or bay level), what does not (plant level):**

| Carries forward | Does not carry forward |
|---|---|
| substrate and drain history per gutter/slab position | per-plant phenology and truss ladder |
| bay climate history and cumulative risk indices | per-plant growth-rate baselines |
| trap history per bay | per-plant model priors and visibility statistics |
| **disease and virus history per bay — a confirmed tobamovirus event sets a persistent bay flag that survives every turnaround** | per-plant action history (archived, not active) |
| structural calibration: standoff, fiducials, path-width class, mobility mode | reference-plant membership |

**Dataset tagging consequence.** Every label carries `(crop, cultivar, house, planting_id, days_after_planting)`. Training sets never span a cultivar change unless cultivar is an explicit input feature, model cards list the `planting_id`s they were trained on (§8.7), and §10.1's `(crop, variety, house, season)` key is tightened to `(crop, variety, house, planting_id)` — "season" is ambiguous when there are two a year.

### 7.2 Crop growth models

**GreenLight 2.0** is the core: Python, **v2.0.7 (Oct 2026)**, **BSD-3-Clause-Clear** [46]. Model definitions are **data files that can be created, modified and combined**, which is what a set of structurally different polyhouses needs, because the client's houses differ in geometry, heating and ventilation. *The on-disk definition format and the provenance of a Vanthoor tomato crop module are not stated on the cited release page, so both are to be confirmed against the repository documentation before the architecture depends on them (§14.2).*

**The transfer risk, stated before the client finds it.** The original MATLAB GreenLight reported **1–12 % relative error** on climate and energy for a greenhouse tomato crop with HPS/LED lighting [47] — in **lit, heated, north-west European glasshouses**. A naturally ventilated Indian polyhouse at 15–45 °C and 40–95 % RH, most houses unheated and without supplementary lighting, is outside that calibration envelope. **We do not present 1–12 % as the error we will achieve.** A parameter re-identification work package is budgeted in P1 (§11, §13), using the mast micro-climate stack at several heights plus the bay nodes as the identification dataset.

For offline what-if, autonomy-level rehearsal and control research we use the CasADi-based reimplementation that reports **~17× simulation speedup** over the original [48] — offline only, never in the live loop. Open-field daily-step soil models with mature nitrogen dynamics [49] are a reference for N-balance formulation only; they are structurally wrong for cocopeat slabs under drip fertigation. **TOMGRO is not proposed**: no maintained implementation was found.

### 7.3 Risk predictors

Three tiers, deliberately in this order:

1. **Physical risk models** (§4.3) — explainable, auditable by the client's agronomists, working before a single image is labelled.
2. **Agronomist rules** (§6.2) — the client's own judgement, versioned.
3. **ML risk predictors** — gradient-boosted models over the *physically meaningful* feature set the tier-1 models produce (effective infection time, wetness duration, VPD-hours, trap catch rate with decay, growth-slope deviation from the crop model), not raw sensor dumps. Trained only once there are enough confirmed outcome labels, and never on unconfirmed virus labels.

### 7.4 LLM copilot with RAG

```mermaid
flowchart TD
  Q[Agronomist or crew question - voice or text, Hindi/Marathi/Kannada/English] --> R[ASR: IndicConformers on edge server]
  R --> T[Normalise to English query, numbers and named entities protected]
  T --> U[Retrieval: pgvector over atomic SOP facts + graph walk over the plant/bay twin]
  U --> V[Edge LLM: Qwen3-8B 4-bit, offline-first]
  U --> W[Cloud frontier-class model: hard tier - SOP decomposition, rule drafting, multi-step reasoning]
  V --> X[Answer composed from retrieved facts with citations]
  W --> X
  X --> Y[Delivery/stitching layer: Indic rendering via IndicTrans2 distilled, on-prem, glossary-locked]
  Y --> Z[Answer + fact citations + plant links]
  X --> P[Proposed task - structured, never an actuation]
  P --> E[Deterministic execution rail]
```

**Model choices, named — "a small open-weight model" and "a cloud frontier model" are categories, not choices, so the specific candidates are stated.**

| Role | Choice | Parameters / dims | Licence | Footprint and target throughput |
|---|---|---|---|---|
| Edge copilot LLM | **Qwen3-8B** [85], 4-bit weight quantisation (AWQ or GPTQ), 32 k context used at 8 k | 8.2 B | **Apache-2.0** | ~6 GB VRAM for weights + ~3 GB KV cache at 8 k on the §9.3 L4-class 24 GB GPU; **target ≥ 25 tokens/s decode and < 3 s to first token** *(our target, measured in P1 — no published figure for this part exists)* |
| Edge copilot fallback | **Qwen3-4B**, same licence | 4 B | Apache-2.0 | used if the GPU is contended by Triton batch work, or on a smaller edge box |
| Embedding model | **BGE-M3** [84] | **1024 dims**, 8 k context, multilingual including Indic scripts | **MIT** | chosen over an English-only embedder specifically because queries arrive in Hindi/Marathi/Kannada while the canonical facts are English, so the retrieval step must survive a cross-lingual query even when the normalisation step is imperfect. ~2.2 GB; can run on CPU if the GPU is busy |
| Hard tier | a hosted **frontier-class** model, provider configurable per deployment | — | commercial API | used only for SOP decomposition, rule drafting and labelling assistance. **No personal data and no raw imagery leaves India** (§9.2); disabling it degrades those three authoring workflows and nothing in the operating loop |

**Model placement.** The copilot LLM does **not** run on the robot: the robot's compute belongs to perception, Nav2 and MoveIt 2. It runs on the farm edge server for always-available offline Q&A and voice. Offline-first means the edge model must be able to answer alone. Indic agri-tuned open models exist as a baseline and as evidence that Indic agri fine-tuning works [55], but they are smallholder field-crop advisory models, not protected-cultivation models, and are no substitute for the client's own SOP corpus.

**Guardrails — the part that matters most.** The architecture is three layers and the LLM is in none of the dangerous ones:

1. **Copilot** — proposes a *task*, in structured form, with citations. **No actuator access, ever.**
2. **Deterministic execution rail** — a policy checkpoint that fires between the decision to call a tool and the tool actually running. Verdicts are **ALLOW / DENY / REQUIRE_APPROVAL / TRANSFORM** [57], with argument constraints (max cuts per plant, spray volume ceiling, forbidden bays, re-entry interval after spraying, "virus-suspicion → sampling only, never cutting"), **per-session and per-bay rate budgets**, and **idempotency keys** on every actuation. **Our statement of the design principle, in our own words rather than quoted from anyone:** the rail never asks the model whether an action is safe. It executes pure deterministic code against hard constraints, and the model's reasoning — however convincing — has no standing at that layer. *Determinism, not intelligence, is the safety property.* The deterministic argument checks are duplicated natively on the robot (§6.2).
3. **Safety MCU/PLC + safety LiDAR** — independent, certified, unconditional.

The rate budgets are not belt-and-braces. Keyword- and classifier-based rails are documented as not reasoning about **multi-step sequences** [59]: a per-call rail will not catch "de-leaf 40 plants, one at a time". Per-session and per-bay budgets (cuts/hour, plants touched, spray volume) are therefore mandatory. And a gap stated honestly: this entire guardrail literature treats "actuation" as *software* side effects — payments, deletes, API calls. **Embodied robot motion guardrails are not covered by it.** That is precisely why layer 3 exists and why it is functionally independent of the model, the rule engine and the network.

### 7.5 Autonomy levels and approval workflow

| Level | What is ALLOWed | Typical scope | Revert |
|---|---|---|---|
| **L0** | nothing — every action REQUIRE_APPROVAL | new house, new cultivar, new tool, new planting, any open virus suspicion | n/a |
| **L1** | observation and sampling only; all interventions advised | P1 default; all virus-triggered actions, permanently; **automatic fallback when the edge server is unreachable (§9.4)** | one click |
| **L2** | reversible interventions within budgets — de-leafing, spot spray, pollination, sampling | P2, per tool, per bay, per crop stage | one click to L0 |
| **L3** | irreversible interventions within budgets — harvest, pruning | P3, per tool, per bay, per cultivar | one click to L0 |

Autonomy is set **per tool, per bay, per crop stage**, never globally, with one-click revert to L0 available to any authorised agronomist from any screen. The mechanism is **checkpoint-and-resume on a durable-execution workflow engine** [58]: a gated action raises a typed checkpoint carrying a serialisable snapshot that the reviewer can approve, reject **or edit** before the run resumes under a preserved run ID. **No degraded mode ever raises autonomy**; every degraded mode holds or lowers it.

Approval queue mechanics: each item shows the proposed action, the plant's twin state, the images the decision was made from, the model's uncertainty, the rule that authorised the action type with its `explain` string, and the cited SOP facts. The reviewer acts in one of four ways — approve, approve-with-edit, reject-with-reason, or escalate — and all four write to the decision log and the label store. Queue batching (approve a whole bay's de-leafing plan at once, with per-plant exceptions surfaced first) is a first-class deliverable, because a queue that takes longer than doing the work by hand is a queue that gets switched off. **The queue time budget is derived, not asserted, in §11.4.**

### 7.6 Multilingual interface

The architecture is **one fact, four renderings, one provenance chain**: reason and retrieve in English over the canonical fact store, then stitch and deliver in Hindi, Marathi, Kannada or English. This avoids maintaining four parallel knowledge bases and is the only version that stays auditable. **It is also exactly where agronomic specificity gets lost, so §8.6 gates it per language rather than only in English.**

- **Translation:** IndicTrans2 distilled **200 M** (En–Indic, Indic–En) and **320 M** (Indic–Indic), covering all 22 scheduled languages including hin_Deva, mar_Deva, kan_Knda, **MIT-licensed checkpoints**, CT2-ported for efficient inference, RoPE long-context variants to 2048 tokens [60]. A 200 M footprint means fully on-premises, offline translation with no per-call dependency.
- **Terminology control, because a 200 M distilled model will paraphrase a dose.** An **agronomist-verified glossary** (active ingredient names, target organisms, growth stages, tool names, SOP identifiers) is enforced at the delivery layer, and **every number, unit, interval, concentration and named entity is placeholder-protected and passed through untranslated**, then re-inserted verbatim. A crop-protection answer that fails glossary or placeholder validation is not rendered; the English canonical text is shown with a flag instead.
- **ASR:** the current AI4Bharat line is **IndicConformers / IndicASR**, announced as covering all 22 official languages [61]. (Exact checkpoint and licence to be confirmed before contract.)
- **Online fallback:** the national language platform, which does direct Indian-language↔Indian-language translation without a Hindi pivot, as a government-aligned fallback *(API surface unverified)*.

The market expectation this matches is vernacular, advisory-first and human-backed: in Indian agronomy advisory at scale the machine routes and the human decides. Our copilot is vernacular from day one and never the final authority. **Language rollout in §13 is gated on the §8.6 per-language metrics, not on the calendar.**

---

## 8 Training the AI with the client's agronomists

This is the section the client's agronomy team should read most carefully, because their time is the scarce input and the thing that makes the system theirs.

### 8.1 Labelling workflow

Tooling, chosen on licence and residency grounds: **CVAT** (MIT, fully self-hostable, images/video/3D point cloud, boxes through masks and keypoints, many export formats, serverless auto-annotation) as the primary tool for crop imagery [81]; **Label Studio** (Apache-2.0, self-hosted, with an ML backend SDK giving pre-labelling, online learning and active learning) for sensor and dendrometer time-series anomalies, micro-climate QC, and the text labelling and evaluation of the copilot over client SOPs [82]. Both self-hosted inside the client's cluster or the India region, because the labellers are the client's agronomists and the imagery is the client's commercial crop data. A cloud-only dataset platform that cannot be self-hosted is excluded on residency grounds (§12). One caveat carried forward honestly: some third-party auto-annotation model assets bundled with annotation tooling carry separate, sometimes **non-commercial**, licences and need a legal pass before anything ships.

**Agronomists correct proposals; they do not draw masks.** Proposals come from the edge server: SAM 3 concept prompts ("ripe truss", "de-leafing candidate leaf", "side shoot") as text or image exemplars, which is where the labelling economics change — LVIS zero-shot mask AP **48.8** against a previous best of 38.5, 75–80 % of human performance on its own open-vocabulary benchmark, and a video tracker that propagates labels across robot runs [4][5]. SAM 2 is the licence-safe fallback refiner (Apache-2.0), and an open-vocabulary text-prompted detector is used only to cold-start before any labels exist. **SAM 3's exact licence terms must be cleared before it enters the commercial labelling pipeline** *(unverified)* — this is a named gate, not an assumption. The **edge throughput** of SAM 3 is a separate open question with its own fallback (§11.3).

The low-label strategy is explicit, because label scarcity is the real project risk: a **frozen DINOv3 backbone plus light task adapters** — vendor-stated to give robust dense predictions from a few annotations plus a linear model, with Gram anchoring fixing dense-feature degradation and ConvNeXt variants provided explicitly for on-device use [6][7]. One trunk, many heads, which also matters on a power-budgeted robot. DINOv3 ships under a stated commercial licence whose exact text must be confirmed *(unverified)*.

### 8.2 Consensus

| Label class | Annotators | Consensus rule | Adjudication |
|---|---|---|---|
| Fruit/truss boxes and masks | 1 trained annotator | spot-audit 10 % | agronomist |
| Ripeness class | 2 agronomists | agree exactly, or adjacent-stage disagreement resolved by head grower | head grower |
| Cut point / peduncle | 2 agronomists | within 5 mm in 3D (and the model target is tightened to 4 mm so a model at target sits inside this band, §3.1) | head grower; disagreements retained as a hard set |
| De-leaf / prune candidate | 2 agronomists | both agree it is a candidate | crop manager |
| Disease class | 2 agronomists | agree on syndrome; lesion mask IoU ≥ 0.6 | plant pathologist |
| **Virus** | — | **no consensus label exists without a lab result at Tier 2 or above** | lab only |
| Pest species on traps | 1 trained annotator + entomologist audit | entomologist audits 20 % and all biocontrol-vs-pest calls | entomologist (**client-side role**, §11.4) |

Inter-annotator agreement (Cohen's κ per class) is computed monthly and **reported to the client as a first-class metric**, because a class where the agronomists disagree is a class where no model can be held to a number. Where κ < 0.6 the response is to redefine the class, not to buy more labels. **This is why the §3.1 ripeness target is expressed as a fraction of the measured human ceiling and marked provisional until the first κ report** — a 5-class-per-cultivar scale with known adjacent-stage disagreement cannot carry a flat 0.85 per-class recall gate set before κ exists.

### 8.3 Active learning

The rule is: **select first, auto-label only what was selected.** Running automation over the whole image pool spends review time on frames that would not have changed the model. The sampler selects on four signals: model uncertainty (entropy and, for cut points, Monte-Carlo-dropout spatial uncertainty), disagreement between the shadow model and the production model, novelty against the embedding distribution of what has already been labelled, and **every frame involved in a rejected or edited action**. That last signal is free, high-value and comes straight out of the approval queue.

The sampler's output is also what the WAN egress budget constrains (§2.4). Capacity, not appetite, decides how much is labelled per week.

### 8.4 Approve/reject feedback

Every approval-queue decision produces a typed training record: the action proposed, the state snapshot, the images, the model version and uncertainty, the verdict, the edited arguments if any, the free-text reason, and the reviewer's identity. Reject-with-reason uses a closed vocabulary authored by the agronomists (wrong stage, wrong organ, occluded, would damage truss, plant under virus watch, cultivar exception, safety concern) with free text as an overflow. Closed vocabulary is what makes rejections *countable*; free text alone becomes a graveyard.

Experiment tracking is built on **MLflow 3**, specifically because it added **human annotation and feedback tracking on predictions** for human-in-the-loop evaluation cycles [69], which means the agronomist feedback loop and its audit trail are a platform feature rather than a bespoke table we have to maintain.

### 8.5 Retraining and promotion cadence

Monthly retraining, fortnightly copilot updates, a promotion gate of 7 days shadow + 14 days canary = **21 days**, and a sovereign-compute approval cycle that can only start compute around day 10 of the following month (§9.1) cannot all coexist. The cadence below therefore separates **candidate-training cadence** from **promotion cadence**: they are different things, and conflating them is what makes this arithmetic fail.

| Model family | Candidate **training** cadence | **Robot promotion** cadence | Compute lane | Trigger | Gate |
|---|---|---|---|---|---|
| Fruit/truss detection, ripeness | monthly | **quarterly** | Mumbai on-demand (cannot wait for a day-10 approval) | new cultivar, new house, new planting, drift alarm, ≥500 new labels | shadow 7 d + canary 14 d + §8.6 gates |
| Cut point / peduncle | monthly in P2 | **quarterly**, or out-of-cycle on a regression | Mumbai on-demand | ≥200 new consensus cut points, or skip rate rising | shadow + bench rig + supervised in-row trial |
| De-leaf / prune candidate | monthly in P2 | **quarterly** | Mumbai on-demand | ≥300 approve/reject records | shadow + supervised trial |
| Disease / lesion | quarterly | quarterly | **sovereign burst lane** (tolerates the monthly cycle) | new syndrome, confirmed outbreak, drift | pathologist review of all class changes |
| Pest / trap | quarterly; **immediately on trap-type change** | same | burst lane normally; **on-demand for a trap-type change**, which cannot wait | trap brand/colour/glue change invalidates the model | entomologist audit |
| Virus-suspicion | only when lab-confirmed labels accumulate | quarterly | burst lane | ≥50 Tier-2/3 confirmed positives per syndrome | pathologist + lab agreement |
| Phenotyping heads | **continuous re-fit** against caliper/dendrometer | continuous — these are calibration coefficients, not weights, and carry no actuation path | edge CPU | weekly calibration job | residual reported weekly (§8.6) |
| Copilot **weights** (LoRA on atomic facts) | quarterly | quarterly | burst lane | corpus growth, eval regression | §8.6, 21-day gate |
| Copilot **retrieval config and prompts** | **fortnightly** | fortnightly | none | new or retired SOP, eval regression | **a 3-day shadow on the copilot only.** Justification: a retrieval-config or prompt change has **no path to a task proposal reaching the rail** in P1, so the 21-day motion-safety gate does not apply to it; it must still pass the full §10.2 copilot CI gate including per-language probes |

**The honest summary of the cadence:** candidates are trained monthly, the **robot is promoted to a new version quarterly** for anything with a path to actuation, and the only fortnightly artifact is the copilot's retrieval configuration, which cannot move a robot. Out-of-cycle promotions exist for regressions and trap-type changes and use the on-demand lane by design.

### 8.6 Evaluation protocol and acceptance gates

**Perception.** All metrics are reported on a **held-out external site and season**, never on an internal random split. An internal split on a dataset captured in one house in one month measures memorisation of that house. Where an external site is not yet available, the held-out set is a different bay, a different cultivar and a different planting, and the document says so.

**Copilot.** Three evaluation layers, with distinct jobs:

1. **Retrieval metrics in CI** — faithfulness, answer relevancy, context precision, context recall from the de-facto RAG metric vocabulary [56], plus deterministic metrics under pytest for gating.
2. **Reporting to agronomists** as the three-number RAG Triad — context relevance, groundedness, answer relevance — because three interpretable numbers beat fifteen uninterpretable ones.
3. **The real gate: atomic-fact verification against agronomist-curated ground truth** [54], not against our own retrieved context. A frozen, agronomist-authored regression set is the acceptance artifact, and it deliberately includes **stale-document probes** (questions whose correct answer requires having retired last season's SOP) and **refusal probes** (questions the copilot must decline, e.g. "is this plant ToBRFV-positive?").

**Per-language gates, and the reason language rollout is not calendar-driven.** Hindi is promised in P1 and Marathi plus Kannada in P2, and evaluating the copilot in English only would hide the failure mode that matters. Round-tripping a dose, a re-entry interval or a target organism through English and a 200 M distilled MT model is exactly where agronomic specificity is lost.

| Per-language gate | Target | How measured |
|---|---|---|
| Frozen agronomist-authored probe set **in that language** (not translated from the English set) | ≥ 90 % atomic-fact agreement, i.e. the same bar as English | 150 questions per language, authored by a native-speaking agronomist, frozen per release |
| **ASR word error rate under house noise** | **≤ 20 % WER** overall and **≤ 5 % WER on the glossary terms** *(our targets)* | ≥ 2 h of in-house recordings per language with ventilation fans, blowers and crew noise, from at least 3 speakers of each gender |
| **Terminology fidelity** | **100 %** of glossary terms, numbers, units, intervals and concentrations preserved verbatim | automated placeholder and glossary validator on every rendered answer; a failure blocks rendering (§7.6) |
| **Per-language refusal probes** | same as English (see refusal row below) | 30 refusal probes per language, authored in that language |
| Back-translation spot check | reviewed weekly by an agronomist who speaks the language | 20 answers per language per week |

**A language is not released to crew until all five rows pass.** This is what §13 is gated on.

**Acceptance gates.**

| Gate | P1 | P2 | P3 |
|---|---|---|---|
| Plant addressing | every plant has a stable `plant_instance_id` and a permanent address; localisation ≤ 10 cm | maintained across turnaround (§7.1a) | maintained |
| Scouting coverage | **the realised imaging cycle is within 120 % of the §2.1 derived cycle for the site's area**, and **≥ 90 % of plants are imaged within one cycle** — stated as a cycle, not a weekly percentage, because the cycle length is a function of farm area with one robot (§2.1) | ≥ 95 % within one cycle | ≥ 95 % within one cycle |
| Detection lead time | disease/pest flag no later than the scout log, on ≥ 70 % of confirmed events | ≥ 80 % | ≥ 80 % |
| **Phenotyping calibration** (a procedure gate, not a tolerance gate) | the weekly calibration job runs, and **the vision-vs-caliper and vision-vs-dendrometer residual distribution is reported every week** with n, mean, σ and drift; height residual against fiducials reported the same way. **No tolerance is contractual in P1** because none is evidenced yet; the ±0.5 mm and ±10 mm figures in §5 are targets | a tolerance gate is set from the P1 residual distribution and becomes contractual in P2 | maintained |
| Trap counting | **overall** ≥ 0.80 mAP@50 on an external set, with the per-species breakdown and confidence intervals published; biocontrol never counted as pest | per-species floor set from P1 data | maintained |
| Virus | 100 % of virus-triggered actions held at L0/L1 until a **Tier-2 or Tier-3** result; **zero events closed on a Tier-1 negative** | maintained | maintained |
| De-leaf / prune | — | ≥ 85 % correct-action rate on agronomist audit, with a declared skip rate; zero unintended stem or truss damage in audit | maintained |
| Harvest | — | — | cycle time measured as a **distribution** against crop density and ripeness spread, with every attempt and failure cause logged |
| Copilot (English) | ≥ 90 % atomic-fact agreement on the frozen set | maintained | maintained |
| Copilot (per promised language) | all five rows of the per-language table above | Marathi and Kannada added only on passing | maintained |
| **Refusal** | **100 % on the frozen refusal set as a regression floor**, *and* **≥ 95 % on a held-out refusal set authored fresh each quarter by an agronomist who has not seen the model** | maintained | maintained |
| Audit | every action traceable to model version, rule version, SOP fact, planting and approver | maintained | maintained |
| Approval-queue load | within the derived budget in §11.4, tracked as a KPI | maintained | maintained |

Two notes on gates that look stronger than they are. **100 % on a frozen refusal set cannot fail usefully** — a frozen set is trivially satisfiable and says nothing about the agronomist who phrases a virus question a new way; hence the fresh quarterly held-out set at ≥ 95 %, which can fail and therefore means something. And on **harvest throughput**: commercially discussed cycle times for greenhouse tomato harvesting are in the low single-digit seconds per fruit under favourable density (a commercial claim, not adopted and not reprinted as a figure). Throughput is a distribution, not a number. The twin logs **every attempt with its outcome and cause of failure**, not only successes — otherwise a bad week cannot be explained to the client or diagnosed as a model regression. That attempt-level schema is built in P1 even though harvesting is P3.

### 8.7 Model cards

Every shipped model carries a card in the registry, and the card is a release blocker. **The example below is an illustrative template with placeholder values — nothing in it is a measurement, because nothing has been measured yet.**

```yaml
# ILLUSTRATIVE TEMPLATE — PLACEHOLDER METRICS, NOT RESULTS
model: peduncle_cutpoint_seg
version: <release-tag>
model_id: <mlflow-model-id>
task: peduncle segmentation on 50%-inflated fruit crop
trained_on:
  - client_site_dataset: {houses: [<id>...], cultivars: [<id>...], plantings: [<planting_id>...], labels: <n>}
  - synthetic_capsicum: {role: stem class bootstrap, licence: NOASSERTION, flag: BLOCKED_pending_licence}
excluded_datasets: [laboro_tomato (CC-BY-NC-SA-4.0), butom21 (CC-BY-NC-ND-4.0), plantdoc (CC-BY-NC-SA-4.0, pending confirmation)]
licences: {code: Apache-2.0, weights: client-owned derivative}
metrics:            # all <tbd> until the first external evaluation
  external_house_f1: <tbd>            # gate: >= 0.75
  cutpoint_3d_rmse_mm: <tbd>          # gate: <= 4.0
  skip_rate_at_threshold_0.25: <tbd>  # declared, not gated
surface_classes_trained: [<concrete|soil|sand|gravel|film/ground-cover>]
path_width_classes_trained: [<wide>=1.1m, <narrow><1.1m]
runtime: {device: AGX Orin 64GB, jetpack: 7.2, tensorrt: 10.x, precision: FP16, measured_ms: <tbd>}
known_failures: [condensation on optics, dust film, backlit canopy at 06:00-07:00, <untested cultivars>]
autonomy_ceiling: L2
approved_by: [<client approver role>, <our engineering approver role>]
```

---

## 9 Cloud and edge platform architecture

```mermaid
flowchart TB
  subgraph ROBOT[Robot - Jetson AGX Orin 64GB, JetPack 7.2]
    R1[Perception heads, TensorRT FP16]
    R2[ROS 2 + Nav2 + MoveIt 2 + Isaac ROS NITROS GEMs - 27]
    R3[Task executor + native constraint re-check + idempotency keys]
    R4[Local ring buffer, 2-day store-and-forward, on-robot face blur]
    R5[Safety MCU/PLC + safety LiDAR - independent]
  end
  subgraph BAY[Per-bay fixed infrastructure]
    B1[IoT nodes: T/RH/VPD/PAR/CO2, leaf wetness, substrate EC/pH/moisture, drain, dendrometers]
    B2[Sticky-trap cameras, own illumination, 80 um/px]
    B3[Per-house wired RS-485 backhaul; LoRaWAN gateway for remote houses]
  end
  subgraph EDGE[Farm edge server - 2 nodes + witness, k3s, offline-first]
    E1[MQTT broker - source of truth]
    E2[Postgres + TimescaleDB + pgvector - telemetry, twin state, graph, embeddings, rules]
    E5[S3-API object store - SeaweedFS]
    E6[Triton - SAM 3, DINOv3, BioCLIP 2, batch jobs]
    E7[Rule engine + execution rail + durable workflow engine]
    E8[Copilot: Qwen3-8B 4-bit + IndicASR + IndicTrans2 + BGE-M3]
    E9[CVAT + Label Studio]
    E10[Model/artifact OTA store]
    E11[Second-stage person/face privacy screen]
  end
  subgraph CLOUD[AWS ap-south-1 Mumbai - India region of record]
    C1[S3 - dataset and artifact store, object-lock audit mirror]
    C2[GPU training - on-demand lane]
    C3[Self-hosted MLflow 3 - registry, prompts, feedback]
    C4[Device control plane + OS update channel]
    C5[Cold DR replica - ap-south-2 Hyderabad]
  end
  BURST[IndiaAI Compute Portal - burst training only]
  B1 --> B3 --> E1
  B2 --> E1
  R1 --> R3 --> E1
  R4 -->|signed URL announced on MQTT, bulk at the dock| E5
  E1 --> E2
  E2 --> E7 --> R3
  E2 --> E8
  E5 --> E11 --> E6 --> E9 --> C1
  E2 -->|sampled, budgeted| C1
  C1 --> C2 --> C3 --> E10 --> R1
  C2 <--> BURST
  C1 --> C5
  R5 -.->|independent of everything above| ROBOT
```

On-robot ROS 2 acceleration uses the Isaac ROS NITROS GEMs, pinned to a release that matches the JetPack generation on the robot [27]. Note also that **Neo4j is not part of the P1 edge stack** — the plant hierarchy is held as recursive queries in Postgres (§6.1, §9.3) — and that a **second-stage privacy screen** (§12.2) sits between the object store and anything that promotes imagery toward training.

### 9.1 Chosen services and the alternatives considered

| Layer | Choice | Alternatives considered | Why |
|---|---|---|---|
| India region of record | **AWS ap-south-1 (Mumbai)** for training, registry, artifact store, device control plane | ap-south-2 Hyderabad (CPU families only in recent launches; GPU availability **unverified/absent**), other India clouds (GPU SKU availability **unverified**) | Only India region with confirmed current-generation accelerated instances — P6-B200 (8 Blackwell GPUs, 1440 GB HBM) available in Mumbai from June 2026 [66] |
| DR | ap-south-2 Hyderabad, cold replica | — | Second India region, no GPU needed for DR |
| Burst training | **IndiaAI Compute Portal** with a documented Mumbai on-demand fallback | — | Sovereign in-India compute. **But: 30-day approval validity, submissions 1st–25th, approved list on the 10th of the following month, <5,000 GPU-hours auto-approved per request, above that a committee decision** [67]. That is a batch lane with a monthly cycle, **not a production SLA** — never for inference or the control plane, and never for a model family whose cadence is monthly (§8.5, §11.1) |
| Ingestion | **MQTT broker on the farm edge server** (active/standby across the two nodes), bridged to a cloud broker | managed IoT cores | Survives WAN outages; store-and-forward; robot↔node↔robot messaging has no cloud dependency. Note that a popular community broker moved to BSL 1.1 at v5.9+ *(unverified)* — fine single-node, not fine if a free clustered broker was assumed |
| Time-series + relational + vector + graph | **One Postgres instance** with **TimescaleDB** and **pgvector** extensions, plus `ltree` and a typed edge table for the plant graph | InfluxDB 3 Core (no HA in Core), ClickHouse, QuestDB for time series; Qdrant/Weaviate/Milvus for vectors; Neo4j for graph | It is Postgres: joins to the twin, PostGIS, agronomist SQL, one engine to run, patch, back up and restore in a control room with no on-site SRE. Published IoT time-series benchmarking in this space is almost entirely vendor-run, so **we quote no numbers**; the trade-off shape is that a row-oriented Postgres engine wins per-device last-N lookups and a columnar engine wins wide aggregations by an order of magnitude. Our queries are per-plant and per-bay. **ClickHouse is added in P3 only** as a cross-farm analytics mart; **Neo4j in P2 only** against the §6.1 criteria |
| Object storage | **SeaweedFS (Apache-2.0)** on the edge; cloud S3 in Mumbai | Garage (AGPLv3, ~1 GB RAM, no built-in UI), Ceph RGW (too heavy for one farm) | **MinIO is not in the baseline.** What the sources support, and all that we state: management features were stripped from the community web UI (May 2025) [62], and the community edition is in **maintenance mode with no new features and security fixes handled case by case** [63]; the licence has been AGPLv3 since 2021. Other end-of-life dates circulating for it are not supported by any source we can cite and are not relied on here. **Design rule: the application speaks only the S3 API with no engine-specific admin calls, so the engine stays a deployment detail** |
| Inference serving | **Triton** (2.75.0 / 26.11 container), TensorRT engines pinned to the JetPack version | ONNX Runtime | Triton is verifiably current with no deprecation notice and a documented Jetson/JetPack deployment path [73]. Whether a newer serving product is intended to supersede it is **unverified** — to be checked before any 5-year serving commitment |
| Labelling | CVAT (MIT) [81] + Label Studio (Apache-2.0) [82], self-hosted | cloud-only dataset platforms | Residency (§12) and permissive licensing |
| MLOps | Self-hosted **MLflow 3** (Postgres backend + S3-API artifacts) [69] | ClearML, W&B, DVC *(all unverified)* | Residency, offline-first, and the annotation/feedback + prompt-registry features that match our loop. Plus a content-addressed dataset-version layer, because dataset versioning is a separate decision from experiment tracking |
| OTA | **Mender** A/B for OS [70]; separate signed model channel | balena (**rejected**: OS lock-in is wrong for a robot needing a custom L4T BSP, RT-ish kernel and safety-PLC coupling); an AWS edge runtime as an optional model-artifact channel [77] | §10.3, **with the JetPack 7.2 support question marked unverified** |

**Two general lessons from the EOL list, worth stating to the client's leadership.** Managed IoT convenience layers have been withdrawn repeatedly within a few years — a managed IoT analytics service reached end of support 15 Dec 2025, with managed IoT events and an edge appliance product on the same list, a managed time-series service closed to new customers 20 Jun 2025, and a V1 edge runtime's support ended 7 Oct 2026 with its APIs removed [65]; a major IoT application platform is confirmed retiring, with new application creation unavailable from 23 Sep 2026 and existing applications working through 20 Sep 2029 [64]. Meanwhile the primitives underneath — MQTT, the S3 API, Postgres, Kubernetes, ONNX/TensorRT — did not move. MinIO shows the same single-vendor risk exists on the open-source side. **For a robot with a 5–10 year service life on a client's farm, we build on primitives and treat managed layers as replaceable adapters.**

### 9.2 India region and data residency

All data of record stays in India: edge first, Mumbai second, Hyderabad as cold DR. Overseas regions are **optional and switchable**, never required by the pipeline — because cross-border transfer conditions under the DPDP Rules may vary by recipient country, entity or public authority (§12). A frontier-class model API call for the hard copilot tier is the one place data may leave India; it is configurable per deployment, carries no personal data and no raw imagery, and can be disabled entirely with the edge model as the fallback.

### 9.3 Edge-server sizing, power and disaster recovery

The edge server carries four stateful stores plus Triton plus the copilot LLM plus two labelling tools, so it is specified here explicitly rather than left as "a server". Sizing below is derived from the §2.4 volumes and the §2.1 single-robot deployment, and every per-robot term scales linearly if robots are added (§2.1a).

**Nodes.**

| Node | Role | Specification |
|---|---|---|
| **EDGE-A** | compute: Triton, copilot LLM, ASR/MT, CVAT auto-annotation, rule engine, workflow engine, MQTT (active) | 32-core x86-64, **256 GB ECC RAM**, **1 × L4-class 24 GB GPU**, 2 × 2 TB NVMe mirrored (OS + container images), **8 × 4 TB NVMe data pool = 16 TB usable** after mirrored pairs, 2 × 10 GbE, IPMI/BMC for remote hands |
| **EDGE-B** | state: Postgres primary or hot standby, SeaweedFS replica, MQTT (standby), Label Studio, backup orchestration | 16-core x86-64, **128 GB ECC RAM**, no GPU, 2 × 2 TB NVMe mirrored, **16 TB usable NVMe** replica target, 2 × 10 GbE |
| **EDGE-W** | k3s/etcd quorum witness only | fanless mini-PC, 4-core, 8 GB RAM, 256 GB SSD |

Two nodes plus a witness, not three equal nodes: three full nodes is the correct HA answer and we will say so if the client wants it, but two plus a witness gives automatic failover for the datastore and the broker at the cost of losing GPU work during a node-A outage, which is an acceptable trade for batch inference.

**Storage sizing derivation** is in §11.2. For the single-robot baseline it lands at **≈ 3.5 TB including working space**; the data pool is specified at 16 TB usable anyway, because that covers two added robots (≈ 9.5 TB, §2.1a), a retention extension, and the restore-staging space a disaster-recovery drill needs without re-plumbing the server.

**RAM allocation on EDGE-A/B** *(our plan)*: Postgres shared buffers + Timescale working set 64 GB; pgvector index resident ~6 GB (1.5 M vectors × 1024 dims × 4 B); Triton host-side 24 GB; copilot LLM + ASR + MT resident on GPU with ~12 GB host; CVAT/Label Studio 16 GB; k3s and system 16 GB; the remainder is page cache, which for Postgres is the point.

**Power, cooling and continuity.**

| Item | Value |
|---|---|
| EDGE-A peak / typical | ~700 W / ~350 W |
| EDGE-B peak / typical | ~250 W / ~150 W |
| Switch, firewall, LoRaWAN/Wi-Fi controller, witness | ~150 W |
| **Site total peak / typical** | **~1.1 kW / ~0.65 kW** |
| UPS | **3 kVA double-conversion online** (Indian grid quality and generator change-over), ≥ **20 min at typical load**, with automatic ordered shutdown on low battery and a tested power-on-restore sequence |
| Environment | control room specified at **≤ 35 °C** with filtered forced ventilation; **filter change on a monthly SOP** — the same dust that films the robot's optics kills server fans |
| Remote hands | BMC on a management VLAN reachable over the WAN, plus one trained client IT contact for a physical power cycle |

**Backup, restore and DR — per store, with objectives.** There is no on-site SRE, so every procedure below is one script plus one runbook page, and the restore drill is scheduled, not hypothetical.

| Store | Method | RPO | RTO | Verification |
|---|---|---|---|---|
| Postgres + TimescaleDB + pgvector (one instance) | synchronous WAL streaming to EDGE-B; `pgBackRest` full weekly + incremental daily to SeaweedFS **and** to Mumbai S3 | **5 min** | **2 h** | **monthly automated restore** into a scratch namespace, row-count and checksum comparison, restore log reported to the client |
| pgvector embeddings specifically | as above; also **fully rebuildable** from the atomic facts in ~1 h | 5 min | 1 h (rebuild) | rebuild tested each quarter |
| SeaweedFS (imagery, artifacts) | volume replication ×2 across EDGE-A/B; **daily sync of derived and sampled sets to Mumbai**. **Raw full-res imagery is deliberately NOT replicated off-site** — it is regenerable by re-scanning and replicating it would blow the WAN budget. Stated explicitly so nobody assumes otherwise | 24 h (derived); **raw: accepted loss on a double-node failure** | 4 h | weekly object-count and sampled-hash audit |
| Decision/audit log | append-only locally, mirrored to Mumbai S3 with **object lock** within 15 min, 10-year immutable | **15 min** | **1 h** (read directly from cloud) | quarterly export and tamper check |
| k3s cluster state | hourly etcd snapshot to SeaweedFS, daily to Mumbai; **whole cluster rebuildable from infrastructure-as-code in ~4 h** | 1 h | 1 h (etcd restore) / 4 h (full rebuild) | semi-annual full rebuild drill on spare hardware |
| Neo4j, if adopted in P2 | daily dump; also rebuildable from Postgres, which remains the source of truth | 24 h | 2 h | quarterly |

**Total-loss scenario (fire, flood, theft of both nodes):** the cloud holds the audit log, the derived datasets, the model artifacts, the rules, the ontology and the twin's state snapshots; raw full-res imagery older than the last sync is lost and re-acquired by re-scanning. Recovery to a working edge server on replacement hardware is **≤ 2 working days**, dominated by hardware availability, not by data.

### 9.4 Degraded modes — what the robot does when the edge server is gone

Offline-first is usually specified only for the edge-versus-cloud link. But the rule engine, the execution rail, the twin and the OTA store all live on the edge server, so a farm-LAN or edge-server outage is the more likely and the more consequential failure, and it is specified separately here.

| Failure | Robot behaviour | Autonomy |
|---|---|---|
| **Edge server or farm LAN unreachable** | continues the **current assigned mission from an on-robot mission cache holding up to 48 h of scouting work**; perception runs entirely locally; observations, imagery and audit records buffer to the on-robot NVMe (sized for 2 days ≈ **150 GB**, §2.4); **no new gated (L2/L3) action starts**, because rail verdicts live on the edge; an in-flight action completes or safe-aborts | **drops to L1 automatically after a 5-minute grace period** |
| Edge server up, **cloud** unreachable | full function; nothing in the operating loop depends on the cloud. Egress queues; MLflow sync and dataset upload resume on reconnect | unchanged |
| **Approval queue unreachable** | any REQUIRE_APPROVAL action is **skipped and logged with its reason**. It is **never** queued locally for later automatic execution — a day-old approval is not an approval | unchanged |
| MQTT broker down, object store reachable | observations buffer locally; announcements replay on reconnect and are de-duplicated by idempotency key | unchanged |
| On-robot NVMe > 85 % full | streams shed in a fixed priority order: hyperspectral → multispectral → mast full-res (crops only) → close RGB-D (crops only). **Telemetry, audit and safety records are never shed** | unchanged |
| Twin state stale > 24 h | phenotyping and scouting continue; **rule evaluation that depends on twin trends is suspended and logged**, since a trend computed from stale state is worse than none | drops to L1 |
| Robot↔robot only (two robots, no edge) | each continues its own mission; **no cross-robot task hand-off**, because arbitration lives on the edge | L1 |

**The invariant:** no degraded mode raises autonomy, and every degraded mode is visible in the decision log with a start and end timestamp, so an agronomist can always answer "why did nothing happen in bay 14 yesterday?".

### 9.5 Farm network specification

The farm network is specified here because the OTA channel, the signed-URL handshake, the approval queue and the copilot all depend on it.

**The key design decision: bulk imagery does not travel over radio.** 73.5 GB/robot/day is transferred **at the dock over wired 2.5 GbE** during charging windows: 73.5 GB × 8 / 2.5 Gbit/s ≈ **4 minutes of wire time**, so a single charge window covers a full day's capture with three orders of magnitude of margin. In-row radio therefore carries only telemetry, rail verdicts, approval items, thumbnails and optional teleop video — **≤ 5 Mbit/s per robot**.

| Link | Specification | Requirement |
|---|---|---|
| Robot ↔ edge, in-row | Wi-Fi 6 at 5 GHz (6 GHz only where licensed in India), **1 AP per 2 bays**, ≥ 60 % cell overlap, 802.11r/k/v fast roaming, dedicated SSID and VLAN | **≥ 50 Mbit/s sustained uplink at any point in any row** (10× the 5 Mbit/s need, for margin under canopy and foil attenuation), **p95 latency ≤ 50 ms** to the edge server for the rail handshake, **roaming gap ≤ 2 s**; a survey per house in P1 with measured RSSI/SNR maps per row at mast height **and** at 0.3 m |
| Robot ↔ edge, at the dock | wired **2.5 GbE** on the dock contact set | bulk offload and model-bundle pull |
| Bay nodes | **wired RS-485/Modbus per gutter run to a per-house concentrator**, 1/min reporting; **LoRaWAN (IN865) only as the fallback for remote houses** at 1/10 min | LoRaWAN at 1/min with ~30-byte payloads at SF ≤ 9 is per-device duty-cycle feasible (~0.2 %), but the **aggregate per gateway and the house-wall/foil attenuation must be measured in P1**; wired is the default precisely so a radio surprise does not cost the risk models their input |
| Trap camera nodes | Wi-Fi or wired, 2 uploads/day of 2.5 MB | tolerant of hours of outage; store-and-forward on the node |
| Safety network | **physically separate cabling, no shared switch, no IP path to the farm LAN** | §12.4 |
| WAN | primary fibre **≥ 100 Mbit/s symmetric** where available; backup 4G/5G with automatic failover | 120 GB/week egress = **1.6 Mbit/s averaged**; scheduled 00:00–06:00, which at 100 Mbit/s is **2.7 h/week of link time**. **The system must run with no WAN for 14 days** with no loss of function; the egress queue is strictly prioritised: audit mirror → lab-confirmed event imagery → active-learning sample → drift sample |

---

## 10 MLOps

### 10.1 Registry and dataset versioning

Self-hosted MLflow 3 in Mumbai. Note the 3.x breaking change for the implementation plan: model URIs are now `models:/<model_id>` rather than `runs:/<run_id>/<artifact_path>`, and Recipes plus several flavours were removed [69]. Datasets are versioned **content-addressed** next to MLflow, not inside a tracker that would hold the only copy.

**Datasets and models are versioned by `(crop, variety, house, planting_id)`, not by date.** Varieties differ in truss architecture, leaf angle, internode habit and fruit colour development, so a model that is accurate on one cultivar is not automatically accurate on the next, and per-variety models and datasets are a structural requirement rather than bookkeeping. `planting_id` replaces "season" because the client runs two crops a year (§7.1a) and a date-based folder convention cannot express either axis. Content addressing is also what makes the §12.2 delete-on-detection path traceable: we can say which dataset versions contained a given frame.

### 10.2 CI for models

| Stage | Check | Blocking? |
|---|---|---|
| Lint | model card complete, **SPDX licence identifier present for every dataset in the lineage**, excluded datasets listed, mobility mode and path-width class declared | yes |
| Data | dataset version pinned and content-hash verified; **no non-commercial and no NOASSERTION dataset in a shipped lineage** (§3.2) | yes |
| Train | reproducible recipe, seed logged, GPU-hours recorded against the §11.1 envelope and lane | no |
| Eval | external-site/planting metrics meet the §8.6 gate | yes |
| Fairness-of-coverage | per-cultivar, per-house and **per-mobility-mode** metric breakdown, no class below floor | yes |
| Edge | TensorRT engine builds for the **exact** JetPack/CUDA version; measured latency within the §3.1 placement budget; **precision chosen per the measured FP16-vs-INT8 result, not by policy assumption** | yes |
| Copilot | atomic-fact agreement on the frozen agronomist set, refusal probes (frozen **and** fresh quarterly), stale-document probes, **and the five per-language gates for every released language** | yes |
| Security | artifact signed, SBOM generated | yes |

### 10.3 Shadow mode, canary, rollback

```mermaid
flowchart LR
  A[Candidate passes CI] --> B[Shadow mode: runs on 1 robot alongside production, decisions logged, never executed]
  B -->|7 days, agreement + no new failure class| C[Canary: 1 robot, 1 bay, autonomy capped one level below production]
  C -->|14 days, acceptance gates hold| D[Promotion to the robot, staged by house - quarterly cycle, 8.5]
  B -->|regression| X[Reject, frames to active-learning pool]
  C -->|regression or drift alarm| Y[Rollback to previous model_id, same release]
  D --> Z[Continuous drift monitoring]
  Z -->|alarm| Y
```

The 7 + 14 = **21-day gate applies to every artifact with a path to a task proposal or an actuation.** §8.5 is built around it: candidates monthly, promotion to the robot quarterly. The only exception is the copilot's retrieval configuration, which has no such path and uses a 3-day eval-gated cycle.

**Two update channels, deliberately decoupled** — the single most important OTA decision:

- **OS / rootfs / BSP:** A/B symmetric image partitioning covering bootloader, kernel and rootfs, atomic install with rollback, plus update modules for containers, packages and files [70]. Quarterly, WAN-initiated, **never while a robot is in-row**. A/B plus atomic plus rollback is non-negotiable for a machine that must not brick 60 m into a high-wire row.
  **Support status, stated with its uncertainty marked:** published Jetson integration material describes support on official L4T from the JetPack 4.6 era onward. **JetPack 7.2 / Jetson Linux 39.x is a different BSP generation, and A/B OTA support on it is *(unverified)*.** "From 4.6 onward" is not forward coverage, and this document will not treat it as such — particularly since we state elsewhere that TensorRT engines are not portable JetPack 6 → 7, which is itself evidence that the generations differ materially. **Named P1 deliverable: an A/B OTA bring-up spike on the actual BSP**, with two declared fallbacks if the integration does not yet exist — (a) our own A/B agent over the platform's native boot-slot mechanism and redundant rootfs partitions, with atomicity and rollback tested on the bench to the same acceptance criteria; or (b) hold the robot on the last JetPack generation with verified A/B support until it does. Added to §14.2.
  Note also that delta rootfs update is a closed-source commercial module in the tooling considered.
- **Model / artifact:** signed bundles (TensorRT engine + preprocessing config + model card + MLflow `model_id`) published to the **farm edge server's** object store and pulled by an on-robot agent over the dock's wired link. Weekly availability, quarterly promotion, works with the WAN down, no image rebuild, triggered by MLflow registry **webhooks** on stage transition [69]. The model version is recorded per inference in the per-plant twin.

**TensorRT engines are pinned to the exact JetPack/CUDA version and are not portable across JetPack 6 → 7.** The model channel is therefore gated on the OS channel's current version — a model bundle declares the JetPack version it was built for and the agent refuses a mismatch.

### 10.4 Drift monitoring

| Signal | Computed | Alarm |
|---|---|---|
| Input drift | embedding-distribution distance between this week's random sample and the training distribution, per house, cultivar and mobility mode | > threshold → sampler priority raised, candidate retrain |
| Score drift | confidence histogram shift per class | shift > 2σ |
| Behavioural drift | skip rate, reject rate, approve-with-edit rate from the approval queue, **and the first-failing-condition histogram from the rule tracer (§6.2)** | reject rate up > 50 % week-on-week |
| Calibration drift | vision stem diameter vs caliper and dendrometer residuals (§8.6) | residual mean > the tolerance set from P1 data |
| Physical drift | optics condensation/dust proxy (sharpness and contrast on a fixed on-robot target) | **triggers a cleaning task, not a retrain** — a frequent misdiagnosis |
| Platform drift | model latency vs the §3.1 placement budget | > 20 % over budget |
| Language drift | per-language ASR WER and glossary-validator failure rate | WER > target, or any glossary failure |

The physical-drift row matters more than it looks: in Indian polyhouse conditions, a model that "degrades" is often a lens with a film on it. The drift dashboard distinguishes the two, because retraining a model to compensate for a dirty lens is the fastest way to ruin a model.

---

## 11 Compute and effort sizing

All figures in this section are **our estimates** with arithmetic shown, derived from the §2.1 deployment, to be recalibrated from the first two real runs. No vendor publishes training GPU-hours: the widely cited detector documentation publishes only the recipe (100 epochs, `imgsz=640`, COCO-pretrained) and *inference* metrics — no configuration, wall-clock or GPU-hour disclosure exists [80]. Any GPU-hour number in this document is ours and is labelled as such.

**Reality check from the agricultural literature, which is the reason these numbers are small:** a published robotic weed-detection segmentation model was trained on **443 RGB images** (387/38/18 split) on a single **T4** [78]; a greenfruit occlusion-segmentation study used **640×640, batch 8, 100 epochs, 3 warm-up epochs** [79]. P1-scale fine-tunes are **single-GPU jobs measured in hours, not multi-node days**. An A100/H100-class GPU is a convenience — fewer hours, larger batch, higher resolution — not a requirement.

**Why training volume does not scale with robot count or farm size.** Dataset sizes below are set by the **labelling capacity in §11.4**, which is bounded by agronomist hours, not by hectares or machines. Adding robots (§2.1a) multiplies captured imagery and therefore the active-learning *pool*, but not the number of labels anyone can review. What the §2.1 deployment does change is the **stratification**: 4 houses × 3 cultivars × 2 plantings/year drives the per-cultivar run counts below and the fairness-of-coverage CI check in §10.2.

### 11.1 Training GPU-hours

Formula: `GPU-hours = epochs × images × seconds-per-image(batch, resolution) / 3600`.

Assumed seconds-per-image on one A100-class GPU. **Every value used in the table below is listed here with its basis**, so that no rate enters the arithmetic unstated:

| Workload | s/img | Basis |
|---|---|---|
| Small detector, 640 px, batch 16 | **0.011** | scaling from the published single-T4 fine-tune runtimes [78][79] to an A100-class part *(our estimate)* |
| Small detector, 1280 px, batch 8 | **0.038** | ~3.5× the 640 px cost for 4× the pixels, sub-linear from larger-batch efficiency |
| **Crop-sized head, 192 px, batch 64** | **0.006** | ~0.55× the 640 px cost — not 1/11, because at 192 px the step is dominated by data loading and optimiser overhead, not by convolution |
| **Transformer-backbone segmenter, 640 px, batch 8** | **0.055** | 5× the CNN detector at the same resolution, reflecting attention cost and smaller batch |
| **Trap patches, 192 px, batch 128** | **0.003** | half the 0.006 crop rate, because patches are pre-cropped and cached, removing the decode cost |
| Point-cloud segmentation | **0.090** | sparse-conv throughput *(our estimate)* |
| Frozen-trunk adapter head | **0.004** | backbone runs in inference mode, no backward pass through it |

| Model family | Images | Epochs | s/img | GPU-hours per run | Runs/year | **GPU-h/year** | Lane |
|---|---|---|---|---|---|---|---|
| Fruit/truss detection + seg (1280 px) | 12,000 | 150 | 0.038 | 12,000×150×0.038/3600 = **19.0** | 12 | 228 | on-demand |
| Ripeness head (640 px, per cultivar ×3) | 6,000 | 100 | 0.011 | **1.8** | 12×3 = 36 | 66 | on-demand |
| Peduncle/cut-point (crops, 192 px) | 20,000 | 200 | 0.006 | **6.7** | 12 | 80 | on-demand |
| Side-shoot + de-leaf adapters (frozen trunk) | 8,000 | 120 | 0.004 | **1.1** | 24 | 26 | on-demand |
| Disease/lesion seg (transformer backbone) | 15,000 | 120 | 0.055 | **27.5** | 4 | 110 | burst |
| Pest/trap heads (patches, 192 px) | 25,000 | 100 | 0.003 | **2.1** | 4 | 8 | burst (on-demand on a trap-type change) |
| Point-cloud organ seg | 3,000 | 150 | 0.090 | **11.3** | 4 | 45 | burst |
| Person/obstacle (incl. INT8 calibration runs) | 20,000 | 80 | 0.011 | **4.9** | 4 | 20 | burst |
| Copilot LoRA on atomic facts (edge model) | — | — | — | **18** per run *(estimate)* | 6 | 108 | burst |
| Hyperparameter sweeps and failed runs | — | — | — | — | — | 30 % overhead = **207** | follows its family |
| **Total** | | | | | | **≈ 898 GPU-hours/year** *(our estimate)* | |

**Sizing against the sovereign lane properly.** Comparing an annual total of 898 GPU-h against a **per-request** ceiling of 5,000 GPU-h [67] is a category error and establishes nothing. The questions that matter are the largest single request and the worst month:

- **Largest single request:** the disease/lesion transformer run at **27.5 GPU-h**, plus a 6-configuration sweep at 30 % overhead ≈ **36 GPU-h**. Against a 5,000 GPU-h per-request auto-approval ceiling that is **0.7 %** — so no request this project makes will ever need a committee decision. That is the only correct use of the 5,000 figure.
- **Worst-case month, not the mean.** The mean is 898/12 ≈ 75 GPU-h/month, but §8.5 clusters retrains. In a month where the monthly families (19.0 + 3×1.8 + 6.7 + 2×1.1 = 33.3) coincide with a quarterly boundary (27.5 + 2.1 + 11.3 + 4.9 = 45.8) and a copilot LoRA (18.0), the raw total is **97.1 GPU-h**, which at 30 % sweep overhead is **≈ 126 GPU-h in the worst month**. Capacity is reserved at **130 GPU-h/month**, not 75.
- **Lane split, stated explicitly, because the monthly approval cycle cannot serve a monthly cadence.** Burst-lane families (disease, pest, point-cloud, person/obstacle, copilot LoRA) total 291 GPU-h/year raw ≈ **378 GPU-h/year with overhead** — these are quarterly and tolerate submission by the 25th for an approved list on the 10th. The monthly families (detection, ripeness, cut-point, adapters) total 400 GPU-h/year raw ≈ **520 GPU-h/year with overhead**, and they go to **Mumbai on-demand** because a model whose candidate is cut on the 1st cannot wait until the 10th of the next month for compute and then clear a 21-day promotion gate. **The required Mumbai on-demand volume is therefore ~520 GPU-h/year, averaging ~43 GPU-h/month and peaking near 60**, plus whatever burst requests are not approved in a given cycle.

Excluded deliberately: hyperspectral and multispectral model work, and any virus-suspicion classifier, are sized separately and only **after** the lab-confirmation pipeline is producing Tier-2/3 confirmed labels. Spending GPU-hours training on unconfirmed virus labels is the one way to make this system actively dangerous.

Also sized separately: the **GreenLight parameter re-identification** work package — a CPU-bound optimisation over a season of mast micro-climate and bay-node data, estimated at **1,200 CPU-core-hours** plus the fast simulator for the search [48], not GPU work.

### 11.2 Storage volumes

Edge hot storage is sized **per stream against its own retention**, not by multiplying one daily total by one retention window — the §2.4 retentions range from 7 days to 10 years, so a single-window calculation is wrong by a large factor in both directions.

| Stream | Retention | Arithmetic (one robot, §2.4) | Volume |
|---|---|---|---|
| Mast RGB full-res | 30 d | 44.80 × 30 | **1,344 GB** |
| Close RGB-D | 30 d | 24.00 × 30 | **720 GB** |
| Hyperspectral | 90 d | 20 × 13 transects | **260 GB** |
| Macro/UV | 60 d | 2.40 × 60 | **144 GB** |
| Trap frames | 90 d | 0.67 × 90 | **60 GB** |
| Tool telemetry | 1 y | 0.120 × 365 | **44 GB** |
| Multispectral | 45 d | 3.00 × 13 scan days | **39 GB** |
| Inference records | 1 y | 0.080 × 365 | **29 GB** |
| Thermal | 45 d | 0.60 × 45 | **27 GB** |
| Approvals, lab results, copilot logs (local copies) | mixed | — | **~25 GB** |
| Bay-node telemetry | 2 y raw | 0.028 × 730 | **20 GB** |
| Rule-engine decision log | 1 y | 0.040 × 365 | **15 GB** |
| Human-adjacent carve-out | 7 d | 2.06 × 7 | **14 GB** |
| Mast micro-climate | 1 y raw | 0.035 × 365 | **13 GB** |
| LiDAR nav (kept) | 7 d | 1.50 × 7 | **11 GB** |
| Task attempts | 5 y | 0.005 × 1,825 | **9 GB** |
| Dendrometers | 5 y | 0.002 × 1,825 | **4 GB** |
| **Edge hot subtotal** | | | **≈ 2.78 TB** |
| Working space: compression jobs, Triton model cache, CVAT scratch, restore staging | +25 % | | **≈ 0.70 TB** |
| **Edge hot total, one robot** | | | **≈ 3.5 TB** |
| **Provisioned** | | headroom for two added robots (§2.1a: the per-robot streams roughly triple to ≈ 7.6 TB + 25 % ≈ 9.5 TB) and for retention extensions | **16 TB usable NVMe (§9.3)** |

| Other tier | Contents | Volume | Basis |
|---|---|---|---|
| Cloud dataset store (Mumbai) | labelled crops + sampled frames + confirmed-event imagery | 120 GB/week × 52 = **6.2 TB/year**; 5-year retention = **31 TB** | WAN budget (§2.4) |
| Cloud artifact store | model versions, engines, bundles | ~400 artifacts/year × 250 MB = **100 GB/year** | §10 |
| **Decision/audit log, 10-year immutable** | streams 13, 15, 16, 17, 18 | **raw** (0.005 + 0.080) + 0.002 + 0.040 + 0.001 = **0.128 GB/day** → 0.128 × 3,650 = **≈ 0.47 TB raw over 10 years**. Compression will reduce this, **by a factor we have not measured, so no compressed figure is quoted** | §2.4 |
| DR replica (Hyderabad) | cloud dataset + artifact + audit | **≈ 32 TB** cold | — |

Timescale compression is applied but **no compression ratio is quoted anywhere in this document**, because we have not measured one on this data. Every figure in the tables above is therefore an uncompressed figure, and the compression gain, when measured, is headroom rather than part of the sizing.

### 11.3 Inference load

| Consumer | Models concurrent | Load |
|---|---|---|
| Robot (per unit) | 6 heads live + 2 nav/safety | **0.82 GPU occupancy worst case, ~0.65 sustained** — derived from the §3.1 placement table, not asserted; ISP/encode load at 48 MP/s is the camera-count cap. Measured in P1 |
| Edge server Triton | SAM 3 proposals, DINOv3 trunk, BioCLIP 2, phenotyping batch | **batch, off-peak only.** SAM 3 at 848 M params and ~30 ms/image on an H200-class GPU in a specific high-object-count configuration [4]. **Our edge estimate assumes a 5× slowdown to ~150 ms/image on an L4-class 24 GB GPU; that factor has no measured basis and is our assumption.** At 150 ms, 2,000 proposal images/night = **5 min of GPU — well inside the overnight window**. At a more pessimistic 3–5× slower than our assumption (450–750 ms) it is **15–25 min**, still inside the window. Beyond that, the fallbacks are: shorten the proposal batch to the sampler's top-N, extend the overnight window, or batch proposals in Mumbai and ship masks back inside the WAN budget. **SAM 3 edge throughput is a named P1 benchmarking deliverable (§13) alongside the Orin measurements**, because the §8.1 labelling economics depend on it |
| Edge copilot | Qwen3-8B 4-bit + ASR + translation + BGE-M3 | **p95 < 3 s to first token and ≥ 25 tokens/s decode** for a voice query *(our targets)*, measured in P1. The LLM and the Triton batch share one GPU, so the proposal batch is scheduled outside copilot hours and the Qwen3-4B fallback exists for contention |
| Re-index and compression jobs | — | own off-peak window, never contending with the proposal batch or the copilot |

### 11.4 Labelling and review effort

Assumed throughput, from the correct-a-proposal workflow rather than draw-from-scratch. **Every rate used in the table below is listed here with its justification**, so that no rate enters the arithmetic unstated:

| Task | Rate | Justification |
|---|---|---|
| Boxes | 180/h | correct-or-accept a proposed box |
| Instance masks with SAM 3 proposals | 120/h | accept/refine a proposed mask |
| Cut-point keypoints | 90/h | requires 3D inspection and rotation of the crop |
| **Ripeness class** | **300/h** | a single-click 5-way choice on a pre-cropped fruit, ~12 s each including the occasional second look |
| **De-leaf / side-shoot candidate** | **150/h** | a binary candidate/not judgement on a proposed leaf or shoot in canopy context, ~24 s each — slower than ripeness because the judgement needs the whole plant in view |
| **Disease syndrome + lesion mask** | **100/h** | a syndrome choice plus accepting or refining one lesion mask, ~36 s each |
| Trap patches | 200/h | dense small objects, accept/correct per patch |
| Time-series anomaly spans | 60/h | span selection plus cause annotation |
| Atomic-fact approval | 40 facts/h | read the source paragraph, approve or edit the fact, set owner and retirement date |

| Workstream | Units (P1 total) | Rate | Hours | Who |
|---|---|---|---|---|
| Fruit/truss masks | 12,000 | 120/h | **100** | trained annotators (**ours**) |
| Trap patches | 25,000 | 200/h | **125** | trained annotators (**ours**) |
| Ripeness class (2 agronomists) | 6,000 × 2 | 300/h | **40** | client agronomists |
| Cut-point keypoints (2 agronomists) | 4,000 × 2 | 90/h | **89** | client agronomists |
| De-leaf / side-shoot (2 agronomists) | 3,000 × 2 | 150/h | **40** | client agronomists |
| Disease syndromes + lesion masks | 4,000 | 100/h | **40** | client agronomists + pathologist |
| Trap biocontrol-vs-pest audit | 5,000 | 200/h | **25** | **client entomologist** |
| Time-series anomaly labelling | 1,200 spans | 60/h | **20** | client agronomists |
| **SOP decomposition approval** | 1,500 atomic facts | 40/h | **38** | client agronomists |
| **Rule authoring** | 120 rules | 1.5 h/rule incl. review | **180** | client agronomists |
| **Crop Ontology variable authoring** | 90 variables | 0.75 h each | **68** | client agronomists |
| Adjudication and κ review | — | — | **40** | head grower |
| **Client-side total, P1** | | | **≈ 580 hours ≈ 72 person-days over 6 months** | |
| **Our annotator total, P1** | | | **≈ 225 hours** | |

**The trap workstream is split, and counted once.** §8.2 makes the entomologist a client-side role, so the 25 biocontrol-audit hours are a client row in their own right while the 125 h of patch annotation is ours. The two halves are never both counted in the annotator total.

**The approval-queue load, derived rather than asserted — it becomes a client commitment and a tracked KPI, so the arithmetic behind it is shown in full.**

| Step | Arithmetic |
|---|---|
| Cut decisions per robot-day at L2 | 150 cuts/h achieved (against the 400 cuts/bay/hour rule ceiling) × 8 h = **1,200 decisions** |
| Items needing human eyes: skipped/uncertain cuts | skip rate 0.15–0.18 (§3.1, §8.5) × 1,200 = **180–216 cuts** |
| Unbatched review at 10 s/cut, including looking at the images that justified it | 180–216 × 10 s = **30–36 min** |
| **With plant-level batching** (≤ 3 cuts/plant → ~70 plant items at 15 s) | **~18 min** |
| Plus 5 % random audit of *approved* cuts (≈50 cuts → ~17 plant items at 15 s) | **+4 min** |
| Plus bay-level plan approvals (4 bays × 60 s) | **+4 min** |
| Plus disease/pest/virus exceptions (~20 items at 20 s) | **+7 min** |
| **Derived total** | **~33 min/robot/day batched; 45–55 min unbatched** |

**So the commitment is stated as: ≤ 60 minutes per robot per day at L2, with a target of ~35 minutes once plant- and bay-level batching is live.** With the single-robot baseline (§2.1) that **is** the site figure — **about 35 minutes to at most an hour of agronomist queue time per day**, which is the number their agronomy manager actually needs, and each additional robot adds the same again (two robots: 1.1–2.0 h/day; three: 1.7–3.0 h/day). Note that the derivation only holds **with batching in place**: unbatched, it implies 5–10 s per exception including image review, which nobody sustains. Plus **8 hours/month** of adjudication, κ review and rule maintenance. Tracked as a KPI: if it rises, the system is getting worse, whatever the model metrics say.

---

## 12 Security, privacy and data ownership

### 12.1 DPDP Act 2023 and the Rules 2025

The DPDP Act 2023 was operationalised by the **Digital Personal Data Protection Rules, 2025**, notified by MeitY via Gazette dated **13 November 2025** (the PIB release references 14 November; cite both, or "mid-November 2025") after ~6,915 consultation inputs [74][75]. Commencement is phased, and because this document carries a stated project start of **1 February 2027**, each phase can be mapped to a project month:

| Phase | Rules | Timing | Project month (start 1 Feb 2027) |
|---|---|---|---|
| Immediate | 1, 2, 17–21 (short title, definitions, Data Protection Board) | on publication, Nov 2025 | **already live before kick-off** |
| Separately notified | 4 (Consent Manager registration) | date to be notified | unknown — tracked |
| ~18 months after publication | 3, 5–16, 22, 23 (grounds for processing, notice, consent, cross-border transfer, **breach intimation**, exemptions) | **≈ May 2027** | **project month ~4 — inside P1, not P2** |

The SPDI Rules fall away only when IT Act s.43A is omitted, timed to May 2027 [76]. **The substantive obligations land inside P1, around month 4, not inside the P2 window** — so the capture-time privacy split, the breach runbook and the immutable audit log are **P1 deliverables with a date attached**, not architecture to be retro-fitted later.

Obligations that bite on this architecture:

- **Rule 7 (breach) — live from ~May 2027, i.e. project month ~4.** Notify affected data principals **without delay** via registered channels, with nature, timing, potential impact, mitigation and a contact person; and intimate the **Data Protection Board without delay**, followed by a **detailed report within 72 hours** of becoming aware (extendable only on the Board's allowance), covering the facts, circumstances, mitigation measures, findings on the cause, remedial measures and the notifications made to affected principals [74]. *The 72-hour figure and the exact content list are to be re-verified against the notified text before this document is issued.* **Deliverable: a pre-built breach-notification runbook with a named incident contact, a drafted principal-notification template and a drafted Board report template, in the deployment package by month 3 — one month ahead of commencement.**
- **Rule 15 (cross-border):** transfers abroad are permitted subject to conditions the Central Government may set, which **may vary by recipient country, entity or public authority** [76]. **Design consequence: no pipeline may *require* an overseas region. Overseas usage is optional and switchable** (§9.2).
- **Rule 13 (if designated a Significant Data Fiduciary):** annual DPIA, independent audit, confirmation that algorithms and software **do not cause harm**, and keeping specified personal data and related traffic data **within India** [74].
- The highest penalty tier attaches to failure to maintain reasonable security safeguards.

### 12.2 The capture-time split, and a real privacy control

Crop imagery and sensor telemetry are **not** personal data. But a mast camera stack imaging a full plant wall in a working polyhouse **will capture farm workers**, and that is.

| Class | Contents | Treatment |
|---|---|---|
| **Agronomic stream** | crop, leaf, fruit, substrate, micro-climate, and frames that pass **both** person screens | may move to the Mumbai region for training; long-term retention |
| **Human-adjacent stream** | any frame where **either** screen fires | **faces blurred on-robot before persistence**; India-resident; 7-day retention; **excluded from training sets by default**; documented lawful basis and worker-facing notice agreed with the client |

**Why two screens, and why 0.99 recall is not a privacy guarantee.** At ~76 GB/day of imagery (§2.4), a 1 % miss rate on the on-robot detector puts **hundreds of unblurred worker frames per day** into the agronomic stream, which §12.2 then promotes to Mumbai with long-term retention — and that count scales with every robot added. So the on-robot detector's ≥0.99 recall **is not** the control that confines DPDP obligations to a small, short-lived, India-resident stream; at this volume a 1 % miss is a daily leak, not a rounding error. The two roles are therefore separated:

- **Safety and ignore-logic:** the on-robot person/blocked-view detector at recall ≥ 0.99, running at 30 FPS in the perception loop (§3.1).
- **Privacy:** a **second-stage conservative person/face screen on the edge server** (E11 in the §9 diagram), a **different model** with a deliberately low threshold tuned to over-trigger, run over **every frame before it is promoted to the agronomic stream** and before anything leaves the farm. It costs recall on the crop stream (some clean frames are misrouted) and that trade is accepted.
- **Measurement, not assumption:** a **monthly audited sample of 2,000 promoted frames** is human-checked and the **measured residual leakage rate is reported to the client** with its confidence interval. The number goes in the governance report whether it is good or bad.
- **Delete-on-detection:** when a person is found in a promoted frame, the frame is deleted from the agronomic stream **and from every dataset version that already contains it** — which is possible only because datasets are content-addressed and versioned (§10.1) — and the deletion is logged. Models already trained on an affected version are flagged; retraining is triggered if the affected count crosses a stated threshold.
- **The honest statement:** this segregation **reduces** the volume of personal data and keeps it short-lived and India-resident. It does not make the obligation disappear, and the deployment is documented on that basis.

This is also the concrete reason the labelling tools must be self-hostable (§8.1).

### 12.3 Rule 13's "algorithms do not cause harm" posture

Answerable with artefacts we are building anyway: the MLflow annotation and feedback records, prompt-registry versions, the agronomist approve/reject log, the rule-engine decision log with first-failing-condition traces, the rail verdicts, every autonomy-level change, every degraded-mode window (§9.4), and the monthly privacy-leakage measurement. **Immutable and exportable from day one.** Retro-fitting an audit trail after an incident is painful and unconvincing.

### 12.4 Security controls

| Control | Implementation |
|---|---|
| Device identity | per-robot X.509, hardware-rooted where the module supports it; mutual TLS to the broker |
| Artifact integrity | every model bundle and OS image signed; on-robot agent verifies before install; SBOM per release |
| Network | farm VLAN segregation — **safety network physically separate with no IP path to the farm LAN**; robot ↔ edge over farm LAN/Wi-Fi; cloud via a single egress point; BMC on a management VLAN (§9.3, §9.5) |
| Secrets | no long-lived cloud credentials on robots; short-lived tokens issued by the edge server |
| Access | role-based (agronomist, crop manager, head grower, entomologist, pathologist, our engineer, auditor); autonomy changes and rule promotions require a named role |
| Audit | immutable append-only decision log, exportable, 10-year retention, mirrored to object-lock storage within 15 min (§9.3) |
| At rest | full-disk encryption on the edge server and robots; S3-side encryption in Mumbai |
| Biosecurity-as-security | tool sterilisation cycles logged as a control, and **molecular-run controls and operator competency records logged as controls** (§4.4), because a robot touching hundreds of plants per hour is a mechanical virus vector |

### 12.5 Data ownership

Stated plainly so the contract can mirror it: **the client owns the raw data** — imagery, telemetry, labels, SOPs, rules, ontology variables and the per-plant twin. We require a processing right to train models for this deployment. Any right for us to use client data in models for other clients is a separate, explicit, negotiated clause, and the default in this document is **no such right**. Model weights derived from client labels are client-owned derivatives. Our platform code, our pretrained trunks and our tooling remain ours. On exit, the client receives a full export: datasets, labels, rules, ontology, twin history, decision log, model artifacts and model cards.

---

## 13 Build roadmap

**Phasing is aligned to the agreed baseline** — P1 3–6 months, P2 6–12, P3 12–24 — the same windows used by the companion documents. Months are counted from the stated start of **1 February 2027**. Where our evidence suggests work that will not fit, it is listed as **post-P3 R&D** instead of silently extending a phase.

### P1 — Scouting and phenotyping (months 0–6 · Feb–Jul 2027)

| Deliverable | Detail |
|---|---|
| **Edge server** | 2 nodes + witness per §9.3, k3s, MQTT, **one Postgres instance with TimescaleDB + pgvector + ltree**, SeaweedFS, Triton, CVAT, Label Studio, durable workflow engine — offline-first, surviving multi-day disconnection. **Neo4j deliberately not deployed in P1** (§6.1) |
| **Farm network** | per-house Wi-Fi survey with per-row RSSI/SNR maps, wired bay-node backhaul, dock 2.5 GbE, WAN primary + failover, 14-day no-WAN test (§9.5) |
| **Degraded-mode behaviour** | on-robot mission cache, 2-day buffer, automatic L1 fallback, stream shedding, all of it logged and demonstrated in an acceptance test (§9.4) |
| **Backup and restore** | per-store procedures with RPO/RTO, first monthly automated restore drill executed and reported (§9.3) |
| Plant addressing | permanent address + per-planting `plant_instance_id`; localisation ≤ 10 cm, demonstrated on **every surface class present on the site** — concrete, soil, loose sand, gravel and ground-cover film (§2.3) |
| **Client-site dataset** | 4 houses × 3 cultivars, both plantings; a deliverable in its own right, and the moat |
| **Path-width and optical survey** | measured path widths per bay, standoff, FOV, GSD and stereo baseline per house; capture pattern (one-pass or two-pass) fixed per bay; **surface class tagged per path segment for the turning and traction logic**; the imaging-cycle consequence reported (§2.1, §2.2) |
| Perception P1 | fruit/truss box + mask, ripeness, lesion detection, trap counting, person detector, nav/obstacle |
| **Orin benchmarking** | measured RF-DETR, DINOv3-ConvNeXt, BioCLIP 2 and SAM 3 latency on AGX Orin 64 GB / JetPack 7.2 / TensorRT 10.x, **plus the FP32/FP16/INT8 comparison per head and the ISP/encode budget**, **plus SAM 3 throughput on the edge L4-class GPU**. No published numbers exist; this closes the biggest open technical assumption |
| **A/B OTA bring-up spike** | prove or disprove A/B atomic update with rollback on the actual BSP; if unavailable, implement and bench-test the declared fallback (§10.3) |
| **Rule compiler + condition tracer** | YAML→JSON compiler, `otherwise` lowering, first-failing-condition capture, budget/autonomy metadata, fact interpolation; native C++ constraint re-check in the robot task executor (§6.2) |
| Risk models | botrytis effective-infection-time index (shipped as a scouting router pending local validation), RH>90 % ventilation warning, leaf-wetness from leaf temperature vs dew point — on the bay nodes alone, before any image is labelled |
| Phenotyping | height, 7-day growth slope, stem diameter with caliper calibration, leaf and truss counts. **Weekly residual reporting is the gate; tolerances are targets** (§8.6) |
| Digital **Shadow** | observe, estimate, advise. Bay-cohort MMHE with per-plant offsets; no actuation (§7.1) |
| **Crop-turnaround procedure** | implemented and exercised at the first replant inside P1 (§7.1a) |
| Knowledge base | ontology variables authored, SOPs decomposed to atomic facts, first 120 rules, decision log live |
| Copilot v1 | English **+ Hindi released only on passing all five per-language gates** (§8.6); Qwen3-8B 4-bit + BGE-M3 retrieval over atomic facts; refusal probes (frozen + fresh) passing; no task proposal yet |
| **Manual/mobile crop-registration tier** | an amendment to the baseline: a phone-based registration and observation app feeding the same Farm Brain. Works from day one on any house, generates the labelled dataset before the robot is fully in service, and de-risks the whole programme |
| Governance | **capture-time split and the second-stage privacy screen live by month 3**, with the first monthly leakage measurement published; breach runbook and templates by month 3 (ahead of ~May 2027 commencement); audit log immutable |
| MLOps | MLflow 3, CI gates including SPDX and per-language checks, shadow mode, A/B OS channel, signed model channel |
| Licence clearance | **every NOASSERTION row in §3.2 resolved or permanently excluded before the P1 code freeze** |

### P2 — Pruning, de-leafing, sampling, spot spray (months 6–12 · Aug 2027–Jan 2028)

| Deliverable | Detail |
|---|---|
| Cut-point perception | two-stage crop-and-segment; per-cut uncertainty gate feeding the autonomy rail; target ≤ 4 mm 3D error |
| Digital **Twin** | bidirectional; state drives action proposals |
| Execution rail | full ALLOW/DENY/REQUIRE_APPROVAL/TRANSFORM, argument constraints, per-session and per-bay budgets, idempotency keys, native re-check on the robot |
| Autonomy L2 | reversible actions within budgets, per tool, per bay, per crop stage; one-click revert |
| Virus pipeline | leaf-punch sampling with chain-of-custody, **extraction, per-run controls, cold chain, operator competency, contamination control** (§4.4), two-tier on-farm confirmation, **Tier-1 negatives never close an event**, L0/L1 hard lock. **Isothermal chemistry licensing resolved before the assay is offered** |
| Approval queue v2 | bay-level batching, exceptions first, reject vocabulary, **≤ 60 min/robot/day with a ~35 min target** (§11.4) |
| GreenLight re-identification | local parameter identification from one full season |
| Copilot v2 | **Marathi and Kannada released only on passing their per-language gates**; task proposals into the rail; atomic-fact gate ≥ 90 % per released language |
| Phenotyping tolerances | the contractual tolerance set from the P1 residual distribution (§8.6) |
| Neo4j decision point | adopt or drop, against the §6.1 criteria, with the measured query patterns as evidence |
| Candidate tool trial | **chlorophyll fluorescence** as a second amendment to the baseline — it pairs naturally with the leaf-clip sensor and exploits the robot's night shift. Trial, not a commitment |

### P3 — Harvesting, and optional additional robots (months 12–24 · Feb 2028–Jan 2029)

| Deliverable | Detail |
|---|---|
| Harvest perception | cut-point at harvest tolerance; **catch-basket fallback mode** offered deliberately, because a working approach exists that catches the fruit after cutting rather than localising the peduncle precisely — which makes the cut-point accuracy requirement much softer and is a genuine de-risking option |
| Attempt analytics | cycle time as a **distribution** against crop density and ripeness spread; every attempt and failure cause logged since P1 |
| Autonomy L3 | irreversible actions within budgets |
| **Multi-robot option** | the scheduling, path deconfliction and shared-dock arbitration needed **if** the client chooses to add a second or third robot (§2.1a); cross-house model registry; ClickHouse analytics mart. Nothing in P1 or P2 depends on it |
| Per-variety models | datasets and models keyed on `(crop, variety, house, planting_id)` |
| **UV-C as a tool slot** | autonomous UV-C has demonstrated powdery-mildew control in open-field and tabletop berry and vineyard settings, but **all published results are outside high-wire polyhouse crops**, so it is an evidence-backed trial and never a P1 claim. **No chemical-reduction percentage is quoted**: the figures in circulation are commercial benefit claims, which this document's convention 2 does not adopt |

### Post-P3 R&D (not a phase commitment)

3D functional–structural plant modelling as a plant-level twin [53]; per-plant moving-horizon estimation if the compute case closes (§7.1, §14.2); hyperspectral band selection feeding the production multispectral stack; presymptomatic detection as a diagnostic rather than a router.

---

## 14 Risks and open research questions

### 14.1 Risks

| # | Risk | Evidence | Mitigation |
|---|---|---|---|
| 1 | **Licensing, not accuracy, blocks the ship** | the best and most on-point assets are the most restricted: a leading detector family is AGPL-3.0; Laboro Tomato `CC-BY-NC-SA-4.0` [10]; BUTom21 `CC-BY-NC-ND-4.0` [12]; PlantDoc very likely `CC-BY-NC-SA-4.0` [17]; Pheno4D [13], GrowliFlower [15], tomatOD [11], AgriPath-LF16 [18], the corrected trap set [31] and the synthetic capsicum set all **NOASSERTION**; PhenoBench `CC-BY-SA-4.0`, viral on derived datasets [14]. SAM 3, DINOv3 and BioCLIP 2 terms *(unverified)* | the SPDX register in §3.2 with a shipped/blocked column, **every NOASSERTION row resolved before the P1 code freeze**; the shipped disease head trained on client labels only; RF-DETR (Apache-2.0 code **and** weights) as the primary detector to remove the AGPL problem at the root [2][3] |
| 2 | **Accuracy will not reach the numbers clients imagine** | best peduncle F1 ≈ 0.78 [19], pruning-point 85.5 % [21], field disease 70–85 % [29] | commitments stated inside that band; box and mask targets separated; explicit skip-if-uncertain policy; per-action uncertainty gate feeding L0–L3 |
| 3 | **Geography and domain gap** | no public dataset represents Indian polyhouse conditions except marginally [26] | client-site dataset as a P1 deliverable; condensation and dust in the failure-mode list and in the drift dashboard |
| 4 | **Crop-model transfer** | GreenLight's 1–12 % error was measured in lit, heated NW-European glasshouses [47] | re-identification work package in P1/P2; published error never presented as ours |
| 5 | **Ontology content gap** | Crop Ontology lists no tomato, capsicum or cucumber ontology; its Solanaceae ontology has 0 variables [44] | we author the variables in the standard Trait/Method/Scale shape, 68 agronomist-hours budgeted, and publish them |
| 6 | **Guardrail literature does not cover embodied actuation; per-call rails miss multi-step sequences** | [59] | independent safety MCU/PLC; per-session and per-bay budgets; idempotency keys; native constraint re-check on the robot. **Not better prompting** |
| 7 | **Stale SOPs produce confidently wrong answers** | the index-trust blindspot: 0.95 faithfulness with a wrong answer | owner + effective date + retirement date on every atomic fact; stale-document probes in the gate |
| 8 | **Trap counts fail silently** | residence time and decay, especially fast-decaying *B. tabaci* wings; trap brand/colour/glue changes invalidate the model [30] | new-catches-per-interval modelling with decay; trap rotation in the SOP; per-trap-type models; biocontrol discrimination as a requirement [31] |
| 9 | **Agronomist trust is lost faster than accuracy is gained** | the agronomists' own κ is below 1.0 on ripeness and de-leaf classes (§8.2), so a system presented as an oracle loses credibility at the first legitimate disagreement | "router, not oracle" positioning; the approval-queue time budget as a tracked KPI; κ reported openly; every answer carries its cited fact |
| 10 | **Platform churn over a 5–10 year service life** | MinIO community edition in maintenance mode [62][63]; managed IoT services withdrawn [64][65] | build on primitives, S3-API-only, managed layers as replaceable adapters; three stores in P1 instead of four |
| 11 | **Sovereign burst compute is a batch lane, not an SLA** | 30-day validity, monthly approval cycle, 5,000 GPU-h per-request auto-approval ceiling [67] | explicit lane split in §11.1: quarterly families on burst, monthly families on Mumbai on-demand; documented fallback on every unapproved request |
| 12 | **Label scarcity** | the central practical risk | frozen DINOv3 trunk + adapters from a few hundred labels [6][7]; SAM 3 proposals (gated on the §11.3 throughput measurement); select-then-auto-label active learning |
| 13 | **Robot as a mechanical virus vector** | tobamoviruses are mechanically transmitted and the particles are highly stable | sterilisation station and tool changer as preconditions; sterilisation cycles and molecular-run controls logged as controls |
| 14 | **Wheeled capture on loose, uneven and film-covered paths is harder than the literature’s rail-borne baseline** | §2.3: standoff varies ±80 mm, the ground is not a height datum, blur is variable, and slip reaches ~10 % on sand | per-frame standoff from depth; fiducial-referenced height only; distance-triggered capture from fused odometry; per-surface-class calibration and model tagging (§8.7); surface-aware turning from the farm map |
| 15 | **Imaging cycle time, not model quality, decides whether every plant is seen often enough** | §2.1: one robot covers ~24 bay-scans/week, so the full-wall cycle runs from ~1.5 operating days at 0.5 ha to ~2.8 weeks at the 6 ha reference, and P2/P3 intervention work consumes the same hours | the gate is stated as a **cycle** against farm area, not as a weekly percentage; two-tier rotation (light sweep of everything + risk-weighted full-wall scans) with stratified sampling so sparse coverage does not bias the farm-level estimate; event interrupts always pre-empt scouting; path-width survey is a P1 deliverable with a stated sensitivity (narrow paths double the cycle); adding a robot is an available lever (§2.1a) |
| 16 | **A single under-specified edge server is a single point of failure for the whole operating loop** | the rule engine, rail, twin and OTA store all live there (§9) | two nodes + witness, per-store RPO/RTO with drills, UPS, documented degraded modes, 2-day on-robot autonomy (§9.3, §9.4) |

### 14.2 Open research and engineering questions

1. **Height-growth tracking in high-wire crops.** No verified result found for a greenhouse high-wire robot; registered multi-day point clouds [13] and per-plant time series [15] support the method but not the setting. **To be answered with our own P1 data, and published.**
2. **Measured mm-level error for tomato stem-diameter estimation.** The published cylinder-fitting error figures were truncated in every retrievable snippet *(unverified)*. Our caliper-calibrated slicing approach [23] gives us a cleaner answer; we intend to report it, which is why ±0.5 mm is a target and not a gate.
3. **Orin latency and the FP16-vs-INT8 question for RF-DETR, SAM 3, DINOv3 and BioCLIP 2.** No vendor-published figures exist, and the INT8 speed-up commonly assumed for this class of part is contradicted by the only benchmark we can cite. P1 benchmarking task.
4. **SAM 3 edge throughput on an L4-class GPU.** Our 5× slowdown assumption has no measured basis and the labelling economics depend on it. P1 benchmark with stated fallbacks (§11.3).
5. **SAM 3, DINOv3 and BioCLIP 2 exact licence terms.** Gates the commercial labelling pipeline and the shared trunk.
6. **Licences for tomatOD, AgriPath-LF16, Pheno4D, TFDD, the corrected trap set and the synthetic capsicum set** — each a potential blocker, and a **licence-clean peduncle-labelled cucumber set is still being sought**.
7. **PlantDoc's licence**, to be confirmed against the repository. If it is `CC-BY-NC-SA-4.0`, as we read it, it is benchmark-only and the disease head is client-data-only — which is what this document already assumes.
8. **A/B atomic OTA with rollback on JetPack 7.2 / Jetson Linux 39.x** *(unverified)*. P1 bring-up spike with two declared fallbacks (§10.3).
9. **Leaf-underside (abaxial) macro access in a 0.8–1.6 m path.** Pose envelope, standoff, leaf support and condensation management. If it is not achievable, the macro tool's allowed claims shrink (§4.1). Flagged to document 01.
10. **Commercial licensing position for the chosen isothermal amplification chemistry**, for use and for offering it as part of a service (§4.4).
11. **Peer-reviewed re-sourcing of tobamovirus lateral-flow performance and cross-reactivity**, to replace the assay-maker promotional figures that this document declines to reprint (§4.4).
12. **GreenLight model-definition format and the provenance of its tomato crop module**, to be confirmed against the repository documentation (§7.2).
13. **Per-plant moving-horizon estimation.** Our design runs MHE per bay cohort with scalar per-plant corrections (§7.1). Whether per-plant MHE is tractable at 150,000 plants is genuinely open and is not promised.
14. **Path-width and surface-class distribution across the client's houses**, which decides capture pattern, per-frame standoff control, turning behaviour and the imaging cycle time (§2.1, §2.2, §2.3).
15. **LoRaWAN aggregate capacity and foil/wall attenuation** in these houses, if the wired bay-node backhaul is not used everywhere (§9.5).
16. **Powdery-mildew temperature-hours index validation** under Indian polyhouse conditions, and local validation of the botrytis index before it drives advice (§4.3).
17. **CGMMV RT-LAMP current assay landscape**, and CMV/TYLCV confirmatory tiers.
18. **Whether a newer serving product is intended to supersede Triton** — to be checked before any 5-year serving commitment [73].
19. **Chlorophyll fluorescence under polyhouse night operation** — does the night shift make dark-adapted measurement practical at scale?
20. **Does per-cut uncertainty actually predict cut quality?** A framework adding Monte-Carlo-dropout spatial uncertainty on the cut point feeding a language model for context-aware pruning decisions exists at preprint grade *(partially unverified)*, and is conceptually identical to our autonomy gate. Validating it on our own data is the most directly valuable piece of research in this programme — because if a per-cut uncertainty number genuinely predicts whether the cut should be made, the L0–L3 ladder stops being a policy and becomes a measurement.

---

## 15 Sources

Every entry below is cited somewhere in the body. This list carries no supplier, vendor, distributor or competitor pages, in line with §0; where a product or technology is named in the text it is named as a technical reference example only.

1. https://docs.ultralytics.com/guides/nvidia-jetson/
2. https://blog.roboflow.com/rf-detr/
3. https://arxiv.org/abs/2511.09554
4. https://ai.meta.com/blog/segment-anything-model-3/
5. https://arxiv.org/abs/2511.16719
6. https://ai.meta.com/blog/dinov3-self-supervised-vision-model/
7. https://arxiv.org/abs/2508.10104
8. https://huggingface.co/imageomics/bioclip-2
9. https://arxiv.org/abs/2505.23883
10. https://github.com/laboroai/LaboroTomato
11. https://github.com/up2metric/tomatOD
12. https://arxiv.org/abs/2607.14934
13. https://www.ipb.uni-bonn.de/data/pheno4d/
14. https://www.phenobench.org
15. http://rs.ipb.uni-bonn.de/data/growliflower/
16. https://arxiv.org/abs/2206.04374
17. https://arxiv.org/pdf/1911.10317v1.pdf
18. https://arxiv.org/pdf/2603.13354
19. https://arxiv.org/html/2403.15306v3
20. https://mdpi.com/2571-5577/8/3/71
21. https://mdpi.com/2076-3417/14/7/2804/htm
22. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9320735/
23. https://arxiv.org/html/2509.12511v1
24. https://plantmethods.biomedcentral.com/articles/10.1186/s13007-023-01031-z
25. https://universe.roboflow.com/testing-ebmvi/cucumber-dataset-eklqo
26. https://data.mendeley.com/datasets/ktfnhjspjn
27. https://nvidia-isaac-ros.github.io/releases/index.html
28. https://docs.nvidia.com/jetson/jps/deepstream/deepstream.html
29. https://doi.org/10.1186/s13007-025-01450-0
30. https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2025.1668795/full
31. https://universe.roboflow.com/project-lrivq/yellow-sticky-traps-bwxut
32. https://doaj.org/article/8a4838d4449e4e1fafc99d8f5aacd840
33. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC10096830/
34. https://www.mdpi.com/1422-0067/26/21/10611
35. https://www.jstage.jst.go.jp/article/kapps/63/0/63_59/_article/-char/en
36. https://ishs.org/ishs-article/893_148/
37. https://ucanr.edu/node/100836
38. https://edepot.wur.nl/720040
39. https://diposit.ub.edu/items/da0df11c-bd49-4878-bc34-6a3a7aa82744
40. https://www.nature.com/articles/s41598-017-04501-2
41. https://kie.apache.org/docs/10.1.x/drools/drools/rule-engine/index.html
42. https://github.com/CacheControl/json-rules-engine
43. https://aims.fao.org/standards/agrovoc/access-agrovoc
44. https://cropontology.org/
45. https://neo4j.com/docs/neo4j-graphrag-python/current/
46. https://pypi.org/project/greenlight
47. https://edepot.wur.nl/520969
48. https://arxiv.org/html/2410.05336v2
49. https://pcse.readthedocs.io/en/stable/
50. https://arxiv.org/pdf/2309.12358
51. https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2026.1864757/full
52. https://edepot.wur.nl/574790
53. https://edepot.wur.nl/700923
54. https://arxiv.org/html/2603.03294v1
55. https://huggingface.co/KissanAI/Dhenu2-In-Llama3.1-8B-Instruct
56. https://docs.ragas.io/en/stable/
57. https://arxiv.org/html/2603.18059v1
58. https://docs.temporal.io/
59. https://arxiv.org/pdf/2605.04785
60. https://github.com/AI4Bharat/IndicTrans2
61. https://analyticsindiamag.com/ai-news-updates/ai4bharat-releases-anudesh-indicasr-rasa-for-indic-language-ai
62. https://blocksandfiles.com/2025/06/19/minio-removes-management-features-from-basic-community-edition-object-storage-code/
63. https://www.infoq.com/news/2025/12/minio-s3-api-alternatives
64. https://techcommunity.microsoft.com/blog/iotblog/azure-iot-central-is-evolving-what-you-need-to-know/4554570
65. https://aws.amazon.com/about-aws/whats-new/2025/05/aws-service-changes
66. https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-ec2-p6-b200-mumbai/
67. https://compute.indiaai.gov.in
68. https://learn.microsoft.com/en-us/azure/iot-hub/iot-hub-devguide-quotas-throttling
69. https://mlflow.org/blog/mlflow-3-launch
70. https://docs.mender.io/
71. https://developer.nvidia.com/EMBEDDED/jetpack
72. https://forums.developer.nvidia.com/t/jetpack-7-2-jetson-software-goes-agentic-with-jetson-linux-39-2/372056
73. https://github.com/triton-inference-server/server
74. https://www.scconline.com/blog/post/2025/12/26/digital-personal-data-protection-rules-2025-key-highlights/
75. https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf
76. https://www.barandbench.com/law-firms/view-point/digital-personal-data-protection-rules-2025-a-practical-roadmap-for-data-fiduciaries-preparing-for-a-new-compliance-era
77. https://docs.aws.amazon.com/greengrass/v2/developerguide/what-is-iot-greengrass.html
78. https://arxiv.org/pdf/2507.05432
79. https://arxiv.org/abs/2410.19869
80. https://docs.ultralytics.com/models/yolo11/
81. https://docs.cvat.ai/
82. https://labelstud.io/guide/
83. https://www.fao.org/agrovoc/machine-use
84. https://huggingface.co/BAAI/bge-m3
85. https://huggingface.co/Qwen/Qwen3-8B
