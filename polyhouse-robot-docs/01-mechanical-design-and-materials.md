# Mechanical Design & Materials — Polyhouse Multi-Tool Robot

## 0 Document control & scope

| Field | Value |
|---|---|
| Document | Mechanical Design & Materials — autonomous multi-tool polyhouse robot |
| Version | **1.0** |
| Date | 30 November 2026 |
| Status | Engineering design document issued for client and internal review. Not a release-to-manufacture package. |
| Subsystem scope | The mobile platform's mechanical content: design requirements, precedent analysis, mobility subsystem (wheels, hub-motor integration, tyres, terramechanics, turning, clearance, bumpers, recovery and dock interface), chassis structure, mass and stability, vertical axis, tool-rack mechanics, materials and finishes, sealing and washdown design, fabrication and tolerances, wear, service and verification. |
| Explicitly out of scope | Motor drives, power electronics, batteries, sensors and cameras as electrical items (document 02); perception, AI and cloud (document 03); the commercial case, phasing and contractual structure (document 00, Sections 10–11). |
| Design authority for numbers | Document 00, **Section 3** (platform), **Section 4** (manipulation) and **Section 5** (sensing). Where this document deviates from a figure in document 00, the deviation is stated inline on the line it occurs, with the reason. |
| Related documents | **00** — Polyhouse Robot Technical Proposal (master; §3 platform, §4 manipulation, §5 sensing, §9 safety and reliability). **02** — Electronics, Motors, Sensors, Cameras & Power. **03** — AI, Knowledge Base, Cloud & Training. |
| Binding platform decision | Tyre-based **four-wheel-drive skid-steer base on four BLDC hub motors**, driving the farm's own floor, **no rail, track or guideway in any phase**, and **one robot specified to serve a whole farm**. Multiple robots are a throughput option, never an architectural requirement. |
| Units and conventions | SI. Masses are kilograms as-built including fasteners and finish. "Gross" = kerb + payload. Ground pressure is nominal mean contact pressure, not peak. Angles from the horizontal unless stated. Tolerances to ISO 2768-mK unless a drawing says otherwise. |

**What this document will and will not assert.** Every figure below is one of three things, and it is labelled: a **derived** number with its arithmetic shown; a **specified** number that becomes a drawing or procurement requirement; or an **estimate** that a named test closes. Terramechanics figures are the weakest class — they rest on literature coefficients for generic dry sand, and the farm's own floor is the only authority on them. The platform's single largest open mechanical risk is not the robot: it is **how soft the client's floor actually is**, and §1 (MR-13) and §3.6 state what measurement closes it.

---

## 1 Design requirements

Requirements are numbered **MR-nn** and are traceable to document 00. Each carries a verification method, because a requirement with no test is an opinion. "[SURVEY]" marks a value that the Phase 0 site survey sets; "[PROTO]" marks one the Phase 2 prototype closes.

### 1.1 Environment

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| MR-01 | Ambient air temperature, operating | **12 to 50 °C** (Indian polyhouse canopy-top commonly 42–50 °C at midday under film) | 00 §3.1. Verify by damp-heat and high-temperature soak, full assembly |
| MR-02 | Relative humidity, operating | **60–95 % RH, condensing**, with overhead drip and free water on all surfaces | 00 §3.1. Verify by condensation cycling test, 20 cycles |
| MR-03 | Chemical exposure | Fogged pesticides, vapourised sulphur, sodium hypochlorite 1–2 % available chlorine, potassium peroxymonosulfate 1–2 % w/v, quats, alcohols, fertigation salts (NO₃⁻, SO₄²⁻, Cl⁻), cocopeat dust | 00 §3.7, §3.8. Verify by 500 h immersion/spray coupon test per material zone |
| MR-04 | Particulate | Cocopeat dust and fibre, sand, murram fines; abrasive and hygroscopic | Verify by IEC 60529 dust test on all enclosures, plus a 200 h abrasion run on wear surfaces |
| MR-05 | Washdown | Daily low-pressure rinse **< 2 bar** plus wipe, machine level. Wheels, wheel arches, underbody and stabiliser legs rinsed daily at ≤ 2 bar. **No high-pressure washing anywhere on the arms.** | 00 §3.7 |
| MR-06 | Ingress, by zone | Hub-motor and wheel-bearing assemblies **IP65 minimum, IP66 target at shaft seal and cable gland**; stabiliser-leg jacks IP66 with bellows or scraper; mast and lift housings IP66; electronics enclosure IP66; plant-contacting actuator housings **IP66/IP67 dual-marked** | 00 §3.7. Note on semantics: under IEC 60529 the second characteristic numeral is hierarchical only to 6 — IP66 implies IP61–IP65, but **IP67 does not imply IP65 or IP66**. Our failure modes are jets and condensation, not immersion, so anything quoted at IP67 is dual-marked IP66/IP67 and tested to both regimes |
| MR-07 | Pressure equalisation | Every sealed rotating or heat-cycled assembly (hub motors, leg jacks, mast housings, enclosures) carries a **vented hydrophobic membrane** rated to the enclosure's IP class | Derived. A sealed box that heats to 60 °C and is then rinsed with 25 °C water develops roughly −10 kPa internal pressure and draws water past its own seals; the breather, not the seal, is what prevents this. Verify by thermal-shock-plus-spray test |

### 1.2 Surfaces and site

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| MR-08 | Driveable surfaces, all of them | Loose dry sand; graded/cultivated soil; gravel and murram; **tarpaulin, plastic mulch film and woven ground cover**; bare concrete; loose cocopeat dust and spill; wet patches and standing water to 40 mm | 00 §3.1, §3.3. Verify by the per-surface traction and damage trial, [PROTO] |
| MR-09 | Surface damage | **No tearing, cutting, bunching or permanent creasing of film or ground cover**; no rut deeper than **15 mm** on soil or sand after 20 passes on the same line; no marking of concrete | Derived from 00 §3.10's monthly rut-and-film photographic report. Verify by the same measurement |
| MR-10 | Mean ground pressure | **≤ 50 kPa** target at gross mass in the surface's working tyre pressure | 00 §3.1 target; §3.3 table. Verify by measured contact-patch imprint at load |
| MR-11 | Floor obstructions crossed without site work | Drip laterals 16–20 mm; lay-flat and garden hose 25–40 mm; film folds and overlaps to 60 mm; steps and sills ≤ 40 mm | 00 §3.4. Verify by obstacle-crossing rig, 500 crossings each |
| MR-12 | Site preparation permitted | Dock pad and power point (1 per farm); row-head and row-end marker plates; plant-ID tags; ramped hose-crossing protectors at fixed crossings; cover plates where a floor gap exceeds 70 mm or a step exceeds 40 mm; **light levelling or compaction of the main path only, by exception, metres not hectares**; a hard turning zone at row heads where one does not exist | 00 §3.10. **No rail, no row-mouth hardware, no transfer infrastructure in any phase** |
| MR-13 | Floor flatness and softness | Expect **± 30–60 mm over 3 m** on soil and sand, soft spots at drip leaks and shade edges. The design assumes a floor that a 230–370 kg low-ground-pressure vehicle can traverse | 00 §3.1 [SURVEY]. **Closed by hand-penetrometer cone-index readings and a loaded-trolley push test on the softest block** — the single most decision-relevant survey item |
| MR-14 | Slope | 0–4 % designed in-row and on paths; up to **8–10 %** at ramps and block thresholds | 00 §3.1 [SURVEY] |

### 1.3 Envelope

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| MR-15 | Clear path width, narrowest point in mature crop | **0.75–0.90 m** [SURVEY]. Below 0.70 m clear, the row is non-deployable for the standard body | 00 §3.1, §3.4 |
| MR-16 | Overall width over tyres | **665 mm** standard (wheel track 540 mm + 125 mm tyre section). Narrow variant **615 mm** on 10-inch wheels. Wide-track variant 745 mm, offered only where the narrowest surveyed path is ≥ 0.95 m | 00 §3.4, derived there from 800 − 2 × 60 mm crop encroachment − 2 × 25 mm tracking allowance = 630 mm ideal; 665 mm is 35 mm over that ideal and is accepted with low-friction side guards |
| MR-17 | Overall length | **1,200 mm** | 00 §3.4 |
| MR-18 | **Wheelbase** | **870 mm** (band 820–900 mm) | **Declared deviation from 00 §3.7's 1.2 m wheelbase**: a four-wheel skid-steer cannot execute a zero-radius pivot unless its wheelbase is no greater than its track, and the track is capped at 540 mm by MR-15 — the arithmetic is in §3.8, and shortening the wheelbase inside the unchanged 1,200 mm length is the only free improvement available |
| MR-19 | Ground clearance | **100 mm nominal** under the floor pan; **85 mm** at the lowest fixed point (stowed stabiliser foot). Approach and departure ≥ 16°; **breakover ≥ 22°** | 00 §3.4. Breakover improves from the 00 figure as a consequence of MR-18 (2·atan(85/435) = 22.1° versus 2·atan(85/600) = 16.1°) |
| MR-20 | Stowed transit height | **≤ 1.58 m** standard (stack-up 1,525 mm). Tall-mast variant **1.95 m**, deployable only where surveyed door and sill clearance allows | 00 §3.4 [SURVEY] |
| MR-21 | Working height band at the tool | **0.25–3.25 m** standard; 0.25–4.00 m tall-mast variant | 00 §3.4 |
| MR-22 | Arm reach | 0.80–1.00 m radius, one arm on the mast carriage, the second (where fitted) on a fixed low mount at 0.55 m shoulder height | 00 §3.4, §4.3 |
| MR-23 | Turning space required | **No zero-radius pivot is assumed anywhere.** Minimum sustainable turn radius **1.0 m** absolute, **1.5 m** for design margin; where neither is available the manoeuvre is a 3–5 segment multi-point turn in a ≥ 1.5 m × 2.4 m clear area | §3.8 of this document, which revises 00 §3.3's pivot rule on friction grounds |

### 1.4 Loads and mass

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| MR-24 | Gross design mass, scouting configuration (P1, one arm) | **230 kg** (kerb 219 kg + 11 kg payload) | 00 §3.4 |
| MR-25 | Gross design mass, work configuration (P2, two arms) | **370 kg** (kerb 346 kg + 24 kg payload). This exceeds the 180–250 kg target envelope and the reason is stated in 00 §3.4: two collaborative arms plus control boxes are 87 kg on their own | 00 §3.4 — carried here unchanged, because every ground-pressure, traction, brake and tip-over number in this document is computed at 370 kg |
| MR-26 | Static load per wheel | **564 N** (P1), **908 N** (P2), nominal even distribution | Derived from MR-24/25 ÷ 4 |
| MR-27 | Dynamic wheel load factor | **2.5 ×** static for structural and bearing sizing (obstacle strike at speed with one wheel momentarily carrying a diagonal share) | Specified. Verify by strain-gauged wheel-module obstacle run, [PROTO] |
| MR-28 | Moving mass on the mast carriage | **56.5 kg** (554 N) worst case: arm 33.5 kg + mount and carriage adapter 8 kg + changer master and one tool 3.5 kg + camera/light cluster and wiring 2.5 kg + moving cable-track portion 4 kg + 5 kg at the tool | 00 §3.4 |
| MR-29 | Worst-case wrist load | **3.55 kg at 165 mm CoG offset, 6.3 N·m dynamic** (truss harvester carrying a full truss) | 00 §4.4 |
| MR-30 | Recovery and lifting provisions | Recovery eyes at both ends, **15 kN proof load each**, usable at up to 30° off-axis; four lifting points for a 4-point sling at gross mass; jacking pads at each wheel arch | §3.11 of this document; derived from a sunk-to-the-axle extraction force of order 1.0 × gross weight (3.63 kN) with a 4 × design factor |

### 1.5 Speeds, gradeability and duty

| ID | Requirement | Value | Source / verification |
|---|---|---|---|
| MR-31 | Transit speed, main path | **0.8–1.0 m/s** | 00 §3.2 |
| MR-32 | In-row imaging speed | **0.2–0.4 m/s** | 00 §3.2 |
| MR-33 | Manoeuvring and obstacle crossing | **≤ 0.3 m/s**; creep 0.1 m/s | 00 §3.2 |
| MR-34 | Gradeability | **≥ 8–10 % laden**, 12 % unladen on short ramps | 00 §3.2. Verify on a calibrated ramp at gross mass on each surface class |
| MR-35 | Continuous wheel torque | **≥ 55 N·m at the rim, measured at ≤ 30 rpm rim speed** | **Tightened from 00 §3.2's "500–750 W continuous, ≥55 N·m"**: at 0.3 m/s a 330 mm wheel turns at 17 rpm, so an outer-rotor hub motor has essentially no cooling airflow and a nameplate rating quoted at road speed does not apply. Reason and arithmetic in §3.3 |
| MR-36 | Service and holding brake | Regenerative/electromagnetic service braking on all four wheels; **spring-applied, electrically released holding brake on all four, 25 N·m each (100 N·m total, 1.65 × the 60 N·m gravity demand on a 10 % slope)** | 00 §3.7 |
| MR-37 | Stopping distance | In-row at 0.3 m/s: ≤ 150 mm total including a 150 ms reaction allowance. Path at 1.0 m/s: ≤ 600 mm. Deceleration **capped at 1.5 m/s² by stability, not friction** | 00 §3.7 |
| MR-38 | Productive duty | **≈ 15.5 productive hours per 24 h** with one pack and one dock; ≈ 19.5 h with hot-swap packs; ≈ 12.5 h on a hot-season derated day. One robot serves a whole farm | 00 §3.6, §3.9 |
| MR-39 | Mechanism cycle counts, per 24 h at the MR-38 duty | Stabiliser-leg cycles ≈ 150; mast strokes ≈ 1,500 (overwhelmingly short repositioning moves, not full strokes); row-head manoeuvres ≈ 62 on a 1 ha farm of 100 m rows; tool changes per 00 §4.6 | 00 §3.6, §3.9, §3.10. Full-stroke and partial-stroke mast counts are separated because they size different parts |
| MR-40 | Platform service life | **5 years / ≈ 25,500 robot-hours** (15.5 h/day × 330 days × 5) before major refurbishment; structure and chassis to survive the full life with no scheduled replacement | 00 §3.10 |
| MR-41 | Field maintainability | MTTR **≤ 2 h on site** for a field-replaceable module (**wheel module**, drive, leg jack, camera head, tool); ≤ 24 h for a mast or pack. A wheel module is **four bolts and one connector**, changeable by one trained client technician | 00 §3.10 |
| MR-42 | Wear-item life | Tyres 1,500–2,500 h or 2 seasons; hub-motor bearings and shaft seals 4,000–6,000 h (seals inspected quarterly); holding brakes 500,000 applications; leg jacks and pads 150,000 cycles; suspension bushes 3,000 h; dock contacts 2,000 mating cycles | 00 §3.10 |

### 1.6 What these requirements make hard, said plainly

Three requirements fight each other and the fight is the design:

1. **MR-15 (0.8 m path) versus MR-23 (turning)**. The path caps the track at 540 mm. A four-wheel skid-steer needs its wheelbase to be no greater than its track to pivot on friction. A 1,200 mm-long machine cannot satisfy both, so the pivot turn is deleted from the design rather than assumed (§3.8).
2. **MR-10 (≤ 50 kPa) versus MR-25 (370 kg)**. At 908 N per wheel the 125 mm tyre reaches 50 kPa only below about 0.50 bar, and at 0.35 bar it is deflecting 33 mm — a tenth of its own diameter. The two-arm configuration therefore needs the wider tyre on soft floors, which is already a declared consequence in 00 §3.4 and is quantified in §3.5–§3.6.
3. **MR-09 (no film damage) versus biosecurity self-cleaning tread** (00 §3.8). Film safety wants a closed, radiused, low-void tread; debris shedding wants open voids. The resolution is a shallow radiused tread plus a brush bar at the dock doing the actual cleaning, stated in §3.6 rather than left as a contradiction.

---

## 2 Lessons from existing greenhouse and field robots

The honest summary of the state of the art: greenhouse crop-work robots are **commercially real but narrow**, and nearly all of the production ones inherited their mobility from pipe rail, which this project does not have. A November 2025 review of the field puts it bluntly — the sector is moving "from single-function automation towards system-level intelligent integration", but "most solutions remain vertically integrated and address only a single operational function", and it names *seamless navigation between open space and constrained traversal* as an underexplored gap ([Agronomy review, 2025](https://www.mdpi.com/2073-4395/15/11/2498)). The standard locomotion taxonomy for greenhouse vehicles is **crawler / wheel / rail**, and the reviews are explicit that rail "reduces the navigation difficulty" by putting the guidance route into the infrastructure, at the price of strict range limitation ([Bagagiolo et al., *Sustainability* 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC8960995)). That sentence is the whole trade this project has taken the other side of.

| Robot (technical reference example) | Mobility architecture | What worked | What failed or constrained it | Lesson for this design |
|---|---|---|---|---|
| **Priva Kompano Deleaf-Line** | Runs **on the house's existing tube rails** in-row, on its own wheels between rows, following hallways and floorplans | 425 kg, 1.91 m long, single telescopic arm, stereo camera quoted at 1 mm depth accuracy, 5 kWh for 14–20 h endurance, ~1 leaf per 7 s, >85 % effectiveness at 1 ha/week, 0.75–1.0 ha per robot; first robot marketed as safe to co-exist with workers in-row ([Future Farming](https://www.futurefarming.com/tech-in-focus/field-robots/priva-kompano-worlds-first-leaf-cutting-robot), [HortiDaily](https://hortidaily.com/article/9355993/market-introduction-for-tomato-leaf-cutting-robot-kompano), [GreenTech](https://www.greentech.nl/news/robotics-ai/priva-introduced-kompano-the-worlds-first-fully-automated-leaf-cutting-robot-for-tomato-crops)) | Travel speed "rarely above 1 km/h" (≈ 0.28 m/s) while working; **charging was manual at launch**, visibly constraining the duty cycle to about 10 paths a day; single-function (leaf cutting only) | Two hard lessons. (a) **425 kg at 1.91 m for a single-arm de-leafer is the realistic mass floor**, not a target — it makes 00 §3.4's 370 kg two-arm figure look optimistic rather than heavy, and is why this document keeps a contingency line in the mass budget (§4 onward). (b) **Autonomous docking is not a convenience**; a shipped machine with manual charging is the clearest available evidence of what its absence takes out of the duty cycle |
| **Four Growers GR-100 / GR-200** | Rides the house's existing irrigation/pipe rails "like a train on tracks" | 43 kg/h, peak 2.79 s per tomato, 98 % ripe-pick precision; **vacuum pick with tube transport to a crate** so the arm never carries fruit; a trailed packing cart with **safety state carried across the coupling** on one industrial controller and a safety fieldbus, electronics on the robot backplate with no external cabinet ([Beckhoff case study](https://www.beckhoff.com/en-en/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)) | Entirely dependent on the rail being there, level and clean | **The control and safety packaging is the transferable part**, not the mobility: a single controller, a safety fieldbus, no external cabinet, and safety state that survives a mechanical coupling. The trailed-cart precedent also matters for any future crate or tool trailer on a wheeled base |
| **HortiKey / Berg Plantalyzer** | Autonomous on a rail AGV platform, **selected specifically because the trolley's position is always known** | 6 cameras in 3 stereo pairs, imaging at three heights, 4-week crop forecast; first small production series ([WUR](https://www.wur.nl/en/project/Plantalyzer-tomato-monitoring-robot-for-harvesting-forecast.htm), [HortiDaily](https://www.hortidaily.com/article/9258367/plantalyzer-crop-estimate-robots-now-ripe-for-duty)) | Four years from prototype to a series of five units | **Localisation accuracy, not locomotion, was the platform selection criterion.** Deleting the rail transfers that burden to sensing — which is exactly how 00 §3.5 frames it, and it is the largest risk this architecture accepts. A measurement protocol for *reliable sampling* beats imaging everything |
| **MetoMotion GRoW** | AGV with LiDAR safety sensing and a standalone safety controller, designed so growers change nothing about their infrastructure | Two arms picking **both sides of the row**; independent 2025 validation harvested up to ~90 % of trusses meeting pre-set crop criteria; repurposed for pruning, pollination, de-leafing and analytics ([Ridder](https://ridder.com/harvesting-robot), [WUR NPPL-R validation](https://research.wur.nl/en/publications/nppl-r-validatieonderzoek-grow-tomaten-oogstrobot/), [CORDIS](https://cordis.europa.eu/project/id/827511)) | Success was **strongly dependent on crop structure and cultivation setup**, and the robot still required operator supervision | Bidirectional dual-arm work is validated as an architecture. The mechanical consequence for us is that **crop training and row geometry are client-side preconditions**, and the dual-arm mass penalty (00 §3.4) buys task coverage, not autonomy |
| **ecoation OKO** | **Bolt-on module to the pipe-rail cart the workers already drive** — human-driven, not autonomous | Per-m² climate maps at bottom and top of canopy, fruit load, yield estimates, pest and mildew detection ([HortiDaily](https://hortidaily.com/article/9032268/lift-cart-collects-data-while-crop-work-is-done)) | No autonomy at all; depends on a human doing the driving | The commercially successful first product in this sector **was not a robot**. For mechanical design the lesson is narrower but real: **the sensing head should be a self-contained, separately mountable module with its own frame, seals and interface**, not a set of brackets welded into the chassis — because it is the part most likely to be sold, retrofitted or revised first |
| **ecoation ROYA** | OKO sensing suite on an autonomous commercial trolley base, a sensing company plus an established platform maker ([HortiDaily](https://www.hortidaily.com/article/9549172/automatic-crop-registration-and-auto-scouting-added-to-oko)) | First commercial unit released | — | **A sensing payload and a mobile base are separable products, and the integration is where the value sits.** This is why §3 specifies hub-motor *modules* with a bolted, dowelled, four-bolt interface rather than a bespoke drivetrain |
| **Arugga Polly / Polly+** | Runs on tracks on the most advanced farms; **now also offered on a fully autonomous base**, placed in the first row by an operator, integrating "without requiring significant modifications to the physical layout" | 1 ha per robot, 300 plants/h, 1 operator to up to 20 robots, deployed across five countries since 2021; **non-contact air-pulse** effector, nothing touches the flower ([NVIDIA](https://blogs.nvidia.com/blog/arugga-tomato-pollinator-bumblebees), [FAO AgriTech Observatory](https://agritechobservatory.review.fao.org/en/polly)) | Single function | Evidence that a **railless base integrating into an unmodified house is commercially shippable** — the closest thing to a precedent for this project's premise |
| **Saga Robotics Thorvald 3.0** | **Wheeled, not rail**, modular frame with swappable drive/steer modules; a low/narrow greenhouse configuration and a tall phenotyping configuration off the same frame | 40 mm aluminium tube frame with the wiring run **inside the tubes**, reconfigurable width 0.6–2.0 m with hand tools, ~200 kg at 250 kg payload class, 8 motors in the four-steer/four-drive generation, low ground pressure, peer-reviewed as operating in open environments and on rails using only a modest commodity sensor set ([Saga](https://www.sagarobotics.com/thorvald-platform), [Grimstad et al., *Robotics* 2017](https://doaj.org/article/db27fc167a354ed4b8eade3738d996f7), [NMBU](https://www.nmbu.no/en/research/thorvald-agricultural-robot), [Develop3D](https://develop3d.com/cad/saga-robotics-fields-of-the-future/)); >150 units in the 2025 season | Specs are configuration-dependent and the maker says so; adding suspension costs +240 mm of length; the frame is **low and wide with payloads hung from an arch** — the opposite centre-of-gravity strategy to a 4 m mast | **The single most relevant precedent.** Three things are adopted directly: a **bolted modular frame with swappable drive modules**, **cables routed inside structural tube** rather than in external trays, and **module-level reconfigurability** as the answer to "every Indian polyhouse is different". The warning is equally direct: Thorvald is deliberately low and wide because that is what a wheeled base wants, and our mast fights that — which is why stabiliser legs are not optional |
| **Purpose-built railless greenhouse platform (reference class: autonomous platform for houses without heating-pipe rails)** | Large wheels, image processing and sensors, navigating under the crop gutters day and night including in complete darkness; deliberately as compact and low as possible so applications mount on top | Two published field fixes are directly useful: **a large swivel wheel was replaced by a steered wheel for precision**, and **a scraper was added to keep dirt off the steering wheels**; weight distribution and steering behaviour were the development focus for accuracy on uneven, wet ground. Dimensions and payload are not published, so this entry rests on **unverified** public release information and carries no citation | — | Three design rules taken wholesale: **(a) castoring is the enemy of precision** — every uncommanded degree of freedom in the undercarriage is positional error you then have to measure out again, which is why §3.4 rejects castors and §3.9 rejects an unlocked suspension during work; **(b) every wheel gets a scraper**; **(c) an established rail-trolley maker concluded that railless needs a different chassis, wheels and drive — not a rail trolley with the wheels changed** |
| **Rail-guided mobility as a class (Dutch glasshouse practice)** | Flanged wheels running on the house's heating pipes, with a transfer onto the concrete head path | Positive mechanical guidance, published per-wheel load tables and tilt tolerances, and no wheel load on the growing zone | **None of it transfers to this project.** It presupposes heating pipes the client's houses do not have, a rail tilt tolerance of a couple of degrees held over 40–100 m of row, a prepared footing of defined cone resistance under every support on soil paths, and an autonomous mechanical transfer at every row mouth | **Why rail mobility is not pursued, in one place.** (i) *The infrastructure does not exist* — Indian naturally-ventilated polyhouses have no heating pipes, so rail would be wholly new infrastructure along every running metre of every row (of order 6,250 m per hectare at 1.6 m row pitch), levelled to a couple of degrees. (ii) *The ground it needs is the ground we do not have* — the cone-resistance requirement under every support on soft soil paths is a continuous-footing job, which is precisely the site preparation MR-12 forbids. (iii) *The hard part was never the rail* — it is autonomous re-entry from the head path onto a specific pipe pair over a ~150 mm step with dirt on the pipes; the published research is at ~4 cm lateral accuracy with vision servoing ([*Agronomy* rail-centre detection](https://www.mdpi.com/2073-4395/15/10/2380), [RAAD 2023 concrete-to-pipe transfer](https://link.springer.com/chapter/10.1007/978-3-031-32606-6_46)). Choosing wheels deletes that mechanism entirely — a real simplification, honestly bought by moving the whole burden onto sensing. **What is kept from that world is its discipline, not its hardware**: load tables per wheel, published tolerances, and mechanical geometry absorbing the last few centimetres rather than software chasing millimetres (§3.12.1). Rail is recorded here and in §3.2's trade-off only as a rejected option; it appears in no phase of this design |
| **Low vehicles working under benches and gutters** | Battery, semi-autonomous, built as low as the crop space allows | Demonstrates how low a crop-space vehicle can be built | Infrastructure-bound, and therefore not a mobility precedent here | Confirms that **the gutter underside at 0.50–0.90 m (MR-15/00 §3.1) is a workable headroom budget** for a low chassis plus a retracted mast, which is what sets the 1.58 m stowed height |
| **Indian field rovers** (reference examples: small autonomous inter-row rovers for spraying, weeding and material handling; greenhouse automation integrators) | Wheeled, outdoor, inter-row | Confirms the **naturally-ventilated-polyhouse-dominant installed base** this design targets, and that wheeled inter-row rovers are being built and serviced in India ([AgMove Robotics](https://yourstory.com/2026/08/agmove-robotics-farm-rovers), [4Climate](https://yourstory.com/2025/11/gujarat-startup-4climate-automating-india-indoor-farms)) | No Indian precedent was found for an in-row multi-tool polyhouse robot — the mechanical precedent base for *this* machine is thin, and that is itself a finding | Serviceability must be designed for an Indian field-service model: A4 fasteners and metric hardware throughout, no proprietary tools, modules a Level-1 technician can swap, and **no dependency on a single robot vendor's continued existence** — an argument for commodity subsystems and an open interface layer that extends to the mechanical interfaces, not just the software ones ([on farms rarely relying on a single supplier](https://www.freshplaza.com/north-america/article/9798748/interoperability-is-important-because-farms-rarely-rely-on-a-single-supplier/)) |

### 2.1 The five mechanical lessons that actually change this design

1. **Dirt and water kill the mechanisms, not the algorithms.** Every documented field fix in the precedent set is mechanical: a scraper, a self-shedding guide profile, lifting wheels reclassified as consumables, a steered wheel replacing a castor. Consequence here: scrapers on all four wheels, a sealed self-draining underbody pan, vented membranes on every sealed assembly (MR-07), and wear parts that are inspectable and replaceable with hand tools.
2. **Castoring is the enemy of precision.** Consequence: no castors, no unlocked compliance during work, and a suspension that is **positively locked out with proof switches** before the stabiliser legs take load.
3. **Mass only ever grows, and 425 kg for a single-arm machine is the precedent.** Consequence: the mass budget carries an explicit contingency line, and the ground-pressure, brake and tip-over cases are each re-checked at the contingency mass, not at the nominal.
4. **Schedules in this sector slip in years.** Consequence for mechanical design: nothing bespoke where a commodity module exists, and the prototype's purpose is to close the four named estimates (floor softness, film damage, low-speed hub-motor thermals, rolling-radius stability) rather than to look finished.
5. **A wheeled base wants to be low and wide; our mast wants it tall.** Consequence: the platform drives with the mast below 1.5 m and works above it only on deployed, levelled, load-sensed stabiliser legs — an interlock, not a guideline. The runtime stability criterion is the **force–angle margin**, which is cheap to compute, has a direct geometric meaning, is explicitly sensitive to centre-of-gravity height (our dominant variable), and has a published precedent as an online tip-over guardrail on a mobile manipulator (Papadopoulos and Rey, *Vehicle System Dynamics* 33(1), 2000 — the force–angle tip-over stability margin for mobile manipulators; no public URL is carried in this document's source set). The numbers are carried in the chassis and stability sections that follow (§4 onward).

---

## 3 Mobility subsystem — wheeled 4WD skid-steer on BLDC hub motors

This is the section the whole machine stands on. It has to show six things: that the vehicle **moves** on every surface in MR-08, that it does not **damage** them (MR-09), that the drive hardware **survives** the duty (MR-35, MR-42), that it can **turn** in the space available (MR-23), that it can **cross** the floor obstructions in MR-11 and get **recovered** when it cannot, and that it can **dock** without a guideway.

### 3.1 Architecture, defined once

**Four driven wheels, one industrial outer-rotor in-wheel BLDC motor per wheel, skid-steer differential control, no mechanical transmission of any kind.** No gearboxes, no chains, no differentials, no exposed couplings to seal against cocopeat dust and hypochlorite, and four independent torque sources under software control — which is the only reason per-wheel slip control and torque vectoring (00 §3.3) are possible at all.

```mermaid
flowchart LR
  A[Dock: V-funnel, wheel-wash arch] -->|path mode 0.8-1.0 m/s| B[Main path / head-house]
  B -->|row lease + occupancy clear| C[Row head: marker fix, surface tag read]
  C -->|align heading, enter straight| D[In-row 0.2-0.4 m/s, row-following]
  D -->|station: brakes, suspension lock, legs down, level| E[High work on legs]
  E -->|legs up, lock released| D
  D -->|row end| F[Reverse-out, or multi-point turn in a tagged hard zone]
  F --> B
  B -->|SoC threshold or job done| A
```

### 3.2 Options trade-off

The trade is reproduced from 00 §3.2 and extended with the mechanical consequence of each option, because that is what this document is for.

| Option | Mechanical content | Mechanical strengths | Mechanical costs and failure modes | Verdict |
|---|---|---|---|---|
| **A. Rail-guided trolley** | Flanged bogies plus the rail itself, with a lifting-wheel mechanism to transfer between the rail and the head path | Positive mechanical capture sets the tip-over axes instead of the wheelbase; no wheel load on the growing zone; immune to mud and ruts. It is genuine engineering practice in Dutch glasshouses | Requires rail infrastructure the client's houses do not have, held to a tight tilt tolerance over the whole row length and footed on prepared ground along every running metre; adds three independent ground interfaces to seal, scrape and keep in registration; needs an autonomous transfer mechanism at every row mouth | **Rejected** on feasibility and site-work grounds, per §2 and the binding platform decision. Not revisited in any phase |
| **B. Rubber-tracked crawler** | Two track assemblies, idlers, tensioners, sprockets, rollers | Lowest ground pressure and best flotation on loose sand; long footprint is stable fore-and-aft | **A track scrubs sideways through its entire contact length in any turn** — the most reliable way to tear film and churn sand into ruts; high rolling resistance and squeal on concrete; de-tracking on cocopeat and slab edges; roughly an order of magnitude more wear parts than four wheels and no module-swap story | **Rejected.** MR-09 is incompatible with a track |
| **C. 4WD skid-steer on wide low-pressure tyres, 4 BLDC hub motors** | Four identical wheel modules, one suspension articulation, four holding brakes, four scrapers | Lowest part count of any driven option; four-bolt module swap; no transmission to seal; the pressure knob gives direct control of ground pressure and flotation; cables and seals are the only wear interfaces | Skid-steer scrub on film and in sand; **no pivot turn available at this body shape (§3.8)**; low-speed hub-motor thermals (§3.3); rolling radius varies with pressure and load, which is an odometry error source before it is a mobility one (§3.6); the holding brake sees full wheel torque because there is no reduction | **Recommended and binding** |
| **D. 4-wheel independent steer (4WS) on the same wheel modules** | Option C plus four steering actuators, bearings, encoders and limit proofs | **Removes the skid-steer turning problem entirely** — the only option that genuinely does; allows crab-walk lateral alignment at the dock and at row mouths; eliminates film scrub in turns rather than mitigating it; reduces turning torque demand by roughly the factor computed in §3.8 | Four steering actuators and four more encoders are four more sealed, washed, dust-laden mechanisms and four more failure modes; wider body at the wheel arches, which fights MR-16; adds uncommanded compliance at four joints unless the actuators are stiff and proofed — and §2's second lesson applies to any compliance, not just castors | **Deferred, not rejected, and the recommended first upgrade.** §3.8 quantifies what it buys: the turning constraint is a geometry constraint that steering removes and that no amount of torque fixes. Offered as a Phase 3 variant on the same chassis and the same wheel modules once the pilot's measured film-damage and turn-time data justify the four extra mechanisms |
| **E. Overhead gantry or cable robot** | Rails or cables on the house structure | Millimetre repeatability | Load path through a 30–50 kg/m² polyhouse structure | **Rejected** |

### 3.3 Hub-motor mechanical integration

The hub motor is the part of this design with the least applicable precedent, because the entire commodity supply of outer-rotor in-wheel BLDC motors is engineered for personal mobility at road speed. Our duty is the opposite: **high torque at 15–30 rpm, washed daily, in a condensing atmosphere, with chlorides**.

#### 3.3.1 The low-speed thermal problem, stated with numbers

At the in-row speed of MR-32 a 330 mm wheel turns at

> n = v / (π·D) × 60 = 0.3 / (π × 0.330) × 60 = **17.4 rpm**

and at the transit speed of MR-31, 58 rpm. An outer-rotor hub motor is cooled by its own rim surface moving through air; at 17 rpm the rim's surface speed is 0.3 m/s and forced convection has effectively collapsed to natural convection. Taking a representative drop in surface coefficient from roughly 25 W/m²K at road speed to roughly 8 W/m²K at 0.3 m/s, dissipation capacity falls by about 3×; since copper loss scales with the square of current and torque scales with current, **the continuous torque capability at 17 rpm is of order 1/√3 ≈ 0.58 of the road-speed nameplate**. A motor whose datasheet promises 55 N·m continuous at 300 rpm is therefore a ~32 N·m motor in our duty — against the 39 N·m per wheel that 00 §3.3's worst-case sand-plus-10 %-grade start demands.

Three things close this, and all three are specified:

1. **Requirement restated as a measured quantity (MR-35).** The procurement acceptance test is a **dynamometer run at 20 rpm to thermal equilibrium**, with the winding temperature held below the insulation class limit, reporting the torque achieved. Nameplate power is not accepted as evidence. A motor sized at roughly **90–110 N·m nameplate continuous** is expected to deliver the required ≥ 55 N·m at 20 rpm.
2. **The worst case is a transient, and is budgeted as one.** A potted outer-rotor stator has a winding thermal time constant of order 10–20 minutes. The 39 N·m sand-and-grade demand occurs on ramps and block thresholds measured in metres, i.e. 20–40 s of motion. The thermal budget is therefore written as an **I²t allowance**: a continuous rating of ≥ 55 N·m measured at 20 rpm, inside which the 39 N·m sand-and-grade demand sits indefinitely, plus a 2× overload (110 N·m) permitted for 60 s and followed by a 10-minute recovery at ≤ 20 N·m. The drive enforces it from telemetered winding temperature.
3. **Derate-and-report, not derate-and-hide.** Winding temperature is telemetered per wheel; the drive derates above 100 °C and, per 00 §3.6, a recurring derate is reported as a maintenance event with the location, so a chronically soft or steep segment becomes a site-preparation item rather than a silent loss of torque.

*Declared deviation, in one line:* MR-35 tightens 00 §3.2's "4 × 500–750 W continuous, ≥ 55 N·m" to "**≥ 55 N·m continuous measured at ≤ 30 rpm rim speed**", because at in-row speeds these motors have no cooling airflow and a road-speed nameplate overstates them by roughly 1.7×.

#### 3.3.2 Sealing

The hub motor is simultaneously the most exposed, most heat-cycled and most frequently rinsed assembly on the machine, and it has a rotating seal. The specification is therefore layered rather than a single IP number:

| Element | Specification | Reason |
|---|---|---|
| Primary rotating seal | **Double lip seal, FKM, spring-energised, running on a hard-chromed or stainless seal land** with a defined surface finish of Ra ≤ 0.4 µm | A lip seal fails from land wear and from abrasive ingress at the lip, not from pressure. Cocopeat fibre and sand are both present |
| Pre-seal | **Non-contacting labyrinth or slinger** outboard of the lip seal, with a drain slot at the bottom-dead-centre position | Keeps the abrasive slurry off the lip. The drain is what stops the labyrinth becoming a mud trap, which is the documented failure in the precedent set |
| Pressure equalisation (MR-07) | **Vented hydrophobic membrane** rated to the assembly's IP class, mounted on the stator axle on the inboard face, above the water line | A motor at 70 °C rinsed with 25 °C water draws roughly 10–13 kPa of vacuum; that is the mechanism by which a nominally IP66 motor fills with water over a season. This single part is the highest-value item in the sealing scheme |
| Cable entry | Through the **hollow stator axle**, potted at the inboard end, with the gland on the dry side of the wheel arch | No gland in the splash zone. Follows the Thorvald cables-inside-structure pattern ([Grimstad et al.](https://doaj.org/article/db27fc167a354ed4b8eade3738d996f7)) |
| Rating | **IP65 minimum, IP66 target** at the shaft seal and gland (MR-06), evidenced by the OEM certificate **plus** our own dust and jet test and a 20-cycle thermal-shock-plus-spray test | 00 §3.7 already specifies the independent test. The thermal-shock cycle is added here because it is the test that catches a missing breather |
| Scraper | **UHMW-PE scraper blade** per wheel, spring-loaded against the tyre shoulder and tread, with the arch shaped so what it removes falls clear | Directly adopted from the precedent set's published field fix. UHMW is chosen for abrasion resistance, near-zero water absorption (≈ 0.01 % at 24 h) and chemical and micro-organism resistance ([UHMW vs HDPE properties](https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW)) |

#### 3.3.3 Axle loads and the mounting interface

The loads on a single wheel module, at MR-25's gross mass:

| Load case | Value | Derivation |
|---|---|---|
| Static radial | **908 N** | 3,630 N ÷ 4 |
| Dynamic radial, design | **2,270 N** | 908 × 2.5 (MR-27) |
| Drive torque reaction, continuous | **55 N·m** | MR-35 |
| Drive torque reaction, peak | **140 N·m** | 2.5 × continuous — the drive's instantaneous current limit, used for structural sizing of the mount. It is above §3.3.1's 2× (110 N·m) thermal overload allowance and is not a sustainable operating point |
| **Lateral (camber) force, bounding case** | **545 N** | µ·W per wheel at µ = 0.60 on concrete with the lateral friction fully saturated. The §3.8 turning policy (arcs of R ≥ 1.5 m and multi-point manoeuvres) keeps the working lateral force well below this, so 545 N is the design bound, not the normal duty |
| **Camber moment on the axle** | **545 × 0.165 = 90 N·m** | Bounding lateral force at the rolling radius. This is the load case that a personal-mobility hub motor is never asked to carry, and it is sustained for the duration of a turn |
| Combined worst case at the mount | 2,270 N radial + 90 N·m camber + 140 N·m drive | Superposed for the mount's design case |

The consequences are specific:

- **Double-shear axle mounting.** The stator axle is clamped in a **fork (two-sided dropout)**, not a single-sided nut. A 20 mm across-flats axle in single shear with a nut — the personal-mobility norm — has no credible capacity for 90 N·m of camber moment, and the failure mode is the axle working loose, which destroys the cable in the hollow axle before anything else shows.
- **Anti-rotation by form, not friction.** Flats on the axle engaging matching flats in the fork, so the clamp bolts carry no torque duty. Clamp bolts: **M12 property class A4-80**, torqued and witness-marked.
- **Module interface.** Each module bolts to a machined pad on the frame with **4 × M10 A4 bolts and two 10 mm dowels**. The dowels matter more than the bolts: a module swapped without positional repeatability changes the wheel's rolling radius and toe, and **rolling radius is an odometry parameter** (§3.6). MR-41's four-bolt, one-connector swap is met, and the post-swap procedure is a 20 m rolling-radius calibration drive against the LiDAR map.
- **Module mass and handling.** 34 kg of wheel modules and suspension arms across four wheels (00 §3.4) gives roughly **8.5 kg per module** — a one-person lift, which is what makes MR-41's 2 h MTTR real.
- **Bearing life.** The hub bearings are inside the OEM motor and are not ours to select, so the requirement is placed on the OEM: **L10 ≥ 20,000 h at a 2.27 kN equivalent radial load with the 90 N·m camber moment superposed**. In practice 00 §3.10's 4,000–6,000 h **seal** life is the binding figure, not the bearing, and seals are an inspection item at quarterly PM.
- **Harness.** The motor phase and sensor cable flexes with the suspension articulation. Specified: service loop with bend radius ≥ 10 × cable OD, flex-rated to ≥ 5 million cycles, strain relief at both ends, sealed connector at a frame bulkhead inside the wheel arch, and **rotational restraint on the axle so the cable can never be twisted** by a module that has worked loose. 00 §3.4 is explicit that a wheel harness on a vibrating, washed, dust-laden base is a known early failure; this is the mitigation.

#### 3.3.4 Braking

Direct drive means **no reduction between the brake and the road**, so a holding brake sees full wheel torque rather than a twentieth of it. The demand (00 §3.7): a 10 % slope at 370 kg gives 363 N of gravity force, or 60 N·m total at the 0.165 m rolling radius. Specified: **25 N·m spring-applied, electrically released brakes in all four hub motors = 100 N·m, a 1.65 × margin**. This is a bigger and heavier brake set than a geared drivetrain would need, it is counted in the mass budget, and it is a direct and accepted cost of the hub-motor architecture.

Two mechanical consequences follow and are specified as hardware rather than procedure:

- The friction check on wet film at µ = 0.20 gives 726 N available against 363 N required — 2.0×, thin. Therefore **two mechanical wheel chocks live in the rescue kit** and are fitted before any maintenance on a slope, and the robot does not park on slopes above 4 %.
- **The stabiliser legs are the parking brake of record** for any stop longer than a work station: four self-locking screw jacks on the ground hold the vehicle independently of tyre friction. That is a genuine advantage of the leg system beyond stability, and it is why leg-stowed proof is a condition of the drive permissive.

### 3.4 Suspension and load equalisation

A rigid four-wheel base on a floor with ± 30–60 mm of waviness over 3 m (MR-13) is a three-point-contact vehicle most of the time. That is unacceptable twice over: it loses a quarter of the available traction at random, and it makes the four-wheel torque vectoring of 00 §3.3 meaningless, because torque cannot be sent to a wheel that is in the air.

| Option | Articulation | All-four contact on a diagonal undulation | Roll stiffness with the mast up | Lock-out complexity | Verdict |
|---|---|---|---|---|---|
| **Rigid frame** | None | No | Highest (the frame) | None needed | **Rejected.** Fails traction and torque vectoring |
| **Four independent trailing arms, ± 40 mm, progressive elastomer, locked out for work** (00 §3.2 baseline) | ± 40 mm per wheel, camber constant through travel | Yes | Only when locked | **Four lock actuators, four position proofs, eight bushes** | Viable; carried as the fallback |
| **Single pivoting axle at one end (3-point suspension), ± 10°** | ± 47 mm per wheel at 540 mm track; front axle rigid, rear axle pivots about the longitudinal axis | Yes, inherently and without springs | Roll is taken by the rigid front axle alone while unlocked; full when locked | **One lock actuator, one proof switch, two spherical bearings** | **Recommended.** Fewer sealed, washed mechanisms is the dominant consideration on this machine |
| **Lateral rocker (both axles pivoting)** | Unlimited equalisation | Yes | **None** — the chassis is free in roll | n/a | Rejected: no roll stiffness is fatal with a mast |
| **Rocker-bogie (six-wheel)** | Climbs obstacles approaching a wheel diameter | Yes | Poor; tall | n/a | Rejected. Our obstacles are ≤ 60 mm (MR-11), not 300 mm; six wheels is six scrapers, six seals and six harnesses for a capability we do not need |

**Recommended: a single rear pivoting axle, ± 10°, with a positive hydraulic or elastomer-and-pin lock-out.** Arithmetic: ± 10° on a 540 mm track is ± 47 mm of wheel travel, which covers MR-13's ± 30–60 mm waviness envelope with the floor's longer wavelengths absorbed by the short 870 mm wheelbase. The pivot is a 50 mm pin on two spherical bearings 180 mm apart, sealed with boots and fitted with a breather per MR-07.

*Declared deviation, in one line:* this replaces 00 §3.2's four independent trailing arms with a single pivoting axle, because it delivers the same four-wheel contact with one lock actuator, one proof switch and eight fewer bushes in the wash-and-dust zone — and the choice is confirmed or reversed on the prototype, not in this document.

Three rules apply regardless of which option is built:

1. **The lock-out is positive and proofed**, not a damper setting. Lock proof is a hard-wired precondition of the stabiliser-leg sequence and therefore of any mast travel above 1.5 m.
2. **No castors anywhere.** Every ground contact is either driven or a leg foot (§2, lesson 2).
3. **The suspension is locked for every measurement**, because 00 §3.4's ≤ 8 mm mast deflection figure and ≥ 9 Hz first natural frequency are quoted "with the stabiliser legs deployed and the suspension locked" — on tyres with the suspension free the loaded mast-head mode drops to an estimated 4–6 Hz and the deflection figure becomes meaningless.

### 3.5 Tyre selection

#### 3.5.1 Size

| Variant | Designation | OD | Section width | Role | Over-tyres width at 540 mm track |
|---|---|---|---|---|---|
| **Baseline** | **13 × 5.00-6** | 330 mm | **125 mm** | All configurations, all surfaces | **665 mm** |
| Narrow | 10 × 4.00-4 | 254 mm | 100 mm | Houses whose narrowest path is 0.70–0.78 m | 615 mm (but see the clearance penalty below) |
| Wide / sand | 15 × 6.00-6 | 381 mm | 152 mm | Two-arm configuration on soft floors; deep loose sand | 692 mm, or 772 mm on the 620 mm wide-track variant |

The 10-inch narrow variant is offered with its penalty stated: dropping to a 254 mm OD costs 38 mm of axle height and therefore of ground clearance unless the whole chassis is re-packaged, and it raises ground pressure by the ratio of contact areas. It is a **last-resort fit for a narrow house**, not a lightweight option.

#### 3.5.2 Pneumatic versus foam-filled versus airless

| Property | Low-pressure pneumatic (baseline) | Foam-filled (polyurethane fill) | Airless / honeycomb polymer |
|---|---|---|---|
| Ground pressure control | **The design knob.** 0.35–0.55 bar directly sets mean contact pressure (§3.5.3) | **Gone.** Effective stiffness corresponds to roughly 0.7–1.0 bar, so ground pressure at 908 N/wheel rises to roughly **70–100 kPa** | Tunable at design time by cell geometry, fixed thereafter |
| Flotation on sand | Best available | Materially worse — the mechanism that makes sand driveable is exactly the deflection the fill removes | Intermediate, design-dependent |
| Puncture immunity | None; plug kit and a spare wheel in the rescue kit | **Complete** | Complete |
| Mass | Baseline | **+2 kg per wheel** (00 §3.2), i.e. +8 kg gross and +8 kg of unsprung mass | +1 to 3 kg per wheel |
| Rolling radius stability (an odometry parameter) | **Poor**: varies with both pressure and load (§3.6) | Good | **Best** — constant radius is a genuine localisation advantage |
| Damping | Good; matters for the mast-head settle time in 00 §3.4 | Fair | **Poor** — harsher ride, longer settle, more vibration into the seals and harnesses |
| Verdict | **Baseline for all soft-floor houses.** It is the only option that meets MR-10 at MR-25's mass | **Permitted only where the floor is firm throughout** (all-concrete or well-compacted houses) or where punctures recur and the ground-pressure requirement can be formally relaxed for that site. **It is not a drop-in substitution** | **Carried as a Phase 3 evaluation item** with written acceptance criteria: mean ground pressure ≤ 55 kPa at 908 N, radial deflection 18–26 mm at 908 N, no sharp lug edges, and a chlorine-and-ozone-resistant compound. Its constant rolling radius is worth real effort to obtain |

#### 3.5.3 Tread and compound

The tread has to satisfy four requirements that do not naturally agree:

| Requirement | What it wants | Source |
|---|---|---|
| Flotation on sand | Wide, **low void ratio**, smooth to mildly ribbed. Aggressive lugs dig and build a bow wave instead of floating | §3.6 |
| No film damage (MR-09) | **No sharp lug edges, no transverse bars** that can catch a film edge or overlap; maximum contact area; every block edge radiused | 00 §3.3 |
| Stone ejection on gravel | Enough void to shed a trapped stone, shallow enough not to retain it | 00 §3.3 |
| Debris shedding for biosecurity | **Open, self-cleaning voids** — the tread is a pathogen carrier between blocks | 00 §3.8 |

**Resolution, stated rather than hidden.** Film safety and biosecurity pull in opposite directions on void geometry. The design resolves it by making the voids **shallow, wide and draughted rather than deep and open** — 4–6 mm depth, 20–30 % void ratio, continuous shoulder rib, ≥ 3 mm radius on every block edge, draft angles on every void wall so debris is ejected by deflection rather than retained — and by moving the actual cleaning duty to the hardware that can do it properly: the **four-nozzle wheel-wash arch with a brush bar at the dock**, triggered on return and on every block change, plus the per-block disinfection tray (00 §3.8). The tread is designed not to hold debris; the arch is designed to remove what it does hold. Tread inspection is a daily-service item.

**Compound.** Non-marking (silica-filled light compound, no carbon black) for concrete, per 00 §3.3, and selected for **sodium-hypochlorite and ozone resistance as well as traction** — 00 §3.7 is explicit that a natural-rubber tread which cracks after a season of chlorine spray is a silly way to lose a wheel. Expect an EPDM or chlorine-resistant blend. The declared trade: a non-marking silica compound costs roughly 15–20 % in wear rate and some wet traction against a carbon-black lug tyre, and 00 §3.10 deliberately puts the wear in the tyre rather than in the floor.

### 3.6 Ground pressure, sinkage and rolling resistance — worked

This is the arithmetic that decides whether the machine moves. It is done three ways on purpose, because no single model is trustworthy on a floor nobody has measured yet.

#### 3.6.1 Mean ground pressure and contact patch

For a pneumatic tyre the mean contact pressure is approximately the inflation pressure plus a carcass term of order 5–15 kPa; 00 §3.3 uses the inflation pressure alone, and that convention is kept here so the two documents compare directly — with the carcass term called out as the reason the measured figure will come in slightly above the computed one.

Contact area A = W / p, and the patch length follows from the chord of a deflected wheel, L ≈ W/(p·w), with carcass deflection d ≈ L²/(8R).

| Configuration | Gross | W per wheel | Tyre | p | A | Patch (w × L) | **Mean ground pressure** | Carcass deflection d |
|---|---|---|---|---|---|---|---|---|
| P1 scouting | 230 kg | 564 N | 13 × 5.00-6 | 0.45 bar | 0.01253 m² | 125 × 100 mm | **≈ 45 kPa** | 7.6 mm |
| P1, sand mode | 230 kg | 564 N | 13 × 5.00-6 | 0.35 bar | 0.01611 m² | 125 × 129 mm | **≈ 35 kPa** | 12.6 mm |
| P2 work, hard floor | 370 kg | 908 N | 13 × 5.00-6 | 0.55 bar | 0.01651 m² | 125 × 132 mm | **≈ 55 kPa** | 13.2 mm |
| **P2, sand mode on the baseline tyre** | 370 kg | 908 N | 13 × 5.00-6 | 0.35 bar | 0.02594 m² | 125 × 208 mm | **≈ 35 kPa** | **32.7 mm** |
| P2, wide sand tyre | 370 kg | 908 N | 15 × 6.00-6 | 0.40 bar | 0.02270 m² | 152 × 149 mm | **≈ 40 kPa** | 14.6 mm |

Two readings of this table matter:

- Against MR-10's ≤ 50 kPa: the **scouting configuration meets it comfortably; the two-arm work configuration meets it only below about 0.50 bar on the baseline tyre, or on the wide tyre**. That is the same conclusion 00 §3.3 reaches, reached independently here.
- The row in bold is the mechanical reason the wide tyre exists. Running the 13-inch tyre at 0.35 bar under 908 N gives **32.7 mm of carcass deflection — a tenth of the tyre's own diameter**, which is at the practical limit before sidewall buckling and bead slip, and it is a sidewall fatigue duty nobody should sign off on for 2,500 h. **Below 0.40 bar at 908 N per wheel, the two-arm configuration moves to the 15 × 6.00-6 tyre.** That is a specification, not a preference.

For reference and for the client's benefit, 00 §3.3's comparison stands: a loaded manual picking trolley on a 50 mm wheel runs at several hundred kPa and a worker's heel at 200–400 kPa. At a computed 35–55 kPa the robot's mean ground pressure is well below both — which is a favourable comparison, to be confirmed by the measured contact-patch imprint of MR-10 rather than asserted.

#### 3.6.2 Sinkage — Bekker pressure–sinkage

The classical pressure–sinkage relation (Bekker) is p = (k_c/b + k_φ)·z^n, with b the smaller dimension of the contact patch. Using widely-quoted dry-sand coefficients **n = 1.1, k_c = 0.99 kN/m^(n+1), k_φ = 1,528 kN/m^(n+2)** — classical terramechanics parameters, named here for traceability; no URL for them exists in this document's source set, and **the client's own floor is the only authority on them**:

**Worked case — P2 on the wide sand tyre, loose dry sand.** b = 0.149 m, p = 40,000 Pa.

> (k_c/b + k_φ) = 990/0.149 + 1,528,000 = 6,644 + 1,528,000 = **1,534,644 Pa·m^−1.1**
> z^1.1 = 40,000 / 1,534,644 = 0.02607 → **z = 0.0364 m ≈ 36 mm static sinkage**

**Compaction resistance** per wheel, R_c = b·(k_c/b + k_φ)·z^(n+1)/(n+1):

> R_c = 0.149 × 1,534,644 × (0.0364)^2.1 / 2.1 = 0.149 × 1,534,644 × 9.50×10⁻⁴ / 2.1 = **104 N per wheel**
> Four wheels = **415 N** → equivalent rolling-resistance coefficient **f = 415 / (370 × 9.81) = 0.114**

That lands squarely inside 00 §3.3's estimated **f = 0.10–0.16 for loose dry sand**, which is a useful independent confirmation that the proposal's rolling-resistance band is physically grounded rather than assumed.

| Case | b | p | **Sinkage z** | R_c per wheel | f (4 wheels) |
|---|---|---|---|---|---|
| P1 sand mode, 13-inch at 0.35 bar | 0.125 m | 35 kPa | **32 mm** | 67 N | 0.119 (same sinkage as the P2 row below, but divided by the lighter vehicle's weight) |
| P2 sand mode, 13-inch at 0.35 bar | 0.125 m | 35 kPa | **32 mm** | 67 N | 0.074 (but see the 32.7 mm deflection limit above) |
| **P2, wide tyre at 0.40 bar** | 0.149 m | 40 kPa | **36 mm** | 104 N | **0.114** |
| P2, 13-inch at 0.55 bar (hard-floor pressure, wrongly left on sand) | 0.125 m | 55 kPa | **49 mm** | 159 N | **0.175** |

The last row is the operationally important one: **leaving the hard-floor tyre pressure on when the robot enters sand increases sinkage by about half (32 → 49 mm) and rolling resistance by a factor of roughly 2.4 (f = 0.074 → 0.175) on the same tyre**, which is why 00 §3.3's per-surface pressure schedule is a real control and not housekeeping, and why pressure is checked daily and telemetered continuously (§3.6.4).

The model's honest weaknesses: it is a plate-sinkage model applied to a deflecting pneumatic tyre; it ignores multi-pass compaction (the second and third pass on the same line sink less and resist less, which is why 00 §3.9 can plan repeated passes along the same row); and it ignores bulldozing resistance, which the wide shallow patch minimises but does not remove. **A second method is therefore run as a cross-check.**

#### 3.6.3 Cross-check — wheel numeric and net traction

The Wismer–Luth wheel numeric for a pneumatic tyre is C_n = CI·b·d / W, with CI the soil cone index, b the tyre section width and d the overall diameter; motion resistance ratio MRR = 1.2/C_n + 0.04, and gross traction at slip s ≈ 0.75(1 − e^(−0.3·C_n·s)). The relation is validated for agricultural soils rather than for dry sand, so it is used here as a bound, not a prediction. Required tractive coefficient for 00 §3.3's worst case — a standing start up a 10 % grade — is **0.10 + MRR**.

| Case | CI | b × d | C_n | MRR (≈ f) | Net traction coefficient at 20 % slip | Demand (0.10 + MRR) | **Margin** |
|---|---|---|---|---|---|---|---|
| 13-inch, firm-ish sand | 400 kPa | 0.125 × 0.330 | 18.2 | 0.106 | 0.392 | 0.206 | **1.9 ×** |
| **13-inch, very loose sand** | **250 kPa** | 0.125 × 0.330 | 11.4 | **0.146** | **0.224** | 0.246 | **0.91 × — fails** |
| **Wide tyre, very loose sand** | **250 kPa** | 0.152 × 0.381 | 15.9 | 0.116 | 0.346 | 0.216 | **1.6 × — passes** |

This is the clearest quantitative statement of why the wide tyre is not cosmetic: **on very loose sand (cone index of order 250 kPa) a standing start on a 10 % grade is not achievable on the 125 mm tyre and is achievable with margin on the 152 mm tyre.** Two operational rules follow, and both are already consistent with 00 §3.3:

1. **No standing starts on grade on sand where the planner can avoid them** — the route planner carries the surface tag and the measured slope and schedules the approach so the vehicle arrives at a ramp with momentum.
2. **Cone index is a survey deliverable.** MR-13's penetrometer readings are not a formality: the difference between CI = 400 kPa and CI = 250 kPa is the difference between "the baseline tyre is fine" and "this site needs the wide tyre and possibly a compacted main path".

For completeness, 00 §3.3's torque check is reproduced and agrees: resistance at 370 kg on sand at f = 0.16 up a 10 % grade = 370 × 9.81 × 0.26 = **944 N**, which at the 0.165 m rolling radius is 156 N·m total, **39 N·m per wheel**, against MR-35's ≥ 55 N·m measured — a 1.4 × margin, and against a friction limit of 370 × 9.81 × 0.45 = 1,633 N, a 1.7 × margin. Both are thin by road-vehicle standards and both are the reason sand mode exists.

#### 3.6.4 Rolling radius is a localisation parameter, not a tyre detail

This is the least obvious mechanical consequence of the wheeled decision and it deserves its own arithmetic. Rolling radius r_roll ≈ R − d/3. From §3.6.1:

| Pressure at 908 N/wheel | Deflection d | r_roll | Change from 0.45 bar |
|---|---|---|---|
| 0.55 bar | 13.2 mm | 160.6 mm | +1.4 % |
| 0.45 bar | 19.8 mm (at 908 N: L = 0.1615 m) | 158.4 mm | — |
| 0.35 bar | 32.7 mm | 154.1 mm | **−2.7 %** |

**A 0.10 bar change in tyre pressure moves the odometry scale factor by about 2.7 %, and a 0.05 bar slow leak by about 1.4 %** — against the 1.0–1.5 % of distance travelled that 00 §3.5 budgets for the *entire* along-row odometry error. The mechanical specification that follows:

- **Pressure monitoring on all four wheels to ± 0.02 bar**, telemetered, not inspected. 00 §3.6 already has a daily pressure check on the service line; continuous monitoring is specified here because a daily check cannot catch a leak that develops mid-shift.
- **The odometry model takes measured pressure and measured wheel load as inputs**, with a per-surface rolling-radius calibration re-estimated online against the LiDAR map and the row-head and plant-ID tag fixes (00 §3.5 names this as a development item; this document states what it needs from the mechanics).
- **A slow puncture is detected as a localisation fault before it is a mobility fault**: an online radius estimate deviating more than 1.5 % from the pressure-and-load-predicted value raises a maintenance event. 00 §3.10 states the principle; this is the threshold.
- **The wheel-module interface is dowelled** (§3.3.3) so a module swap does not silently change the parameter.

### 3.7 Surface-by-surface behaviour

Values for f and µ are from 00 §3.3 (engineering estimates for a 230–370 kg vehicle on 125 mm low-pressure tyres, to be measured on the prototype); the sinkage column is from §3.6.2 of this document; the last column states what the mechanical design owes each surface.

| Surface | f | µ | Tyre pressure | Computed sinkage | Speed cap | Turning rule | **What the mechanical design owes this surface** |
|---|---|---|---|---|---|---|---|
| **Loose dry sand** | 0.10–0.16 | 0.45–0.60 | **0.35 bar**; wide tyre at 370 kg | **32–36 mm** | 0.6 m/s transit, 0.3 m/s in-row | **No pivot. No turn tighter than 1.5 m** | Flotation from width and low pressure; sealed underbody pan so sand cannot collect on the drive or in the leg screws; scrapers; bog pads (200 mm) for the leg feet; traction boards in the rescue kit; sinkage abort from wheel torque versus ground speed and from pitch |
| **Graded / cultivated soil** | 0.08–0.12 | 0.50–0.65 | 0.45 bar | 20–30 mm (estimate; soil coefficients differ from sand) | 0.8 m/s | Large-radius only in-row; manoeuvres at heads | Multi-pass rut measurement against MR-09's 15 mm limit; the robot drives the path and **never the substrate strip** — a block whose slabs sit on the ground with no walkable path is not a deployable block |
| **Gravel / murram** | 0.04–0.07 | 0.55–0.70 | 0.50 bar | negligible | 0.9 m/s | Manoeuvres acceptable (no film, surface already loose) | Stone-throw guard in the wheel arch; shoulder-rounded tread with draughted voids so stones eject; the fastest tread-wear surface on the farm, and the one that sets the 1,500–2,500 h tyre life |
| **Tarpaulin / plastic mulch film / woven ground cover** | 0.03–0.05 | 0.35–0.50 (0.20–0.30 wet) | 0.45 bar | negligible | 0.6 m/s; 0.3 m/s where film is loose | **No pivot ever. ≥ 1.5 m radius arcs, or a multi-point manoeuvre** | The single hardest mechanical requirement: non-marking, rounded-shoulder tread with no sharp lug edges and no transverse bars; torque slew rate-limited so no wheel can apply a step torque; film tagged in the farm map so the planner never schedules a tight turn there; bunched film reported as an event, not driven over again |
| **Bare concrete** | 0.015–0.02 | 0.60–0.80 | 0.55 bar | zero | 1.0 m/s | Designated manoeuvring zone; still **no zero-radius pivot** (§3.8) | Non-marking compound specified for exactly this; the only surface where tyre scrub is visible to the client every day |
| **Cocopeat dust / spill** | 0.05–0.09 | 0.30–0.45 | 0.45 bar | n/a (low-µ film over a hard surface) | 0.5 m/s | No turns — it glazes and packs | Scrapers earn their place here; the spill itself is reported to housekeeping as a maintenance event rather than driven through repeatedly |
| **Wet patches / standing water** | 0.04–0.08 | 0.20–0.35 | per base surface | n/a | 0.3 m/s | No turns in the patch | MR-37's stopping distances are sized on µ = 0.20, i.e. on this surface; seals and breathers (MR-07) are specified for it; **standing water deeper than 40 mm is treated as an obstacle and the row is flagged, not entered** |

### 3.8 Turning strategy — the arithmetic, and why the pivot turn is deleted

A skid-steer turns by scrubbing its tyres sideways. Whether it *can* turn is a geometry question with a clean answer, and the answer for a machine shaped to fit a 0.8 m path is uncomfortable. The worked case below is the most consequential piece of arithmetic in this document.

#### 3.8.1 The zero-radius pivot

Take a four-wheel skid-steer, wheelbase L, track B, gross weight W, uniform load, friction coefficient µ, in a zero-radius pivot. During the pivot each tyre's lateral friction force µW/4 acts at a longitudinal distance L/2 from the centre, so the **resisting moment** is

> M_r = 4 · (µW/4) · (L/2) = **µ·W·L/2**

The **driving moment** comes from the longitudinal tractive forces at a moment arm B/2:

> M_d = 4 · F_x · (B/2) = **2·F_x·B**

Setting M_d = M_r gives the longitudinal force each wheel must produce:

> F_x = µ·W·L / (4·B)

But the longitudinal force available at each wheel is limited by the same friction, F_x ≤ µW/4. Dividing:

> **A four-wheel skid-steer can execute a zero-radius pivot only if L ≤ B** — wheelbase no greater than track.

This is why skid-steer loaders are built wider than they are long. Our geometry is the opposite, because MR-15's 0.8 m path caps the track at 540 mm:

| Geometry | L | B | L/B | F_x required per wheel | F_x available (µ = 0.60) | Verdict |
|---|---|---|---|---|---|---|
| 00 §3.7 as written | 1,200 mm | 540 mm | 2.22 | 0.60 × 3,630 × 1.2 / (4 × 0.54) = **1,210 N** | 545 N | **2.22 × over — impossible** |
| **MR-18 as specified here** | **870 mm** | 540 mm | **1.61** | **877 N** | 545 N | **1.61 × over — still impossible** |
| Wide-track variant | 870 mm | 620 mm | 1.40 | 764 N | 545 N | 1.40 × over — still impossible |
| Hypothetical pivot-capable | 540 mm | 540 mm | 1.00 | 545 N | 545 N | Feasible with zero margin; needs L/B ≤ 0.83 for a 20 % margin, i.e. a 450 mm wheelbase, which a 1,200 mm body with 330 mm wheels cannot deliver |

**Note that µ cancels.** Both the resisting and the available moment are proportional to µ, so **pivot infeasibility is a geometry result, not a friction result**: it holds identically on dry concrete, on wet film and in sand. Only the *torque* required scales with µ. This is the single most important finding in this section, because it means no change of surface, tyre, compound or tread makes the pivot available.

*Declared deviation, in one line:* 00 §3.3 permits pivot (zero-radius) turns on concrete and gravel with a 0.70 m swept radius; **this document removes the pivot from the design on the friction-limit grounds above**, and replaces it with the arc and multi-point policy below. The duty-cycle consequence is nil, because 00 §3.3 already budgets 30–70 s (45 s nominal) per row head and already specifies the multi-point manoeuvre at 15–25 s for film and sand.

#### 3.8.2 Minimum feasible turn radius

The same analysis on a finite radius R, with the instantaneous centre offset laterally, gives the resisting moment as Σ µ(W/4)·sin α_i·|x_i| where sin α_i = |x_i| / √(x_i² + (R ∓ y_i)²), and the available longitudinal force per wheel from the friction circle as √((µW/4)² − F_y²). At L = 870 mm, B = 540 mm, µ = 0.60, W = 3,630 N:

| Turn radius R | Resisting moment M_r | Available driving moment | **Margin** | Torque per wheel |
|---|---|---|---|---|
| 0 (pivot) | 947 N·m | 588 N·m | **0.62 × — infeasible** | — |
| 0.70 m | 531 N·m | 475 N·m | **0.89 × — infeasible** | — |
| 0.90 m | 434 N·m | 517 N·m | **1.19 × — marginal** | 66 N·m |
| **1.50 m** | **271 N·m** | **555 N·m** | **2.05 × — design case** | **41 N·m** |
| 2.50 m | 169 N·m | 572 N·m | 3.4 × | 26 N·m |

**Specified: minimum sustainable turn radius 1.0 m absolute, 1.5 m for design (MR-23).** At 1.5 m the torque demand is 41 N·m per wheel against MR-35's ≥ 55 N·m, and on film at µ = 0.25 the same manoeuvre needs only 17 N·m per wheel — turning on film is easy on torque; the problem there was never torque.

#### 3.8.3 The turning policy that follows

| Manoeuvre | Where permitted | Geometry | Time | Film and sand exposure |
|---|---|---|---|---|
| **Large-radius arc** | Any surface with the room: soil, cocopeat, film, concrete, gravel | **R ≥ 1.5 m**, where the kinematic inner/outer wheel-speed ratio is (R − B/2)/(R + B/2) = 1.23/1.77 = **0.70**; the ratio is never commanded below **0.58**, which is the 1.0 m absolute limit of MR-23 | 8–15 s | Scrub falls off sharply with radius; this is the default everywhere |
| **Multi-point (K) manoeuvre** | **Anywhere a 1.5 m radius is not available, including concrete** | 3–5 straight segments with **stopped, straight-wheel direction changes**, in a ≥ 1.5 m × 2.4 m clear area | 15–25 s | **Zero sideways scrub.** This is what replaces the pivot, on every surface |
| **Reverse-out** | Any row whose far end has no turning space | Retrace the recorded in-row path | — | Zero turning scrub. The default in-row exit, and why the rear safety scanner is not optional |
| Tight arc, 1.0–1.5 m | Hard tagged surfaces only (concrete, gravel), at ≤ 0.3 m/s | R ≥ 1.0 m | 10–18 s | Permitted only where the surface tag says concrete or gravel and the floor is not film |
| Crab / lateral | **Not available on the baseline** | — | — | Requires the 4WS variant (option D) |

The turning policy is **surface-aware and map-driven**: every block carries a surface tag, and the planner selects the manoeuvre from the tag, the measured slope and the available clear area. A manoeuvre the geometry does not support is a refused mission, not an attempted one.

**What 4WS buys, quantified.** Steered wheels eliminate the kinematic incompatibility entirely: the lateral slip angle at each wheel goes to zero, M_r collapses to the tyre's rolling and self-aligning terms, and the machine turns about any radius down to the geometric limit set by the steering angle — with all four wheels steered symmetrically at 35°, R ≈ (L/2)/tan 35° = 0.435/0.700 = **0.62 m** on this wheelbase (1.24 m if only the front pair steers) — with no scrub and therefore **no film risk in turns at all**. That, rather than turn time, is the real argument for option D, and it is why §3.2 calls it the recommended first upgrade rather than a nice-to-have. The decision input is the pilot's measured film-damage and turn-time data.

### 3.9 Ground clearance, obstacle crossing and hose and drip-line management

#### 3.9.1 Clearance geometry

| Parameter | Value | Derivation |
|---|---|---|
| Nominal clearance under the floor pan | **100 mm** | MR-19 |
| Lowest fixed point (stowed stabiliser foot) | **85 mm** | MR-19 |
| Approach / departure angle | **≥ 16°** | 00 §3.4 |
| **Breakover angle** | **≥ 22°** | 2·atan(85/435) = 22.1° at MR-18's 870 mm wheelbase — an improvement over the 16.1° that a 1,200 mm wheelbase would give, and a direct dividend of the shorter wheelbase |
| Side-guard lower edge | ≥ 120 mm, chamfered HDPE, no fasteners below the deck line | HDPE is dimensionally stable when wet, has negligible water absorption and resists the full agrochemical range at ambient ([HDPE properties](https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW)) |

#### 3.9.2 Crossing a step, worked

To climb a step of height h, a wheel of radius R contacts it where cos θ = (R − h)/R, and the horizontal force needed at that wheel is W·tan θ. For MR-11's worst permitted step, h = 40 mm, R = 165 mm:

> cos θ = (165 − 40)/165 = 0.7576 → **θ = 40.7°**
> F = 908 × tan 40.7° = **780 N**, i.e. **129 N·m** if that wheel had to lift itself

129 N·m exceeds MR-35's continuous rating, and this is where four-wheel drive stops being a traction feature and becomes a geometry feature: **the climbing wheel does not lift itself — the other three push it over the step.** Spreading 780 N across three wheels gives 260 N each, i.e. **43 N·m per wheel, inside the continuous rating**, against an available friction of 0.60 × 2,722 N = 1,633 N. A two-wheel-drive machine of this mass simply would not cross a 40 mm sill.

This also explains the 40 mm limit itself: at h = 60 mm, θ = 50.5°, F = 1,103 N, 368 N per driving wheel, 61 N·m — over the continuous rating and into the overload allowance. Hence MR-11 and 00 §3.4: **above 40 mm, a bolt-down ramp per threshold.**

#### 3.9.3 Obstacle rules

| Obstruction | Size | Crossing rule | Mechanical provision |
|---|---|---|---|
| Drip lateral / dripper line | 16–20 mm | Crossed freely at ≤ 0.5 m/s; **never driven along** | Nothing special; 100 mm clearance is 5 × the obstacle. The real risk is driving along one and crushing emitters, which is a planner constraint, not a mechanical one |
| Lay-flat or garden hose | 25–40 mm | **≤ 0.3 m/s, at ≥ 60° to the hose** | Crossing at an angle puts one wheel on the hose at a time, which halves the pitch disturbance and the shock into the seals. **Permanent crossings get a ramped hose protector** (site prep, MR-12) |
| Film fold / overlap | to 60 mm | ≤ 0.3 m/s straight-on; **never turned on** | Rounded tread shoulder; rate-limited torque so the tyre does not grab a fold and drag it |
| Step, sill, kerb | ≤ 40 mm | 0.1 m/s, straight approach | §3.9.2. Above 40 mm, a bolt-down ramp |
| Drain channel, grating gap | > 70 mm open | **Cover plate or lead-in required** | A 125 mm-wide tyre bridges a 70 mm gap with little drop; beyond that the wheel falls in and becomes a 30-minute recovery (§3.11). Cover plates are a surveyed site-prep list item, not an indicative one |
| Ramp | ≤ 8 % laden, 12 % unladen short | **Straight approach only; no turning on a ramp** | A turn on a grade superposes the §3.8 lateral demand on the gradeability demand; both are near their margins |
| Standing water | > 40 mm deep | **Obstacle; row flagged, not entered** | Unknown depth, unknown bottom, µ = 0.20 |

#### 3.9.4 Underbody

The underbody is a **sealed, smooth, self-draining pan** with no upward-facing ledges, sloped to shed water and cocopeat to the rear, with the stabiliser-leg screws, harness runs and brake lines inboard of the pan. This is what stops sand collecting on the drive and in the leg screws (00 §3.4), and it is the single feature that most determines whether the machine is still serviceable after two seasons. Wheel arches carry removable liners, and every arch has a drain at its lowest point.

### 3.10 Bumpers

Bumpers are the last layer under SF-02 (00 §3.7), behind the front and rear safety scanners. They are sized from the energy that actually reaches them rather than from the vehicle's top speed, because the scanner has already reduced the speed before contact.

| Case | Speed at contact | Kinetic energy at 370 kg | Mean force over a 60 mm stroke |
|---|---|---|---|
| Creep after a protective-field reduction | 0.1 m/s | 1.85 J | **31 N** |
| In-row, scanner failed to reduce | 0.3 m/s | 16.6 J | **277 N** |
| Path, worst case before brake authority | 0.5 m/s | 46.3 J | **771 N** — beyond the bumper's remit; this case is covered by MR-37's braking, not by the bumper |

Specification: **compliant bumper front and rear, 60 mm progressive stroke, pre-trip switch at 8 mm commanding a Category 1 stop, full-travel reaction force ≤ 400 N**, construction a UHMW-PE skin over closed-cell EPDM foam on a sprung carrier. UHMW is chosen for the skin because it has the highest impact strength of any thermoplastic, outstanding abrasion resistance, ≈ 0.01 % water absorption and resistance to water, chemicals, UV and micro-organisms ([UHMW properties](https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW)); EPDM is chosen for the foam because it is the elastomer specified for hypochlorite service in 00 §3.7. Both bumpers wrap the corners to at least 30° so an oblique contact still trips the switch, and neither protrudes beyond the 665 mm over-tyres width (MR-16) — a bumper that makes the machine wider than its own wheels is a bumper that catches crop.

**Scuff protection, separately.** Along the body sides, **UHMW-PE scuff rails** at the two heights where mature high-wire crop contacts the machine, with no fasteners exposed, no edges presented to a string or truss, and a tear-away mast-head guard above. 00 §3.4 is explicit that plant strings, clips and trusses are the number-one snag risk; the mechanical answer is smooth surfaces and sacrificial guards, not detection.

### 3.11 Towing, jacking and rescue points

00 §3.8 is clear that deleting the rail deletes derailment and introduces **bogging, wheel-in-channel and loss of localisation** as the new mechanical failure modes, each with a stated recovery target. The hardware those targets require:

| Provision | Specification | Derivation |
|---|---|---|
| **Recovery eyes** | Two per end, 25 mm bore, **15 kN proof load each**, usable to 30° off-axis, bolted or welded directly into the main longitudinal frame rails, positioned 250–350 mm above ground — above the clearance line, below the deck | A vehicle sunk to the axle needs an extraction force of order 1.0 × its weight = 3.63 kN; the rescue kit's 1,000 kg ratchet puller can apply more than that; 15 kN gives a 4 × design factor on the realistic load and survives a misapplied snatch |
| **Jacking pads** | One machined pad per wheel arch, flat, 80 × 80 mm, marked, able to take the full gross mass on one corner (3.63 kN with a 2 × factor = 7.3 kN) | Needed for the wheel-in-channel recovery and for any wheel-module change in the field |
| **Lifting points** | Four M12 A4 eyebolt positions on the frame for a 4-point sling at gross mass; at 45° sling angle each leg carries 1.28 kN, so eyebolts rated ≥ 3.4 kN | MR-30. A 370 kg machine will be lifted, into a vehicle and over a sill, and there must be a specified way to do it |
| **Manual overrides** | Spring-returned **brake-release lever accessible at each wheel**; manual mast-lowering crank; manual leg-retraction drive | 00 §3.8. All four brakes are spring-applied, so without a manual release a flat battery means a machine that cannot be pushed |
| **Wheel chocks** | Two, mechanical, in the rescue kit; **fitted before anything else on a slope** | 00 §3.7's 2.0 × friction margin on wet film is thin enough that chocks are procedure, not optional |
| Rescue kit, per farm | Two 1.2 m plastic traction/bog boards, two chocks, a 1,000 kg ratchet puller with a post strap and soft shackle, a jump pack to release the brakes and crawl the drive, tyre pump and gauge, puncture plug kit, 4-point sling and a trolley for the pack | 00 §3.8 |

Recovery targets from 00 §3.8 that this hardware has to meet: bogged in soft sand or a wet spot, **≤ 30 min** (boards under the driven wheels, pressure down to 0.3 bar, reverse out at 0.1 m/s, puller to a row post if needed); wheel dropped into an uncovered drain channel, ≤ 30 min (chock, jack on the frame pads, board, reverse out); puncture in-row, ≤ 25 min; dead battery mid-row, ≤ 15 min with two technicians.

### 3.12 Dock interface

With no rail to guide the final approach, the dock has to do mechanically what a guideway used to do: absorb the residual pose error of a sensed approach and present a repeatable electrical interface. 00 §3.6 specifies a self-aligning passive dock with a **± 60 mm lateral and ± 5° yaw capture window** — deliberately wider than a guided dock's — approached under LiDAR map localisation plus a dock marker, final 0.5 m at 0.1 m/s.

#### 3.12.1 Funnel geometry, worked

A short steep funnel cannot correct yaw on a 1,200 mm body, because two contact points 150 mm apart have no leverage against the body's own length. The funnel is therefore long and shallow:

| Parameter | Value | Derivation |
|---|---|---|
| Flank length | **600 mm** | Long enough that the two flank contacts are 600 mm apart and can rotate the body |
| Flank angle to the centreline | **12°** | Lateral capture = 600 × tan 12° = **128 mm**, against the ± 60 mm required — a 2.1 × margin |
| Mouth width | **785 mm** | Body 665 mm + 2 × 60 mm lateral capture |
| Throat width | **675 mm** | Body 665 mm + 10 mm running clearance |
| Yaw capture | **± 5°** | ± 5° across 600 mm of flank separation is ± 52 mm of differential lateral offset, inside the 128 mm capture — so the funnel closes the yaw requirement geometrically rather than relying on the drive to do it |
| Flank lining | **UHMW-PE**, replaceable, radiused lead-in | Low friction, abrasion-resistant, non-marking against the body guards, and a declared wear part |
| Entry force | Capped by the drive torque limit in dock mode, ≤ 300 N longitudinal | A funnel that can jam the machine is worse than no funnel |

The design rule taken from the rail world and applied here: **let the mechanical geometry absorb the last few centimetres and do not chase millimetre docking in software.** The rail-switching research reaches ~4 cm of lateral accuracy with a vision controller and relies on flange geometry for the final centring ([*Agronomy*, 2025](https://www.mdpi.com/2073-4395/15/10/2380)); the same division of labour applies to a funnel.

#### 3.12.2 Contacts and the rest of the dock

| Element | Specification | Reason |
|---|---|---|
| Charge contacts | **Spring-loaded silver-graphite self-wiping contacts, 60 A rated**, with gold-plated pilot pins that mate **12 mm before** the main contacts and break after them; compliance ± 8 mm axial and ± 15 mm lateral float at the contact block | 00 §3.6. Self-wiping is what survives dust; the pilot-pin sequence is what makes "main contacts never break current" mechanically true |
| Mating sequence | Pilot pins mate → handshake → contactor closes. On departure: contactor opens, DC bus pre-discharged, **then** the robot moves | 00 §3.6, SF-11. The arcing risk is removed by sequence, not by contact material |
| Sulphur-vapourising houses | **Inductive coupling is the default** — no exposed contacts to sulphide or clean, and it tolerates the wider final-position error of a sensed approach better than contacts do | 00 §3.6/§3.7. On a wheeled base this is close to a free upgrade |
| **Wheel-wash arch** | Four nozzles plus a brush bar, over a bunded, drained section of the dock apron, triggered on return and on every block change | 00 §3.8. This is a biosecurity requirement discharged by mechanical hardware, and it is the counterpart to the shallow-void tread of §3.5.3 |
| Dock apron | Concrete or compacted pad with a **low kerb on three sides**, sloped to a drain, ≥ 1.5 m from crop rows and from the polyhouse film and structure, on a non-combustible base | 00 §3.6/§3.7. The kerb constrains the approach and keeps the contacts out of the dust |
| Mechanical datum | Two **fixed hard stops** at the throat, contacted by the body's front guard, giving a repeatable longitudinal datum independent of the drive's stopping accuracy | Needed because the dock is also where tool-rack service, tank refill and calibration checks happen, and all three want a repeatable pose |
| Site content | **One dock per farm, serving the one robot that serves the farm.** A second dock is a resilience option only; if a second robot is ever added to raise cadence, the dock is either shared on a queue or duplicated, and nothing in the mechanical design depends on which | 00 §3.6, §3.9 |

#### 3.12.3 What the dock does besides charge

The dock is the only place on the farm with a hard surface, a drain, a power point and a repeatable pose, so it carries the services that need those: autonomous charge or opportunity charge, the wheel-wash arch, disinfectant day-tank refill, the heated and dehumidified park position that the arms' IP54 rating depends on (00 §4.3), camera-window and marker wipe access, and the calibration target plate. Mechanically this means the dock is a **fabricated frame with defined mounting datums**, not a charger on a wall — and that it, like the robot, is a washdown-zone assembly and is specified to the same material and sealing rules.

---

*Sections covering chassis structure, mass and stability, the vertical axis, the tool rack, materials and finishes, sealing and washdown design, fabrication, tolerances, verification and wear follow from §4 onward and are cross-referenced from here where this section defers a load case to them.*

## 4 Chassis & frame

### 4.1 What the chassis has to do, stated as load cases

The robot is a **tyre-based 4WD skid-steer vehicle with four BLDC hub motors, no rail or guideway of any kind, and one machine serving a whole farm** (main proposal §3.2). That single decision makes the chassis the hardest-working part of the machine, because on a wheeled base the frame is simultaneously:

1. the **suspension and drive reaction structure** — four hub motors applying up to 55 N·m each at the rim, with no gearbox housing to spread the load;
2. the **stability structure** — mass, mass *position* and track width are the only things standing between a 2.15 m shoulder height and a tip-over, since nothing captures the vehicle (main proposal §3.3);
3. the **stiffness reference** for the mast, both arms and the camera extrinsics — on a guided vehicle the guideway is the datum; here the frame is;
4. the **hygiene envelope** — it is washed, fogged, dripped on and dusted with cocopeat for its whole life;
5. the **outrigger reaction structure** — four stabiliser legs (§5) each react up to ~1.5 kN vertical plus the overturning couple of a working arm at height.

Governing load cases, which every frame member is sized against:

| # | Load case | Definition | Governs |
|---|---|---|---|
| LC1 | Static, mast stowed | Gross 370 kg, 1 g vertical | Floor-pan and battery-tray bending |
| LC2 | Single-wheel drop | One wheel into a 60 mm film fold / drip channel, 1.6 g transient at that corner, suspension at full ±40 mm travel | Frame torsion, wheel-arch and trailing-arm pick-ups |
| LC3 | Drive reaction | Opposed torque on a pivot turn, 4 × 55 N·m at 0.270 m half-track | Longitudinal shear in the lower frame, hub-motor stator mounts |
| LC4 | Outrigger reaction | Three legs loaded, one just unloaded (soft-spot case), 1.5 kN per loaded foot plus a 580 N·m overturning couple | Leg pick-up gussets, floor-pan corner stiffness |
| LC5 | Arm reaction at height | Protective stop with arm extended: 63–120 N·m at the arm base plate (§6.4), reacted through the mast into the frame | Mast base flange, deck torsion |
| LC6 | Side impact / lean | 100 N horizontal at 3.0 m (foreseeable human lean, per §5.5 interlock set) | Mast column, frame-to-mast joint |
| LC7 | Transport / lifting | 4-point sling at 2 g | Lift-point reinforcement — specified, because a 370 kg machine will be moved between houses on a pallet truck or lifted by crane |

LC2 is the case that distinguishes a wheeled chassis from a guided one, and it is the reason the frame is a closed-section space frame and not a slotted-profile box: a bolted T-slot frame loses preload under exactly this kind of repeated torsional slam.

### 4.2 Material and architecture choice

| Candidate | Technical basis | Why it is / is not chosen |
|---|---|---|
| **Bolted modular aluminium closed-section tube space frame** (40–50 mm sections, 6082-T6 / 6061-T6) | The directly comparable precedent is a modular agricultural platform built from **40 mm aluminium pipes with the wiring run inside the pipes**, configurable 60–200 cm wide, in the ~200 kg class, reconfigurable with hand tools, validated in greenhouse duty ([Thorvald platform](https://sagarobotics.com/thorvald-platform); peer-reviewed description in Grimstad et al., *Robotics*, 2017, [record](https://doaj.org/article/db27fc167a354ed4b8eade3738d996f7)) | **Chosen for the primary structure.** Smooth rinsable outer surface, best torsional stiffness per unit mass of the realistic options, harness protected inside the tube, and the only candidate with a validated greenhouse precedent at this mass |
| Slotted T-slot extrusion (30/40/45 series) | Slot width scales with series (8 mm on 30-series, 10 mm on 40/45); >140 cross-sections in a single mainstream catalogue ([Bosch Rexroth aluminium profile system](https://www.boschrexroth.com/en/in/products/industrial-solutions/assembly-technology/aluminum-profile-kit/)) | **Restricted to the dry upper deck** — sensor mast stubs, electronics mounting, tool-rack sub-frame — with every unused slot plugged. The slot cavity is a water, cocopeat-dust and spray-residue trap, and T-nut joints shed preload under LC2/LC3. This is a declared departure from the main proposal §3.4 wording ("40 × 40 mm 6063-T6 extrusion space frame"): we keep the 40 mm module and the alloy class but specify **closed section for the exterior structure**, for hygiene and preload retention |
| Welded SS316L tube frame | PREN ≈ 26 for 316 vs ≈ 19 for 304 (PREN = %Cr + 3.3×%Mo + 16×%N); 316 resists pitting in 1 M NaCl where 304 pits; **neither grade is recommended for continuous sodium-hypochlorite service** ([ASSDA chlorine vs chloride](https://assda.asn.au/stainless-steel/grade-selection/chlorine-vs-chloride); [trap-corrosion white paper](https://orf.od.nih.gov/TechnicalResources/Documents/DTR%20White%20Papers/FinalTrapCorrosionWhitePaperdocsanitized_508.pdf)) | **Rejected as the primary structure, used locally.** Density is ~2.9× aluminium, and on a wheeled base every extra kilogram is paid three times: ground pressure, traction demand and tip-over margin. Escalating the grade also does not buy hypochlorite immunity, so geometry and material *zoning* buy more than grade does |
| Duplex 2205 | Preferred over 304/316 in aggressive chloride service ([comparison discussion](https://www.finishing.com/418/04.shtml)) | **Reserved** for the sterilisation-dock wetted parts (§7.5) only |
| HDPE sheet | Negligible water absorption, dimensionally stable wet, resists a wide range of aqueous acids and alkalis at room temperature, weldable into fully sealed trays ([HDPE vs UHMW](https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW)) | **Covers, drip shields, bunded trays, side guards** |
| UHMW-PE | Highest impact strength of any thermoplastic, outstanding abrasion resistance, water absorption ≈0.01 % (24 h, ASTM D570), resistant to water, chemicals, UV and micro-organisms ([same comparison](https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW)) | **Every wear and plant-contact surface**: scuff strips along the crop side, wheel-arch liners, cable-track guides, leg-screw wipers |
| CPVC / PVDF | The honest answer for permanently hypochlorite-wetted paths ([trap-corrosion white paper](https://orf.od.nih.gov/TechnicalResources/Documents/DTR%20White%20Papers/FinalTrapCorrosionWhitePaperdocsanitized_508.pdf)) | **Disinfectant lines, nozzles, sterilisation-cup wetted path** (§7.5) |

**Exterior surface finish.** Anodising is an electrochemical conversion layer that becomes part of the substrate; powder coat is a film on top of it, so once chipped by cocopeat grit or a tool collision, corrosion creeps under the film. Published ASTM B117 salt-spray hours for the two finishes **conflict materially across sources and are not usable for specification**; the defensible pick is the **duplex system — pre-anodise, then powder coat — which is studied in the peer-reviewed literature on 6060 aluminium with and without pre-anodising** ([*Metals* 15(10):1062](https://www.mdpi.com/2075-4701/15/10/1062)). That is what we specify for all exterior aluminium, with bare anodise only inside the dry deck.

**Fasteners and galvanic control** — the single most common way an aluminium farm machine dies:

- **A4/316 fasteners only**, small-noble-area into large-active-area. The reverse (aluminium fasteners into stainless) is explicitly not acceptable, and no zinc-plated or carbon-steel hardware appears anywhere on the machine ([ASSDA galvanic/dissimilar-metal corrosion](https://assda.asn.au/publications/technical-faqs/galvanicdissimilar-metal-corrosion)).
- **The anodised layer is the weak link at the joint**: clamping cracks the oxide and exposes bare substrate against the fastener. Every Al/SS interface therefore gets a **shoulder or sleeve isolation washer** — not a plain flat washer, which still leaves the bolt shank touching the bore — plus a non-metallic pad between the faying surfaces ([BRANZ, compatibility of aluminium and steel](https://www.branz.co.nz/design-build/articles/compatibility-of-aluminium-and-steel)).
- Paint over the joint is **not** a durable electrical isolator; it degrades under heat, light and chemicals, and coating the anodic metal concentrates attack at coating defects. We do not rely on it.
- Electrolyte is present from about 30 % RH upward, and agricultural dust and gases are classed as a corrosive environment; our 40–95 % RH plus fertigation salts case is worse than that baseline. The isolation system is therefore a structural requirement, not a finish detail.

**Three-zone layout rule**, which the drawing in §4.3 obeys:

| Zone | Band above floor | Contents | Construction |
|---|---|---|---|
| **Wet zone** | 0–0.30 m | Hub motors, trailing arms, leg screws, underbody pan, drain slots, battery pack *as a sealed island* | Closed-section Al, duplex finish; SS316L pan; UHMW liners; all surfaces self-draining, no upward-facing ledges |
| **Dry deck** | 0.30–0.95 m | Compute enclosure, FOC drives, BMS electronics, arm control boxes, tool rack sub-frame | IP66 hygienic-construction enclosures, sloped roofs, downward gland plates, drip loops |
| **Upper / mast** | 0.95 m and above | Mast column, arm deck, sensor mast, beacon | Open vee track, no horizontal surfaces, no exposed threads |

The battery pack is the one declared exception: it is the **lowest mass in the vehicle because that is a stability requirement** (§4.5), so it sits in the wet zone as a sealed IP66 island with its own bunded tray and a downward-facing gland plate, not as loose electronics.

**Enclosure specification, stated with the right IP semantics.** Our failure modes are **condensation and pressure jets, not immersion**. All of IP65/66/67/69K are dust-tight (first digit 6); IP65 is jets, IP66 is powerful jets, IP67 is 1 m / 30 min immersion — and **IP67 does not imply IP65 or IP66**, because the second characteristic numeral is hierarchical only up to and including 6 ([IP rating semantics](https://www.maplesystems.com/faq/what-is-the-meaning-of-different-ip-ratings-ip65-ip66-ip67-ip69k/)). We therefore specify **IP66 as the floor everywhere, dual-marked IP66/IP69K in the spray and cleaning zone**, and we never specify IP67 alone. Hygienic construction is copied as *features*, not as a product: 304/1.4301 or 316L, cleanable surfaces at **Ra ≤ 0.8 µm**, replaceable colour-contrasting FDA-compliant silicone seals instead of foamed-in-place polyurethane, sloping roofs so detergent runs off, rounded crevice-free edges, no exposed threads ([hygienic-design enclosure range](https://www.rittal.com/com-en/products/Product-Category-Pages/Enclosures/hygenic-design/complete-solutions)). Gland plates face **downward** with a drip loop below every entry, single-compression glands on round cable only, blanking plugs rated the same as the gland. *Open item: no cable-gland or connector datasheet has been verified for IP69K hygienic service, and conformal coating class (IPC-CC-830, acrylic vs silicone vs parylene) is not yet closed — both are gates before the first build, not assumptions.*

### 4.3 Layout

Side elevation, mast stowed, drawn from the stack-up in main proposal §3.4 (dimensions in mm above floor; length 1 200, width over tyres 665):

```
                 ┌──┐ beacon + mast cap + cable-track top loop      1525 (spec max 1580)
                 │••│ sensor head: 3D LiDAR, row-head tag camera     1425
                 │  │
                 │██│ MAST  stage 2 (upper column, 25 mm ball screw)
                 │██│       stowed; stroke 1750 → shoulder 400…2150
     ┌───────────┤██├───────────┐
     │  arm A folded down       │  arm-deck plate (stowed)            950
     │  alongside the mast      │
     │ ┌──────┐  │██│  ┌──────┐ │  DRY DECK  0.30–0.95 m
     │ │ARM B │  │██│  │COMPUTE││  arm B on fixed low mount, shoulder  620
     │ │ ctrl │  │  │  │ + FOC ││  tool rack on the crop-side flank
     │ └──────┘  │  │  └──────┘ │  rack envelope 340 W × 620 H × 700 L
     ├───────────┴──┴───────────┤  deck top                            275
     │ 48 V LiFePO4 pack (sealed IP66 island, bunded tray) │ crate bay  150–270
     ╞══════════════════════════╡  SS316L floor pan, underbody sealed  110
     │ leg │              │ leg │  stabiliser legs stowed, foot at      85
     └─┬─┬─┘              └─┬─┬─┘
      (O)                    (O)    13×5.00-6 tyre, r = 165, clearance 100
   ──────────────────────────────── floor
     ←──────── 1200 mm ────────→
```

Plan view, showing the stance geometry that §4.5 and §5 depend on:

```
            crop side (gutter above, 0.50–0.90 m)
   ╔═══════════════════════════════════════════╗
   ║ (W1)   tool rack 8 slots   mast    (W2)   ║   track 540 c/c
   ║  ░░      (0.18 m off centreline)     ░░   ║   over tyres 665
   ║  ░░   ┌───┐        ╔══╗        ┌───┐ ░░   ║
   ║  ░░   │leg│        ║MA║        │leg│ ░░   ║   leg pick-ups at the
   ║  ░░   └───┘        ╚══╝        └───┘ ░░   ║   four frame corners
   ║ (W3)        crate bay (low, between axles) (W4)║
   ╚═══════════════════════════════════════════╝
      ←─ legs swing down and OUT, arms travelling below 0.40 m,
         to a lateral span of 1.10 m nominal (0.66 m narrow stance,
         1.45 m wide stance) × 1.35 m longitudinal  — see §5.4
            path side (walkway, 0.75–0.90 m clear between foliage)
```

Load path, stated once so the stiffness argument is checkable:

```mermaid
flowchart TD
  T[Tool / payload at TCP] --> A[Arm base plate on arm deck]
  A --> C[Mast carriage: 2 vee-wheel sets, 260 mm apart]
  C --> M[Mast column stage 1+2]
  M --> B[Mast base flange on floor pan + torsion box]
  B --> F[Closed-section space frame]
  F --> L[4 stabiliser-leg pick-ups  - working at height]
  F --> W[4 trailing arms + hub motors - driving]
  L --> G1[Ground via 120/200 mm pads]
  W --> G2[Ground via 4 low-pressure tyres]
```

Everything above the mast base flange is in the TCP error loop; everything below it is in the stability loop. The tool-change loop (§7.3) crosses both, which is why tool changing is only permitted with the mast mechanically seated.

### 4.4 Mass budget, with the CoG arithmetic exposed

Masses follow main proposal §3.4. The CoG columns are added here because tip-over on a wheeled base cannot be checked without them; heights are measured from the floor with the mast stowed, lateral offsets from the vehicle centreline (positive = crop side).

| # | Subsystem | P1 "Scout+" (1 arm) | P2 "Work" (2 arms) | z, mast stowed (m) | x offset (m) | m·z, P2 (kg·m) |
|---|---|---|---|---|---|---|
| 1 | Frame, floor pan, guards, wheel arches | 34 kg | 38 kg | 0.45 | 0 | 17.10 |
| 2 | 4 × hub-motor wheel module + trailing arms | 26 | 34 | 0.165 | 0 | 5.61 |
| 3 | Battery pack incl. enclosure, BMS, contactor, fuse | 38 (4.1 kWh) | 60 (7.2 kWh) | 0.22 | 0 | 13.20 |
| 4 | Mast assembly (column, screw, motor, brake, carriage, cable track) | 32 | 40 | 0.70 | 0 | 28.00 |
| 5 | Arm A + mount plate + changer master (on mast carriage) | 22 | 45 | 0.85 | +0.05 | 38.25 |
| 6 | Arm B + mount + changer master (fixed low mount) | — | 20 | 0.62 | +0.12 | 12.40 |
| 7 | Arm control boxes | 9 | 22 | 0.40 | −0.10 | 8.80 |
| 8 | Compute / electronics enclosure, DC-DC, FOC drives, thermal unit | 22 | 26 | 0.55 | −0.12 | 14.30 |
| 9 | Sensors, lights, wiring | 14 | 16 | 0.80 | 0 | 12.80 |
| 10 | Crate bay + load cells + eject | — | 10 | 0.33 | 0 | 3.30 |
| 11 | **Stabiliser legs, 4 off, electric, with load cells** | 15 | 20 | 0.20 | 0 | 4.00 |
| 12 | Vacuum/blower, disinfection tank (8 L), dosing pump | 7 | 15 | 0.30 | −0.08 | 4.50 |
| | **Kerb mass** | **219 kg** | **346 kg** | | | **162.26** |
| 13 | Tool rack, loaded (8 slots) — carried within items 1/12 envelope | — | (22 of the above, re-stated for CoG) | 0.48 | **+0.18** | — |
| 14 | Payload: crate contents | 6 | 14 | 0.33 | 0 | 4.62 |
| 15 | Payload: tools in rack + tank contents | 5 | 10 | 0.45 | +0.18 | 4.50 |
| | **Gross design load** | **230 kg** | **370 kg** | | | **171.38** |

**Stowed CoG height: z = 171.38 / 370 = 0.463 m.** Main proposal §3.3 carries 0.42 m. We cannot reproduce 0.42 m from this mass table — a 45 kg arm assembly folded at ~0.85 m and a 40 kg mast at ~0.70 m put it higher — so **we carry 0.475 m (0.463 m plus 12 mm of build tolerance) as the design value and state the deviation rather than inherit the more favourable number.** Every margin below is computed at 0.475 m. The lateral stowed offset is Σm·x / 370 = (45×0.05 + 20×0.12 + 22×(−0.10) + 26×(−0.12) + 15×(−0.08) + 22×0.18 + 10×0.18) / 370 = (2.25 + 2.40 − 2.20 − 3.12 − 1.20 + 3.96 + 1.80) / 370 = 3.89 / 370 = **+0.011 m** — i.e. the rack is deliberately balanced against the control boxes and compute, and the residual is negligible. That balancing is a design requirement, not an accident, and it is re-verified by weighing each corner on the leg load cells at commissioning.

**Mass is the budget that is already spent.** The declared envelope is 180–250 kg with arms. P1 meets it at 230 kg; **P2 does not — it lands at 370 kg**, because two collaborative arms with their control boxes are 87 kg on their own. The consequences are carried explicitly: the wider sand tyre to hold ground pressure near 50 kPa, more brake torque, a lower tyre-borne tip-over margin (hence legs for all high work), a higher drive-energy share, and 200 mm bog pads on the legs (§5.4). For reference, the closest commercial precedent — a guided, **single-arm, no-mast** de-leafing machine at 191 × 88 × 180 cm — is **425 kg** ([Kompano de-leafing robot](https://futurefarming.com/tech-in-focus/field-robots/priva-kompano-worlds-first-leaf-cutting-robot)). A two-arm, 2.15 m-shoulder, free-ranging machine at 370 kg is therefore **an aggressive mass target, not a conservative one**, and a +10 % mass contingency line is carried in the frame and leg sizing.

### 4.5 CoG and tip-over — worked, both cases, on a 5 % slope and soft ground

**Criterion.** We adopt the **Force–Angle (FA) stability measure** as both the design metric and the runtime guardrail. FA is the minimum, over all candidate tip-over axes, of the angle between the net force resultant through the CoM and the tip-over-axis normal, weighted by the force magnitude; it has a simple geometric interpretation, is cheap to compute, is **explicitly sensitive to CoM height** — our dominant variable — and distinguishes tip-over about a support-polygon edge from tip-over about a single remaining contact ([FA computation for wheeled mobile robots](https://mecheng.iisc.ac.in/~asitava/mimt2011_tharak.pdf)). ZMP is better known but is reported as a **less sensitive indicator** than FA or Moment-Height Stability for mobile manipulators ([analytic support-force treatment and criterion comparison](https://arxiv.org/pdf/2202.10186)). FA has been implemented as an online guardrail on a mobile manipulator carrying a static payload, predicting tipping and triggering prevention behaviour — so we are specifying a proven runtime function, not a novel one. The static margins below are the moment-ratio form of the same check, published because a ratio is auditable by the client's own engineer; the safety controller runs the FA form at 100 Hz with live mast height, arm pose and payload.

**Acceptance.** Margin ≥ 2.0 on the design load case, and **no wheel or foot may reach zero load** in any permitted pose. A margin between 1.5 and 2.0 is permitted only with a speed or envelope de-rate stated in the same table. Below 1.5 the pose is inhibited by the safety controller, not by procedure.

**Soft-ground and slope model, stated once and used in both cases.** A 5 % slope is θ = arctan 0.05 = **2.862°** (sin 0.04993, cos 0.99875). Soft ground does two separate things, and both are counted:

| Effect | Mechanism | Value used |
|---|---|---|
| Effective pivot migrates inboard | Low-pressure tyre carcass rolls under lateral load (several mm per 100 N at 0.35 bar) and the contact patch migrates; a stabiliser pad bears on its downhill edge | **−30 mm** per side on tyres, **−20 mm** per side on leg pads |
| Chassis tilts further than the slope | Differential sinkage across the stance: 25 mm over the 540 mm track on tyres; 15 mm over the leg span | **+2.5°** on tyres, **+0.69°** on legs |

Both are engineering estimates to be measured with a penetrometer and a loaded-push test in the site survey; they are the two numbers most likely to move, which is why they are isolated rather than buried.

#### Case A — driving, mast stowed, 5 % cross-slope, soft ground

Gross 370 kg → W = 370 × 9.81 = **3 630 N**. Half-track b = 0.540 / 2 = **0.270 m**. CoG height h = **0.475 m**.

Flat, firm reference: static tip angle = arctan(b/h) = arctan(0.270 / 0.475) = **29.6°**.

With the slope and soft-ground model, the lateral restoring lever about the downhill contact line is

> lever = (b − 0.030) × cos(2.862° + 2.5°) − h × sin(2.862° + 2.5°)
> = 0.240 × 0.99563 − 0.475 × 0.09342
> = 0.2390 − 0.0444 = **0.1946 m**

**Restoring moment = 3 630 × 0.1946 = 706 N·m.**

Overturning terms, with the mast below 1.5 m and the arm stowed, which is the only condition under which driving is permitted at all (interlock SF-10):

| Term | Arithmetic | Moment |
|---|---|---|
| Commanded lateral acceleration (1.0 m/s² design: 1.0 m/s on the ≥1.5 m minimum arc is 0.67 m/s², plus braking in the turn) | 370 × 1.0 × 0.475 | 176 N·m |
| Foreseeable human lean / obstacle contact, 100 N at 1.2 m | 100 × 1.2 | 120 N·m |
| Stowed arm A folded 0.18 m off the centreline (worst mounting) | 45 × 9.81 × 0.18 | 79 N·m |
| Single-wheel drop transient (LC2), as an equivalent 0.15 g lateral | 370 × 1.47 × 0.475 | 258 N·m |
| **Total** | | **633 N·m** |

**Margin = 706 / 633 = 1.12× — this does not meet the acceptance criterion, and it is the honest result.** The four terms do not, however, co-occur: the wheel-drop transient is a 0.2–0.4 s event during straight-line crossing at ≤0.3 m/s, when the commanded lateral term is essentially zero. Taking the two realistic combinations:

| Combination | Overturning | Margin | Consequence |
|---|---|---|---|
| Turning / stopping on 5 % slope, no wheel drop (176 + 120 + 79) | 375 N·m | **1.88×** | Permitted with the de-rate below |
| Straight-line obstacle crossing at ≤0.3 m/s, wheel drop, no lateral command (258 + 120 + 79) | 457 N·m | **1.54×** | Permitted; crossing speed is already capped at 0.3 m/s and obstacles must be crossed at ≥60° |
| Both (not permitted) | 633 N·m | 1.12× | **Inhibited:** no turn is commanded while any wheel is detected off its nominal height by >25 mm, and no obstacle crossing is planned inside a turn |

So the design de-rates are: **lateral acceleration limited to 1.0 m/s² on slopes above 3 %, turning prohibited while a suspension travel sensor shows >25 mm of differential, and the stowed arm balanced so its offset term falls below 40 N·m** (mount arm A 0.09 m off centreline rather than 0.18 m — a free fix worth 40 N·m, and it is taken).

Two cross-checks keep this honest:

- **Slide-before-tip.** The lateral acceleration at which the vehicle tips is g × lever / h = 9.81 × 0.1946 / 0.475 = **4.02 m/s²**. The friction ceiling is μg: on film (μ 0.35–0.50, 0.2–0.3 wet) that is **1.96–4.90 m/s²**, on sand (μ 0.45–0.60) **4.41–5.89 m/s²**, on concrete (μ 0.60–0.80) **5.89–7.85 m/s²**. On wet film and in the wet-patch case the vehicle therefore **slides before it tips**, which is benign. On dry concrete and firm sand it does not, so on those surfaces the tip-over guard is the motion limiter and the FA monitor — not friction. This is stated because "it will just slide" is a common and wrong comfort.
- **Wheel lift-off.** The uphill wheel pair carries W/2 × (lever / b_eff) ... in the turning combination the load transfer is ΔF = 375 / 0.540 = 694 N, against a nominal 1 815 N per side, so the uphill side retains 1 121 N (62 % of its static share) and no wheel lifts. Lift-off margin on load = 2.6×.

**Conclusion for Case A:** driving with the mast stowed on a 5 % slope and soft ground is acceptable **with the stated de-rates**, and the 8–10 % gradeability claim in main proposal §3.2 is a *traction* claim that must not be read as a stability claim — on a 10 % cross-slope the lever falls to 0.240 × 0.98982 − 0.475 × 0.14244 = 0.1699 m, restoring 617 N·m, and the turning combination gives **1.65×**. We therefore add a requirement the main proposal does not state: **cross-slopes above 6 % are traversed straight, in line of greatest slope, at ≤0.3 m/s, with no turning.**

#### Case B — working, mast raised, on stabiliser legs, 5 % slope, soft ground

Raising the mast moves 56.5 kg of moving mass (arm 33.5, mount plate and carriage adapter 8.0, changer master plus one tool 3.5, wrist camera/light cluster and wiring 2.5, moving cable-track portion 4.0, payload at the tool 5.0) from a stowed CoG of 0.85 m to **2.30 m**, and lifts ~12 kg of stage-2 column by 0.90 m:

> Σm·z = 171.38 + 56.5 × (2.30 − 0.85) + 12 × 0.90 = 171.38 + 81.93 + 10.80 = **264.11 kg·m**
> z = 264.11 / 370 = **0.714 m**, and the legs raise the chassis ~0.10 m to unload the tyres, giving 0.814 m above the mean foot plane; we carry **h = 0.83 m** (0.814 m plus build tolerance) in every margin below.

Lateral CoG offset with the arm at full working extension (0.80 m lateral from a shoulder 0.10 m off the centreline, 5 kg payload plus ~8 kg of distal arm mass at 0.80 m, 33.5 kg arm at 0.35 m effective, plus the loaded rack at +0.18 m and arm B at +0.12 m, all taken on the same side as the worst case):

> Σm·x = 5 × 0.80 + 8 × 0.80 + 33.5 × 0.35 + 22 × 0.18 + 20 × 0.12 = 4.00 + 6.40 + 11.73 + 3.96 + 2.40 = 28.49 kg·m
> **x = 28.49 / 370 = 0.077 m**

Stance geometry, which is the part the narrow path dictates (hardware in §5.4): lateral span **1.10 m nominal**, longitudinal span **1.35 m**. Half-span a = 0.550 m; with the 20 mm pad-edge migration, a_eff = **0.530 m**. Levelling removes the chassis tilt but **not** the slope of the plane through the four feet, so the slope term stays, plus 0.69° of differential settlement:

> lever = (a_eff − x) × cos(3.55°) − h × sin(3.55°)
> = (0.530 − 0.077) × 0.99808 − 0.83 × 0.06192
> = 0.4521 − 0.0514 = **0.4007 m**

**Restoring moment = 3 630 × 0.4007 = 1 455 N·m.**

Overturning at the station, arm working at height:

| Term | Arithmetic | Moment |
|---|---|---|
| Arm dynamic: 13 kg distal mass + payload decelerating at 1.5 m/s² at 2.6 m above the foot plane | 13 × 1.5 × 2.6 | 51 N·m |
| Residual external cut reaction, 50 N at 2.6 m (the shear's 250–400 N is reacted internally by the counter-grip jaw; 50 N is the residual that escapes to the base) | 50 × 2.6 | 130 N·m |
| Foreseeable human lean, 100 N horizontal at the 3.0 m mast head | 100 × 3.0 | 300 N·m |
| Vent draught, 10 m/s on 0.6 m² of sail area at 3.0 m (q = ½ × 1.2 × 10² = 60 Pa) | 60 × 0.6 × 3.0 | 108 N·m |
| **Total** | | **589 N·m** |

**Margin = 1 455 / 589 = 2.47× — acceptable.** Foot-load check: the overturning couple shifts ΔF = 589 / 1.10 = 535 N, i.e. ±268 N per foot on the critical pair, against a nominal 908 N per foot plus the slope and x-offset share (downhill feet ~1.05–1.15 kN). The uphill feet retain roughly **640 N and stay in compression**, so there is no lift-off and no tripped-tip-over case.

Foot bearing pressure, which is where soft ground actually bites: 1.2 kN on a **120 mm Ø** pad (0.0113 m²) is **106 kPa**, against a loose-sand allowable bearing of roughly 80–150 kPa — marginal, and exactly the case the per-leg load-cell test in §5.5 exists to catch. On the **200 mm Ø bog pad** (0.0314 m²) the same load is **38 kPa**, which is comfortable. **Bog pads are therefore standard equipment on sand and soil blocks, not an option.**

**Narrow-stance and tall-mast variants, computed rather than asserted:**

| Stance / variant | Lateral span | a_eff − x | h above feet | Lever | Restoring | Overturning | Margin | Verdict |
|---|---|---|---|---|---|---|---|---|
| Nominal, standard mast (shoulder 2.15 m) | 1.10 m | 0.453 m | 0.83 m | 0.4007 m | 1 455 N·m | 589 N·m | **2.47×** | Permitted |
| **Narrow stance** (feet inside the tyre track) | 0.66 m | 0.233 m | 0.83 m | 0.1812 m | 658 N·m | 589 N·m | **1.12×** | **Not permitted at full height.** Work capped at mast head ≤1.8 m / shoulder ≤1.5 m, where overturning falls to ~348 N·m and the margin is 1.89× with a 0.3 m/s² arm de-rate. In narrow stance the legs buy **stiffness and tyre unloading, not height** |
| Wide stance, standard mast | 1.45 m | 0.628 m | 0.83 m | 0.5755 m | 2 089 N·m | 589 N·m | **3.55×** | Permitted; used on main paths and in wide-path houses |
| Nominal stance, **tall mast** (2.6 m stroke, shoulder 3.00 m, head 4.0 m) | 1.10 m | 0.453 m | 0.96 m | 0.3927 m | 1 426 N·m | 893 N·m | **1.60×** | **Permitted only with a de-rate**: arm lateral acceleration ≤0.5 m/s², no cutting tool, exclusion of the leg footprint area |
| **Wide stance, tall mast** | 1.45 m | 0.628 m | 0.96 m | 0.5674 m | 2 060 N·m | 893 N·m | **2.31×** | Permitted. **The tall-mast variant therefore requires a ≥1.60 m clear floor at the station, which is a survey precondition per block, not a global capability** |

Tall-mast overturning (893 N·m) is the nominal set with the human-lean term taken at 3.85 m, the highest point a person can reach and push on (385 N·m; the 4.0 m figure is the beacon tip, which carries no lean load), the draught sail raised to 0.7 m² at 3.8 m (160 N·m), arm dynamics at 65 N·m and cut residual at 130 N·m, plus 153 N·m for the taller column's own lateral compliance contribution.

**The leg-span versus path-width problem, stated and resolved.** A 1.10–1.45 m lateral leg span and a **0.75–0.90 m clear path** are not compatible on the face of it, and this is the most important geometric trap in the whole wheeled architecture. The resolution is that the 0.75–0.90 m figure is the clearance **between mature foliage at canopy height**, not the clear **floor** width: below roughly 0.45 m the floor between gutter uprights is typically 1.1–1.3 m, because the crop above overhangs it. The stabiliser legs therefore **swing down and outward with their arms travelling entirely below 0.40 m**, placing the feet on mapped clear floor beneath the gutter overhang, outboard of the tyres and inboard of the drip laterals and drippers. That makes two things survey items with teeth:

1. **Clear floor width below 0.45 m, per block**, measured at the narrowest point — the deciding parameter for whether a block is a nominal-stance, narrow-stance or wide-stance block, recorded as a per-block tag in the farm map.
2. **Position of drip laterals, drippers, pegs and slab edges in the leg footprint**, which is a no-go map for the feet, checked by the front-down camera at every deployment before the leg moves.

Where the measured clear floor below 0.45 m is under 0.95 m, the block is a **narrow-stance block**, full-height work is not permitted in it, and the work that needs height there is either deferred to the main path side of the row or reported as not automatable in that block. We would rather declare that per block than claim a span the geometry does not allow.

### 4.6 Frame sizing check and serviceability

**Torsion, LC2.** Model the frame as a closed rectangular tube bay 0.60 m wide × 1.10 m long made of 50 × 50 × 3 mm 6082-T6 longerons (J ≈ 2.0 × 10⁻⁷ m⁴ each, G = 26 GPa) with a 6 mm SS316L floor pan acting as a shear panel. A 1.6 g transient on one corner of a 370 kg vehicle puts **1.45 kN** on that corner (1.6 × 370 × 9.81 / 4 = 1 452 N), which across the 0.60 m bay width applies roughly 1 452 × 0.60 ≈ **0.87 kN·m** of twist; the pan dominates the response (shear panel stiffness ≫ longeron torsion), and the design requirement is stated as an outcome rather than a section property: **≤0.15° of twist across the mast base flange under LC2**, because 0.15° at the 2.15 m shoulder is 5.6 mm of TCP displacement, which is already most of the imaging settle budget. The pan is therefore continuously bonded and bolted to the longerons on a 100 mm pitch, not spot-fixed, and the mast base sits on a **welded SS316L torsion box** spanning both longerons rather than on the pan alone.

**Harness routing.** Power, signal and pneumatic runs go **inside the frame tubes**, following the validated precedent of running wiring inside the structural pipes ([Thorvald platform](https://sagarobotics.com/thorvald-platform)), with service loops at each wheel arch and each leg pick-up. Tubes are **vented and drained at their lowest point**, because a sealed aluminium tube in a 40–95 % RH house becomes a condensation trap — the one real weakness of the cable-in-tube trick, and it is designed out rather than ignored. Hub-motor and leg harnesses are the known early failure on a washed, vibrating, dust-laden base and are specified as **field-replaceable sub-assemblies with M12 connectors at both ends**, not as spliced runs.

**Serviceability targets**, because a single robot serving a whole farm cannot afford a long mean time to repair:

| Item | Access route | Target |
|---|---|---|
| Battery pack | Drop-out tray from the rear, 4 fasteners, onto a wheeled lift cart | ≤20 min, two people |
| Hub-motor wheel module | Single-side jack point, 5 fasteners, one M12 connector | ≤15 min, one person |
| Stabiliser leg | Unbolt at the frame pick-up, one connector | ≤15 min |
| Mast stage-2 screw / brake | Mast lowered and seated, top cap and cable-track removed | ≤90 min — the longest job on the machine, and the reason the brake and screw are over-specified rather than minimised |
| Compute / FOC enclosure | Hinged hygienic door, DIN-rail modules | ≤10 min |
| Lift and tie-down | Four certified lift points on the frame corners rated 2 g (LC7), two tie-down pairs | — |

---

## 5 Lift / mast and stabiliser legs

### 5.1 Options trade for the vertical axis

The vertical axis is the hardest mechanical requirement in the machine: a 0.80–1.00 m-reach arm with 5 kg at the tool, working **0.25–3.25 m** (0.25–4.00 m in the tall variant), on a chassis 0.665 m wide, in a house at 40–95 % RH with cocopeat dust and disinfectant cleaning.

| Option | Verified technical data | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **Multi-stage telescopic lifting pillar** (reference class: Ewellix TLT / LIFTKIT) | Max push load **1 500 N**, pull load **0 N (push only)**, max **static moment 3 000 N·m**, max **dynamic moment 210 N·m**, speed **55–80 mm/s**, stroke **500–1 400 mm**, repeatability **±1 mm**, **duty cycle 10 % (20 % at 500 N)**, Acme screw, datasheets describe a *stationary industrial environment* ([LIFTKIT datasheet](https://irp.cdn-website.com/619b2fde/files/uploaded/EWELLIX+LIFTKIT-UR.pdf)) | Very compact retracted height; integrated drive; a published moment rating, which is the number that matters for a cantilevered arm | **Stroke caps at ~1.4 m** against our 1.75 m requirement; **10 % duty is incompatible** with a continuous scouting rotation; zero pull load forbids top-anchored arrangements; **no IP rating is published for this family** | **Rejected as the primary axis** on stroke, duty and pull load — a requirements-based rejection that holds whatever variant exists within the family. Viable as a short secondary fine-height stage |
| **Stainless toothed-belt linear axis** (reference class: igus drylin ZLW, hygienic ZLW-HYD) | Fully 304/316 stainless; **stroke up to 2 000 mm**; system height 40 mm; hygienic variant uses FDA-compliant belts and bearing points, is **lubrication-free** and is cleanable with high-pressure steam, chemicals or running water ([stainless linear actuators](https://www.igus.co.uk/info/stainless-steel-linear-actuators); [ZLW range](https://www.igus.eu/drive-technology/linear-axes-with-toothed-belts/open-modular-system/zlw-10)) | Exactly the right corrosion and washdown story; lubrication-free means no grease washes into a food crop or the fertigation drain; one axis covers the stroke | Belt axes have limited vertical holding stiffness and **require a brake to hold at height**; belt stretch degrades absolute height accuracy; **load and moment data are not published for this family** | **Not chosen as the primary drive** — a 554 N vertical load with a 0.30 m overhang on a 40 mm-system-height belt axis is outside the family's intent, and we will not specify a safety-relevant load path on unpublished ratings. Retained as the fallback if the screw's speed proves limiting |
| **Enclosed stainless screw axis** (reference class: igus SHT / SHT-ES) | Hygienic design in high-grade stainless, FDA and EU Reg. 10/2011 compliance, deliberately wide gaps for rinsability, stroke to **1 500 mm**, shafts Ø8–30 mm; **self-locking trapezoidal stainless lead screws standard**, with a high-helix option that gives higher speed but **loses the self-locking feature** ([stainless linear actuators](https://www.igus.co.uk/info/stainless-steel-linear-actuators)) | Self-locking trapezoidal screw gives inherent hold-at-height; lubrication-free | **1 500 mm stroke** against 1 750 mm required; self-locking and high speed are **mutually exclusive** on this family, and a trapezoidal screw at the required 0.15 m/s is not available | **Rejected as a single-stage solution.** Its documented self-locking/high-helix exclusivity is carried into §5.3 as a hard design rule |
| **Telescopic stroke-multiplying rails** (reference class: Rollon telescopic line, ASN/DMS/Telerace) | Extension classes 50–70 % partial, 100 % full, 150–200 % over-extension; heavy-duty hyper-extension to **3 m stroke**; a representative unit at **1 673 N, 1 522 mm stroke on a 1 500 mm rail, max extension speed 0.3 m/s**; cage-free ball arrangements described as specifically suited to **vertical and variable strokes**; **catalogue position is horizontal installation recommended, vertical on request**, with external end stops recommended ([telescopic line](https://www.rollon.com/usa/en/line/telescopic-line)) | The only family that yields 3–4 m of reach from a ~1.5–2 m retracted height, which is what a 0.665 m-wide chassis and a 1.58 m stowed-height limit force | Vertical duty is an engineer-to-order condition, not a catalogue one; base material is not stainless by default — a real problem here; deflection at full extension is the dominant TCP error source | **Fallback for the tall-mast variant only**, and only with written vertical-duty and corrosion-variant confirmation |
| **Scissor lift** | No usable primary specifications are published for units in this envelope and duty | Large stroke-to-retracted ratio, symmetric load path | Lateral sweep during extension inside a 0.665 m envelope; many pinned joints, each a crevice-corrosion and grit-ingress site needing a boot; poor stiffness at full extension; pinch hazards in a 0.8 m path shared with people | **Rejected.** The joint count is the wrong answer for a disinfected, dusty, humid environment |
| **Vee-wheel on open track** (guidance element, reference class: DualVee / equivalent) | Double-row angular-contact arrangement; **90° dual-vee geometry naturally wipes and self-clears debris**; stainless washdown series with 300-series shields and 303 studs and FDA grease; speeds to 5.5 m/s, acceleration to 5 g ([guide-wheel technical data](https://www.bwc.com/dualvee-original-guide-wheels.html)) | **The single best answer to cocopeat dust plus fertigation salt on a vertical guide.** Open track is rinsable; a recirculating-ball profile rail is the worst answer here because grit enters the ball return | Lower stiffness per unit mass than a profile rail, so plate and spacing design carry the stiffness; load and life data for the washdown series are not published | **Chosen as the guidance element** for both stages |

### 5.2 Chosen design

**A two-stage telescoping mast: a ball-screw drive on open stainless vee track, with a braked, pawl-protected load-holding system.** This follows main proposal §3.4 in drive type, stroke and ratings, and departs from it in one place, declared here: §3.4 specifies "a 4-roller recirculating carriage on two 25 mm hardened guide rails"; **we specify an open 90° vee track with double-row angular-contact guide wheels instead**, because a recirculating-ball carriage ingests cocopeat grit through the ball return and cannot be rinsed, while the vee geometry wipes itself and the track hoses clean. Rail spacing, deflection and frequency targets are unchanged in intent and tightened in §5.3.

| Mast parameter | Specification | Derivation |
|---|---|---|
| Moving mass on the carriage | **56.5 kg = 554 N** | Arm 33.5 + mount plate and carriage adapter 8.0 + changer master and one tool 3.5 + wrist camera/light cluster and wiring 2.5 + moving cable-track portion 4.0 + payload at tool 5.0 |
| Design thrust | **1 200 N continuous, 1 500 N peak** | 1.5 × 554 = 831 N, + acceleration (0.5 m/s² over a 0.3 s ramp to the 0.15 m/s rated speed = 28 N), + 8 % guide friction and side load, + reserve |
| Stroke / shoulder travel | **1 750 mm; shoulder 0.40 → 2.15 m** (deck at 275 mm) | Working bands in main proposal §3.4 |
| Screw | **25 mm Ø, 10 mm lead ball screw, ground C7, η ≈ 0.90, with a safety nut** | — |
| Screw torque | **2.12 N·m continuous**, 2.65 N·m peak | 1 200 × 0.010 / (2π × 0.90) |
| Motor | 48 V BLDC direct drive, **2.5 N·m continuous / 7.5 N·m peak, 750 W**, absolute encoder, 900 rpm for 0.15 m/s | — |
| Speed | 0.15 m/s raise/lower; full 1.75 m stroke in **11.7 s** | — |
| **Load holding** | **Spring-applied, electrically-released brake, 5 N·m holding (2.4× the 2.12 N·m continuous driving torque, and ~6× the 0.79 N·m the suspended 554 N actually backdrives through a 10 mm lead), PLUS a sprung mechanical pawl on a toothed rack at 50 mm pitch, PLUS a safety nut on the screw** | **A 10 mm-lead ball screw is backdrivable and is NOT self-locking.** Holding a 56.5 kg deck above a worker is therefore a *safety function* implemented in hardware three times over, and nowhere in this document is a backdrivable screw described as self-locking |
| Guidance | Two open 90° vee tracks, stainless washdown class, carriages at **260 mm spacing**, 400 mm inter-stage overlap | This, not the screw, is the stiffness driver (§5.3) |
| Stage-2 overhang | Arm deck CoG **0.30 m** forward of the guide plane | Sets the carriage couple in §5.3 |
| Cable management | Steel-reinforced energy chain in a vertical rolling loop, 1.0 m chain travel with a 2:1 pulley multiplier, bend radius ≥10× cable OD, separate channels for 48 V/50 A power, the arm's unspliced factory umbilical, flex Cat6A, 6 mm PU air and the disinfectant line; cables flex-rated ≥2 × 10⁶ cycles | At ~1 500 strokes/day, 2 × 10⁶ cycles ≈ 3.6 years, so chain and cable inspection is a scheduled task, not a hope |
| Hard limits | Software limit 150 mm below the surveyed crop wire; independent hard limit switch below that; mechanical end stop below that | Crop wire at 3.5–4.2 m |

**Load-holding verification is a test, not a claim:** a **24 h static creep test** at 1.5 × rated load with power removed, brake applied and pawl engaged, acceptance **≤1.0 mm total movement**, plus a drop test with the brake deliberately failed to prove the pawl catches within one tooth pitch. Both are traced to the risk file as a falling-load hazard under ISO 12100.

### 5.3 Stiffness, deflection and the frequency contradiction

Deflection at full extension, with 5 kg at 700 mm reach in the worst arm pose, worked in three parts:

1. **Guide-wheel compliance.** The 0.30 m overhang of a 554 N load produces a couple of 554 × 0.30 = **166 N·m**, reacted by two carriages 0.260 m apart: **±639 N per carriage**. At an estimated 0.05 mm of radial deflection per wheel set at that load, the stage tilts 2 × 0.05 / 260 = **3.8 × 10⁻⁴ rad**, which at 1.0 m above the carriage pair is **0.38 mm**.
2. **Stage-2 column bending.** Treat the upper stage as a 120 × 120 × 4 mm aluminium cantilever of free length 1.20 m: I = (0.120⁴ − 0.112⁴)/12 = **4.17 × 10⁻⁶ m⁴**, E = 70 GPa, EI = **292 kN·m²**. Tip deflection from the 554 N end load = PL³/3EI = 554 × 1.728 / (3 × 292 000) = **1.09 mm**; from the 166 N·m overhang moment = ML²/2EI = 166 × 1.44 / (2 × 292 000) = **0.41 mm**.
3. **Stage-1 column and base flange.** Same section, 0.95 m effective, carrying the same end load and the accumulated moment: **≈0.9 mm**, plus **0.3 mm** at the base flange and torsion box.

**Total static deflection ≈ 3.1 mm**, against the ≤8 mm budget in main proposal §3.4. That looks comfortable, and it is not, because of the frequency requirement:

> First mode f₁ = (1/2π)·√(k/m). With m = 56.5 kg, the ≥9 Hz target needs k ≥ (2π × 9)² × 56.5 = **181 kN/m**, i.e. a deflection under the 554 N static load of **≤3.1 mm**. A design that just meets the ≤8 mm deflection budget has k = 69 kN/m and f₁ = **5.6 Hz** — it fails the frequency requirement by a wide margin.

**The ≤8 mm deflection figure and the ≥9 Hz figure in main proposal §3.4 are therefore not simultaneously satisfiable, and the frequency requirement is the binding one.** We restate the mast stiffness requirement as **≤3.1 mm at full extension under 554 N, measured with the stabiliser legs deployed and the suspension locked out**, which delivers both, and we flag this as a tightening of the parent requirement rather than a deviation from it. The computed 3.1 mm sits exactly on that line, so the mast carries a stiffness contingency: 150 × 150 × 4 mm sections are the fallback (I rises 2.0×, deflection falls to ~1.8 mm, f₁ ≈ 11.8 Hz) at a cost of ~6 kg and 30 mm of width, and the decision is taken on the first measured prototype rather than on this calculation.

On tyres with the suspension unlocked, the loaded mast-head mode drops to an estimated **4–6 Hz** because the tyre and suspension compliance dominates — which is precisely why high work happens on legs. Dynamics are then handled honestly rather than wished away: jerk-limited trajectories (≤4 m/s³ at the TCP), and a **settle-and-shoot** policy where every image and every stem-diameter measurement is gated by a mast-head accelerometer quiet window (<0.05 m/s² for 100 ms), costing **0.6–1.2 s per imaging station on legs and 1.0–1.8 s on tyres**.

### 5.4 Stabiliser legs

| Parameter | Specification | Basis |
|---|---|---|
| Count and type | 4 × electric screw jack, self-locking trapezoidal screw, swing-down-and-out geometry with the leg arm travelling **below 0.40 m** | The screw is self-locking here because it is slow and low-lead — the opposite trade from the mast screw, and stated so the two are not confused |
| Lateral span | **1.10 m nominal; 0.66 m narrow stance; 1.45 m wide stance** — selected per block from the surveyed clear floor width below 0.45 m | §4.5. Main proposal §3.3 quotes 1.25 m × 1.35 m; we carry 1.10 m nominal because it is what a 0.95–1.20 m clear floor actually allows, and publish the margin at each span rather than a single number |
| Longitudinal span | **1.35 m** | §4.5 |
| Stroke / speed | 180 mm usable stroke at **15 mm/s** | Accommodates ±30 mm of floor undulation plus 100 mm of chassis lift |
| Capacity | **2.5 kN per leg** static, ≥1.5 kN at the design case with the overturning share | §4.5 foot-load check (1.05–1.15 kN nominal + 268 N shift) |
| Feet | 120 mm Ø swivel pad standard (**106 kPa at 1.2 kN**); **200 mm Ø bog pad standard on sand and soil blocks (38 kPa)** | §4.5 |
| Sensing | Per-leg **load cell** (contact and load-share proof) + absolute leg-position encoder + stowed proof switch | Feeds the leg-position and load proofs that gate the mast permissive |
| Materials | SS316L screw and nut housing, aluminium leg arm with duplex finish, UHMW screw wiper and a bellows boot, drain at the lowest point | The leg screw is the dirtiest moving thread on the machine |
| Power | 4 × 60 W, 12–18 s per deploy or retract, ~1.5 % duty, **zero holding power** (self-locking) | Main proposal §3.6 |

### 5.5 Deploy, level, raise — sequence and interlocks

```mermaid
flowchart TD
  S0[Arrive at station, mast stowed] --> S1[Stop, brakes applied, drive torque zeroed]
  S1 --> S2[Footprint check: scanners clear of people, front-down camera clears drip lines and pegs]
  S2 --> S3[Suspension lock-out engages, 4 lock proofs]
  S3 --> S4[Stance selected from the block tag: narrow / nominal / wide]
  S4 --> S5[4 legs swing out below 0.40 m, then extend at 15 mm/s to contact]
  S5 --> S6[Level to <=0.5 deg pitch and roll; tyres unloaded to <=15 percent of gross]
  S6 -->|all proofs good| S7[Mast permissive granted, mast raises]
  S6 -->|leg at full stroke or load < 400 N| S8[Retract, move 0.3 m, retry once, then flag station]
  S7 --> S9[Work the stance: all targets in this pose planned and executed together]
  S9 --> S10[Mast lowers below 1.5 m, legs retract, suspension released, drive permissive restored]
```

| Step | Action | Proof / abort condition |
|---|---|---|
| 1 | Stop at the station; service brakes applied; drive torque zeroed | Zero-speed proof from two independent encoder channels |
| 2 | Safety scanners confirm the leg footprints are clear of people and objects; front-down camera clears the footprint of drip laterals, drippers, pegs and slab edges against the farm map; audible and light warning | Any intrusion or any mapped obstruction in the footprint → sequence aborts and the station is re-planned 0.3 m along the row |
| 3 | Suspension lock-out engages | Lock proof switch per corner |
| 4 | Stance selected from the block's surveyed clear-floor tag | A block with no valid tag defaults to **narrow stance**, which caps work height — the fail-safe direction |
| 5 | Legs swing out (arms below 0.40 m) then extend at 15 mm/s to ground contact | Contact detected per leg by load cell at **≥200 N** |
| 6 | Legs continue until the **tyres carry ≤15 % of gross mass** and the chassis is level to **≤0.5° pitch and roll** | Per-leg load cells plus IMU. Leg at full stroke, or a settled load below **400 N** indicating soft ground under that corner → **retract, move 0.3 m, retry once, then flag the station** |
| 7 | Mast permissive granted; mast raises | Permissive is a hard-wired function of the leg-position proofs, the load-cell proofs and the stance tag (SF-12) |
| 8 | Work proceeds; leg load cells, IMU and the FA monitor are evaluated continuously | Load shift >25 % on any leg, tilt deviation >0.5°, or FA margin below the stance's threshold → arm stop and mast retract |
| 9 | Mast lowers below 1.5 m; legs retract; suspension lock releases; drive permissive restored | Leg-stowed proof is a hard condition of the drive permissive |

Deployment and retraction cost **12–18 s each way, about 30 s per high-work station**, which is why the planner **batches work by stance**: every target reachable from one leg-down pose is executed before the legs stow. Stance planning, not raw cycle time, is what keeps this penalty small.

**Interlock set, with the ones that are hard-wired identified as such:**

| ID | Interlock | Implementation | Target |
|---|---|---|---|
| SF-04 | Mast load holding: brake applied and pawl engaged whenever the mast axis is not commanded | Hard-wired in the safety controller; brake and pawl are both spring-applied | PL d |
| SF-10 | **No drive motion with the mast above 1.5 m or the arm unstowed** (0.1 m/s creep excepted, on level tagged-firm surfaces only) | Hard-wired: mast absolute encoder + arm-stowed proof in series with the drive permissive | PL d |
| SF-11 | No mast motion above 1.5 m with the legs not deployed, levelled and load-proven | Hard-wired: leg-position + load-cell proofs | PL d |
| SF-12 | Mast permissive includes the stance tag: narrow stance caps the mast at 1.8 m head height | Safety controller, farm-map tag as a signed input | PL c |
| SF-13 | **FA stability margin monitor** at 100 Hz on live mast height, arm pose and payload; de-rates arm speed, then inhibits poses, then retracts | Safety MCU, not the ROS 2 layer — a planner fault must not be able to defeat it | PL c |
| SF-14 | Tilt interlock: >6° chassis tilt on tyres, or >0.5° deviation on legs, stops motion | Two independent MEMS inclinometers | PL d |
| SF-15 | Leg-stowed proof in series with the drive permissive | Hard-wired switch per leg | PL d |
| SF-16 | Mast upper limit 150 mm below the surveyed crop wire, with an independent hard limit switch | Software + hard-wired switch | PL c |

The division of labour matters: **SF-10, SF-11, SF-14 and SF-15 are hard-wired proofs that a software fault cannot defeat**, while SF-13 is a computed guardrail that de-rates and inhibits. We do not rely on the computed one to prevent a tip-over; we rely on it to keep the machine away from the poses where the hard-wired ones would have to act.

---

## 6 Arms

### 6.1 Derived requirements

From the task set, the crop geometry and the mast envelope of §5:

| Requirement | Value | Why |
|---|---|---|
| Reach | **0.80–1.00 m** | The crop wall is 0.40–0.60 m from the path centreline; a longer arm does not help, because the mast and the ±0.25 m linear axis supply the workspace extension, and a longer arm costs stiffness and mass at the top of the mast |
| Continuous payload at 0.80 m extension | **≥3.5 kg** with the CoG offsets of main proposal §4.4 (worst tool: truss harvester, 3.55 kg at 165 mm CoG offset, 6.3 N·m dynamic wrist moment) | Published *peak at flange* ratings are not the design figure; the payload-versus-CoG chart is |
| Repeatability | **≤±0.2 mm** | Not the binding constraint: the perception-plus-calibration budget is ±3–5 mm at the target. An arm quoting ±0.02 mm is not ten times better at this job than one quoting ±0.1 mm |
| DoF | **6**, with the mast and the linear axis as the redundant degrees of freedom | §6.3 |
| Force sensing | Wrist F/T, or ≥500 Hz joint torque / current feedback | Force-limited contact with fruit and petioles |
| Mass | **≤25 kg** for the mast-mounted arm | §5.2 allows 33.5 kg of the 56.5 kg moving mass for the arm, so a 22 kg arm leaves real headroom and a 33.5 kg arm consumes all of it |
| Software | Production-grade ROS 2 driver, MoveIt 2 support | Main proposal §8 |
| Environment | 15–45 °C, 40–95 % RH **with condensation**, fertigation water, disinfectant and pesticide aerosol | §6.5 — and no candidate's datasheet covers it |

### 6.2 Candidate comparison

Figures are manufacturer datasheet values except where marked. Cells marked *n/p* are not published by the manufacturer and are **not** guessed; cells marked *conflicting* carry contradictory values across sources and should not be quoted either way until the manufacturer confirms them.

| Arm class | DoF | Reach | Payload (peak at flange) | Repeatability | IP | Mass | Stated environment | ROS 2 | Reference |
|---|---|---|---|---|---|---|---|---|---|
| **Doosan E0509** (E-Series) | 6 | 900 mm | 5.0 kg | ±0.05 mm | **IP66** plus a food-zone hygiene certification; the maker states hygiene is achieved without robot jackets | *n/p* | *n/p* | `dsr` ROS 2 packages exist; maturity on current distributions **unverified** | [E0509](https://www.doosanrobotics.com/en/product-solutions/product/e-series/e0509) |
| **Fairino FR5** | 6 | 922 mm | 5.0 kg (7 kg max) | ±0.02 mm | IP54 standard, **IP65 option** | 22 kg | 0–45 °C, ≤90 % RH **non-condensing** | Python / C++ / C# / ROS / ROS 2 SDK | [product catalogue](https://fairino-doc-de.readthedocs.io/latest/_downloads/bd8a0e09a044448752c2d1bc3273832e/FAIRINO%20Product%20Catalogue.pdf) |
| **UR7e-920** (the model formerly named UR5e) | 6 | 850 mm (e-Series) / 920 mm (current generation) | **7.5 kg** | ±0.03 mm | IP54 arm | 20.6 kg | not published on the product page | Manufacturer-maintained ROS 2 driver — the most mature in the class | [UR7e datasheet](https://www.universal-robots.com/manuals/latest/en/datasheets/ur7e/) |
| **JAKA Zu 7** | 6 | 819 mm | 7.0 kg | ±0.02–0.03 mm | IP54 | 22 kg | *n/p* | claimed | [specification listing](https://qviro.com/product/jaka/zu-7-3/specifications) — third-party, to be confirmed against the maker's datasheet |
| **Kassow KR810** | **7** | 850 mm (family to 1 800 mm) | 5 kg (family to 18 kg) | ±0.1 mm | IP54 | *n/p* | 0–45 °C | *n/p* | [7-axis datasheet](https://cdn.shopify.com/s/files/1/0466/0615/5935/files/DataSheet_KassowRobots7axisCobots_160920.pdf) |
| **UFactory xArm 6 / xArm 7** | 6 / 7 | 700 mm | 5.0 / 3.5 kg | ±0.1 mm | **conflicting: IP40 on the product pages versus IP54 on the series datasheet — unresolved** | 12.5 / 14.3 kg | 0–50 °C | Open SDK plus ROS and ROS 2 packages | [series datasheet](https://media.distrelec.com/Web/Downloads/_t/ds/UFactory_xArm_eng_tds.pdf) |
| **Kinova Gen3** (6 / 7 DoF) | 6 / 7 | 891 / 902 mm | 4 kg mid-range (2 kg full-range) | *n/p* | **IP33** | 7.2 / 8.2 kg | *n/p* | `ros2_kortex` plus MoveIt 2, 1 kHz joint-torque control | [one-pager](https://www.kinovarobotics.com/uploads/Kinova_Onepager_Gen3_2026_EN.pdf), [driver](https://github.com/Kinovarobotics/ros2_kortex) |

**The single most important finding in this section: no mainstream 0.8–1.0 m / 5 kg collaborative arm is rated above IP54 except the Doosan E-Series E0509 at IP66.** Everything else is IP54, IP40, IP33 or lower, and essentially every datasheet in the class caps the operating environment at ≤90 % RH **non-condensing**, 0–45/50 °C. The site is 15–45 °C, 40–95 % RH **with condensation**, plus fertigation water, disinfectant and fogged pesticide. **No arm in this class is datasheet-compliant with this environment**, and any document that implies otherwise has not read the datasheets. Arm environmental protection is therefore an engineered subsystem of ours (§6.5), not a specification that can be bought.

A naming point that matters for document hygiene: the UR5e and UR10e names are superseded by **UR7e and UR12e**, matching their actual payloads (7.5 / 12.5 kg) with the mechanics unchanged; the current line is UR3e-540 / UR7e-920 / UR12e-1300. Main proposal §4.3 writes "UR5e class"; this document uses the current names for the same hardware.

### 6.3 Six or seven degrees of freedom

Seven-DoF redundancy is intuitively attractive in foliage, and the evidence does not support paying for it here:

- In the sweet-pepper harvesting work, goal-configuration success rose from **63 % to 84 %** by **shrinking the end-effector and widening stem spacing** — the binding constraint was tool envelope and crop geometry, not arm redundancy ([Bac, end-effector field tests and thesis](https://edepot.wur.nl/327202)).
- Every 7-DoF candidate verified above is **IP54 or lower**, so redundancy is bought at the cost of the parameter that actually kills arms in this environment.
- The mast (1.75 m of travel) and the per-arm ±0.25 m linear axis already supply the redundancy; the selective-harvesting literature calls this workspace extension ([selective-harvesting review](https://arxiv.org/abs/2304.09617)).

**Decision: 6 DoF, with the mast and the linear axis as the redundant axes.** No change to the baseline.

### 6.4 Recommendation — pilot versus production

| Phase | Tool arm (cutting, harvesting, force-controlled work) | Assist / sensing arm | Rationale |
|---|---|---|---|
| **Pilot (P1: prototype and first bay)** | **xArm 6 class** with the ±0.25 m linear axis compensating the 700 mm reach | **xArm 6 class** | Fastest iteration, open SDK; two identical units mean one spares set and one MoveIt configuration while tool envelopes and cycle times are still changing. Its unresolved IP rating is acceptable **only** because P1 runs behind the dewpoint interlock of §6.5 on a shorter duty day |
| **Production (P2/P3)** | **Doosan E0509 class — IP66 with food-zone hygiene certification, 900 mm, 5 kg, ±0.05 mm** | **Fairino FR5 class with the IP65 option — 922 mm, ±0.02 mm, 7 kg peak for a heavy camera tool, documented ROS 2 SDK** | The only verified IP66 arm in class goes where the sap, blades and disinfectant are; the longest-reach, highest-precision IP65 arm goes where the sensors are. ±0.05 mm versus ±0.02 mm is irrelevant against a ±3–5 mm canopy localisation error, so precision is spent where it is measurable and ingress protection where it decides survival |
| Alternate | **UR7e-920** (IP54, 7.5 kg, 20.6 kg) or **JAKA Zu 7** (IP54) | as above | Taken if ecosystem maturity and service depth outweigh the IP step down; the hardening of §6.5 then becomes mandatory rather than advisable |
| Rejected on environment | Kinova Gen3 (IP33), Gen3 Lite (IP22); xArm family for production (700 mm reach, ±0.1 mm, IP unresolved) | | The Kinova torque control and mass are excellent and it remains the right research seat, but IP33 in a condensing house is not a production decision |

**The cost of the asymmetric pair is stated, not hidden:** two driver stacks, two spares sets, two MoveIt configurations and two sets of joint-seal consumables. If the client requires identical arms for serviceability, the fallback is **two FR5-class arms at IP65**, accepting that the cutting arm is then one step down on ingress and that its seal-replacement interval shortens.

Selection is final only once each candidate's **published payload-versus-CoG chart** has been checked against the worst tool case in main proposal §4.4 (3.55 kg at a 165 mm CoG offset, 6.3 N·m dynamic wrist moment, near full extension). Mass alone does not size this arm, and if no candidate clears 6.3 N·m continuously in the required pose, the documented fallback is single-fruit picking on tomato with truss picking deferred to a chassis-mounted catcher.

**Two arms on one base is supported by third-party evidence, not only by preference:** bi-manual operation, with one arm moving occlusions while the other picks, is explicitly recommended in the harvesting literature ([selective-harvesting review](https://arxiv.org/abs/2304.09617)), and a commercial greenhouse harvesting platform uses **extensible multiple arms specifically to raise harvest speed** ([GRoW project record](https://cordis.europa.eu/project/id/827511)). What that evidence does **not** do is justify the second arm's 87 kg of arms-plus-control-boxes on a wheeled base, which is why main proposal §4.2 keeps it behind a measured kill criterion and why §4.4 here carries the single-arm P1 configuration as a first-class mass case.

### 6.5 Environmental hardening — what we do, and what we explicitly do not do

| Measure | Specification | Note |
|---|---|---|
| Dewpoint interlock | **No arm motion unless the dewpoint margin at the arm housing is ≥2.0 K** (on-arm RH/T sensor plus the fixed network). Below that, drive-by non-contact sensing only | The primary control, and it costs working hours — stated rather than smoothed |
| Heated, dehumidified dock | Arm parked warm at 35–40 % RH; forced-dry for 10 minutes after any wet-canopy excursion | Keeps the arm above dewpoint overnight, which is when condensation actually forms |
| Splash protection | Rigid shoulder and elbow shrouds with downward drip edges; connectors on the underside with drip loops; no horizontal cable runs; arm bases above the gutter spray line | Rigid shrouds, because a loose cover is a snag hazard in a canopy full of twine |
| Condition monitoring | Internal humidity and leakage-current trending; joint friction and backlash estimated from current/torque signatures per robot-hour | A weekly insulation-resistance self-test cannot be run on an energised arm without an isolation scheme, so it is not specified |
| Consumables | Joint seals and dress-pack harnesses are consumables on a **12–18 month** interval, carried in the service plan | |
| **Not specified: positive-pressure purge into a bought arm** | | A 30–80 mbar purge requires an opening in the maker's sealed housing; no candidate publishes a purge port or a permissible internal pressure; an IP54 housing leaks far more than a small purge flow sustains; and the IP66 arm chosen for the wet role is precisely the one that must not be opened. Purge into an arm happens **only** with the maker's written approval and a provided port |
| **Not specified: pressurised bellows sleeve** | | A sleeve pressurises the sleeve, not the joint cavity, and adds exactly the snag hazard a canopy punishes |
| Route if condensation proves dominant | A full-arm jacket with dry-air flood of the jacket annulus, or an OEM-agreed sealed variant with a stated leak rate and desiccant regeneration duty | A funded engineering change gated by a damp-heat and condensation test, not a field discovery |

### 6.6 Mounting and reaction loads on a wheeled base

On a guided machine the arm's reaction is grounded through the guideway. Here it is grounded through the mast, the frame and either four tyres or four pads — so **every arm reaction is also a stability input**, and the arm planner is required to publish its worst-case reach poses into the safety controller (SF-13) rather than let them be discovered.

**Arm A on the mast carriage** — base-flange reactions in the worst pose (full 0.90 m horizontal extension, 5 kg payload plus a 3.5 kg tool):

| Case | Arithmetic | Base moment | Base shear / axial |
|---|---|---|---|
| Static gravity | payload + tool 8.5 kg × 9.81 × 0.90 = 75.1; distal links 8 kg × 9.81 × 0.55 = 43.2; proximal links 14 kg × 9.81 × 0.20 = 27.5 | **146 N·m** | 299 N axial |
| Category-2 protective stop at 5 m/s² | (8.5 + 8) kg × 5 × 0.90 ≈ 74 N·m, plus ≈16 N·m of proximal inertia | **236 N·m** | +83 N lateral |
| Category-0 stop at 10 m/s² | dynamic term doubled | **≈326 N·m** | +165 N lateral |
| Residual cut reaction (the shear's 250–400 N is reacted internally by the counter-grip jaw) | 50 N × 0.90 | +45 N·m | +50 N lateral |
| **Design case for the mount** | Category-0 stop + cut residual, × 1.25 | **465 N·m** | 300 N axial, 215 N lateral |

**What follows for the mount:**

- **Bolt pattern:** 4 × M10 A4-80 on a 150 mm PCD. Peak bolt tension ≈ 4M/(n·D) = 4 × 465 / (4 × 0.150) = **3.1 kN**, trivial against the fastener's proof load — so the joint is **not strength-governed**. It is governed by **slip and stiffness** and is therefore specified as a **slip-critical preloaded joint** with a machined spigot taking the shear (no shear through the bolt shank) and a **re-torque check in the maintenance schedule**, because preload loss under thermal cycling and vibration is the realistic failure mode.
- **Stiffness, which is the real requirement:** 0.1° of mount tilt at 0.90 m reach is **1.57 mm of TCP error** — a third of the perception error budget given away by a flexible plate. We specify **≤0.03° (0.5 mrad) of combined mount-plate and carriage tilt under the 146 N·m static case, i.e. ≤0.47 mm at the TCP**, achieved with a 20 mm machined plate tied into **both** vee-wheel carriages rather than bolted to one.
- **Dissimilar-metal detail:** cast-aluminium arm base, aluminium plate, A4/316 fasteners — the correct galvanic direction, with sleeve isolation washers and a non-metallic pad at the interface per §4.2.
- **Thermal growth:** 0.8 m of aluminium over a 30 K swing moves 0.56 mm (23.4 µm/m/K). Irrelevant to arm accuracy, since hand-eye calibration re-runs daily; it matters in the tool-change loop and is carried there explicitly (§7.3).

**Arm B on the fixed low mount at 0.62 m shoulder height** bolts directly to the frame torsion box, which is an order of magnitude stiffer than any mast carriage can be, and keeps 20 kg at 0.62 m instead of 2.15 m — worth 31 kg·m of CoG moment, the most effective stability improvement available on the machine for no added mass. It is the right home for stem diameter, root collar, substrate probes and crate handling, and it does that work **on the tyres with the suspension unlocked**, with no leg cycle at all.

**Reaction into the base, both stances:**

| Stance | Path | Consequence |
|---|---|---|
| On legs, nominal stance | 236 N·m / 1.10 m span = **215 N** of foot-load shift | Inside the ±268 N shift already carried in §4.5; no lift-off |
| On tyres, suspension unlocked, mast ≤1.5 m | 236 N·m across the 0.540 m track = **437 N** of wheel-load shift, into tyres that deflect several mm per 100 N of lateral load at 0.35 bar | **Not** a stability problem (§4.5 Case A) but an accuracy problem: the TCP moves while the arm stops. This is why the settle-and-shoot quiet window is 1.0–1.8 s on tyres against 0.6–1.2 s on legs |

**Self-collision and envelope.** Both arms, the mast, the energy chain and the tool rack share a 0.665 m-wide envelope. The planner carries the mast column, the rack, the sensor head, the crate bay and the opposite arm as collision geometry at all times, and the swept envelope of every planned pose is checked against the surveyed gutter, hoop, post and crop-wire volumes in the digital twin. **Neither arm is ever commanded outside the body envelope on the path side**, so a person walking the path is not struck by a laterally swinging arm; the crop side is where the arm works, and it is a keep-out for people whenever the robot is in a leg-down working stance.

---

## 7 Tool changer & on-robot tool rack

### 7.1 Coupling — options and choice

| Changer class | Rated payload | Coupled mass | Repeatability | Actuation and locking | Capture behaviour | Utilities | Reference |
|---|---|---|---|---|---|---|---|
| **ATI QC-11 class** | ~16 kg suggested | **~245 g** coupled pair | **~0.010 mm** | Pneumatic, patented **fail-safe** lock (holds on loss of air); hardened stainless locking parts; ~1 068 N lock force at 5.5 bar | **"No-touch" locking tolerates up to 1.5 mm of plate separation at 6 bar** | 6 × M5 / #10-32 pneumatic ports; electrical modules | [QC-11](https://ati-ia.com/Products/toolchanger/QC.aspx?ID=QC-11), [QC family manual](https://www.ati-ia.com/app_content/Documents/9610-20-2254.pdf) |
| OnRobot Quick Changer | 25 kg (dual 30 kg) | 200 g | ±0.02 mm | **Manual twist**, <5 s, 5 000 change cycles | n/a | ISO 9409-1; an I/O variant exists | [datasheet](https://onrobot.com/storage/datasheets/quick-changers/datasheet_quick_changers_v2.0_en.pdf) |
| Schunk SWS / CPS | 1.4–300 kg | — | — | Pneumatic, patented fail-safe lock | — | Fluid and electrical modules | [quick-change systems](https://schunk.com/us/en/jadonghwa-gisul/-/c/PUB_11563) |
| Stäubli MPS 015 | static 15 N·m, dynamic 52 N·m | — | quoted 0.0015 mm — **implausible for a pneumatic coupling, most likely 0.015 mm; flagged and not used** | Pneumatic 0.45–1.0 MPa; 0 to +50 °C | — | 4 module positions; the richest multi-media module set | [MPS overview](https://www.staubli.com/in/en/fluid-connectors/products/end-of-arm-tooling/automatic-robotic-tool-changers/model-overview.html) |
| Open-source truncated-cone changer (academic) | — | mostly printed | backlash-free by design | Male/female truncated cone, high moment resistance | **92/100 successful changes, ~16 s per change; all 8 failures caused by inaccurate arm position** | — | [CASE 2018 paper](https://goldberg.berkeley.edu/pubs/CASE2018-ron-tool-changer-submitted.pdf) |

**Choice: an ATI QC-11-class pneumatic fail-safe coupling, shrouded, in a downward-facing dock.** Three reasons, in order of weight:

1. **Capture tolerance, not repeatability, is what makes autonomous tool changing work in the field.** In the academic study above, 8 changes out of 100 failed and **every failure was arm positioning error**, not coupling error. A 1.5 mm no-touch locking window is therefore the decisive specification — a 0.01 mm-repeatable coupling is chosen for its tolerance of sloppiness, not for its precision.
2. **~245 g of coupled mass** on a 5 kg arm preserves tool payload that main proposal §4.4 has already spent.
3. **A fail-safe lock that holds on loss of air** is a safety requirement when the tool side carries a blade or a hot element.

**Two conditions on that choice, both of which the specification carries explicitly:**

- **The 1.5 mm window is quoted at 6 bar and the 1 068 N lock force at 5.5 bar.** The machine must therefore supply **≥6.0 bar at the changer**, with a **pressure-present interlock on every coupling and uncoupling**: no change is attempted below 6.0 bar, and a change in progress at falling pressure aborts to the locked state. A system that reaches only 4 bar has neither the quoted capture window nor the quoted lock force, and that would be a silent de-rate of the one specification this architecture rests on.
- **No IP rating is published for this coupling class**, so **shrouding is a design deliverable rather than an option**: a moulded silicone boot over the coupled joint, a dock face angled ≥15° so sap and condensate drain away from the master face, and a **dry-air blow-down of the master face before every coupling**.

**Tool-side interface standard.** Every tool presents an **ISO 9409-1** pattern. The manual-twist Quick Changer class (IP67, 200 g, ±0.02 mm) is retained **only** as the interface for hand-swapped depot tools; it is a manual device and cannot serve autonomous changing, and this document does not imply that it can.

**Pneumatics, designed once.** The changer, the compliant grippers and the blow-down all need air, so on-board compressed air is unavoidable: **oil-free compressor, receiver sized for the blow-down peak, coalescing filter, membrane or desiccant dryer with its 15–20 % purge loss counted, and an auto-drain**, at **≥6 bar at the changer and ≥7 bar at the receiver**. Because §6.5 explicitly does **not** specify a continuous arm purge, the air duty is intermittent — changer actuation, gripper actuation and roughly 0.25 Nl of blow-down per change — which keeps compressor duty and the pack energy share small. That is a direct benefit of the decision not to purge bought arms, and it is why the air system is not sized for continuous flow.

### 7.2 Utilities pass-through

| Service | Specification at the coupling | Notes |
|---|---|---|
| Logic / sensor power | 24 V DC, 2 A, fused per tool | |
| Tool charging bus | 48 V DC, **≤3 A** | **Deliberately current-limited.** The cauterising loop needs 120–180 W peak, and a cold start would draw up to 10 A — more than typical quick-change contacts allow. The loop therefore runs from a **tool-side supercapacitor bank charged at ≤3 A through the coupler**, so peak current never crosses the contacts |
| Fieldbus | CAN FD (tool identity, state, force channels) | Tool identity is read **before** the next task's permissive is granted, so a wrong tool is an event rather than a bad cut |
| Camera / high bandwidth | 1 × GigE or USB3 lane for the wrist camera | Shielded, shield bonded at the tool side only |
| Compressed air, actuation | 2 × 6 mm, ≥6 bar | Gripper and cutter actuation |
| Vacuum | 1 × 6 mm, 25–40 kPa | Supplied by an **electric rotary-vane / diaphragm pump at 60–90 W with a 0.5 l reservoir and a check valve**, not a venturi ejector: an ejector at 6 bar draws 50–100 Nl/min, i.e. 350–700 W of compressor shaft power, which is an unbudgeted load on a battery robot |
| Disinfectant | 1 × 4 mm PP/PVDF line, isolated by a tool-side valve | Wetted path per §4.2 |
| Protective earth / bond | Dedicated bonding contact, <0.1 Ω to the frame | Verified at every coupling |
| **Not passed through** | High-current heater supply, mains, any signal needing better determinism than CAN FD | A design rule, to hold down contact count and failure modes |

Every pass-through is proved at coupling: pressure present, 24 V present, bond resistance in range, tool identity read, tool self-test passed. A failed proof leaves the tool in the rack and raises an event.

### 7.3 Rack layout and the docking error budget

**Rack.** Eight slots on the crop-side flank, envelope **0.34 m wide × 0.62 m high × 0.70 m long**, carried **inside** the 0.665 m body envelope so the loaded machine still clears the narrowest surveyed path. Fully loaded mass 22 kg at a **+0.18 m lateral offset**, mounted low and balanced against the control boxes and compute enclosure on the opposite flank (§4.4) — on a wheeled base an off-centre 22 kg is a stability term and is declared into the stabiliser-leg load case, not treated as packaging.

| Per-slot feature | Specification |
|---|---|
| Cradle | SS316L V-cradle with UHMW liners, **floating on elastomer mounts with ±3.0 mm lateral and ±2.0 mm vertical compliance**, conical lead-in giving a **≥2 mm capture radius** |
| Drainage | Individual bunded HDPE drip tray, sloped, draining to the shared return tank — nothing drips onto the substrate or into the fertigation drain |
| Lid | Hinged, EPDM-gasketed, closed when the slot is occupied and the tool idle |
| Hygiene | Per-slot UV-C array and dry-air purge, applied **only to already-cleaned, already-dried tools** (§7.5) |
| Sensing | Tool-present switch, tool identity read, slot-empty confirmation before a change is commanded |

**Ten tools plus the assist gripper do not fit eight slots**, so the fit is by job configuration as set out in main proposal §4.6; two slots are permanent residents (survey imaging head, assist gripper) and the rest are depot-swapped at the dock.

**The docking error budget, and why the mast must be seated.** The rack sits on the chassis; the tool arm's base sits on the mast carriage. **The mast, the carriage and the frame are therefore all inside the docking loop**, against a 1.5 mm no-touch window — so a rack "rigidly referenced to the arm base" is not available on this architecture and is not claimed. The budget, with the mast **fully retracted and mechanically seated on its hard stop, legs deployed and suspension locked**:

| Term | Value (±) | Character |
|---|---|---|
| Arm repeatability | 0.05 mm | random |
| Changer repeatability | 0.01 mm | random |
| Rack cradle as-built position tolerance | 0.50 mm | systematic; calibrated out at commissioning |
| Mast hard-stop seating repeatability | 0.30 mm | random |
| Frame thermal growth, 0.8 m of aluminium over 30 K | 0.56 mm | systematic and slow; absorbed by a daily re-teach |
| Chassis flex under arm load at the change pose | 0.80 mm | systematic with pose, repeatable |
| **RSS of the rigid terms** | **1.14 mm** | — |

**1.14 mm against a 1.5 mm window is a 1.3× margin — not enough on its own**, which is precisely why the cradle floats ±3.0 mm and the lead-in is conical with a ≥2 mm capture radius. With the float, the demand on the rigid chain becomes "place the tool somewhere inside a ≥3 mm envelope", a **≥2.6× margin**, and the no-touch window becomes a comfortable condition instead of the thing the design hangs from.

**Hard rules that make the budget valid**, each an interlock rather than a procedure:

1. **Tool change only with the mast fully retracted and seated on its mechanical hard stop**, legs deployed, suspension locked out. No tool change at height, ever.
2. **Tool change only below 0.9 m of arm-base height**, in a taught change pose whose collision-free reachability is verified for each of the eight slots — a rack at 0.34–0.96 m and an arm base at ~0.65 m when seated is a reachable geometry, and it is proven by a pose check rather than assumed.
3. **Dry-air blow-down of the master face before every coupling**, logged.
4. **Daily re-teach of the eight rack poses** from the TCP check plate, which absorbs the thermal and as-built systematic terms.
5. **Three attempts, then stop:** a failed change retries twice with a 1 mm search spiral, then aborts the mission and raises an event. The machine is not allowed to grind at a coupling it cannot make.

Expected change time is **12–20 s** including blow-down, proofs and tool self-test — consistent with the ~16 s reported for the academic cone changer — and it is counted in the cycle times.

### 7.4 Rack layout

```
   crop side  ────────────────────────────────────────────►
   ┌──────────────────────────────────────────────┐  z = 960
   │  hinged gasketed lids, sloped, draining out  │
   ├────────┬────────┬────────┬────────┬──────────┤
   │ S1 e1  │ S2 asst│ S3  b  │ S4  a1 │  S5  c   │  slot bore 130 x 130,
   │ (res.) │ (res.) │ deleaf │ harv.  │  clip    │  pocket depth 300
   ├────────┼────────┼────────┼────────┴──────────┤
   │ S6  d  │ S7  e2 │ S8  h  │  STERILISATION    │
   │ caliper│ macro  │ sampler│  DOCK   (7.5)     │
   ├────────┴────────┴────────┴───────────────────┤  z = 340
   │ bunded HDPE trays, sloped 3 deg, draining to │
   │ a common 3 L return tank, level sensed       │  z = 300
   └──────────────────────────────────────────────┘
     <--- 700 mm along the flank --->   <--- 340 mm outboard --->
     every cradle floats +/-3.0 mm lateral, +/-2.0 mm vertical,
     conical lead-in, >=2 mm capture radius
```

### 7.5 Sterilisation dock

**The problem, with the evidence.** Tool-mediated mechanical transmission is the established high-risk route for tobamoviruses including ToBRFV, which is exactly the threat that cutting and contact tools create. Horticultural extension practice for between-cut tool disinfection uses **70–75 % ethanol or isopropanol** (fast-acting, short contact), **~10 % hypochlorite** (corrosive to steel, needs a rinse, degrades in storage), quaternary ammonium compounds, and peroxide or peroxyacetic products — and, critically, **all of them are inactivated by organic matter, so sap and debris must be physically removed first** ([Univ. of Missouri IPM](https://ipm.missouri.edu/MEG/2018/1/cleaning_pruning_tools), [Univ. of Minnesota Extension](https://blog-fruit-vegetable-ipm.extension.umn.edu/2018/10/how-to-disinfect-tools-and-equipment.html), [Univ. of Arizona Extension](https://extension.arizona.edu/sites/extension.arizona.edu/files/attachment/SanitizingTools.pdf)).

**Architecture: three stages, in this order, inside a closed cup.**

| Stage | Mechanism | Specification |
|---|---|---|
| 1. **Mechanical scrub and rinse** | Rotating nylon brush plus a wiper lip and a low-volume rinse jet | **This is the stage most designs omit and the one that makes the others work.** A single dip into a sap-fouled bath is worse than nothing: it inoculates the bath and then every blade that follows |
| 2. **Disinfect** | Dosed spray into the closed cup, dwell per the chemistry, no free release | Chemistry per §7.6 |
| 3. **Forced dry** | Dry-air jet to visibly dry, then the slot's dry-air purge | A wet tool returning to the rack is both a cross-contamination route and a corrosion route |

**Containment is a hard requirement: closed cup with a used-fluid return tank, and no designed release onto the substrate or into the drain-water stream — verified by a leak and overflow test at commissioning and by the return-tank level sensor in service.** This is not fastidiousness — the drain EC and pH sensors in the fixed network would otherwise read our disinfectant, and fertigation recirculation would carry it to the roots.

**Thermal sterilisation as the primary method, with its honest caveat.** Resistive heating of the blade or cutting wire to a sterilising temperature needs **no consumable, causes no corrosion and produces no effluent**, and it is the same physics as the thermal peduncle cut — so one heated-element design serves as both cutter and steriliser. Thermal cutting is documented in the harvesting literature for cucumber, with reported benefits of **reducing infection spread between plants and improving fruit shelf life** ([selective-harvesting review](https://arxiv.org/abs/2304.09617)). **What is not documented is the inactivation achieved on a sap-smeared blade**: charred sap shields virions, and element temperature is not contact-surface temperature on a wet 14 mm petiole. We therefore hold thermal sterilisation to **exactly the standard we hold UV-C to**:

> **Validation gate.** An inoculated-blade bioassay at realistic sap loading, with RT-qPCR plus an infectivity assay on a susceptible indicator host, and a **stated log-reduction acceptance criterion**. Until that gate is passed, **"self-sterilising by design" is not claimed**, and the de-leafing and sampling tools carry a **per-plant replaceable die or single-use punch tip** in quarantine and suspect-virus blocks.

**UV-C is secondary only.** No verified dose data exists for virus inactivation on a sap-smeared blade, and UV-C is shadowed by crevices and absorbed by a sap film. The per-slot arrays therefore treat **already-cleaned, already-dried** tools as a cabinet-level secondary measure, and no part of the biosecurity argument rests on them.

### 7.6 Chemistry and materials zoning — resolving the conflict rather than hiding it

There is a real conflict here and it must be resolved in the right direction. Hypochlorite attacks stainless steel, the changer's hardened locking parts and anodised aluminium — **neither 304 nor 316 is recommended for continuous hypochlorite service**, and commercial hypochlorite also carries large free chloride ([ASSDA chlorine versus chloride](https://assda.asn.au/stainless-steel/grade-selection/chlorine-vs-chloride), [trap-corrosion white paper](https://orf.od.nih.gov/TechnicalResources/Documents/DTR%20White%20Papers/FinalTrapCorrosionWhitePaperdocsanitized_508.pdf)). The tempting conclusion is to restrict the machine to alcohol. **That is the wrong conclusion, because alcohol is the chemistry least trusted against tobamoviruses — the exact pathogen group this machine exists to manage.** Allowing a materials decision to override a pathology requirement would defeat the mission.

**Resolution: zone the materials so an efficacious chemistry stays available.**

| Zone | Materials | Admissible chemistry |
|---|---|---|
| Sterilisation-cup wetted path, lines, nozzles, valves, return tank | **CPVC / PVDF / FKM / HDPE**, with duplex 2205 only where a metal is unavoidable | **Hypochlorite, peroxide/peroxyacetic, quats and alcohol are all admissible** — the wetted path is specified so that the pathology requirement, not the metallurgy, chooses |
| Blade and die contact faces | Hardened stainless, **rinse-and-dry stage mandatory after any chloride chemistry**, replaceable as a consumable | Peroxide primary; hypochlorite permitted with rinse and dry; thermal primary where validated |
| Changer locking parts, actuators, anodised aluminium, arm surfaces | — | **No hypochlorite, ever.** Shrouded and physically excluded from the cup's spray envelope by geometry, not by procedure |
| House-level cleaning under the client's own SOP | — | Whatever that SOP mandates, including hypochlorite or a peroxygen product. The **robot's tool station is a separate, contained system**, and that distinction is stated explicitly so it does not read as deviating from the client's protocol |

**The statement that goes with this:** if the client's plant-health owner requires a chemistry the cup cannot run, or if the thermal validation gate is not passed, then **per-plant blade or die exchange becomes mandatory in the affected blocks** and the de-leafing cadence drops accordingly. That is a throughput consequence to be stated and scheduled, not a risk to be absorbed silently.

## 8 End-effectors

### 8.0 The common tool contract — envelope, mass, materials and what every tool must prove

Ten working tools plus an assist gripper share two arms, one tool changer interface, one dried-air supply, one fluid circuit and one sterilisation station. They are therefore not designed independently. This subsection fixes what every tool in §8.1–§8.9 must obey; the per-tool subsections then only state where they sit inside it, where they push against it, and where they fail.

**Design-order rule, stated first because it overrides everything else in this section.** The external envelope of a tool is frozen *before* its mechanism is designed, not after. The evidence is unusually direct: in the CROPS/SWEEPER sweet-pepper lineage, goal-configuration success rose from **63 % to 84 %** purely by shrinking the end-effector and widening stem spacing — the binding constraint was tool bulk and crop geometry, not arm kinematics or gripper cleverness ([Bac PhD thesis](https://edepot.wur.nl/327202), [CROPS final report](https://edepot.wur.nl/361850)). A tool that is 20 mm too fat in a 0.25–0.33 m stem pitch does not fail gracefully; it simply cannot reach a usable fraction of the targets. Every tool below therefore carries a declared external envelope as a requirement, and the mechanism is packaged inside it or features are deleted.

#### 8.0.1 Envelope and mass budget

| Constraint | Value | Basis / consequence |
|---|---|---|
| Max tool mass (excluding changer tool-side plate and dress pack) | **2.00 kg** | Set by the wrist-moment budget in main proposal §4.4, not by arm payload. The heaviest tool in the set is a3 at 1.90 kg |
| Changer tool-side plate + flange dress pack | 0.45 kg + 0.20 kg (common to all tools) | Main proposal §4.4 |
| Worst-case wrist moment | **6.3 N·m dynamic** (a1 carrying a 1.20 kg truss at a 165 mm CoG offset) | Main proposal §4.4. This is the governing number for arm selection, and it is why the assist arm — not the tool arm — carries truss weight during the cut |
| Max swept width of any tool, closed, measured across the widest point | **95 mm** | Derived from the 0.25–0.33 m stem pitch and the need to enter between two stems and a support string without contacting either. At the tightest 0.25 m pitch a 95 mm tool centred in the gap leaves (250 − 95)/2 = **77.5 mm per side** before the support string, the leaf mass of both neighbours and the neighbouring fruit are subtracted — and it is those, not the bare stem pitch, that consume the margin |
| Max tool length, flange face to working tip | **190 mm** for harvest and cutting tools; **230 mm** for e2 (optical barrel) | **Declared deviation:** a 150 mm harvest-tool length would be preferable for canopy access but does not close — a peduncle cutter above the fingers, a retention basket and a separator mechanism cannot be stacked in 150 mm without deleting the basket. 190 mm is specified instead, and the CoG offsets in main proposal §4.4 (150–180 mm for harvest tools) are consistent with 190 mm, not with 150 mm |
| Max tool tip radius of any protruding feature | 3 mm, fully radiused, no sharp lug or fastener head in the plant-facing hemisphere | Snag on twine, trusses and plant clips is the number-one mechanical risk in a high-wire canopy (main proposal §3.4) |
| Stowed-in-rack envelope | ≤ 0.145 m wide × 0.26 m long per slot (8 slots in 0.34 × 0.62 × 0.70 m, main proposal §4.6) | Tools that do not fit a rack slot with their shroud and drip tray are not autonomous-changeable and become depot-swap items |

**Packaging risk, declared.** The harvest tool (§8.1) is the only tool where the envelope is genuinely tight: 95 mm of closed width and 190 mm of length must contain compliant fingers, a peduncle cutter, a separator mechanism, a retention basket, a wrist camera and three force channels, at ≤1.90 kg. This may not close. The deletion order, agreed in advance so it is not re-argued under schedule pressure, is: (1) separator leaves reduce from six to three; (2) the wrist camera moves off the tool onto a side-looking boom on the same flange; (3) the retention basket becomes a chassis-mounted catcher and the tool reverts to pick-and-place, accepting the cycle-time penalty quantified in §8.1.6. Carried as a risk in §14.

#### 8.0.2 Materials policy for tools

The tools occupy three different material regimes and the single most common design error is to use one policy for all three.

| Regime | Which tools / parts | Specified materials | Why not something else |
|---|---|---|---|
| **Produce-contact** (touches fruit that goes into a crate) | a1/a2/a3 fingers, cradles, cups, baskets, chutes; crate interfaces | **SS316L at mill finish** (cold-rolled sheet is typically Ra 0.2–0.5 µm, inside the Ra 0.8 µm hygienic limit, so no mechanical polishing step is specified); food-grade silicone or TPU for compliant fingers; EU 10/2011 + 21 CFR 177 compliant polymer liners and dry-running bushes of the iglidur A160/A181/A500 class | Below Ra 0.8 µm, surface topography no longer affects cleanability, so specifying a polish buys no cleanability and only adds a process step ([Southampton review on stainless finish vs cleanability](https://eprints.soton.ac.uk/199703/1/3.S14StainlessSteelFST10.pdf), [3-A hygienic design techniques](https://my.3-a.org/Portals/93/Documents/Annual%20Meetings%20Presentations/May1_Basics_02_Hygienic%20Design%20Considerations%20and%20Techniques.pdf)). Dry-running polymer bushes also remove the grease-migration-into-fruit path entirely ([igus food-contact plain bearing materials](https://www.igus.eu/plain-bearing/materials/food-contact), [iglidur materials for food contact](https://igus.co.uk/info/iglidur-materials-for-contact-with-food)). Documentation deliverable is an EU 10/2011 Declaration of Compliance plus a 21 CFR 177 statement per material, not a vendor assurance ([EC food-contact legislation](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en), [UL food-contact materials white paper](https://crs.ul.com/wp-content/uploads/sites/55/2020/10/EN_UL_FoodContactMaterials_Whitepaper.pdf)) |
| **Cut edges and heated contact surfaces** | peduncle blades, de-leaf shear blades, punch tips, cauterising loop, anvils | **Martensitic stainless (1.4125 / 440C class) hardened 56–58 HRC**, or cermet-coated tool steel; nichrome 80/20 for the loop; PEEK or UHMW-PE anvils | This is the hard trade in the whole section and it is forced by physics, not preference. An edge that holds a clean green-tissue cut and that can be **induction-heated** must be ferromagnetic and hard; austenitic 316L is neither (it is non-magnetic and will not take a lasting edge at useful hardness). Martensitic stainless in turn has materially worse chloride pitting resistance than 316L. **Therefore the blade material that can take an edge and take induction cannot take hypochlorite** — which is precisely why dry heat is the primary per-plant sterilisation method in §8.9 and in main proposal §4.8, and why hypochlorite is confined to the station's own wetted path and to non-blade parts. Plated edges are prohibited: plating spalls under repeated 250 °C thermal cycling |
| **Wet, chemically loaded, non-produce-contact** | tool bodies, shrouds, sterilisation-station wetted path, sprayer fluid circuit | **SS316L** structure and fasteners; CPVC/PVDF/PP/HDPE fluid-wetted plastics; **peroxide-cured food-grade EPDM** for static gaskets and lids; **FKM** for the sprayer fluid path, the changer sealing face and any gland inside sprayer splash range; black-dyed MJF/SLS **PA12** for printed shrouds and housings | EPDM is validated in hypochlorite and explicitly suited to peroxide/peracetic chemistry but is poor against oils; FKM has the chemical breadth for pesticide carriers where EPDM fails; NBR is excluded outright against oxidisers; silicone is a soft/thermal seal only, not a general disinfected-robot default ([Nelson-Jameson gasket reference guide](https://nelsonjameson.com/wp/wp-content/uploads/2018/02/Pipeline-Gaskets-Reference-Guide.pdf), [IPEX EPDM & FKM chemical guide](https://store.hipco.com/images/additional/Ipex_EPDM_FKM_Chem_Guide.pdf), [Marco Rubber NBR vs SIL vs FKM vs EPDM](https://www.marcorubber.com/nbr-vs-sil-vs-fkm-vs-epdm/material-type/14v21v10v7)). Black-dyed PA12 holds ~96 % of tensile strength and modulus after 1000 h ASTM D4329 Cycle A xenon exposure with ΔE 0.60 ([Formlabs SLS UV aging study](https://formlabs.com/white-papers/fuse-sls-powders-uv-resistance-aging-study/)); PETG is prohibited anywhere sun-exposed |
| **Enclosure target** | every tool body, the changer, the sterilisation station | **IP67**, with the qualification below | IP67 is dust-tight plus temporary immersion to 1 m. It does **not** imply IP65 or IP66 jet resistance — second-characteristic numerals are hierarchical only to 6, and 7 and 8 require dual marking if jet performance is also claimed ([IEC 60529 Ed. 2.2](https://law.resource.org/pub/us/cfr/ibr/inc/iec/iec.60529.2013.pdf), [Baumer protection classes](https://www.baumer.com/in/en/service-support/technology-highlights/protection-classes/a/Know-how_Protection-classes)). Since the real threats here are condensation and jets from the station, not immersion, tool bodies are specified **IP66 and IP67, dual-marked**, and the claim is made only against a third-party IEC 60529 report. IP69K is not claimed: it is ISO 20653, not IEC 60529, and its 80–100 bar, +80 °C flat jet attacks seals in a way no immersion test does |

#### 8.0.3 Common tool services and the three force limits

Every tool is fed through the ISO 9409-1 changer interface described in §7, with the per-contact ratings of main proposal §4.10. What matters mechanically in this section:

- **Dried air.** A single chassis compressor with reservoir, coalescing filter, membrane or desiccant dryer and auto-drain feeds the pneumatic fingers, the changer's fail-safe lock, the station's forced-dry stage, the blow-down of the changer master face before every coupling, and the positive-pressure purge of the arm cavities described in §7. One air system, five jobs. **Air availability is a precondition for thermal cutting**, not a convenience: the hot element must not be energised into a condensing, unpurged shroud. This is interlocked, not advised.
- **No vacuum venturi.** A 6 bar venturi ejector drawing 50–100 Nl/min demands ≈350–700 W of compressor shaft power on a battery robot. Specified instead: an electric rotary-vane or diaphragm vacuum pump, **25–40 kPa, 6–10 Nl/min, 60–90 W**, with a 0.5 l reservoir and a check valve so a cup holds its fruit through a power dip (main proposal §4.5, §4.10).
- **Three force limits, specified separately.** Conflating them produces limits that contradict each other. (i) *Tool-to-fruit holding force*, sized to just exceed need; (ii) *net force transmitted to the plant* at the peduncle or node, specified as **≤0.35 × the measured 5th-percentile crop-specific yield force**; (iii) *force/torque abort threshold*, set at limit (ii) + 1.5 N with tool and payload gravity and dynamics compensated in the arm frame. Limit (ii) carries no number in this document because the crop-specific yield forces — tomato knuckle abscission, tomato rachis yield, capsicum node break, cucumber pedicel shear — are measured in Phase 1 on the client's own crop at ≥60 samples per crop per season stage. Published ranges are too variety- and turgor-dependent to design against, and quoting one would be the single easiest way to under-build or over-build every gripper in this set.
- **Transducer honesty.** Closed-loop grip-force control at the 0.2–0.5 N level has been demonstrated with force-sensitive resistors on soft fingers tracking a 0.30 N reference ([Ansari et al. 2025, arXiv:2512.03684](https://arxiv.org/abs/2512.03684)), but FSRs have large part-to-part spread, strong hysteresis, drift and humidity sensitivity. At 40–95 % RH with condensation and a washed-down tool, **FSRs are specified only as contact-presence detectors**, and quantitative grip force is taken from a strain-gauge flexure on the finger root (foil gauges on a 316L flexure, full bridge, temperature-compensated, 0.05 N resolution over 0–30 N) plus the wrist F/T sensor. No acceptance test in §13 asks an FSR to hold ±0.08 N.
- **Self-cleaning as a per-tool requirement.** Tomato trichome resin, sap and fruit juice foul cups, jaws, clip electrodes and lenses within tens of cycles. Every tool carries a wiper or scraper for its own working surface; every optical tool carries a per-pass sharpness and contamination self-check against a resolution and greyscale patch on the TCP check plate, and fails itself to the rack rather than producing bad data. Cup leak-down rate and clip-electrode impedance are logged every cycle as fouling proxies.

#### 8.0.4 Roll-up of the set

Masses, CoG offsets and wrist moments are those of main proposal §4.4 and are not restated per tool. Cycle times are those of main proposal §4.1/§4.5; each subsection below decomposes its own cycle so the number can be audited rather than believed.

| Tool | Envelope (W × L, mm) | Mass | Cycle | Primary sterilisation | Hypochlorite-compatible? |
|---|---|---|---|---|---|
| a1 Tomato truss / single-fruit harvester | 95 × 190 | 1.70 kg | 14 s/truss | Dry heat on blade; food-contact path by dry heat or rinse-free food-cleared active | **No** (blade) |
| a2 Capsicum harvester | 95 × 185 | 1.75 kg | 10–14 s | as a1 | **No** (blade) |
| a3 Cucumber cradle harvester | 95 × 190 | 1.90 kg | 9–12 s | as a1 | **No** (blade) |
| b De-leaf / side-shoot head | 90 × 175 | 1.35 kg | 5.2–6.0 s | Dry heat (blade); snap rollers by scrub + chemistry | **No** (blade); rollers yes |
| c Leaf-clip sensor tool | 70 × 150 | 0.60 kg | 11.5 s | Scrub + chemistry + forced dry; no dry heat | Yes, with rinse |
| d Stem-diameter caliper | 65 × 145 | 0.50 kg | 9 s | Scrub + chemistry + forced dry | Yes, with rinse |
| e1 Survey imaging head | 90 × 160 | 0.85 kg | 3 s/frame set | Non-contact; shroud wipe only | Shroud only |
| e2 Macro / UV-fluorescence head | 85 × 230 | 1.15 kg | 6–9 s/spot | Contact shoe: scrub + chemistry; optics non-contact | Shoe only, with rinse |
| f Micro-sprayer | 90 × 185 | 1.10 kg | 2–3 s | Line flush + external scrub; FKM path | Line: **no** (label chemistry only); skirt yes |
| g Pollination vibrator | 60 × 150 | 0.40 kg | 1.5–3 s | **Replaceable pad, per-row exchange** — see §8.7 | Pad: consumable |
| h Leaf-punch virus sampler | 95 × 190 | 1.30 kg | 34 s | **Single-use sterile punch tips**; dry heat on chuck and anvil | **No** (tip chuck) |

---

### 8.1 Harvest end-effectors: gripper plus peduncle cutter

#### 8.1.1 What the field has actually achieved, before any mechanism is proposed

This is the one tool family where the published record is unambiguous and unflattering, and the mechanical design has to be read against it. Two sweet-pepper end-effectors — a four-finger Fin Ray type with a scissor cut above the fingers, and a "lip" type using a suction cup to stabilise the fruit and a circular blade in the upper lip — were built and field-tested in the same programme:

| Condition | Fin Ray | Lip type | Source |
|---|---|---|---|
| Maximum fruits harvested, greenhouse test | 80 % | 76 % | [Hemming et al., field test of different end-effectors](https://research.wur.nl/en/publications/field-test-of-different-end-effectors-for-robotic-harvesting-of-s/) |
| Harvested **without damage**, best of any experiment | **≤64 %** | ≤64 % | as above |
| Harvest success, **unmodified** crop | **6 %** | **2 %** | [Bac PhD thesis](https://edepot.wur.nl/327202), [performance evaluation](https://research.wur.nl/en/publications/performance-evaluation-of-a-harvesting-robot-for-sweet-pepper/) |
| Harvest success, **simplified** crop | 26 % | 33 % | as above |
| Final system, **modified** scene | 89 % single row / 91 % double row | — | [SWEEPER project](https://wur.nl/en/project/SWEEPER-the-sweet-pepper-harvesting-robot.htm), [CORDIS 644313](https://cordis.europa.eu/project/id/644313) |
| Final system, **unmodified** scene | 64 % single row / 55 % double row | — | as above |

The 6 %-versus-26 % step between unmodified and simplified crop is not a gripper problem. It is a canopy problem, and an Indian polyhouse with 0.75–0.90 m clear paths sits at the unmodified end of it unless the crop is trained for the robot. **Two mechanical consequences follow and are binding on this section:** first, harvest-rate commitments are contingent on an agreed canopy-management protocol (stem spacing, leaf removal ahead of the robot) — and the robot's own de-leafing work (§8.2) is what creates the simplified canopy that makes harvesting feasible, which is the real engineering argument for sequencing de-leafing before harvesting. Second, the tool is designed for clusters from the start, because clusters are the documented top failure cause: in lab tomato trials with open-loop 6-DoF picking, success fell **100 % (1 cluster) → 91.7 % (2) → 58.3 % (3) → 41.7 % (4)** ([selective-harvesting review, Rajendran et al. 2023](https://arxiv.org/abs/2304.09617)).

#### 8.1.2 Common architecture

All three crop variants share one mechanical skeleton, differing in the fruit-contact geometry and the cut plane. Reading from the flange outward:

```mermaid
flowchart LR
  A[Changer tool plate, ISO 9409-1] --> B[Strain-gauge flexure ring, 3 channels]
  B --> C[Separator stage: leaves close to a conical frustum]
  C --> D[Grip stage: compliant fingers / cradle / bellows cup]
  D --> E[Cut stage: bypass shear OR nichrome cauterising loop]
  E --> F[Retention basket, 1 mm elastomer, into chassis chute]
  B --> G[Wrist camera and ring light on a 25 mm side boom]
```

| Stage | Mechanism | Key dimensions | Materials |
|---|---|---|---|
| **Separator** | 3 or 6 leaves on a common ring cam, closing into a **conical frustum** that isolates the target and guides neighbouring fruit outward. Concept taken directly from the hybrid auxetic gripper of [Ansari et al. 2025](https://arxiv.org/abs/2512.03684), where the same frustum answers the cluster problem | Leaf thickness 0.8 mm, frustum entry ø 86 mm (inside the 95 mm envelope), exit ø 54 mm, axial travel 22 mm, closing time 0.35 s | 0.8 mm SS316L leaves with a 0.5 mm food-grade TPU edge bead so no steel edge contacts a neighbouring fruit |
| **Grip** | Per crop — see §8.1.3–§8.1.5. Common to all: **passive compliance first, actuation second.** Fin Ray-effect fingers are the geometry family, validated on capsicum in the SWEEPER lineage and mouldable in-house in food-grade silicone or TPU so the envelope can be iterated against the client's actual fruit. Where a bought compliant gripper is preferred, one documented IP69K washdown soft gripper in this class is the HPSX family (silicone-membrane fingers, 40/70/100 mm sizes, 0.5 kg hold, metal-detectable food-safe materials), with mGrip-class modular elastomeric fingers (IP67, circular 4-finger ø65–145 mm to 6-finger ø105–165 mm) as the larger-envelope alternative, its own air controller being only IP40 and therefore required to sit inside the dry enclosure ([Festo HPSX technical report](https://www.therobotreport.com/festo-hpsx-compliant-gripper-designed-meet-industry-requirements/), [mGrip specification](https://www.fanuc.co.jp/en/product/catalog/pdf/robot/mGrip(E)-01c.pdf)) | Finger length 72 mm, root width 18 mm, 4 or 6 off; rib pitch 9 mm | Food-grade silicone (shore A 40) or TPU over a 316L spine; hard internal structure cushioned with a 3 mm urethane layer so no rigid element can reach the fruit |
| **Cut** | Two interchangeable heads on the same mount: a **bypass shear** (hardened martensitic blade against a 316L counter-jaw) or a **nichrome cauterising loop**. The loop is not a novelty: thermal cutting is documented in the cucumber harvesting literature and is reported to limit infection spread between plants and to improve fruit shelf life ([Rajendran et al. 2023](https://arxiv.org/html/2304.09617v1)) | Shear: 25 mm blade, 12 mm jaw gape, 10 mm actuator stroke. Loop: ø0.5 mm wire, 25 mm active length, 18 mm gape | Blade 1.4125 at 56–58 HRC; counter-jaw 316L; loop NiCr 80/20 in PEEK insulators |
| **Retention** | A **1 mm latex or food-grade silicone basket** bonded over the finger set, so the fruit is caged rather than pinched and stays retained through transport; the fruit then falls into a chassis chute, not into a crate carried by the arm | Basket depth 55 mm, open ø 70 mm | 1 mm food-grade silicone |
| **Sensing** | Wrist RGB-D on a 25 mm side boom that keeps the target in view through the final 50 mm of approach; 3 strain channels at the finger roots; wrist F/T | — | — |

**Catch, do not carry.** The fruit is released into a retained basket and then into a chassis chute and buffer crate. A funnel-like catching cup in place of pick-and-place has been reported to cut harvesting cycle time by **50 %**, and a soft plastic-coated six-finger metallic catcher below the blade was used in the final SWEEPER-lineage system ([Rajendran et al. 2023](https://arxiv.org/abs/2304.09617)). Mechanically this is the single biggest cycle-time lever in the tool and it is why the basket is not optional. The chute geometry is set by the ≤30 mm maximum drop onto fruit from main proposal §4.10: a 38° inclined 316L chute with a 6 mm food-grade silicone liner, two 55° direction changes with dissipating pads, terminating 25 mm above the fill surface of a levelling crate bed.

**Why the frustum and the basket rather than a bigger gripper.** Open-loop vision-then-execute fails in a cluttered moving canopy, and visual servoing fails the moment the fruit view is lost — most often in exactly the cluster case. The published mitigations are all mechanical: pushing and parting with the end-effector body, air nozzles, and dedicated push mechanisms ([Rajendran et al. 2023](https://arxiv.org/html/2304.09617v1)). The frustum is the most effective of these per gram of tool mass, and it is also what lets the wrist camera retain the target: once the leaves close, the target is the only fruit inside the cone.

#### 8.1.3 Tomato — truss and single fruit (tool a1)

| Item | Specification |
|---|---|
| Detachment point, single fruit | **Abscission knuckle, calyx attached, stub ≤5 mm.** Cutting 8–15 mm above the calyx is prohibited: that stub punctures neighbouring fruit in the crate (main proposal §4.5, taken from the client's packhouse spec) |
| Detachment point, truss | Cut on the **rachis above the top knuckle**; the assist arm supports the truss mass so the cut site carries no load. Tearing the rachis from the stem is prohibited |
| Grip, single fruit | **ø20 mm bellows/foam suction cup at 25 kPa Δp**, assisted by two compliant cage fingers. Worked: cup area = π/4 × 20² = 314 mm²; holding force = 25 kPa × 314 mm² = **7.85 N**, which is **4.4×** the weight of a 180 g fruit (1.77 N). Over the ≥300 mm² of bellows contact that is 26 kPa contact pressure, applied for ≤3 s |
| Grip, truss | Cradle plus fingers, **14 N distributed, no point contact above 10 kPa**. Note this is **1.2×**, not 3×, the weight of a worst-case 1.2 kg truss (11.8 N) — and that is correct, because a truss is carried by **form closure** in a cradle, not by friction. The 3× rule applies only to the friction- and vacuum-limited grips |
| Cut | Bypass shear primary on the rachis (8–12 mm, lignified); cauterising loop selectable on single-fruit knuckle work where the thermal benefit to shelf life and infection spread is wanted |
| Shear force, worked | A 10 mm green rachis has a cross-section of 78.5 mm². At an assumed ultimate tissue shear strength of 2.0 MPa, a hypothetical full-section single shear would need 157 N; a progressive bypass cut engages ~3 mm of section at a time and needs far less, but wedge friction, tissue compression and a blunting allowance dominate. **Edge force specified at 400 N**, i.e. 2.5× the full-section bound, consistent with the 250–400 N shear figure in main proposal §4.5 |
| Shear drive, worked | ø8 mm × 4 mm-lead trapezoidal screw, η ≈ 0.35 dry: T = F·p/(2πη) = 400 × 0.004/(2π × 0.35) = **0.728 N·m** at the screw. Through a 20:1 planetary at η 0.7 → **0.052 N·m** at the motor. 10 mm stroke in the 0.60 s cut step = 16.7 mm/s = 4.17 rev/s at the ø8 × 4 mm screw = **250 rpm at the screw, 5,000 rpm at the motor**; shaft power = 0.052 × 2π × 5,000/60 = **≈27 W peak** (equivalently the 400 N × 16.7 mm/s = 6.7 W of useful work divided by the 0.35 × 0.7 drive-train efficiency). A 24 V tool-side BLDC rated 0.06 N·m continuous at 5,000 rpm covers it |
| Fail-safe, worked | Screw lead angle = atan(4/(π × 8)) = **9.05°**; friction angle at µ 0.15 is 8.5°. The screw is therefore **not reliably self-locking**, which is exactly what the fail-safe requirement wants: a compression spring reaching 60 N at full closure stores ½ × 60 N × 10 mm = **0.30 J** over the stroke and drives the blade **open** on de-energise in <0.25 s, satisfying the spring-open-on-de-energise requirement of main proposal §4.10 at PL d |
| Cauterising loop, worked | ø0.5 mm NiCr 80/20, 25 mm active, total wire length 55 mm. Section 0.196 mm²; resistivity ≈1.14 × 10⁻⁶ Ω·m hot → **R ≈ 0.32 Ω**. Wire mass 91 mg, c_p 450 J/kg·K, ΔT 380 K → **15.5 J** of sensible heat; free-wire losses at 400 °C compute to only ≈3.3 W (0.8 W radiative at ε 0.8, 2.5 W convective), so the 18–25 W hold figure is dominated by conduction into the terminations. The real energy sink is **boiling the sap**: ~20 mg of sap per cut at 2.26 MJ/kg = **45 J**, i.e. ≈90 W over a 0.5 s contact. Total ≈65 J/cut |
| Loop supply, worked | A tool-side **30 F supercapacitor bank at 8.1 V** (3 × 2.7 V cells) holds ½ × 30 × (8.1² − 6.0²) = **444 J** usable, i.e. ≈6.8 cuts per full bank. Recharge through the coupler at **≤3 A / 24 V = 72 W** replaces 65 J in 0.9 s against a ≥6 s inter-cut interval — a 6.7× recharge-time margin — and holds average draw to ≈11 W, inside the <25 W budget of main proposal §4.5. Running the loop directly would need 21.7 A at 6.9 V, which no quick-changer contact set will carry; the supercap exists precisely so that **peak current never crosses the coupler** |
| Cycle, 14 s/truss, decomposed | approach and separator close 4.2 s · assist arm takes truss mass 1.8 s · grip and force settle 1.3 s · cut 0.6 s · basket retain and release to chute 1.6 s · retract 2.0 s · inter-target motion 2.5 s = **14.0 s** |
| Contact-pressure budget | cup ≤25 kPa for ≤3 s over ≥300 mm²; fingers ≤15 kPa over ≥300 mm² per finger; cradle ≤8 kPa |

**Failure modes, a1**

| Mode | Mechanism | Detection | Design response |
|---|---|---|---|
| Latent bruise ring from the cup | Vacuum-cup rings are a known latent-bruise pattern on warm, soft tomato | Destructive bruise audit, n = 100 robot-picked vs n = 100 hand-picked, assessed blind at 24 h and 72 h post-harvest, weekly through the pilot | Cup pressure held in the damage budget as the highest-pressure fruit contact on the tool; harvest gated to fruit temperature ≤30 °C; bellows profile and durometer are a Phase-2 iteration variable |
| Cluster co-detachment | Neighbour fruit inside the grip envelope | Mass-by-difference at the crate load cell; wrist camera count | Separator frustum; abort if more than one fruit centroid is inside the cone after leaf closure |
| Rachis tear instead of cut | Blade dull, or assist arm not loaded | Wrist F/T exceeding limit (iii); cut-force trace shape | Blade cycle-count replacement model; cut is blocked unless the assist arm reports truss load |
| Cup leak / fouling | Trichome resin and juice on the bellows | Leak-down rate logged per cycle | Per-tool wiper; tool fails itself to the rack above a threshold |
| Power loss with the blade closed on a stem | — | Safety PLC | Spring-open blade; vacuum held by check valve and 0.5 l reservoir; UPS powers a 3 s controlled open-and-retract |
| Loop ignites twine or melts film | Hot element near polypropylene twine and plant clips | Twine detection in perception; element thermocouple | Loop energisation interlocked against twine detection, against an open fluid line, against a leak-tray signal and against purge-air loss; guarded loop, >60 °C surfaces shrouded, thermal fuse, cool-down interlock before stowing |

**Sterilisation and disinfectant compatibility, a1.** Two hygiene domains that never mix: the **cut domain** (blade, counter-jaw, loop) is sterilised by **dry heat per §8.9** and must never see hypochlorite, because the martensitic blade will pit; the **produce-contact domain** (cup, fingers, basket, chute) is treated by dry heat where geometry allows, otherwise by a **rinse-free, food-contact-cleared active** with a defined rinse-and-dry step and a dryness confirmation before the first fruit contact. Tools do not cross domains in the rack: the fruit-contact magazine sits on the clean side. Verification is by swab residue testing (chlorine, peroxide, QAC) and ATP hygiene swabs on fruit-contact surfaces, plus fruit-surface residue testing at pilot start and after any chemistry change.

#### 8.1.4 Coloured capsicum (tool a2)

| Item | Specification |
|---|---|
| Detachment point | **Cut the peduncle** at the client's stalk length. Grip the fruit **body**, never the shoulder. **Any pull-off is prohibited:** pepper nodes are brittle and a pull snaps the fork, losing several future fruit from that node |
| Grip | **3-finger body cage, no shoulder vacuum.** 12 N cage force distributed over three 72 mm Fin Ray fingers; blocky and irregular capsicum geometry is what passive Fin Ray compliance is for, and it is the configuration the sweet-pepper lineage validated. Grip envelope ø 55–115 mm covers the client's grade range |
| Cut | Bypass shear only. A cauterising loop on a thick, wet capsicum peduncle leaves a carbonised stub that the packhouse rejects and that is also the worst case for the sap-carbonisation failure mechanism of §8.9 |
| Forces | Cage 12 N; net force to the node ≤0.35 × measured 5th-percentile node break force (Phase 1 measurement); shear edge force 400 N as a1 |
| Key dimensions | Frustum entry ø 86 mm; jaw gape 14 mm (capsicum peduncles run thicker than tomato rachis); tool length 185 mm |
| Cycle, 10–14 s, decomposed | approach and separator 3.8 s · cage close under force control 1.4 s · peduncle localisation and wrist align 1.6–4.0 s · cut 0.7 s · basket to chute 1.5 s · retract and inter-target 2.0–2.6 s = **11.0–14.0 s**; the 10 s floor applies only to an unoccluded single fruit with the peduncle already in view |
| Failure modes | *Node fork snap* — the expensive one, detected by wrist F/T and audited against the packhouse's own return data; mitigated by the zero-pull rule and by the cage gripping the body. *Peduncle not visible* — capsicum peduncles hide behind the fruit shoulder; mitigated by the assist arm rotating the fruit ≤15° about its own axis under a 2 N limit, or by abort-and-queue. *Stalk length out of spec* — jaw-height servo referenced to the detected calyx plane, with the cut plane logged per fruit |
| Sterilisation | As a1. Blade: dry heat. Cage fingers and basket: food-contact path |

#### 8.1.5 Cucumber (tool a3)

| Item | Specification |
|---|---|
| Detachment point | **Cut the pedicel short, ≤10 mm.** Pulling is prohibited; dropping is prohibited — the fruit is **laid**, never dropped |
| Grip | **Soft pneumatic two-jaw cradle at ≤8 kPa**, 10 N holding force on a 550 g fruit (1.9×, acceptable because the cradle is form-closing along 180 mm of fruit length rather than friction-gripping). Cradle length 180 mm, internal radius 22 mm, 3 mm silicone lining |
| Why cradle, not fingers | A cucumber is long, heavy for its stem, and bruises along a line rather than at a point. The validated commercial pattern for gentle handling here is distributed support — and the one commercial tomato harvester whose end-effector is documented uses vacuum suction rather than pick-and-place specifically for gentle handling and consistent fruit quality ([Beckhoff case study on Four Growers](https://www.beckhoff.com/en-au/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)) |
| Cut | Bypass shear on the pedicel (6–9 mm), or cauterising loop — cucumber is the crop where thermal cutting is documented in the literature, with reported benefits for infection spread between plants and for shelf life ([Rajendran et al. 2023](https://arxiv.org/html/2304.09617v1)) |
| Laying mechanism | Because the fruit must be laid rather than dropped, a3 does **not** use the free-fall basket. A 180 mm sprung tray retains the fruit after the cut and is lowered to ≤30 mm above the crate fill surface before release — the exception to the catch-not-carry rule in §8.1.2, and it adds ≈1.5 s per fruit, which is inside the 9–12 s band |
| Cycle, 9–12 s, decomposed | approach 3.2 s · cradle close 1.0 s · cut 0.6 s · lower and lay 1.5 s · retract 1.8 s · inter-target 1.0–3.9 s = **9.1–12.0 s** |
| Failure modes | *Fruit bends and slips the cradle* — long fruit on a short cradle; mitigated by the 180 mm cradle length and a 25 mm sprung end stop. *Pedicel too short to cut without touching fruit* — jaw-height servo plus a 2 mm blade-to-fruit standoff interlock; abort if the standoff cannot be achieved. *Crate overfill damage* — levelling bed descends as fill height rises (main proposal §4.10) |
| Sterilisation | As a1 |

#### 8.1.6 Harvest-family open risks

- **Envelope closure.** The 95 × 190 mm envelope with six separator leaves, a basket, a cutter and a wrist camera at ≤1.90 kg is the tightest packaging problem in the machine. Deletion order per §8.0.1; if it reaches step (3), pick-and-place returns and the published **50 % cycle-time penalty** versus catching applies directly to the §8.1.3–§8.1.5 cycle times.
- **Crop-force measurement is on the critical path.** Limit (ii) cannot be set, and therefore no abort threshold can be set, until the Phase-1 crop-force programme reports. A gripper built to a literature number and then re-sprung after measurement is a re-build, not a tune.
- **Commercial framing.** Harvest-rate commitments reference the 6 % / 26–33 % and 55–64 % / 89–91 % figures of §8.1.1 and are made contingent on an agreed canopy-management protocol. The published per-attempt success band across sweet pepper, tomato and cucumber is roughly 60–90 % at 6–30 s per fruit, and nothing in this tool design justifies promising better than the field has achieved.

---

### 8.2 Pruning, de-leafing and side-shoot removal (tool b)

De-leafing is the highest-volume and highest-vector-risk operation on the machine: it touches every plant every few days and creates an open wound in a 90 % RH house. A petiole stub is a direct *Botrytis* stem-canker route, which is why skilled crews snap the petiole flush rather than cut it. The tool is therefore specified **blade-free first**, and the blade is the fallback — the opposite of the usual ordering.

#### 8.2.1 Mechanism

| Stage | Mechanism | Key dimensions | Materials |
|---|---|---|---|
| **Primary: snap/twist roller pair** | Two counter-rotating elastomer rollers close on the petiole and draw it **downward and outward**, applying tension plus a bending moment at the abscission zone so the petiole separates flush, with no cut edge and no stub. This is the mechanism that removes the sap-on-edge transfer path entirely | Rollers ø25 mm × 30 mm face, centre distance adjustable 6–16 mm, surface speed 50–120 mm/s, clamp stroke 10 mm | Rollers in food-grade peroxide-cured EPDM, shore A 60, on 316L shafts in dry-running iglidur A181-class bushes; roller bodies are wear items on a cycle-count replacement rule |
| **Secondary: electric bypass shear with counter-grip jaw** | For thick, wet or woody petioles that will not snap. The **counter-grip jaw closes first** so the 250–400 N shear reaction is taken by the tool, not by the plant stem — without it, the reaction goes into the stem and the tool becomes a stem-damage mechanism | Blade 25 mm, gape 16 mm (petioles 8–14 mm), stroke 10 mm, same screw drive and spring-open fail-safe as §8.1.3 | Blade 1.4125 at 56–58 HRC; counter-jaw 316L with a 1.5 mm PEEK face so a dull blade cannot bruise the stem |
| **Side-shoot pinch roller** | A narrow second roller pair at 90° to the main pair, for 2–6 mm side shoots, which pinch off cleanly and do not need a blade at all | Rollers ø16 mm × 12 mm face, centre distance 1.5–7 mm | As above |
| **Sweep paddle** | Pushes the severed leaf clear of the gutter and onto the floor or into a debris chute, so it does not re-contact the wound | 90 × 60 mm, 2 mm silicone over a PA12 spine | — |

#### 8.2.2 Forces, worked

The snap force is a Phase-1 measurement, not a literature value, but the actuator must be sized before the measurement exists. Two bounds:

- **Torsional snap bound.** A 12 mm solid green petiole has a polar section modulus πd³/16 = π × 12³/16 = **339 mm³**. At an assumed ultimate torsional shear of 1.5 MPa the snap torque is 339 × 1.5 = **0.51 N·m**. Delivered through rollers at a 12.5 mm radius that is 41 N of tangential force, needing (at µ 0.5 on a wet petiole) **82 N of clamp force** — enough to crush a turgid petiole, which is why torsional snap is **not** the primary mode.
- **Tensile/bending draw bound, which is the primary mode.** Drawing the petiole downward separates it at the abscission layer at a far lower force. Clamp **25 N** normal at µ ≥ 0.6 gives 15 N of draw capacity; the actuator is sized for **60 N of draw** to cover the 95th percentile of the measured distribution with margin, and the controller holds clamp force to 25 ± 3 N so the petiole is not crushed before it is drawn.
- **Residual stub specification: ≤3 mm maximum**, measured on a weekly sample, with wound-to-*Botrytis* incidence as a pilot KPI.
- **Shear drive**: identical to §8.1.3 — 400 N edge force, 0.728 N·m at an ø8 × 4 mm screw, 0.052 N·m at the motor through 20:1, ≈27 W peak, spring-open on de-energise.

#### 8.2.3 Cycle time, decomposed

The 5.2–6.0 s per leaf of main proposal §4.5 is the figure that makes or breaks the pass budget, so it is decomposed rather than asserted:

| Step | Time |
|---|---|
| Inter-leaf arm motion (typical 180 mm, jerk-limited ≤4 m/s³ at the TCP) | 1.6 s |
| Petiole localisation and wrist align | 0.9 s |
| Roller clamp and draw (or counter-grip close + cut) | 0.8 s (snap) / 1.2 s (shear) |
| Leaf sweep clear | 0.5 s |
| **Dry-heat sterilisation, overlapped with the next approach** | 3.0 s of station time (scrub, heat, forced dry), of which **1.4 s is not hidden** by the 1.6 s approach when the station is on the chassis rather than on the tool |
| **Total** | **5.2 s (snap, overlapped) / 5.6 s (shear)**, i.e. inside the 5.2–6.0 s band of main proposal §4.5, with the 6.0 s end of the band covering a re-approach or a second cut attempt |

The overlap is the load-bearing assumption. A per-plant chemistry dwell cannot hide inside this cycle at all: at 150 plants/h and a 10-minute tobamovirus label contact time, N = 150 × 0.167 = **25 tool copies in rotation** would be needed, and a six-tool carousel at a 10-minute dwell caps chemically-sterilised wounding at **36 plants/h**, roughly a quarter of target. That arithmetic, not a preference, is why dry heat is primary.

#### 8.2.4 Failure modes

| Mode | Detection | Design response |
|---|---|---|
| Petiole crushed rather than snapped (over-clamp) | Clamp force trace; wound inspection on the weekly sample | Clamp force closed-loop at 25 ± 3 N on a strain-gauge flexure, not an FSR |
| Stub left >3 mm | Post-cut wrist image, sampled | Fall back to shear on that petiole; log the petiole diameter against the snap-success distribution so the roller geometry can be re-cut on evidence |
| Stem damage from shear reaction | Wrist F/T; counter-grip jaw closure sensor | Cut physically blocked unless the counter-grip jaw reports closed |
| Twine, clip or dripper drawn into the rollers | Roller current; perception twine detection | Rollers reverse on over-current; snap and shear both interlocked against twine detection; tear-away roller guard |
| Working a wet canopy | Leaf-wetness sensor, RH, dewpoint margin | **Hard interlock:** cutting and snapping permitted only with leaf wetness dry for ≥60 min, RH ≤85 %, dewpoint margin ≥2 K. Outside the window the tool is energy-isolated and the robot reverts to monitoring. Working a wet canopy with blades is the classic mechanical spread route for *Botrytis cinerea*, bacterial canker and the mechanically transmitted viruses this section exists to contain |
| Blade dulls | Cut-force trace rise; cycle counter | Cycle-count replacement model; blades specified for repeated thermal cycling, unplated |

#### 8.2.5 Sterilisation and compatibility

Dry heat per §8.9 at **≥250 °C for ≥3 s at the coldest measured point on the contact surface, two-channel temperature confirmed**, between plants. The snap rollers cannot be dry-heat sterilised — EPDM will not survive repeated 250 °C — so they take scrub plus chemistry plus forced dry at the per-row (L2) tier, and the roller pair is a **replaceable sterile cartridge** exchanged at zone changes. Hypochlorite is permitted on the rollers and shafts with a mandatory rinse; it is prohibited on the blade. The honest consequence: **the blade-free path removes the sap-on-edge transfer route but does not remove the roller surface as a vector**, and the roller cartridge exchange interval is therefore a biosecurity parameter set by the client's plant pathologist, not an engineering convenience.

---

### 8.3 Leaf-clip sensor tool (tool c)

#### 8.3.1 What this tool has to justify

A radiometric thermal camera already on the mast measures canopy leaf temperature without 11.5 s of contact per plant. The clip must therefore be justified on something the camera cannot do, or it should not be built. It is justified on exactly two things:

1. **An absolute, emissivity-independent leaf temperature** at a known leaf, simultaneous with a **shielded air-reference** junction 40 mm away. A thermal camera's absolute accuracy is dominated by assumed emissivity, atmospheric path and reflected sky/structure temperature; the clip gives a contact truth value that **in-situ calibrates the camera's correction** on the client's own crop, every pass. That is a different measurement, not a redundant one.
2. **Leaf-to-air ΔT at the actual leaf**, with chlorophyll transmittance and leaf wetness measured on the same 8 s dwell at the same spot — three primitives on one registered contact. No verified commercial product combines leaf temperature, chlorophyll and wetness in one clip, so this is a bespoke mechatronic tool, not an integration of a bought sensor.

#### 8.3.2 Mechanism and key dimensions

The reference design practice is a *sub-miniature touch probe*: a lightweight stainless wire clip holding a glass-encapsulated thermistor ~1 mm in diameter, connected by **0.15 mm leads specifically to minimise heat conduction and response time**, placed on the **lower, shaded side** of the leaf ([Phyto-Sensor L-series leaf-temperature manual](https://phyto-sensor.com/manuals/L-series/LT-xL-Leaf-Temperature-Sensors-Manual.pdf), [T-series manual](https://phyto-sensor.com/manuals/T-series/LT-xT-S-Leaf-Temperature-Sensors-Manual.pdf), [LT-1P datasheet](https://www.phyto-sensor.com/docs/LT-1P-Leaf-Temperature-Sensor-Datasheet.pdf)). Translating that to a robot-placed, dwell-and-release clip changes four things:

| Item | Specification | Rationale |
|---|---|---|
| Clip | Two-jaw spring-wire clip, **closing force ≤0.30 N**, closed by a tool-side servo through an over-centre link so the spring — not the servo — sets the force | A robot can crush or shade a lamina that a hand-placed wire clip never would |
| Contact feet | Two 12 × 8 mm pads, 96 mm² each → contact pressure = 0.30 N / 192 mm² = **1.56 kPa**, two orders below any tissue damage threshold and well inside the 15 kPa finger limit of §8.0.3 | Large area, low force |
| Thermal mass | Total moving clip assembly **<2 g**; the pad that carries the junction is **<0.4 g of PEEK** on a 6 mm thermally isolating standoff | The tool body may be warm from actuators. Thermal shorting is the whole game |
| Junction | **≤75 µm Type-T fine-wire thermocouple**, individually calibrated, suspended on its own leads. Lead conduction, worked: 2 × 75 µm wires, total section 8.8 × 10⁻⁹ m², mean k ≈ 200 W/m·K over a 15 mm free length → conductance = 200 × 8.8 × 10⁻⁹ / 0.015 = **1.2 × 10⁻⁴ W/K**, which is negligible against the leaf's own coupling | This is the 0.15 mm-lead trick, kept |
| Air reference | Second shielded, aspirated Type-T junction 40 mm from the clip, in a double radiation shield | Leaf-to-air ΔT is the quantity of interest, and it needs a co-located air measurement |
| IR cross-check | Narrow-FOV thermopile radiometer (Apogee SI-411 class) viewing the same leaf patch at 30° | Catches a clip that has not equilibrated or has slipped off the lamina |
| Chlorophyll | **650 / 940 nm dual-wavelength transmittance** index, LED emitter in the upper jaw, photodiode in the lower, 6 mm aperture, with a dark reading and a clear-path reference before every contact | Dualex-class clip meters exist but current specs are unverified, so the index is reported as an **instrument-specific index, not as a SPAD or µg/cm² value** |
| Leaf wetness | Interdigitated dielectric electrode grid on the lower pad, 0.3 mm pitch, gold-over-nickel on polyimide | Also the fouling proxy: electrode impedance is logged each cycle |
| Compliance | **Two-axis passive compliance (±8 mm, ±12°) plus a 0.6 N·m slip clutch** between the clip and the flange | The plant sways; the tool must give. Without this, plant movement tears the leaf |
| Approach | **From below the leaf**, to reach the shaded underside. This constrains the arm to an elbow-up pose and sets a minimum mast height per leaf tier | Taken from the reference design's mounting instruction |

#### 8.3.3 Measurement uncertainty, stated as a budget rather than a transducer tolerance

The reference contact clip's **±0.08 °C** is a *transducer tolerance* on a clamped, left-in-place sensor. It is not what a robot-placed bead achieves in 8 s against a lamina with a tool body nearby, and quoting it as a field figure would be dishonest. The budget:

| Term | Contribution (K, 1σ) | Control |
|---|---|---|
| Transducer and individual calibration against a 0.01 °C reference bath | 0.10 | Type-T class 1 is ±0.5 K uncalibrated; individual calibration is mandatory, not optional |
| Lead conduction error | 0.05 | 1.2 × 10⁻⁴ W/K, per §8.3.2 |
| Tool-body self-heating into the pad | 0.15 | Body thermistor; **a reading is rejected if the clip body is more than 2 K from ambient air at contact** |
| Incomplete equilibration at an 8 s dwell | 0.30 | Dwell extendable to 15 s on a sampled subset to measure the residual; the 8 s figure is validated against that, not assumed |
| Radiative loading of the clip in direct sun | 0.40 | White low-ε clip surfaces; preferential scheduling pre-dawn and at solar noon under the diffuse-light condition; in-sun readings flagged |
| **Combined (RSS)** | **≈0.53** | **Field figure stated as ±0.5 K**, with ±0.08 °C cited only as the transducer tolerance it is |

±0.5 K is still a factor of four better than a thermal camera's typical ±2 K absolute, which is the whole point of the tool.

#### 8.3.4 Cycle, failure modes, sterilisation

**Cycle, 11.5 s:** approach from below 3.5 s · clip close 0.6 s · **dwell 5.0 s** (thermal equilibration plus chlorophyll dark/clear/measure sequence plus wetness read) · release 0.4 s · retract 2.0 s = **11.5 s**. The dwell cannot be compressed without paying for it in the equilibration term above; this is the trade, stated.

| Failure mode | Detection | Response |
|---|---|---|
| Clip slips off the lamina or grips a midrib | IR cross-check disagreement >1.5 K; chlorophyll transmittance out of range | Reading discarded, one retry at a re-planned leaf, then move on |
| Leaf torn by plant sway | Slip-clutch trip; wrist F/T | Clutch releases at 0.6 N·m; event logged against the plant |
| Electrode fouled by sap or trichome resin | Electrode impedance drift logged per cycle | Per-tool wiper; tool fails to the rack above threshold |
| Clip body warm from previous motion | Body thermistor | Reading rejected; an idle-and-equilibrate step is scheduled |
| Optical path blocked by dust | Dark and clear-path references before each contact | Reading rejected; wiper cycle |

**Sterilisation.** Contact sensing is a disease vector exactly like a blade: a clip touches the lamina of thousands of plants. Dry heat is not available (polyimide, PEEK, LEDs, photodiode, fine-wire junction will not take 250 °C), so the clip takes **scrub + chemistry + forced dry at the per-plant tier**, with the pads as replaceable consumables on a cycle count. Compatible with hypochlorite **with a mandatory rinse** (316L clip wire, PEEK pads, polyimide electrode, FKM pad seals); not compatible with alcohol as a virus control, since alcohols are largely ineffective against tobamoviruses. **Honest limit:** a 60 s wetted contact time cannot hide inside an 11.5 s cycle, so the clip is subject to the same rotation arithmetic as the blade — which is why the clip is a **sampled** instrument on a stratified plant subset, not a per-plant instrument, and why left-in-place dendrometers and clip sensors stay on reference plants for the continuous diel signal. The clip measures population state; the fixed sensors measure dynamics.

---

### 8.4 Stem-diameter caliper (tool d)

#### 8.4.1 Mechanism and key dimensions

| Item | Specification |
|---|---|
| Mechanism | Parallel-jaw caliper on a cross-roller slide, closed by a tool-side servo through a **force-limited** flexure so closing force, not position, is the controlled variable. Jaw-height servo referenced to the tool head so the measurement height is repeatable against the plant's own tag |
| Jaws | 20 mm wide × 10 mm deep, flat, radiused 2 mm, 316L with a 0.5 mm PEEK face; measuring range 4–30 mm |
| Transducer | Incremental magnetic or optical scale on the slide, 1 µm resolution, 5 µm accuracy over 30 mm |
| Closing force | **1.0 ± 0.1 N — a force, not a torque.** Contact pressure over a ~40 mm² effective line patch = **25 kPa**. Diameter is therefore a *force-referenced* diameter and every visit is taken at the same force, because a turgid stem compresses measurably under load |
| Compliance | ±6 mm, ±10° passive compliance plus a 0.4 N·m slip clutch, as §8.3 |
| Envelope / mass | 65 × 145 mm, 0.50 kg |

#### 8.4.2 The repeatability argument, worked — and why this tool must not promise micrometres

A left-in-place, clamped, temperature-corrected dendrometer resolves stem diameter to **<1 µm** and leaf thickness over 0–2 mm at the same order ([2Grow PhytoClip background](https://www.hortidaily.com/article/9180875/leaf-and-stem-thickness-will-tell-you-the-stress-level-of-your-plant)). A robot-placed caliper that re-acquires the stem every visit cannot approach that, and the reason is geometric, not electronic.

Tomato and capsicum stems are not circular. Take a stem of 12.0 mm equivalent diameter with 12 % ovality: major axis 12.7 mm, minor axis 11.3 mm. A caliper re-landing at a random azimuth therefore reads anywhere in a **1.4 mm band**, i.e. ±0.7 mm — about **140 times** the transducer's own 5 µm accuracy. Azimuthal re-location, not the scale, is the error source. Height re-location adds its own term: stem taper of roughly 0.15 mm per 100 mm of height means a ±20 mm height error contributes ±0.03 mm.

Three mitigations, and the resulting honest figure:

1. Measure at a **tagged height** referenced to the plant's permanent ID tag or clip, holding height repeatability to ±3 mm → taper contribution ±0.005 mm.
2. Take **three measurements at 0°, 60° and 120° wrist rotations** and report the mean equivalent diameter. For an ellipse, the mean of three diameters at 60° spacing is within ~2 % of the equivalent diameter regardless of start azimuth, reducing the ovality term from ±0.7 mm to **±0.10 mm**.
3. Hold closing force to 1.0 ± 0.1 N so the compression term is common-mode between visits; residual ±0.02 mm.

Combined per-visit repeatability (RSS): **±0.10–0.15 mm on a three-angle mean**. Stated consequence, plainly: **the robot caliper measures trend and population distribution — a 7-day diameter slope, a block-level distribution, an outlier list — and the fixed dendrometers on reference plants measure diel dynamics.** The two are not substitutes, and no diel-scale claim is made for the caliper.

#### 8.4.3 Cycle, failure modes, sterilisation

**Cycle, 9.0 s:** approach and stem localisation 3.0 s · jaw close under force control 1.2 s · settle and read 0.8 s · two wrist re-index rotations and re-reads at 2 × 1.0 s = 2.0 s · release and retract 2.0 s = **9.0 s**.

| Failure mode | Detection | Response |
|---|---|---|
| Jaws land on a node, scar, side-shoot stub or clip | Three-angle spread exceeding 0.5 mm; wrist image | Reading discarded; re-plan 30 mm up the stem |
| Stem compressed beyond the force-referenced condition | Force trace overshoot | Flexure limits force mechanically; the servo cannot exceed it even on a control fault |
| Plant sway during the 0.8 s read | Mast-head accelerometer quiet window (<0.05 m/s² for 100 ms) gates the read | Settle-and-shoot, with the 0.6–1.2 s penalty already carried in the platform cycle times |
| Stem out of the 4–30 mm range (very young or grafted-collar measurement) | Slide travel limit | Range flagged; collar measurements routed to the low fixed arm, which reaches 0.30–0.90 m with the mast lowered and no stabiliser legs deployed |

**Sterilisation.** Dry heat is available here, because the jaws are 316L with a PEEK face and nothing else touches the plant — but dry heat on a PEEK face is limited to ~250 °C short-exposure and the face is specified as a replaceable consumable if the Phase-1 thermal cycling test shows degradation. Default is **scrub + chemistry + forced dry** at the per-plant tier, hypochlorite-compatible with a mandatory rinse. The caliper is a contact sensor and therefore a vector; like the clip it is a **sampled** instrument on a stratified subset.

---

### 8.5 Macro and UV-fluorescence imaging head (tool e2)

#### 8.5.1 The mechanical problem is depth of field, not optics

The optical specification is fixed elsewhere: **FOV 24 × 16 mm, magnification 0.47×, GSD 5 µm/px, f/11, depth of field ≈1.5 mm**, 365 nm excitation with a 450 nm longpass barrier filter and a dark hood (main proposal §4.5, §5.1.6). Consistency check: 24 mm / 5 µm = 4,800 px and 16 mm / 5 µm = 3,200 px, so the macro frame uses **15.4 MP** of the 20 MP sensor, at an object-side pixel of 5 µm × 0.47 = 2.35 µm at the sensor — consistent with a 20 MP sensor of ~2.4 µm pixel pitch.

The **1.5 mm** depth of field is a 4-pixel (≈10 µm) circle-of-confusion criterion. At a 1-pixel criterion (c = 2.35 µm) the same optics give DoF = 2·N·c·(1+m)/m² = 2 × 11 × 0.00235 × 1.47 / 0.2209 = **0.34 mm**. So:

- For a **pixel-limited** macro image, the working distance must be held to about **±0.17 mm**.
- For a usable 4-pixel-blur image, **±0.75 mm**.

A mast-mounted arm whose loaded first natural frequency is 9 Hz on deployed stabiliser legs — and an estimated 4–6 Hz on unlocked tyres — will not hold ±0.17 mm to a leaf that is itself moving. **Therefore the lens is referenced to the leaf mechanically, not kinematically.** That is the central mechanical decision in this tool and it is what makes the optical spec achievable at all.

#### 8.5.2 Mechanism and key dimensions

| Item | Specification |
|---|---|
| **Contact shoe** | Three-point kinematic standoff that lands on the leaf surface itself and sets the working distance mechanically. Three 8 mm-diameter PEEK feet on a 46 mm triangle, each on a 4 mm compliance stroke, total preload **0.8 N** (→ 0.27 N per foot over 50 mm² = **5.3 kPa**, inside the leaf-contact budget). Working distance then depends on foot wear and leaf thickness only, not on arm pose |
| Standoff cross-check | ToF or laser triangulation standoff sensor, 10 µm resolution over ±3 mm, reading through the hood; the frame is rejected if the standoff residual exceeds ±0.20 mm |
| Fine focus | Voice-coil focus stage, ±1.5 mm travel, 2 µm resolution, used to bracket three frames at −0.2 / 0 / +0.2 mm and keep the sharpest | Covers leaf curvature within the 24 mm field |
| **Dark hood** | 70 mm-deep soft silicone bellows skirt, ø 78 mm at the leaf, matt black inside, with a sprung rim that conforms to leaf curvature. Also the UV interlock: emission is permitted only when ≥2 of 3 rim contacts are made **and** the skirt limit switch is closed | Excludes ambient light so the 450 nm fluorescence signal is not swamped, and contains the 365 nm emission |
| UV source | 4 × 1 W 365 nm LEDs on a ring, driven in 80 ms pulses; 450 nm longpass barrier filter on the lens; dosimetry logged per exposure | |
| Leaf support | The **assist arm holds the leaf flat** behind the measurement spot at ≤5 N; the shoe alone cannot flatten a curled lamina | |
| Envelope / mass | 85 × 230 mm (the one tool allowed a 230 mm barrel), 1.15 kg, CoG offset 215 mm — the second-highest wrist moment in the set at 4.2 N·m dynamic | |
| Optics protection | Recessed window, shielded hood, per-pass sharpness and contamination self-check against the TCP check plate; the tool fails itself to the rack before it produces soft or fogged macro frames | |
| Condensation | The window is held 3 K above dewpoint by a 1.5 W resistive ring; without it a 365 nm fluorescence image in a 95 % RH house fogs within seconds of entering the canopy | |

#### 8.5.3 Cycle, failure modes, sterilisation

**Cycle, 6–9 s per spot:** approach and shoe land 2.4 s · assist arm flattens leaf 1.2 s · standoff verify 0.4 s · focus bracket + 3 white-light frames 1.2 s · UV sequence (dark frame + 2 × 80 ms excitation) 0.8 s · retract 1.6 s = **7.6 s** typical; 6 s where the leaf needs no flattening, 9 s where the shoe must be re-landed once.

| Failure mode | Detection | Response |
|---|---|---|
| Shoe lands on a vein, trichome mat or lesion crust, tilting the field | Standoff residual; three-frame sharpness spread | Re-land 10 mm away, once, then queue for human review |
| Lamina punctured or bruised by a foot | Post-image inspection on the sampled audit | Foot area and 0.8 N preload hold pressure at 5.3 kPa; feet are radiused and are consumables |
| UV emission with the hood open | Rim contacts + limit switch | Hard interlock, dual-channel; no emission with the hood unseated, matching the rack-slot UV-C interlock philosophy of main proposal §4.7 |
| Fluorescence washed out by ambient light | Dark-frame reference in every sequence | Frame rejected; the dark frame is the diagnostic |
| Window fogged or resin-fouled | Per-pass self-check | Wiper cycle, then rack |

**Sterilisation.** The optics are non-contact and are only wiped. The **contact shoe is a plant-contact surface and therefore a vector**: PEEK feet and the silicone skirt take scrub + chemistry + forced dry, hypochlorite-compatible with a rinse, with the feet and skirt as replaceable consumables. In a block with an open virus suspicion, e2 is one of only three tools permitted to enter — and it is permitted **only** because the shoe and skirt can be exchanged as a sterile cartridge at the zone boundary. If that cartridge exchange is not available, e2 reverts to a non-contact standoff mode with the 4-pixel DoF criterion and a correspondingly higher frame-rejection rate.

---

### 8.6 Micro-sprayer (tool f)

#### 8.6.1 Mechanism, worked

| Item | Specification | Working |
|---|---|---|
| Pump | 12 V diaphragm pump, 3 bar delivery, FKM diaphragm and valve seats | |
| Dose | **0.2–0.6 ml/shot**, metered by valve-open time against a calibrated flow curve, with a volumetric check by cartridge level | At 0.4 ml/shot a 250 ml cartridge gives **625 shots** per fill |
| Nozzle | 0.4 mm orifice hollow-cone, 50° included angle, at 3 bar ≈ 0.35 l/min = 5.8 ml/s → a 0.4 ml shot is a **69 ms** valve opening | Timing resolution of ±2 ms gives ±3 % dose repeatability |
| Droplet size | Volume median diameter ≈150–250 µm at this orifice and pressure | Deliberately coarse. The sub-100 µm fraction is the drift fraction, and a spot-treatment tool in an occupied house must not generate it |
| **Containment skirt** | ø60 mm skirt at a 45 mm standoff with a felt wiper rim | Spray footprint at 45 mm = 2 × 45 × tan 25° = **42 mm**, leaving 9 mm of radial margin inside the skirt. Post-shot dwell 1.5 s before retract, so the skirt contains the aerosol until it has settled |
| Cartridge | **250 ml sealed** cartridge with a dry-break coupling; level sensor; bunded 60 ml drip tray with a leak sensor | No open fluid anywhere. The level sensor and tray sensor both block hot-tool energisation |
| Line flush | Dedicated flush port and a 25 ml rinse reservoir; the line is flushed at every product change and at every return to dock | Residue in a shared line is a label-compliance failure, not just a cleanliness one |
| Wetted materials | CPVC/PVDF tubing, PP manifold, **FKM** seals and diaphragm throughout | EPDM is poor against oils and pesticide carriers; FKM carries the chemical breadth required |
| Envelope / mass | 90 × 185 mm, 1.10 kg full | |

#### 8.6.2 Cycle, failure modes, sterilisation

**Cycle, 2–3 s:** approach to standoff 0.9 s · skirt seat and standoff verify 0.3 s · shot 0.07 s · settle dwell 1.5 s (overlapped with the retract initiation) · retract 0.6 s = **2.4–3.0 s**; 2 s applies only to a second shot at an adjacent target without a full retract.

| Failure mode | Detection | Response |
|---|---|---|
| Nozzle blocked | Pressure rise with no flow; shot-to-shot level change absent | Reverse-flush cycle; tool to rack; shot logged as not delivered |
| Dripping between shots | Tray leak sensor; level trace | Anti-drip check valve at the nozzle; **pump and valves isolated and the robot exits the row on any tray signal**, with affected plants quarantined and logged |
| Drift beyond the skirt | Skirt seat sensor; air-movement gate | Spraying permitted only on a dry leaf, in low air movement, and outside re-entry and pre-harvest intervals |
| Wrong product in the cartridge | Cartridge RFID/EEPROM read, cross-checked against the compliance gate | Shot refused; the tool will not energise on an unrecognised cartridge |
| Cross-contamination between products | Flush log | Mandatory line flush at every product change, logged with volume and timestamp |

**Sterilisation and compatibility.** Two separate concerns, and they do not share chemistry. The **fluid path** is cleaned by flushing with the product's own label-approved rinse and is **not** exposed to hypochlorite — hypochlorite in a pesticide line is a chemical-incompatibility and a label problem. The **external skirt, nozzle shroud and tray** are plant-contact and spray-contact surfaces and take scrub + chemistry + forced dry, hypochlorite-compatible with a rinse (316L, PP, FKM). The sprayer is never dry-heat sterilised: a hot element cannot be energised while any fluid line is open, by interlock.

---

### 8.7 Pollination vibrator (tool g)

#### 8.7.1 Scope correction, stated first

**This is a tomato-only tool, and it is specified as one.** Commercial greenhouse cucumber cultivars are parthenocarpic: pollinating them produces seeded, misshapen, downgradeable fruit, so vibrating or air-pulsing cucumber flowers is actively harmful. Coloured capsicum is self-pollinating and in protected cultivation routinely needs no assistance. A pollination tool must therefore not be presented as serving all three primary crops, and this tool's operating window is restricted to tomato in the tool-permission table.

#### 8.7.2 Mechanism, worked

| Item | Specification | Working |
|---|---|---|
| Actuator | Brushless eccentric mass, applied through a soft pad to the **truss rachis and the support wire**, never to the long peduncle (which transmits the energy poorly and bruises) | |
| Eccentric | 2 g at a 4 mm radius | At 100 Hz: ω = 628 rad/s, F = m·r·ω² = 0.002 × 0.004 × 394,384 = **3.15 N**. Against a 60 g truss that is 52 m/s² ≈ **5.3 g**, at a displacement amplitude of a/ω² = **0.13 mm** |
| Frequency | **60–180 Hz as a Phase-2 parameter sweep**, not a fixed setpoint. Burst 0.8 s, 1–3 bursts per truss | The published window for mechanical tomato pollination is wide and cultivar-dependent; a fixed frequency asserted now would be a guess |
| Pad | ø20 mm food-grade silicone, shore A 30, applied at **≤3 N** through a sprung mount with 6 mm of travel | Form-closing on the rachis without loading the abscission zone |
| Envelope / mass | 60 × 150 mm, 0.40 kg — the lightest tool in the set | |
| Operating window | **RH 50–70 %, typically 10:00–15:00, every 2–3 days per flowering truss.** Tomato pollen is not shed at high RH, so a night pollination pass has no value and is not scheduled | |

#### 8.7.3 Failure modes and the biosecurity problem this tool actually has

| Failure mode | Detection | Response |
|---|---|---|
| Truss abscission from over-energetic application | Flower/fruit set audit per treated truss | Energy delivered to the rachis and wire, not the peduncle; ≤3 N pad force; frequency sweep bounded |
| Pad snags a flower or a twine | Pad current and wrist F/T | Sprung mount with 6 mm travel; tear-away pad mount |
| No set despite treatment | Fruit-set rate per truss against untreated controls | The sweep exists for this; treatment is a measured intervention with a control group, not an assumed benefit |

**Sterilisation — the honest version.** Pollen is itself a transmission route for the viruses this machine is built to contain, and a pad that touches the rachis of thousands of flowering trusses is a vector. Silicone will not take repeated 250 °C, so dry heat is unavailable; a 60 s chemistry dwell cannot hide inside a 1.5–3 s cycle. The only defensible answer is mechanical: **the pad is a replaceable sterile consumable, exchanged per row, with the exchange logged**, and the tool is **prohibited in any block with an open tobamovirus suspicion** under the quarantine rule of main proposal §4.6.

**On the non-contact air-pulse alternative.** A non-contact air-pulse head removes the snag risk and the truss-damage risk, and those are good mechanical reasons to offer it. It is **not** a biosecurity improvement, and it must not be presented as one: 1.5–3.0 bar pulses at open flowers aerosolise pollen and sap-laden dust in a house where the machine traverses 40–100 m rows. Removing a surface-transmission route while adding an airborne one is not a net gain. The air-pulse head is therefore offered on its mechanical merits only, is **prohibited in any house with a tobamovirus history until an aerosol-dispersal evaluation exists** (dispersal distance and settled-pollen mapping, carried as a test in §13), and the contact vibrator with per-row pad exchange remains the option for such houses.

---

### 8.8 Leaf-punch virus sampler (tool h)

#### 8.8.1 Sample mass, worked — why one punch is not enough

A single 6 mm punch through a tomato lamina yields: disc area = π/4 × 6² = 28.3 mm²; lamina thickness ≈0.25 mm → 7.1 mm³; at a fresh density of ~0.9 g/cm³ that is **6.4 mg fresh weight**. That is below what ELISA and most laboratory RT-PCR and RT-LAMP workflows expect. Specification: **4 punches ≈25 mg FW** per sample, raised to the assay's stated requirement once the client's laboratory confirms it.

#### 8.8.2 Mechanism and key dimensions

| Item | Specification |
|---|---|
| Punch | 6 mm sharpened thin-wall tube against a UHMW-PE or PEEK anvil. **Punch force, worked:** shear perimeter area = π × 6 × 0.25 = 4.71 mm²; at an assumed 2 MPa tissue shear strength that is 9.4 N; with a 3× blunting and compression allowance, **30 N**, against a **60 N** actuator — a 2× margin that also covers a thicker capsicum lamina |
| Drive | 24 V tool-side gearmotor and cam, 8 mm stroke, 0.45 s per punch, spring-retracted |
| **Punch tips: single-use** | A **25-position magazine of single-use sterile punch tips** — one tip per sample, 24 samples plus one negative control. This replaces per-sample dry-heat sterilisation of a reusable tip as the primary method, because element temperature is not proof of inactivation and a sap-loaded tip is the worst case for carbonisation shielding. Dry heat at ≥250 °C for ≥3 s is retained as the **secondary** treatment for the tip chuck and the anvil, which are not themselves the sampling surface |
| Tubes | **25 × 2 ml barcoded tubes — 24 sample tubes plus the mandatory negative control**, matching the 25-position tip magazine one-for-one, **pre-charged with the laboratory's own RNA-stabilising or extraction buffer**, pierceable septum caps so the carousel is never opened in the house |
| **Carousel cooling, worked** | Insulated carousel held at **≤8 °C with a logged temperature trace**. Pull-down load: 25 × 2 g of buffer = 50 g → Q = 0.050 × 4,186 × 22 K = **4,605 J**. Steady leak through 30 mm of PU insulation (k = 0.025 W/m·K) over a 0.06 m² box at ΔT 32 K = 0.025 × 0.06 × 32 / 0.030 = **1.6 W**, plus lid and wiring paths ≈ 4 W total. A 20 W Peltier stage at COP ≈ 0.5 delivers 10 W of gross cooling, so only **≈6 W is available for pull-down** once the leak is paid, and pull-down takes 4,605 / 6 = **≈770 s ≈ 13 min** (not the ≈7 min that ignoring the leak term would suggest), plus the thermal mass of the carousel body itself. **Consequence, declared: the carousel is pre-cooled at the dock before the sampling mission, not in the row.** Holding 4–6 W for a 6 h mission draws ≈24–36 Wh — negligible against the pack, unlike the pull-down |
| Sharps handling | Used tips are ejected into a sealed sharps canister on the tool, not dropped in the row |
| Envelope / mass | 95 × 190 mm, 1.30 kg including a loaded carousel; CoG offset 170 mm, 3.5 N·m dynamic |

#### 8.8.3 Protocol constraints that are mechanical requirements

| Requirement | Mechanical consequence |
|---|---|
| **Maximum 6 h from punch to laboratory** | The carousel's hold-time budget and the mission planner's return-to-dock constraint, not an aspiration |
| Tissue-selection rule set by the pathologist (tobamovirus titre varies strongly with tissue age — young symptomatic leaf, not old) | The arm must reach young upper-canopy leaf, which sets a mast-height requirement for this tool specifically |
| Declared pooling scheme, maximum 5 plants per pool, with its dilution penalty stated | Tube indexing must support multi-plant deposition into one tube, and the barcode record must carry the plant list |
| **One negative-control tube per carousel** | The 25th magazine position and a carousel slot are reserved; a carousel that returns without its negative control is rejected at the laboratory |
| Sampling before 10:00 for best RNA integrity | Scheduling constraint; the tool is fitted for the morning window |
| No virus call is closed on imagery alone | The sampler is the only route to a confirmed call, which is why its cross-contamination control is the strictest on the machine |

#### 8.8.4 Cycle, failure modes, sterilisation

**Cycle, 34 s:** approach, assist arm flattens the leaf 7.0 s · tip pickup from the magazine and chuck verify 3.0 s · 4 punches at 1.8 s = 7.2 s · tube index, septum pierce, deposit and barcode confirm 6.0 s · tip eject to sharps 2.0 s · anvil wipe and dry-heat cycle on chuck and anvil 5.0 s · retract 4.0 s = **34.2 s**. This is the longest cycle in the tool set and it is correct that it is: a sample that cross-contaminates is worse than no sample.

| Failure mode | Detection | Response |
|---|---|---|
| Punch misses or tears instead of cutting | Punch force trace; disc-present check at the tube (mass by carousel load cell, 1 mg resolution) | Re-punch on the same leaf at a new location, up to 4 attempts; sample voided below 3 discs |
| Disc sticks in the tip and reaches the next sample | Disc-present check; single-use tip makes this a within-sample error only | Tip ejected with the disc; sample voided and re-taken |
| Carousel temperature excursion | Logged trace, 1-minute interval | Mission aborted to dock above 8 °C for more than 10 cumulative minutes; the trace travels with the samples |
| Buffer tube leak | Carousel tray sensor | Affected slot locked out; carousel returned |
| Cross-contamination between plants | **Control:** one negative-control tube per carousel and a periodic blank run with a sterile tip and no leaf contact | A positive negative-control invalidates the carousel; this is the gate that proves the single-use-tip design works |

**Sterilisation.** Primary method is **not** sterilisation at all — it is **single use**, which is the only method whose efficacy does not have to be argued. Secondary dry heat on the chuck and anvil at ≥250 °C for ≥3 s, two-channel confirmed. Hypochlorite is prohibited on the chuck (martensitic components) and on the tip magazine; the external tool body, 316L structure and PA12 shroud are hypochlorite-compatible with a rinse. Alcohols are excluded as a virus control.

---

### 8.9 On-robot sterilisation station

This is the subsystem that decides whether a cutting robot is an agronomic asset or the most efficient disease vector that can be put in a greenhouse. ToBRFV, PepMV and CGMMV are mechanically transmitted and exceptionally stable, and a single contaminated blade can touch thousands of plants before anyone notices.

#### 8.9.1 Three stages, in this order, and why the first one is the one everybody omits

Horticultural disinfection practice is consistent on one point above all others: **disinfectants are inactivated by organic matter, so sap and soil must be physically removed before any chemistry is applied** ([Univ. of Missouri IPM](https://ipm.missouri.edu/MEG/2018/1/cleaning_pruning_tools), [Univ. of Minnesota Extension](https://blog-fruit-vegetable-ipm.extension.umn.edu/2018/10/how-to-disinfect-tools-and-equipment.html), [Univ. of Arizona Extension](https://extension.arizona.edu/sites/extension.arizona.edu/files/attachment/SanitizingTools.pdf), [Greenhouse Management](https://www.greenhousemag.com/article/gm0514-tools-sanitation-practices), [Iowa State](https://yardandgarden.extension.iastate.edu/faq/how-do-i-sanitize-my-pruning-shears), [UC ANR](https://ucanr.edu/node/145814)). A single dip of a sap-fouled blade into a bath is **actively worse than nothing**: it inoculates the bath, and the bath then inoculates every blade after it.

| Stage | Mechanism | Specification |
|---|---|---|
| **1. Mechanical scrub and rinse** | ø20 mm rotating brush, PEEK bristles, 2,000 rpm, pressed to the blade faces, flanks and hinge, plus a 0.5 mm-orifice water/surfactant jet at 2 bar | Brush 1.5 s. The jet is **pulsed, not continuous**: at 2 bar a 0.5 mm orifice flows ≈3 ml/s (Q = C_d·A·√(2Δp/ρ) = 0.8 × 0.196 mm² × 20 m/s), so the 0.15 s pulse specified delivers **≈0.5 ml per event**. A continuous 1.5 s jet would use ≈4.5 ml and empty the on-board tanks in well under a working day, which is why the pulse duration — not the orifice — is the controlled variable. **This is the stage most designs omit and the one that makes the other two work** |
| **2a. Dry heat — primary** | Induction or resistive heating of the full contact surface | **≥250 °C for ≥3 s at the coldest measured point on the contact surface, two-channel temperature confirmed.** See §8.9.2 |
| **2b. Chemistry — parallel candidate** | Flooded application in a **closed cup** with a used-fluid return tank | ≥10,000 ppm free chlorine hypochlorite, or a disinfectant whose label carries a **specific tobamovirus claim**, at label contact time. Zero release onto substrate or into the drain-water stream — the drain EC/pH sensors would otherwise read our disinfectant and fertigation recirculation would carry it to the roots |
| **3. Forced dry** | Dried-air blast from the common air system, 6 bar through a 2 mm manifold | 2.0 s; a wet blade never touches tissue, enforced by a mechanically interlocked shield |
| **Adjunct only: UV-C** | 254 nm array in each rack slot, on already-cleaned, already-dried tools | **≥100 mJ/cm² at the worst-case shadowed point**, measured with a mapping dosimeter on the actual jaw geometry, with lamp output derated to 70 % end-of-life. Specified as a **dose**, never as a time. Interlocked to a closed slot |

**UV-C is deliberately demoted, and so is temperature-only evidence.** No verified dose data was found for virus inactivation on a sap-smeared blade; UV-C is shadowed by crevices and absorbed by a sap film, so a bladed jaw shadows itself. That is a fair criticism — and it applies with equal force to dry heat, which is why §8.9.3 subjects dry heat to a biological test rather than a thermocouple reading. A setpoint is not a log reduction.

#### 8.9.2 Dry-heat energy, worked — and why the thermocouple goes on the flank, not the edge

Main proposal §4.8 specifies ≥250 °C for ≥3 s at the coldest measured point; §9.4.1 specifies >200 °C for ≥2 s. **Declared deviation: this document adopts the stricter figure (≥250 °C, ≥3 s) throughout, because the two are the same method at different margins and designing to the looser one would fail the stricter gate.**

The two known failure mechanisms are **carbonised sap insulating virus from the hot surface** and **edge-only heating leaving the jaw flanks and hinge cold**. The second is an arithmetic problem:

- Heating only the **edge strip** — 25 × 2 × 0.6 mm = 30 mm³ = 0.234 g of steel — through ΔT 220 K needs 0.234 × 10⁻³ × 460 × 220 = **23.7 J**, i.e. about **24 W** over 2 s at 50 % coupling efficiency. Cheap, fast, and it is exactly the design that leaves the flanks and hinge cold.
- Heating the **whole blade** — 12 g — through the same ΔT needs 0.012 × 460 × 220 = **1,215 J**, i.e. **≈608 W into the blade** over 2 s, or **≈1.1 kW drawn** at 55 % induction coupling efficiency.

1.1 kW for 2–3 s cannot come off the 48 V bus as a step load without disturbing everything else on it, so the station carries its own buffer: a **6 F bank discharged 48 → 38 V stores ½ × 6 × (48² − 38²) = 2,580 J**, comfortably covering the 2.2 kJ drawn per event with a recharge window of several seconds inside the 5.2–6.0 s de-leaf cycle.

Three consequences, all declared rather than discovered later:

1. **Temperature confirmation is measured on the jaw flank and the hinge, not on the edge.** Two independent channels (a flank-embedded thermocouple and a pyrometer sighted on the hinge fillet) must both read ≥250 °C before the next cut is permitted. An edge-only measurement would pass a station that sterilises nothing but the edge.
2. **Blade material is forced.** Induction needs a ferromagnetic target, so the blade is martensitic stainless or cermet-coated tool steel, never austenitic 316L and never plated — plating spalls under repeated thermal cycling. This is the chain that makes hypochlorite incompatible with the blade and dry heat mandatory, as set out in §8.0.2.
3. **Energy, declared against the platform budget.** At roughly 3,000 sterilisation events per working day, 1,215 J delivered into the blade is 3.6 MJ ≈ 1.0 kWh/day of useful heat, but the figure the battery sees is the **drawn** one: 2.2 kJ per event × 3,000 = **6.6 MJ ≈ 1.8 kWh/day**, about **17 %** of the ~11 kWh/day single-robot platform energy figure. This is a real load that a per-plant hygiene protocol imposes on the energy budget, and it is stated here so the platform section carries it rather than absorbing it as a surprise.

#### 8.9.3 Fluid, materials and consumables

| Item | Specification |
|---|---|
| Tanks | Within the 8 L nominal declared in the platform mass budget: **4 L clean + 4 L used-fluid return**, both level-sensed, both in a bunded bay. At ≈0.5 ml per scrub event that is ≈8,000 scrub cycles, i.e. roughly 2.5 working days between dock service |
| Wetted path | CPVC/PVDF tubing, PP manifold, HDPE tanks, **FKM** dynamic seals, **peroxide-cured food-grade EPDM** static gaskets, 316L fittings — a path that tolerates hypochlorite, peroxygen and peracetic chemistry |
| **Kept away from hypochlorite** | Martensitic blade and punch chuck; the changer's hardened locking parts; actuator housings; anodised aluminium anywhere. Anodising is also attacked by high-pH alkaline cleaners |
| Chemistry by pathogen class | Peroxygen (potassium peroxymonosulfate class) and hypochlorite at ≥10,000 ppm for the tobamovirus group at full label contact time; benzoic-acid-based surface disinfectants for dock surfaces, trays and structure; peroxide/peracetic blends for water-contact parts. **Quaternary ammonium compounds and alcohols are largely ineffective against tobamoviruses and viroids and are permitted only for non-crop-contact housekeeping.** Quat compatibility with EPDM is expected but is not evidenced by any retrieved source and is a bench-confirmation item |
| Enclosure | Station bay IP66 and IP67 dual-marked, dock face angled ≥15° so sap and condensate drain, no horizontal ledges, no upward-facing connectors, bottom-entry glands with drip loops |
| Consumables with a replacement rule | Brush head (cycle count), blade (cycle count, dulling trace), roller cartridge (zone changes), clip and caliper pads, shoe feet and skirt, punch tips (single use), UV-C lamps (lamp-hours, derated to 70 % at end of life), filters and dryer element |

#### 8.9.4 The validation gate — a hard Phase-1/Phase-2 boundary

Temperature is not inactivation, and this is the test that closes the gap. **Before any cutting tool touches a second plant in the client's house:**

1. **Carrier tests on the actual blade, roller and jaw geometry**, spiked with infective sap from the client's own isolates (ToBRFV, PepMV, CGMMV as applicable), at the design contact times, **including a worst-case sap-loaded, not-pre-cleaned arm** — because that is the carbonisation failure mechanism, and it must be disproved, not assumed away.
2. Readout by **bioassay on an indicator host plus RT-PCR**, with the pathologist's agreed interpretation of Ct versus infectivity. RT-PCR alone does not prove inactivation.
3. Acceptance: **≥4 log reduction in infectivity with no transmission in the bioassay arm, n ≥ 20 per condition.**
4. Negative and positive controls per run; protocol, raw data and sign-off co-owned with the client's plant pathologist, who holds veto.
5. **Until validated, a cutting tool is assumed to be a vector** and is scheduled as one: one block per tool set, tool sets quarantined between blocks, no cutting at all in a compartment with an open virus investigation.
6. **If neither dry heat nor chemistry passes**, the blade-free snap/twist head of §8.2 becomes the only permitted de-leafing tool and blade harvesting is deferred — and the single-use punch tip of §8.8 becomes the model for every other contact tool, i.e. per-plant replaceable contact surfaces rather than per-plant sterilisation.
7. Every sterilisation event logged with tool serial, method, fluid batch, measured contact time, blade flank and hinge thermocouple traces, UV lamp-hours and fluid level. This log is the auditable artefact the client's biosecurity SOP is built on, and it is also what makes an outbreak traceable and bounded.

**Zoning.** The scheduler sequences clean → suspect, never the reverse. A suspect zone gets a dedicated tool set that does not leave the zone until laboratory results return. The changer refuses any tool whose 1-Wire EEPROM does not carry a valid, recent sterilisation record — an unsterilised tool is mechanically mountable and functionally blocked.

---

### 8.10 Consolidated sterilisation and disinfectant-compatibility matrix

Rows are tool contact surfaces; this is the table a maintenance technician and an auditor both read.

| Contact surface | Material | Dry heat ≥250 °C | Hypochlorite ≥10,000 ppm | Peroxygen / peracetic | Alcohol (housekeeping only) | Primary method |
|---|---|---|---|---|---|---|
| Peduncle / de-leaf blade, counter-jaw edge, punch chuck | 1.4125 at 56–58 HRC | **Yes — primary** | **No** (pitting) | Avoid | No virus claim | Dry heat |
| Cauterising loop | NiCr 80/20 in PEEK | **Yes — self-heating** | No | Avoid | No | Self-sterilising only if §8.9.4 passes |
| Suction cup, cage fingers, cradle, retention basket | Food-grade silicone / TPU over 316L | No (elastomer) | With rinse; food-contact clearance required before fruit contact | Yes, rinse-free actives preferred | No | Rinse-free food-cleared active + dryness confirmation |
| Snap/twist rollers | Peroxide-cured EPDM on 316L | No | With rinse | **Yes** | No | Scrub + chemistry + dry; replaceable cartridge at zone change |
| Fruit chute and crate interface | 316L mill finish + silicone liner | Local only | With rinse | Yes | No | Dock-level wash per §8.9 |
| Leaf-clip pads and electrode | PEEK, polyimide, gold-over-nickel | No | With rinse | Yes | No | Scrub + chemistry + dry; pads consumable |
| Caliper jaw faces | 316L + PEEK face | Marginal — PEEK degradation to be tested | With rinse | Yes | No | Scrub + chemistry + dry |
| e2 contact shoe feet and skirt | PEEK, silicone | No | With rinse | Yes | No | Sterile cartridge exchange at zone boundary |
| Micro-sprayer fluid path | CPVC/PVDF/PP/FKM | No | **No** — label and compatibility conflict | Per label | Per label | Product-specific line flush |
| Micro-sprayer skirt, nozzle shroud, tray | 316L, PP, FKM | No | With rinse | Yes | No | Scrub + chemistry + dry |
| Pollination pad | Food-grade silicone | No | — | — | — | **Single-use/per-row replaceable consumable** |
| Leaf-punch tip | Pre-sterilised tube | — | — | — | — | **Single use** |
| Station wetted path and tanks | CPVC/PVDF/PP/HDPE/EPDM/FKM/316L | — | Yes | Yes | Yes | Flooded chemistry with return tank |
| Tool bodies, shrouds, changer exterior | 316L, black-dyed PA12 | No | With rinse | Yes | Yes | Dock wash-down per L3 tier |

**Validation deliverables arising from this section, for §13:** a biological inactivation test on inoculated blade, roller and jaw geometry with a stated log-reduction criterion (not an element-temperature check); a UV-C dose map on the actual jaw geometry at 70 % lamp derating; a destructive bruise audit at 24 h and 72 h, blind, n = 100 versus n = 100; a crop-force programme at ≥60 samples per crop per season stage to set force limit (ii); a chemical-immersion matrix of every elastomer, printed polymer and coating against the client's actual chemistry at concentration, 45 °C, 30/90/180 days, measuring hardness shift, volume swell and compression set — mandatory because the published gasket charts openly disagree on hypochlorite; third-party IEC 60529 testing of each tool body family; thermal-cycling endurance on the blade, PEEK caliper face and punch chuck; and an aerosol-dispersal evaluation before any air-pulse pollination head is permitted.

**Open items carried from this section into §14:** the harvest-tool envelope closure at ≤1.90 kg; the Phase-1 crop-force results, on which every grip and abort limit depends; whether dry heat or chemistry passes §8.9.4 at all; PEEK degradation under repeated dry-heat cycling; quaternary-ammonium compatibility with EPDM, which no retrieved source evidences; the UV-C dose required for tobamovirus inactivation on a sap-contaminated surface, for which no data was found; FSSAI and BIS food-contact requirements for India, not confirmed by any retrieved source; and the published-but-unread tool-mediated-transmission literature ([Springer item](https://link.springer.com/10.1007/s42161-023-01584-x), [Research in Plant Disease item](https://doaj.org/article/2cd58476cf74431981814f6357299d52)), which should be read before the §8.9.4 protocol is frozen.

## 9 Enclosures, sealing, corrosion and washdown

### 9.0 What actually kills machines in this environment

Before any IP number is written down it is worth being precise about the threat, because the wrong threat model produces the wrong specification and a machine that passes its tests and fails in the house.

In an Indian polyhouse at 15–45 °C and 40–95 % RH with nightly condensation, the four mechanisms that remove robots from service are, in descending order of observed likelihood across comparable machines:

1. **Condensation inside sealed boxes.** A sealed enclosure breathes with every diurnal temperature cycle, draws in saturated air, and deposits liquid water on the coldest internal surface — usually a heatsink or a connector shell. This is a slow, cumulative, guaranteed process; it needs no cleaning event and no rain. It is the dominant failure mode and it is not addressed by raising the IP digit.
2. **Chemical attack at seals and coating defects**, from the house's own disinfection and spray chemistry (hypochlorite, Virkon-class peroxygen, quaternary ammonium compounds, sulphur vapour, pesticide carriers) plus fertigation salts.
3. **Abrasive paste ingress** — cocopeat dust plus condensate makes a mildly conductive, mildly acidic slurry that wicks into any upward-facing joint and into every rotating seal on the drivetrain. On a wheeled machine this reaches the hub motors, the stabiliser-leg screws and the mast linear guides — a set of sliding and rotating interfaces that a stationary machine simply does not have.
4. **Cleaning jets**, applied by a human with a hose who was not told the limit.

Only (4) is what an IP test measures. The specification below therefore treats ingress protection as *one* of five controls — alongside pressure equalisation, dew-point management, material zoning and self-draining geometry — and the tests in §13 are weighted accordingly.

**One common specification habit is rejected outright:** targeting IP67 alone on tools and the wrist. On the standard's own terms that does not cover jetting at all, and the reason is set out in §9.1.

### 9.1 IP code semantics, stated correctly

The second characteristic numeral of IEC 60529 is hierarchical **only up to and including 6**. IP66 therefore implies IP61 through IP65; **IP67 and IP68 do not imply IP65 or IP66**, because immersion and jetting are different tests with different seal failure modes. A device that must survive both jets and immersion must be **dual-marked** (e.g. IP66/IP67) and tested to both ([IEC 60529 Ed. 2.2 text](https://law.resource.org/pub/us/cfr/ibr/inc/iec/iec.60529.2013.pdf), [protection-class summary](https://www.baumer.com/in/en/service-support/technology-highlights/protection-classes/a/Know-how_Protection-classes)).

Test severities we are buying when we write each number:

| Code | Water test | Nozzle / condition | Duration |
|---|---|---|---|
| IP65 | Jets | 6.3 mm nozzle, 12.5 L/min, 2.5–3 m | ≥3 min, 1 min/m² |
| IP66 | Powerful jets | 12.5 mm nozzle, ~100 L/min, 2.5–3 m, any direction | ≥3 min, 1 min/m² |
| IP67 | Temporary immersion | 1 m head | 30 min |
| IP69K | High-pressure, high-temperature jets (**ISO 20653, not IEC 60529**) | 80–100 bar flat jet, +80 °C water, 100–150 mm standoff, 14–16 L/min, at 0/30/60/90°, on a ~5 rpm turntable | 30 s per angle, 2 min total |

**We do not claim IP69K anywhere on this machine.** An 80 bar, 80 °C flat jet at 100 mm attacks elastomer seals by a mechanism (extrusion out of the groove, thermal softening under local pressure) that no amount of static sealing design defends against on a 370 kg mobile machine with a mast, four hub seals, four leg screws and a tool changer. Instead:

- The **documented cleaning method is a low-pressure rinse and wipe** — garden-hose pressure (≤4 bar at the nozzle), ≤40 °C, chemistry per §9.4, followed by compressed-air blow-off of the drive and a forced-air dry cycle at the dock. This is printed in the operating manual, on a label at each wash point, and taught in the Level-1 technician course.
- The machine is **rated for the cleaning method it will actually receive**, with IP66 as the jet rating so that a non-compliant hose event is survivable rather than terminal.
- The wheel-wash arch at the dock (platform item, §3.10 of the main proposal) is specified at **≤4 bar, fan jets directed at the tyres and wheel arches only, never at the hub seal face or upward at the chassis underside**.

Honest consequence: if the client's biosecurity SOP mandates a high-pressure hot washdown of all equipment entering a block, this machine does not meet that SOP without an ISO 20653 programme and a different seal architecture, and that is a commercial decision to take before Phase 2, not a defect to discover in Phase 3. It is carried as an open question in §14.

### 9.2 IP and environmental targets per zone

The chassis is divided into five sealing zones by height and exposure, matching the wet/dry zoning of the chassis section. Heights are from ground, referenced to the 275 mm deck top and the 100 mm nominal ground clearance.

| Zone | Contents | Height band | Ingress target | Verification |
|---|---|---|---|---|
| **Z1 — Underbody / wet** | Floor pan underside, wheel arches and liners, hub-motor seal faces, stabiliser-leg screws and bellows, recovery eyes | 0–275 mm | Structure: no rating (open, self-draining, rinsable). Any electrical item in Z1: **dual-marked IP66 plus an immersion rating** — IP67 (1 m, 30 min) as the minimum, IP68 accepted only where the maker states the depth and duration on the marking, because IP68 severities are agreed per product and are not fixed by the standard | IEC 60529 on the component; function test after 10 wash cycles |
| **Z2 — Main dry bay** | Battery pack and BMS, FOC drives, DC-DC, safety controller, compute module and carrier, contactors | 275–900 mm, inside the frame | **IP66** enclosure with pressure-equalising membrane vent + anti-condensation heater | Third-party IEC 60529 IP66 report per enclosure family + §13 T-9 damp-heat cycling |
| **Z3 — Mast and carriage** | Ball screw, nut, safety nut, linear guides, 4-roller carriage, brake, energy chain, limit switches | 275–2,150 mm | **Not enclosable.** Protected by bellows/wiper covers over the screw, a closed energy tube (not an open chain) and a downward-draining mast cap. Electrical items on the carriage **IP66/IP67 dual-marked** | §13 T-10 dust-and-rinse cycling with screw torque and carriage preload measured before and after |
| **Z4 — Arm, wrist, changer, tools** | Tool changer master and tools, wrist camera/light clusters, sprayer tool, sampler carousel, sterilisation cup | 250–3,250 mm | **IP66/IP67 dual-marked** on every tool body and the changer face; arms hardened per §9.6 | IEC 60529 both regimes; chemical immersion coupons per §13 T-13 |
| **Z5 — Sensing and signalling** | 3D LiDAR, safety scanners, radar, stereo and surface cameras, beacon, horn, marker-reading optics | 150–1,500 mm | **IP66 minimum**, bought-in ratings accepted only against the maker's own IEC 60529 statement; window hoods and heated windows per §9.5 | Read-rate and false-positive rate before/after wash and fog, §13 T-11 |

Cross-reference: the safety performance levels attached to the Z5 devices and the mast brake are specified in the main proposal's platform safety table (SF-01 to SF-12) and are not restated here.

### 9.3 Condensation — the arithmetic, and why a vent alone is not enough

This is the single most under-specified item in most agricultural robot designs, so it is worked rather than asserted.

**Breathing volume.** The main dry bay (Z2) free air volume after packing is estimated at **40 L**. A diurnal swing from 15 °C (pre-dawn) to 40 °C (afternoon, with internal dissipation) is ΔT = 25 K about a mean of ~300 K. For a vented enclosure at constant pressure the exchanged volume per half-cycle is

ΔV = V × ΔT / T = 40 L × 25 / 300 = **3.3 L per breath**.

**Water carried in.** At 35 °C the saturation absolute humidity is ≈39.6 g/m³, so at 95 % RH the incoming air carries approximately **37.6 g/m³**. Each inhalation therefore brings in

0.0033 m³ × 37.6 g/m³ ≈ **0.12 g of water**.

Two inhalations per day — the diurnal cycle plus one wash-and-dry or load-driven swing — over a 330-day season:

0.12 g × 2 × 330 ≈ **80 g/season**.

Not all of that condenses and not all of what condenses stays — but even 20 % retention is ~16 g of liquid water per season inside a box containing a 48 V battery pack and a compute module. There is no desiccant pack that absorbs 80 g/season and no realistic service interval that replaces one often enough. **Desiccant is rejected as a primary control.**

**The three controls we do use, in order of effect:**

1. **Pressure-equalising hydrophobic membrane vent** (ePTFE class), one per enclosure, mounted on a *downward-facing* or side face, sized for the 3.3 L/half-cycle above with a large margin so the enclosure never develops a pressure difference that drives water past a gasket. The vent breaks the suck-in-through-the-seal mechanism; it does not stop water vapour, and we do not claim it does.
2. **Dew-point margin by heating.** The control objective is: *interior surface temperature ≥ ambient dew point + 3 K, at all times, including during a forced-dry cycle.* Heater power, worked for Z2: enclosure external area ≈ **1.2 m²**, overall heat transfer coefficient for a thin stainless/aluminium wall with internal and external natural convection taken at **U ≈ 4 W/(m²·K)**. Steady-state power to hold a 3 K elevation:

   P = U × A × ΔT = 4 × 1.2 × 3 = **14.4 W**.

   Specify a **25 W PTC self-limiting heater with a hygrostat/thermostat controller** per enclosure, giving ~1.7× margin for wind-chill from the house circulation fans and for the pull-down after a wash. Two enclosures (Z2 main, Z2b arm-control bay) → **50 W installed, 15–30 W average when enabled.** This load is real, it runs at night when the robot is working, and it must appear in the platform energy budget as its own line rather than being absorbed into "electronics". It is a load that is routinely left out of agricultural robot power budgets, and the duty-cycle figure must be closed with it included. Flagged in §14 as OQ-4.
3. **Thermal design that puts the cold spot where water can leave.** Every enclosure has a defined **condensate low point** with a 6 mm labyrinth drain (open to atmosphere, screened, downward, outside the sealing line) and the cold plate / heat exchanger plenum is arranged so that the first surface to fall below dew point is that drain path and not a PCB. Internal shelves are perforated and sloped ≥3° to the drain.

**PCB protection.** All PCBs that we design are **conformal coated to IPC-CC-830 class requirements**, with masked connectors, test points and heatsink interfaces. Coating chemistry: **silicone (SR) as the baseline** for condensing service at up to 45 °C ambient and 95 % RH, accepting the rework penalty, with **acrylic (AR) permitted only on low-voltage signal boards that are field-replaceable**. Parylene is held as the option for the two highest-value, lowest-reworkability assemblies (safety controller, BMS) and is a procurement and lead-time decision rather than a technical one. Bought-in modules (compute carrier, FOC drives, BMS) are coated by the maker where offered and otherwise coated by us with the maker's written agreement and with a documented masking drawing. The specific coating/board combinations and their qualification are **not closed** and are carried as OQ-5 in §14.

### 9.4 Gaskets, seals and the disinfectants they must survive

The published elastomer compatibility charts **disagree with each other on sodium hypochlorite** — one sanitary guide rates EPDM excellent while a CIP chart rates it fair — which is almost certainly a concentration effect. We therefore specify by family and then validate by immersion, rather than quoting a chart as if it settled the matter.

| Application | Material | Rationale and limits |
|---|---|---|
| Static enclosure gaskets, cabinet lids, mast covers, access panels, dock-apron covers | **Food-grade peroxide-cured EPDM, 60–70 Shore A, closed-cell or solid profile, no foamed-in-place PU** | Explicitly suited to peroxygen/oxidising disinfectants, hot water and alkalis; validated by at least one maker in hypochlorite solution, dilute nitric and 1 % NaOH. **Poor in oils and fats** — so never used on the gearbox, compressor or hydraulic-adjacent faces |
| Sprayer fluid path, micro-sprayer cartridge face seals, tool-changer sealing face, cable glands within splash range of the sprayer, sampler wetted O-rings | **FKM** | Broadest chemical breadth, including pesticide carriers and solvents where EPDM swells |
| Hub-motor and stabiliser-leg rotary/sliding interfaces | **Labyrinth or flinger seal ahead of a sprung lip seal (FKM lip)**, never a lip seal alone | A single lip seal in a cocopeat-paste environment is a wear pump. The labyrinth takes the slurry, the lip takes the film |
| Thermal interface, soft pads, vibration isolators | Silicone (fluorosilicone where spray-exposed) | Temperature range and durometer duty only |
| **Banned** | NBR/Buna anywhere; silicone as a general static seal; foamed-in-place polyurethane gaskets | NBR fails against oxidisers; silicone is only fair against hypochlorite and is permeable; foamed PU cannot be replaced in the field and traps residue |

**Seal design rules.** Gaskets are *replaceable and visually distinct* (a coloured food-grade compound, so a missing or mis-seated seal is visible at the daily check); every gasket sits in a machined or formed groove with a defined compression of **20–30 %** and a groove fill ≤85 %; no gasket is loaded in tension around a corner radius below 10 mm; every lid uses captive hardware with domed heads so a fastener cannot be lost into the crop; and no sealing face is a bent sheet edge.

**Chemistry the machine is rated for, and the one it is not.** The materials above are compatible with **70–75 % alcohol, hydrogen-peroxide and peroxygen (Virkon-class) products at label dilution, and quaternary ammonium compounds**, and with **sodium hypochlorite at label dilution for wipe-and-rinse contact, with a mandatory potable-water rinse and dry within 10 minutes.** Continuous or pooled hypochlorite contact is *not* accepted on any austenitic stainless surface: the corrosion literature is explicit that neither 304 nor 316L is suitable for continuous hypochlorite exposure and that commercial hypochlorite carries a large free-chloride load ([chlorine vs chloride, grade selection](https://assda.asn.au/stainless-steel/grade-selection/chlorine-vs-chloride), [stainless trap corrosion in hypochlorite service](https://orf.od.nih.gov/TechnicalResources/Documents/DTR%20White%20Papers/FinalTrapCorrosionWhitePaperdocsanitized_508.pdf)).

**The biosecurity consequence must be faced, not buried.** The machine's virus mission (tobamovirus triage, mechanical transmission control) wants an efficacious chemistry at the blade and die; alcohol is reported by protected-cultivation guidance as unreliable against tobamoviruses. Letting the *materials* decide the *chemistry* would defeat the mission. The resolution is zoning, not compromise:

- The **tool sterilisation station's wetted path is built entirely from hypochlorite-tolerant materials** — CPVC or PVDF for lines and nozzles, HDPE for the tank and bund, FKM for dynamic seals, PVDF or titanium for the dip-cup body — so that hypochlorite or a peroxygen product can be used at full efficacy at the one place where efficacy decides whether the robot is a vector. A rinse-and-forced-dry stage follows every dip, and the station is itself a drained, bunded, replaceable module.
- **Alcohol remains only as a secondary wipe** on surfaces that cannot tolerate the primary chemistry.
- Where a blade's own material cannot be made hypochlorite-tolerant without losing edge retention, the answer is a **per-plant or per-row replaceable blade/die cartridge**, specified as a consumable with a stated replacement interval, rather than a chemistry claim.
- The efficacy of whatever is chosen is a **biological** acceptance test (§13 T-16), not a temperature or contact-time assertion.

### 9.5 Conformal (self-draining, cleanable) design rules

These are drawing-release rules, checked on every part by the mechanical reviewer, and they are what actually delivers washdown performance on a machine that is only rated IP66.

**Geometry**

1. **No upward-facing horizontal surface anywhere.** Every externally exposed top face is sloped **≥3°, with 5° preferred**, draining to a defined edge away from the drivetrain and away from the crop row. Enclosure roofs are single-plane sloped, not flat with a drip edge.
2. **No upward-facing connectors, glands or vents.** All gland plates face downward or, where packaging forbids it, side-face with a **drip loop below the entry** and the cable's lowest point at least 50 mm below the gland.
3. **Internal corner radii ≥6 mm** on all cleanable surfaces; external edges radiused or chamfered ≥2 mm so a wipe cloth and a worker's hand both survive contact.
4. **No crevices, lap joints or spot-welded overlaps in the wetted zone.** Joints are either continuous-welded and ground flush, or they are fully gasketed and bolted, with no third option. Lap joints are permitted only above the splash line in Z2's interior.
5. **No exposed threads, no open tube ends, no blind pockets.** Every tube end is capped or welded closed; every hollow section drains at its lowest point via a 6 mm hole; frame members are oriented so no section can hold water. Thorvald-pattern cable-inside-tube routing is adopted for the wheel and leg harnesses, with vent/drain holes at both ends of each run so the tube does not become a condensation trap ([Thorvald greenhouse platform paper record](https://doaj.org/article/db27fc167a354ed4b8eade3738d996f7)).
6. **T-slot discipline.** T-slot extrusion is used only in the Z2 interior and the sensor mast, never as an exposed exterior surface, and **every unused slot is plugged with a continuous slot cover**. Open T-slots in a disinfected, cocopeat-dusty house are an anti-hygienic feature by design; the slot-cover rule is what makes the section usable at all ([T-slot design guidance](https://docs.vention.io/docs/designing-with-t-slot-aluminum-extrusions), [T-slot fundamentals](https://www.xometry.com/resources/machining/t-slots/)).
7. **Surface finish.** Cleanable stainless surfaces are specified at the **cold-rolled mill finish (2B), typically Ra 0.2–0.5 µm**, which is already well inside the Ra 0.8 µm limit that 3-A and EHEDG practice applies to product-contact surfaces — so **no mechanical polishing is bought.** The scientific review position is that below about Ra 0.8 µm the topography no longer governs cleanability, which makes a mirror finish effort with no hygiene return ([stainless finish vs cleanability review](https://eprints.soton.ac.uk/199703/1/3.S14StainlessSteelFST10.pdf), [hygienic design techniques](https://my.3-a.org/Portals/93/Documents/Annual%20Meetings%20Presentations/May1_Basics_02_Hygienic%20Design%20Considerations%20and%20Techniques.pdf)).
8. **Welds in the wetted and produce-contact zones** are full-penetration, free of pits, folds, cracks and crevices, at least as smooth as the parent surface, and **placed on flat faces, never in internal corners**. Dye-penetrant records per the EHEDG Doc 2 procedure are a release deliverable; the design review basis is **EHEDG Doc 8, 3rd ed. (2018)**, with **EN 1672-2** and **EN ISO 14159** as the harmonised hygiene standards ([EHEDG document index](https://goudsmitmagnetics.com/uploads/pdf/ehedg-doc-eng.pdf), [hygienic design of processing equipment](https://www.food-safety.com/articles/4350-hygienic-design-of-equipment-in-food-processing)). **We claim EHEDG-principles-compliant design; we do not claim EHEDG certification**, because none has been applied for.

**Drainage and drying**

9. The **floor pan is a drained tray, not a sump**: 6 mm SS316L, sloped 3° to two rear corner drains with 12 mm screened outlets, so a wash, a condensate run or a 250 ml sprayer spill leaves the machine rather than sitting under the battery tray.
10. Each tool-rack slot is an individually **bunded drip tray** draining to a 3 L return tank, so disinfectant and sap do not cross-contaminate between slots or reach the floor of the house.
11. A **forced-air dry cycle at the dock** (blower, 3–5 min, ambient air, directed at the drive, mast base, changer face and rack) is part of the end-of-wash sequence. Drying is a specified operation, not an assumption.

**Crop protection, which is the inverse requirement**

12. Every surface the crop can touch is **smooth, convex and snag-free**: chamfered low-friction HDPE side guards, UHMW-PE scuff strips at the two heights where strings and trusses are encountered, no protruding fasteners, no exposed cable, and a tear-away mast-head guard. The swept envelope of the mast, arms and energy tube against the plant wall is a **required study** before design freeze (§13 T-14). Scuff strips alone are not an answer to snag: they protect the plant from the chassis skin, not from the mast, the arms or the cable tube. The study is carried as OQ-7 until it exists.

**Sensor windows**

13. Optical windows are **recessed under a hood, tilted 10–15° from vertical** so droplets run off rather than bead in the field of view, with a heated window (2–5 W) on the LiDAR and the forward stereo head to keep them above dew point, plus a wiper or air-knife on the downward surface camera, which is the dirtiest optic on the machine. Window material: borosilicate or coated PMMA, replaceable as a consumable.

### 9.6 Corrosion strategy and material zoning

The corrosion strategy is **zoning plus geometry first, grade escalation second**, because on a wheeled machine with a 1.75 m mast, mass is a stability and energy variable: stainless is about **2.9×** the density of aluminium (7.9 vs 2.70 g/cm³), so an all-stainless chassis would be paid for twice, in tip-over margin and in runtime.

| Zone | Exposure | Material policy |
|---|---|---|
| Z1 underbody, floor pan, wheel arches, leg screws and feet | Continuous wet, abrasive paste, fertigation salts, wash chemistry | **SS316L** structure and fasteners; HDPE liners; UHMW-PE wear strips. No aluminium below 275 mm except the hub-motor housings as supplied |
| Z2 frame and dry bay | Condensing humidity, occasional splash | **6063-T6 / 6082-T6 aluminium**, duplex finish (see below); SS316L floor pan interface; A4/316 fasteners with isolation |
| Z3 mast | Dust, condensate drip, occasional splash | Hardened steel screw and linear guides as supplied (they cannot be stainless and keep their load rating at this size), protected by bellows and wipers, with a specified re-lubrication interval and a corrosion inspection at each PM |
| Z4 tools and changer | Disinfectant dwell, sap, spray | **SS316L** bodies; **CPVC/PVDF** for permanently disinfectant-wetted paths; FDA/EU-compliant polymer liners and bushings |
| Z5 sensor mounts | Condensation, wash | SS316L brackets; anodised + powder-coated aluminium hoods |

**Aluminium finish: duplex, and why.** Published salt-spray hour counts for anodising versus powder coating **conflict materially between sources** (one set gives anodised 500–1000 h against powder 1000–2000 h; another gives Type II anodise 250–500 h and hardcoat 500–1000+ h), and the independent commentary warns that the hour count is less informative than the resin type or the sealing method. We therefore do not specify a finish by salt-spray hours. The mechanism difference is the robust part of the evidence: anodising is an electrochemical conversion layer that becomes part of the substrate, while powder coat is a film on top that corrosion creeps under once chipped — and cocopeat grit, tool collisions and crate handling will chip it. The specification is the **peer-reviewed duplex system: pre-anodise, then powder coat** ([powder-coated 6060 with and without pre-anodising, *Metals* 15(10):1062](https://www.mdpi.com/2075-4701/15/10/1062), [finishing practice discussion](https://finishing.com/418/04.shtml)).

**One electrical consequence that is routinely missed: anodising is an insulator.** The chassis cannot serve as a ground plane or bonding path through anodised joints. Every protective-bonding and EMC-bonding point is a **designated, masked, bare-metal landing with a serrated-flange or star washer biting through the oxide**, documented on a bonding drawing, with continuity measured at build and at each annual service. This is a release deliverable, not a note.

**Galvanic control.** The rules, which are well supported:

- **Area ratio direction:** a small noble fastener into a large active member is acceptable; the reverse is not. **A4/316 bolts into aluminium structure is the correct direction**; aluminium or zinc-plated carbon-steel fasteners are banned outright.
- Every Al/SS interface gets an **insulation system**: a shoulder or sleeve washer (a plain washer still leaves the bolt shank touching the bore), plus a non-metallic pad or organic gasket between the faces. Offshore practice for dissimilar-metal joints specifies exactly this combination of 316 hardware plus an insulating barrier ([galvanic/dissimilar-metal corrosion](https://assda.asn.au/publications/technical-faqs/galvanicdissimilar-metal-corrosion), [compatibility of aluminium and steel](https://www.branz.co.nz/design-build/articles/compatibility-of-aluminium-and-steel), [building-materials compatibility](https://buildmagazine.org.nz/assets/PDF/Build-176-70-Feature-Building-Materials-Compatability-Of-Aluminium-And-Steel.pdf), [dissimilar-metal connection practice](https://www.sgh.com/wp-content/uploads/2021/08/july2019_msc_article.pdf)).
- **Paint is not an electrical isolator.** Polymeric coatings degrade under heat, light and chemicals, and painting the anodic member concentrates attack at coating defects. Isolation is a discrete part with a part number, not a brush-out.
- Electrolyte is present from roughly **30 % RH** upward and agricultural dust and gases are classed as a corrosive environment, so the 40–95 % RH plus fertigation-salt case is worse than the galvanic tables' baseline, not better.

**Corrosion validation — and an explicit refusal to lean on salt spray.** ASTM B117 is a *practice for operating a salt-fog apparatus*; it specifies no pass/fail criteria and correlates poorly with real outdoor exposure ([B117 overview](https://en.wikipedia.org/wiki/Salt_spray_test), [B117-16 scope](https://cdn.standards.iteh.ai/samples/94036/f59e561f8d5e418295c4585faccbaec3/ASTM-B117-16.pdf), [B117 correlation study](https://apps.dtic.mil/sti/pdfs/AD1053665.pdf)). The programme in §13 therefore uses B117 only as a comparative screen with *our own* acceptance criteria, **ASTM G85 Annex A2/A5 cyclic (wet/dry, dilute electrolyte) as the predictive test** — cyclic wet→dry is precisely the polyhouse diurnal condensation cycle, and corrosion-rate spikes occur in those transitions — and a **6-month coupon rack inside a client bay** carrying every alloy, coating, plating and galvanic couple used on the machine.

### 9.7 Produce-contact and food-contact compliance

The harvest grippers, peduncle cutters, suction cup, leaf-punch sampler and crate-contact surfaces touch an edible product. They are treated as **food-contact articles** even though the fruit is washed downstream, because the client's own buyers will ask.

| Jurisdiction | Requirement | Deliverable |
|---|---|---|
| **EU** | Framework Reg. (EC) 1935/2004 and **Commission Reg. (EU) 10/2011** for plastics: Annex I Union List substances only, Specific and Overall Migration Limits. Amended by **Reg. (EU) 2025/351, in force 16 March 2025** | A **Declaration of Compliance** per material, with supporting migration data ([EC food-contact legislation](https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en), [text of 10/2011](https://legislation.gov.uk/eur/2011/10/introduction/data.pdf), [2025 amendments](https://www.ul.com/news/european-commission-releases-amendments-food-contact-materials-regulations)) |
| **US** | FD&C Act and 21 CFR 170–199; polymers under Part 177 (e.g. 177.1500 polyamides, 177.1520 olefin polymers). Components used in accordance with a Part 174–179 regulation need no further review | A compliance statement per material ([food-contact materials overview](https://crs.ul.com/wp-content/uploads/sites/55/2020/10/EN_UL_FoodContactMaterials_Whitepaper.pdf), [legal framework summary](https://roechling.com/industrial/characteristics/food-contact/rechtliche-rahmenbedingungen)) |
| **India** | FSSAI packaging regulations and the relevant BIS standards | **Unverified.** The applicable regime for food-contact machinery parts is not yet established, so no claim is made. Closing this is OQ-9 and must happen before any client-facing compliance statement |

FDA compliance alone does **not** satisfy the EU route — the two systems differ in kind (indirect food additive versus positive list plus migration limits) — so export-destined produce requires the EU declaration, and this must be stated to the client rather than implied.

**Material consequences.** Produce-contact surfaces are **SS316L at 2B mill finish**, plus FDA/EU 10/2011-compliant polymer liners, bushings and printed fingers. All bearings and bushings in the produce-contact and wash zones are **lubrication-free polymer**, not greased metal, for two reasons: there is no grease path to the fruit or to the fertigation drain, and there is nothing for the wash to remove. Where high radial load and precision coincide — the mast guide carriage, the hub bearings — **sealed SS316 bearings with food-grade grease behind labyrinth seals** are used instead, because a polymer bearing is the wrong answer to a load case.

---

## 10 Materials master list

Finishes are as-specified-on-drawing. "Why" is the governing reason, not a list of advantages. Zone references are to §9.2.

### 10.1 Structure and chassis

| Part / category | Material | Finish | Why |
|---|---|---|---|
| Frame space-frame members | 6063-T6 (6082-T6 where bending governs), 40 × 40 mm and 40 × 80 mm sections | Pre-anodise (Type II, sealed) + polyester powder coat, duplex; **all unused slots plugged** | Mass is a stability and runtime variable on a wheeled base; duplex finish survives chip-then-creep; slot covers remove the dirt trap |
| Floor pan / drained tray | SS316L, 6 mm | 2B mill finish, continuous-welded and ground flush, 3° slope to two screened drains | Lowest, wettest, most abraded structural surface; carries the battery tray load and the recovery-eye loads; 2–3 % Mo gives the chloride pitting resistance 304 lacks |
| Battery tray and pack enclosure | SS316L 2 mm folded shell, 10 mm HDPE isolation pads | 2B; EPDM-gasketed lid | Lowest-mounted heavy mass; must be a sealed island inside a wet zone (IP66 plus an immersion rating, dual-marked, with the IP68 depth and duration stated on the marking), electrically isolated from the frame |
| Wheel arches and liners | Arch: SS316L 1.5 mm. Liner: HDPE 6 mm, replaceable | 2B / natural | Grit and stone-throw take the liner, which is a consumable; the arch is structure |
| Side guards, crop-facing panels | HDPE 8 mm, chamfered, convex | Natural, non-marking | Leaf brushing is accepted at narrow points; a smooth convex polymer face is the gentlest answer and the simplest to replace |
| Scuff strips at string/truss heights | UHMW-PE, 10 mm, bolted through to the frame | Natural | Highest abrasion resistance and lowest friction of the commodity thermoplastics; ~0.01 % water absorption so it is dimensionally stable wet; sacrificial and replaceable |
| Underbody pan and drive shrouds | SS316L 1.5 mm folded | 2B, 3° drained | Keeps cocopeat and sand off the hub seals and leg screws, which is where the drivetrain actually dies |
| Stabiliser-leg housings, screws, feet | Housing SS316L; screw hardened steel with bellows; pad SS316L with a 120 mm Ø bonded polyurethane face; sand bog pads 200 mm Ø HDPE | 2B / bellows-protected | 150 cycles/day in grit; the bellows is the serviceable item and the pad face must not mark concrete or cut film |
| Machined datum plate (mast base and sensor-mast interface) | 6082-T6, 20 mm, machined all over | Hard anodise, masked bonding landings | A kinematic datum must not live on a bent sheet part; the mast and sensor-mast relationship sets the localisation extrinsics |
| Lift points, tie-downs, recovery eyes | SS316L, welded to the floor pan | 2B, ground flush | A 370 kg machine will be lifted, trailered and winched out of soft ground; lift points are structure with a proof load, not an afterthought |

### 10.2 Enclosures, covers and sealing

| Part / category | Material | Finish | Why |
|---|---|---|---|
| Main dry-bay enclosure (Z2), arm-control bay | Folded SS316L 1.5 mm, or 5052-H32 aluminium 2 mm where mass governs | SS 2B; Al duplex anodise + powder; sloped roof ≥3° | Continuous skins give the IP and the cleanability; folded sheet is the only process that makes a crevice-free box at this quantity |
| Enclosure gaskets, lids, access panels | Food-grade peroxide-cured EPDM, 60–70 Shore A, in a machined/formed groove at 20–30 % compression, coloured | — | Oxidiser- and hot-water-capable, replaceable, visibly distinct so a missing seal is caught at the daily check |
| Spray-zone and fluid-path seals, changer face seal | FKM | — | Only family with the breadth to cover pesticide carriers plus oxidisers |
| Mast screw and rail protection | Multi-convolution EPDM/polyurethane bellows, plus polymer wipers at each carriage end | — | A vertical screw in a dusty, condensing house is a pump unless it is covered; wipers are the service item |
| Cable glands and entries | SS316 or hygienic-polymer glands, metric, single-compression, on **downward-facing** gland plates; blanking plugs of equal rating | — | Multi-cable glands are excluded from the spray zone; bottom entry plus a drip loop defeats the only ingress path that geometry can defeat for free |
| Pressure-equalising vents | ePTFE membrane vent, one per enclosure, downward or side face | — | Breaks the breathe-through-the-seal mechanism quantified in §9.3 |
| Anti-condensation heaters | 25 W PTC self-limiting, hygrostat-controlled, per enclosure | — | Dew-point margin ≥3 K is the control objective; see the §9.3 arithmetic |
| Optical windows | Borosilicate, or hard-coated PMMA where impact governs; hooded, tilted 10–15° | AR coat where optics require | Droplets must run off, not bead in the FOV; the window is a consumable |
| Tool-rack slot trays and return tank | HDPE, welded, bunded | Natural | Chemically indifferent, weldable into a fully sealed tray, and no coating to chip |
| Disinfectant lines, nozzles, dip-cup body | CPVC or PVDF; dip-cup body PVDF or titanium | — | The only honest answer for a permanently hypochlorite-wetted path — it removes chloride pitting from the problem instead of managing it |

### 10.3 Motion, bearings and wear

| Part / category | Material | Finish | Why |
|---|---|---|---|
| Mast ball screw (25 mm × 10 mm lead) and nut | Hardened alloy steel, ground C7, with safety nut | As supplied, bellows-protected, specified grease | Load and stiffness rule out a stainless screw at this size; protection and a defined re-lube interval are the mitigation |
| Mast linear guides and 4-roller carriage | Hardened steel guide rails, 25 mm, at 260 mm spacing | As supplied; wipers both ends | The carriage, not the screw, is the stiffness driver for the ≤8 mm deflection target |
| Hub-motor bearings and seal faces | Sealed SS316 bearings, food-grade grease, labyrinth/flinger ahead of an FKM lip | — | Load and precision case; a labyrinth takes the slurry so the lip seal is not a wear pump |
| Bushings, plain bearings, rod ends in wash and produce zones | Lubrication-free polymer, FDA and EU 10/2011 compliant, PTFE-free grades | — | No grease path to fruit or to the fertigation drain; nothing for the wash to remove |
| Tyres (drive) | Low-pressure pneumatic all-terrain, 13 × 5.00-6, **non-marking compound, rounded shoulder, no sharp lug edges**; foam-fill option; 15 × 6.00-6 sand option | — | The wear pair is deliberately tyre-against-floor: a softer, rounded tread wears faster but does not cut film, polish concrete or rut soil |
| Energy chain / cable carrier on the mast | **Closed energy tube**, not an open chain, steel-reinforced where the span requires | — | Open carriers give no ingress protection at all; cocopeat and condensate must not reach the cable bundle |
| Flexible cables on the mast and arms | Torsion- and flex-rated robot cable, UV-resistant, oil-resistance class 3, rated ≥2 million flex cycles and ≥3 million torsion cycles, with the **torsion** bend radius used for the check (it is larger than the flex radius) | — | ~1,500 mast strokes/day is ≈495,000 cycles/year, so a 2 M-cycle rating is ≈4 years; the arm's own factory umbilical is never spliced |
| Wheel and leg harnesses | Same cable class, routed **inside** frame tubes with vented, drained tube ends and a service loop at each wheel arch | — | A wheel harness on a vibrating, washed, dust-laden base is a known early failure; tube routing plus a service loop is the proven fix |

### 10.4 Printed and machined polymer parts

| Part / category | Material | Finish | Why |
|---|---|---|---|
| Functional printed parts: sensor housings, tool shrouds, cable clips, gripper finger bodies, leaf-clip bodies | **Black-dyed MJF/SLS PA12** | As-printed, sealed; conformal-coated or vapour-sealed if in the wash zone | Accelerated weathering to ASTM D4329-21 Cycle A xenon arc, 1000 h (8 h UV at 60 °C black panel / 4 h condensation at 50 °C) gives UTS −3.7 % (50.8 → 48.9 MPa), modulus −3.7 % (1832 → 1764 MPa), elongation −16.9 %, ΔE 0.60 — inside the <10 % strength/modulus and <20 % elongation stability window ([SLS powder UV ageing study](https://formlabs.com/white-papers/fuse-sls-powders-uv-resistance-aging-study/)). Black dyeing materially improves UV stability ([powder-bed UV and weathering](https://www.stratasys.com/en/resources/whitepapers/uv-and-weathering-resistance-of-saf-materials/)); third-party cross-check available ([SLS vs MJF tensile data to 1500 h](https://zenodo.org/record/7039989/files/Tensile_test_results.pdf)) |
| Farm-printed spares and field fixtures | **FDM ASA, acetone vapour-smoothed** | Vapour-smoothed to a monolithic non-porous skin | High UV and chemical resistance from the acrylic-ester component, better creep resistance than PETG above ~30 °C; vapour smoothing is the simplest route to a cleanable printed surface ([outdoor print materials](https://all3dp.com/1/best-3d-printing-materials-for-outdoor-use/), [ASA vs PETG in direct sun](https://ca.qidi3d.com/blogs/print-lab/asa-vs-petg-filament-direct-sunlight)) |
| Impact-exposed guards | FDM PC | — | Toughest of the FDM options, UV resistance between PETG and ASA |
| **Banned** | **PETG on any exterior or sun-exposed part**; any uncoated, unsmoothed printed part in the spray/wash zone unless declared a consumable with a replacement interval | — | PETG yellows, embrittles and softens in dark colours in full sun, and its heat-deflection temperature is too low for a 45 °C house ([outdoor-ready filament guidance](https://www.3djake.com/info/guide/outdoor-ready-filaments-for-weather-resistant-3d-prints)) |
| Produce-contact printed fingers and punch guides | FDA/EU 10/2011-compliant printed polymer or resin, declared per §9.7 | Smooth, non-porous | Food-contact article; porous surfaces are not acceptable under hygienic-design practice |

### 10.5 Fasteners, bonding and consumables

| Part / category | Material | Finish | Why |
|---|---|---|---|
| All structural fasteners | **A4/316 stainless**, domed or button heads externally, captive where a lid is opened in the field | Passivated | Correct galvanic direction (small noble into large active); no zinc-plated or carbon-steel hardware anywhere on the machine |
| Isolation hardware at every Al/SS joint | Shoulder/sleeve washers plus a non-metallic pad or organic gasket | — | A plain washer still leaves the bolt shank against the bore; the oxide cracks under clamping and exposes bare substrate |
| Thread locking | Medium-strength anaerobic adhesive on all T-slot and vibration-exposed joints; prevailing-torque nuts on the drivetrain | — | T-nut joints loosen under vibration; the frame sees a wheeled-vehicle spectrum, not a factory floor |
| Protective and EMC bonding | Masked bare-metal landings, serrated-flange or star washers, documented bonding drawing | — | **Anodising is an insulator**; the chassis is not a ground plane unless the oxide is deliberately pierced at defined points |
| Consumables | Tyres; wheel-arch liners; UHMW scuff strips; mast wipers and bellows; enclosure gaskets; glands and blanking plugs; optical windows; leg pads and bellows; marker and tag plates; printed tool shrouds | — | Each has a stated replacement interval; the design intent is that wear lands on simple, tool-free, Level-1-replaceable parts |

---

## 11 Manufacturing approach

### 11.1 Principles

Four rules govern every make-or-buy and process decision in this section, and they are stated first because each of them later overrides a locally easier choice.

1. **Buy the certified and the qualified; make the geometry.** Anything whose value is a third-party certificate (arms, battery pack, safety scanners, hub motors, FOC drives, compute, ball screw, bearings, cable) is bought. Anything whose value is *our* geometry — the chassis, the zoning, the drained pan, the enclosures, the datum plate, the tool bodies and the rack — is made, because that geometry is the engineering content of this subsystem.
2. **Freeze late, but freeze.** T-slot extrusion and bolted joints carry Phase 1 and Phase 2 because the tool set, the arm count and the mast stroke are all still moving. Welded and sheet-metal designs are released only after the Phase 2 field data, and the release is a gate, not a drift.
3. **Put the drives inside the robot.** The validated electrical-DFM lesson from a comparable commercial greenhouse harvester is that compact in-machine drive terminals with single-cable motor connections eliminated the external cabinet, fitted inside the machine and improved serviceability, with six axes driven from one controller replacing a multi-controller setup ([greenhouse harvesting robot case study](https://www.beckhoff.com/en-au/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)). Every connector deleted is a 95 % RH failure site deleted. We adopt it.
4. **Make the wear replaceable by a Level-1 technician with hand tools.** The maintenance model in the main proposal (2 h MTTR on a field-replaceable module, a wheel module as four bolts and one connector) is a manufacturing requirement, not a service aspiration, and it constrains the fastener pattern and the harness break points.

### 11.2 Make versus buy, by subassembly

| Subassembly | Make / buy | Process or basis | Reason |
|---|---|---|---|
| Frame space-frame | **Make** (machined + bolted extrusion, P1–P2); **make** (welded, P3 option) | CNC-cut and end-machined extrusion, gusseted and bolted joints, slot covers | Reconfigurability is worth more than mass through P1–P2; gussets recover most of the joint stiffness that blind T-nut joints lose, and vibration-resistant extrusion jointing is documented practice ([vibration-safe extrusion jointing](https://robotunits.com/en-us/how-you-can-create-durable-robotic-frameswith-our-vibration-safe-extrusion-technology/), [extrusion vs welded frames](https://vention.io/blogs/industrial-automation-design/aluminum-extrusions-947)) |
| Floor pan, battery tray, underbody pan, wheel arches | **Make** | Laser cut, press brake, TIG continuous weld, weld dressing, pickling and passivation | Crevice-free drained geometry is the whole point; it cannot be bought as a catalogue part |
| Enclosures (Z2 main, arm-control bay, sensor hoods) | **Make** | Laser cut, press brake, welded corners dressed flush, formed gasket grooves, powder coat or 2B finish | Continuous skins, sloped roofs and downward gland plates are our geometry |
| Machined datum plate | **Make** | 3-axis milling, machined all over, hard anodise with masked bonding landings | Kinematic datum; its tolerance class is tighter than any other part on the machine (§11.4) |
| Mast column, carriage, arm mount plate | **Make** (structure) + **buy** (screw, nut, linear guides, carriage blocks, brake, motor) | Welded/bolted column, machined interfaces | The load path is ours; the rolling elements and the brake are certified bought items |
| Hub-motor wheel modules, FOC drives | **Buy** | Industrial outer-rotor in-wheel BLDC, 48 V, 500–750 W, IP65+, hall + encoder, integrated spring-applied brake; CAN torque-mode drives | Nothing is gained by making a motor; everything is gained by a four-bolt, one-connector module |
| Stabiliser legs | **Buy** jack and load cell; **make** housing, pad, bellows interface and proof-switch bracket | Electric screw jack, 15 mm/s | The jack is a commodity; the sealing and the soft-ground pad are not |
| Tyres and rims | **Buy** | Non-marking low-pressure all-terrain, rounded shoulder | Compound and tread geometry are specified by us; manufacture is not ours |
| Battery pack | **Buy**, to our envelope | 48 V LFP with industrial BMS, contactor and fuse, to IEC 62619 and UN 38.3 | Certification and transport approval dominate: we buy the certificate, not the cells |
| Enclosure gaskets, glands, vents, bellows | **Buy** to specification | Food-grade EPDM / FKM profiles; ePTFE vents; metric hygienic glands | Compound certification is the value |
| Tool bodies, tool rack, bunded trays | **Make** | SS316L folded and welded, HDPE welded trays, MJF PA12 shrouds | Tool geometry is the differentiating content of the manipulation subsystem |
| Tool-changer master and tool plates | **Buy** | Pneumatic quick-change, with a stated minimum supply pressure **at the changer** and a pressure-present interlock on every coupling | Capture window and lock force are pressure-dependent; the air system is sized to the changer's rated pressure, not the other way round (R-6) |
| Printed functional parts | **Buy** service (MJF/SLS production); **make** on farm (FDM ASA spares) | Black-dyed PA12; vapour-smoothed ASA | Powder-bed capacity is not worth owning at pilot volumes; a farm FDM printer for spares is |
| Harnesses | **Make** to a documented harness drawing, from bought cable and connectors | In-tube routing, service loops, sealed M12/Deutsch, drip loops | The failure mode is routing and strain relief, which is drawing content |
| Safety scanners, radar, LiDAR, cameras, IMU, safety controller | **Buy** | Rated devices only | A safety performance level is a certificate, not a design choice we can make ourselves |
| Assembly, wiring, integration, calibration | **Make** | ≈240 h at P2, documented work instructions, torque record, continuity and IP check sheets | Build records are the only mechanism by which a field failure becomes a design input |

### 11.3 Fabrication processes and their control

| Process | Where used | Control |
|---|---|---|
| Laser cutting | All sheet parts | Nested drawings; edge condition specified (no dross on cleanable faces) |
| Press-brake forming | Enclosures, pans, arches, brackets | **K-factor validated against the actual material certificate, not the CAD default.** First-article inspection on every new part and every material-lot change; bend angles tolerance-controlled, because hole position alone does not control an assembled interface ([sheet-metal accuracy standards](https://uk.misumi-ec.com/en/techblog/technical-guide/processing-limits-and-accuracy-standards-for-sheet-metal-parts)) |
| TIG welding, stainless | Floor pan, trays, tool bodies, lift points | Full penetration in wetted and produce-contact zones; welds on flat faces, never in internal corners; dressed at least as smooth as the parent surface; dye-penetrant records per the EHEDG Doc 2 procedure; distortion controlled by fixtures with flatness verified after dressing |
| Pickling and passivation | All welded stainless | Mandatory — the weld and heat-affected zone are the first pitting sites, which is a main reason the chassis is not all-stainless |
| CNC milling | Datum plate, mast interfaces, changer interfaces, carriage adapters, hub mounting faces | Explicit GD&T (ASME Y14.5 / ISO 1101) on every functional interface |
| Duplex finishing | Exterior aluminium | Pre-anodise then powder coat; masked bonding landings; adhesion and chip tests per batch |
| Powder-bed printing (MJF/SLS) | Functional polymer parts | Black-dyed PA12; parts in the wash zone sealed, coated, or declared consumable |
| FDM printing | Farm spares, fixtures | ASA, enclosed printer, acetone vapour-smoothed; PETG excluded from exterior use |
| Harness build | All looms | Harness drawing with break points, service-loop lengths and gland positions; continuity and insulation-resistance record per loom |

### 11.4 Tolerance and drawing policy

This is a release standard, written out here because the most commonly copied general-tolerance callout in mechanical drawing offices has been withdrawn.

- **Linear and angular default: ISO 2768-1, class m** (fine ±0.05–0.5 mm through coarse ±0.2–4 mm by size band) ([ISO 2768 general tolerances](https://www.xometry.com/resources/machining/iso-2768/), [ISO 2768-1 and -2 tolerance tables](https://www.modulusmetal.com/iso-2768-1-and-iso-2768-2-tolerances)).
- **Do not write "ISO 2768-mK" on any new drawing.** ISO 2768-2:1989 (geometrical classes H/K/L) is **withdrawn and replaced by ISO 22081:2021**. Use ISO 2768-1 for size plus **ISO 22081** for general geometrical tolerances ([current status of ISO 2768](https://www.wevolver.com/article/iso-2768-general-tolerances-tables-classes-current-status), [general-tolerance callout practice](https://fabcon.com/articles/?p=1449)). Any legacy drawing carrying "-mK" is re-issued, not annotated.
- **Explicit GD&T** on the five interfaces that carry function: the arm mounting plate, the mast-to-datum-plate interface, the tool-changer face, the LiDAR and camera mounts, and the **hub-motor mounting faces** — those set wheel alignment, and therefore the odometry scale factor and the straight-line tracking that row-following depends on.
- **One datum strategy, stated correctly.** A single machined datum plate carries the mast and the sensor mast; the **arm bases sit on the mast carriage / arm deck**. The camera-to-arm extrinsics therefore cross the mast, so mast compliance is **inside** the calibration and docking loops — it is not cancelled by the datum plate and must not be claimed to be. Two consequences follow: extrinsics are calibrated at the working mast height rather than once at the bottom of the stroke; and any operation needing a tight mechanical loop (tool change) is performed **with the mast fully retracted and mechanically seated on a hard stop**, removing mast compliance from the loop instead of budgeting for it.
- Every drawing carries its zone (§9.2), its finish, its cleanability requirement where applicable, and its bonding requirement where applicable.

### 11.5 Prototyping path: EVT, DVT, PVT mapped onto the project phases

```mermaid
graph LR
  R0[Rig 0: bench rigs] --> EVT[EVT: P1 Scout+, 1 unit, 230 kg]
  EVT --> DVT[DVT: P2 Work, 2 units, 370 kg]
  DVT --> PVT[PVT: pilot build, 2-3 units]
```

| Stage | Build | Purpose | Build process | Exit gate (all must pass) |
|---|---|---|---|---|
| **Rig 0** — bench rigs, before any vehicle | Four rigs: (a) mast load, stiffness and endurance; (b) ballasted wheeled traction sled; (c) enclosure and sealing mock-up; (d) arm environmental-hardening rig | Close the items that would otherwise be discovered on a vehicle: mast load and stiffness, traction and film damage, condensation, and whether a bought arm survives this house at all | Fabricated and bolted, no finish control | Mast meets ≤8 mm deflection and ≥9 Hz on legs; the half-day ballasted traction and film trial on the worst surface in the client's pilot block is passed; the sealing mock-up passes T-9; **the arm hardening approach is proven before the arm is selected** |
| **EVT** — P1 "Scout+", 1 unit, 230 kg | Engineering validation | Does the architecture work on this farm's floors, at the achievable localisation accuracy, with one arm? | T-slot frame, bolted joints, hand-formed sheet, printed covers; finishes representative but not final | T-1 to T-7 passed; localisation accuracy demonstrated on the client's own crop; no film damage under the specified turning policy; condensation and corrosion coupons installed in a client bay |
| **DVT** — P2 "Work", 2 units, 370 kg | Design validation | Does the full two-arm, mast and tool-rack machine meet specification in the environment, for a season? | Released sheet-metal drawings with validated K-factors, final finishes, production harness drawings and enclosures | The full §13 matrix including IP, vibration, chemical immersion and the endurance counts; mass, ground pressure and tip-over margins **measured, not calculated**; the 6-month coupon-rack result in hand; cleanability swab test passed against the client's own SOP |
| **PVT** — pilot build, 2–3 units | Production validation | Can this be built repeatably, with work instructions, by people who did not design it? | Production processes, fixtures, full inspection and build records | First-article inspection on every made part; build time within 20 % of the 240 h target; zero first-article rejections traced to an unvalidated K-factor or a missing GD&T callout; service tasks demonstrated by a trained Level-1 technician inside the MTTR targets |

**Two gates are deliberately pulled earlier than is comfortable**, because both are historically discovered late on machines of this type: **arm environmental hardening** (Rig 0d, before arm selection, not as a Phase 2 surprise), and the **traction and film-damage trial** (Rig 0b, before design freeze — half a day with a ballasted rig on the client's worst surface closes more open estimates than any further analysis).

---

## 12 Mechanical bill of materials (structure only)

Scope: mechanical structure, enclosures, sealing, motion hardware and wear parts for the **P2 "Work" configuration**. **Excludes** electronics, compute, sensors, safety devices, battery cells and the arms themselves, which belong to the electronics and manipulation subsystems. Quantities are per robot unless stated. No costs and no sources appear anywhere in this list.

### 12.1 Chassis and structure

| # | Item | Qty | Material / specification |
|---|---|---|---|
| 1 | Frame extrusion, 40 × 40 mm, cut and end-machined | ≈14 m | 6063-T6, duplex pre-anodise + powder coat |
| 2 | Frame extrusion, 40 × 80 mm (mast base, wheel-module mounting beams) | ≈3.5 m | 6082-T6, duplex finish |
| 3 | Gusset and joint-plate set, bolted | 1 set (≈44 joints) | 6082-T6, 6 mm, hard anodise, masked bonding landings |
| 4 | Slot cover strip, all unused slots | ≈18 m | Food-grade TPE or EPDM slot cover |
| 5 | Floor pan / drained tray, 3° slope, two screened drains | 1 | SS316L, 6 mm, 2B, continuous-welded, dressed, passivated |
| 6 | Machined datum plate (mast and sensor-mast interface) | 1 | 6082-T6, 20 mm, machined all over, hard anodise |
| 7 | Underbody pan and drive shrouds | 1 set | SS316L, 1.5 mm, folded, 3° drained |
| 8 | Wheel arch, welded | 4 | SS316L, 1.5 mm, 2B |
| 9 | Wheel-arch liner, replaceable | 4 | HDPE, 6 mm |
| 10 | Crop-facing side guard, chamfered convex | 2 | HDPE, 8 mm, non-marking |
| 11 | Scuff strip, two heights per side | 4 | UHMW-PE, 10 mm |
| 12 | Lift points / tie-downs / recovery eyes, welded to the pan | 4 + 2 | SS316L, proof-load tested per T-15 |
| 13 | Crate-bay frame, load-cell mounts, eject mechanism | 1 | SS316L 2 mm folded + 6063-T6; 600 × 400 mm Euro-crate interface |

### 12.2 Drive, suspension and stabilisers (mechanical content only)

| # | Item | Qty | Material / specification |
|---|---|---|---|
| 14 | Hub-motor mounting bracket and stub interface | 4 | SS316L, machined, GD&T-controlled mounting face |
| 15 | Trailing-arm suspension arm, bush and pivot set | 4 | SS316L arm; lubrication-free polymer bush; A4/316 pivot hardware |
| 16 | Suspension lock-out actuator bracket and proof-switch mount | 4 | SS316L |
| 17 | Tyre, 13 × 5.00-6 low-pressure all-terrain | 4 + 1 spare | Non-marking compound, rounded shoulder, no sharp lug edges; foam-fill option |
| 18 | Rim, 6 in | 4 + 1 | Powder-coated steel or aluminium, per hub interface |
| 19 | Sand-option tyre and rim set | 1 set | 15 × 6.00-6, non-marking |
| 20 | Stabiliser-leg housing, guide and mounting bracket | 4 | SS316L |
| 21 | Stabiliser-leg bellows | 4 | EPDM or polyurethane, multi-convolution |
| 22 | Stabiliser foot pad, 120 mm Ø swivel | 4 | SS316L with a bonded polyurethane face |
| 23 | Sand bog pad, 200 mm Ø, stowable | 4 | HDPE |
| 24 | Hub seal kit (labyrinth/flinger + FKM lip) | 4 | Per hub interface |

### 12.3 Mast and carriage (mechanical content only)

| # | Item | Qty | Material / specification |
|---|---|---|---|
| 25 | Mast column, two-stage, 1.75 m stroke, 400 mm stage overlap | 1 | Welded/bolted SS316L and 6082-T6 hybrid; 1,150 mm stowed contribution |
| 26 | Ball screw and nut, 25 mm Ø, 10 mm lead, ground C7, with safety nut | 1 set | Hardened alloy steel, specified grease, bellows-protected |
| 27 | Linear guide rail, 25 mm, at 260 mm spacing | 2 | Hardened steel, wipers both ends |
| 28 | Four-roller carriage and arm mount plate | 1 | Machined 6082-T6 plate on bought carriage blocks; GD&T-controlled arm interface |
| 29 | Mast screw and rail bellows plus wiper set | 1 set | EPDM/polyurethane bellows; polymer wipers |
| 30 | Mast cap, upper cable-loop guide, beacon mount, tear-away mast-head guard | 1 | SS316L, downward-draining |
| 31 | Closed energy tube, vertical rolling loop, 2:1 pulley (≈0.9 m carrier travel for the 1.75 m mast stroke) | 1 set | Steel-reinforced **closed tube**, bend radius ≥10 × cable OD |
| 32 | Mast flex-cable set — power, arm umbilical (never spliced), Cat6A, pneumatic, disinfectant line — in separate channels | 1 set | Torsion- and flex-rated, UV-resistant, oil class 3, ≥2 M flex cycles |
| 33 | Mast brake mounting and safety-nut sensing bracket | 1 | SS316L |

### 12.4 Enclosures, sealing and fluid containment

| # | Item | Qty | Material / specification |
|---|---|---|---|
| 34 | Main dry-bay enclosure (Z2), sloped roof ≥3°, downward gland plate | 1 | SS316L 1.5 mm folded, 2B, formed gasket groove, IP66 |
| 35 | Arm-control bay enclosure | 1 | SS316L 1.5 mm or 5052-H32 2 mm, duplex finish, IP66 |
| 36 | Battery pack enclosure with HDPE isolation pads | 1 | SS316L 2 mm shell, dual-marked IP66 plus IP68 at a stated depth and duration, EPDM lid gasket |
| 37 | Enclosure gasket set, coloured, replaceable | 1 set | Food-grade peroxide-cured EPDM, 60–70 Shore A, 20–30 % compression |
| 38 | Spray-zone and fluid-path seal set | 1 set | FKM |
| 39 | Cable glands, metric, single-compression, plus matched blanking plugs | ≈34 | SS316 or hygienic polymer, on downward-facing plates |
| 40 | Pressure-equalising membrane vent | 4 | ePTFE, downward or side face |
| 41 | Anti-condensation heater, hygrostat-controlled | 2 | 25 W PTC self-limiting |
| 42 | Optical window set, hooded, tilted 10–15°, heated where specified | 1 set | Borosilicate or hard-coated PMMA; 2–5 W heaters on LiDAR and forward stereo windows |
| 43 | Tool rack, 8 bunded slots, 0.34 × 0.62 × 0.70 m, inside the chassis envelope | 1 | SS316L frame and V-cradles, UHMW liners, EPDM-gasketed folded lids, HDPE drip trays |
| 44 | Tool-rack return tank, 3 L | 1 | HDPE, welded, bunded |
| 45 | Disinfection tank, 8 L, with bund | 1 | HDPE |
| 46 | Disinfectant lines, nozzles and dip cup (hypochlorite-tolerant path) | 1 set | CPVC/PVDF lines and nozzles; PVDF or titanium dip-cup body; FKM dynamic seals |
| 47 | Tool bodies and shrouds (structure only; mechanisms belong to the manipulation subsystem) | 10 | SS316L bodies, black-dyed MJF PA12 shrouds, IP66/IP67 dual-marked |

### 12.5 Fasteners, harness mechanics and consumable spares

| # | Item | Qty | Material / specification |
|---|---|---|---|
| 48 | Structural fastener set, domed or button head, captive on field-opened lids | 1 set | A4/316, passivated |
| 49 | Galvanic isolation set (shoulder/sleeve washers, non-metallic pads) | 1 set | One per Al/SS joint; plain washers are not an acceptable substitute |
| 50 | Bonding hardware (serrated-flange or star washers, bonding straps) | 1 set | Per the bonding drawing, onto masked bare-metal landings |
| 51 | In-frame wheel and leg harness set, tube-routed, vented and drained tube ends, service loop per wheel arch | 1 set | Cable class as item 32; sealed M12 / Deutsch connectors |
| 52 | Hose-crossing protector, ramped (site item) | 2–6 per block | HDPE or EPDM ramp, non-marking |
| 53 | Threshold or channel cover plate (site item) | per survey | SS316L or HDPE, bolt-down |
| 54 | Commissioning spares kit, mechanical content | 1 | One wheel module, one leg jack, a tyre set, gasket and gland set, mast wiper and bellows set, window set, liner and scuff-strip set |

---

## 13 Test and validation plan

### 13.1 Standards basis

| Standard | Role here | Note |
|---|---|---|
| **ISO 12100** | Master risk-assessment file; every guard, pinch point and trap point traces to it | Type-A parent document for the whole safety file |
| **ISO 3691-4:2023** | The wheeled platform: speed and stopping, protective fields, **stability (§4.7.3)**, manual control, warning devices | Scope explicitly covers AGVs and autonomous mobile robots ([ISO 3691-4:2023](https://www.iso.org/standard/83545.html), [contents preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO+3691-4-2023.pdf)). **Edition 3 is in DIS enquiry** and is watched, not designed to ([ISO/DIS 3691-4](https://www.iso.org/standard/88615.html)) |
| **ISO 18497-1/-2/-4:2024** | Agricultural-autonomy counterpart: machine design principles (-1), obstacle-protection system design (-2), verification and validation (-4) | Published 2024-07; **replaces ISO 18497:2018**, which must not be cited as current. Part 3 is not confirmed as published and is treated as unverified ([ISO 18497-1:2024](https://www.iso.org/standard/82684.html), [preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO+18497-1-2024.pdf), [ISO 18497-4:2024](https://www.iso.org/standard/82688.html)) |
| **ISO 10218-1/-2:2025** | The arms, the changer and the hazardous end-effectors | First major revision since 2011; **ISO/TS 15066 is fully incorporated**, so biomechanical limit values *and their measurement procedures* are normative; Part 1 adds robot Class I/II and a maximum-force test methodology, Part 2 adds end-effector guidance. **ISO/TS 15066 must not be cited as a standalone basis** ([ISO 10218-1:2025 overview](https://blog.ansi.org/ansi/iso-10218-1-2025-robots-and-robotic-devices-safety/), [ISO 10218-2:2025](https://www.iso.org/standard/73934.html), [revision commentary](https://www.sick.com/kr/ko/w/blog-robotic-norm-iso10218), [2011 vs 2025 comparative analysis](https://www.arxiv.org/pdf/2602.17822), [standards-update summary](https://www.mmh.com/article/iso-updates-industrial-robot-safety-standards-2025/)) |
| **IEC 60529** | Enclosure ingress, per family, third-party tested | [Full text](https://law.resource.org/pub/us/cfr/ibr/inc/iec/iec.60529.2013.pdf) |
| **ISO 20653** | Where IP69K would be claimed | **Not commissioned; no IP69K claim is made** (§9.1) |
| **IEC 60068-2-64** Test Fh, broadband random | Core vibration test for electronics, camera and LiDAR mounts | **Ed. 3.0 (2026-10) adds informative Annex A.4 for equipment installed in wheeled vehicles**, with spectra categories and break points — directly applicable here ([Ed. 3.0 preview](https://webstore.ansi.org/preview-pages/IEC/preview_iec60068-2-64%7Bed3.0%7Den.pdf), [consolidated edition](https://webstore.iec.ch/en/publication/65892), [IEC 60068 overview](https://en.wikipedia.org/wiki/IEC_60068)) |
| **IEC 60068-2-27** (shock), **-2-47** (specimen mounting), **-3-8** (test-method selection) | Sill and threshold impacts, transport; how the specimen is mounted; choosing between random, sine and mixed-mode | Pure random can be insufficient where real life mixes random with deterministic content, which is why -3-8 governs the choice rather than habit |
| **ISO 16750-3** | Source of mechanical-load severities, since the platform is wheeled | Built on IEC 60068-2-27 / -2-64 / -2-80 |
| **ASTM B117**, **ASTM G85 Annex A2/A5** | Comparative coating screen; predictive cyclic corrosion test | B117 defines no pass/fail — ours are defined in T-12 |
| **ISO 13849-1 / IEC 62061** | PL/SIL for the e-stop, safety scanners, mast brake and overspeed, arm speed and force limiting, stabiliser-leg permissives | **Editions to be confirmed at the safety-concept stage**; the PL targets live in the platform safety table of the main proposal and the assignment evidence is OQ-10 |
| **EHEDG Doc 8 (3rd ed., 2018) and Doc 2; EN 1672-2; EN ISO 14159** | Hygienic-design review and weld dye-penetrant records | Design-review basis only; **no EHEDG certification is claimed** |

### 13.2 Test matrix

Acceptance criteria are numeric wherever a number exists. Duty-derived counts are computed in §13.3.

| ID | Test | Method and conditions | Acceptance |
|---|---|---|---|
| **T-1** | **Surface trafficability**, every surface | Sand (0.35 bar), graded soil (0.45), gravel/murram (0.50), tarpaulin / mulch film / woven cover (0.45), concrete (0.55), cocopeat spill, wet patch. Ballasted to 230 kg and 370 kg. 20 passes per surface at the specified speed cap | Every pass completed without bogging; measured rolling resistance within ±30 % of the design estimate for that surface; no `TRACTION_LOSS` event on a surface tagged firm |
| **T-2** | **Ground pressure and floor damage** | Contact patch measured with pressure-indicating film and inked patch tracing at each configuration and inflation pressure; rut depth by straight-edge and depth gauge on sand and soil after 20, 100 and 500 passes in the same track | ≤50 kPa in the scouting configuration; ≤58 kPa in the two-arm configuration, reaching ≤50 kPa only on the wider sand tyre — the declared deviation from the ≲50 kPa target, carried openly from the platform section rather than averaged away. **Rut depth ≤10 mm after 500 passes** on graded soil at design pressure |
| **T-3** | **Film and tarpaulin damage** | 500 straight passes, 200 large-radius arcs (≥1.5 m) and 100 multi-point manoeuvres on the client's own film type and thickness, wet and dry, including folds up to 60 mm. **Pivot turns performed deliberately on a sacrificial film panel** to characterise what the interlock prevents | **Zero tears, zero punctures and zero permanent bunching on the permitted manoeuvres** — damage on a permitted manoeuvre is a design failure, not a procedure note. Pivot-on-film damage characterised and photographed, and that result given to the client as the justification for the interlock |
| **T-4** | **Gradeability and slope** | Laden 370 kg: start, stop and hold on 8 %, 10 % and 12 % on concrete, soil and sand; cross-slope operation at 2°, 4° and 6°; brake hold with power removed | Climbs and holds ≥10 % on concrete and ≥8 % laden on soil; holds on the parking brake alone at 12 % with power removed; no slip event on cross-slope inside the mapped limits |
| **T-5** | **Static and dynamic tip-over**, per **ISO 3691-4 §4.7.3** | Tilt-table plus instrumented field tests of three cases: (a) mast stowed, driving, worst arm pose, at the speed and deceleration limits; (b) mast above 1.5 m **with the stabiliser legs deployed**, worst arm extension plus a 150 N side push at the mast head; (c) the prohibited case — mast above 1.5 m on tyres — taken to the onset of lift-off with the machine restrained, to show the margin the interlock protects. Each case on firm ground, on sand, and at the surveyed cross-slope, instrumented with per-leg load cells, IMU and wheel-load measurement, with the **Force-Angle stability margin logged throughout** and compared against prediction ([force-angle computation for wheeled mobile robots](https://mecheng.iisc.ac.in/~asitava/mimt2011_tharak.pdf), [support forces and FA/ZMP/MHS comparison](https://arxiv.org/pdf/2202.10186), [stability-constrained mobile manipulation on rough terrain](https://arxiv.org/pdf/2105.04396), [zero-moment-point background](https://en.wikipedia.org/wiki/Zero_moment_point)) | Case (a) measured margin ≥2.0× **including tyre lateral compliance and one-sided sinkage**, against the 2.6× predicted on rigid-contact assumptions; case (b) ≥2.5× with every near-side leg in compression throughout, against 3.3× predicted; case (c) demonstrates that the **interlock, not the geometry, is what prevents tip-over**, and the interlock inhibits drive and mast motion in 200 of 200 attempts |
| **T-6** | **Stabiliser legs on soft ground** | 200 deployment cycles on sand, wet soil and film-over-soil, including a deliberate single-corner soft spot and a deliberate obstruction under one foot | Levelling to ≤0.5° pitch and roll achieved, or the station correctly abandoned; tyres unloaded to ≤15 % of gross mass; the soft-ground abort (per-leg load below 400 N) fires every time it should; pad sinkage ≤25 mm with bog pads fitted |
| **T-7** | **Ground clearance and obstacle crossing** | Drip laterals (16–20 mm), lay-flat hose (25–40 mm) at 60° and 90°, film folds to 60 mm, sills to 40 mm, ramped protectors, drain-grating lead-ins; 100 crossings of each at the specified speed | No contact on the underbody pan or a stowed foot; no hose damage; no loss of localisation lock through the crossing; standing water deeper than 40 mm correctly refused |
| **T-8** | **IP, per enclosure family** | Third-party **IEC 60529**: IP66 on the Z2 enclosures; **IP66 and IP67 both, dual-marked**, on tool bodies, the changer, wrist clusters and carriage electricals; IP66 plus IP68 at the marked depth and duration on the battery enclosure | Passes the standard's criteria, **plus** a full function and insulation-resistance check after each test, **plus** a repeat jet test after 100 lid open/close cycles on the service gasket rather than a fresh one |
| **T-9** | **Damp heat and condensation cycling** | Sealing mock-up, then the real build: 30 cycles of 15 °C/60 % RH → 40 °C/95 % RH → 15 °C, condensing, powered and unpowered, with the vents and heaters fitted and again with them defeated; interior dew-point margin and collected condensate logged | **No liquid water on any PCB or connector**; interior surfaces held ≥3 K above ambient dew point with the heater enabled; measured condensate reaches the designed drain path; the defeated-control case characterised so the failure mode is known rather than assumed |
| **T-10** | **Dust-and-rinse cycling of mast and drivetrain** | 1,000 cycles of cocopeat-dust exposure, low-pressure rinse and forced dry, with the mast stroking and the legs cycling throughout | Screw drive-torque rise ≤15 %; carriage preload within specification; no measurable ingress past the hub labyrinth; wipers and bellows still serviceable, with their replacement interval set from the result |
| **T-11** | **Sensor availability through contamination** | LiDAR, forward stereo, surface camera and marker optics characterised for read rate, range noise and false-positive rate when clean, after dust, after rinse, under fog, and with a deliberately smeared window | Marker read rate ≥99 % at the specified standoff in every state except deliberate smear; localisation degradation bounded and declared; window heaters hold above dew point |
| **T-12** | **Corrosion** | (a) **ASTM B117, 500 h**, as a *comparative* screen of coatings and fastener platings with **our own** pass/fail: no blistering, no creep beyond 2 mm from a scribe, no red rust; (b) **ASTM G85 Annex A2/A5 cyclic** as the predictive test; (c) a **6-month coupon rack inside a client bay** carrying every alloy, coating, plating and galvanic couple used, including an SS fastener into anodised aluminium **with and without** the isolation set | (a) and (b) pass the stated criteria; (c) no pitting on any wetted-zone part, no filiform corrosion at a coating defect, and a **measurable benefit from the isolation set** — if there is no measurable benefit the galvanic policy is re-opened rather than retained on principle |
| **T-13** | **Chemical immersion matrix** | Every elastomer, printed polymer, coating and plastic × (hypochlorite, peroxygen, quaternary ammonium, 70 % alcohol, the client's own pesticide carriers) at working concentration, 45 °C, **30 / 90 / 180 days**; measure hardness shift, volume swell, mass change and compression set | Hardness shift ≤10 Shore A; volume swell ≤10 %; compression set ≤25 %; no cracking, chalking or coating lift. **Mandatory, because the published gasket charts contradict each other on hypochlorite** — a chart is not evidence |
| **T-14** | **Crop-snag swept envelope** | A full swept-envelope study of mast, arms, tool rack, energy tube and mast-head guard against a mature plant wall (CAD plus a physical mock-up row with real twine, clips, trusses and gutter wires), then 200 in-row passes in mature crop at the specified speeds | Zero string breakages, zero truss damage, zero entanglement events across 200 passes; every contact point found in CAD is removed, radiused, guarded, or declared and interlocked. **A precondition of design freeze** |
| **T-15** | **Structural proof** | Lift points and recovery eyes at 2× rated load; floor pan and battery-tray mounts at 3 g vertical and 2 g lateral; mast at 1,500 N peak thrust with the ≤8 mm deflection measurement and the ≥9 Hz (legs deployed) / ≥12 Hz (retracted) first-mode measurements; settling to ±2 mm within 0.8 s after a 1.5 m/s² tool deceleration; a tie-down and transport load case | All targets met with no permanent set; **the on-tyres mast-head mode is measured and published** (predicted 4–6 Hz), because that number is the physical justification for the legs-above-1.5 m interlock |
| **T-16** | **Cleanability and biological efficacy** | (a) Run the **client's own cleaning SOP** on a full enclosure and tool-rack mock-up, then swab-test the designed retention points; (b) **biological validation of tool sterilisation**: inoculated blade and punch-die bioassay with RT-qPCR plus an infectivity assay on a susceptible indicator host, at realistic sap loading | (a) No retention point exceeds the client's microbiological limit; every failing point becomes a geometry change, not an SOP note. (b) A **stated log-reduction criterion is met at the specified contact time and chemistry**; until it passes, a per-plant or per-row replaceable blade/die cartridge is mandatory and no self-sterilising claim is made anywhere in the document set |
| **T-17** | **Vibration and shock** | **Measure first:** instrument the LiDAR mount, camera mounts, enclosure interior and mast head and record PSDs across the real duty (sand, gravel, concrete, threshold crossings, 1.0 m/s transit). Then test to **IEC 60068-2-64** random with severities tailored from the measured PSD and from **ISO 16750-3**, using the **Ed. 3.0 Annex A.4 wheeled-vehicle** categories as the starting spectrum, mounted per **IEC 60068-2-47**, method selected per **IEC 60068-3-8**; plus **IEC 60068-2-27** half-sine shock for sill and threshold impacts and for transport | No loss of function, no fastener loosening, no connector backout, no solder or coating cracking; extrinsic-calibration drift after the test below the perception subsystem's tolerance; **the measured PSD is published** so the severity is traceable to this machine rather than copied from a catalogue |
| **T-18** | **Endurance**, duty-derived (§13.3) | Mast strokes, stabiliser-leg cycles, dock matings, lid cycles, tool changes, hub-brake applications, energy-tube cycles | Each mechanism completes **at least two years of derived duty**, with wear inside the stated replacement interval and no functional degradation |
| **T-19** | **Tyre and floor wear** | Tread depth at 8 points per tyre monthly; compound hardness; sidewall, UV and chemical condition; and on the floor side, rut depth and film condition monthly **with photographs** | Tread loss ≤1.5 mm per 1,000 km on gravel/murram and ≤0.8 mm per 1,000 km on concrete; no sidewall cracking within one season; **the floor-side result is reported monthly whether or not it is favourable**, because it is the measurement the client will judge this design by |
| **T-20** | **Serviceability**, timed | A trained Level-1 technician, hand tools only: change a wheel module; plug a puncture; change a leg jack; change a tool; replace a gasket and gland; replace an optical window; clear the underbody; recover a bogged robot with boards and puller | Wheel module, leg jack, tool, gasket and window each inside the 2 h field-replaceable MTTR target; the full PM list inside the 1.5 h/week allowance. Anything that misses is a design change, because the maintenance model is a design requirement (§11.1) |

### 13.3 Endurance counts, derived from the duty rather than chosen

Token test volumes are the standard failure of validation plans, so every count below is computed from the stated operating model — **15.5 h/day over 330 days/year** — and set to two years of it.

| Mechanism | Duty rate | Two-year count | T-18 test volume |
|---|---|---|---|
| Mast strokes (full and partial) | ≈1,500 strokes/day | 1,500 × 330 × 2 = **990,000** | **1.0 M strokes**, with the load spectrum split between full strokes and short repositioning moves — not 1 M full strokes, which the duty does not contain |
| Stabiliser-leg deploy/retract | ≈150 cycles/day | 150 × 330 × 2 = **99,000** | **100,000 cycles**, of which 20 % on deliberately soft or uneven footing |
| Hub-motor holding brake | One application per station stop, park and e-stop; the station count per day comes from the task sequence and is not fixed here | Not yet derived — it is bounded by the station count, which the task sequence sets | **500,000 applications** as the component screen, pad wear measured every 100,000; the derived two-year count replaces this figure once the station count is fixed |
| Energy tube and flex cables | ≈1,500 cycles/day | **990,000** | **2 M cycles** at the torsion bend radius (the cable's own rating), which is what sets the ≈4-year replacement interval at ≈495,000 cycles/year |
| Dock mating | 2–3/day (≈2.5 mean) | 2.5 × 330 × 2 ≈ **1,650** | **2,500 matings**, contact resistance measured every 250 |
| Enclosure lid open/close | ≈1/week per lid | ≈**100** | **250 cycles** on the service gasket, followed by a repeat IP66 jet test (T-8) |
| Tool changes | From the manipulation subsystem's task sequence | — | **Two years of that sequence**, with the capture window re-measured at the changer's rated supply pressure every 10,000 changes |
| Tyre | ≈8.4 km/day (≈30 % of the shift in motion at a mean 0.5 m/s) → **≈2,770 km/year** | ≈**5,500 km** | Measured continuously per T-19; tyre life is restated in kilometres as well as hours, because hours are not the wear variable |

Two consequences are worth stating plainly. First, the mast duty is **≈1,500 strokes/day, which no actuator rated at a 10 % duty cycle can meet** — that, together with stroke limits and a zero pull-load rating, is why the telescopic-pillar class is excluded, rather than any single catalogue figure. Second, the test volumes typically written into agricultural-robot validation plans — 10,000 actuator cycles, 5,000 tool changes, 1,000 passes — sit between a hundredth and a thousandth of two years of this machine's duty, which is why every count above is derived rather than chosen.

### 13.4 What we are explicitly not testing, and what that costs

Stating this now is better than discovering it later.

- **No ISO 20653 (IP69K) programme.** Consequence: the machine must not be high-pressure hot-washed; the cleaning method is a specification, labelled and trained (§9.1). See OQ-1.
- **No full-vehicle EMC pre-compliance before DVT.** Consequence: EMC findings land during DVT, when the harness is still changeable by drawing but no longer by hand.
- **No accelerated UV chamber test on the whole machine** — only on the printed-polymer families, where published accelerated-weathering data already exists. Consequence: duplex-finish and HDPE/UHMW exterior ageing is judged from the 6-month coupon rack and the pilot season, not from a chamber.
- **No independent re-verification of the bought arms' environmental ratings.** Consequence: the arm-hardening rig is a gate on arm *selection*, and jacketing or pressurising a bought arm is a warranty matter to be settled in writing before Phase 2 (R-5).

---

## 14 Risks and open questions

### 14.1 Risks

Likelihood and impact are our engineering judgement at this stage. "Gate" is where the risk is resolved or formally accepted.

| ID | Risk | Likelihood | Impact | Mitigation | Gate |
|---|---|---|---|---|---|
| **R-1** | **Condensation inside enclosures** causing intermittent, hard-to-diagnose electrical faults — the most likely single cause of early field downtime | High | High | Membrane vents; 25 W dew-point heaters holding a ≥3 K margin; a defined condensate drain path; silicone conformal coating; forced-air dry at the dock; T-9 run with the controls both fitted and defeated | Rig 0c, before the P1 build |
| **R-2** | **The client's cleaning practice exceeds the rating** — one afternoon with a pressure washer defeats an IP66 machine | High | High | Labelled wash points; a trained SOP; a dock wheel-wash arch at ≤4 bar that makes the correct method the easy one; seal design with margin at the likely jet locations; the post-100-lid-cycle re-test in T-8 | DVT, plus a written client SOP agreement |
| **R-3** | **Mulch film or tarpaulin damage** from an unintended pivot or a torque step — both damage to the crop floor and a trust event with the client | Medium | High | Surface-tagged turning policy implemented as an interlock, not guidance; torque rate limiting; rounded-shoulder non-marking tread; T-3 including deliberate characterisation of the prohibited manoeuvre; monthly photographic floor reporting | Rig 0b, before design freeze |
| **R-4** | **Mass growth past 370 kg.** The two-arm configuration already exceeds the 180–250 kg envelope target, and the budget carries little contingency; further growth moves ground pressure, brake torque, tip-over margin and energy at once | High | High | Mass tracked and published as a parameter with a per-subassembly budget and a weighed check at every build; a formal 10 % contingency line; the single-mast-arm baseline is recommended precisely because the second arm roughly doubles the mobility penalty; the wider sand tyre is the declared fallback for ground pressure | Weighed at EVT and at DVT, against the budget |
| **R-5** | **Bought arms cannot be environmentally hardened** without voiding warranty or breaching the maker's housing; an internal positive purge into a sealed arm is unproven at the required leak rate | High | High | **Primary approach is an external jacket or bellows with a dry-air flooded annulus**, not purge-into-the-arm; purge only with the maker's written approval and a supplied port; the hardening rig is a gate on arm selection, not a Phase 2 discovery | Rig 0d, before arm selection |
| **R-6** | **Changer capture window and lock force are pressure-dependent**; a changer rated at one supply pressure has a smaller capture window and a lower lock force at a lower one, so a changer specified without a stated system pressure is not specified at all | Medium | High | State the system pressure **at the changer**, with a pressure-present interlock on every coupling; size receiver and compressor for blow-down peaks plus any continuous purge; re-measure the capture window at the actual supply pressure every 10,000 changes | DVT; air-system sizing closed before the changer is released |
| **R-7** | **Mast compliance sits inside the tool-change loop** — rack on the chassis, arms on the mast carriage, so mast deflection, backlash and carriage clearance are all inside a sub-millimetre capture window | Medium | High | Tool change only with the mast **fully retracted and mechanically seated on a hard stop**; a compliant floating rack cradle; the changer error budget re-run with mast compliance included instead of assumed cancelled | DVT |
| **R-8** | **Hub-seal and leg-screw ingress** from cocopeat paste, which is an abrasive slurry working directly on the machine's two hardest-loaded sliding interfaces | Medium | Medium | Labyrinth/flinger ahead of an FKM lip; underbody pan and shrouds; bellows on every leg screw; quarterly seal inspection as a named PM task; T-10 at 1,000 dust-and-rinse cycles | DVT |
| **R-9** | **Galvanic attack at Al/SS joints**, concentrated where clamping cracks the anodic layer, in a 40–95 % RH salt-bearing atmosphere | Medium | Medium | A4/316 into aluminium only; shoulder/sleeve washers plus non-metallic pads as discrete specified parts; paint never used as an isolator; T-12(c) coupons with and without the isolation set, so the policy is measured rather than believed | The 6-month coupon result, inside DVT |
| **R-10** | **Sterilisation chemistry versus materials** — the chemistry efficacious against tobamoviruses is the chemistry that attacks austenitic stainless, and letting materials decide would defeat the machine's virus mission | Medium | High | Zone the sterilisation station's wetted path in CPVC/PVDF/HDPE/FKM so hypochlorite or peroxygen can be used at full strength, with rinse and forced dry; alcohol only as a secondary wipe; replaceable blade/die cartridges where materials cannot be made tolerant; T-16(b) with a stated log-reduction criterion | T-16(b); no self-sterilising claim before it passes |
| **R-11** | **Crop snag and entanglement** against twine, clips, trusses and gutter wires — the first-ranked mechanical interaction risk, and one that scuff strips alone do not address | Medium | High | A convex, snag-free envelope; UHMW scuff strips at the two encounter heights; a tear-away mast-head guard; string detection in perception; and T-14 as a precondition of design freeze | T-14, before design freeze |
| **R-12** | **Printed parts drift dimensionally** at 95 % RH (PA12 absorbs moisture, less than PA6 but not zero) or degrade in the wash zone | Medium | Low | Black-dyed PA12 with published 1000 h weathering data; no printed part carries a kinematic datum; printed parts in the wash zone are sealed, coated, or declared consumables with a replacement interval | EVT |
| **R-13** | **Weld distortion and weld-zone pitting** on the floor pan and tool bodies | Medium | Medium | Weld fixtures; flatness verified after dressing; full-penetration welds on flat faces only; mandatory pickling and passivation; dye-penetrant records | PVT first-article |
| **R-14** | **First-article rejections from an unvalidated press-brake K-factor** — the classic sheet-metal schedule risk | Medium | Low | K-factor validated against the actual material certificate per lot; first-article inspection on every new part; bend angles tolerance-controlled rather than inferred from hole positions | PVT |
| **R-15** | **Heater, dry-cycle and purge loads were not in the original energy budget**, so the stated endurance may not hold once they are | Medium | Medium | Itemise anti-condensation (15–30 W average), window heaters and the dock dry cycle as their own energy lines; re-close the budget; present endurance as a target until it closes | DVT, jointly with the electronics and power subsystem |

### 14.2 Open questions

Each needs an owner and a date; none of these is rhetorical.

| ID | Open question | Why it matters | How it closes |
|---|---|---|---|
| **OQ-1** | Does the client's biosecurity SOP require high-pressure hot washdown of equipment entering a block? | If it does, an ISO 20653 programme and a different seal architecture are needed — a Phase 2 commercial decision, not a Phase 3 defect | Client SOP review during the site survey |
| **OQ-2** | The client's actual disinfectant products, concentrations and contact times, their spray chemistry, and what their plant pathologist will sign off | T-13 cannot be designed without it, and both the elastomer and the coating selection depend on the answer | Survey plus the pathologist's written sign-off |
| **OQ-3** | Indian structural, sheet, extrusion, anodising and galvanising standards and local availability for the fabricated structure | Decides whether the material zoning above is buildable in-country or needs substitution | A dedicated standards and local-availability review. **Not yet established; flagged unverified** |
| **OQ-4** | Measured anti-condensation heater energy and its effect on the duty-cycle budget | The 14.4 W steady-state figure is a first-principles estimate at an assumed U = 4 W/(m²·K); the real number is a night-time parasitic load on the shift the robot actually works | Rig 0c measurement, fed into the power budget |
| **OQ-5** | Conformal-coating qualification: which chemistry on which board, masking drawings, rework policy, and whether bought modules may be coated with the maker's agreement | Condensing service at 45 °C makes this a must-close item before the P1 build | Rig 0c plus maker correspondence. **IPC-CC-830 class selection is not yet closed** |
| **OQ-6** | Numeric load, moment, buckling and L10 life data for the mast's specific screw, linear guides and carriage blocks at the chosen sizes | Until it is in hand the mast is a performance specification, not a design. This is a **gate, not a note** | Rig 0a load and stiffness testing, plus first-principles sizing of screw column buckling, guide contact load and carriage moment |
| **OQ-7** | The swept-envelope study of mast, arms, rack and energy tube against a mature plant wall | Snag is the first-ranked crop-interaction risk and it cannot be judged from the chassis skin alone; this is the precondition of T-14 and of design freeze | CAD study plus a mock-up row, before freeze |
| **OQ-8** | Elastomer compatibility with **quaternary ammonium compounds** | No confirmed compatibility data is in hand; quats are not strongly oxidising and EPDM compatibility is *expected*, not evidenced | T-13 bench immersion |
| **OQ-9** | The **FSSAI / BIS food-contact regime** applicable to produce-contact machinery parts in India | No client-facing compliance claim can be made for the Indian market until it is confirmed. **Unverified; no confirmed source in hand** | Regulatory review before any compliance statement is issued |
| **OQ-10** | Current editions of **ISO 13849-1 / IEC 62061**, and the assigned PL/SIL for the mast brake and overspeed, the stabiliser-leg permissives, arm speed and force limiting, and the e-stop | The mechanical design must know which interlocks are dual-channel with proof, because that changes brackets, sensors and wiring routes | Safety-concept pass with the electronics subsystem. **Editions to be confirmed** |
| **OQ-11** | The IP rating of the specific closed energy tube chosen for the mast | Open carriers have no ingress protection at all, and the closed-tube rating is what the mast sealing argument rests on | Datasheet confirmation at component selection. **Unverified for any specific part** |
| **OQ-12** | The client's **floor-surface map, penetrometer or loaded hand-cart push-force readings, measured slopes and crossing inventory**, per block | Every number in T-1 to T-7 is scaled by it, and it is the single most decision-relevant input the client holds | Site survey, with the half-day ballasted traction and film trial in the pilot block |
| **OQ-13** | Published mechanical detail for the closest commercial precedents is incomplete. One comparable commercial de-leafing robot is documented at **425 kg, 191 × 88 × 180 cm, 125 cm arm extension, 5 kWh, 14–20 h endurance** ([de-leafing robot in practice](https://www.priva.com/blog/horticulture/kompano-automated-leaf-cutting-robot), [field report](https://www.futurefarming.com/tech-in-focus/field-robots/priva-kompano-worlds-first-leaf-cutting-robot)), while a dual-arm greenhouse harvester's dimensions, materials and IP ratings are **not published** ([EU project record](https://cordis.europa.eu/project/id/827511)) | Those figures are the realistic floor for a single-arm machine, not a target. A two-arm, 1.75 m-mast machine at 370 kg with a larger pack should be read against a documented 425 kg single-arm machine with suspicion — particularly on the energy claim | Carried as a standing cross-check on the mass and energy budgets at DVT, rather than presented as a resolved comparison |

## 15 Sources

Links cited in this document, in order of first use.

1. <https://www.mdpi.com/2073-4395/15/11/2498>
2. <https://pmc.ncbi.nlm.nih.gov/articles/PMC8960995>
3. <https://www.futurefarming.com/tech-in-focus/field-robots/priva-kompano-worlds-first-leaf-cutting-robot>
4. <https://hortidaily.com/article/9355993/market-introduction-for-tomato-leaf-cutting-robot-kompano>
5. <https://www.greentech.nl/news/robotics-ai/priva-introduced-kompano-the-worlds-first-fully-automated-leaf-cutting-robot-for-tomato-crops>
6. <https://www.beckhoff.com/en-en/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html>
7. <https://www.wur.nl/en/project/Plantalyzer-tomato-monitoring-robot-for-harvesting-forecast.htm>
8. <https://www.hortidaily.com/article/9258367/plantalyzer-crop-estimate-robots-now-ripe-for-duty>
9. <https://ridder.com/harvesting-robot>
10. <https://research.wur.nl/en/publications/nppl-r-validatieonderzoek-grow-tomaten-oogstrobot/>
11. <https://cordis.europa.eu/project/id/827511>
12. <https://hortidaily.com/article/9032268/lift-cart-collects-data-while-crop-work-is-done>
13. <https://www.hortidaily.com/article/9549172/automatic-crop-registration-and-auto-scouting-added-to-oko>
14. <https://blogs.nvidia.com/blog/arugga-tomato-pollinator-bumblebees>
15. <https://agritechobservatory.review.fao.org/en/polly>
16. <https://www.sagarobotics.com/thorvald-platform>
17. <https://doaj.org/article/db27fc167a354ed4b8eade3738d996f7>
18. <https://www.nmbu.no/en/research/thorvald-agricultural-robot>
19. <https://develop3d.com/cad/saga-robotics-fields-of-the-future/>
20. <https://www.mdpi.com/2073-4395/15/10/2380>
21. <https://link.springer.com/chapter/10.1007/978-3-031-32606-6_46>
22. <https://yourstory.com/2026/08/agmove-robotics-farm-rovers>
23. <https://yourstory.com/2025/11/gujarat-startup-4climate-automating-india-indoor-farms>
24. <https://www.freshplaza.com/north-america/article/9798748/interoperability-is-important-because-farms-rarely-rely-on-a-single-supplier/>
25. <https://www.curbellplastics.com/Research-Solutions/Plastic-Properties/HDPE-vs-UHMW>
26. <https://sagarobotics.com/thorvald-platform>
27. <https://www.boschrexroth.com/en/in/products/industrial-solutions/assembly-technology/aluminum-profile-kit/>
28. <https://assda.asn.au/stainless-steel/grade-selection/chlorine-vs-chloride>
29. <https://orf.od.nih.gov/TechnicalResources/Documents/DTR%20White%20Papers/FinalTrapCorrosionWhitePaperdocsanitized_508.pdf>
30. <https://www.finishing.com/418/04.shtml>
31. <https://www.mdpi.com/2075-4701/15/10/1062>
32. <https://assda.asn.au/publications/technical-faqs/galvanicdissimilar-metal-corrosion>
33. <https://www.branz.co.nz/design-build/articles/compatibility-of-aluminium-and-steel>
34. <https://www.maplesystems.com/faq/what-is-the-meaning-of-different-ip-ratings-ip65-ip66-ip67-ip69k/>
35. <https://www.rittal.com/com-en/products/Product-Category-Pages/Enclosures/hygenic-design/complete-solutions>
36. <https://futurefarming.com/tech-in-focus/field-robots/priva-kompano-worlds-first-leaf-cutting-robot>
37. <https://mecheng.iisc.ac.in/~asitava/mimt2011_tharak.pdf>
38. <https://arxiv.org/pdf/2202.10186>
39. <https://irp.cdn-website.com/619b2fde/files/uploaded/EWELLIX+LIFTKIT-UR.pdf>
40. <https://www.igus.co.uk/info/stainless-steel-linear-actuators>
41. <https://www.igus.eu/drive-technology/linear-axes-with-toothed-belts/open-modular-system/zlw-10>
42. <https://www.rollon.com/usa/en/line/telescopic-line>
43. <https://www.bwc.com/dualvee-original-guide-wheels.html>
44. <https://www.doosanrobotics.com/en/product-solutions/product/e-series/e0509>
45. <https://fairino-doc-de.readthedocs.io/latest/_downloads/bd8a0e09a044448752c2d1bc3273832e/FAIRINO%20Product%20Catalogue.pdf>
46. <https://www.universal-robots.com/manuals/latest/en/datasheets/ur7e/>
47. <https://qviro.com/product/jaka/zu-7-3/specifications>
48. <https://cdn.shopify.com/s/files/1/0466/0615/5935/files/DataSheet_KassowRobots7axisCobots_160920.pdf>
49. <https://media.distrelec.com/Web/Downloads/_t/ds/UFactory_xArm_eng_tds.pdf>
50. <https://www.kinovarobotics.com/uploads/Kinova_Onepager_Gen3_2026_EN.pdf>
51. <https://github.com/Kinovarobotics/ros2_kortex>
52. <https://edepot.wur.nl/327202>
53. <https://arxiv.org/abs/2304.09617>
54. <https://ati-ia.com/Products/toolchanger/QC.aspx?ID=QC-11>
55. <https://www.ati-ia.com/app_content/Documents/9610-20-2254.pdf>
56. <https://onrobot.com/storage/datasheets/quick-changers/datasheet_quick_changers_v2.0_en.pdf>
57. <https://schunk.com/us/en/jadonghwa-gisul/-/c/PUB_11563>
58. <https://www.staubli.com/in/en/fluid-connectors/products/end-of-arm-tooling/automatic-robotic-tool-changers/model-overview.html>
59. <https://goldberg.berkeley.edu/pubs/CASE2018-ron-tool-changer-submitted.pdf>
60. <https://ipm.missouri.edu/MEG/2018/1/cleaning_pruning_tools>
61. <https://blog-fruit-vegetable-ipm.extension.umn.edu/2018/10/how-to-disinfect-tools-and-equipment.html>
62. <https://extension.arizona.edu/sites/extension.arizona.edu/files/attachment/SanitizingTools.pdf>
63. <https://edepot.wur.nl/361850>
64. <https://eprints.soton.ac.uk/199703/1/3.S14StainlessSteelFST10.pdf>
65. <https://my.3-a.org/Portals/93/Documents/Annual%20Meetings%20Presentations/May1_Basics_02_Hygienic%20Design%20Considerations%20and%20Techniques.pdf>
66. <https://www.igus.eu/plain-bearing/materials/food-contact>
67. <https://igus.co.uk/info/iglidur-materials-for-contact-with-food>
68. <https://food.ec.europa.eu/food-safety/chemical-safety/food-contact-materials/legislation_en>
69. <https://crs.ul.com/wp-content/uploads/sites/55/2020/10/EN_UL_FoodContactMaterials_Whitepaper.pdf>
70. <https://nelsonjameson.com/wp/wp-content/uploads/2018/02/Pipeline-Gaskets-Reference-Guide.pdf>
71. <https://store.hipco.com/images/additional/Ipex_EPDM_FKM_Chem_Guide.pdf>
72. <https://www.marcorubber.com/nbr-vs-sil-vs-fkm-vs-epdm/material-type/14v21v10v7>
73. <https://formlabs.com/white-papers/fuse-sls-powders-uv-resistance-aging-study/>
74. <https://law.resource.org/pub/us/cfr/ibr/inc/iec/iec.60529.2013.pdf>
75. <https://www.baumer.com/in/en/service-support/technology-highlights/protection-classes/a/Know-how_Protection-classes>
76. <https://arxiv.org/abs/2512.03684>
77. <https://research.wur.nl/en/publications/field-test-of-different-end-effectors-for-robotic-harvesting-of-s/>
78. <https://research.wur.nl/en/publications/performance-evaluation-of-a-harvesting-robot-for-sweet-pepper/>
79. <https://wur.nl/en/project/SWEEPER-the-sweet-pepper-harvesting-robot.htm>
80. <https://cordis.europa.eu/project/id/644313>
81. <https://www.therobotreport.com/festo-hpsx-compliant-gripper-designed-meet-industry-requirements/>
82. <https://www.fanuc.co.jp/en/product/catalog/pdf/robot/mGrip(E>
83. <https://arxiv.org/html/2304.09617v1>
84. <https://www.beckhoff.com/en-au/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html>
85. <https://phyto-sensor.com/manuals/L-series/LT-xL-Leaf-Temperature-Sensors-Manual.pdf>
86. <https://phyto-sensor.com/manuals/T-series/LT-xT-S-Leaf-Temperature-Sensors-Manual.pdf>
87. <https://www.phyto-sensor.com/docs/LT-1P-Leaf-Temperature-Sensor-Datasheet.pdf>
88. <https://www.hortidaily.com/article/9180875/leaf-and-stem-thickness-will-tell-you-the-stress-level-of-your-plant>
89. <https://www.greenhousemag.com/article/gm0514-tools-sanitation-practices>
90. <https://yardandgarden.extension.iastate.edu/faq/how-do-i-sanitize-my-pruning-shears>
91. <https://ucanr.edu/node/145814>
92. <https://link.springer.com/10.1007/s42161-023-01584-x>
93. <https://doaj.org/article/2cd58476cf74431981814f6357299d52>
94. <https://docs.vention.io/docs/designing-with-t-slot-aluminum-extrusions>
95. <https://www.xometry.com/resources/machining/t-slots/>
96. <https://goudsmitmagnetics.com/uploads/pdf/ehedg-doc-eng.pdf>
97. <https://www.food-safety.com/articles/4350-hygienic-design-of-equipment-in-food-processing>
98. <https://finishing.com/418/04.shtml>
99. <https://buildmagazine.org.nz/assets/PDF/Build-176-70-Feature-Building-Materials-Compatability-Of-Aluminium-And-Steel.pdf>
100. <https://www.sgh.com/wp-content/uploads/2021/08/july2019_msc_article.pdf>
101. <https://en.wikipedia.org/wiki/Salt_spray_test>
102. <https://cdn.standards.iteh.ai/samples/94036/f59e561f8d5e418295c4585faccbaec3/ASTM-B117-16.pdf>
103. <https://apps.dtic.mil/sti/pdfs/AD1053665.pdf>
104. <https://legislation.gov.uk/eur/2011/10/introduction/data.pdf>
105. <https://www.ul.com/news/european-commission-releases-amendments-food-contact-materials-regulations>
106. <https://roechling.com/industrial/characteristics/food-contact/rechtliche-rahmenbedingungen>
107. <https://www.stratasys.com/en/resources/whitepapers/uv-and-weathering-resistance-of-saf-materials/>
108. <https://zenodo.org/record/7039989/files/Tensile_test_results.pdf>
109. <https://all3dp.com/1/best-3d-printing-materials-for-outdoor-use/>
110. <https://ca.qidi3d.com/blogs/print-lab/asa-vs-petg-filament-direct-sunlight>
111. <https://www.3djake.com/info/guide/outdoor-ready-filaments-for-weather-resistant-3d-prints>
112. <https://robotunits.com/en-us/how-you-can-create-durable-robotic-frameswith-our-vibration-safe-extrusion-technology/>
113. <https://vention.io/blogs/industrial-automation-design/aluminum-extrusions-947>
114. <https://uk.misumi-ec.com/en/techblog/technical-guide/processing-limits-and-accuracy-standards-for-sheet-metal-parts>
115. <https://www.xometry.com/resources/machining/iso-2768/>
116. <https://www.modulusmetal.com/iso-2768-1-and-iso-2768-2-tolerances>
117. <https://www.wevolver.com/article/iso-2768-general-tolerances-tables-classes-current-status>
118. <https://fabcon.com/articles/?p=1449>
119. <https://www.iso.org/standard/83545.html>
120. <https://webstore.ansi.org/preview-pages/ISO/preview_ISO+3691-4-2023.pdf>
121. <https://www.iso.org/standard/88615.html>
122. <https://www.iso.org/standard/82684.html>
123. <https://webstore.ansi.org/preview-pages/ISO/preview_ISO+18497-1-2024.pdf>
124. <https://www.iso.org/standard/82688.html>
125. <https://blog.ansi.org/ansi/iso-10218-1-2025-robots-and-robotic-devices-safety/>
126. <https://www.iso.org/standard/73934.html>
127. <https://www.sick.com/kr/ko/w/blog-robotic-norm-iso10218>
128. <https://www.arxiv.org/pdf/2602.17822>
129. <https://www.mmh.com/article/iso-updates-industrial-robot-safety-standards-2025/>
130. <https://webstore.ansi.org/preview-pages/IEC/preview_iec60068-2-64%7Bed3.0%7Den.pdf>
131. <https://webstore.iec.ch/en/publication/65892>
132. <https://en.wikipedia.org/wiki/IEC_60068>
133. <https://arxiv.org/pdf/2105.04396>
134. <https://en.wikipedia.org/wiki/Zero_moment_point>
135. <https://www.priva.com/blog/horticulture/kompano-automated-leaf-cutting-robot>
