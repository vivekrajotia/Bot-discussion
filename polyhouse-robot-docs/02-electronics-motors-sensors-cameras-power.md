# Electronics, Motors, Sensors, Cameras & Power — Polyhouse Multi-Tool Robot

## 0 Document control & scope

| Field | Value |
|---|---|
| Document | 02 — Electronics, Motors, Sensors, Cameras & Power |
| Subsystem | Electrical and electronic architecture of the autonomous multi-tool polyhouse robot and its fixed IoT network |
| Version | **1.0 — issued for client and engineering review** |
| Date | 30 November 2026 |
| Audience | Client engineering, agronomy and leadership; our mechanical, electrical, embedded, perception and AI build teams |
| Related documents | **00 — Polyhouse Robot Technical Proposal** (parent; source of truth for mass, envelope, mast, arms, tool set, energy, duty cycle, safety functions and coverage model) · **01 — Mechanical Design & Materials** (structure, mast, wheel modules, stabiliser legs, enclosures, materials) · **03 — AI, Knowledge Base & Cloud** (models, training, Farm Brain, data platform) |
| Platform of record | **Tyre-based four-wheel-drive skid-steer vehicle, four BLDC hub motors, four electric stabiliser legs, no rail, track or guideway of any kind.** One robot serves a whole farm; additional robots raise cadence only. Per 00 §3.2–§3.4 |
| Design mass of record | **230 kg gross (P1 "Scout+", one arm) / 370 kg gross (P2 "Work", two arms)**, per the mass budget in 00 §3.4. Every electrical sizing figure in this document names which of the two it uses |
| Energy of record | 15S LiFePO₄, 48 V nominal, operating window **45.0–54.0 V**, 150 Ah / 7.2 kWh (P2), **5.12 kWh usable** after 0.711 derating; design-point load 600 W; 9.1 h at the 564 W scouting point. Per 00 §3.6 |
| Environment of record | 15–45 °C air (up to 50 °C inside a sealed enclosure), 40–95 % RH **with condensation**, dust and cocopeat debris, fertigation water, hypochlorite / quaternary-ammonium / peroxygen disinfectants, pesticide aerosol, sulphur vapourisation in some houses. Rows 40–100 m; clear path 0.75–1.60 m; working height 0.25–4.00 m; floor is loose sand, soil, gravel, tarpaulin or mulch film, concrete or wet patches |
| Status of numbers | Part specifications are quoted **only from manufacturer or standards documentation** and are cited inline. All sizing arithmetic, bus-loading, energy, thermal and endurance budgets are **our engineering estimates**, labelled as such, and are to be replaced by bench and pilot measurements in Phase 1. A row whose manufacturer document could not be retrieved is marked **unverified** rather than quoted with invented numbers |
| Naming note | Product model names appear **only as technical reference examples**, to anchor a specification and show that the required performance exists in a real part. This document contains no supplier, distributor or vendor recommendation, no sourcing or procurement argument, and no cost, price or currency figure |
| Out of scope here | Mechanical structure, kinematics and materials (document 01); perception model design, training and the Farm Brain data model (document 03); agronomy protocols; commercial terms |

### 0.1 What this document owns, and what it inherits

Document 00 fixes the machine: a wheeled skid-steer base with four hub motors, a 1.75 m-stroke two-stage mast carrying one arm, an optional second arm on a fixed low mount, a tool changer and tool rack, four stabiliser legs, a 7.2 kWh LFP pack, a single head-house dock, and a sensing payload built around four 12.3 MP GigE cameras, a radiometric thermal core, a multispectral unit, a perception LiDAR and two safety laser scanners. This document does not re-open those decisions. It specifies the electrical and electronic system that makes them work: power domains and their protection, the communication buses and their loading, the safety chain and its independence from software, the compute that carries the perception stack, the motors and drives, the imaging and sensing electronics, the fixed IoT network, the power system and docking electronics, harnessing, EMC, thermal control, the electronics bill of materials, and the compliance and test plan.

Three inherited constraints shape almost every choice below, and they are stated once here rather than repeated:

1. **The bus is 45.0–54.0 V and must stay below 60 V DC.** That keeps the whole machine inside the **PELV limit of IEC 60204-1 cl. 6.4 (≤60 V DC)** — not "extra-low voltage", which is a different and lower limit — and it means every drive on the pack bus must be rated **≥60 V**, not 50 V or 58 V. Several otherwise attractive robotics drives are excluded on exactly this point (§4, motors and drives).
2. **The environment condenses.** Catalogue IP ratings say nothing about condensation, and the robot's own housings are the coldest surfaces in the house when it comes out of a cooled head house. Every sealed volume on this machine is therefore a *conditioned* volume — desiccant, dew-point sensing and a controlled internal temperature — not merely a gasketed one. Sensirion's own humidity design guidance makes the point that condensation occurs on any surface below the dew point even well under 100 % RH, which is the condition this machine creates for itself ([Sensirion SHT45-AD1F](https://sensirion.com/products/catalog/SHT45-AD1F)).
3. **One robot means no spare machine.** Availability of the electronics *is* availability of the farm's data. That drives the degraded-mode table in §1.6, the field-replaceability rules, and the decision to spend mass and power on redundant sensing channels rather than on a second machine.

### 0.2 Declared deviations from document 00

Stated here rather than smoothed over, each with one line of reason.

| # | Deviation | Reason |
|---|---|---|
| D-1 | 00 §3.4 declares the two-arm configuration at **370 kg** against a 180–250 kg target envelope. This document sizes all motion electronics, brake-release currents, fusing and regen handling at **370 kg gross**, and states the P1 figure (230 kg) separately where it differs | Sizing to the lighter figure would require re-qualifying the drive electronics at the Phase-3 step. The mass penalty is already carried honestly in 00 §3.4 |
| D-2 | The camera plane is **GigE Vision with PoE**, not GMSL, for all mast cameras; GMSL2 is used only for the eye-in-hand wrist cameras behind the tool changer | 00 §5.1.10 fixes GigE + PoE for the mast because GigE carries PTP and runs 4 m of mast cable; 00 §4.6 already permits GigE **or** GMSL2 through the changer. A single 8-channel deserialiser carrier cannot also host a proprietary stereo capture card, so the interface plane is split deliberately rather than by accident |
| D-3 | A **230 V AC domain** appears on the robot in the P2/P3 configuration, fed by a 48 V → 230 V pure-sine inverter | The arm recommended in 00 §4.3 for the tool role (UR5e / Doosan A0509 class) has a mains-input control box. Its idle and operating power is already budgeted in 00 §3.6, but the inverter and its ~8–12 % conversion loss were not. The P1 arm (xArm 6 class) runs from a **low-voltage DC input (24 V DC class)** and needs no inverter at all — it is fed from a **dedicated 48 V → 24 V converter sized for the arm alone**, deliberately not from the 24 V safety-and-tools rail, so an arm current surge cannot disturb the safety supply — so the inverter is a Phase-2 item, and §3.3/§5 state its penalty in watts rather than hiding it |
| D-4 | The motion bus is specified as **CAN-FD** where document 00 says "CAN/CANopen" | CiA 402 object-dictionary semantics are kept exactly as 00 §8 assumes, so the `ros2_canopen` integration path is unchanged ([ros2_canopen](https://github.com/ros-industrial/ros2_canopen), [canopen_402_driver](https://index.ros.org/p/canopen_402_driver/)). CAN-FD is a transport change that buys bus headroom (§1.3). If the selected drives are classical-CAN only, the same segment runs at 1 Mbit/s classical CAN with the slower cycle stated in §1.3 — this is a selection-dependent fallback, not a hope |

### 0.3 How to read a number in this document

| Label | Meaning |
|---|---|
| **[datasheet]** | Quoted from the manufacturer's own document or a standards document, cited inline |
| **[derived]** | Computed here from a datasheet figure plus a stated assumption; the arithmetic is shown |
| **[estimate — Phase 1]** | Our engineering estimate, to be replaced by a bench or pilot measurement. The test that will replace it is named in the test plan |
| **[unverified]** | The part or figure exists in trade or secondary material but we could not retrieve the manufacturer document. Not to be designed against until confirmed |

---

## 1 System block diagram and electrical architecture

### 1.1 Block diagram

```mermaid
graph TD
  PACK["48 V LiFePO4 pack<br/>15S 150 Ah 7.2 kWh<br/>45.0-54.0 V - CAN BMS"]
  FUSE["Class T 200 A fuse<br/>precharge + main contactor<br/>insulation monitor"]
  PACK --> FUSE
  FUSE --> PDM["PDB motion<br/>48 V"]
  FUSE --> PDS["PDB compute and sensing<br/>48 V"]
  FUSE --> PDT["PDB tools and legs<br/>48 V"]

  PDM --> HUB["4x hub-motor FOC drive<br/>60 V class - CiA 402"]
  PDM --> MAST["Mast drive 750 W rated<br/>60 V class + regen clamp"]
  PDM --> CLAMP["Shared regen clamp"]
  PDT --> LEGS["4x stabiliser-leg drive<br/>+ load cells"]
  PDT --> INV["48 V to 230 V inverter<br/>P2 arm control box only"]
  PDT --> TOOL["Tool-changer and tool axes<br/>24 V"]

  PDS --> D54["48 to 54 V boost 150 W<br/>PoE+ source"]
  PDS --> D24["48 to 24 V isolated 600 W"]
  PDS --> D12["48 to 12 V isolated 150 W"]
  PDS --> DJ["48 V to Jetson rail 150 W<br/>with hold-up bank"]

  DJ --> ORIN["Jetson AGX Orin 64 GB<br/>rugged carrier - PTP grandmaster"]
  D54 --> SW["Managed PTP PoE+ switch<br/>10 GbE uplink"]
  SW --> CAM["4x 12.3 MP GigE mast cameras"]
  SW --> AP["Wi-Fi / LTE router"]
  D12 --> LDR["Perception LiDAR + IMU"]
  D12 --> MISC["Thermal core - multispectral<br/>RGB-D - strobe controller"]
  D24 --> SPLC["Certified safety controller<br/>PL d / Cat 3"]
  D24 --> SCAN["2x safety laser scanner<br/>front and rear"]
  D24 --> TILT["2x independent inclinometer"]
  D24 --> RAD["2x 60 GHz presence radar"]
  D12 --> MCU["Vehicle supervisor MCU<br/>non-safety - 5 V local"]

  ORIN -->|"10 GbE"| SW
  ORIN -->|"CAN-FD motion"| HUB
  ORIN -->|"CAN-FD tools"| TOOL
  ORIN -->|"Ethernet - arm maker protocol"| ARM["Arm controller(s)"]
  ORIN -->|"Ethernet"| SPLC
  MCU -->|"CAN-FD"| HUB
  MCU -->|"heartbeat pulse line"| SPLC

  SPLC -.->|"dual-channel STO"| HUB
  SPLC -.->|"dual-channel STO"| MAST
  SPLC -.->|"dual-channel STO"| ARM
  SPLC -.->|"brake release"| HUB
  SPLC -.->|"mast height + leg + tilt interlock"| MAST
  SCAN -.->|"OSSD pairs"| SPLC
  TILT -.->|"dual channel"| SPLC
  ESTOP["E-stop ring: 4 stations<br/>+ wireless pendant"] -.-> SPLC
```

Two properties of this diagram are the architecture, and everything else is detail.

**First: the rated safety channel is drawn with dotted lines and it touches neither Linux nor the data buses.** Protective stop, STO, brake release, the mast-height and stabiliser-leg permissive and the tilt interlock all live between the scanners, the inclinometers, the E-stop ring and a certified safety controller. The Jetson and the supervisor MCU are *reported to*; they are not in any rated channel. This is the same position document 00 takes in §8 and §9, and it is restated here because it is the single property that an integrator or a functional-safety reviewer will check first ([Pilz AMR safety platform](https://www.pilz.com/en-INT/company/press/messages/articles/239220), [SICK Flexi Compact](https://www.sick.com/in/en/c/g547438)).

**Second: the three power-distribution boards are separated by what happens when they fail, not by voltage.** Four hub motors taking a standing start on sand pull a step change of tens of amps through the pack's internal resistance and the harness, and the 48 V rail sags by a couple of volts for a few milliseconds while the drives' own current loops settle (00 §3.6: 900 W peak drive at the duty-cycle point, more at the drives' current limits). Compute and sensing cannot tolerate that, so they sit on their own feed with their own protection and their own hold-up. Tools and legs are a third domain because their faults are the ones most likely to be wet.

### 1.2 Power domains

Design point and peak figures are taken from the load budget in 00 §3.6 (platform) and 00 §5.1.10 (payload), re-grouped by rail. Converter ratings include a stated headroom at 50 °C internal air, because a converter rated at 25 °C is not rated at the temperature inside this machine.

| Domain | Source | Nominal / range | Loads | Continuous load | Peak | Converter specified | Protection | Reference class |
|---|---|---|---|---|---|---|---|---|
| **48 V motion** | Pack, direct | 45.0–54.0 V | 4 hub FOC drives, mast drive, shared regen clamp | 70 W scouting / 42 W harvest avg | **900 W** drive + 350 W mast, non-coincident | — (direct) | Class T 200 A at the pack; per-drive fuse and current monitor per harness (00 §3.7) | — |
| **48 V tools & legs** | Pack, direct | 45.0–54.0 V | 4 leg drives, vacuum/blower, disinfectant dosing pump, 230 V inverter (P2) | 10 W scouting / 54 W harvest | 300 W blower + 250 W legs | — (direct) | Fused per branch; legs individually fused and position/load monitored | — |
| **230 V AC (P2/P3 only)** | 48 V inverter | 230 V 50 Hz, pure sine | Mains-input arm control box (UR5e / Doosan class) | 140 W idle, 350 W typical **at the box** → 159 W / 398 W at the pack at 88 % inverter efficiency [derived] | 600 W box peak → 682 W at the pack | 1.0 kVA continuous / 2.0 kVA 3 s pure-sine inverter, isolated output with its **neutral bonded to chassis at the inverter**, 30 mA RCD downstream of that bond | AC output RCD — which only functions because the output neutral is referenced, an unreferenced isolated output would make the RCD decorative — plus inverter overload fold-back; inverter inhibited by the safety chain | Deviation D-3 |
| **54 V PoE** | 48→54 V boost | 54 V ±1 V | PoE+ switch acting as PSE for 4 GigE cameras, wrist cameras, Wi-Fi AP | 31 W avg (cameras 16 W + switch 15 W) | 44 W measured load; **150 W reserved** for the switch's worst-case PoE+ port budget | **150 W isolated boost**, sized on the port budget rather than on the 44 W working load, because a converter many times larger than its load is poor at light load and buys nothing. Required at all because IEEE 802.3at Type 2 PSE output must be 50.0–57.0 V: a 45 V pack at end of discharge cannot source compliant PoE+ directly [derived] | Switch per-port PoE current limit; boost output fused | — |
| **24 V safety & tools** | 48→24 V isolated | 24 V ±5 % | Safety controller, 2 safety scanners, 2 inclinometers, 2 radar, brake-release coils (4 hub + 1 mast), contactor coils, tool solenoids, tool micro-actuator drives, strobe controller logic | 48 W sensors/safety + brake-release 45 W [derived, 5 × 9 W hold: four hub brakes and the mast brake] | 300 W with tool axes energised | **600 W isolated, ≥30 % headroom at 50 °C air** | Separately fused safety branch that nothing else can pull down; tool branch fused and individually switched | — |
| **12 V sensing** | 48→12 V isolated | 12 V ±5 % | Perception LiDAR (9–27 V input, [Livox Mid-360 specs](https://www.livoxtech.com/mid-360/specs)), RGB-D, thermal core and its heater, multispectral, heated windows and dry-air purge, supervisor MCU input | 60 W scouting | 95 W (heated windows 45 W dominate) | **150 W isolated** — 95 W peak plus the 30 % headroom at 50 °C air that R-13 requires, with no gratuitous oversizing | Per-channel polyfuse and reverse-polarity protection on each sensor pigtail | — |
| **5 V logic** | 12→5 V local point-of-load | 5 V ±2 % | Supervisor MCU, trigger/IO board, 1-Wire tool ID, RTC, CAN transceivers | 12 W | 20 W | Point-of-load on each board, not a machine-wide rail | Local current limit; brown-out detector resets to a defined state | — |
| **Compute rail** | 48 V → carrier input | per carrier, 9–20 V class | Jetson AGX Orin 64 GB, carrier, 2 × NVMe, 10 GbE PHY | 95 W scouting / 85 W harvest at the rail | **125 W** | **150 W isolated, with capacitive hold-up (§3.5)** | Soft-start, inrush limit, over/under-voltage lockout, hold-up for a clean flush | — |

**Rail totals cross-checked against document 00.** Scouting average, summed at the pack: compute 95 W + payload sensing and imaging 80 W (of the 175 W payload total in 00 §5.1.10, the remainder being the Jetson already counted) + safety and I/O 48 W + motion 70 W + legs 3 W + arms 253 W (P2, both arms) + mast 10 W + thermal management 50 W = **609 W**, against the 564 W scouting and 600 W design point in 00 §3.6. The 45 W difference is the inverter loss of deviation D-3 and is a genuine addition, not a rounding artefact: it reduces the 9.1 h single-charge figure in 00 §3.6 to **8.4 h** [derived], which is inside the opportunity-charge plan already stated there and does not change the duty-cycle table.

**Why the pack-level fuse looks large next to those load figures.** The watt figures above are *duty-cycle* loads from the 00 §3.6 budget — what the machine actually draws while scouting or working. Protection, busbar and harness sizing are instead done against what the connected hardware can demand before a drive's own current limit acts: four hub drives at their continuous ratings plus the mast drive, the leg drives, the inverter branch and all auxiliaries sum to roughly **5.0–5.5 kW**, which at the bottom of the pack window (45 V) is **110–120 A**. The Class T pack fuse is therefore sized in the 200 A class — above the worst-case coincident drive demand and its start transients, and below both the pack's own continuous discharge capability and the busbar rating — while **selectivity against real faults is provided by the per-branch and per-drive fuses and current monitors, not by the pack fuse**. A pack fuse chosen to protect a 900 W working load would nuisance-blow on the first four-wheel standing start in sand.

**Bonding, PELV and insulation.** The whole DC system is **PELV per IEC 60204-1 cl. 6.4 (≤60 V DC)**, with one deliberate consequence: PELV requires a connection to the protective bonding system, so the system is bonded at exactly one point — the chassis bond stud on the motion PDB — and every other rail is referenced to it through that single point. Rails that must be galvanically isolated from motion noise (24 V safety, 12 V sensing, the compute rail) are isolated at their converters and are **functionally isolated, not separately earthed**; they do not create a second bonding point. An **insulation monitoring device** between the 48 V bus and chassis trips below 500 Ω/V (00 §3.7). Inside the pack the cell stack is not PELV and is treated as a service-access-only volume with its own lock-out procedure.

| Rail | PELV-bonded? | Isolation | Why |
|---|---|---|---|
| 48 V motion / tools / legs | Yes, single-point chassis bond | — | Needs a defined fault-current path for the IMD and per-branch fusing to be meaningful |
| 54 V PoE | Isolated from 48 V; PoE pairs are transformer-isolated at both ends | Isolated boost | Keeps camera cable screens out of the motion return path, which is the classic ground-loop source on a moving mast |
| 24 V safety | Isolated converter, 0 V referenced to chassis **at the safety controller only** | Isolated | A safety circuit whose 0 V wanders with motor return current is not a safety circuit |
| 12 V sensing | Isolated converter, 0 V referenced at the sensing PDB | Isolated | Radiometric and dendrometric signals are millivolt-class |
| 5 V logic | Local, derived from 12 V | — | No machine-wide 5 V distribution; long 5 V runs are a known noise and drop problem |

### 1.3 Buses, and their loading

| Bus | Physical | Rate | Nodes | Cycle | Carries | Loading |
|---|---|---|---|---|---|---|
| **Motion CAN-FD** | Twisted pair, shielded, 120 Ω both ends, galvanically isolated transceivers | 1 Mbit/s arbitration / 5 Mbit/s data | 4 hub drives, mast drive, vehicle supervisor MCU | **2 ms** | CiA 402 cyclic position/velocity/torque commands and status, per-wheel current and winding temperature, wheel encoder counts for the slip observable (00 §3.5) | **32 %** [derived, below] |
| **Slow CAN-FD (same segment, lower-priority IDs)** | as above | as above | 4 leg drives, BMS, 2 × inclinometer diagnostic channel, dock handshake | **20 ms** | Leg position and load-cell values, pack cell voltages and temperatures, SoC/SoH, dock state | **+3 %** [derived] |
| **Tool CAN-FD** | Separate segment, isolated, through the tool-changer pass-through (2 × CAN FD per 00 §4.6) | 1 Mbit/s / 2 Mbit/s | Tool-changer controller, up to 6 tool axes, tool MCU, 1-Wire ID bridge | 5 ms | Tool axis control, latch state, blade state, sterilisation cycle state, tool EEPROM identity and last-sterilisation timestamp | < 20 % [estimate — Phase 1] |
| **Arm link** | Shielded Cat6A to the arm's own control box | 1000BASE-T | 1–2 arm controllers | 2 ms (the arm maker's own real-time channel, 500 Hz RTDE class) | Joint commands and state, F/T, arm-internal safety configuration | < 1 % of the link |
| **Camera plane** | GigE Vision + PoE+ on a managed industrial switch; 10 GbE uplink to the carrier | 1 Gbit/s per camera, 10 Gbit/s uplink | 4 mast cameras, thermal core, multispectral, RGB-D, perception LiDAR, Wi-Fi AP | frame-triggered | Image and point-cloud data; PTPv2 | **~1.3 Gbit/s aggregate = 13 % of the uplink** (00 §5.1.10) |
| **Wrist camera plane** | GMSL2 through the tool changer, 2 lanes | per link | 1–2 eye-in-hand cameras per arm | 30–60 Hz | Close-range cut-point and grasp imagery | Deliberately separate from the mast plane (deviation D-2) |
| **Safety chain** | Hardwired, dual-channel, OSSD pairs and safe inputs | — | 2 scanners, 2 inclinometers, 4 E-stop stations, wireless pendant receiver, **5 brake-release outputs (4 hub + mast)**, **4 leg position switches**, 4 leg load thresholds, mast height channel, STO pairs to every drive | ≤ 20 ms channel response | Every rated function in 00 §3.7 (SF-01…SF-14) | Not a data bus and never carries data |
| **Supervisor heartbeat** | Discrete pulse line, MCU → safety controller | 10 Hz pulse | 1 | 100 ms | Liveness only. ROS 2 is explicitly **not** the sensing channel of a rated function (00 §9, SF-6). Two missed pulses trip it, so its detection latency is ≤ 250 ms: it is a supervisory backstop against a hung application and is **not** part of the R-07 stopping-distance budget, which is set by the scanner OSSD path (≤ 20 ms) plus STO and brake reaction | — |
| **Service / diagnostic** | 1000BASE-T at a sealed dock-side connector; 2.5 GbE at the dock for bulk media | — | carrier, switch, safety controller config port | — | Firmware, logs, bulk media offload, safety-configuration download with its own checksum record | — |

**Motion bus loading, worked.** A CAN-FD frame with an 11-bit identifier spends its arbitration and acknowledge fields at the nominal rate and its data field at the data rate. For an 8-byte command frame: ≈ 39 bits at 1 Mbit/s (39 µs) + ≈ 85 bits at 5 Mbit/s (17 µs) = **56 µs**. For a 16-byte status frame: 39 µs + ≈ 160 bits at 5 Mbit/s (32 µs) = **71 µs** [derived]. Five fast nodes (four hub drives + mast) exchanging one command and one status frame per 2 ms cycle occupy 5 × (56 + 71) = 635 µs, i.e. **32 % of a 2 ms window**. Adding the slow group at 20 ms — four leg drives at one command and one status frame each, a BMS with three multiplexed frames, two inclinometer diagnostic frames and one dock-state frame, so 14 frames of ≈ 60 µs — contributes 840 µs per 20 ms window, i.e. **42 µs per millisecond averaged, +4 %**. Total **≈ 36 %**, against a design limit of 50 % that leaves worst-case latency for the highest-priority frame below one cycle.

Two honest notes on that arithmetic. First, it assumes the drives support CAN-FD; the classical-CAN fallback of deviation D-4 costs roughly 2.4× the bus time per frame — a classical frame carries at most 8 data bytes, so the 16-byte status becomes two frames, and the whole frame runs at the arbitration rate — which pushes the same traffic to about **86 %** at a 2 ms cycle and therefore forces a **4 ms motion cycle** — acceptable for a 0.2–1.0 m/s vehicle, and stated now so that it is a selection consequence rather than a surprise. Second, the 1 kHz current loop that 00 §8 requires lives **inside** each drive, not on this bus; nothing on this bus needs to close a current loop, which is why 2 ms is sufficient at all.

**Why the legs and the BMS share the traction segment rather than getting their own.** They are slow, they are few, and a second isolated segment costs two more transceivers, two more terminations and two more cable runs through the wheel-arch zone that 00 §3.4 already identifies as a known early-failure area. They do **not** share with the tool segment, because the tool segment crosses the tool changer — a connector that is designed to be disconnected thousands of times — and a contact-resistance fault there must not be able to disturb traction.

### 1.4 The safety chain, as a chain

The rated architecture is two layers, and the division of labour matters more than the part choice.

**Layer 1 — hardwired, dual-channel, de-energise-to-act.** Four E-stop mushroom stations (both chassis ends, the mast base, the dock) plus a wireless pendant carried by in-house staff (00 §3.7, SF-08), in a dual-channel ring into the safety controller. Actuation removes the brake-release supply from all four hub motors and the mast, and drops STO on every drive simultaneously. The brakes are **spring-applied, electrically released**, so loss of power is the safe state by construction and not by logic. The 48 V main contactor is *not* the stopping element: opening a 48 V DC contactor on a 70–120 A inductive load in humid air is itself a reliability and arcing problem, so torque is removed at the inverter through STO and the contactor only isolates afterwards.

**Layer 2 — the certified safety controller.** Zone switching on both scanners validated against safe speed feedback; safely-limited speed; the stabiliser-leg and mast-height permissive chain (SF-12/SF-13); the tilt interlock against the per-row surveyed slope (SF-07); arm safe-limited speed and the transit interlock (SF-10). Platforms of this class ship function blocks aimed at exactly this problem — dynamic protective-field selection and safe axis monitoring on an autonomous mobile machine ([Pilz](https://www.pilz.com/en-INT/company/press/messages/articles/239220)) — and achieve PL e in the controller itself ([SICK Flexi Compact](https://www.sick.com/in/en/c/g547438)), which leaves PL d, Category 3 for the complete function as 00 §3.7 and §9 require. Part selection for scanners and the controller is in the safety-electronics section of this document; the architecture is fixed here.

**Where the stability case is carried, since it is the dominant hazard.** A 370 kg wheeled machine with a 1.75 m mast and an arm reaching to one side cannot be made safe by a scanner. Three rated inputs do that work: a **safe mast-height channel** from the mast drive's absolute multi-turn feedback, **four leg position switches plus four leg load-cell thresholds**, and a **dual-channel inclinometer pair** independent of the navigation IMU. The permissive is conjunctive — mast above 1.5 m is permitted only with all four legs made and loaded, suspension-lock proof made and chassis level within 0.5° — and the inverse interlock inhibits transit above creep speed whenever the mast is up or an arm is outside the chassis envelope. A single non-safety IMU reporting "tip detection" would not be adequate for this, and is not what is specified.

**What the Jetson is allowed to do in a safety context: nothing.** It may request, sequence and report. The one line it drives into the rated world is a discrete 10 Hz heartbeat pulse whose absence is detected in the safety controller's own scan. Industry experience says this is the right place to spend engineering effort: the published account of taking a greenhouse harvesting robot from single prototypes into commercial service puts certifiable safety functions and their documentation, not perception, on the critical path ([Beckhoff / Four Growers](https://www.beckhoff.com/pt-br/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)). We plan the schedule accordingly, and we declare conformity intent against **ISO 18497-1/-2/-3:2024** for the agricultural autonomy case ([-1](https://www.iso.org/standard/82684.html), [-2](https://www.iso.org/standard/82686.html), [-3](https://www.iso.org/standard/82687.html)) alongside ISO 13849-1 for the control-system architecture, as 00 §3.7 states. ISO 18497:2018 is superseded and is not cited.

### 1.5 Time

One clock domain on the robot, one on the farm, and a hardware line where microseconds matter.

| Scope | Mechanism | Target | Why |
|---|---|---|---|
| Robot internal | **Jetson AGX Orin hardware-timestamping MAC as PTPv2 grandmaster**; managed switch as boundary clock; GigE cameras, perception LiDAR and the scanner diagnostic channel as slaves | **< 50 µs** network-wide, measured and recorded at commissioning (00 §5.1.10) | Per-plant fusion of point cloud, RGB, thermal and multispectral needs a shared timebase; the LiDAR supports IEEE 1588-2008 PTPv2 natively ([Livox Mid-360](https://www.livoxtech.com/mid-360/specs)) |
| Mast camera stack | **Common hardware trigger line** from the strobe controller | **< 1 µs** intra-stack, independent of PTP | A strobe that fires between two cameras' exposures ruins radiometry; this is more certain and lower-risk than tightening PTP |
| Robot ↔ farm | chrony on the edge server as site time source; robot RTC (DS3231 class) battery-backed | < 10 ms offset | Event ordering and certificate validity after a grid cut (00 §8) |
| CAN domains | No network time; cyclic sequence counters per node | — | Drives need determinism, not wall-clock |
| Fixed IoT nodes | NTP via the LoRaWAN gateway | ±1 s | Minute-scale sampling does not need better |
| Clock provenance | Every record carries `clock_quality` as `rtc_only` / `ntp_locked` / `ptp_locked` | — | Makes a post-power-cut window identifiable instead of silently wrong (00 §8) |

**The honest risk here is hardware timestamping on the carrier, not PTP itself.** Software-only PTP on a Jetson gives millisecond-class sync, which would miss the target by a factor of twenty. We therefore make **IEEE 1588 hardware timestamping on the carrier's routed Ethernet MAC an explicit carrier selection criterion** (§3.4), and we carry a fallback that does not require a board change: an external PTP-capable switch acting as boundary clock plus the hardware trigger line already specified, which keeps the camera stack and the strobe coherent even if the grandmaster degrades to millisecond accuracy. The affected fusion products — thermal-to-RGB registration and LiDAR-to-camera projection — are the ones that would then run on the trigger line rather than on PTP. This item sits in the risk register with that mitigation rather than as an untested assumption.

### 1.6 Degraded modes: what the machine does when a part of this architecture fails

With one robot there is no second machine to absorb a fault, so every entry below is a design requirement, not a hope. Each row states the detection, the rated consequence if any, and the operational consequence.

| Failure | Detected by | Rated consequence | Behaviour | Data consequence |
|---|---|---|---|---|
| One mast camera fails | Frame-timeout watchdog + per-camera PTP slave loss | None | Pass continues with 3 cameras; the uncovered height band is marked `MISSING` by the data-quality gate (00 §5.3); no re-plan | That band's plant records lack colour/lesion channels for the pass |
| Camera plane (switch or uplink) lost | 10 GbE link down, no PTP slaves | None | Imaging suspended, navigation continues on LiDAR and odometry, robot finishes the row and returns to dock | One pass lost; retention makes this recoverable |
| PTP grandmaster degraded | Measured offset > 1 ms for 30 s | None | Mast stack falls back to the hardware trigger line; cross-modal fusion products suppressed, single-modality products continue | Thermal and multispectral fusion marked unavailable, never guessed |
| Perception LiDAR fails | No point cloud for 500 ms | None (it is non-safety by design) | **Localisation demoted**: in-row work continues on row-following from stereo plus odometry and tag fixes for the current row only, then the robot parks. No farm-level path mode without LiDAR | Pose confidence flagged; `index_suspect` on any traverse exceeding the 120 mm residual rule (00 §3.5) |
| One safety scanner fails | OSSD fault, cross-channel mismatch | **Protective stop; not degradable** | Robot stops and alarms. Travel in the direction that scanner protects is forbidden | — |
| Motion CAN-FD segment lost | Cyclic frame timeout in the supervisor and in each drive | Drives enter their own fault state → STO via the safety chain on heartbeat loss | Category 1 stop, brakes applied, event raised | — |
| One hub drive faults | Drive status + per-harness current monitor | STO on that axis; traction inhibited | Three-wheel skid-steer is **not** a supported mode: the robot stops, raises a recovery event and is retrieved. We do not claim limp-home on a skid-steer base | — |
| Tool CAN segment or changer contact fault | Latch sensor + EEPROM read failure + bus timeout | Tool energy isolation (SF, dual-channel) | `TOOL_CHANGE_FAULT`, park, re-plan to tasks reachable with the tool currently held, no indefinite retry (00 §4) | Tool-hygiene log records the interruption |
| BMS fault or cell out of window | BMS CAN state, per-cell telemetry | Main contactor opens on a BMS-rated fault | Controlled stop first where the fault class allows it; otherwise brakes apply on power loss. Mast is not raised on a degraded pack | Pack event logged with cell-level detail |
| 24 V safety rail fails | Rail monitor on the safety controller's own supply | Everything de-energises to the safe state | Full stop; the failure mode is safe by construction | — |
| 12 V sensing rail fails | Rail monitor | None | Navigation LiDAR and all payload sensing lost → treated as the LiDAR row above | Pass lost |
| Compute rail brown-out / carrier over-temperature | Carrier thermal telemetry, under-voltage lockout, hold-up discharge | None | Hold-up bank powers an ordered flush of SQLite WAL and the spool index (§3.5), then clean shutdown; the robot is already braked because the heartbeat stopped | **No corrupt database.** This is the specific failure the hold-up exists for |
| LAN / Wi-Fi uplink lost | MQTT keepalive | None | Finish the row, continue the standing mission plan up to 4 h on the onboard map and markers, then park and alarm; rows whose occupancy cannot be verified are refused (00 §3.8) | Store-and-forward on the NVMe spool |
| Edge server down | Heartbeat from robot side | None | Robot continues autonomously on its standing plan; new mission dispatch and teleoperation unavailable | Spool grows; 12–14 days of headroom at full rate (00 §5.1.10) |
| Inverter fault (P2) | Inverter status + AC-side RCD | Arm STO | Arm work stops; scouting and transit continue on the 48 V domains only | Work tasks deferred, imaging unaffected |

Two rules govern the whole table. **A sensing fault costs channels, not coverage** — the robot keeps driving and keeps collecting what it still can, with explicit `MISSING` marks. **A safety fault costs coverage, by design** — a protective-stop fault stops the machine and is never degraded, muted or bypassed.

---

## 2 Requirements

Each requirement has a source, a number, a verification method and a status. "Source" is the document and section that imposes it, a standard, or the binding platform decision. Verification is what will actually be done, in the test plan at the end of this document. Status is `fixed` (closed by a datasheet or a decision), `derived` (closed by arithmetic shown in this document), or `open` (closed by a Phase-1 bench or pilot measurement).

| ID | Requirement | Value | Source | Verification | Status |
|---|---|---|---|---|---|
| **R-01** | DC bus voltage stays inside PELV | ≤ **60 V DC** at all times, pack window 45.0–54.0 V, worst-case regen transient included | IEC 60204-1 cl. 6.4; 00 §3.6 | Bench measurement of bus voltage during worst-case mast descent and four-axis arm deceleration, with the pack at 54.0 V and refusing charge current | derived (§1.2); regen case **open** |
| **R-02** | Every drive on the pack bus is rated above the bus | **≥ 60 V** absolute maximum, with ≥ 10 % margin over 54.0 V | R-01 | Datasheet review at design freeze; 50 V- and 58 V-class drives are excluded on this requirement | fixed |
| **R-03** | Holding brakes are fail-safe | Spring-applied, electrically released, on **all four hub motors and the mast**; 25 N·m per wheel (100 N·m total, **1.67×** the 60 N·m worst-case slope demand) | 00 §3.7 SF-04 | Static hold test at 10 % slope at gross mass, plus a periodic automatic brake-test cycle with release-confirmation feedback | fixed |
| **R-04** | Protective stop and safe speed achieve a rated performance level | **PL d, Category 3** per ISO 13849-1 for SF-01…SF-14 as tabulated in 00 §3.7 | 00 §3.7, §9; ISO 18497-2:2024 | SISTEMA calculation plus third-party functional-safety review | fixed (target); review **open** |
| **R-05** | The rated channel is independent of application software | No rated function implemented in Linux, ROS 2 or the supervisor MCU; liveness carried on a discrete pulse line | 00 §8, §9 | Architecture review; fault-injection test killing the ROS 2 graph and the MCU firmware separately | derived (§1.4) |
| **R-06** | Stability interlock is rated and conjunctive | Mast > 1.5 m only with 4 leg position switches made, 4 leg load thresholds exceeded, suspension-lock proof, chassis level ≤ 0.5°; transit above creep inhibited while mast up or arm outside envelope | Mobility decision; 00 §3.7 SF-10/SF-12/SF-13 | Interlock truth-table test, 100 % of combinations; tilt-platform test | fixed |
| **R-07** | Stopping distance on the worst surface | ≤ **150 mm** in-row at 0.3 m/s; ≤ **600 mm** on path at 1.0 m/s, including 150 ms reaction | 00 §3.7 | Measured stop tests on wet film, loose sand, wet concrete and an 8 % downgrade | fixed (specified); measurement **open** |
| **R-08** | Ingress protection per zone | Electronics enclosure **IP66**; hub motors and wheel bearings IP65 min / IP66 target at shaft seal and gland; legs, mast and lift housings IP66; plant-contacting actuators IP67; arms at manufacturer rating (IP54 control box) with the duty-cycle mitigation of 00 §4.3 | 00 §3.7 | **IEC 60529 test at an accredited Indian lab**, pass criterion stated per zone, plus a damp-heat cyclic test to IEC 60068-2-30 for the condensation case | fixed; test **open** |
| **R-09** | Condensation is designed for, not just sealed against | Every sealed electronic volume is desiccant-conditioned with internal dew-point monitoring; optical windows held **3 K above dew point**; imaging deferred while window temperature < dew point + 2 K | 00 §5.1.9; Sensirion humidity design guidance ([SHT45-AD1F](https://sensirion.com/products/catalog/SHT45-AD1F)) | Dew-point logging over a full morning cycle in the pilot house; window clarity self-check at every row start | fixed; measurement **open** |
| **R-10** | Chemical compatibility of the wetted zone | No anodised aluminium or SS304 where hypochlorite, quats or peroxygens land; SS316L or non-metallic; EPDM for hypochlorite service, FKM general; glass camera windows, not polycarbonate | 00 §3.7 | Coupon immersion and wipe tests at label concentration, 90-day exposure | fixed |
| **R-11** | Contact integrity in sulphur-vapourising houses | Self-wiping silver-graphite dock contacts with scheduled contact-resistance check, **or inductive coupling as the default** in such houses | 00 §3.6 | Contact-resistance trend over the pilot; comparison against the inductive option | fixed |
| **R-12** | Single-charge endurance and mixed-duty target | **8.4 h** continuous at the 609 W design-point load, falling to **7.9 h** at the 648 W upper end of the operating band, on one charge; 10–12 h mixed duty with **one** mid-shift opportunity charge of 45–60 min. The ≥ 8 h figure holds at the design point, not across the whole band, and is stated that way rather than rounded up | 00 §3.6; platform decision | Energy logging over 10 consecutive working days, by surface mix | derived (8.4 h after deviation D-3); measurement **open** |
| **R-13** | Converter headroom at temperature | Every DC-DC rated ≥ **30 % above** its measured peak load **at 50 °C internal air**, not at 25 °C | This document | Thermal-chamber load test per converter | fixed |
| **R-14** | Regenerative energy has a path | Shared regen clamp sized for the worst-case **simultaneous** mast descent and multi-axis arm deceleration with the pack at 54.0 V and refusing charge current; sized on **joules per descent × descents per hour**, not on continuous watts | 00 §3.6; internal design review | Clamp resistor energy test at worst-case duty; bus-voltage measurement during the event | **open** |
| **R-15** | Motion bus determinism | Worst-case latency of the highest-priority motion frame < one cycle; bus load ≤ **50 %**; motion cycle ≤ 2 ms on CAN-FD, ≤ 4 ms on the classical-CAN fallback | 00 §8 | CAN analyser capture at worst-case traffic, including a fault-flooding node | derived (§1.3, 36 %); measurement **open** |
| **R-16** | Drive protocol portability | **CiA 402** object-dictionary semantics on every motion and tool axis that is not inside a COTS arm, so the transport can change without a rewrite | 00 §8; [ros2_canopen](https://github.com/ros-industrial/ros2_canopen) | Integration test through `canopen_402_driver` on each drive family | fixed |
| **R-17** | Camera plane bandwidth and interface | All mast cameras **GigE Vision + PoE** with hardware trigger input; aggregate ≤ 20 % of a 10 GbE uplink; wrist cameras on a separate GMSL2 plane through the tool changer | 00 §5.1.10, §4.6 | Sustained-capture test at full frame rate with packet-loss counters at zero | derived (13 %) |
| **R-18** | Time synchronisation | **PTPv2 with hardware timestamping**, < 50 µs network-wide, measured and recorded at commissioning; < 1 µs intra-stack via a common hardware trigger line | 00 §5.1.10 | Strobe-flash simultaneity test across all four cameras; PTP offset log | fixed; carrier timestamping **open** (§3.4) |
| **R-19** | On-robot compute carries the perception stack with headroom | Perception stack ≤ **80 % GPU** at the module's 60 W profile at 40 °C enclosure ambient, with the per-pipeline budget of 00 §6.10 closing | 00 §6.10 | TensorRT benchmark of every pipeline at the operating point, in the sealed enclosure at temperature | fixed; measurement **open** |
| **R-20** | Compute thermal path | Module case ≤ 85 °C with T_j max 105 °C; **R_th,total ≤ 0.58 K/W** on the module path at 60 W; enclosure conductance **16–24 W/K** for 240 W into 45–50 °C ambient | 00 §3.6, §9 | Thermal-chamber soak at 45 °C ambient at full compute and drive load, with module, inlet and enclosure telemetry | fixed; measurement **open** |
| **R-21** | Compute enclosure sealing | Sealed, conduction-cooled, desiccant-conditioned, filter-free (no filter mats to clog); **no reliance on a sealed carrier board**, because no IP65-rated carrier exists in this module class | Research finding (§3.4) | IP66 test on the enclosure as built, with the carrier inside | fixed |
| **R-22** | Storage capacity, endurance and integrity | ≥ 12 days of retained data at 0.55–0.65 TB/day; drive endurance ≥ 3× the 3-year write total; **no database corruption on power loss** | 00 §5.1.10, §8 | Endurance arithmetic (§3.5) plus 200 hard power-cut cycles with integrity check after each | derived; cut test **open** |
| **R-23** | Degraded-mode behaviour is specified, not emergent | Every row of the §1.6 table implemented and tested | One-robot operation; internal design review | Fault injection per row, with the observed behaviour recorded against the table | fixed; tests **open** |
| **R-24** | EMC emissions and immunity | Emissions to **CISPR 11 Group 1 Class A**; immunity per **IEC 61000-6-2** industrial levels, declared per port (DC power, signal, I/O); one planned pre-compliance iteration before design freeze | 00 §3.7 | Pre-compliance scan at an accredited Indian lab, then full test; per-port immunity injection with the perception stack running and bus error counters monitored | fixed; test **open** |
| **R-25** | Insulation monitoring and leakage | IMD on the 48 V bus tripping below **500 Ω/V**; total leakage budget ≤ 3.5 mA; 30 mA Type B RCBO on the dock feed | 00 §2.3, §3.7 | Measured insulation resistance wet and dry; leakage measurement at the dock | fixed |
| **R-26** | Single-point bonding | Exactly one chassis bond point; isolated 24 V, 12 V and compute rails do not create a second | IEC 60204-1; §1.2 | Continuity and isolation survey of the as-built harness | fixed |
| **R-27** | Field replaceability | Cameras, lenses, windows, strobe heads, LiDAR, compute module and drives replaceable by a trained local technician in ≤ 45 min, with calibration re-run at the dock | 00 §5.8 | Timed replacement drill on the pilot machine, by client staff, witnessed | fixed; drill **open** |
| **R-28** | Device identity and update integrity | Per-robot X.509 from a farm-scoped intermediate CA, private key in a secure element; signed firmware and signed TensorRT engines verified at every boot; a documented offline rotation path at the dock | 00 §8 | Boot-time rejection test with a tampered engine and an expired certificate | fixed |
| **R-29** | Energy accounting is auditable | Per-rail current and energy telemetry at ≥ 1 Hz for every domain in §1.2, logged with the duty-cycle state | 00 §3.6 | Compare logged pack energy against the §1.2 roll-up over 10 working days; discrepancy ≤ 10 % | fixed; measurement **open** |
| **R-30** | No claim outruns its evidence | Every number in this document carries a label from §0.3; `[unverified]` rows are not designed against | Document 00 §0.1 | Editorial review at design freeze; unverified-row count reported as a gate metric | fixed |

---

## 3 Compute

### 3.1 The workload, stated before the hardware

A compute choice that is not derived from a workload is a guess. The workload of record is fixed by documents 00 and 03 and is reproduced here as the thing the hardware must carry.

**Concurrent data streams** (00 §5.1.10): four 12.3 MP global-shutter mast cameras at 2 Hz (0.77 Gbit/s), a 640×512 radiometric thermal core at 9–30 Hz (0.05–0.16 Gbit/s), a multispectral capture once per five plants (< 0.05 Gbit/s), an RGB-D canopy camera and the perception LiDAR (0.3 Gbit/s), one to two GMSL2 wrist cameras per arm during manipulation. Aggregate **≈ 1.3 Gbit/s** against a 10 GbE uplink.

**Concurrent inference** (00 §6.10, TensorRT, two operating points, both held to ≤ 80 % GPU): detection at 1280×720 / 30 FPS, organ segmentation at 960×544 / 12 FPS, a per-frame 224² quality gate at 180 FPS, batched stage-and-size crops at 200 crops/s, a macro classifier and a tiled pest model on stare, truss keypoints near-continuously in harvest mode, and a fallback embedding model on anchor-tag miss. The published budget totals **82 % GPU / 21 W in scan mode** (trimmed to 76 % by halving the macro-stare rate) and **76 % / 26 W in harvest mode**.

**Concurrent CPU and real-time work**: Nav2 with a custom in-row row-following controller, LiDAR-inertial odometry, a `robot_localization` EKF, MoveIt 2 planning at 1–10 Hz with visual servoing at 30–60 Hz on a PREEMPT_RT-isolated core set, `ros2_control` for four hub drives plus mast plus legs, the MQTT telemetry and store-and-forward spooler, and two to four CPU cores reserved for ranking, interlock geometry and the non-learned fusion steps that have no GPU entry at all.

**What is explicitly *not* on the robot.** Hard real-time — the 1 kHz current loops live in the drives and the rated safety scan lives in the safety controller (00 §8). Deep overnight re-inference, hyperspectral and UV research pipelines, and model re-scoring go to the farm server (§3.7). Training of any kind is cloud-side (document 03).

Two honesty notes before the comparison table, because both are routinely misread when this class of module is specified.

First, **the headline AI numbers in this product family are sparsity figures.** The "275 TOPS INT8" commonly quoted for the 64 GB module in this class is a sparse number; dense INT8 is roughly half, about **138 TOPS** [derived]. Every perception network in documents 00 §6 and 03 is dense. We therefore plan against the dense figure and quote the sparse one in parentheses, and the 00 §6.10 budget — expressed in measured GPU utilisation at a fixed power profile rather than in TOPS — is the number that actually governs.

Second, **TOPS is not the binding constraint; power and thermal are.** At the 60 W module profile the 00 §6.10 stack already fits with roughly 20 % headroom. What does not fit is an arbitrary expansion of that stack, and the arithmetic in §3.3 is what sets the ceiling.

### 3.2 On-robot module comparison

| Module | Compute, dense / sparse | Memory | Power | Camera and network interfaces | Lifecycle | Fit against §3.1 | Verdict |
|---|---|---|---|---|---|---|---|
| **Jetson AGX Orin 64 GB** | ~138 TOPS INT8 dense (275 sparse) [derived from the sparse headline] | 64 GB LPDDR5 | **15–60 W configurable** | Integrated hardware-timestamping MAC; GMSL through carrier expansion to 8 channels; 10GBASE-T on rugged carriers | Explicitly **retained** for the mainstream and entry tiers after the next-generation launch ([NVIDIA](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/)) — not a closing part | The 00 §6.10 budget is written and measured against exactly this module at 60 W. 64 GB is needed for the model set plus eight-stream buffers, not for the arithmetic throughput | **Chosen for P1 and P2** |
| Jetson Orin NX 16 GB | Lower tier of the same family; TOPS and power figures **[unverified]** this pass and therefore not quoted | 16 GB | ~10–25 W class [unverified] | Same software stack; sealed IP67 vehicle systems exist at this tier ([Connect Tech product guide](https://connecttech.com/wp-content/uploads/2026/07/Product-Guide-2026_Interactive.pdf)) | Retained alongside AGX Orin in the entry tier, same manufacturer statement | 16 GB cannot hold the model set and the stream buffers together. Viable only as a **second, auxiliary node** — a mast-camera pre-processor or a dock-side node | Auxiliary only; not the main node |
| **Jetson AGX Thor T5000** | 2070 TFLOPS FP4 (sparse); 2560-core Blackwell GPU, 96 Tensor cores, MIG; 14-core Arm Neoverse V3AE | 128 GB LPDDR5x at 273 GB/s | **40–130 W** | **4 × 25 GbE**, camera offload engine, Holoscan Sensor Bridge ([Jetson Thor](https://nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/), [developer blog](https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/)) | Current flagship; development kit shipping | The only module that could host an on-robot vision-language agronomy model alongside full perception. But 130 W peak costs ~1.2 kWh/day on this pack (§3.3) and takes enclosure dissipation from 240 W to ~310 W | **Development and benchmarking platform in P2**; not the P1 robot part |
| **Jetson T4000** | ~1200 TFLOPS FP4 (sparse), from a published specification table; 12-core CPU; 3 × 25 GbE | 64 GB LPDDR5x | **40–70 W** | As the Thor family ([Jetson Thor](https://nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/)) | Announced with the Thor line-up | 70 W is within 10 W of the profile this machine is already thermally designed for, with a large step in compute. **Forward pick for P3**, chosen over T3000 because its specification is published | **Forward pick for P3** |
| Jetson T3000 / T2000 | T3000 reported at 865 TFLOPS FP4 at ~70 W; T2000 at 400 TFLOPS FP4 with 16 GB; launch reported for Q1 2027 — **[unverified]**, appearing in announcement coverage ([eeNews](https://www.eenewseurope.com/en/nvidia-expands-jetson-thor-lineup-with-t3000-and-t2000-edge-ai-modules/)) rather than in a published specification table | T3000 deliberately memory-lean | ~70 W reported | As the Thor family | Announced, not shipping | Attractive if the reported figures hold, but we will not rank an unspecified part above a specified one | **Watch item**, re-assessed at the P2 gate |

**Choice: Jetson AGX Orin 64 GB for Phases 1 and 2; T4000 as the Phase-3 path, with a T5000 development platform used during Phase 2 to measure the Phase-3 workload.** The reason to name the P3 path now is that it changes two things in this document today — the carrier's camera-interface plane and the enclosure's thermal conductance — and both are lower-risk to provide for now than to retrofit later.

### 3.3 Why 60 W, in arithmetic

The module power profile is not a preference; it is forced by two budgets that are already fixed elsewhere.

**Energy.** The compute rail draws 95 W average at the pack during scouting (00 §3.6): module 60 W plus carrier, NVMe and network 23 W, divided by 0.88 DC-DC efficiency. Moving to a 130 W module adds 70 W at the module, or **79.5 W at the pack** [derived]. Over the 15.5 productive hours per day that 00 §3.6 commits to, that is **1.23 kWh** against **5.12 kWh usable** per charge — a 24 % claim on the pack's energy. Single-charge endurance would fall from the 8.4 h of §1.2 to **7.4 h** [derived, 5.12 kWh ÷ 688.5 W], which breaks the one-opportunity-charge plan in 00 §3.6 and would need either a second mid-shift charge or a larger pack, and 00 §3.4 has already declared that the mass budget has no room. A 70 W module costs 11 W at the pack, **0.17 kWh/day**, about 3 % of usable energy — which is why the forward path is T4000 rather than T5000.

**Thermal.** The sealed enclosure already dissipates **240 W** worst case into 45–50 °C ambient: compute 125 W, four FOC drives and motor drivers 75 W, DC-DC losses 40 W. With a 60 °C maximum module inlet that leaves a 10–15 K ΔT budget requiring **16–24 W/K** of conductance (00 §3.6). A 130 W module takes the enclosure to ~310 W and the requirement to **21–31 W/K**, at or beyond the top of what a sealed air-to-air exchanger of this size delivers, and far beyond a passive finned box. The module path itself must hold **R_th,total ≤ 0.58 K/W** at 60 W for a case temperature ≤ 85 °C against T_j max 105 °C (00 §9).

**Headroom, as a number rather than as comfort.** At the chosen operating point the perception stack sits at 76–82 % GPU and 21–26 W of the module budget (00 §6.10). The residual is deliberately unspent: it absorbs model growth between releases, the transformer-class models that stay FP16 because INT8 post-training quantisation costs more accuracy on them than on CNNs, and the throttling a 45 °C house will cause. The derating ladder is the one 00 §3.6 commits to: above 45 °C ambient or 60 °C internal the module drops from the maximum profile to the 30 W mode and perception frame rate halves; above 65 °C internal, manipulation stops and the robot returns to dock. **Expect 2–4 h/day of derated operation in April–June**, scheduled against the opportunity charge and transit work, with heavy phenotyping imaging shifted to 22:00–06:00.

### 3.4 Carrier board

The module is a known quantity. The carrier is where this design can quietly fail, so the requirements come first.

| # | Carrier requirement | Why |
|---|---|---|
| C-1 | **IEEE 1588 hardware timestamping on the routed Ethernet MAC** | R-18. Software-only PTP on this module class gives millisecond-class sync, twenty times worse than the 50 µs target. This is the criterion most likely to be absent from a datasheet |
| C-2 | **10GBASE-T uplink** to the PoE switch | The 1.3 Gbit/s camera plane plus burst headroom; 00 §5.1.10 assumes a 10 GbE uplink |
| C-3 | **Positive-locking connectors** on every power, network and I/O interface | A wheeled machine on sand and film vibrates continuously and is rinsed daily; latching connectors answer both ([Rogue-RX spec sheet](https://connecttech.com/ftp/pdf/AGX203_Rogue-RX_SpecSheet.pdf)) |
| C-4 | **GMSL camera expansion, at least 4 usable channels**, on a slot not already taken | Wrist cameras behind the tool changer (deviation D-2). Boards in this class support up to 8 GMSL1/GMSL2 channels on an expansion carrier ([product guide](https://connecttech.com/wp-content/uploads/2026/07/Product-Guide-2026_Interactive.pdf)) |
| C-5 | **2 × M.2 M-key data slots plus a separate boot device**, with PCIe lane counts stated | R-22: two 4 TB data drives plus a separate boot/log drive (00 §5.1.10) |
| C-6 | **Two CAN ports on a locking header** | Motion and tool segments, isolated externally |
| C-7 | A conduction-cooling interface to a cold plate, not a board-mounted fan | R-20, R-21 |
| C-8 | An industrial temperature range stated **without** a "with thermal grease" qualifier at the top end | A +60 °C ceiling qualified that way is a warning, not a rating, for a box that will sit near it |

| Carrier | Verified capability | Against the requirements | Verdict |
|---|---|---|---|
| **Connect Tech Rogue-RX / Rogue-RX XP** (AGX Orin and AGX Orin Industrial) | Rugged **positive-locking** connectors for 10GBASE-T, USB 3.2 Gen2 and HDMI, plus a locking discrete header carrying UART, I²C, SPI, CAN and GPIO; rugged camera expansion boards for GMSL, FPD-Link III, SDI, HDMI-in and direct MIPI; XP specification sheet dated 2026-01-12 ([spec sheet](https://connecttech.com/ftp/pdf/AGX203_Rogue-RX_SpecSheet.pdf), [product guide](https://connecttech.com/wp-content/uploads/2026/07/Product-Guide-2026_Interactive.pdf)) | C-2 to C-6 met. **C-1 is not stated in the retrieved documents — [unverified], and a bench item** | **Primary choice**, conditional on the C-1 bench test |
| Connect Tech Forge (AGX Orin) | Full-feature carrier ([product page](https://connecttech.com/product/forge-carrier-for-nvidia-jetson-agx-orin/)) | More I/O than needed; not the Rogue family's locking scheme | Fallback |
| Connect Tech Falcon vehicle system | **IP67** sealed vehicle system, but **Orin NX class** rather than AGX | Proves that sealing exists in the family at the wrong module tier | Not applicable to the chosen module |
| **Forecr MILBOARD-AGXMAX** and DSBOARD-AGXS | MIL-grade AGX Orin carrier; DSBOARD-AGXS is 87 × 100 mm — the module's own footprint — with 10 GbE plus 1 GbE, M.2, and a MIPI-or-GMSL camera expansion slot ([Forecr](https://www.forecr.io/blogs/news-press-releases/forecr-launches-five-new-edge-ai-platforms-powered-by-nvidia-jetson-agx-thor-and-jetson-agx-orin-processor)) | C-2, C-4 and C-5 met; **C-1 [unverified]**; the AGXS's single camera slot competes with C-4 if any other expansion is wanted | **Second candidate**, same bench condition |
| Seeed reComputer Mini J501 / reServer J501 | AGX Orin carrier, 10 GbE, up to 8 GMSL through an extension board; Mini J501 rated **−10…+60 °C "with thermal grease"** ([series documentation](https://files.seeedstudio.com/wiki/reComputer-Jetson/seeed_jetson_agx_new_series.pdf)) | The qualified +60 °C ceiling fails C-8 for an enclosure that will operate near it | Development use only |
| Seeed reComputer J601 | Carrier for **Jetson AGX Thor** ([eeNews](https://www.eenewseurope.com/en/seeed-launches-recomputer-j601-carrier-board-for-jetson-agx-thor/)) | Relevant to the P2 bench and the P3 path, not to the P1 robot | P2 bench |

**The finding that shapes the mechanical design: there is no IP65-rated carrier board in this module class.** The sealed products in these families are one tier down, at Orin NX class. Sealing therefore comes from the enclosure, and the enclosure is specified accordingly (R-21): a sealed, conduction-cooled, desiccant-conditioned box around an open rugged carrier, with locking connectors inside it and glanded, drip-looped cable entries. This is handed to document 01 as a requirement rather than left as an assumption, and it is why the comparison above weighs connector locking and conduction cooling above connector count.

**PTP fallback, since C-1 is the one open item that could otherwise force a late board change.** If hardware timestamping cannot be demonstrated on the chosen carrier's routed MAC at the Phase-1 bench, the mitigation costs no board change: the managed switch becomes PTP grandmaster as well as boundary clock, and the **hardware trigger line from the strobe controller remains the real timebase** for the mast stack, which it already is at < 1 µs independently of PTP (00 §5.1.10). What degrades is cross-modal registration between the thermal and multispectral channels and the RGB stack, and §1.6 states plainly that those fusion products are then suppressed rather than published with an unknown skew.

### 3.5 Storage

| Item | Specification | Basis |
|---|---|---|
| Data drives | **2 × 4 TB enterprise NVMe**, 1 DWPD class (≈ 7 PBW each), RAID 0 for capacity and sequential write bandwidth | 00 §5.1.10 |
| Boot and log drive | Separate **1 TB**, outside the RAID set — a rebuild must never cost the logs | 00 §5.1.10 |
| Write rate | **0.55–0.65 TB/day** at full capture, because a whole-house pass is spread over 3–4 days under single-robot operation | 00 §5.1.10 |
| Retained after on-robot keyframe selection | ~215 GB/day | 00 §5.1.10 |
| Retention on robot at full rate | **12–14 days** | [derived] 8 TB ÷ 0.6 TB/day |
| Endurance check | 0.65 TB/day × 365 × 3 years = **0.71 PB** written against ≈ 7 PBW per drive — roughly **10× margin**. A 600 TBW consumer drive would be exhausted inside the service life | [derived] |
| Power-loss integrity | Enterprise drives with power-loss protection **plus** a capacitive hold-up bank on the compute rail; SQLite in WAL mode; the spool index fsync'd before any acknowledgement | R-22; 00 §8 |
| Hold-up sizing | Flush budget 5 s at the 125 W peak rail = **625 J**, specified at 2× = **1.25 kJ**. A 60 V-rated supercapacitor bank of 24 series 60 F cells gives 2.5 F; usable energy is taken at the **worst case, a pack already at the 45 V end of its window**, down to the converter's 30 V lockout: ½ × 2.5 × (45² − 30²) = **1.41 kJ**, which clears the 1.25 kJ specification (1.69 kJ from a full 48 V bus). Sizing this from 48 V rather than from 45 V is the error worth naming: it overstates the bank by about 20 %. Charged through a current limit and blocked by an ideal-diode stage so it cannot back-feed the motion bus | [derived] |
| Behaviour when full | Graded shedding: research streams first, then multispectral, then full-resolution RGB downscaled — **never** the derived per-plant records or detection crops, which are under 1 % of volume. Triage tightens automatically and the robot refuses new capture-heavy tasks and alerts **before** anything is dropped silently | 00 §5.1.10, §8 |
| Bulk offload | **2.5 GbE at the dock**, not over Wi-Fi | 00 §8 |

### 3.6 Compute thermal and condensation control

| Parameter | Value | Basis |
|---|---|---|
| Enclosure dissipation, worst case | **240 W** = compute 125 W + four FOC drives and motor drivers 75 W + DC-DC losses 40 W | 00 §3.6 |
| Ambient | 45–50 °C air inside the house | Environment of record |
| Module inlet limit | 60 °C | 00 §3.6 |
| Required conductance | **16–24 W/K** | [derived] 240 W across a 10–15 K ΔT |
| Module path | **R_th,total ≤ 0.58 K/W** for a case temperature ≤ 85 °C at 60 W, against T_j max 105 °C | 00 §9 |
| Means | **Sealed air-to-air heat exchanger (30–60 W/K), or a cold plate to an external finned surface with a shrouded fan (16–22 W/K, ~45 W fan power), filter-free** — no filter mats to clog in a dusty, humid house | 00 §3.6 |
| Rejected | Active compressor and thermoelectric cooling: a 400–600 W parasitic load on a 600 W machine | 00 §3.6 |
| Humidity control | Desiccant cartridge with a colour indicator; internal temperature and humidity measured by a filter-membrane sensor ([SHT45-AD1F](https://sensirion.com/products/catalog/SHT45-AD1F)); the enclosure volume is held above its own dew point at all times | R-09 |
| Telemetry | Module junction and case temperature, inlet air, enclosure air, dew-point margin, fan tachometer and exchanger ΔT, all at ≥ 1 Hz into the Farm Brain, because a thermal trend is a maintenance signal before it is a fault | R-29 |
| Verification | Chamber soak at 45 °C ambient at full compute and drive load in the as-built sealed enclosure, measuring where the derating ladder actually triggers rather than assuming it | R-20 |

The client-visible consequence is in 00 §3.6 and is repeated because it is a planning matter, not an internal detail: **this machine will be thermally derated for 2–4 h/day in April–June**, and the duty cycle is built around that rather than against it.

### 3.7 Farm edge server

The robot is one of two compute sites. The second is the farm edge server, which 00 §7.1 and §8 define functionally — policy and event engine, twin materialisation, event store, the single robot's mission queue and priority scheduler, local dashboards, store-and-forward buffer, overnight re-inference, LoRaWAN network server and the site time source — and which this section selects.

| Option | Class | Against the workload | Verdict |
|---|---|---|---|
| **1U or mini-tower industrial node: 16-core server-class CPU (Xeon-D or Ryzen Embedded class), 64 GB ECC, 2 × 4 TB NVMe RAID 1, one 70–130 W inference GPU (L4 or RTX 4000 Ada class)** | Serviceable, ECC memory, standard parts, a real GPU for nightly batch re-inference | Matches the sizing 00 §8 already states. ECC matters because this box holds the only on-site copy of the digital twin between cloud syncs | **Chosen** |
| Fanless x86 embedded box with no discrete GPU | Lower power, sealed | Cannot carry overnight re-inference of the deep pipelines, which 00 §6.10 places on this box. Nightly phenotyping would move to the cloud, breaking the 72 h offline tolerance of 00 §7.1 | Reject |
| A second Jetson AGX-class module as the farm node | One software stack site-wide, low power | 64 GB and a single GPU cannot run the batch re-inference queue, the event engine and the time-series store together; and an Arm-only site turns every x86-only platform component into a porting task | Reject as primary; acceptable as a cold standby for the event engine alone |
| Cloud only, no farm node | No on-site hardware to maintain | Fails the stated offline requirements outright: 72 h of full local operation with no cloud, sub-10 s biosecurity event latency, and robot tasking that must survive a grid or link cut (00 §7.1, §8) | Reject |

**Chosen specification, with the sizing arithmetic.**

| Item | Specification | Basis |
|---|---|---|
| CPU and memory | 16 cores, **64 GB ECC** | 00 §8 |
| GPU | One **70–130 W** inference card (L4 or RTX 4000 Ada class) for nightly batch re-inference and phenotyping | 00 §8 |
| Hot storage | **2 × 4 TB NVMe in RAID 1, 4 TB usable.** Hot-tier requirement is ~**1.2 TB**: 30 days of triaged media (~10.7 GB/day ≈ 0.32 TB) + 7 days of raw (~0.59 TB) + databases and indexes (~0.3 TB). Thirty days of *raw* drive-by media alone would be ~2.5 TB [derived, 0.59 TB per 7 days] and is deliberately not kept hot | 00 §8 |
| Warm storage | A mirrored HDD pair in the same cabinet, **≥ 8 TB usable**. Twelve months of triaged media at 10.7 GB/day ≈ 3.9 TB plus compressed time-series chunks ≈ 0.3 TB → ~4.2 TB, giving about 2× headroom | [derived] from 00 §8 |
| Cold tier | Cloud object storage, 5 years, curated media plus all measurements and decision records. Retrieval of a five-year archive is an operation with its own latency and volume, not a free property | 00 §8 |
| Network | 10 GbE to the farm switch, a separate management port, LoRaWAN gateway backhaul, and the **site time source** (chrony), disciplined by GNSS/PPS or upstream NTP where available | 00 §8 |
| UPS | **1.5 kVA line-interactive.** Load is ~300 W with the GPU idle; an internal 2 × 12 V 9 Ah battery set holds ~216 Wh nominal, of which ~135 Wh is usable after depth-of-discharge and inverter losses → **~25 min at 300 W** [derived]. That is a clean-shutdown and short-cut budget, **not** a ride-through budget for an Indian grid cut: without a DG set the cabinet needs an extended battery string, or the box is accepted as shutting down and restarting while the robot continues autonomously per §1.6 | [derived] from 00 §8 |
| Enclosure | **IP54/IP55 cabinet in the packhouse or head house**: filtered intake, inlet-air target **< 30 °C**, cabinet temperature, humidity and dew point monitored on the same IoT network it serves, a clean-shutdown hook from the UPS, and no spinning disk anywhere crop-side | 00 §8 |
| Siting | **Not in a crop compartment.** A GPU at 70–130 W cannot be fanless in a 35–45 °C condensing, dusty volume | 00 §8 |
| Software | Single-node k3s (Docker Compose acceptable in Phase 1), MQTT broker, time-series store, object store, inference server, LoRaWAN network server | 00 §8 |
| Scaling rule | **One edge server per ~10 ha**; a 20–25 ha site needs two to three. Robot count does not drive this — data volume and compartment count do | 00 §11 |

**Backup and recovery, because the twin otherwise lives on one node.** RAID 1 protects a drive, not a site. The event store, decision log and twin state replicate to the cloud continuously when a link exists and spool locally when it does not, and the robot's own NVMe independently holds 12–14 days of its own data (§3.5). A total loss of the edge node therefore costs dashboards and scheduling, not measurements. Recovery is a re-image plus a replay from cloud and from the robot spool, and that procedure is a tested item in the test plan rather than a sentence here.

### 3.8 Lifecycle and the migration path

| Question | Position |
|---|---|
| Is the chosen module a dead end? | No. The manufacturer has explicitly retained AGX Orin and the Orin NX / Orin Nano tier for the mainstream and entry segments after the next-generation launch ([NVIDIA](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/)) |
| What is the Phase-3 part? | **T4000** — about 1200 TFLOPS FP4 sparse, 64 GB, **40–70 W**, 3 × 25 GbE — chosen because its specification is published and its power envelope is within 10 W of the thermal design this machine already has. T3000 is a watch item whose figures are [unverified] |
| How is the Phase-3 jump de-risked? | Benchmark the Phase-3 workload on an **AGX Thor T5000** development platform during Phase 2, on the same TensorRT and ROS 2 stack, and report measured utilisation per pipeline before committing the robot part. Emulation of the lower Thor tiers on that development kit is reported but **[unverified]**, so the plan does not depend on it |
| What changes in this document if the Phase-3 part changes? | The carrier (25 GbE and a different camera-offload path) and the enclosure conductance (§3.3). Both are provided for: the enclosure is sized at 16–24 W/K against a 240 W load, with the cold-plate option reaching the top of that band |
| Operating system and middleware | **ROS 2 Humble on JetPack 6.x / L4T (Ubuntu 22.04)**, with ROS 2 Jazzy available in a container if a dependency forces it. There is no supported L4T on 24.04 and the manufacturer's RT-kernel option is a separate, feature-restricted build — one more reason hard real-time lives in the drives and the safety controller, not here (00 §8) |
| Update integrity | Signed firmware and signed TensorRT engines verified against the registry at every boot; an unsigned or mismatched engine is refused rather than warned about (R-28) |

### 3.9 Open items this section hands to Phase 1

| # | Item | Closed by |
|---|---|---|
| O-1 | **IEEE 1588 hardware timestamping on the chosen carrier's routed MAC** (C-1) | Bench PTP offset measurement against a reference clock, loaded and unloaded. Fallback already specified (§3.4) |
| O-2 | Measured dense-precision throughput and utilisation of every 00 §6.10 pipeline at the 60 W profile, inside the sealed enclosure at 45 °C | TensorRT benchmark plus chamber soak (R-19, R-20) |
| O-3 | An INT8 accuracy-versus-precision table per model, published before any INT8 engine ships; transformer-class models stay FP16 until quantisation-aware training earns otherwise | Phase-1 bench, per 00 §6.10 |
| O-4 | Orin NX class throughput and power figures, if an auxiliary node is pursued | Datasheet retrieval at design freeze |
| O-5 | Hold-up bank behaviour across 200 hard power cuts, with database integrity checked after each | R-22 test |
| O-6 | Enclosure conductance as built against the 16–24 W/K requirement, including the condensation case after a cool-head-house-to-hot-house transition | R-20 and R-09 tests |
| O-7 | T4000 availability and packaging confirmation; T3000 figures either confirmed or dropped | P2 gate review |

---

## 4 Drive, lift, stabiliser and actuation motors and their controllers

This section sizes every motor on the machine that moves the machine or its mast, and specifies the drives that control them. It is written to the binding platform decision of the main proposal §3: **a tyre-based four-wheel-drive skid-steer vehicle, four BLDC hub motors, all-terrain low-pressure tyres, four electric stabiliser legs, a two-stage mast, and no rail, track or guideway anywhere.** One robot serves a whole farm, so there is no second machine to take over when a wheel module is down; redundancy here is bought in margin and in diagnosability, not in duplicate vehicles.

Two gross masses are carried throughout, exactly as declared in §0.2 D-1:

| Build | Configuration | Gross design load (00 §3.4) | Load per wheel | Baseline tyre |
|---|---|---|---|---|
| **P1 "Scout+"** | one arm on the mast, scouting payload | **230 kg** → 2,256 N | 564 N | 13 × 5.00-6, r = 0.165 m |
| **P2 "Work"** | two arms, crate bay, tools | **370 kg** → 3,630 N | 908 N | 13 × 5.00-6 baseline; 15 × 6.00-6 (r = 0.190 m) sand option |

Everything below is sized at **P2, 370 kg**, with the P1 figure stated wherever it changes a decision. The intent is one wheel-module part number across both builds, and §4.3 shows that this closes.

A note on method, because the drive line is where this architecture pays for being rail-free. Rolling resistance on soil, mulch film and loose sand is three to eight times that of a steel wheel on a pipe rail, and it is paid on every metre travelled. The agricultural-robot literature is blunt about the consequence — electrically driven field robots suffer accelerated battery depletion off hard surfaces precisely because of this ([Olt et al. 2024, *Environmental and Climate Technologies*](https://reference-global.com/2/v2/download/article/10.2478/rtuect-2024-0021.pdf)). The arithmetic below therefore starts from rolling resistance per surface and works forward to torque, current, thermal headroom and bus loading, rather than starting from a motor catalogue and hoping. Every coefficient is labelled, and the ones that are estimates are the ones the Phase-1 bench and pilot will replace — following the published practice of logging a mobile agricultural robot's consumption and traction at fine time granularity across real field scenarios rather than modelling it and stopping there ([Loukatos et al. 2024](https://mdpi.com/1996-1073/17/5/1244)).

---

### 4.1 Rolling resistance per surface, and the design band we adopt

Rolling-resistance coefficient *C*<sub>rr</sub> (the main proposal §3.3 calls it *f*; they are the same quantity) is the single most load-bearing number in this section. It is also the number most often quoted without stating the tyre, the pressure or the sinkage, which makes most published values useless to us.

| Surface | Generic band for a normal pneumatic tyre | Band adopted for **this** tyre (wide, low-pressure, ≤ 50 kPa ground pressure) | 00 §3.3 value | Label |
|---|---|---|---|---|
| Bare concrete / screed path | 0.015–0.02 | **0.015–0.020** | 0.015–0.02 | [estimate — Phase 1], consistent |
| Compacted gravel / murram | 0.05–0.08 | **0.050–0.080** | — (new surface class) | [estimate — Phase 1] |
| Firm soil, compacted main path | 0.04–0.07 | **0.050** used as the mixed-duty weighting value | 0.05 | consistent with §10.1 |
| Tarpaulin / plastic mulch film over soil | 0.06–0.10 | **0.060–0.100** | 0.03–0.05 | **raised — see below** |
| Cocopeat dust / spill over hard floor | 0.05–0.09 | **0.050–0.090** | 0.05–0.09 | consistent |
| Loose dry sand | 0.15–0.30 | **0.12–0.20**, design at **0.20** | 0.10–0.16 | **raised — see below** |
| Wet patch over any of the above | base + 0.01–0.03 | base + 0.02 | 0.04–0.08 | consistent |

**Two coefficients are deliberately raised against 00 §3.3, and the consequence is carried, not hidden.**

- **Loose sand.** The 0.15–0.30 band is what a normal tyre does in loose dry sand; it is driven by sinkage and bulldozing, not by hysteresis. A *wide, low-pressure flotation* tyre at 0.35–0.40 bar and ≤ 40 kPa ground pressure — which is the configuration the main proposal specifies for exactly this reason — recovers a good part of that, and 0.12–0.20 is our estimate for it. **We size on 0.20, not on 00 §3.3's 0.16.** Sizing on the optimistic end of a sinkage-dominated band is how traction specifications fail in the field.
- **Mulch film over soil.** 00 §3.3 treats film as a *low-resistance* surface (0.03–0.05) because a taut film over a firm base rolls well. That is true where the film is taut. Where it is loose, folded or bunched — which is the normal state of film in a working polyhouse after a week of hose dragging — the tyre has to drag and re-tension the film, and the effective resistance rises to soil-like values or worse. **We size on 0.060–0.100.** This also protects the film, because the torque the drive is *allowed* to apply to film is capped (§4.6).

Both raises are declared:

| # | Deviation | Reason |
|---|---|---|
| **D-5** | Loose-sand *C*<sub>rr</sub> design value raised from 00 §3.3's 0.16 to **0.20**; mulch-film band raised from 0.03–0.05 to **0.06–0.10** | Sinkage-dominated resistance must be sized on the pessimistic end, and real film is loose, not taut. The cost is +9 % on the worst-case wheel torque, absorbed in §4.3 by raising the continuous wheel-torque specification rather than by spending the margin |

---

### 4.2 Wheel speed, and the first hard finding

Wheel angular speed follows directly from the tyre radius. ω = *v*/*r*; rpm = 60 *v* / (2π*r*).

| Speed *v* | Use case (00 §3.2) | 10 × 4.00-4<br>*r* = 0.127 m | **13 × 5.00-6<br>*r* = 0.165 m (baseline)** | 15 × 6.00-6<br>*r* = 0.190 m |
|---|---|---|---|---|
| 0.10 m/s | creep, station alignment | 7.5 rpm | **5.8 rpm** | 5.0 rpm |
| 0.20 m/s | slowest in-row imaging | 15.0 rpm | **11.6 rpm** | 10.1 rpm |
| 0.30 m/s | in-row nominal, hose crossing | 22.6 rpm | **17.4 rpm** | 15.1 rpm |
| 0.40 m/s | in-row fast | 30.1 rpm | **23.2 rpm** | 20.1 rpm |
| 0.60 m/s | sand transit | 45.1 rpm | **34.7 rpm** | 30.2 rpm |
| 0.80 m/s | path transit | 60.2 rpm | **46.3 rpm** | 40.2 rpm |
| **1.00 m/s** | **path transit maximum** | 75.2 rpm | **57.9 rpm** | 50.3 rpm |

All [derived] from the stated radii.

**The finding: 58 rpm is an extraordinarily low top speed for a direct-drive hub motor, and it drives the whole electromagnetic design.** A true direct drive must produce the full wheel torque at the wheel, and it must not exceed the available bus voltage at 58 rpm. Taking 85 % of the 48 V-class bus as the usable back-EMF ceiling (the remainder is reserved for current control headroom and for the 45.0 V low end of the pack window of 00 §3.6):

```
usable back-EMF at top speed   = 0.85 x 48 V            = 40.8 V
angular speed at 1.0 m/s       = 1.0 / 0.165            = 6.06 rad/s
required back-EMF constant     <= 40.8 / 6.06           = 6.73 V/(rad/s)
=> torque constant Kt          ~  6.73 N.m/A            (SI: Kt = Ke)
=> current at 55 N.m wheel torque = 55 / 6.73           = 8.2 A        [derived]
```

A machine with Kt ≈ 6.7 N·m/A is a very-high-pole-count, large-air-gap-diameter outer-rotor motor. It is not what a hoverboard or Segway wheel is: those are wound for roughly 15–17 rpm/V, i.e. Kt of order 0.6 N·m/A, which at a 330 mm wheel would give something like 13 m/s and a few newton-metres. **The "hoverboard-style" description in the mobility decision is correct about the *topology* — an outer-rotor machine integrated into the rim, no external transmission — and wrong by more than an order of magnitude about the *winding*.** Saying so now prevents the most likely procurement error on this project: buying a hoverboard-derived wheel because it looks like the right shape.

There are two legitimate ways to reach 55–66 N·m continuous at 58 rpm inside a 6-inch rim:

| Path | What it is | For | Against |
|---|---|---|---|
| **A. True direct drive, low-Kv custom wind** | Outer-rotor BLDC, ~40+ poles, Kt ≈ 6.7 N·m/A, rotor diameter as large as the rim allows | Zero transmission parts; nothing to wear, nothing to lubricate, nothing to seal but the shaft; no backlash; fully backdrivable for compliance | Torque density at 58 rpm forces a large air-gap diameter and a long axial stack — hard inside a 6-inch rim at IP65; the fail-safe holding brake must then hold **25 N·m at the wheel**, which is a large and heavy brake; low-speed cogging and torque ripple are worst exactly where we drive; standstill holding current is pure I²R loss. A commercial gearless AGV hub of this class is explicitly optimised the other way — high speed, modest torque ([Ketterer i-Wheel 3213, 34 N·m, to 27 km/h](https://directindustry.com/prod/ketterer/product-27646-2384453.html)) — which is the wrong end of the trade for us |
| **B. Integrated single-stage planetary hub, 5:1 (recommended)** | Outer-rotor or inner-rotor BLDC at ~290 rpm driving the rim through one sealed planetary stage inside the hub | A 14 N·m / 290 rpm / ~430 W motor does the work of a 66 N·m direct drive; the holding brake moves to the **motor shaft** where it needs ~5.5 N·m instead of 25 N·m; encoder resolution at the wheel improves 5×; the geometry fits a 6-inch rim; this is the configuration the AGV market actually ships, with brake and absolute encoder as factory options ([Nidec SU-series AGV sub-assembly](https://acim.nidec.com/motors/motion-control/-/media/MotionControl/Products/PDS_SU-Series-AGV-subassembly.pdf), [Framo Morat RNA250 wheel hub drive with integral brake](https://www.directindustry.com/prod/framo-morat/product-12812-2438018.html), [ElectroCraft MobilePower MPW86, 35 N·m peak, 227 kg/wheel](https://directindustry.com/prod/electrocraft/product-9175-2414967.html)) | One gear stage to seal and lubricate in a 95 % RH, cocopeat-dusted, hypochlorite-washed wheel arch; backlash of a few arc-minutes at the wheel (irrelevant at 1.27 mm odometry quantisation, §4.8); the gearbox is now inside the brake's load path, which is a safety consequence and is addressed in §4.7 |

| # | Deviation | Reason |
|---|---|---|
| **D-6** | 00 §3.2 specifies the hub motors as **"direct drive, no reduction"**. This document specifies an **integrated single-stage planetary hub at 5:1** (option B above) | At 58 rpm maximum wheel speed, a true direct drive needs Kt ≈ 6.7 N·m/A and a 25 N·m fail-safe wheel brake. The 5:1 stage reduces the required motor torque to 14 N·m, the brake to 5.5 N·m on the motor shaft, and brings the whole module inside what the AGV wheel-drive market already builds with factory brake and absolute-encoder options. 00 §3.2's *intent* — delete the external transmission, no chains, no differentials, no exposed couplings — is fully preserved: the single stage is inside the sealed hub |

---

### 4.3 Required wheel torque and power, worked

The tractive force the four wheels must produce together is

> **F = m·g·(C<sub>rr</sub> + sin θ) + m·a**

and the torque per wheel is **T = F·r / 4** with *r* = 0.165 m. Grade is specified at 8–10 % laden (00 §3.2); 10 % gives sin θ ≈ 0.0995. Acceleration is specified at 0.3 m/s². Drive-line efficiency from the DC bus to the rim is taken as **0.72** (motor 0.84 × inverter 0.95 × planetary 0.94 ≈ 0.75, derated to 0.72 for low-speed operation where iron and standstill losses are a larger share) — the same 0.72 used in §10.1, so the two sections agree.

#### 4.3.1 P2 at 370 kg (m·g = 3,630 N)

| # | Case | C<sub>rr</sub> | Grade | a | Total F | **T per wheel** | *v* | P<sub>mech</sub> | **P at the DC bus** |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Concrete path, steady | 0.020 | 0 | 0 | 73 N | **3.0 N·m** | 1.00 m/s | 73 W | **101 W** |
| 2 | Firm soil main path, steady | 0.050 | 0 | 0 | 182 N | **7.5 N·m** | 0.80 m/s | 145 W | **202 W** |
| 3 | Gravel, steady | 0.080 | 0 | 0 | 290 N | **12.0 N·m** | 0.60 m/s | 174 W | **242 W** |
| 4 | Mulch film (loose), in-row | 0.080 | 0 | 0 | 290 N | **12.0 N·m** | 0.30 m/s | 87 W | **121 W** |
| 5 | Loose sand, in-row steady | 0.200 | 0 | 0 | 726 N | **30.0 N·m** | 0.30 m/s | 218 W | **303 W** |
| 6 | Gravel + 10 % grade + 0.3 m/s² | 0.080 | 10 % | 0.3 | 763 N | **31.5 N·m** | 0.50 m/s | 382 W | **530 W** |
| 7 | **Sizing case: loose sand + 10 % grade + 0.3 m/s²** | **0.200** | **10 %** | **0.3** | **1,198 N** | **49.4 N·m** | 0.50 m/s | 599 W | **832 W** |
| 8 | Sand + 8 % grade, standing start (a = 0.2) | 0.200 | 8 % | 0.2 | 1,076 N | **44.4 N·m** | 0.30 m/s | 323 W | **449 W** |

Worked, for case 7, so the arithmetic is auditable:

```
rolling      3,630 x 0.200                 =   726 N
grade        3,630 x 0.0995                =   361 N
inertia        370 x 0.3                   =   111 N
                                             -------
total F                                    = 1,198 N
per wheel    1,198 / 4                     =   299.5 N
torque       299.5 x 0.165                 =  49.4 N.m per wheel      [derived]
total torque 4 x 49.4                      = 197.7 N.m
power        1,198 x 0.5 / 0.72            =   832 W at the DC bus    [derived]
```

**Friction check on the sizing case.** Available tractive force is limited by the usable traction coefficient µ, which 00 §3.3 puts at 0.45–0.60 on loose sand:

```
friction limit  3,630 x 0.45 = 1,634 N   vs. demand 1,198 N   ->  margin 1.36x    [derived]
```

1.36× is thin. It is the reason **sand mode** exists (lower pressure, torque-ramped starts) and the reason the planner is instructed never to schedule a standing start on a grade on sand where an alternative approach exists.

**Cross-check against §10.1.** Case 7's 832 W sits inside §10.1's 900 W drive peak, and case 4's 121 W is the in-row figure behind §10.1's 70 W / 42 W scout and harvest averages at 55 % and 30 % travel duty. The two sections are closed against each other.

**Gradeability achieved, not merely required.** With a continuous rating of 55 N·m per wheel, the torque-limited tractive force is 4 × 55 / 0.165 = 1,333 N:

```
on sand     (1,333 - 726) / 3,630 = 0.167  ->  16.7 % grade, torque-limited
                                              25 % friction-limited at mu = 0.45
on concrete (1,333 -  73) / 3,630 = 0.347  ->  34.7 % grade, torque-limited
```

Against the requirement of 8–10 %, the sand figure gives **1.67× on grade** — but only **1.11× on torque against case 7** (55 / 49.4). That is the margin D-5 consumed, and it is too little for a machine with no second robot behind it. **We therefore raise the continuous specification to 60 N·m per wheel at the wheel at 45 °C** (§4.5 converts that to a 25 °C datasheet figure), giving 1.21× on case 7 and 18.5 % torque-limited gradeability on sand.

#### 4.3.2 P1 at 230 kg (m·g = 2,256 N)

| Case | Total F | **T per wheel** | Note |
|---|---|---|---|
| Concrete, steady, 1.0 m/s | 45 N | **1.9 N·m** | 63 W at the bus |
| Loose sand, in-row 0.3 m/s | 451 N | **18.6 N·m** | 188 W at the bus |
| **Sand + 10 % grade + 0.3 m/s²** | **745 N** | **30.7 N·m** | 517 W at the bus at 0.5 m/s |

```
2,256 x (0.200 + 0.0995) + 230 x 0.3 = 675.6 + 69 = 745 N
745 / 4 x 0.165                      = 30.7 N.m per wheel              [derived]
```

**Conclusion that matters commercially: the same wheel module serves both builds.** P1's worst sustained case is 30.7 N·m against a 60 N·m continuous rating (1.95× margin) and P2's is 49.4 N·m (1.21×). There is no case for a lighter drive on P1, and one part number across both builds is worth more than the mass penalty — it halves the spares holding at the farm, which for a single-robot deployment is a direct availability argument.

---

### 4.4 Skid-steer turning: the torque case that actually sizes the peak

On a skid-steer vehicle the worst torque event is not a hill. It is a turn.

**Geometry.** Track *B* = 540 mm centre-to-centre (00 §3.4), wheelbase *L* = 800 mm [estimate — Phase 1, set by the 1.1–1.3 m length envelope and the battery tray]. The four contacts sit at radius

```
r_c = sqrt((L/2)^2 + (B/2)^2) = sqrt(0.400^2 + 0.270^2) = 0.483 m
```

from the vehicle centre, and the **track-to-wheelbase ratio is B/L = 0.675**.

**Resisting moment, Coulomb point-contact upper bound.** In a pure pivot every contact slips tangentially, so each develops a friction force µ·W/4 opposing its own slip direction, at moment arm *r*<sub>c</sub>:

> **M<sub>res,max</sub> = µ<sub>lat</sub> · W · r<sub>c</sub>**

**Available yaw moment.** The drive forces act longitudinally at moment arm *B*/2:

> **M<sub>avail</sub> = 4 · (T/r) · (B/2) = 1.08 · (T/r)** with *B*/2 = 0.270 m

| Surface | µ<sub>lat</sub> | **M<sub>res,max</sub>** (bound) | **M<sub>res,design</sub>** at k = 0.5 | Longitudinal force per wheel | **T per wheel** |
|---|---|---|---|---|---|
| Concrete, P2 370 kg | 0.70 | 1,227 N·m | **613 N·m** | 568 N | **93.7 N·m** |
| Loose sand, P2 | 0.50 | 876 N·m | **438 N·m** | 406 N | **67.0 N·m** |
| Mulch film, P2 | 0.40 | 701 N·m | **351 N·m** | 325 N | **53.6 N·m** |
| Wet film, P2 | 0.25 | 438 N·m | **219 N·m** | 203 N | **33.5 N·m** |
| Concrete, P1 230 kg | 0.70 | 763 N·m | **381 N·m** | 353 N | **58.2 N·m** |

Worked, concrete P2:

```
M_res,max  = 0.70 x 3,630 x 0.483        = 1,227 N.m
M_res,des  = 0.5 x 1,227                 =   613 N.m   (k = 0.5, see below)
F per wheel= 613 / (4 x 0.270)           =   568 N
T per wheel= 568 x 0.165                 =  93.7 N.m                   [derived]
```

**Why the factor k, stated honestly rather than quietly applied.** The point-contact Coulomb bound is pessimistic to the point of absurdity: taken literally it says that with the same µ longitudinally and laterally, *M*<sub>avail,max</sub> = µ·W·B/2 = 980 N·m can never exceed *M*<sub>res,max</sub> = µ·W·r<sub>c</sub> = 1,227 N·m, i.e. **a pure pivot turn is impossible** — which is plainly contradicted by every skid-steer machine in service. The resolution is that the friction vector at each contact opposes the *resultant* slip velocity, and when the wheels are driven that resultant rotates toward the longitudinal axis, cutting the lateral component that resists yaw. Measured skid-steer yaw resistance typically lands at roughly 0.4–0.6 of the Coulomb bound. **We design at k = 0.5 and we measure k on the prototype** — it is named as a Phase-1 measurement, not assumed closed.

**Three real consequences.**

1. **B/L = 0.675 is an unfavourable skid-steer geometry.** The vehicle is longer than it is wide, which is forced by the 0.65–0.75 m width envelope and the 1.1–1.3 m length. A skid steer turns easily when *B*/*L* approaches or exceeds 1. Ours does not, so pivoting is expensive in torque, in tyre scrub and in floor damage — which is exactly why the main proposal confines pivot turns to designated hard turning zones and prohibits them on film and in sand. **Mechanical recommendation handed back to document 01: push the track to 0.60–0.62 m and pull the wheelbase to 0.70–0.75 m within the same envelope.** That moves *B*/*L* to 0.83–0.89 and cuts the concrete pivot torque by roughly 15 %, at the cost of a slightly shorter longitudinal stability base — a trade for the mechanical section to close, not this one.
2. **Pivot torque, not hill-climbing torque, sets the peak rating.** 93.7 N·m per wheel on concrete at P2 exceeds the 60 N·m continuous figure by 1.56×. **Peak wheel torque is therefore specified at 110 N·m for ≤ 10 s**, which covers concrete pivoting at P2 with 1.17× margin and every other row of the table with more.
3. **A pivot turn is a torque event, not an energy event.** At a commanded yaw rate of 0.35 rad/s (about 18 s per full revolution, which is as fast as we want to scrub a floor):

```
M x omega = 613 x 0.35 = 215 W mechanical;  / 0.72 = 298 W at the DC bus   [derived]
```

   Three hundred watts for fifteen seconds is nothing to the pack. The 110 N·m is about current and winding temperature, and §4.5 shows that fifteen seconds of it costs about 2 K of winding rise.

4. **Power circulation, which the drives must be specified for.** In a pivot the two sides turn in opposite directions, so one side motors and the other side is driven backwards against its commanded direction; in a differential (non-pivot) turn the inner wheels can be back-driven outright. **All four drives must therefore be genuinely four-quadrant**, and the bus must tolerate one or two channels sourcing while the others sink. This is ordinary for an FOC traction drive and is called out only because a velocity-mode-only controller handles it badly.

**Turn-time budget.** The main proposal carries 45 s nominal per row head (30–70 s). Nothing in this section changes that; the 110 N·m peak and the 0.35 rad/s yaw-rate cap are consistent with it, and the multi-point manoeuvre used on film is the slow end of the band.

---

### 4.5 Thermal duty at 45 °C, and what the datasheet figure has to say

A continuous torque rating is a thermal statement, and almost every one on the market is quoted at 25 °C ambient. Our ambient is not 25 °C, and the air in a sealed wheel arch is not even the greenhouse ambient.

Copper loss scales as I², and torque scales as I, so continuous torque scales as the square root of the available winding temperature rise:

> **T<sub>cont</sub>(T<sub>amb</sub>) / T<sub>cont</sub>(25 °C) = √( (T<sub>wind,max</sub> − T<sub>amb</sub>) / (T<sub>wind,max</sub> − 25) )**

Taking the 90 °C winding class of 00 §3.2 as a **120 °C design limit** on a class-F insulation system (155 °C), so that 35 K is held back for hot spots and for the measurement uncertainty of a thermistor that is not in the hottest turn:

| Ambient at the motor | Available rise | Derating factor | To deliver **60 N·m** at the wheel, the 25 °C datasheet figure must be |
|---|---|---|---|
| 25 °C (datasheet condition) | 95 K | 1.000 | 60 N·m |
| 40 °C greenhouse ambient | 80 K | 0.918 | 65 N·m |
| **45 °C greenhouse ambient (spec)** | **75 K** | **0.889** | **68 N·m** |
| **55 °C wheel-arch air** [estimate — Phase 1] | **65 K** | **0.827** | **73 N·m** |

```
sqrt(75/95) = 0.889   ->  60 / 0.889 = 67.5  ->  68 N.m
sqrt(65/95) = 0.827   ->  60 / 0.827 = 72.6  ->  73 N.m                [derived]
```

**Specification, stated the way it must be specified to a motor maker: ≥ 75 N·m continuous at the wheel at 25 °C ambient, which delivers ≥ 60 N·m at a 55 °C wheel-arch air temperature.** Quoting "60 N·m continuous" without the ambient is the single most common way a traction specification silently fails in a hot country, and we are not doing it. The 55 °C arch figure is an estimate and is a named Phase-1 measurement: a thermistor in each hub, logged across a full hot-season day.

**Peak thermal check.** At the 110 N·m pivot peak, copper loss is (110/60)² = 3.36× the continuous value. Taking continuous copper loss per motor at 60 N·m as ≈ 70 W [estimate — Phase 1], the peak loss is ≈ 235 W, an excess of 165 W over continuous. With a hub rotor-plus-stator thermal mass of ≈ 3 kg at an effective specific heat of 450 J/kg·K (mixed copper, steel, aluminium) = 1,350 J/K:

```
dT/dt = 165 / 1350 = 0.122 K/s  ->  a 15 s pivot raises the winding ~1.8 K   [derived]
```

So pivoting is thermally free. **The binding thermal case is sustained sand driving**, case 5 and case 8 of §4.3.1, where 30–44 N·m runs for minutes at a time; both sit below the continuous rating, and the hub temperature telemetry on the motion bus (§4.6) is what proves it rather than this arithmetic.

**Derating behaviour, because it must be a policy and not a trip.** Each drive reports winding and heatsink temperature every cycle. At 100 °C winding the vehicle supervisor caps that wheel's torque to 70 %; at 110 °C to 40 % with a `DRIVE_THERMAL` event and a reduced speed limit; at 118 °C the drive's own protection removes torque. The machine slows down in the heat of the day rather than stopping in a row, which is the same policy the thermal section applies to compute and the power section applies to charging.

---

### 4.6 Motor and controller specification, and the motion bus

#### 4.6.1 The hub motor module

| Parameter | Specification | Label |
|---|---|---|
| Topology | Outer-rotor BLDC integrated in the rim, **single-stage planetary 5:1 inside the hub** (D-6), sealed, no external transmission | fixed |
| Motor continuous torque | 60 N·m wheel ÷ (5 × 0.94) = **12.8 N·m**; specify **14 N·m continuous** at 25 °C | [derived] |
| Motor peak torque | 110 N·m wheel ÷ (5 × 0.94) = **23.4 N·m**; specify **24 N·m for ≤ 10 s** | [derived] |
| Motor speed at 1.0 m/s | 57.9 × 5 = **290 rpm** | [derived] |
| Torque constant ceiling | Ke ≤ 40.8 V ÷ 30.4 rad/s = **1.34 V/(rad/s)**, so Kt ≤ **1.34 N·m/A** | [derived] |
| Phase current | 14 / 1.34 = **10.4 A continuous**; 24 / 1.34 = **17.9 A peak** per motor | [derived] |
| Motor power class | 14 N·m × 30.4 rad/s = **426 W mechanical at top speed**; specify **500 W continuous / 1.2 kW peak**, inside 00 §3.2's 500–750 W band | [derived] |
| Winding class | Class F system, **120 °C design limit**, thermistor in the winding, reported on the bus | fixed |
| Ingress | **IP65 minimum, IP66 target** at the shaft seal and the cable gland (R-08); sealed bearings, stainless shaft, potted stator | fixed |
| Feedback | **Hall sensors for commutation + incremental encoder on the motor shaft**, 1,024 CPR minimum, differential (RS422) line driver | fixed |
| Holding brake | **Spring-applied, electrically released, on the motor shaft, 6 N·m** (see §4.7) | [derived] |
| Chemical exposure | SS316L or galvanised fasteners, no anodised aluminium in the wash zone (R-10); downward gland with a drip loop; wheel-arch liner | fixed |

Two reference points for feasibility, named as technical examples and not as a sourcing statement: AGV in-hub geared drives in this class are offered with **factory-integrated brake and absolute encoder options** ([Nidec SU-series](https://acim.nidec.com/motors/motion-control/-/media/MotionControl/Products/PDS_SU-Series-AGV-subassembly.pdf)), with the brake integral to the hub and a very short axial envelope that suits a 0.8 m path ([Framo Morat RNA250](https://www.directindustry.com/prod/framo-morat/product-12812-2438018.html)), and integrated motor-plus-gearbox-plus-wheel units exist at 35 N·m peak and 227 kg per wheel ([ElectroCraft MPW86](https://directindustry.com/prod/electrocraft/product-9175-2414967.html)) — note that the MPW86's polyurethane tread is wrong for our surfaces even though its load rating is right, which is precisely the kind of mismatch a wheel-module specification has to catch. Higher-torque 48 V drive wheels at 54–60 N·m rated and 150 N·m peak are also built ([Honpine TYD/iWMC](https://www.directindustry.com/prod/suzhou-honpine-precision-industry-co-ltd/product-4614476-2861089.html)) — documentation depth and functional-safety evidence in that class is weaker and would have to be closed in qualification. For the direct-drive alternative the market is optimised the wrong way, as noted in §4.2 ([Ketterer i-Wheel](https://directindustry.com/prod/ketterer/product-27646-2384453.html)). A non-hub high-torque option exists as a fallback if the integrated-hub route fails qualification ([Nidec LD AGV motor, to 250 N·m output](https://moen.nidec.com/automation/Products/AGV-Solutions/AGV-Motors/LD-AGV-Motor)), at the cost of designing our own wheel, bearing and seal.

**IP rating in a wheel arch is a declared open item.** Hub motors advertised for AGV duty are generally specified for indoor hard floors, and the shaft-seal rating on a hub that is washed, splashed with fertigation water and running through cocopeat dust is the item most likely to be weaker than its datasheet when measured. R-08 requires an IEC 60529 test on the as-built module at an accredited Indian lab, plus a damp-heat cyclic test for the condensation case; the hub motor is the first item on that list.

#### 4.6.2 The FOC drives

| Parameter | Specification | Label |
|---|---|---|
| Count and topology | **4 off, one per wheel**, field-oriented control, three-phase, four-quadrant | fixed |
| Voltage rating | **≥ 60 V absolute maximum** (R-02), so 50 V- and 58 V-class drives are excluded on rating alone against the 54.0 V pack top and the regen transient | fixed |
| Current rating | **≥ 25 A continuous / 45 A for 10 s** per channel against the 10.4 A / 17.9 A demand, giving ≥ 2.4× headroom for the slip-recovery transient | [derived] |
| Control mode | **Torque mode primary, velocity outer loop in the supervisor.** Torque mode is what slip control needs; a velocity-only drive cannot do it | fixed |
| Internal loops | Current/torque loop **≥ 1 kHz**, PWM ≥ 8 kHz, both **inside the drive** — nothing on the motion bus closes a current loop | fixed |
| Protocol | **CiA 402 object dictionary over CAN-FD** (D-4, R-16), 1 Mbit/s arbitration / 5 Mbit/s data, 2 ms cycle | fixed |
| Telemetry per cycle | Actual torque, actual velocity, encoder count, DC-link voltage, phase current, **winding temperature, heatsink temperature**, fault word | fixed |
| Safe torque off | **STO on all four channels**, driven from the safety controller's dual-channel output, so the inverter stops producing torque without opening a 48 V DC contactor on an inductive load | fixed |
| Regeneration | Four-quadrant with a **shared regen clamp** (§4.9); no reliance on the pack accepting charge | fixed |
| Mounting and cooling | Conduction-plate drives bolted to a machined boss inside the sealed IP66 electronics enclosure of §12, **not** in the wheel arch; conformal-coated boards | fixed |

**Why CiA 402 is the fixed point and the wire is not.** Every industrial drive family in this power class exposes the same object dictionary over either transport, which makes the object dictionary the portable abstraction and the transport a late, reversible choice. Concretely: 60 V-class AGV-targeted FOC drives at 40–60 A per channel speak CANopen DS402 with an in-family EtherCAT-over-CoE variant ([Roboteq brushless controller family](https://www.roboteq.com/products/products-brushless-dc-motor-controllers), [CAN networking manual](https://www.generationrobots.com/media/roboteq/can-networking-manual.pdf)); board-level STO is available in the same family's smaller sibling ([SBLG2360T datasheet](https://cdn.robotshop.com/media/R/Rob/RB-Rob-170/pdf/roboteq-sblg2360t-gen-4-brushless-dc-motor-controller-2-x-30a--60v-datasheet.pdf)) and **STO availability on the exact traction order code is an [unverified] item that must be closed at design freeze** — if it is unavailable, the drive is paired with a safety-rated enable-and-brake-release circuit from the safety controller instead, which is a known fallback and not a surprise. Textbook CiA 402 behaviour with both CANopen and EtherCAT CoE is available at lower current in the same semantics for auxiliary axes ([maxon EPOS4](https://www.maxongroup.com/maxon/view/content/epos-detailsite), [feature chart](https://www.maxongroup.com/medias/sys_master/root/9567255691294/EPOS4-Feature-Chart-En.pdf), [communication guide](https://www.maxongroup.com/medias/sys_master/root/9567255756830/EPOS4-Communication-Guide-En.pdf)), and SIL 3 STO at drive level exists in the servo class ([Leadshine EL8](https://leadshine.com/product_two/network-14-15.html)) if the risk assessment ever demands it. On the software side, `ros2_canopen` with `canopen_402_driver` is actively maintained and exposes CiA 402 drives through standard `ros2_control` interfaces ([ros2_canopen](https://github.com/ros-industrial/ros2_canopen), [canopen_402_driver](https://index.ros.org/p/canopen_402_driver/), [ROS-Industrial overview](https://rosindustrial.org/news/2026/6/30/ros2canopen-natively-integrating-canopen-devices-into-the-ros-2-ecosystem)), so the P3 migration to EtherCAT is a transport swap rather than a rewrite.

**What is deliberately kept off the traction bus.** High-power-density hobby-and-research-derived drives are excellent at their job and wrong for this one: they offer CAN-FD, absolute feedback and isolated encoder inputs ([ODrive Pro](https://docs.odriverobotics.com/v/latest/hardware/pro-datasheet.html)), a brake-resistor circuit that matters for a descending mast ([ODrive S1](https://docs.odriverobotics.com/v/latest/hardware/s1-datasheet.html)), a package small enough to live inside a tool head ([ODrive Micro](https://docs.odriverobotics.com/v/latest/hardware/micro-datasheet.html)) and very high power density with 5 Mbit/s CAN-FD ([mjbots moteus-n1](https://mjbots.github.io/moteus/reference/hardware), [source](https://github.com/mjbots/moteus)) — but they carry **no STO, no functional-safety certification, no IP-rated housing and a proprietary protocol that is not CiA 402**. They are confined to the tool segment behind the safety controller's STO and brake-release, and **they are not permitted on the traction segment**. Note also the voltage derating in that class: one of them collapses from 2 kW to about 1 kW at a 48 V bus, and an older sibling to 400 W, which is the kind of footnote that invalidates a selection made from a headline number ([ODrive comparison](https://docs.odriverobotics.com/v/latest/hardware/odrive-comparison.html)).

**Bus loading is already closed.** §1.3 works the motion segment at 32 % with the four hub drives and the mast drive exchanging a command and a status frame every 2 ms, plus 3 % for the slow group (legs, BMS, inclinometers, dock), against a 50 % design limit. Nothing in this section adds a node. The classical-CAN fallback of D-4 costs about 2.4× the bus time per frame and forces a 4 ms motion cycle, which a 0.2–1.0 m/s vehicle tolerates.

#### 4.6.3 Traction control, slip and torque vectoring, as implemented

00 §3.3 specifies the behaviour. This is where it runs.

| Function | Where it runs | Rate | Mechanism |
|---|---|---|---|
| **Slip estimation** | Vehicle supervisor MCU | 100 Hz | Four wheel speeds from the hub encoders, compared pairwise (left/right, front/rear) and against an independent ground-speed estimate from LiDAR scan matching and the IMU. Slip ratio held below **0.15** by torque back-off on the offending wheel; sustained slip > 0.25 on any wheel for 1 s raises `TRACTION_LOSS` |
| **Torque allocation / vectoring** | Vehicle supervisor MCU | 100 Hz | A total force-and-yaw-moment demand is distributed across four wheels; on a diagonal loss of contact the allocation shifts torque to the loaded diagonal rather than spinning the unloaded wheel. Written to the drives as **CiA 402 target torque plus a per-wheel torque limit**, so a supervisor fault cannot command more than the surface allows |
| **Torque rate limiting** | Drive, enforced; supervisor, commanded | per cycle | Torque slew capped so no wheel can apply a step torque to film or sand. On the film surface tag the cap is **tightest**: this is the electronic protection of the client's mulch film, and it costs acceleration, which is accepted |
| **Surface-aware limits** | Vehicle supervisor, from the farm map surface tag | per segment | Per-surface caps on speed, torque slew, yaw rate and whether a pivot is permitted at all. The planner never schedules a pivot on a film-tagged segment |
| **Dig-in / bog detection** | Vehicle supervisor | 10 Hz | Commanded torque high + ground speed low + pitch rising + phase current rising → stop, reverse out along the recorded path at 0.1 m/s, tag the segment soft in the farm map, re-plan. If reverse-out fails: stop, apply brakes, raise a rescue event |
| **Rolling-radius calibration** | Perception/odometry stack | per segment | Effective rolling radius re-estimated online per surface and per pressure against LiDAR and tag fixes. This is what keeps the 1.0–1.5 % odometry error of 00 §3.5 from being worse, and it is a named development item |
| **Speed-dependent safety zones** | Safety scanner, hardwired | — | The safety laser scanners take **encoder inputs directly** for speed-dependent zone switching, which keeps that function in the rated channel and off the application software ([Hokuyo UAM-05LP](https://www.hokuyo-aut.jp/search/single.php?serial=174)); this is specified in §11 and noted here because the encoder signal is shared with the drives |

Note the division of labour that makes this safe: **nothing in the list above is a rated safety function.** The rated functions — protective stop, safe speed, the stability interlock — live in the hardwired chain of §1.4 and §11, per R-05. Traction control is performance software, and it is allowed to fail into a stop.

---

### 4.7 Electromagnetic parking brakes

| Parameter | Specification | Label |
|---|---|---|
| Type | **Spring-applied, electrically released** (fail-safe), on all four wheel modules and on the mast | fixed (R-03) |
| Wheel holding torque required | 10 % grade at 370 kg: 3,630 × 0.0995 × 0.165 = **59.6 N·m total**, i.e. **14.9 N·m per wheel** | [derived] |
| Wheel holding torque specified | **25 N·m per wheel, 100 N·m total** = **1.65×** the slope demand (R-03) | fixed |
| **Brake location (D-6 consequence)** | On the **motor shaft**, inboard of the 5:1 planetary: 25 / (5 × 0.94) = 5.3 N·m → **specify 6 N·m** | [derived] |
| Release | 24 V from the safety rail, via a safety-controller output; **release confirmed** by a feedback contact or by release-current signature, not assumed | fixed |
| Service braking | **Electrical (regenerative/FOC) on all four**; the mechanical brakes are *holding* devices applied at zero speed, except in a rated stop where they are dynamic | fixed |
| Brake test | Automatic periodic test cycle with release-confirmation feedback, specified in §11.3 | fixed |
| Stopping-distance requirement | ≤ 150 mm in-row at 0.3 m/s; ≤ 600 mm on path at 1.0 m/s including 150 ms reaction (R-07), measured on wet film, loose sand, wet concrete and an 8 % downgrade | fixed; measurement open |

**The honest cost of moving the brake inboard.** With the brake on the motor shaft, the planetary stage is inside the safety load path: a failed planet carrier or a sheared sun gear releases the wheel even with the brake engaged. This is the price of a 6 N·m brake instead of a 25 N·m one, and it is paid with three mitigations, stated as requirements and not as intentions:

1. The planetary stage is rated for a **static torque ≥ 3× the brake torque** and is a single, short, fully enclosed stage with no idler or chain anywhere in the path.
2. **Four independent brakes on four independent gear trains.** A single mechanical failure loses one wheel's hold, not the vehicle's; the remaining three hold 75 N·m against the 59.6 N·m demand, so the vehicle still holds on a 10 % grade with one brake path failed. That calculation is the justification, and it is why the brake set is specified at 1.65× rather than at 1.2×.
3. **The stabiliser legs are the holding device of record for all high work**, not the brakes. Any work above 1.5 m mast height happens with four self-locking legs on the ground carrying ≥ 85 % of gross mass (§4.10), so the worst-case consequence of a released wheel brake during a work cycle is that the machine is held by its legs, which is where it was supposed to be held anyway.

A wheel-side 25 N·m brake remains the alternative if qualification rejects the inboard arrangement; it adds mass and arch volume and is the configuration 00 §3.2 originally assumed. R-03 is satisfied either way, which is why R-03 is written at the wheel.

---

### 4.8 Encoders and feedback

| Axis | Feedback | Why this and not something simpler |
|---|---|---|
| **4 × hub motor** | Hall sensors for commutation **plus** a 1,024 CPR incremental encoder on the motor shaft, differential RS422 | Incremental is sufficient because a wheel has no home position to lose. The 5:1 stage multiplies resolution at the wheel: 1,024 × 4 (quadrature) ÷ 5 = **819 counts per wheel revolution** = 1.0367 m ÷ 819 = **1.27 mm per count** [derived]. Against the 1.0–1.5 % slip-and-deflection odometry error of 00 §3.5, quantisation is three orders of magnitude below the dominant error term, which is the right place for it to be |
| **Mast lift** | **Absolute multi-turn**, BiSS-C or SSI, differential, plus a redundant mast-height channel into the safety chain | A 1.75 m mast must not need re-homing between tomato rows after a condensation trip, a fertigation-area RCBO event or a grid cut — and in this deployment all three happen. Absolute multi-turn feedback is available on industrial drives in this class via SSI single- and multi-turn and resolver inputs ([Roboteq family](https://www.roboteq.com/products/products-brushless-dc-motor-controllers)), via differential SSI and BiSS-C with **isolated** encoder and Hall inputs for high-EMI environments ([ODrive Pro](https://docs.odriverobotics.com/v/latest/hardware/pro-datasheet.html)), and as 24-bit absolute in the AC-servo class ([Delta ASDA-B3](https://www.delta-emea.com/en-GB/products/Servo-Systems-AC-Servo-Motors-and-Drives/ASDA-B3-Series) — rejected for the robot itself on the AC-input mismatch with a 48 V battery bus, retained as a reference for fixed dock-side equipment) |
| **4 × stabiliser leg** | **Absolute single-turn** on the screw, **plus** an independent end-of-travel switch at each end, **plus** a per-leg load cell | The position signal plans the motion; the switch and the load cell are what the rated stability interlock uses (R-06). Three different physical principles, because the interlock is conjunctive and must not be satisfiable by one sensor lying |
| **Tool axes** | Per the tool controller on the tool CAN-FD segment, §5 | — |

**Isolation is a specification, not a preference.** Every encoder link that crosses the mast cable chain or a wheel arch is **differential (RS422/BiSS-C/SSI)**, never single-ended SPI. The machine carries four PWM inverters, a strobed LED array and a 1.75 m moving cable loop; single-ended feedback in that environment produces intermittent count errors that present as phantom slip events, and phantom slip events in a traction controller produce real, visible, unexplainable misbehaviour in front of the client.

---

### 4.9 Regeneration and the LiFePO₄ limit

The pack is 15S LiFePO₄, 48 V nominal, window 45.0–54.0 V (00 §3.6). Two things follow, and the second is the one people miss.

**First: how much regenerative energy there actually is.** Both sources are small.

```
Drive, descending a 10 % grade at 370 kg and 1.0 m/s:
  gravity power available       3,630 x 0.0995 x 1.0  = 361 W
  absorbed by rolling (Crr 0.05) 3,630 x 0.050 x 1.0  = 182 W
  net to the driveline                                = 179 W
  at the DC bus, x 0.72                               = 129 W            [derived]

Mast descending the loaded carriage (554 N static) at 0.15 m/s:
  554 x 0.15 = 83 W mechanical;  x 0.70 = 58 W at the bus
  energy per full 1.75 m descent: 58 W x (1.75 / 0.15) = 58 x 11.7 s = 678 J   [derived]
```

A 10 % downgrade therefore returns about 130 W, and a full mast descent about 58 W for twelve seconds. Neither is an energy opportunity worth engineering for; **regeneration on this machine is a disposal problem, not a range extender**, and §10 does not credit it in the energy budget.

**Second: the pack may refuse to take it.** A LiFePO₄ pack at a 45 °C cell temperature will have its charge-current limit tapered or set to zero by the BMS, and in a polyhouse at midday that is the normal condition, not the exception. **A drive that can only dump regenerative energy into the battery has no path for it when the battery says no**, and the bus rises until something trips — at best a drive overvoltage fault mid-motion, at worst a bus excursion above the 54.0 V design top and towards the 60 V PELV ceiling of R-01 ([IEC 60204-1 cl. 6.4](https://webstore.iec.ch/p-preview/info_iec60204-1%7Bed5.0%7Db.pdf)). Drives in this class differ on exactly this point: some ship a brake-resistor circuit and a resistor ([ODrive S1](https://docs.odriverobotics.com/v/latest/hardware/s1-datasheet.html)), and some explicitly have **no** brake-resistor driver and must be paired with a battery or an external clamp ([ODrive Pro](https://docs.odriverobotics.com/v/latest/hardware/pro-datasheet.html)).

**Specification.**

| Parameter | Specification | Label |
|---|---|---|
| Clamp architecture | **One shared regen clamp on the DC bus**, chopper plus resistor, not a per-drive resistor | fixed (R-14) |
| Trigger | Bus voltage above **54.3 V**, **or** BMS-reported charge-current limit below the instantaneous regen current, whichever comes first — the clamp does not wait for the bus to tell it what the BMS already knows | fixed |
| Worst-case simultaneous event | Mast descent (58 W) + 10 % downgrade (129 W) + multi-axis arm deceleration (≈ 300 W for < 2 s, §5) ≈ **0.5 kW for < 2 s** | [estimate — Phase 1] |
| Resistor rating | **≥ 1.5 kJ single-event energy** (3× the 500 J worst event) and **≥ 150 W continuous** against the duty of ~1,500 mast strokes per day; resistor outside the sealed electronics volume, in the §12.4 air path | [derived] |
| Regen current ceiling into the pack | Never more than the BMS-reported limit; the clamp takes the remainder. **No regen braking is credited in any stopping-distance figure** — R-07 is met by friction and by the mechanical brakes | fixed |
| Verification | Clamp energy test at worst-case duty, and bus-voltage measurement during a simultaneous mast descent and four-axis arm deceleration **with the pack at 54.0 V and refusing charge current** | R-01, R-14, open |

**Peak-current interaction with the pack, which is a real constraint and not a formality.** The four drives at the 110 N·m peak draw 4 × 17.9 A ≈ 72 A of phase current; at low speed the inverter input is dominated by I²R and the bus draw during a torque-limited event can approach 3 kW. §10.1 specifies the pack at **2.4 kW continuous and 4.0 kW for 2 s**, and the arms, mast, tools and compute are also on that bus. **The vehicle supervisor therefore enforces a four-wheel drive-current sum cap of 60 A (≈ 2.9 kW) for ≤ 2 s, and 35 A continuous**, written to the drives as CiA 402 current limits and enforced again inside each drive. Without that cap the pivot-turn peak and an arm acceleration can coincide and together exceed the pack's 2 s rating. This is the sort of coupling that only appears when the drive section and the power section are sized against each other, and it is why they are.

---

### 4.10 Mast lift and the four stabiliser legs

#### 4.10.1 Mast lift drive

The mast itself is specified in 00 §3.5. This section owns its motor, drive, brake and feedback, and confirms the arithmetic.

| Parameter | Specification | Label |
|---|---|---|
| Moving mass | Arm 33.5 kg + mount plate and carriage adapter 8 + tool changer and one spare tool 3.5 + camera/light cluster and wiring 2.5 + moving cable-track portion 4 + payload 5 = **56.5 kg = 554 N** | 00 §3.5 |
| Design thrust | 1.5 × 554 = 831 N, + acceleration (0.33 m/s² over a 0.3 s ramp to 0.1 m/s = 19 N), + 8 % guide friction and side load → **1,200 N continuous, 1,500 N peak** | 00 §3.5 |
| Screw | 25 mm Ø ball screw, **10 mm lead**, ground C7, η ≈ 0.90, with a safety nut | 00 §3.5 |
| Screw torque | 1,200 × 0.010 ÷ (2π × 0.90) = **2.12 N·m continuous**; 1,500 → **2.65 N·m peak** | [derived] |
| Motor speed | 0.15 m/s ÷ 0.010 m/rev = 15 rev/s = **900 rpm** | [derived] |
| Motor | 48 V BLDC, direct drive onto the screw, **2.5 N·m continuous / 7.5 N·m peak, 750 W class** | 00 §3.5 |
| Power at the bus | At static load: 554 × 0.15 ÷ 0.70 = **119 W raising**. At design thrust: 1,200 × 0.15 ÷ (0.90 × 0.85) = **235 W**. §10.1 carries 119 W average and a 350 W peak; both close | [derived] |
| Drive | FOC, CiA 402, on the **motion CAN-FD segment** with the four hub drives (§1.3), 2 ms cycle, STO, **with access to the shared regen clamp** | fixed |
| Brake | **Spring-applied, electrically released, 5 N·m** = 2.4× the 2.12 N·m screw torque. The 10 mm lead is **backdrivable**, so the brake is a rated safety function (SF-04), not a convenience | 00 §3.5 |
| Feedback | **Absolute multi-turn** (§4.8), plus an independent mast-height channel into the safety chain for the R-06 interlock | fixed |
| Duty | ~1,500 strokes/day, so the lift is a **continuous-duty axis**, not an occasional one | 00 §3.4 |

**Why the lift is not a catalogue telescopic pillar, stated once.** Telescopic lifting pillars are the obvious COTS answer and they fail this application on four counts at the same time. The heavy-load pillars reach 6 kN push and 1,400 N·m of dynamic offset load — which is the right order for a mast carrying a reaching arm — but ship at **IP20, +10 to +40 °C ambient, ~34 mm/s and 10 % duty cycle** ([Ewellix CPMT reference data](https://www.surgicalroboticstechnology.com/company/ewellix/cpmt/), [SKF telescopic pillar range](https://www.skf.com/in/products/motion-technologies/actuation-systems/telescopic-pillars/index.html)). IP20 and a 40 °C ceiling are disqualifying as shipped in a 45 °C, 95 % RH, condensing, spray-washed house, and 10 % duty is an order of magnitude below 1,500 strokes a day. The robot-oriented kit variant fixes the two worst of those — **up to 100 % duty, an external brake, to 5 kN, 0.1 mm repeatability, speeds to 200 mm/s** ([LIFTKIT technical specifications](https://www.crossco.com/wp-content/uploads/2020/09/Ewelix-Liftkit-Brochure-and-Technical-Specifications.pdf)) — but tops out near **900 mm of stroke**, and we need 1,750 mm; the lighter long-stroke pillars are at 1,500 N and 10 % duty and are simply too weak for a reaching arm head ([Ewellix TLT/LIFTKIT-TM](https://www.slsbearings.com/uploads/pdf/Ewellix_LIFTKIT-TM.pdf)), and the high-accuracy servo pillars are overkill with unverified environmental ratings ([CPSM](https://www.skf.com/fr/products/motion-technologies/actuation-systems/telescopic-pillars/cpsm/index.html)). Hence a purpose-built two-stage sealed column.

**The finding that this hands to the mechanical document, because it is design-defining:** *every* COTS lifting pillar found is IP20 and rated to 40 °C or below. If a pillar is used anywhere in the lift — as a fine top stage, for instance — then **the actuator's ambient, not the greenhouse ambient, must sit inside the 10–40 °C window**, which means the mast must be a sealed, desiccant-conditioned and possibly heated column with the pillar inside it. That is a mechanical and thermal requirement, not an electrical one, and it is recorded here because this section is where it was discovered.

#### 4.10.2 Four stabiliser-leg linear actuators

The legs are what make a 4 m working height safe on tyres. 00 §3.4 specifies the behaviour: the robot stops, deploys four legs, levels the chassis to ≤ 0.5° pitch and roll against the IMU, and unloads the tyres until they carry **≤ 15 % of gross mass**. This section sizes the actuators.

**Load per leg.**

```
gross (P2)                        3,630 N
carried by the legs (>= 85 %)     3,086 N
nominal, four legs equally         772 N per leg

worst case, levelling on a cross-slope or an undulation, where two legs
carry ~70 % of the legs' share:   0.70 x 3,086 / 2 = 1,080 N
with a 1.25 dynamic factor for the levelling stroke and load transfer
during mast extension:            1,080 x 1.25     = 1,350 N per leg      [derived]
```

| Parameter | Specification | Label |
|---|---|---|
| Count | **4, one per corner**, electric, screw-driven | fixed |
| Dynamic thrust | **2,500 N** per leg (1.85× the 1,350 N worst case) | [derived] |
| Static hold | **5,000 N** per leg, mechanically through the screw | [derived] |
| Screw type | **Self-locking** trapezoidal/ACME, 4 mm lead, forward η ≈ 0.35, lead angle below the friction angle so the leg holds with **zero holding power and zero holding current** | fixed |
| Stroke | **180 mm** = 100 mm ground clearance + 60 mm levelling and uneven-ground range + 20 mm reserve | [derived] |
| Speed | **15 mm/s** → full stroke in **12 s**, inside the 12–18 s deploy/retract cycle of 00 §3.4 and the 30 s total leg cycle | [derived] |
| Screw torque | 2,500 × 0.004 ÷ (2π × 0.35) = **4.55 N·m** at full design thrust; 1,350 N → **2.46 N·m** at the nominal worst case | [derived] |
| Motor speed | 15 mm/s ÷ 4 mm = 3.75 rev/s = **225 rpm** at the screw | [derived] |
| Power at the bus | At 1,350 N: 1,350 × 0.015 ÷ 0.35 ÷ 0.80 = **72 W**. At the 2,500 N design limit: **134 W**. §10.1 carries 4 × 60 W — correct at nominal load, **low at the design corner** | [derived] |
| **Sequencing (refinement of §10.1)** | Legs are driven in **diagonal pairs**, not four at once, which bounds the leg peak to **≈ 270 W** and also gives the levelling controller a stable two-point reference. §10.1's 250 W peak is retained as the planning figure; the 270 W figure is the measured-corner case | [derived] |
| Brake | **None** — the screw is self-locking. This is the reason to accept a 35 % efficiency screw here and a 90 % ball screw on the mast: the legs stand still for minutes at a time and the mast does not | fixed |
| Feedback | Absolute single-turn on the screw + end-of-travel switches both ends + **load cell per leg** (§4.8) | fixed |
| Load-cell range and thresholds | 0–10 kN; interlock thresholds per 00 §3.4: a reading **below 400 N** on any leg means soft ground under that corner → retract, move 0.3 m, re-attempt once, then flag the station | fixed |
| Drive | 4 × FOC or four-quadrant brushed/BLDC channels, CiA 402, on the **slow group of the motion CAN-FD segment** at a 20 ms cycle (§1.3); STO; current-limited so a leg cannot drive into a hard stop at full torque | fixed |
| Ingress and chemical | **IP66** on the housing, IP67 at the foot; screw and nut in a sealed bellows; SS316L foot and pivot; downward-facing gland. Cocopeat in a leg screw is a named early-failure mode and the bellows exists for it alone | fixed (R-08, R-10) |
| Feet | 120 mm Ø swivel pads (≈ 80 kPa at 1 kN, acceptable for a stationary point), with **200 mm bog pads** available for sand | 00 §3.4 |

**Interlock, restated because it is rated and conjunctive.** Mast above 1.5 m requires, simultaneously: four leg end-position switches made, four leg load thresholds exceeded, suspension-lock proof, chassis level ≤ 0.5° on two independent inclinometers. All of that is in the hardwired channel (R-06, SF-10/SF-12/SF-13), not in ROS 2 and not in the supervisor MCU. The leg drives' own position feedback plans the motion; it does **not** satisfy the interlock.

---

### 4.11 Summary specification table

Everything in this section, in one place. Labels: **[d]** derived in this section, **[00]** from the main proposal, **[ds]** datasheet-class figure, **[e]** estimate to be closed in Phase 1, **[u]** unverified.

| Item | Quantity | Specification | Source |
|---|---|---|---|
| **Gross design mass** | — | 230 kg (P1) / **370 kg (P2, sizing basis)** | [00] |
| **Hub motor module** | 4 | Outer-rotor BLDC + **single-stage planetary 5:1 inside the hub**, sealed, no external transmission | [d] D-6 |
| Wheel continuous torque | per wheel | **60 N·m at 45–55 °C**, requiring a **≥ 75 N·m at 25 °C** datasheet rating | [d] |
| Wheel peak torque | per wheel | **110 N·m for ≤ 10 s** (set by the concrete pivot turn, not by grade) | [d] |
| Motor torque | per motor | **14 N·m continuous / 24 N·m peak**, Kt ≤ 1.34 N·m/A, 10.4 A / 17.9 A | [d] |
| Motor power class | per motor | **500 W continuous / 1.2 kW peak**, 290 rpm at 1.0 m/s | [d] |
| Winding and sealing | per motor | Class F, **120 °C design limit**, winding thermistor on the bus; **IP65 min / IP66 target** at shaft seal and gland | [00] / [u] on the as-built arch rating |
| Tyre | 4 | 13 × 5.00-6 baseline (r = 0.165 m); 15 × 6.00-6 sand option; 10 × 4.00-4 narrow-house option; non-marking, rounded shoulder, 0.35–0.55 bar | [00] |
| Wheel speed range | — | **5.8 rpm at 0.1 m/s → 57.9 rpm at 1.0 m/s** on the baseline tyre | [d] |
| **Design C<sub>rr</sub>** | — | Concrete 0.015–0.02; gravel 0.05–0.08; film **0.06–0.10**; sand **design 0.20** | [d] D-5, [e] |
| Worst-case tractive demand | — | **1,198 N total = 49.4 N·m per wheel** (sand, 10 % grade, 0.3 m/s²), 832 W at the bus | [d] |
| Friction margin at the sizing case | — | **1.36×** at µ = 0.45 | [d] |
| Torque margin at the sizing case | — | **1.21×** against the 60 N·m continuous rating | [d] |
| Gradeability achieved | — | **18.5 % on sand** torque-limited (requirement 8–10 %); 34.7 % on concrete | [d] |
| Acceleration | — | 0.3 m/s² → 1.0 m/s in 3.3 s over 1.67 m; 111 N = 4.6 N·m per wheel | [d] |
| Skid-steer geometry | — | Track 540 mm, wheelbase 800 mm, **B/L = 0.675**; r<sub>c</sub> = 0.483 m. **Recommendation to document 01: track 0.60–0.62 m, wheelbase 0.70–0.75 m** | [d], [e] |
| Pivot-turn torque | per wheel | **93.7 N·m on concrete at P2** (k = 0.5 of the Coulomb bound); 67 N·m sand; 54 N·m film | [d], k is a Phase-1 measurement |
| Pivot-turn power and yaw rate | — | 298 W at the bus at 0.35 rad/s — **a torque event, not an energy event** | [d] |
| **FOC drive** | 4 (+1 mast, +4 leg) | **≥ 60 V** absolute max, ≥ 25 A cont. / 45 A 10 s per traction channel, torque-mode primary, **≥ 1 kHz** internal torque loop, four-quadrant, **STO on every channel** | [d] / [u] on the exact traction order code's STO |
| Motion bus | 1 segment | **CAN-FD**, 1 Mbit/s arb. / 5 Mbit/s data, **2 ms** cycle, 4 hub drives + mast + supervisor; legs, BMS, inclinometers, dock at 20 ms. **35 % loaded** against a 50 % limit | [00] §1.3, [d] |
| Protocol | — | **CiA 402 object dictionary** on every axis outside a COTS arm (R-16); EtherCAT CoE is a transport swap in P3 | [ds] |
| Drive-current sum cap | — | **60 A for ≤ 2 s / 35 A continuous** across the four traction channels, against the pack's 4.0 kW-for-2 s rating | [d] |
| Traction control | — | Slip ratio held < 0.15, `TRACTION_LOSS` above 0.25 for 1 s; **torque vectoring to the loaded diagonal**; torque-slew cap tightest on film; surface-aware limits from the farm map; dig-in reverse-out at 0.1 m/s | [00] / [d] |
| **Parking brake** | 4 | Spring-applied, electrically released, **6 N·m on the motor shaft = 25 N·m at the wheel**, 1.65× the 59.6 N·m slope demand; release confirmed, periodically tested | [d], R-03 |
| Service braking | — | **Electrical on all four**; mechanical brakes are holding devices; **no regen credited in any stopping distance** | [d], R-07 |
| **Regen clamp** | 1 shared | Chopper + resistor, trigger at 54.3 V **or** on the BMS charge-limit report; **≥ 1.5 kJ per event, ≥ 150 W continuous**; resistor outside the sealed volume | [d], R-14 |
| Regen magnitude | — | 10 % downgrade **129 W**; full mast descent **678 J**; worst simultaneous event **≈ 0.5 kW for < 2 s** | [d], [e] |
| **Mast lift** | 1 | 1,200 N cont. / 1,500 N peak thrust; 25 mm × 10 mm ball screw; **2.12 N·m** screw torque; 48 V BLDC **2.5 / 7.5 N·m, 750 W, 900 rpm**; **5 N·m fail-safe brake** (SF-04); absolute multi-turn feedback; 1.75 m stroke; 0.15 m/s; ~1,500 strokes/day | [00], [d] |
| **Stabiliser legs** | 4 | **2,500 N dynamic / 5,000 N static**; self-locking 4 mm-lead screw, **zero holding power**; **180 mm** stroke at **15 mm/s = 12 s**; 4.55 N·m screw torque; 72 W nominal / 134 W at the design corner; driven in **diagonal pairs**, ≈ 270 W peak; IP66/IP67; bellows-sealed screw; 120 mm feet with 200 mm bog pads | [d] |
| Leg instrumentation | per leg | Absolute single-turn + both-end travel switches + **0–10 kN load cell**; soft-ground threshold **< 400 N** | [00], [d] |
| Stability interlock | — | Mast > 1.5 m requires 4 leg switches **and** 4 leg load thresholds **and** suspension-lock proof **and** ≤ 0.5° level on two inclinometers, **all in the hardwired channel** | [00], R-06 |
| Thermal derating policy | — | 100 °C winding → 70 % torque; 110 °C → 40 % torque + `DRIVE_THERMAL` + reduced speed; 118 °C → drive protection removes torque | [d] |

### 4.12 What this section hands to Phase 1 as open

Stated as a list, because a specification that does not name its own open items is not a specification.

| # | Open item | How it closes |
|---|---|---|
| 1 | **Rolling-resistance coefficients on the client's own floors**, per surface, per tyre pressure, at both gross masses | Instrumented drawbar-pull and coast-down tests on each surface in the pilot house; replaces every C<sub>rr</sub> in §4.1 |
| 2 | **Skid-steer yaw-resistance factor k**, and whether a pivot on concrete at P2 fits inside 110 N·m | Measured pivot and multi-point turns with per-wheel torque logging; may force the track/wheelbase change recommended in §4.4 |
| 3 | **Wheel-arch air temperature and hub winding temperature** across a full hot-season day | Thermistor logging in all four hubs; replaces the 55 °C estimate in §4.5 and confirms the 75 N·m-at-25 °C specification figure |
| 4 | **STO availability on the selected traction drive order code** | Datasheet confirmation at design freeze; fallback is a safety-rated enable-and-brake-release circuit |
| 5 | **IEC 60529 ingress test on the as-built hub module and leg actuator**, plus a damp-heat cyclic test for condensation | Accredited Indian lab, per R-08 |
| 6 | **48 V fail-safe brake selection** and the gearbox static-torque rating that §4.7 puts in the safety load path | Part-level survey and a static hold test at 10 % slope at gross mass, plus the periodic brake-test cycle of §11.3 |
| 7 | **Regen clamp energy sizing** measured at worst-case simultaneous mast descent and arm deceleration with the pack at 54.0 V and refusing charge | R-01 / R-14 bench test |
| 8 | **Absolute-encoder selection for condensing high-humidity service** (BiSS-C/SSI; inductive types are candidates and currently [u]) | Part-level survey plus a damp-heat soak with count-error logging |
| 9 | **Per-wheel energy consumption by surface**, logged at fine time granularity, to replace the §10.1 drive line with measurement | Phase-1 test T-01, following [Loukatos et al. 2024](https://mdpi.com/1996-1073/17/5/1244) |

One closing calibration against the only comparable machine with published figures. The nearest commercial greenhouse robot of this class is a **rail-borne** single-arm de-leafer at **425 kg with a 5 kWh battery**, servicing 0.75–1 ha ([Priva Kompano](https://www.priva.com/blog/horticulture/kompano-automated-leaf-cutting-robot), [field report](https://futurefarming.com/tech-in-focus/field-robots/kompano-is-fully-automated-leaf-cutting-robot-for-tomato-crops)). It is heavier than our P2 and carries less energy — because a steel wheel on a pipe rail does not pay the rolling resistance of §4.1, and because it does not carry four stabiliser legs, a mast that reaches 4 m, or the torque margin to pivot on concrete at 370 kg. **That comparison is the whole cost of the rail-free decision, expressed in drive hardware**, and it is paid knowingly: no rail to install in a client's polyhouse, every surface driveable, and one robot that can go anywhere on the farm under its own power.

## 5 Arms' electrical integration

§4 specified the four hub drives, the mast drive and the leg drives — axes we build and own. The arms are different in kind: they are **bought subsystems with their own motors, their own drives, their own firmware and, in one of the two classes below, their own certified safety functions**. This section specifies the electrical boundary between those subsystems and the robot: how they are fed, how they are inrushed and how their regenerated energy is disposed of, what they talk on, what hardwired safety signals cross the boundary in each direction, which stop category applies to which event, how they are mounted and how their umbilical survives 1.75 m of mast travel, what the EMC consequences are, and what the tool changer must pass through.

The one sentence that governs the whole section: **the arm is inside the safeguarded machine, not a peer of it.** Every rated function that involves an arm is closed by the platform safety controller of §11, and whatever rated functions the arm's own controller offers are used as a *second* layer, never as the only one.

### 5.0 The two arm classes, because the electrical design differs completely

Document 00 §4.3 recommends xArm 6-class arms for Phase 1 and a UR5e / Doosan-class arm as the Phase-2/3 tool arm, with a lighter arm on the assist mount. Those two recommendations are not variants of one interface — they are **two different electrical subsystems**, and this document treats them as such.

| | **Class A — mains-input arm with a separate control box** | **Class B — DC-input arm with an integrated controller** |
|---|---|---|
| Representative models (technical examples only) | UR5e / UR7e class ([UR5e datasheet](https://www.universal-robots.com/manuals/latest/en/datasheets/ur5e/), [e-Series comparison](https://www.universal-robots.com/manuals/EN/DataSheets/comparison_e-series_pdf_online/comparison_e-Series_en.pdf)), Doosan E0509 class ([E0509](https://www.doosanrobotics.com/en/product-solutions/product/e-series/e0509)), Kassow KR810 7-axis class ([Kassow cobot range](https://www.boschrexroth.com/en/us/c/cobots-from-kassow-robots/)) | xArm 6 class ([xArm datasheet](https://www.ufactory.cc/xarm-collaborative-robot/)), Fairino FR5 class ([Fairino product catalogue](https://fairino-doc-de.readthedocs.io/latest/_downloads/bd8a0e09a044448752c2d1bc3273832e/FAIRINO%20Product%20Catalogue.pdf)), Kinova Gen3 class ([ros2_kortex](https://github.com/Kinovarobotics/ros2_kortex)) |
| Electrical input | 110–240 V AC single phase at the control box | 48 V DC class, directly off the pack bus |
| What the robot must provide | A **48 V → 230 V pure-sine inverter** (deviation D-3, §0.2) | A fused 48 V branch and an isolation contactor |
| Rated safety functions in the arm | Yes — certified safe-limited-speed, safe axis/space limits, dual-channel safety I/O in the control box | **No rated safety functions assumed.** Treated as a non-rated actuator |
| How SF-05 (reach-envelope limiting) is closed | Arm's own safety-rated soft axis and space limits, parameterised per row, **plus** the platform interlock | **Platform only**: a mechanically fixed guard envelope plus STO of the arm's 48 V feed. Safe software limits inside a non-rated controller are not credited |
| Regen path | Internal to the control box; **cannot** reach the 48 V bus through an AC inlet | Returns to the 48 V bus and must be clamped (§5.3) |
| Comms | 1000BASE-T to the arm's own real-time channel | Ethernet TCP to the integrated controller |
| Mass at the flange end | Arm ~21 kg + control box ~12 kg [estimate — Phase 1] | Arm 12–22 kg, no separate box |

**Declared deviation from 00 §4.3 and 00 §3.6.** 00 §3.6 budgets the arms at their manufacturers' **AC-input** figures (140 W idle / 350 W typical for the tool arm, 70 W / 150 W for the assist arm). A Class A arm cannot be fed those watts directly from a 48 V pack; the inverter and its conversion loss are real and are carried at the bus in §10.1, which is why the arm pair appears there as 281 W scouting / 379 W harvest rather than 253 W / 341 W. Where a DC-input variant of a Class A control box exists, we prefer it and the inverter disappears. **The inverter of record is 1.5 kW continuous / 3.0 kW for 3 s** (§10.1); the 1.0 kVA entry in the §1.2 domain table is the single-mains-arm case, and a two-mains-arm build uses the 1.5 kW unit.

### 5.1 Power feed: from the bus, not from a convenient rail

| Feed | Source | Conductor | Protection | Worst-case current | Arithmetic |
|---|---|---|---|---|---|
| Class A arm — inverter input | 48 V motion PDB (§10.5) | 10 mm² | 40 A branch fuse (58 V family, [bolt-down fuse families](https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses.aspx)) | **16.8 A** continuous, 37 A for 3 s | 667 W box peak ÷ 0.90 inverter efficiency ÷ 45 V = 16.5 A; 1.5 kW ÷ 0.90 ÷ 45 V = 37 A at the 3 s surge rating [derived] |
| Class A arm — AC output to the box | Inverter, 230 V 50 Hz | 3-core 1.5 mm² flexible, screened | 10 A MCB + **30 mA Type B RCBO** on the AC island | 2.9 A rms | 667 W ÷ 230 V = 2.9 A [derived] |
| Class B arm — 48 V feed | 48 V motion PDB | 4 mm² | **20 A** branch fuse + dedicated isolation contactor | **9.9 A** continuous, 12 A for 1 s | 444 W peak ÷ 45 V = 9.9 A [derived] |
| Arm brake-release supply | 24 V safety rail, via the safety controller's own outputs | 1.0 mm² | Separately fused safety branch | 2 A per arm [estimate — Phase 1] | Counted inside the 100 W brake-release line of §10.5 |
| Arm control box 24 V I/O supply (Class A) | 24 V safety rail, **not** the box's internal supply | 1.0 mm² | Fused, monitored | 1 A | Using the platform's 24 V means the arm's safety inputs de-energise with the platform's safe state, not with the arm's own PSU |

**Voltage-drop check on the Class B feed, because this is the one that is easy to get wrong.** Round-trip length from the motion PDB up the mast to the arm base is 3.0 m, i.e. 6.0 m of conductor. Copper resistivity at 50 °C conductor temperature is ≈0.0207 Ω·mm²/m.

```
4 mm²  : R = 0.0207 × 6.0 / 4.0  = 0.031 Ω → drop at 9.9 A = 0.31 V = 0.69 % of 45 V
2.5 mm²: R = 0.0207 × 6.0 / 2.5  = 0.050 Ω → drop at 9.9 A = 0.49 V = 1.10 % of 45 V
```

Both clear a 2 % budget, and 2.5 mm² would be defensible on the arithmetic alone. **4 mm² is specified anyway**, for two reasons that the arithmetic does not show: the run shares a cable chain with the flex-cycle duty of §5.8, where a larger conductor has more strand cross-section to lose to fatigue before it matters; and the same harness must carry the 12 A 1 s transient without the drop pushing the arm's own under-voltage lockout at the 45 V end of the pack window.

**Why the arm feeds are on the motion PDB and not on the tools PDB.** The tools branch is fused at 15 A (§10.6) and is the branch most likely to be wet; an arm is neither. More importantly, an arm must not be able to be de-energised by a tool fault, because an arm that loses power mid-reach drops onto its brakes inside the canopy — a recoverable event, but one that costs a manual rescue, and with one robot per farm there is no second machine to cover the rescue window.

### 5.2 Inrush: three capacitive loads, three different answers

| Load | Capacitance | Prospective inrush if closed directly | Measure specified | Arithmetic |
|---|---|---|---|---|
| Class B arm's internal DC link | **1.5 mF** [estimate — Phase 1] | 54 V ÷ 20 mΩ harness = **2.7 kA**, which welds a contactor on the first close | Arm isolation contactor closes **only after** the main bus pre-charge of §10.6 has completed, through its own **10 Ω / 25 W** pre-charge resistor | τ = RC = 10 × 1.5 × 10⁻³ = **15 ms**; 95 % charged in 3τ = **45 ms**; i_peak = 54 ÷ 10 = **5.4 A**; resistor energy ½CV² = 0.5 × 1.5 × 10⁻³ × 54² = **2.19 J** per close [derived] |
| Class A control box, rectified AC input | **470 µF** at a ≈325 V rectified rail [estimate — Phase 1] | 325 V ÷ 0.5 Ω line impedance = **650 A** peak, which trips the inverter's own overload fold-back and may latch it off | **Ramped inverter output start** (output rises to 230 V over ≥1.0 s) as the primary measure; a **10 Ω series NTC** in the AC feed as the fallback if the inverter cannot ramp | With the NTC: i_peak = 325 ÷ 10 = **32.5 A**, τ = 10 × 470 × 10⁻⁶ = **4.7 ms**, energy ½CV² = 0.5 × 470 × 10⁻⁶ × 325² = **24.8 J** per close [derived] |
| Inverter's own input capacitance | 2.2 mF [estimate — Phase 1] | Covered by the bus pre-charge, since the inverter sits behind the main contactor | Included in the **10 mF total drive DC-link estimate** of §10.6, so no separate measure | The 22 Ω / 50 W bus pre-charge already sized there covers it; no second pre-charge stage |

**The rule this table encodes: nothing on this machine is hot-plugged onto a live 48 V bus.** Arm isolation contactors are sequenced by the safety controller after bus pre-charge, and the sequence is duty-limited to one close per 10 s so the pre-charge resistors see the thermal duty they were sized for. A tool changer, by contrast, *is* mated and de-mated thousands of times — which is why its power contacts get first-make-last-break geometry and a pre-charge of their own (§5.11), rather than the blanket rule applied here.

### 5.3 Regen from the arms, and why only one arm class produces any

A Class A arm dissipates its own regenerated energy inside its control box, against its own DC link and brake chopper; an AC inlet with a rectifier bridge cannot push energy back out. **For a Class A arm, no arm regen reaches the 48 V bus.** The inverter still has to tolerate a *leading* load and a sudden load step, which is a stability question rather than an energy one, and is tested as such.

A Class B arm is directly on the bus and does return energy. Worked, for the worst case: both arms decelerating a near-full payload while descending.

```
Gravitational term, one arm lowering 10 kg (arm distal mass + payload) through 0.50 m:
    E = m g h = 10 × 9.81 × 0.50                        = 49.1 J
    recoverable at ≈60 % (gearbox + motor + inverter)   = 29.4 J

Rotor-inertia term, 6 joints at 3,000 rpm = 314 rad/s, J_rotor ≈ 1.2 × 10⁻⁵ kg·m² each:
    E = 6 × ½ J ω² = 6 × 0.5 × 1.2e-5 × 314²            =  3.5 J

TCP translational term, 8 kg effective moving mass at 1.0 m/s:
    E = ½ m v²  = 0.5 × 8 × 1.0²                        =  4.0 J

Per-arm total                                            ≈ 37 J
Both arms, same event                                    ≈ 74 J   [derived]
```

**This closes against §10.6 with a large margin, and the margin is the point.** §10.6 sizes the shared regen clamp on an ≈880 J event dominated by the mast (680 J) with a 200 J allowance for simultaneous arm deceleration. The 74 J derived here sits inside that allowance with a **2.7× margin**, so the arms do not resize the clamp. They do, however, change *when* the clamp fires: the mast descent is a single long event, whereas arm decelerations are short, frequent and clustered during harvest. The clamp's **2.0 Ω, 300 W continuous, ≥20 kJ pulse** resistor is therefore sized on continuous duty as well as on single-event energy, and the clamp controller counts events per hour so that a cluster of arm decelerations with the pack hot at CCL = 0 is visible in telemetry rather than merely survived.

Two consequences carried into the build:

- **No arm drive is permitted to rely on the pack as its only regen sink.** With a hot pack refusing charge current, the bus has nowhere to put energy except the clamp, and a Class B arm whose own drives have no brake chopper would ride the bus up to its over-voltage trip and fault mid-motion. Arm drive input rating **≥60 V** is a selection criterion exactly as for the traction drives (R-02), and the clamp threshold of **55.5 V** sits below every arm drive's trip point.
- **Arm regen is not treated as energy recovery.** 74 J per event against a 640 W design point is 0.12 s of operation; counting it in the endurance budget of §10.2 would be a rounding error dressed up as a feature.

### 5.4 Comms per arm class

| Arm class / axis group | Transport | Protocol | Cycle | Where it terminates | Notes |
|---|---|---|---|---|---|
| Class A arm | Shielded Cat6A, M12 X-code at both bulkheads | Vendor real-time channel, 500 Hz class | **2 ms** | Arm control box ↔ Jetson, through the managed switch on its own VLAN | The box's internal fieldbus is the vendor's business; we do not put the arm on our motion bus |
| Class B arm | Shielded Cat6A, M12 X-code | Vendor Ethernet/TCP SDK behind one `ros2_control` hardware interface | 100–250 Hz [datasheet varies by model] | Integrated controller ↔ Jetson | The lower rate is a real constraint on force-controlled cutting and is listed as an open item |
| Tool axes behind the changer | Separate isolated CAN-FD segment through the changer pass-through | **CiA 402** | 5 ms | Tool MCU ↔ supervisor MCU (§1.3) | 2 × CAN-FD per 00 §4.6 |
| Wrist cameras | GMSL2, 2 lanes through the changer | — | 30–60 Hz | Deserialiser carrier (deviation D-2) | Deliberately not on the mast camera plane |
| Arm safety I/O | Hardwired, dual channel | None — it is not a bus | ≤20 ms | Platform safety controller (§11) | §5.5 |

**Loading check on the arm link.** A 500 Hz real-time channel exchanging ~1 kB per direction per cycle is 500 × 2 × 1,024 × 8 = **8.2 Mbit/s**, i.e. **0.82 % of a 1000BASE-T link** [derived]. Bandwidth is not the constraint; **jitter is**, and jitter on a shared switch is caused by the camera plane, not by the arm. The arm link therefore gets its own VLAN with strict-priority queuing above the GigE Vision traffic, and the arm's traffic is never bridged onto the 10 GbE camera uplink.

**Why the arms are not on the motion CAN bus, stated once.** §1.3 holds the motion segment at 35 % load with a 50 % design limit and a 2 ms cycle. Adding arm or tool traffic to it would consume that headroom for no benefit, and the research position is explicit that drive protocols which are not CiA 402 — the ODrive and moteus families, and most arm-vendor SDKs — should be confined behind a single `ros2_control` hardware interface and kept off the traction bus ([ros2_canopen](https://github.com/ros-industrial/ros2_canopen), [canopen_402_driver](https://index.ros.org/p/canopen_402_driver/)).

**EtherCAT, and why it is a migration target rather than a Phase-1 choice.** Every drive family we would consider for tool axes exposes **CoE / CiA 402** over EtherCAT as an option on the same object dictionary it exposes over CANopen — maxon EPOS4 ([communication guide](https://www.maxongroup.com/medias/sys_master/root/9567255756830/EPOS4-Communication-Guide-En.pdf)), Leadshine's networked servo line ([network servo drives](https://leadshine.com/product_two/network-14-15.html)), Delta's ASDA-B3 ([ASDA-B3 series](https://www.delta-emea.com/en-GB/products/Servo-Systems-AC-Servo-Motors-and-Drives/ASDA-B3-Series)), and the multi-protocol Roboteq families used for traction ([brushless DC controllers](https://www.roboteq.com/products/products-brushless-dc-motor-controllers)). Because **CiA 402 is the portable abstraction**, committing to its semantics now makes a Phase-3 move to EtherCAT a transport swap and not a rewrite ([ros2_canopen native integration](https://rosindustrial.org/news/2026/6/30/ros2canopen-natively-integrating-canopen-devices-into-the-ros-2-ecosystem)). We do not adopt EtherCAT in Phase 1, where a 5 ms tool cycle is sufficient and the added master-stack complexity would land on the critical path.

### 5.5 Safety I/O across the arm boundary

Every signal below is **hardwired, dual channel, de-energise-to-act**, and none of it passes through Linux, ROS 2 or the supervisor MCU (R-05).

**Platform → arm:**

| Signal | Channels | Function it serves | Arm-class behaviour |
|---|---|---|---|
| Emergency stop | 2 | SF-08, from the 4-station ring + wireless pendant | Class A: into the control box's E-stop input. Class B: drops the arm isolation contactor |
| Safeguard / protective stop | 2 | SF-01, SF-02, SF-13 | Class A: safeguard-stop input, stop category 1. Class B: contactor + brake, stop category 0 |
| Reduced-mode select (SLS 250 mm/s) | 2 | SF-06, and 00 §4.7 `TOOL_DISABLED_REDUCED_SPEED` | Class A: rated reduced-mode input. Class B: **not creditable** — the platform instead refuses arm motion entirely while a human is detected |
| Tool energy permissive | 2 | 00 §4.7 tool energy isolation, PL d Cat 3 | Both classes: two independent contactors with feedback on the hot-knife, shear, spray-pump and UV-C supplies |
| Mast / leg permissive echo | 2 | SF-12 — arm motion inhibited unless all four legs are made and loaded and the chassis is level within 0.5° | Both classes: arm motion permissive is **conjunctive** with the leg proof |
| Brake-release enable | 2 | SF-04 analogue for the arm's own joint brakes | Both classes: release supply removed by the safety chain, not by the arm's software |

**Arm → platform:**

| Signal | Channels | Used for | Class A | Class B |
|---|---|---|---|---|
| Arm stopped / not-moving proof | 2 | Transit interlock SF-10 ("arm stowed proof") | Rated safe output from the control box | **Synthesised**: dual redundant mechanical position switches at the stow pose, because a non-rated controller's "I am stopped" message is not a proof |
| SLS active confirmation | 2 | Closes the SF-06 loop | Rated safe output | Not available — hence the stricter behaviour above |
| Arm safety-controller fault | 2 | Diagnostic coverage for the PFHd calculation in §11.2 | Available | Not available; coverage comes from the platform's own contactor-feedback monitoring |
| Arm-in-envelope proof | 2 | SF-05, SF-10 | Rated safe space-limit output | Mechanical envelope switches on the fixed guard frame |

**The honest statement this table forces.** A Class B arm cannot contribute to a rated function. Every SF-05, SF-06 and SF-10 obligation involving a Class B arm is therefore carried by platform-side hardware — contactors, mechanical switches, a fixed guard envelope — and the Phase-1 machine is correspondingly less capable in a shared row, not equally capable with software compensating. This is the same conclusion the published account of taking a greenhouse harvesting robot from single units to production reaches from the other direction: certifiable safety functions and their documentation, not perception, are what sits on the critical path ([Beckhoff / Four Growers](https://www.beckhoff.com/pt-br/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)).

### 5.6 Protective stop categories, and the response-time arithmetic

Stop categories are those of **IEC 60204-1** ([scope preview](https://webstore.iec.ch/p-preview/info_iec60204-1%7Bed5.0%7Db.pdf)): category 0 is immediate removal of power, category 1 is a controlled stop followed by removal of power, category 2 is a controlled stop with power retained.

| Event | Category | Applies to | Why that category | Rated means |
|---|---|---|---|---|
| E-stop (SF-08) | **1** for arm motion, **0** for tool energy | Arm, mast, drives, tools | A category 0 on a loaded arm drops it onto its brakes inside the canopy and can tear a truss; a category 0 on a 400 °C blade or a UV-C array is the only acceptable answer | STO at the arm drives + brake-release removal; dual contactors on tool energy |
| Human detected in row (SF-01) | **2**, escalating to 1 | Arm, drives | Power retained so the arm can be commanded out of the canopy under control once the row is clear; escalates to category 1 if the detection persists past the configured window | Safeguard-stop input + SLS; brake-release removal on escalation |
| Scanner protective field broken on path (SF-02) | **1** | Drives; arm already stowed in transit | Controlled deceleration at ≤1.5 m/s², then brakes | Safety controller → STO + brakes |
| Leg or mast permissive lost during arm work (SF-12) | **2**, then mast retract | Arm, then mast | The chassis has no business moving at all in this state, so 0.5° of tilt deviation stops the arm; retract is then a controlled motion | Conjunctive permissive in the safety controller |
| Tool interlock violation (00 §4.7) | **0** | Tool energy only | A single fault must not be able to energise a hazardous tool | Two independent contactors + feedback, PL d Cat 3 |
| Arm comms loss | **1** | Arm | Detected by the arm's own watchdog and by the supervisor; the arm is not left in an unknown command state | Arm internal watchdog + heartbeat loss at the safety controller |

**Worked response time for the dominant case — a person detected while an arm is working a plant.**

```
safety scanner zone response                                     60 ms   [datasheet class]
safety controller input filter + one scan                        20 ms
output stage to the arm's safeguard input                         5 ms
arm safeguard-stop input filter                                  20 ms
arm stop execution to standstill (category 2, loaded, near full extension)
                                                                350 ms   [estimate — Phase 1]
                                                   total        455 ms
```

At the arm's unrestricted TCP speed of 1.0 m/s that is **455 mm of TCP travel** after detection; at the SLS speed of 250 mm/s it is **114 mm** [derived]. The protective field already specified in 00 §3.7 is **600 mm** at the front, sized there for vehicle braking at 1.0 m/s — and during leg-supported arm work the vehicle is stationary, so the same field covers the 455 mm arm case with a **24 % margin** and the 114 mm SLS case with a very large one. **The field does not need resizing for the arms**, which is a result worth stating explicitly because the opposite is the common outcome.

The 350 ms arm stop figure is the weak link in that chain and is the measurement that closes it: **stop-time and stop-distance measurement at worst-case payload, extension and speed, per arm class**, handed to §15. Published stop-time data for arms in this class in a near-full-extension pose with a 3.5 kg tool is **[unverified]**, and we will not design a separation distance against a number we have not measured. Until it is measured, the field stays at 600 mm and arm speed in any row that can be entered by a person stays at SLS.

**One category-0 case where stop time is not the mitigation.** A 400 °C hot knife does not cool in the 15 ms a contactor takes to drop out. Removing its energy stops the hazard from growing; it does not remove it. The hot-tool hazard is therefore closed by guarding and shrouding per 00 §4.7 — >60 °C surfaces shrouded, a hot-tool indicator, thermal sensing on the tool with auto-isolation on timeout — and the stop category is the second line, not the first.

### 5.7 Mounting: where the control box goes, and what that costs the mast

This is the single mounting decision in the section that has a real mechanical consequence, so it is stated with the arithmetic rather than as a preference.

A Class A arm's umbilical to its control box is a **vendor-supplied, fixed-length, non-flex-rated cable**. The arm is on the mast carriage and must travel 1.75 m of stroke. There are exactly two places the box can go.

| Option | Where the vendor cable sits | Mast load consequence | Verdict |
|---|---|---|---|
| **A — box on the mast carriage, beside the arm** | Static. Never flexes | Carriage load rises by the box mass | **Specified.** The vendor cable is the part we cannot re-engineer, so it is the part that must not move |
| B — box on the chassis | Flexes through the full stroke, ~1,500 strokes/day | None | **Rejected as baseline.** A non-flex-rated cable at 2 million cycles is a scheduled failure, not a risk. Retained as the fallback for a Class A arm whose box cannot be carriage-mounted, with a mandatory 6-month cable inspection and replacement interval |

**Carriage load budget for option A** [derived, against the 554 N mast drive force of 00 §3.6]:

```
arm (UR5e / Doosan E0509 class)                      21.0 kg   [estimate — Phase 1]
arm control box                                      12.0 kg   [estimate — Phase 1]
tool changer master + heaviest tool (00 §4.4, a1)     2.2 kg
flange payload (full truss)                           1.2 kg
dress pack + bulkhead plate at the carriage           2.2 kg
                                              total  38.6 kg → 379 N
mast drive force of record                                      554 N
remaining for carriage structure and acceleration               175 N  (32 %)
```

That closes, but only just, and it is **an ask into document 01's mast and carriage load case**, not a result this document can declare alone. Two riders: the box mass is an estimate and must be replaced by the datasheet figure at design freeze; and the box's CoG sits behind the mast column, which *helps* the tip-over case of 00 §3.3 by moving mass inboard — the opposite of the arm, which moves it outboard. For a Class B arm the question does not arise, which is a genuine and under-appreciated advantage of the DC-input class.

**Other mounting rules, all verifiable at build inspection:**

| # | Rule | Reason |
|---|---|---|
| A1 | Arm base plate machined flat to the arm manufacturer's mounting-surface tolerance, on a surface referenced to the same datum as the on-robot tool rack | The Berkeley open-source tool-changer study found **all 8 of its 92 docking failures were caused by arm position error**, not by changer repeatability ([CASE 2018 tool changer](https://goldberg.berkeley.edu/pubs/CASE2018-ron-tool-changer-submitted.pdf)). Referencing rack and arm to one datum makes mast and chassis compliance cancel |
| A2 | Arm base above the gutter spray line; no horizontal cable runs at the base; every connector face downward or side-facing with a drip loop (rule H2, §12.1) | The arms are the IP bottleneck of the whole machine (00 §3.7) |
| A3 | Rigid shoulder and elbow shrouds with downward drip edges; **no pressurised bellows sleeve** | 00 §4.3 rejects the sleeve on three grounds we accept: it pressurises the sleeve and not the joint cavity, 2–5 mbar is negligible against a real leak path, and it adds exactly the snag hazard a dense canopy punishes |
| A4 | Arm motion interlocked on **dew-point margin ≥2.0 K** at the arm housing, from an on-arm RH/T sensor cross-checked against the fixed network | 00 §4.3's duty-cycle mitigation for an IP54 arm. The electronics obligation is the sensor, its wiring and its place in the interlock — all specified here |
| A5 | Arm joint seals and dress-pack harnesses treated as **consumables on a 12–18 month interval**, with joint friction and backlash trended from current and torque signatures per robot-hour | 00 §4.3; the trending is a data obligation on §8 and §03, not a mechanical one |

### 5.8 Cable routing through the mast

One umbilical, one chain, one set of rules. The chain carries **everything that crosses the mast**, and the 230 V AC pair is in it only in the option-B fallback of §5.7 — in the baseline, the AC never leaves the carriage.

| Service | Cable | OD | Count |
|---|---|---|---|
| Arm 48 V feed (Class B) or inverter AC feed (Class A option B) | 4 mm² / 1.5 mm² screened, 105 °C, oil- and sunlight-resistant | 4.4 mm | 2 |
| Arm link | Shielded Cat6A, flex-rated | 7.5 mm | 1 |
| Tool CAN-FD ×2 | Shielded twisted pair, isolated at both ends | 5.0 mm | 2 |
| Safety I/O (dual channel, both directions) | 4-core 0.75 mm², screened | 6.0 mm | 1 |
| Brake-release and tool-energy permissive | 2-core 0.5 mm² | 4.0 mm | 1 |
| Wrist camera GMSL2 | Coax pair | 4.0 mm | 1 |
| Mast climate stack + leaf-clip analogue chain | Screened, separate bundle | 6.0 mm | 1 |
| Compressed air to the changer | PU tube | 6.0 mm | 1 |
| Vacuum / blower line | PU tube | 10.0 mm | 1 |

**Chain sizing, worked.**

```
Σ cross-section = (π/4) × (2×4.4² + 7.5² + 2×5.0² + 6.0² + 4.0² + 4.0² + 6.0² + 10.0²)
                = (π/4) × (38.7 + 56.3 + 50.0 + 36.0 + 16.0 + 16.0 + 36.0 + 100.0)
                = (π/4) × 349 mm²  =  274 mm²

Energy-chain fill rule, 55 % maximum for a bundle with tubes:
   required inner cross-section ≥ 274 / 0.55 = 498 mm²
Specified inner section 50 × 18 mm = 900 mm²  →  fill 30 %   [derived]
```

The 30 % fill is deliberate over-provision: it leaves room for the two spare cores of §5.12 and, more importantly, it keeps the analogue sensing bundle physically separated from the power pair inside the chain, which rule **H4** (≥100 mm separation or a grounded barrier) otherwise could not be satisfied in a chain at all. A grounded separator strip divides the chain into a power lane and a signal lane; the tubes run in the signal lane because they are not an EMC aggressor.

**Flex duty, worked.** The mast is a two-stage design with 1.75 m of stroke, so the chain travel is **0.875 m**. At ~1,500 strokes/day (rule H3, §12.1), 2 million flex cycles is reached in **2,000,000 ÷ 1,500 ÷ 365 = 3.65 years** [derived]. Every cable in the list above is therefore specified flex-rated to ≥2 million cycles with a bend radius ≥10× OD, and **chain and umbilical inspection is a preventive-maintenance item at 12-month intervals rather than a lifetime assumption**. The limiting item is the Cat6A: shielded Cat6A in a chain is a known fatigue case at the foil, and the failure is not open-circuit but a slow rise in return loss that degrades the arm link intermittently. Diagnostic coverage for it is the switch's per-port CRC error counter, trended daily, with a rising count raising a maintenance event before the link drops.

### 5.9 EMC consequences specific to the arms

§12.3 sets the machine-level EMC plan. Three items belong to the arms specifically.

| Item | Measure | Reason |
|---|---|---|
| **Isolated encoder-feedback inputs on any arm or tool drive we own** | A selection criterion, not a preference | A PWM inverter, a strobed LED driver and a moving cable chain share one machine. A non-isolated encoder input in that environment produces position noise that looks like compliance |
| **The 230 V AC island needs a neutral reference, or its RCD cannot work** | Bond the inverter's output neutral to the chassis **at the same single bond stud** as the 48 V PELV system (§1.2) | A floating inverter output is an IT system: a 30 mA RCBO on it has no return path to detect and is decorative. Bonding N at the inverter output turns the island into a TN-S island where line-to-chassis faults are detectable — and doing it at the existing stud preserves the single-point bonding rule (R-26) instead of creating a second bond |
| **Arm link shield and screen bonding** | Cat6A shield bonded at **both** ends (it is a data cable with transformer-isolated magnetics at each end); motor and inverter power screens bonded at the **drive end only** | Bonding a power screen at both ends in a single-point-bonded chassis invites the exact ground loop §1.2 isolates the measurement rails to avoid |
| **Inverter output filtering** | Common-mode choke on the inverter's AC output, inside the same shielded sub-enclosure as the inverter | A 50 Hz pure-sine inverter still switches at tens of kilohertz, and its output cable is the longest unshielded conductor on the machine in option B |
| **Immunity pass criterion for the arm link** | **Performance criterion A** — no interruption and no degradation — under the IEC 61000-6-2 levels of §12.3 | An arm link that drops a cycle under a 10 V/m field causes a protective stop mid-cut. It is classed with the safety functions and CAN, not with imaging |

### 5.10 Verification this section hands to §15

| What is measured | Why it cannot be closed on paper | Pass criterion |
|---|---|---|
| Arm stop time and stop distance, per class, at worst-case payload and extension | The 350 ms figure in §5.6 is an estimate and sets a separation distance | Measured total chain response ≤455 ms; if longer, the protective field is resized before the pilot |
| Inverter start into the Class A control box, 100 consecutive cold starts | Inrush is an estimate from an assumed bulk capacitance | No inverter fold-back, no fuse ageing, no contactor contact damage at inspection |
| Bus voltage during worst-case simultaneous mast descent and two-arm deceleration, pack at 54.0 V refusing charge | The regen case is R-14 and is still open | Bus stays below 56.5 V; clamp energy within the resistor's rating |
| Arm-link integrity under the full §12.3 immunity suite, perception stack running | Criterion A is claimed, not demonstrated | Zero protective stops, zero switch CRC errors, zero RTDE cycle misses |
| Umbilical flex endurance, 2 million cycles on a rig at 0.875 m travel | Cat6A foil fatigue is the predicted first failure | No change in return loss beyond the Cat6A limit; no conductor failure |
| Carriage load and mast duty at 38.6 kg | Box and arm masses are estimates | Within document 01's carriage load case with the stated margin |
| Safety I/O truth table across the arm boundary, 100 % of input combinations | A conjunctive permissive is only as good as its untested combination | Every combination produces the tabulated category and reaction |
| Tool-changer pass-through contact resistance, trended over 10,000 mating cycles | §5.11 | Contact resistance rise within the specified band; no intermittent CAN errors |

### 5.11 Tool-changer utility pass-through

The changer is the only connector on the machine that is designed to be disconnected thousands of times, and it carries power, signal, air and vacuum across a joint that is sometimes wet. 00 §4.6 fixes the tool rack and the 2 × CAN-FD requirement; this subsection specifies the electrical and fluid pass-through and its wear budget. The mechanical reference class is a pneumatic fail-safe changer of the **ATI QC-11 type** ([QC-11](https://ati-ia.com/Products/toolchanger/QC.aspx?ID=QC-11), [tool changer manual](https://www.ati-ia.com/app_content/Documents/9610-20-2254.pdf), [changer catalogue](https://www.ati-ia.com/Library/documents/ati_qc_cat.pdf)), with multi-media module systems of the Stäubli MPS ([model overview](https://www.staubli.com/in/en/fluid-connectors/products/end-of-arm-tooling/automatic-robotic-tool-changers/model-overview.html)) and Schunk SWS/CPS ([quick-change configurator](https://schunk.com/konfigurator-werkzeugwechsler-schnell)) classes as the alternative module ecosystems. A manually twisted quick-changer of the OnRobot type ([Quick Changer](https://onrobot.com/en/products/quick-changer), [datasheet](https://onrobot.com/storage/datasheets/quick-changers/datasheet_quick_changers_v2.0_en.pdf)) is **not** the autonomous changer — it is retained only as the tool-side interface standard for hand-swapped tools at the depot.

| Service | Contacts / ports | Rating required | Worst-case load | Arithmetic |
|---|---|---|---|---|
| **24 V tool power** | 2 contacts in parallel + 2 return | ≥9.1 A per contact after bundling derate | **11.6 A** | Two simultaneous micro-actuators 200 W + hot knife 80 W = 280 W ÷ 24 V = 11.6 A; the **simultaneity rule of two is enforced in the tool controller** (§10.1 note P8), which is what makes this closeable. 2 × 9.1 A = 18.2 A capacity, **1.57× margin** [derived] |
| **48 V tool power** (vacuum venturi solenoid, high-draw heads) | 1 + 1 | 9.1 A | 2.1 A | 100 W ÷ 48 V; large margin kept deliberately for a future head |
| **Tool CAN-FD × 2** | 2 twisted pairs + 2 shields | Signal; shield continuity across the joint | — | Two segments per 00 §4.6, isolated at both ends, so a contact-resistance fault at the changer cannot disturb traction (§1.3) |
| **Wrist camera GMSL2 × 2 lanes** | 2 coax contacts | Impedance-controlled through the joint | — | Deviation D-2 keeps these off the mast camera plane |
| **1-Wire tool identity** | 1 + shared return | Signal | — | Reads the tool EEPROM: serial, type, blade state, **last-sterilisation timestamp**, which is a biosecurity record under 00 §4.8 and not a convenience |
| **Dual-channel tool-energy isolation** | 2 + 2 | Safety; dual channel, de-energise-to-act | — | PL d Cat 3 per 00 §4.7. **Routed on contacts physically separated from the 24 V tool power contacts**, so that one flooded cavity cannot bridge a permissive onto a hazardous supply |
| **Compressed air** | 2 × M5 / 6 mm ports | Changer lock (fail-safe) + tool actuation at 0.45–1.0 MPa | — | The changer's lock holds on air loss, which is a safety requirement with a blade on the tool side |
| **Vacuum** | 1 × 10 mm port | Fruit retention | — | Venturi generator stays **on the chassis**, not on the tool, which is what holds tool a1's CoG offset at 165 mm (00 §4.4) |
| **Spare** | 2 contacts + 1 air port | — | — | §5.12 |

**Pre-charge and sequencing at the changer.** Both power services are **first-make-last-break, touch-safe**, and both are energised only *after* the latch sensor and the EEPROM read both confirm a good mate. The sequence is: mechanical latch → latch proof → dry-circuit EEPROM read → 1 s settle → 24 V and 48 V contactors close → tool-energy permissive available on operator or planner request. On any step failing, the controller raises `TOOL_CHANGE_FAULT`, parks, and **re-plans to tasks reachable with the tool currently held — it does not retry indefinitely** (§1.6, 00 §4).

**Mating-cycle wear budget, and the honest limit it exposes.**

```
tool changes per day, under the batching rule of 00 §4.6             ≤24
                                      per year (365 working days)  8,760
Specified electrical-module contact life                          ≥50,000 cycles  →  5.7 years
Contact life of a 5,000-cycle class interface                                    →  0.57 years
```

Two things follow. First, **a 5,000-mating-cycle interface is not acceptable here**, which excludes several otherwise attractive quick-change products from the autonomous role regardless of their other merits. Second, and more consequential for the operating concept: the ≤24/day figure depends entirely on 00 §4.6's rule that tools are **batched by task across a row-block**. If de-leafing and harvesting were interleaved per plant, the change count would run into the hundreds per day and **the changer's electrical contacts would become the life-limiting component of the entire machine** — ahead of the pack, the tyres and the arm seals. The batching rule is therefore an electrical requirement as well as a throughput one, and it is stated here so that it is not quietly relaxed later.

**Survivability at the joint.** The changer has no published IP rating in this product class, so sealing is a design deliverable: a boot over the coupling, a dock face angled ≥15° so sap and condensate drain, and **a dry-air blow-down of the master face before every coupling** — 0.5 s at ≈200 L/min free air is **1.7 L per change**, i.e. **≈41 L/day** at 24 changes, which is negligible against the on-board air system's delivery and is budgeted inside the tool line P8 of §10.1 [derived]. Contact metallurgy follows §12.2: **self-wiping silver-graphite with a scheduled contact-resistance check**, because silver and copper contacts sulphide in sulphur-vapourising houses, and the whole joint sits in the splash zone ([connectors in harsh applications](https://te.com/en/industries/commercial-industrial-vehicles/insights/connectors-in-harsh-applications.html)).

**Capture tolerance is an electrical requirement too.** A changer that tolerates up to ~1.5 mm of plate separation while locking is what makes autonomous changing work on a compliant mast carriage; the contacts must therefore tolerate the same misalignment without scraping, which is why they are specified as sprung pin-to-pad rather than pin-to-socket, and why the lead-in is conical with a ≥2 mm capture radius.

### 5.12 Spares, and the open items this section hands to Phase 1

**Spare capacity, specified rather than hoped for:** 2 spare contacts and 1 spare air port at the changer; 2 spare cores and one spare tube position in the mast umbilical (the 30 % chain fill of §5.8 is sized for them); one spare 20 A branch position on the motion PDB; two spare dual-channel safe inputs and two spare safe outputs on the safety controller, reserved for the second arm of a P2 upgrade so that adding it is a harness change and not a safety-configuration redesign.

| # | Open item | Why it is open | How it closes |
|---|---|---|---|
| 5-a | Arm stop time and distance at worst-case payload and extension, per class | Not published in this arm class **[unverified]** | Measurement, §5.10 row 1. Until then: 600 mm field, SLS in any enterable row |
| 5-b | Class A control box mass and its exact mounting footprint on the carriage | Box mass is an **[estimate — Phase 1]** and sets 32 % of the mast margin | Datasheet at design freeze + document 01's carriage load case |
| 5-c | Whether a **DC-input control box variant** exists for the selected Class A arm | Would delete the inverter, deviation D-3, the AC island, its RCBO and ~10 % of the arm energy | Engineering enquiry at design freeze; the 48 V branch is pre-provisioned either way |
| 5-d | Class B arm command rate — whether 100–250 Hz is sufficient for force-controlled peduncle cutting | Datasheets vary by model and the task is force-limited, not position-limited | Phase-1 cutting trials with logged force and command latency |
| 5-e | Arm-side rated safety function availability for any IP65-or-better arm in this class | Only one arm in the class is verified above IP54, and its ROS 2 driver maturity is **[unverified]** | Phase-1 bench evaluation, against the §5.5 signal list as the acceptance criterion |
| 5-f | Changer electrical-module contact life at the specified ≥50,000 cycles under disinfectant exposure | Catalogue cycle life is quoted dry and clean | 10,000-cycle trended contact-resistance rig with periodic disinfectant wetting, §5.10 row 8 |
| 5-g | Inverter behaviour into a leading, stepping load | A control box is a capacitive input load with a 350 W step | 100-start test plus load-step test, §5.10 row 2 |

---

## 6 Cameras & imaging per role

This section specifies every camera on the robot, what each one must resolve, how it is connected, how it is lit, and how it survives a condensing polyhouse. Mechanical mounting, the mast and the Z-lift are in document 01; compute and the GMSL/PoE capture hardware are in §3; power is in §10; the trigger and strobe electronics are in §11; the BOM is in §13; the verification rows are in §15.

The governing numbers — plant-wall height 0.3–4.0 m, path width 0.75–0.90 m clear at the narrowest point, mast standoff 0.55–0.70 m on a 1.6 m path pitch, in-row imaging speed 0.2–0.4 m/s, transit 0.8–1.0 m/s, gross mass 230 kg (scouting) / 370 kg (two-arm work), 15–45 °C and 40–95 %RH with condensation — are taken from the main proposal §3.1, §3.3 and §5.0–§5.1 and are not re-derived here. Where this section deviates from the main proposal, the deviation is stated in one line at the point it occurs.

Three design decisions dominate everything below, and they are hardware decisions rather than AI decisions:

1. **Resolution requirements are derived backwards from the smallest feature each task must see**, and are then checked against the optics. Four of the eleven imaging tasks in §6.1 cannot be served from the mast at any sensible focal length; they are arm- or Z-lift-positioned sampled measurements with a stated cycle-time penalty.
2. **Narrowband strobe plus a matched bandpass filter**, not brute-force broadband light. The arithmetic in §6.6 shows why: beating full in-polyhouse broadband ambient at 0.6 m is not physically available at any plausible electrical input, while beating it inside a 30 nm window is straightforward. Every perception camera is global shutter and hardware-triggered.
3. **Three interface planes with one rule each** — GMSL2 for the moving, safety-adjacent and vibration-exposed links, GigE Vision with PoE for the mast stack where deterministic triggered capture and manufacturer-independent control matter, and USB3 only for the two wrist close-range cameras, with the mitigation block in §6.2 making that choice honest rather than convenient.

### 6.1 What each imaging role must resolve

Resolution is stated as ground sample distance (GSD) at the working standoff, and derived from the minimum feature the downstream model in document 03 has to detect. The rule of thumb applied throughout is that a feature needs **3–5 px across its smallest dimension** to be segmented reliably by a convolutional or transformer backbone, and 8–10 px across to be classified by type.

| # | Role | Smallest feature of interest | Required GSD | Working standoff | Served by | Honest limit |
|---|---|---|---|---|---|---|
| I1 | Navigation: free space, people, structure, floor plane | 50 mm obstacle | 15–25 mm/px | 0.3–8 m | Nav depth camera + 3D LiDAR (§7) | Thin wires and strings are below LiDAR angular resolution at range; handled by the row-following camera, not the LiDAR |
| I2 | Row following: plant-row line, gutter leg, support wire | 3 mm wire at 1.5 m | 2–3 mm/px | 0.5–3 m | Forward canopy RGB-D | Wire detection degrades badly against a bright film background; the gutter leg is the robust feature and is the primary cue |
| I3 | Canopy structure, plant separation, head detection | 20 mm stem/head | 1–3 mm/px | 0.3–3.9 m | Mast RGB stack (4× margin) | Occlusion, not resolution, is the binding limit |
| I4 | Truss/fruit counting, size class, colour break | 8 mm colour-break patch | 0.5–1.0 mm/px | 0.55–0.70 m | Mast RGB stack | Fruit behind two leaf layers is not counted by any camera; §6.9 states the occlusion correction as a model property, not an optical one |
| I5 | Established lesion detection (powdery mildew colony, late-blight patch >3 mm) | 3 mm colony | 0.3–0.5 mm/px | 0.55–0.70 m | Mast RGB stack, at its edge | Marginal: 3 mm at 0.35 mm/px is 8.6 px. Detection yes, species discrimination no |
| I6 | Early lesion / sporulation onset (<1.5 mm) | 1.5 mm | 0.08–0.15 mm/px | 0.60 m | **Not the mast.** Z-lift close-up camera, 25 mm lens | Sampled subset only; 8–12 s per capture |
| I7 | Insect adults, nymphs, pupae on leaf underside | 0.3 mm whitefly pupa | 0.03–0.05 mm/px | 35–45 mm | **Wrist macro head only** | Mite eggs (~0.12 mm, translucent) and thrips eggs (in tissue) are not imaged by anything and are not claimed |
| I8 | Cut-point and grasp pose (peduncle, pedicel, petiole) | 4 mm peduncle, ±3 mm pose | 0.2–0.4 mm/px, depth ≤5 mm at 0.15 m | 0.07–0.50 m | Wrist RGB-D + wrist RGB | Depth, not lateral resolution, is the binding term — see R14 in §6.2 |
| I9 | Leaf temperature, leaf-to-air ΔT | 40 mm leaflet, ≥20 px across | ≤2.0 mm/px | 0.60 m | Radiometric thermal core | Radiometric accuracy, not GSD, is the limit; §6.4 carries the uncertainty budget |
| I10 | Canopy spectral indices (NDVI/NDRE/PRI, chlorophyll and N proxies) | leaf-patch scale | 1.5–3.0 mm/px per band | 0.60 m | Snapshot multispectral mosaic | Per-band GSD is 4× the native pixel on a 4×4 mosaic; see arithmetic in §6.4 |
| I11 | Pre-symptomatic stress (steady-state fluorescence ratio) | leaf-patch scale | 0.5–1.0 mm/px | 30–50 mm, shrouded | UV/fluorescence tool head | Dim signal; works only with ambient mechanically excluded. Relative index, not ChlF kinetics |

**Two consequences worth stating plainly.** First, the mast is a structure, load, colour and gross-symptom instrument and nothing finer; roles I6, I7, I8 and I11 are arm- or Z-lift-positioned and each carries a cycle-time penalty that is charged against the work-pass budget in the main proposal §5.0, not hidden. Second, role I5 sits at the edge of the mast's capability by arithmetic, so the acceptance criterion for it in §15 is a measured detection rate on the client's own crop at the client's own standoff, not an inherited benchmark.

### 6.2 Tier A — in-hand / close-range RGB-D (roles I7, I8)

Working distance 0.07–0.50 m, mounted on the wrist of each arm, inside the sealed housing specified in document 01. This is the only tier where the catalogue genuinely constrains the design: the set of depth cameras whose *ideal* range starts below 0.10 m is very small.

| Option | Verified specs | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **RealSense D405** | Depth FOV 87°×58°; up to 1280×720 at up to 90 fps; **ideal range 7–50 cm**; global shutter; no IMU; USB 2/3.1; no IP rating ([RealSense comparison](https://realsenseai.com/compare-depth-cameras/)) | The only catalogue unit whose ideal range matches gripper work; the de-facto in-hand camera in fruit-picking research | No IMU, no sealing, USB-only; shared short baseline makes it weak beyond 0.6 m | **Chosen** for the wrist, in a sealed housing with the USB mitigation below |
| **Orbbec Gemini 336** | Stereo, 850 nm, **IR-pass filter**; depth 0.10–20 m, optimal 0.26–3 m; 1280×800 at 6/15/30 fps; FOV 90°×65°; 50 mm baseline; relative accuracy ≤1.5 % at 2 m; on-ASIC depth; IP5X; 99 g ([Gemini 336](https://orbbec.com/?p=26597)) | The IR-pass filter is the single most relevant feature for a polyhouse: it rejects the visible band, so glare off wet leaves and poly film stops corrupting the stereo match. Depth computed on the camera ASIC loads the Jetson with nothing | Optimal range starts at 0.26 m — too far for the tightest gripper work; IP5X is dust-protected only, not condensation-protected | **Chosen as the second wrist camera** (wider approach view) |
| Luxonis OAK-D SR | 20 mm baseline; 2× global-shutter colour; ideal 10 cm–1 m, MinZ 5 cm at 480p; DFOV 89.5°; BMI270 IMU; **no dot projector, no IR**; −20…+50 °C on full VPU load ([OAK-D SR](https://docs.luxonis.com/hardware/products/OAK-D%20SR.md)) | Shortest minimum range in the catalogue; colour global shutter is rare and useful under strobe; on-camera inference offloads the Jetson | No active projector, so it fails on ripe capsicum skin, wet leaf and white stem — exactly our surfaces — unless we add projected texture | Viable only paired with our own pattern strobe; held as the fallback |
| RealSense D435if | 87°×58°, 0.3–3 m, global shutter, IMU **and IR-pass filter**, USB-C ([RealSense comparison](https://realsenseai.com/compare-depth-cameras/)) | The greenhouse-appropriate D435 variant; mature driver support | 0.3 m minimum is outside the grasp envelope | Fallback for the arm approach view |

**R14 is open, and we say so.** R14 requires ≤5 mm depth error at 0.15 m and ≤8 mm at 0.30 m. No chosen camera has a manufacturer-stated figure at those distances: the D405's accuracy is quoted as a percentage of range over its ideal band, and the Gemini's ≤1.5 % relative figure is specified at 2 m with a 90 % ROI, which does not transfer to 0.15 m. A verification row is therefore carried in §15: a machine-vision calibration target and a gauge-block fixture at 0.10/0.15/0.20/0.30 m, 100 captures each, reporting bias, 1σ and the worst-case plane-fit residual, under both ambient and strobed illumination. **R14 is re-set from that measurement, or the tooling changes** — specifically, the peduncle cut primitive gains a tactile confirmation step so that the depth camera only has to deliver approach guidance, with final registration from the force/torque channel. That fallback is designed in from Phase 1 rather than adopted after a measurement disappoints.

**The USB3 contradiction, resolved rather than restated.** The wrist close-range camera carries the peduncle cut-point primitive, which is the productivity-critical function of the whole work pass. It is also USB-only. We therefore do **not** claim that nothing productivity-critical runs on USB. We claim the opposite and engineer for it:

| Mitigation | Specification |
|---|---|
| Cable run | ≤1.2 m from camera to a powered industrial hub mounted at the arm base, inside the arm's own cable track; no USB crosses the mast cable loop |
| Connector | Locking (screw or latching) USB-C at both ends; strain relief at the wrist entry; service loop at every joint of the arm's dress pack |
| Hub | Industrial hub with per-port current limiting and a software-controlled port power cycle on the same 12 V SELV rail as the compute domain (§1.1) |
| Watchdog | Driver-level frame-timeout watchdog at 500 ms; on timeout, port power cycle, re-enumeration, and a `WRIST_CAM_LOST` event |
| Degraded mode | Arm completes the current motion to a safe retract, abandons the intervention, marks the plant `intervention_deferred`, and continues the pass on the other arm. **A camera loss is never a safety event** — the protective stop in §7.8 and §11 is independent of every perception camera |
| Migration | The Gemini 336 approach camera has a GMSL-capable sibling in the same series; if Phase 1 logging shows a wrist-camera mean time between re-enumerations below 40 h, the approach view moves to GMSL and the D405 becomes grasp-only |

Mean time between USB re-enumerations is logged from the first prototype and is an explicit Phase 1 gate in §15, so the decision above is taken on data rather than on preference.

### 6.3 Tier B — canopy and navigation RGB-D (roles I1, I2, I3 geometry)

Three of these on the robot: two on the mast head looking at the plant wall and along the row, one low on the chassis front for row-following and floor-plane work. Working range 0.17–6 m. This is where GMSL2 earns its place: the mast head moves through 1.75 m of travel hundreds of times a day, and a USB run up a moving mast is a well-known cause of intermittent camera dropout on mobile machines.

| Option | Verified specs | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **Orbbec Gemini 335Lg** | **GMSL2/FAKRA + USB3** on one body, UVC-compliant; depth 0.17–20 m (ideal 0.25–6 m); depth/IR 1280×800 at 30 fps, 848×480 at 60 fps; RGB 1280×800 at 60 fps; depth FOV 90°×65° at 2 m; **95 mm baseline**; **IP65**; global shutter; built-in IMU; up to 6 Gbit/s and **15 m cable** against 3 m on USB; sync up to 8 units; −10…50 °C at 15 fps, −10…**45 °C** at 30/60 fps; on-ASIC depth; pre-integrated with AGX Orin and Thor with Isaac ROS support ([Gemini 335Lg](https://orbbec.com/products/stereo-vision-camera/gemini-335lg)) | Everything this tier needs in one part number: GMSL2, IP65, 95 mm baseline for 6 m reach, global shutter, on-ASIC depth so the Jetson pays nothing, 8-unit hardware sync, and the same sensor on USB for bench work so bench code and robot code are identical | **The 45 °C ceiling at 30/60 fps is the real constraint**, against a 42–50 °C canopy-top envelope. Mitigation in §6.7 is mandatory, not optional. Relative accuracy of ≤1.5 % class is ~±90 mm at 6 m — fine for navigation, useless for cut-points | **Chosen, 3 off** |
| **Stereolabs ZED X Mini** | GMSL2 (FAKRA Z) with power over coax, up to 15 m; global shutter; 2×1920×1200 at 60 fps; 50 mm baseline, 93.6 mm long body; **polarizer option**; 400 Hz 16-bit IMU; **IP67**; **−20…+55 °C**; requires a **proprietary capture card** on the Jetson ([ZED X](https://www.stereolabs.com/products/zed-x)) | Best temperature headroom in the comparison and IP67; the polarizer option is genuinely valuable against specular glare from condensation and poly film; mature positional-tracking stack | **Passive stereo** — depth quality depends entirely on scene texture, and repeating leaf/stem texture is a classic failure mode. SDK depth is GPU-resident and competes directly with the detection nets (§3.1.1 budgets it at ~33 % GPU). **Its proprietary capture card and a generic 8-channel deserialiser board cannot both occupy one carrier expansion slot** | **Not chosen as baseline.** See the interface resolution below |
| RealSense D457 / D456 | 87°×58°, up to 1280×720 at 90 fps, ideal 0.6–6 m, global shutter, IMU, **GMSL/FAKRA (D457) or USB3 (D456)**, IP65 ([RealSense comparison](https://realsenseai.com/compare-depth-cameras/)) | The GMSL, IP65 RealSense; drop-in for existing librealsense code | Lower depth resolution; still needs a deserialiser carrier | Fallback |
| Luxonis OAK 4 D Pro | Qualcomm QCS8550, up to 52 TOPS on-camera; 48 MP IMX586 colour (**rolling shutter**) + OV9282 global-shutter stereo pair; Himax dot projector, 8208 dots at 940 nm; depth 0.7–12 m; 2.5 Gbit/s M12 Ethernet with PoE; 9-axis IMU; **IP67**; −20…+50 °C; 674 g, 145 mm long; 10–15 W average, 25 W peak ([OAK 4 D Pro](https://docs.luxonis.com/hardware/products/OAK%204%20D%20Pro)) | 52 TOPS on the camera is architecturally interesting: detection and segmentation can run per-camera and only results plus crops cross to the Jetson, which is the cleanest route out of AGX Orin saturation. PoE + M12 + IP67 is the most robot-friendly physical layer in the table | New product line, so driver and tooling maturity is unproven for a Phase 1 delivery. 674 g and 145 mm is too heavy and too long for a wrist. 25 W each is real against the §10 budget. 0.7 m minimum depth. The 48 MP colour sensor is **rolling shutter**, which disqualifies it from strobed capture | **Evaluate in P2** as a mast perception node; not a P1 pick |

**Interface resolution (this closes a real conflict).** The navigation stereo cannot sit on the shared 8-channel deserialiser board *and* bring its own proprietary capture card into the same single expansion slot. Two admissible configurations, and we choose the first:

- **Chosen:** all three Tier-B cameras are Gemini 335Lg on GMSL2, landing on **one** generic 8-channel deserialiser board ([Rogue-RX class carrier, JCB002-class 8× GMSL board](https://connecttech.com/ftp/pdf/AGX203_Rogue-RX_SpecSheet.pdf)). One carrier slot, one driver family, one Isaac ROS integration. Visual-inertial odometry comes from the forward Gemini's global-shutter pair plus its built-in IMU, cross-checked against the chassis IMU (§7.3), not from a proprietary tracking SDK.
- **Fallback, only if the P1 bake-off shows passive-stereo tracking materially better in our rows:** the ZED X Mini goes on its own capture card and the generic board carries the remaining cameras — which requires a carrier with **two** usable expansion slots and the MIPI lane budget for both. That is a carrier-selection criterion in §3, not an afterthought.

**CSI channel budget, stated against the limit.** AGX Orin supports **16 virtual channels with ISP and 24 without**, 16 D-PHY v2.1 lanes, and only **6 cameras directly on CSI without an aggregator**; 8 cameras per MAX96712-class deserialiser is the standard configuration ([Basler GMSL on NVIDIA](https://www.baslerweb.com/en-in/portfolios/embedded-vision/nvidia/), [Rogue-RX](https://connecttech.com/ftp/pdf/AGX203_Rogue-RX_SpecSheet.pdf)).

| GMSL device | Links | Virtual channels |
|---|---|---|
| Canopy RGB-D, mast head, plant-wall facing | 1 | 2 (depth/IR + RGB) |
| Canopy RGB-D, mast head, along-row | 1 | 2 |
| Forward RGB-D, chassis, row-following + VIO | 1 | 2 |
| Marker camera (AprilTag/QR, global shutter mono) | 1 | 1 |
| Downward surface-classification camera | 1 | 1 |
| Arm approach cameras ×2 (GMSL migration path, §6.2) | 2 | 2 |
| **Total** | **7 of 8 links** | **10 of 16 VCs** |

One spare link and six spare virtual channels. That is the margin that makes the §6.2 USB-to-GMSL migration a configuration change rather than a redesign.

### 6.4 Tier C — the mast plant-wall stack

The mast must present a 0.3–4.0 m plant wall to four distinct instruments at a standoff fixed by path width at 0.55–0.70 m. Each instrument has its own optical arithmetic and they do not come out the same, which is the whole point of this subsection.

#### 6.4.1 High-resolution RGB — four cameras, derived not assumed

The main proposal §5.1.1 derives the configuration and this section adopts it unchanged: **four 12.3 MP (4096×3000, 3.45 µm, 1.1" format) global-shutter cameras with 6 mm lenses at 0.60 m standoff**, each covering 1.04 m of vertical field at **0.35 mm/px**, together spanning 0.30–3.85 m with 15 % overlap, depth of field metre-scale at f/8. The alternatives in that table (5 MP at 12/8/6 mm, needing 12/8/6 cameras) are rejected on camera count; the 0.35 m narrow-path case (0.15 mm/px, 9 cameras, ~0.4 m DOF) is retained as the configuration for houses with 0.8 m path pitch.

| Camera family | Verified relevance | Why it suits this slot |
|---|---|---|
| **Basler ace 2** | Offered with **GigE, 5GigE, CoaXPress, USB 3.0 or GMSL2** in a 29×29 mm body, optional **IP65/67**, sensors to 25 MP, global and rolling shutter, and **UV and SWIR sensor variants**; GMSL variants give up to 6 Gbit/s while **preserving GenICam** ([ace 2](https://www.baslerweb.com/en-us/cameras/ace2/), [GMSL cameras](https://www.baslerweb.com/en-us/cameras/gmsl/)) | One mechanical and software family spans the visible stack, the UV-fluorescence tool and a future SWIR option, on whichever interface each slot needs, with one GenICam control model for all of them. For a team maintaining this machine across several states, interface uniformity is worth more than best-of-breed per slot |
| Blackfly S / Alvium **C** GigE class (named in the main proposal §5.1.2) | 12.3 MP global shutter, GigE Vision + PoE, hardware trigger input | Equivalent and interchangeable at the GenICam layer; retained as the reference class in the main proposal |
| Lucid Triton, Teledyne FLIR Oryx | **Unverified** — specifications not retrieved | Credible PoE/IP67 GigE Vision options; no figure from either is quoted anywhere in this document |

**Why GenICam and a hardware trigger input are non-negotiable for this slot.** The mast stack must capture *simultaneously, deterministically and strobe-synchronised*, with a manufacturer-independent control model so that exposure, gain, trigger delay and black level are set identically on four bodies and reproducibly across a three-year dataset. GigE Vision and GenICam give that; depth-camera SDKs do not. The four cameras additionally share one hardware trigger line from the strobe controller, giving intra-stack simultaneity below 1 µs independently of PTP (main proposal §5.1.10).

#### 6.4.2 Radiometric thermal (role I9)

| Option | Verified specs | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **Teledyne FLIR Boson+** | **640×512** or 320×256, 12 µm pitch; **NETD ≤20 mK**; 60 Hz (30 Hz selectable); HFOV options ~4°–95°; **selectable USB, CMOS or MIPI CSI-2 interfaces**; from **500 mW**; **7.5 g, <4.9 cm³**; radiometry available on **selected lens/model configurations**; **−40…+80 °C**; export classification EAR 6A003.b.4.a ([Boson+](https://oem.flir.com/en-au/products/boson-plus/), [Boson family](https://oem.flir.com/boson-family/)) | 640×512 at ≤20 mK resolves individual leaflets and ΔT gradients; MIPI CSI-2 goes straight into a Jetson module without a USB hop; the 80 °C rating is the only one in this table that is comfortable in a closed Indian polyhouse; 7.5 g means the same core can ride an arm | **The radiometric variant must be specified explicitly** — radiometry is configuration-dependent, and a non-radiometric core gives pretty pictures and no temperatures. The export classification means an import licence and a correspondingly long administrative path, which is a schedule input, not a detail | **Chosen for the mast**, radiometric configuration, with an unrestricted 640 core carried as the licence-free alternative with lower SDK maturity as the trade-off |
| **FLIR Lepton 3.5** | **160×120**, 12 µm pitch, LWIR 8–14 µm; **calibrated radiometric output across the full 19,200-pixel array**; scene range to +400 °C; 95° and 57° FOV variants ([Lepton](https://oem.flir.com/lepton)) | Tiny, radiometric per pixel, very large driver base | 160×120 is the hard limit: at any useful standoff a leaflet is a handful of pixels, so this gives canopy-average temperature, not leaf temperature. One published study measured ~1 °C of accuracy degradation beyond 1.8 m standoff ([Lepton standoff study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7762989)) | **Chosen for the wrist thermal view** and for fixed low-rate nodes |
| **Optris Xi 410 / 410 LT** | 384×240, 17 µm, 8–14 µm, **25 Hz over Ethernet**, distance-to-spot to 390:1, **motor focus**, radiometric recording, **IP67**, 5–30 V DC, air-purge and outdoor housings available ([Xi 410 LT](https://optris.com/us/products/thermal-cameras/compact-line/xi-410-lt/)) | IP67 plus an air-purge housing ecosystem is exactly what a 95 %RH condensing house needs, and motor focus is valuable across a 0.3–4.0 m working range. Runs standalone with its own alarms | 384×240 is mid-tier; Ethernet but **not GigE Vision/GenICam**, so it does not slot into the uniform pipeline; the very wide measuring range means the sensor is optimised far from the 10–50 °C band we care about — **the low-range NETD and accuracy in the 10–50 °C window must be confirmed before it is specified** | **Chosen for fixed per-bay thermal nodes** (§8/§9), not for the mast |
| FLIR A50/A70; InfiRay, HIKMICRO, Topdon modules | **Unverified** — no manufacturer specification page retrieved | A50/A70 would be the GenICam-friendlier fixed radiometric option; LWIR OEM modules from other makers are not export-controlled the same way, which is a genuine architectural argument | Radiometric calibration quality and long-term drift are the known weak points of the OEM-module class and **must be bench-verified against a reference blackbody** before being designed in | **Verify before any figure is quoted** |

**Thermal field-of-view arithmetic, which changes how thermal is used.** For a 640×512 core with 12 µm pixels, focal length follows from the lens HFOV as `f = 640 × 12 µm / (2 tan(HFOV/2))`:

| Lens HFOV | Focal length | Field at 0.60 m (H × V) | GSD at 0.60 m | Pixels across a 40 mm leaflet | Tiles to cover 3.7 m |
|---|---|---|---|---|---|
| 24° | 18.1 mm | 0.255 × 0.204 m | **0.40 mm/px** | 100 | 18 |
| 34° | 12.6 mm | 0.366 × 0.293 m | 0.58 mm/px | 69 | 13 |
| 50° | 8.2 mm | 0.560 × 0.448 m | 0.88 mm/px | 45 | 9 |
| 95° | 3.5 mm | 1.31 × 1.05 m | **2.07 mm/px** | 19 | 4 |

**Deviation from the main proposal, stated once:** §5.1.2 lists a 24° thermal core in the mast stack. At 0.60 m that core sees 0.26 × 0.20 m, so it cannot be a whole-wall channel; **thermal is a sampled measurement taken from the Z-lift at 3–4 stations per plant station**, and we specify the 34° lens as the compromise (0.58 mm/px, 69 px across a leaflet, 13 tiles for a full wall — so full-wall thermal is reserved for reference plants). A four-core whole-wall thermal stack with 95° optics (2.07 mm/px, 19 px per leaflet) remains a Phase 2 option, and the trade is in cycle time rather than pixels: it removes 3–4 Z-lift moves per station in exchange for mixed-pixel error on leaf edges.

**The design rule that makes thermal decision-grade.** Uncorrected thermal-IR leaf measurement has historically been accurate only to about 2 °C because of emissivity and background-radiation corrections; a dual-reference method reached **±0.23 °C** on surface temperature and ±0.25 °C on leaf-to-air difference ([dual-reference method](https://pmc.ncbi.nlm.nih.gov/articles/PMC6476550)), and in an aerial study temperature-controlled reference panels cut error from **9.29 °C to 1.68 °C** ([reference-panel study](https://pmc.ncbi.nlm.nih.gov/articles/PMC7308974)). Therefore: **every thermal frame on this machine contains a temperature-controlled in-frame reference emitter**, and the BOM carries **one emitter per thermal channel** (mast core, plus one per wrist array) rather than one per machine.

**Uncertainty budget, and the requirement it breaks.** The main proposal §5.1.5 is the budget of record and it closes at **±0.75–0.80 °C (1σ) absolute leaf temperature**, **±0.25–0.30 °C** for a day-over-day trend on the same plant and pose, and **±0.80 °C absolute / ±0.30 °C trend** for leaf-to-air ΔT. The dominant terms are leaf emissivity uncertainty (0.40 °C), reflected long-wave radiation from glazing and structure (0.40 °C), leaf-angle and directional emissivity (0.35 °C) and residual detector drift after the in-frame emitter (0.30 °C) — none of which an in-frame reference removes, because it corrects the detector and nothing else. **Consequence for R15:** a requirement of ≤±0.5 °C combined uncertainty on *absolute* ΔT does not close and should be restated as **≤±0.3 °C on the day-over-day ΔT trend, same plant and pose, with absolute ΔT reported at ±0.8 °C**. That is the honest form of the requirement, it is still agronomically useful because stress decisions are made on trends against measured VPD and PAR, and it is what §15 tests.

#### 6.4.3 Multispectral (role I10)

| Option | Verified specs | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **IMEC snapshot mosaic sensors** (the technology inside the Ximea, Photonfocus and Cubert snapshot units) | 3×3, 4×4 and 5×5 Fabry-Pérot thin-film mosaics on VIS/NIR and SWIR detectors; **2048×1088 native (VIS/NIR)** downsampled to **9/16/25 bands**; post-acquisition super-resolution; compact USB-3 cameras, **27 g** VNIR without lens; **up to 120 cubes/s**; IMEC cites plant-disease detection with good discrimination in the VNIR range ([IMEC SNm4x4](https://www.imec-int.com/drupal/sites/default/files/inline-files/SNm4x4%20snapshot%20hyperspectral%20imaging%20sensor_0.pdf)) | **Snapshot means no scan motion and no stabilised platform** — the only sane architecture from a paused mast or a moving arm. 120 cubes/s means a cube is grabbed inside a single strobe pulse | 9–25 bands is coarse against 100+, though adequate for the red-edge, PRI and water-band indices we actually use. **Mosaic demosaicing produces band-to-band spatial misregistration on anything moving** — a leaf fluttering under a circulation fan smears bands, which is why this instrument fires only in the paused-mast window | **Chosen architecture** |
| **Ximea xiSpec (SNm4x4)** | 5.5 µm pixels on a 2048 × 1088 array, 8 or 10 bit, C-mount (16/25/35/50 mm), **USB 3.0 + GPIO**, **1.6 W**, 26×26×31 mm, **32 g** without optics; kits include blocking filters and a reflectance tile ([XIMEA SNm4x4](https://www.imec-int.com/drupal/sites/default/files/inline-files/XIMEA%20SNm4x4%20VIS%20range%20snapshot%20hyperspectral%20imaging%20camera_0.pdf)) | Smallest credible multispectral body; **GPIO gives a hardware trigger**, so it synchronises to our strobe like every other camera; 1.6 W is nothing against §10 | USB 3.0 only, so it needs a short run to the mast-head node (§6.5); 8–10 bit limits dynamic range under mixed sun and shade, which is another argument for strobe dominance | **Chosen for the mast multispectral slot** |
| Photonfocus SNm5x5 NIR | IMEC 5×5 mosaic, NIR range, snapshot ([Photonfocus SNm5x5](https://www.imec-int.com/drupal/sites/default/files/inline-files/Photonfocus%20SNm5x5%20NIR%20range%20snapshot%20hyperspectral%20imaging%20camera_0.pdf)) | Extends into the NIR where water-content and early-necrosis signals live | Same misregistration caveat; exact specifications unverified | Evaluate in P2 |
| Silios CMS | Snapshot pixelated filter array: **8 colour bands + 1 panchromatic** image per snapshot | Simple, one-shot, and the pan channel enables pan-sharpening | Only 8 bands; current model list unverified | Secondary |
| MicaSense RedEdge-P / Altum-PT (EagleNXT) | **Active and expanding**, not discontinued: RedEdge-P Green (Aug 2025); **RedEdge-P Triple (Oct 2025) capturing 15 bands simultaneously** with pan-sharpening; Altum-PT Pro (Sep 2026); RedEdge-MX reintroduced ([RedEdge-P Green](https://dronelife.com/2025/08/19/ageagle-launches-rededge-p-green-camera-for-precision-agriculture/), [RedEdge-P Triple](https://www.globenewswire.com/de/news-release/2025/10/21/3170148/0/en/p.html)) | The best-characterised radiometric calibration chain in agriculture, with a large body of published agronomy on exactly these bands, so our indices stay comparable to the literature | **Designed for nadir flight at altitude, not a 0.6 m indoor standoff.** Lens parallax between the discrete band cameras and reliance on a downwelling-light sensor both break down at close range under a roof. The maker now trades as EagleNXT (formerly AgEagle), which is worth noting so the name change does not cause confusion | **Not on the robot.** Reference and validation instrument only. The main proposal §5.1.2 names "RedEdge-P class" for this slot; we deviate to the snapshot-mosaic class for the parallax and standoff reasons above |

**Per-band GSD arithmetic, which decides how multispectral is used.** On a 4×4 mosaic, each band is sampled on one pixel of every 4×4 block, so **per-band GSD is 4× the native pixel GSD** (super-resolution recovers part of this, but we specify on the raw figure). With 5.5 µm pixels on a 2048 × 1088 array — an active area of **11.26 × 5.98 mm** — at 0.60 m standoff, field follows from `field = standoff × sensor dimension / f` and GSD from `standoff × 5.5 µm / f`, so the vertical field is the binding dimension because the array is 1.88:1 and not 4:3:

| Lens | Field at 0.60 m (H × V) | Native GSD | **Per-band GSD** | Poses to cover 3.7 m of height |
|---|---|---|---|---|
| 25 mm | 0.270 × 0.144 m | 0.132 mm/px | 0.53 mm/px | 26 |
| 16 mm | 0.422 × 0.224 m | 0.206 mm/px | 0.83 mm/px | 17 |
| **8 mm** | **0.845 × 0.449 m** | 0.413 mm/px | **1.65 mm/px** | **9** |

Against the I10 requirement of 1.5–3.0 mm/px per band, the **8 mm lens closes it** and the multispectral channel is a **sampled, paused-mast measurement over 3–4 height bands per station**, not a continuous whole-wall channel. The nine-pose full-wall cube is reserved for reference plants.

**Calibration is the load-bearing part, not the camera.** Each band needs its own radiometric calibration and a reflectance reference in the frame or on the robot; the main proposal §5.1.11 already requires a Spectralon-class 50 %/18 % panel imaged at every row start after flat-field correction, with a condensation and soiling check gating the result. Without that, band ratios drift with lamp ageing and panel soiling and the resulting indices are not comparable week to week — which is the most common way a multispectral channel quietly becomes worthless.

#### 6.4.4 Hyperspectral — a research payload, and where it actually belongs

| Option | Verified specs | Verdict |
|---|---|---|
| **Living Optics Camera** | **440–900 nm**, **96 bands**, FWHM 8–20 nm; 5 MP RGB scene view **co-axially aligned** with **4,384 spectra** sparsely sampled across the frame; **30 fps**; 12-bit; **dual FAKRA coax with 5 m cables** (SERDES) or USB-C; FOV 4°–21° with 12–60 mm zoom; **<1 kg** camera plus a 0.9 kg edge unit; **15–60 W** on an AGX Orin host; Python API; the edge unit *is* an AGX Orin ([Living Optics](https://www.livingoptics.com/product/), [peer-reviewed description](https://ora.ox.ac.uk/objects/uuid:3c20ec97-8065-499b-955c-8e23067d156f/files/skw52jb03b)) | **The only hyperspectral architecture compatible with this robot**: snapshot, video rate, FAKRA/SERDES, native Jetson host. The aligned-RGB-plus-sparse-spectra data model is also the right one for us — our existing RGB detectors localise the fruit or lesion, then spectra are pulled only at those points. Limits stated plainly: 4,384 spectra is a point set, not a per-pixel cube, so ROI targeting must be good; 440–900 nm misses the 1400/1900 nm water bands; a 4°–21° FOV needs mast panning; and 1.9 kg plus 15–60 W is a real charge against §10. **One unit, P2 research payload on the single farm robot, never a standard fit** |
| **Specim FX10 / FX17** | FX10: VNIR 400–1000 nm, **push-broom line-scan**; FX17 covers NIR 900–1700 nm; verified in serious phenotyping platforms with an FX10 on a robotic arm, and in a VNIR+NIR trait-discovery platform spanning growth stages, published for pigments, nutrition, greenness, stress markers, **disease** and water status ([Specim FX10](https://www.specim.com/products/specim-fx10/), [phenotyping case study](https://www.automate.org/vision/case-studies/transformative-impact-of-hyperspectral-imaging-on-plant-phenotyping-case-phenotrait/boa)) | **Not on the robot.** Push-broom needs relative motion at constant velocity plus stable uniform illumination; in every published platform it sits in a controlled-illumination enclosure. Detailed band count, spectral resolution, frame rate, mass and power are withheld from the product page and are **not quoted here**. Proposed instead as a **bench reference instrument** |
| Cubert | Snapshot multi-point spectrometers; historical S185 = 50×50 px, 125 bands, with a panchromatic image enabling **pan-sharpening**; also builds a dual-SNm IMEC-mosaic camera ([Cubert dual SNm](https://www.imec-int.com/drupal/sites/default/files/inline-files/CUBERT%20dual%20SNm%20snapshot%20hyperspectral%20imaging%20camera.pdf)) | 50×50 px spatial is far too coarse for per-fruit work; the pan-sharpening trick transfers directly to our mosaic cameras and is adopted. Current line specifications unverified |
| Headwall Micro-Hyperspec | Cited among miniaturised systems in a 2025 review ([2025 review](https://ps.ueb.cas.cz/pdfs/phs/2025/02/12.pdf)) | Push-broom; specifications unverified; low priority |

**The defensible pipeline, stated as the recommendation.** A reference-grade instrument on a bench, in a controlled-illumination enclosure, builds the spectral library once and identifies the 6–10 bands that actually discriminate our three crops' disorders. The robot then carries a snapshot mosaic camera — or, better still, a **multi-bandpass mono global-shutter camera with fixed filters matched to those bands** — which is more robust, lower in power and mass, and deployable on every unit. A filter wheel is explicitly rejected: it is a moving part with a wet, dusty duty cycle. This sequencing is both more honest and more useful than putting a hyperspectral camera on an arm in a 95 %RH house, and it is the single strongest technical argument in this section.

#### 6.4.5 UV / fluorescence — highest upside, highest risk, tightest scope

The published position is genuinely strong. Chlorophyll fluorescence imaging detects pathogens **pre-symptomatically**: a 2024 review concludes that ChlF "responds subtly to environmental factors, which makes it an excellent tool for the early detection of stressors, including the detection of pathogens at a pre-symptomatic stage of disease" (Grishina et al., *Agronomy*, DOI 10.3390/agronomy14112600); a 2025 study diagnosed rice fungal disease pre-symptomatically and identified Rfd_L2, QY_Lss and qP_Lss as reliable early-detection parameters, contrasting this with molecular methods that are precise but "time-consuming and not easily scalable" ([pre-symptomatic ChlF diagnosis](https://www.eurekalert.org/news-releases/1092244)). Multicolour fluorescence imaging under ~360 nm excitation captures red **F680** and far-red **F740** chlorophyll emission, and the **F680/F740 ratio** is the stress and chlorophyll-content indicator, demonstrated for pre-symptomatic parasite detection in greenhouse sunflower ([MCFI](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4916182/)). Response is fast: ChlF-a detects biotic stress about 15 minutes after *Spodoptera exigua* feeding and about 30 minutes after *Botrytis cinerea* application on tomato ([ChlF imaging for stress diagnosis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10934453/)).

The engineering translation, with the limits first:

| Design decision | Specification | Reason |
|---|---|---|
| Excitation wavelength | **405 nm near-UV**, not 360 nm, unless a crop-safety trial says otherwise | A 2024 study using 405 nm LEDs to classify abiotic stress carries its own warning that "these UV regions still have wavelengths that can cause crop damage" ([405 nm fluorescence study](https://www.mdpi.com/1424-8220/24/5/1442)). 405 nm also keeps us clear of the worst UV eye-safety classification problems around staff |
| Emission channels | Two narrowband channels at **~680 nm and ~740 nm** on a mono global-shutter camera with bandpass filters; compute **F680/F740** | This is the ratio the literature uses, and two filters on a mono sensor is more robust than a hyperspectral cube for a two-number measurement |
| Form factor | A **light-tight shrouded macro head on the tool changer**, pressed lightly over a leaf; 405 nm source strobed, camera hardware-triggered | Fluorescence is dim: ambient must be mechanically excluded, not out-shone. This is also why it belongs on a tool changer and not on the mast |
| Scope, P1/P2 | **Steady-state F680/F740 as a relative stress index**, mapped per plant in the digital twin | Quantitative ChlF parameters (Rfd, QY, qP) require a defined actinic and saturating-pulse protocol and a known dark- or light-adapted state. They cannot be obtained from a single snapshot in a few-second visit. Overclaiming this is the most likely way this section gets dismantled by a technical reviewer |
| Scope, P3 | Full ChlF kinetics, and true dark-adapted Fv/Fm on 20–40 reference plants on the night pass with a dark-adapting clamp cuvette (main proposal §5.1.6) | Needs 20–30 minutes of dark adaptation per plant |
| Radiation safety | IEC 62471 risk assessment filed before any use; assume Risk Group 3 until measured; block in no-entry state, interlocked through the same safety relay as the protective stop; louvred enclosure; bilingual signage; UV-blocking PPE for the technician (main proposal §5.1.4) | A UV emitter on a machine that works beside people is a safety case before it is a sensor |
| The job this channel does | **Triggers the leaf-punch sampler.** Fluorescence flags a pre-symptomatic plant, the robot punches a leaf disc, and a lateral-flow or RT-LAMP/PCR test confirms | This gives the fluorescence channel a concrete, non-speculative role and closes the loop the architecture already demands: virus detections are lab-confirmed, never imaged into existence |

### 6.5 Mast-head node: how the mast stack actually connects

Four 12.3 MP cameras, a radiometric core on MIPI CSI-2, a USB3 multispectral camera and a Z-lift close-up camera cannot all run cables down a 4 m mast on their native interfaces. The architecture is therefore a **mast-head pre-processing node**: an Orin NX-class module in the mast-head enclosure that hosts the thermal core on MIPI CSI-2 and the multispectral camera on a 0.3 m USB3 run, does flat-field, radiometric and band-registration correction locally, and publishes over the PoE plane. The four RGB cameras and the Z-lift close-up camera are PoE GigE Vision devices on the same managed switch.

| Stream | Raw rate | Notes |
|---|---|---|
| 4 × 12.3 MP Bayer at 2 Hz | 4 × 24 MB/s = **0.77 Gbit/s** | Main proposal §5.1.10 |
| Z-lift close-up, 12.3 MP at 0.5 Hz | 0.05 Gbit/s | Sampled plants only |
| Radiometric thermal, 640×512 × 16-bit at 9–30 Hz | 0.047–0.16 Gbit/s | After mast-head correction |
| Snapshot multispectral, 2048×1088 × 10-bit, 1 cube per station | 0.022 Gbit/s | Paused-mast window only |
| **Mast-head uplink total** | **< 1.1 Gbit/s** | One GbE PoE link carries it; a 2.5 GbE link is specified for margin |
| **Aggregate on the switch, with the Tier-B and LiDAR traffic** | **~1.3 Gbit/s against a 10 GbE uplink** | 13 % utilisation (main proposal §5.1.10) |

Three rules on this plane: **M12 X-coded connectors throughout** (RJ45 retention is inadequate on a vibrating mast), the **hardware trigger is distributed on dedicated differential pairs and never over Ethernet**, and **PTPv2 runs with the switch as boundary clock** because software-only PTP on a Jetson gives millisecond, not microsecond, sync — the fallback carried in §3 and R12 is exactly this: the hardware trigger line, not PTP, is the real time base for anything that must be simultaneous.

### 6.6 Strobed illumination and the photometric budget

This is the highest-leverage and least glamorous item in the section. Done properly it makes the filtered, strobe-dominated channels largely ambient-independent — the residual ambient contribution is quantified at about 17 % in §6.6.1 and is further suppressed by strobe-off subtraction — which is what keeps the training data comparable across morning, noon and night and across houses with and without supplementary lighting. It is a hardware decision that does more for model generalisation than most of the model-side choices in document 03.

**What is verified about strobe hardware.** Overdriven LED output is about **5× continuous**, and dual-mode drivers reach about **10×**, with the mode selected by strobe duration; current-generation units reach **up to 2,000 strobes/s** against 220/s on the first generation; integrated drivers carry an on-board microprocessor that controls LED power for safe overdrive and accept NPN and PNP strobe inputs directly from a camera; dedicated controllers deliver **up to 150 W per channel** with power regulation, intensity control and the trigger timing a vision system needs, and multi-channel units provide e.g. 4 opto-isolated trigger inputs and 4 independent current outputs ([machine-vision lighting technology](https://smartvisionlights.com/resources/lighting-basics-resources/machine-vision-lighting-technology/), [2,000 strobes/s](https://www.automate.org/vision/news/2g-overdrive-series-2-000-strobes-per-second), [LED controller white paper](https://www.imveurope.com/sites/default/files/LED%20Controllers%20White%20Paper%20-%20English.pdf)).

**What is not true, and must not be claimed.** Those figures are all relative to *other LEDs*, never to sunlight. Against 100–120 klx outdoors at an Indian midday and a cover transmission of roughly 0.6, canopy-level illuminance inside the house reaches roughly 55–70 klx. The claim "an overdriven strobe literally overpowers ambient" holds for a small, close inspection field; it does **not** hold for a 1.1 m² plant-wall field at 0.6 m with broadband capture. So the budget below is worked in two cases, and the mechanism that makes the mast case close is the **bandpass filter**, not the lamp.

#### 6.6.1 Case 1 — mast plant wall at 0.60 m (narrowband, in-band budget)

Adopting the main proposal §5.1.3 budget and extending it to the sensor:

| Quantity | Value | Basis |
|---|---|---|
| In-polyhouse solar spectral irradiance at 630 nm, worst case | ~0.6 W·m⁻²·nm⁻¹ | ~1.0 outdoors × 0.6 cover transmission |
| Broadband in-house irradiance at the canopy, worst case | ~500 W/m² | For the rejection ratio below |
| Ambient inside a 30 nm band at 630 nm | **~18 W/m²** | 0.6 × 30 |
| **Ambient rejection from the bandpass filter alone (OD > 4 blocking)** | **~28×** | 500 / 18, before any strobe is lit. This is the mechanism |
| Target in-band contrast ratio at 0.60 m | **5:1** | Engineering target |
| Required in-band irradiance from the strobe | **~90 W/m²** over ~1.1 m² | 5 × 18 |
| In-band optical output needed during the pulse | **~100 W over the illuminated zone** | 90 W/m² × ~1.1 m²; an overdriven narrowband head array of this class is expected to reach it, and the figure is a commissioning measurement with a calibrated detector, not a catalogue claim |
| Peak electrical, 5-head narrowband set | ~1.2–1.5 kW for 100 µs | From a capacitor bank, never from the traction bus directly (§10) |
| Average electrical, 5-head set at 2 Hz capture | **~0.3 W of pulse energy; ≤3 W including driver quiescent draw** | 1.3 kW × 100 µs × 2 Hz = 0.26 W for the whole set, plus controller and driver standby |
| Duty-cycle limit per head | ≤0.1 %, thermal interlock on the head NTC | Protects the LED junction |
| Motion blur at 0.4 m/s and 100 µs | 40 µm = **0.11 px at 0.35 mm/px** | The mast RGB stack therefore images on the move at in-row speed, and the same 100 µs freezes mast sway and tyre-induced pitch. The thermal, multispectral and fluorescence channels still need the paused-mast window, for field-of-view and dwell reasons rather than blur |

**Now the part the budget above does not by itself prove: does the sensor get enough photons?** For a Lambertian scene, irradiance at the sensor is `E_img = ρ · E_scene · T_lens / (4F²)`. Taking the strobe's 90 W/m² in-band, a dark green leaf at 630 nm (ρ ≈ 0.10), T_lens = 0.9, 3.45 µm pixels (area 1.19 × 10⁻¹¹ m²), 100 µs exposure, photon energy at 630 nm = 3.15 × 10⁻¹⁹ J, quantum efficiency 0.6:

| f-number | E_img | Photons per pixel | Signal electrons | Shot-noise SNR | Depth of field at CoC 2 px |
|---|---|---|---|---|---|
| f/8 | 0.032 W/m² | 119 | **~72 e⁻** | **~8.5 (18.6 dB)** | >1 m |
| **f/5.6** | 0.064 W/m² | 238 | **~143 e⁻** | **~12 (21.6 dB)** | ~0.5 m |
| f/5.6, 2×2 binned (0.70 mm/px) | — | 952 | ~572 e⁻ | ~24 (27.6 dB) | ~0.5 m |

**Conclusions we will stand behind.** At f/8 and 100 µs the mast stack lands at roughly 72 electrons on a dark leaf — an SNR of about 8.5, which is thin for 3 mm lesion detection (role I5) and is exactly why I5 sits at the edge of the mast's capability. We therefore specify **f/5.6 as the production aperture** (depth of field still ~0.5 m, which covers the plant-wall depth), treat **100 W in-band per zone as a floor and not a target**, and run **2×2 binning for canopy-structure and fruit-count tasks** (I3, I4) where 0.70 mm/px is still 2–3× better than required and the SNR gain is 2×. Ambient contributes 1/6 of the signal at the 5:1 target, i.e. about **17 %**, and is further suppressed by capturing a strobe-off frame at the same pose and subtracting it — which the 2 Hz capture rate affords. Full-spectrum colour radiometry for a true ripeness grade and all fluorescence work run on the **night pass**, where ambient is negligible and a broadband 5600 K strobe is admissible.

#### 6.6.2 Case 2 — wrist macro head at 40 mm (shrouded, broadband)

| Quantity | Value |
|---|---|
| Geometry | Leaf drawn flat against a transparent platen by the compliant head; light-tight shroud; working distance 35–45 mm |
| Ambient leak through the shroud and platen contact | **<1 %**, i.e. ~5 W/m² against ~500 W/m² outside |
| Ring-light output, broadband, during pulse | ~10 W optical over ~0.03 m² = **~300 W/m²** at the leaf |
| **Signal-to-ambient ratio** | **~60:1** — here the "ambient is overpowered" claim is true, because the field is 0.03 m² and not 1.1 m² |
| Sensor, 12 MP at 1.55 µm, f/4, 200 µs, ρ = 0.15, T = 0.9, QE 0.55 | E_img = 0.63 W/m² → ~839 photons/pixel → **~465 e⁻**, shot-noise SNR **~21** |
| Diffraction limit at f/4 | **The binding term, and it is coarser than the pixel.** At a magnification of ~0.044 (1.55 µm sensor pixel against a 35 µm object pixel) the image-side f/4 corresponds to an object-side NA of ~0.0055, so the object-space resolution limit `0.61 λ / NA` at 550 nm is **~60 µm**, not 35 µm. The macro head is therefore diffraction-limited rather than pixel-limited: a 0.3 mm whitefly pupa still spans about five resolved elements and is detected, but the honest resolution figure is ~60 µm and role I7's 0.03–0.05 mm/px is met at the sampling level only. Opening to f/2.8 improves the limit to ~42 µm at the cost of depth of field, and the production aperture is fixed by a resolution-versus-DOF bench trade on a resolution target, reported in §15 |
| Depth of field at f/4, CoC 2 px | **4–5 mm** → leaf positioning tolerance ±2 mm normal to the optical axis, met by the platen plus a 3-plane focus stack |
| Cycle time per leaf | 8–14 s (approach, capture, release); 1–2 leaves per plant on a sampled subset |

The contrast between the two cases is the whole lesson: **shrouding beats lumens**, and where shrouding is impossible, **a 30 nm bandpass filter beats lumens**. Raw strobe power is the last lever, not the first.

#### 6.6.3 Illumination rules carried into the build

1. Every perception camera is **global shutter and hardware-triggered**. Rolling shutter plus a moving mast plus flicker from supplementary horticultural lighting produces geometric distortion and banding that no network repairs. (This is why the rolling-shutter 48 MP sensor in the OAK 4 D class is disqualified from the mast RGB slot, and why the mast RGB is a triggered machine-vision camera.)
2. **Illumination wavelength is chosen per task and the channels must be separable**: narrowband 450/530/630/730/850 nm heads for filtered RGB and index work, 850 or 940 nm for stereo, 405 nm for fluorescence, broadband 5600 K for night-pass colour. **Match the projector or flood wavelength to the camera's own filter** — the Gemini 336's IR-pass filter and the OAK 4's 940 nm notch filter will each return nothing if illuminated at the wrong wavelength. A multi-channel controller with independent current outputs time-multiplexes all of this inside one arm dwell or one mast pause.
3. **Horticultural supplementary-lighting flicker**, especially dimmed LED, beats against exposure. Either strobe-dominate it or synchronise to it, and **measure it on site** during the survey: a photodiode and a scope capture per house, logged, is a named deliverable.
4. **Cross-polarised strobe and camera** is the standard, low-complexity fix for specular glare off condensation droplets and poly film — the dominant nuisance in a 95 %RH house. Linear polarisers go on the mast lenses and the macro head; the polarizer option on the ZED X class is the same idea in a catalogue part.
5. **Photoperiod.** Per pulse, in-band energy density at the leaf is about 10 mJ/m² ≈ 0.05 µmol·m⁻² at 630 nm; a plant is in range for ~3 s (six pulses) per pass, so ~0.3 µmol·m⁻² per pass against a daily light integral of 15–25 mol·m⁻²·d⁻¹ (1.5–2.5 × 10⁷ µmol·m⁻²·d⁻¹) — between seven and eight orders of magnitude below it, and horticulturally irrelevant. The real photoperiod risk on a night pass is the **continuous navigation light**, not the strobe: continuous on-robot illumination is capped below 0.5 µmol·m⁻²·s⁻¹, green (520–540 nm) is preferred for navigation light, and written agronomy sign-off is required before night operation on photoperiod-sensitive crops.
6. **Optical radiation safety** (main proposal §5.1.4): the narrowband and white strobes are expected to be blue-light hazard Risk Group 2 at 0.2 m and sit inside the 3–70 Hz repetitive-flash photosensitivity band, so capture rate is held at **≤2 Hz whenever personnel may be in the block**, heads are louvred with no upward emission, and maintenance mode forces single-shot with eyewear.

### 6.7 Survivability of the optics — the failure mode that actually bites

Dust is not what kills cameras in a polyhouse. **Condensation and disinfectant fog are.** Three facts set the design:

- Sealed bodies exist for some of this set and not all of it: Gemini 335Lg is **IP65**, RealSense D456/D457 **IP65**, ZED X **IP67**, OAK 4 **IP67**, Optris Xi 410 **IP67**. The Lepton, the Boson+ core, the mosaic multispectral cameras, the D405 and bare machine-vision bodies have **no sealing at all** and must sit inside a purged, heated-window enclosure.
- Most depth cameras' stated ceiling is about **50 °C ambient**, and the Gemini 335Lg drops to **45 °C at 30/60 fps**. Against a 42–50 °C canopy-top peak plus self-heating in an enclosure, that is a thermal-design constraint, not a footnote. The ZED X class at 55 °C and the Boson+ at 80 °C are the only parts with real headroom.
- **The robot's own housings will be the coldest surfaces in the house** when it comes out of a cooler corridor or charging bay, so they condense first. Condensation can occur at a surface below the dew point even when the air is well below 100 %RH.

| Measure | Specification |
|---|---|
| Windows | **Glass, not polycarbonate** (polycarbonate crazes in alcohols and ammonia); anti-reflection coated; germanium for the thermal channel |
| Window heating | Resistive film on every optical window, closed-loop to **3–5 K above the measured dew point** from the co-located T/RH sensor; pre-heat on undock, so the robot never enters a warm house with cold glass |
| Enclosure atmosphere | Sealed, desiccant-conditioned volume with a **dry-air purge** on the mast-head and thermal enclosures; purge pressure monitored, loss of purge raises a maintenance event |
| Camera cooling | Mast-head node and the Tier-B cameras get a conduction path to an external finned surface with a shrouded, filter-free fan (no mats to clog); the 45 °C-at-30 fps part is **operated at 15 fps above 45 °C ambient** as a declared derating, which halves nav depth rate and is carried in the degraded-mode table |
| Materials in the wetted zone | Powder-coated steel or PP guards rather than anodised aluminium where alkaline quats or hypochlorite land; SS316L or non-metallic rather than SS304 against chlorides |
| Cleaning | Optical-window wipe in the daily service (main proposal §3.6 carries 0.6 h/day of service including the camera-window wipe); a **clarity self-test** at every row start — image the reference panel, compute contrast against the stored reference, and raise a cleaning event below threshold rather than silently degrading |
| Washing | Low-pressure rinse below 2 bar and wipe only on the machine; no high-pressure washing anywhere near the arms or optics |

### 6.8 Chosen set

| Role | Chosen part class | Interface | Qty | Why this one |
|---|---|---|---|---|
| Wrist close-range depth (grasp, cut-point) | **RealSense D405** | USB3, ≤1.2 m, with the §6.2 mitigation | 2 | Only catalogue unit whose ideal range (7–50 cm) matches gripper work; global shutter |
| Wrist approach depth | **Orbbec Gemini 336** | USB3 → GMSL migration path | 2 | IR-pass filter rejects polyhouse glare; depth on the camera ASIC |
| Wrist macro head (leaf underside, insects) | 12 MP module, 35–45 mm WD, platen, cross-polarised ring light | Triggered, via arm-base hub | 2 | 30–40 µm/px with 4–5 mm DOF; the only instrument that sees a 0.3 mm pupa |
| Canopy depth, mast head ×2 | **Orbbec Gemini 335Lg** | **GMSL2/FAKRA** | 2 | GMSL2 + IP65 + 95 mm baseline + global shutter + IMU + 8-unit sync + Isaac ROS in one part |
| Forward depth, row-following and VIO | **Orbbec Gemini 335Lg** | **GMSL2/FAKRA** | 1 | One driver family and one deserialiser board; resolves the capture-card conflict in §6.3 |
| Marker camera (AprilTag/QR) | Global-shutter mono, 1920×1200, 6 mm | GMSL2 | 1 | Sizing arithmetic in §7.6 |
| Downward surface-classification camera | Global-shutter mono + LED | GMSL2 | 1 | Surface tag, slip ground truth, bunched-film detection |
| Mast plant-wall RGB | **12.3 MP 1.1" global shutter, 6 mm, f/5.6** (ace 2 / Blackfly S / Alvium C class) | **GigE Vision + PoE**, hardware trigger | 4 | 0.35 mm/px over 0.30–3.85 m in one pass; GenICam control for deterministic strobed capture |
| Z-lift close-up (early lesion) | Same body, 25 mm lens | GigE Vision + PoE | 1 | 0.083 mm/px at 0.6 m, ~65 mm DOF at f/8 (CoC 2 px); sampled plants only |
| Radiometric thermal | **FLIR Boson+ 640×512, radiometric configuration, 34° lens** | MIPI CSI-2 into the mast-head node | 1 | 0.58 mm/px at 0.6 m, 69 px across a leaflet, ≤20 mK, −40…+80 °C. Unrestricted 640 core is the licence-free alternative |
| Wrist thermal | **FLIR Lepton 3.5** | SPI/I²C via breakout | 2 | Full-array radiometric; adequate for close-range leaf-patch ΔT |
| In-frame thermal reference | Peltier blackbody, ε > 0.95, PT100 ±0.1 °C | — | **3 (one per thermal channel)** | Without it, ΔT is not decision-grade |
| Multispectral | **IMEC 4×4 snapshot mosaic (Ximea xiSpec class), 8 mm lens** | USB3 0.3 m to the mast-head node + **GPIO hardware trigger** | 1 | Snapshot, 32 g, 1.6 W, 1.65 mm/px per band over a 0.85 × 0.45 m field, syncs to the strobe |
| UV / fluorescence | 405 nm strobed excitation + mono global shutter with 680/740 nm bandpass filters in a light-tight macro shroud | Triggered, on the tool changer | 1 | Delivers the literature-standard F680/F740 ratio; relative index in P1/P2 only |
| Hyperspectral (research payload) | **Living Optics Camera**, one unit | FAKRA SERDES, Jetson host | 0 in P1, 1 in P2 | Only snapshot hyperspectral architecture that fits this robot |
| Hyperspectral (bench reference) | **Specim FX10 (+FX17)** in a controlled-illumination enclosure | Off-robot | reference | Builds the spectral library once; the mosaic camera is then calibrated against it |
| Illumination | 5 narrowband heads (450/530/630/730/850 nm) + broadband night head + multi-channel overdrive controller (≥4 independent outputs, opto-isolated triggers) + capacitor bank | Dedicated hardware trigger bus | 1 set | Specified **before** any camera upgrade; see §6.6 |

### 6.9 Degraded-mode behaviour for the imaging system

A camera dropout must never become a safety event, and the architecture that guarantees it is the separation the closest commercial analogue also chose: perception on the Jetson, deterministic motion and safety on an independent controller. The Four Growers machine was built on a platform that unifies real-time control, motion and safety "while keeping perception independent", and its team attributes success to "unifying perception, motion, and machine sequencing under a deterministic control platform that could be validated, replicated, and maintained by a globally distributed team" ([Beckhoff / Four Growers case study](https://www.beckhoff.com/pt-br/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)). We adopt the same split and state the consequences:

| Failure | Detection | Behaviour | Data consequence |
|---|---|---|---|
| One wrist camera lost | 500 ms frame watchdog | Safe retract; intervention abandoned; continue on the other arm; port power cycle and re-enumerate | Plant marked `intervention_deferred` |
| Both wrist cameras lost | Watchdog ×2 | Arm work suspended; machine continues the **scouting** pass (mast stack is independent); maintenance event | Work queue re-prioritised |
| Whole GMSL plane lost (deserialiser or carrier fault) | Driver-level link-down | **Drive stops.** Nav depth and row-following are gone, so the machine does not move under perception. Protective stop and E-stop remain live because they do not pass through this plane | Row aborted; recovery event per the main proposal §3.8 |
| Mast RGB camera lost (1 of 4) | GenICam heartbeat | Pass continues with a 1.04 m band missing; affected height band flagged; plant records carry a partial-coverage flag | Not interpolated |
| Thermal core or its reference emitter lost | Emitter PT100 out of range, or no frames | Thermal channel disabled, **not** reported uncorrected | ΔT withheld for the pass |
| PTP sync lost | Offset estimate above 1 ms | Mast stack falls back to the **hardware trigger line** as the time base (§6.5); cross-sensor fusion that requires microsecond alignment is suspended | Frames tagged `sync_degraded` |
| Window fogged or soiled | Row-start clarity self-test fails | Window heater boost, one retry; on second failure the row is deferred and a cleaning event raised | Row not imaged rather than imaged badly |
| Ambient above 45 °C | Enclosure sensor | Nav depth to 15 fps; mast stack to the night pass; compute to the 30 W profile per the main proposal §3.6 | Imaging cycle lengthens; stated, not hidden |
| Wheel slip during capture | §7.4 slip detector | Frame **retained but excluded** by the data-quality gate: its pose, not its sharpness, is untrustworthy | `pose_suspect` |

**One honest benchmark for this whole section.** The closest commercial analogue to the two-arm, 3D-vision, on-board-compute topology reports **better than 90 % picking accuracy, equivalent to an average human picker** ([MetoMotion GRoW](https://cordis.europa.eu/project/id/880753)), and another current machine reports **up to 85 % autonomous coverage** ([Eternal.ag](https://www.thepacker.com/news/packer-tech/precision-over-pressure-how-eternal-ag-solving-hardest-challenges-autonomous-tom)). That is the state of the art: the target is not 99 %, it is around 90 % with no crop damage, and vision only localises — the harvest gripper needs force and tactile feedback to prevent damage, which is why the F/T channel in the main proposal §5.1.6 is in the loop for every cut and not an option.

### 6.10 Open items for §6

1. **R14 depth accuracy at 0.10–0.30 m** for the chosen wrist cameras — no manufacturer figure exists; bench measurement in P1 (§15), with the tactile-confirmation fallback designed in.
2. **R15 restatement** from ±0.5 °C absolute ΔT to ±0.3 °C trend / ±0.8 °C absolute, per §6.4.2.
3. **Radiometric-grade LWIR modules outside the export-controlled family** — calibration quality and drift to be bench-verified against a reference blackbody before any figure is used.
4. **Optris Xi 410 low-range NETD and accuracy in the 10–50 °C window**, and the FLIR A50/A70 class as a GenICam-friendlier fixed radiometric alternative — both unverified.
5. **Lucid Triton and Teledyne FLIR Blackfly S/Oryx** specifications and IP ratings — unverified; no number from either is quoted.
6. **Lepton 3.5 absolute accuracy figure** — to be read from the datasheet before it appears in any uncertainty budget.
7. **Open datasets for greenhouse tomato, capsicum and cucumber detection and ripeness** — none verified. No dataset availability is claimed anywhere in this document; the labelling effort in document 03 is budgeted as if none exists.
8. **Supplementary-lighting flicker spectrum and frequency** per client house — a survey measurement, not a desk estimate.

---

## 7 Navigation & safety sensors without a guideway

There is no mechanical datum anywhere on this farm. Every element of position, heading and speed is sensed, which is the largest single technical risk that the wheeled-platform decision transfers onto us, and this section specifies the sensing that discharges it. The localisation algorithms, the EKF and the row-following controller are software and belong to the main proposal §3.5 and document 03; what follows is the sensor hardware, its arithmetic, its error budget and its safety architecture.

Targets of record, from the main proposal §3.5: **farm-level pose ±30–50 mm and ±0.5°**, **in-row lateral ±20–30 mm and heading ±0.5°**, **along-row ±40 mm (1σ) / ±120 mm (99 %)** between tag fixes, overall platform localisation **±3–5 cm**. Nothing here needs to be millimetric: every pick, cut and probe closes the loop on the arm's own eye-in-hand camera to ±3–5 mm. The platform's job is **drift-free plant indexing**.

### 7.1 Sensor roster

| # | Sensor | Qty | Primary role | Safety-rated? |
|---|---|---|---|---|
| N1 | 3D LiDAR, roof-mounted | 1 | Map-based localisation of the whole farm; obstacle and ground-plane sensing; independent ground-speed estimate | **No** |
| N2 | Hub-motor encoders (incremental + hall) | 4 | Wheel odometry; the pairwise slip observable; dual-channel speed for the overspeed function | Encoder pair used in a dual-channel architecture for SF-03 |
| N3 | Chassis IMU, low-noise | 1 | High-rate attitude and heading; slip and dig-in detection; chassis levelling on the stabiliser legs | No |
| N4 | Chassis IMU, independent watchdog | 1 | Cross-check channel into the safety controller | Part of the tilt function chain |
| N5 | Dual-channel inclinometer | 1 (2 channels) | Rated tilt monitoring (SF-07) | **Yes** |
| N6 | Forward RGB-D (§6.3) | 1 | Row-following line extraction; film and hose detection; VIO | No |
| N7 | Downward camera (§6.8) | 1 | Surface classification; slip ground truth; bunched-film detection | No |
| N8 | Marker camera (§6.8) | 1 | AprilTag/QR absolute fixes, position **and** yaw, plus machine-readable row ID | No |
| N9 | Safety laser scanners | 2 (front, rear) | Protective fields in both travel directions; leg-footprint zones; a horizontal localisation layer in open areas | **Yes, PL d** |
| N10 | 60 GHz FMCW presence radar | 2 | Foliage-tolerant human presence in row (SF-01) | Supervisory, contributes to a PL c function |
| N11 | Compliant bumpers, front and rear | 2 | Last-resort contact detection | **Yes** |
| N12 | Row-end magnet + reed switch | per row end | Redundant end-of-travel, hard-wired into the drive permissive, independent of perception | **Yes** |
| N13 | Stabiliser-leg load cells | 4 | Ground-contact and ground-firmness proof for the mast permissive (SF-12) | **Yes** |
| N14 | UWB anchors (optional) | 4–6/ha | Only if a second robot is deployed: coarse position for the dashboard and anti-collision. **Never** for manipulation | No |

Two architectural statements that govern the whole roster. First, **the navigation LiDAR cannot carry the safety function** and never appears in one: that is N9's job, on an independent, certified device wired into the safety controller. Second, **a general-purpose scanning rangefinder is not a safety device** — no IEC 61496 type rating and no PL d capability — and cannot form the basis of a protective stop on a machine working near people.

### 7.2 3D LiDAR — comparison and choice

| Option | Verified specs | Strengths | Limits | Verdict |
|---|---|---|---|---|
| **Livox Mid-360** | 360° H × **59° V (−7…+52°)**; 200 k pts/s; 40 m at 10 % / 70 m at 80 % reflectivity; **blind zone 0.1 m**; range precision ≤2 cm at 10 m, ≤3 cm at 0.2 m; angular 1σ <0.15°; 10 Hz; **IP67**; **6.5 W average** (14 W peak only for self-heating below 0 °C); 9–27 V DC; **265 g**; 65×65×60 mm; 100BASE-TX; **IEEE 1588-2008 PTPv2** and GPS sync; built-in ICM-40609 IMU; 905 nm Class 1; −20…+55 °C; false-alarm rate <0.01 % at 100 klx ([Mid-360 specs](https://www.livoxtech.com/mid-360/specs)) | Best size, mass, power and coverage ratio available for a moving mast; the 0.1 m blind zone matters in a 0.8 m path where foliage touches the machine; **native PTPv2** makes it the anchor of the farm time domain; factory-aligned internal IMU removes the LiDAR-to-IMU extrinsic that is the usual source of LIO drift; large FAST-LIO-class ROS 2 community | **Non-repetitive scan pattern** needs accumulation time and is weak on thin objects (wires, strings) per frame. IP67 survives spray and condensation but **not pressure washing**. 55 °C upper limit is adequate but not generous in a closed Indian house. **Not a safety-rated device** | **Chosen as primary** |
| **Ouster OS0 Rev7** | 90° V × 360°; 35 m at 10 % reflectivity; **minimum range 0.0 m**; up to 5.24 M pts/s; 10/20 Hz; 500 g; 14–20 W; **IP68 + IP69K (pressure-washable)**; −40…+60 °C; MTTF ≥250,000 h (manufacturer datasheet figures; no manufacturer page is cited for them here, so they are carried as unverified) | The wash-down rating is the single most relevant specification for a house that gets peroxygen or hypochlorite disinfection; 90° V-FOV and 0.0 m minimum range are ideal in the near field | ~2–3× the power and ~2× the mass of the Mid-360; 35 m at 10 % is short, which is irrelevant indoors; **Rev7 is the previous generation and firmware 4.0+ runs only on Rev8 hardware**, so a Rev7 build is a frozen-firmware build ([Rev8 announcement](https://ouster.com/insights/blog/introducing-rev8-os-family)) | **Chosen alternative** where the client's disinfection regime demands pressure washing. Rev7-vs-Rev8 decided before the build is repeated on any further machine |
| Ouster Rev8 OS family | Native colour LiDAR, 48-bit colour captured on-silicon, up to 2× the range and resolution of Rev7 ([Rev8](https://ouster.com/rev8)) | Colour plus geometry from one device could remove a separate canopy RGB rig | Specification table not retrieved; **no figure quoted**; new generation | Evaluate in P1 |
| **Hesai JT16** | 16 channels; **360° × 40°**; 30 m; ±3 cm; 0.6° H × 2.67° V; **4.3 W**; 200 g; **<30 dB acoustic**; Class 1; series-level IP6K6 ([JT16](https://www.hesaitech.com/product/jt16/)) | Lowest power in the set and genuinely quiet, which matters beside staff working in the same row; JT32/JT128 are pin-compatible | 2.67° vertical resolution is too coarse for obstacle shape, and 40° V-FOV is too narrow to be the only sensor; point rate, minimum range, interface and operating temperature are not published | **Candidate as a low-mounted secondary scanner**, not as primary |
| Hesai XT32 | 32 channels, 360°, **near-zero blind zone** (valid returns even on contact, against ~0.5 m dropout on typical 16-channel units); 9 W; ~1 kg ([XT32](https://hesaitech.com/product/xt32)) | Zero blind zone is genuinely useful in 0.8 m paths; automotive-grade validation | 1 kg and 9 W on a moving mast; narrow V-FOV | Fallback if blind-zone behaviour becomes the blocker |
| RoboSense Helios/Airy/E1, Unitree L2, SLAMTEC RPLIDAR S3 | **Unverified** — no manufacturer data retrieved | — | — | Re-research before any comparison claim |

**The vertical-FOV arithmetic, which corrects a common assumption.** It is tempting to say that a 59° vertical field "covers the 4 m plant wall". It does not, from in-row. With the sensor at 1.1 m above the floor and the plant wall at 0.80 m lateral standoff, the highest point the +52° upper limit reaches is `1.1 + 0.80 × tan 52° = 1.1 + 1.02 =` **2.12 m**. To see 4.0 m at 0.80 m standoff would require 75° of elevation, which no sensor in the table has.

| Lateral standoff | Height visible at +52° (sensor at 1.1 m) | Height visible at +45° (OS0 upper limit) |
|---|---|---|
| 0.40 m | 1.61 m | 1.50 m |
| 0.80 m | **2.12 m** | 1.90 m |
| 1.60 m | 3.15 m | 2.70 m |

**Consequence, stated as a design decision:** the LiDAR is a navigation, obstacle, floor-plane and row-geometry instrument up to roughly 2.1 m, and **canopy-top structure above that comes from the mast cameras and the mast-head depth camera**, which ride to 3.9 m. Where the main proposal §5.1.2 lists the LiDAR for "canopy point cloud, height/LAI proxies", that applies to the lower canopy and to wide-standoff views from the main path; upper-canopy height and LAI proxies are photogrammetric, from the mast stack. This also removes any temptation to use LiDAR as the head-detection sensor on a 4 m high-wire crop.

**Three polyhouse-specific limits we carry openly.** Poly film and wet surfaces produce specular returns and dropouts; dust and fog scatter; and a long, repetitive, geometrically degenerate corridor with moving foliage is a known failure mode for LiDAR-inertial odometry. The Mid-360's quoted false-alarm rate below 0.01 % at 100 klx is the relevant sunlight-immunity figure and it is good, but **no greenhouse-specific LiDAR-SLAM result is cited anywhere in this document in support of the choice**, and that is the largest remaining evidence gap behind this choice. It is handled by the multi-modality rule in §7.7, not by optimism. Mounting: under a drip shroud, with a sacrificial washable window treated as a service item, which is what preserves the Mid-360 pick in a condensing house with an IP67 rather than IP69K body.

### 7.3 IMU and inclinometers

| Option | Verified specs | Role | Limits |
|---|---|---|---|
| **TDK InvenSense ICM-42688-P** | Gyro noise density **0.0028 °/s/√Hz**; bias stability ~1 °/h; output data rate to 32 kHz; SPI/I²C; 6-axis (figures from a secondary comparison — **to be confirmed against the TDK datasheet before they are quoted as specification**) | **Primary chassis IMU**: high-rate attitude, slip and dig-in detection, levelling on the legs | Consumer grade; needs thermal calibration across 15–45 °C |
| **Bosch BMI088** | Gyro noise 0.014 °/s/√Hz; accel noise 175 µg/√Hz; **gyro bias instability ~2 °/h and accel <30 µg are 1σ typical figures published in the product flyer and not in the datasheet**; accel axis alignment ±0.5°; gyro ODR 2 kHz ([Bosch forum confirmation](https://community.bosch-sensortec.com/mems-sensors-forum-jrmujtaw/post/bmi088-bias-instability-and-alignment-errors-not-specified-in-the-datasheet-UswQwo3Gr0OwqxD)) | **Independent watchdog channel** into the safety controller | Bias instability is not datasheet-guaranteed; lower ODR. The main proposal §3.5 names this part or an ADIS16505 — either satisfies the watchdog role |
| **Livox internal ICM-40609** | Shipped inside the Mid-360, sampled through the LiDAR data path ([Mid-360 specs](https://www.livoxtech.com/mid-360/specs)) | **The LIO IMU of record** | Low grade, but factory-aligned to the LiDAR frame, which removes the extrinsic calibration that usually dominates LIO drift |
| Rated dual-channel inclinometer | Two independent channels, used for SF-07 | **Safety-rated tilt monitoring** | A non-safety chassis IMU cannot carry a tilt safety function; this is a separate device with its own PL |

Dual-IMU redundancy of exactly this shape — one low-noise part plus one robust part, cross-checked — has production precedent in open flight-controller hardware carrying both an ICM-42688-P and a BMI088 on one board.

**What the IMU grade actually buys, in numbers.** Angle random walk from a noise density `N` is `σ_θ(t) = N·√t`. For the ICM-42688-P at 0.0028 °/s/√Hz, ten seconds of unaided coasting gives σ_θ = 0.0089°, and bias instability of 1 °/h contributes 0.0028° over the same ten seconds — both negligible. The term that matters is **yaw-rate bias integrated over a whole row**: 1 °/h over the 333 s it takes to traverse a 100 m row at 0.3 m/s is **0.093° of heading drift**, which over 100 m is 0.16 m of lateral error if nothing corrects it. With the BMI088's 2 °/h it is 0.19° and 0.33 m.

| IMU | Bias instability | Heading drift over a 100 m row at 0.3 m/s | Unaided lateral error at row end |
|---|---|---|---|
| ICM-42688-P | ~1 °/h | 0.093° | 0.16 m |
| BMI088 | ~2 °/h | 0.19° | 0.33 m |

Both are far outside the ±20–30 mm lateral requirement, which is the quantitative reason **lateral position is carried by row-following and not by inertial dead reckoning**, and why the IMU's real jobs are attitude, rate limits, slip detection and the tilt chain. It is also why a higher-grade inertial unit buys nothing here: the limiting error is not the gyro.

### 7.4 Wheel odometry and slip detection

Four independently-torqued hub motors with no mechanical differential make odometry both richer and less trustworthy than a geared single axle.

**Encoder resolution is not the limit.** A 1024-ppr incremental encoder in quadrature gives 4,096 counts per wheel revolution; at a 0.165 m wheel radius the circumference is 1.037 m, so one count is **0.25 mm** of travel. Against a 100 mm along-row budget, quantisation is irrelevant.

**Rolling radius is the limit.** A low-pressure pneumatic tyre's effective rolling radius changes with inflation pressure (0.35–0.55 bar across the surface modes), with load (564 N/wheel scouting, 908 N/wheel in the two-arm configuration) and with the surface itself. **A 1 % rolling-radius error is a 1 % distance error**, which is why the main proposal §3.5 budgets 1.0–1.5 % of distance travelled on soil and film against about 0.5 % for a hard wheel on a hard datum. Per-surface, per-pressure rolling-radius calibration, re-estimated online against the LiDAR ground-speed estimate and the tag fixes, is a named development item and the thing that keeps this from being worse.

**Slip detection, with its sensitivity stated.** Per-wheel speed from the hub encoders is compared pairwise (left/right and front/rear) and against an independent ground-speed estimate from LiDAR scan matching and the IMU. Thresholds are from the main proposal §3.3: slip ratio held below **0.15** by per-wheel torque back-off; sustained slip above **0.25** for 1 s raises `TRACTION_LOSS`. The detection floor follows from the reference's noise:

| Quantity | Value |
|---|---|
| LiDAR scan-match ground-speed noise, single 10 Hz frame | ~±0.02 m/s (1σ) |
| Averaged over 1 s (10 frames) | ~±0.006 m/s |
| Nominal in-row speed | 0.30 m/s |
| **Smallest slip ratio reliably detected with 1 s of averaging** | **~0.02** |
| Latency to the 0.15 threshold at a step onset | ~0.2–0.3 s (3σ confidence at 10 Hz) |

So the 0.15 control threshold and the 0.25 alarm threshold sit comfortably above the detection floor, and the binding term is **latency**, not sensitivity: a quarter of a second of slip at 0.3 m/s is 75 mm of unobserved travel, which is inside the 120 mm along-row 99 % budget but not negligible, and it is the reason slipped frames are excluded from the growth models rather than corrected.

**Odometry trust is a stated policy, not an implicit one.** Wheel odometry is **demoted, not merely down-weighted, whenever slip is detected**; localisation then leans on LiDAR scan matching and visual-inertial odometry. This is the single most important coupling between mobility and navigation on a wheeled base, which is why slip detection is specified as a localisation requirement and not just a traction nicety. Dig-in and bog detection (high commanded torque, low ground speed, rising pitch, rising current) triggers a controlled reverse-out along the recorded path at 0.1 m/s, a soft-ground tag written into the farm map, and a re-plan.

### 7.5 Visual-inertial odometry

VIO is the third, independent ground-speed and relative-pose source, and its job is specifically to cover the case where **wheel odometry has been demoted and the LiDAR is in a degenerate corridor** — which is exactly when both of the other two are weakest.

| Item | Specification |
|---|---|
| Sensors | The forward Gemini 335Lg global-shutter stereo pair plus its built-in IMU (§6.3), tightly coupled; the chassis ICM-42688-P as the high-rate propagation source |
| Why global shutter is mandatory | A rolling-shutter pair on a tyred vehicle crossing a hose produces row-wise geometric distortion that VIO interprets as motion. This is not recoverable in software |
| Expected performance | Relative drift of a few per cent of distance over tens of metres in a textured scene. **We do not quote a figure**: no greenhouse-specific VIO benchmark was retrieved, and a corridor of repeating leaf texture under moving fans is close to the worst case for feature tracking |
| Honest limit | Foliage is a **non-rigid, self-similar, moving** scene. VIO here is a short-horizon velocity and heading-rate source that keeps the filter alive between absolute fixes, not a localisation solution. It is explicitly **optional** in the main proposal §3.5 and is treated as such: the machine must meet its localisation targets without it |
| Verification | P1 logs VIO against the tag fixes over 100 m rows on each surface class; if drift exceeds 3 % of distance it is demoted to a velocity-only input |

### 7.6 Fiducial markers — the absolute fixes, sized arithmetically

Without a guideway, the fiducials *are* the datum, so their geometry is engineering and not signage.

| Marker | Placement | Size | Read range | Read by |
|---|---|---|---|---|
| **AprilTag 36h11, row head and row end** | On each row-head and row-end post, at 1.0–1.4 m height, outside the crop's encroachment envelope | **120 mm** | 1–5 m | Marker camera (N8) |
| **Plant-ID QR** | Every 5–10 m along the row, on the gutter leg or slab clip (RFID from Phase 2) | **40 mm** | 0.3–0.6 m | Marker camera |
| **Dock AprilTag** | On the dock face | 120 mm | 0.5–3 m | Marker camera |
| Retro-reflective targets | Optional, on gutter legs in dusty houses | 50 mm | 1–4 m | LiDAR intensity channel |

**Detection arithmetic.** A 36h11 tag is 10 cells across including its border, and robust detection needs the tag to span roughly 20–30 px, i.e. **2–3 px per cell**. With a 1920×1200 global-shutter mono camera, 3 µm pixels and a 6 mm lens, GSD is `z × 3 µm / 6 mm = 0.5 z` mm/px:

| Range | GSD | 120 mm tag spans | Cells per px | Verdict |
|---|---|---|---|---|
| 1 m | 0.50 mm/px | 240 px | 24 px/cell | Robust |
| 2 m | 1.00 mm/px | 120 px | 12 px/cell | Robust |
| 5 m | 2.50 mm/px | 48 px | 4.8 px/cell | At the comfortable limit |
| 8 m | 4.00 mm/px | 30 px | 3 px/cell | Detection floor; not relied upon |

A 40 mm plant-ID QR at 0.5 m sits at 0.25 mm/px, i.e. 160 px across; a version-2 QR (25 modules) then has 6.4 px per module, which is comfortable.

**Pose accuracy, which is what actually gates row entry.** With corner localisation at σ ≈ 0.2 px, lateral error is `0.2 × GSD` and range error is approximately `z² · σ_px · p / (f · s)` for tag size `s`:

| Range | Lateral error | Range error (120 mm tag) | Yaw error |
|---|---|---|---|
| 1 m | 0.10 mm | 0.8 mm | <0.5° |
| 2 m | 0.20 mm | **3.3 mm** | ~1° |
| 5 m | 0.50 mm | **21 mm** | ~2–3°, strongly dependent on viewing obliquity |

Yaw from a planar tag degrades with range and with how square-on the tag is viewed, which produces a concrete operating rule: **the yaw fix for row entry is taken at ≤1.5 m from the marker and within 20° of normal**. That is what makes the main proposal §3.5 gate — refuse entry and raise `ROW_ENTRY_FAILED` if the heading residual exceeds 3° after two attempts — a measurement the sensor can actually support rather than a hope.

**Maintenance is part of the specification.** Tags fog, get sprayed with fertigation residue and get knocked. Tag and camera-window cleaning is weekly; **a tag read-rate below 90 % on a row raises a maintenance event**; tags are printed on a non-absorbent substrate with a laminate rated for hypochlorite exposure; and every tag carries a human-readable row and slot ID so that a failed read is diagnosable by a person standing in front of it.

### 7.7 Localisation error budget and the degeneracy rule

The budget of record is the main proposal §3.5 and this section does not restate it in full. Three points belong here because they are sensor properties:

| Axis | Source | Budget | Binding term |
|---|---|---|---|
| Along-row | Wheel odometry between tag fixes, RSS with the tag read error | **±40 mm (1σ), ±120 mm (99 %)** over a 10 m tag interval | Rolling-radius error at 1.0–1.5 % of distance, i.e. 100–150 mm over 10 m worst case — the tag interval, not the encoder, sets this |
| Lateral | Row-following on gutter legs and plant rows | **±20–30 mm** | Feature extraction on a moving, self-similar canopy; the gutter leg is the robust feature and the support wire is not |
| Heading | Row-following plus tag yaw fixes | **±0.5°** | Tag obliquity at range (§7.6); gyro bias contributes under 0.1° per row (§7.3) |

Against a plant index pitch of 0.25–0.33 m, half-pitch is 125–165 mm, so the along-row budget closes — **but only just, and only with the tags**. Any traverse whose odometry-to-tag residual exceeds **120 mm over a 10 m segment** has its data flagged `index_suspect` and withheld from the growth models; mis-indexing is treated as a correctness bug, not as noise.

**The degeneracy rule, stated as architecture.** LiDAR-inertial odometry alone in a long, repetitive, geometrically degenerate corridor with moving foliage and condensing optics is a known failure mode, producing along-corridor drift and dynamic-point contamination. The answer is never to rely on a single modality along any one axis:

- **Along the row:** wheel odometry plus tag fixes — both well-conditioned along the corridor.
- **Across the row:** row-following from the forward depth camera and the LiDAR's near-field returns — well-conditioned laterally.
- **At farm level:** LiDAR map matching where geometry is rich — head-house, main paths, row heads, block ends — with the safety scanners as a second horizontal layer.
- **Divergence detection:** filter residual, IMU consistency, and wheel-versus-LiDAR speed disagreement each demote their source; **if two of the three independent sources are unavailable, the machine stops and raises an event rather than guessing.**

### 7.8 Safety sensing and protective-field sizing

The safety function table of record is the main proposal §3.7 (SF-01 to SF-14) and the control architecture is §11 of this document. What belongs here is the sensor selection, the field arithmetic, and an honest statement of where the available hardware does not meet our own environment of record.

**Standards frame.** ISO 3691-4 for the driverless-truck behaviours (travel-path monitoring, personnel detection, braking performance, automatic charging), ISO 13849-1 with an explicit PL per function, ISO 18497-1/-2/-3 for the agricultural-automation context, IEC 61496-3 for the scanner type rating, and ISO 13855 for the field-depth calculation below. The risk assessment per EN ISO 12100 determines the PLr for every function, and until it is performed the scanner selection is **provisional** — which is how it is marked in §13, rather than frozen.

**Protective-field depth, computed.** Field depth `S = v·(t_scan + t_logic + t_brake) + d_brake + C_meas + C_ground`, where `d_brake = v²/2a` and deceleration is capped at **1.5 m/s² by stability**, not by friction, on a vehicle with a 0.42 m centre of gravity and a 1.2 m wheelbase (main proposal §3.7). Scanner response time is taken as 120 ms for a two-scan multiple-sampling configuration — **this figure is unverified for any specific device and must be read from the chosen scanner's datasheet**; it scales the first term directly.

| Case | v | Reaction (scan+logic+brake) | Reaction travel | d_brake | C_meas | C_ground | **Required field depth** |
|---|---|---|---|---|---|---|---|
| Main path, transit | 1.0 m/s | 120 + 30 + 60 = 210 ms | 210 mm | 333 mm | 100 mm | 50 mm | **693 mm** |
| Main path, reduced | 0.6 m/s | 210 ms | 126 mm | 120 mm | 100 mm | 50 mm | **396 mm** |
| In-row | 0.3 m/s | 210 ms | 63 mm | 30 mm (1.5 m/s² stability cap, which is below the µ 0.2 friction limit of 1.96 m/s²) | 100 mm | 50 mm | **243 mm** |
| Reverse-out | 0.3 m/s | 210 ms | 63 mm | 30 mm | 100 mm | 50 mm | **243 mm**, rear field |

Two consequences. First, the **0.70 m front field at full transit speed is only available where the mapped free width allows it**, so speed-zone switching is driven from the farm map: 1.0 m/s only on main paths with the field clear, 0.6 m/s where it is not, and 0.3 m/s in row. Second, the **0.25 m in-row field fits inside a 0.75–0.90 m path**, which is the arithmetic reason in-row speed is capped at 0.3 m/s — it is a field-geometry constraint before it is a comfort one. Both match the main proposal §3.7 stopping-distance table (68 mm in-row on wet film, 483 mm on the path at 1.0 m/s, against specified limits of 150 mm and 600 mm), with the difference between those stopping distances and the field depths above being the ISO 13855 reaction-travel and tolerance terms, which the stopping-distance figures do not include.

**Vertical coverage, which a single scanner cannot provide.** A single base-mounted 2D scanner cannot see a person standing in a 0.8 m row at torso height, and it will be smothered by foliage. The specification is therefore **two vertically stacked scanning planes — about 150 mm for feet and about 1,100 mm along-row for torso — plus two 60 GHz FMCW radars for foliage-tolerant presence, plus non-safety stereo torso classification as a supervisory layer** (SF-01). A machine that reverses out of rows cannot be protected by a front scanner alone, so the rear scanner is mandatory and not an option (SF-02).

**Where the hardware does not meet our own specification, stated plainly.** Our environment of record is 15–45 °C and 40–95 %RH **with condensation**. Safety laser scanners in this class are commonly rated **non-condensing** — one 2D safety rangefinder family carries −10 to +50 °C "no frost", 95 %RH "no condensation", IP65. If that is the chosen device, it is **out of specification on the one environmental parameter that our own risk register lists as a high risk** (condensation on optical windows). We do not paper over this. The admissible resolutions are:

1. A **qualified conditioned housing** — heated optical window closed-loop to 3–5 K above dew point, dry-air purge, drip shroud — with the **manufacturer confirming the rating with that housing fitted**. Without that confirmation the device is still out of specification, and a self-declared housing does not substitute for it.
2. Escalate to a scanner family explicitly rated for condensing or outdoor service, accepting the mass, power and envelope consequences.
3. Where neither is available, **reduce the claimed safety performance and compensate administratively** — lower speed limits, the portable row-mouth interlock beacon, and the per-row occupancy service in the main proposal §3.7 — and say so in the safety file rather than in a footnote.

No safety-scanner candidate is specified here on verified figures: no manufacturer specification is cited for the leading safety laser scanner family, so **protective-field range, scan angle, response time, PL/SIL rating and IP rating are all unverified and no figure is quoted from it** ([nanoScan3 catalogue page](https://www.sick.com/us/en/catalog/products/safety/safety-laser-scanners/nanoscan3/c/g568648)). This is a Phase 1 selection with the risk assessment as its gate, and it is the right place to note that for the one commercial greenhouse robot known to have scaled from a single unit into repeat production, **certifiable safety functions and documentation mapping to regional standards were the gating item** ([Beckhoff / Four Growers](https://www.beckhoff.com/pt-br/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html)). The safety case is the schedule risk on this programme, not the AI.

**Human coexistence is the headline capability, and it is a safety claim.** The first commercial autonomous de-leafing robot for tomato is described as "the first robot on the market that can move around a greenhouse independently alongside employees" ([Priva Kompano](https://www.priva.com/blog/horticulture/kompano-automated-leaf-cutting-robot)). That sentence is a statement about safety engineering, not perception, and it is the bar this section is written against.

### 7.9 Stability, tilt and the sensing that gates the mast

The dominant hazard on this machine is not collision. It is a 4 m mast with an arm reaching 1.3 m laterally on a 370 kg wheeled vehicle standing on soft, crowned ground. The sensing that gates it:

| Function | Sensing | Threshold | Reaction |
|---|---|---|---|
| Transit interlock (SF-10) | Mast-height proof, arm-stowed proof, legs-stowed proof | Mast below **1.5 m**; arm inside the chassis envelope | Drive inhibited above creep speed otherwise |
| Mast permissive (SF-12) | Four leg position switches, **four leg load cells**, suspension lock proof, IMU level | All legs made; tyres carrying **≤15 %** of gross mass; chassis level to **≤0.5°** pitch and roll | Mast raise inhibited; on loss during work, arm stop and mast retract |
| Ground-firmness proof | Per-leg load cell | Contact at ≥200 N; **a reading below 400 N indicates soft ground under that corner** → retract, move 0.3 m, re-attempt once, then flag the station | The only honest way to know whether the ground under this particular leg, today, will hold |
| Leg-zone clear (SF-13) | Safety scanner zones around the four leg footprints, before and during extension | Any intrusion | Leg motion inhibited or stopped |
| Tilt (SF-07) | **Dual-channel rated inclinometer** plus the IMU, referenced to the surveyed slope of that row | Deviation >1.5° pitch, >1.0° roll, or >3°/s rate; absolute hard limit 10° stops the drive; **0.5° during leg-supported work** | Arm stop, mast retract |

Two sensing points are worth drawing out. First, **the thresholds are deliberately wide while driving and narrow while working**: a tyred vehicle genuinely pitches and rolls crossing a hose or a film fold, and an interlock that fires on every hose crossing would be defeated in the field within a week. On the legs the chassis has no business moving at all, so 0.5° is appropriate there. Second, **tilt monitoring cannot ride on the non-safety chassis IMU**; it needs the rated dual-channel inclinometer (N5) with its own PL assigned from the risk assessment, and the IMU is a plausibility cross-check, not the channel of record.

### 7.10 Time synchronisation across the navigation and imaging sensors

| Item | Specification |
|---|---|
| Domain | **PTPv2 (IEEE 1588-2008)** across LiDAR, mast cameras, the mast-head node and the farm edge server. Verified native on the Mid-360 over its 100BASE-TX port ([Mid-360 specs](https://www.livoxtech.com/mid-360/specs)) |
| Grandmaster | The farm edge server for the farm domain; the robot's carrier NIC for the on-robot domain, **if** it supports hardware timestamping |
| **The known weak point** | **No candidate carrier board datasheet states IEEE 1588 hardware timestamping.** Software-only PTP on a Jetson gives millisecond, not microsecond, sync. R12 therefore rests on an unverified part |
| Designed-in fallback | An external PTP-capable switch as boundary clock, **plus the hardware trigger line distributed by the vision-sync board as the real time base** for anything that must be simultaneous. This is designed in from P1, not adopted after a late board change |
| Target skew | <50 µs network-wide; <1 µs intra-stack from the shared hardware trigger |
| Verification | Commissioning measures it: a single strobe flash imaged by all four mast cameras, plus a PTP round-trip measurement, with **the measured skew recorded in the commissioning report**. We quote the measured number, not the datasheet one |
| Fixed IoT nodes | NTP via the gateway; ±1 s is sufficient at minute-scale sampling (§9) |

### 7.11 Minimal site preparation this sensing implies

Because there is no guideway, the navigation sensing imposes a short, bounded list of physical work on the farm — and it is genuinely short, which is the point of the wheeled decision:

| Item | Scope |
|---|---|
| Row-head and row-end markers | One AprilTag post per row end, 120 mm tag, 1.0–1.4 m height, outside the crop encroachment envelope |
| Plant-ID tags | 40 mm QR every 5–10 m along each row on gutter legs or slab clips; RFID from Phase 2 |
| Row-end magnets | Magnet and reed target at each row end, for the perception-independent drive permissive |
| Hose-crossing protectors | At fixed lay-flat and garden-hose crossings, so the pitch transient stays inside the tilt interlock's driving thresholds |
| Light levelling or compaction | **Main path only**, and only where the survey's penetrometer reading and a loaded push test on a wheel of the robot's own size and inflation pressure find it very soft |
| Dock apron | Concrete or compacted pad with a low kerb on three sides, and a dock AprilTag |
| Surveyed point-cloud map | One LiDAR survey of head-house, main paths and row heads, with a surface tag and a measured slope per row block |

No rails, no funnels, no ramps, no row-mouth hardware, no continuous metallic run along the rows.

### 7.12 Open items for §7

1. **Safety laser scanner** — variants, protective-field range, scan angle, response time, PL/SIL and IP rating all unverified; no manufacturer specification is cited for them. No figure is quoted and the §13 line is marked provisional pending the EN ISO 12100 risk assessment.
2. **Condensing-environment rating for the chosen scanner**, with a conditioned housing, confirmed by the manufacturer — or the escalation path in §7.8.
3. **ICM-42688-P figures** to be confirmed against the TDK datasheet before they are quoted as specification rather than as a comparison.
4. **Hardware PTP timestamping** on the candidate carrier boards — unconfirmed on every one; the §7.10 fallback is the design position until one is confirmed.
5. **Greenhouse-specific LiDAR-SLAM literature** — none retrieved. This is the largest evidence gap behind the LiDAR choice and is handled by the multi-modality rule in §7.7 rather than by a citation.
6. **Ouster Rev7-versus-Rev8 decision**, including PTP behaviour and the firmware-generation boundary, before any multi-unit build.
7. **RoboSense, Unitree and SLAMTEC alternatives** — no data retrieved; no comparison claim is made about them.
8. **ROS 2 driver maturity** for the chosen safety scanner's diagnostic channel — to be confirmed; the safety function itself never depends on it.

## 8 Plant and environment sensors

### 8.0 What this section owns, and the three rules it is built on

This section specifies the **non-imaging measurement chain**: the micro-climate stack on the robot's mast, the contact sensors carried on the tool heads, the thermal measurement chain and its reference emitter, and the fixed reference-plant and root-zone instruments. Cameras, lenses, illumination and the imaging interface plane are in §6; navigation and safety-rated sensing in §7; the radios, nodes and gateways that carry the fixed measurements are in §9; the supply domains, converters and the measurement-domain isolation barrier in §10; the parts list in §13; the test rows in §15.

Three rules govern every choice below, and each one is a design constraint rather than a preference.

1. **The fixed layer establishes the envelope; the robot establishes the individual.** Anything that must be known continuously (VPD, CO₂, substrate water content and EC, drain, leaf-wetness hours) sits on a fixed node and keeps reporting with the robot in the shed. Anything that must be known per plant (stem diameter, leaf temperature, chlorophyll, lesion state) is a robot measurement on the farm's single machine, delivered on the imaging cycle of main proposal §5.0 — three to four days per full house on the 2 ha design case, two days on the reference blocks. No measurement in this section assumes a daily per-plant visit.
2. **Every thermal frame carries a temperature-controlled reference emitter in-frame, or its data is not decision-grade.** Uncorrected thermal IR leaf measurement is historically accurate only to about 2 °C because of emissivity and background terms, while dual-reference methods reach ±0.23 °C on surface temperature and ±0.25 °C on leaf-to-air difference ([dual-reference leaf thermometry](https://pmc.ncbi.nlm.nih.gov/articles/PMC6476550)); temperature-controlled reference panels cut a UAV study's ambient-driven error from 9.29 °C to 1.68 °C ([reference-panel correction](https://pmc.ncbi.nlm.nih.gov/articles/PMC7308974)). This is the single highest-leverage electronics requirement in the section, and it requires one emitter per thermal channel, not one per machine (§8.3).
3. **Every contact sensor is a mechanical disease vector.** The calliper, the thermal contact pad, the optical clamp and the leaf punch touch sap on successive plants, and tobamoviruses are mechanically transmitted. The electronics consequence is that each tool head carries an identity, a contact-event log and a sterilisation-cycle interlock (R18), and that routine contact sensing is restricted to the reference subset of 200–400 designated plants per main proposal §5.1.7. The instrumented sterilisation station that enforces this is specified with the tool electronics; this section specifies only the sensing channels and the per-measurement provenance each one must write.

A fourth, quieter rule runs through §8.1 and §9.6: **in a 40–95 % RH house with 6–10 °C morning swings, the coldest surface in the block is the robot's own sensor housing**, and condensation on a bare sensing die reads 100 %RH for hours. Every humidity-exposed element in this section is therefore a filter-membrane part in a ventilated or aspirated housing, never a bare die.

### 8.1 On-robot mast micro-climate stack

Because the single robot traverses every path, it is the highest-leverage climate instrument on the farm — but only if the measurement is made in a way that the sensor's response time permits. The stack is mounted on the mast at a fixed height relative to the mast carriage, with the aspirated head on a short boom that puts the intake clear of the mast's own thermal plume and out of the direct solar beam.

| # | Measurand | Reference part class | Accuracy (manufacturer figure) | Response τ in the aspirated head | Interface | Supply domain | Verification status |
|---|---|---|---|---|---|---|---|
| 1 | Air T, primary | SHT45-AD1F (filter membrane) | ±0.1 °C typ., 0–75 °C | 2–5 s | I²C, isolated | 3.3 V meas. | Manufacturer datasheet v7.3 ([SHT4x](https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf), [AD1F variant](https://sensirion.com/products/catalog/SHT45-AD1F)) |
| 2 | RH, primary | SHT45-AD1F | ±1.0 %RH typ., 25–75 %RH | 8–15 s | I²C, isolated | 3.3 V meas. | as above |
| 3 | Air T/RH, independent reference | HMP110-class probe | ±0.2 °C / ±1.5 %RH class | 15–20 s | analogue or Modbus | 12 V | **Unverified** — class figure; to be confirmed against the manufacturer's document for the exact SKU before the §13 parts-list freeze |
| 4 | CO₂ | GMP252-class NDIR | ±(2 ppm + 2 % of reading) class | ~20 s (τ63) | analogue + Modbus | 12 V | **Unverified** — class figure, to be confirmed against the manufacturer's document before the §13 freeze; this is the calibration reference class against which the node fleet is trued (§9.1) |
| 5 | PAR (PPFD) | Full-spectrum quantum sensor, self-powered 0–40 mV output | ±5 % class | < 1 s | differential 24-bit ADC | passive | **Unverified** — class figure. The spectral-error and calibration-source statement is read from the manufacturer's document for the exact SKU before any LED spectral correction is applied |
| 6 | Air velocity | 2-axis ultrasonic anemometer | ±0.1 m/s or ±3 % of reading, whichever is greater | ~1 s | RS-485 | 12 V | **Unverified**; the practical floor is the point below which a polyhouse airflow reading stops being meaningful (~0.05 m/s), not the datasheet resolution |
| 7 | Leaf wetness, travelling reference | PHYTOS 31 dielectric | onset/duration; counts, not a physical unit | equilibrium measurement, see §8.2 | 2.5–5.0 V excitation, analogue | 5 V meas. | [PHYTOS 31 manual](https://publications.metergroup.com/Manuals/10386_PHYTOS31_Pages.pdf) |
| 8 | Dew point | derived from 1 and 2 | ±0.3 °C at 80–95 %RH (propagated from ±0.1 °C and the ±1.5 %RH that applies above 75 %RH) | — | computed | — | Drives the heated-window and purge logic in §6 and the pass-deferral rule |
| 9 | Aspiration | 12 V brushless fan, 1.2 W, replaceable intake element | ≥ 3 m/s through-flow at the sensing die | — | PWM + tach | 12 V | Element cadence 2 weeks; tach monitored, a stalled fan invalidates channels 1–3 |

**Spatial resolution while driving, stated honestly.** At the in-row imaging speed of 0.2–0.4 m/s, a sensor with time constant τ resolves structure no finer than 3τ of travel; at a 0.3 m/s nominal that is 2–5 m for air T, **7–14 m for RH**, ~18 m for CO₂, ~1 m for PAR and air velocity. A driven pass therefore yields a *bay-scale* T/RH/CO₂ profile and a genuinely high-resolution PAR and airflow profile. Driven readings are retained but carry a `RESPONSE_LIMITED` flag with their effective spatial resolution attached, and are never used to raise a drift alarm against a fixed node.

**The vertical map comes from stationary dwells, and the electronics must support the sequence.** One station per bay, four heights (0.5 / 1.5 / 2.5 / 3.5 m), 50 s dwell at each (3–5τ for the slowest channel). The 3.5 m point is above the drive-with-mast-lowered interlock height of R17, so each station runs: stop, deploy and level the four stabiliser legs on the IMU (~20 s), step the mast (3 × ~10 s), dwell 4 × 50 s, retract (~15 s) ≈ **265 s per bay**; 24 bays is 6,360 s of station time, and with row-head turning and inter-bay transit on wheels ≈ **2 h of machine time per dwell round**, which is the dwell line in the main proposal's day budget. Two electrical consequences: the aspiration fan, the NDIR warm-up and the ADC must be live and settled through a 265 s stationary window on every bay (the climate group draws ~7 W through those windows, ≈ **12.4 Wh per round**, inside the §5.1.10 payload allowance of 12 W average), and **the measured chassis attitude is written with every dwell reading**, because an unlevelled tyred chassis on soft ground puts a systematic height and tilt error into the vertical profile that no amount of sensor accuracy recovers.

#### 8.1.1 Measurement front end and signal integrity

The climate stack and the tool-mounted analogue chains sit in the **measurement domain** of §1.1 — 5 V/3.3 V locally regulated from 12 V, SELV, galvanically isolated, with a separate star return. They are the first victims of inverter common-mode noise from the traction and arm drives, so the front end is specified rather than assumed:

| Element | Specification | Why |
|---|---|---|
| ADC | 24-bit delta-sigma, differential, 6+ channels, internal PGA, ADS124S0x-class | PAR self-powered output is 0–40 mV; a 24-bit converter over a ±40 mV range gives a noise-limited resolution four orders of magnitude below the sensor's own ±5 %, so the sensor, not the chain, is the limit |
| Voltage reference | 2.5 V, ≤ 5 ppm/°C, buffered | 15–45 °C ambient swing must not appear as a PAR or dendrometer drift |
| Input protection | RC + TVS per channel, 10 Hz single-pole anti-alias ahead of the ADC | Strobe discharge transients (§6) and contactor coil kick |
| Excitation | Switched, sensor-specific: 2.5–5.0 V for the dielectric wetness channel, pulsed only during conversion | Continuous excitation on a dielectric sensor both wastes charge and polarises the substrate |
| Cable | Shielded twisted pair, shield bonded at the front-end end only, ≤ 3 m to the mast front end | Prevents the shield becoming the return path for drive common-mode current |
| Digital sensor buses | I²C held under 300 mm, or run as a local I²C island behind an isolated bridge; anything longer is RS-485 or SDI-12 | A multi-metre I²C run on a moving mast beside a 48 V inverter is not a bus, it is an antenna |
| SDI-12 rule | **SDI-12 sensors are permitted on the robot and on mains-powered nodes only**, never on a battery node | SDI-12 logic levels require the sensor to be held continuously above ~3.9 V, which is documented for the weather-station class part in [the ATMOS 41 manual](https://library.metergroup.com/Manuals/20937_ATMOS41_Gen2_Manual_Web.pdf) and is incompatible with the node energy budget in §9.5 |
| Provenance | Every scalar carries UTC time, pose, bay/row/slot, plant ID where applicable, calibration-set hash and quality state | This is what makes the series usable in year three, and it is an electronics requirement because the timestamp is applied at the front end, not in the cloud |

#### 8.1.2 VPD error propagation — worked, because VPD is what the Farm Brain steers on

VPD is derived, not measured, so the sensor accuracies above have to be propagated. One detail is carried explicitly because it decides the high-humidity row: the ±1.0 %RH typical figure for the primary part is specified over **25–75 %RH**, and the tolerance widens to roughly ±1.5 %RH at the top of the range, so the morning high-RH case below is propagated with ±1.5 %RH rather than ±1.0 %RH. Using the Tetens form `es = 0.6108 · exp(17.27 T / (T + 237.3))` kPa and `VPD = es(T) · (1 − RH/100)`:

| Case | T | RH | es(T) | VPD | ∂VPD/∂RH | ∂VPD/∂T | Combined (RSS) | As % of VPD |
|---|---|---|---|---|---|---|---|---|
| Mid-range, aspirated head (±0.1 °C, ±1.0 %RH) | 25.0 °C | 80 % | 3.167 kPa | 0.633 kPa | 0.0317 kPa/%RH | 0.0377 kPa/K | **±0.032 kPa** | **5.0 %** |
| Same sensors, naturally ventilated shield with a +1.0 °C radiation bias | 25.0 °C | 80 % | 3.167 kPa | 0.633 kPa | as above | as above | **±0.049 kPa** | **7.8 %** |
| High-humidity morning, aspirated head (±0.1 °C, **±1.5 %RH** above 75 %RH) | 20.0 °C | 95 % | 2.338 kPa | 0.117 kPa | 0.0234 kPa/%RH | 0.0073 kPa/K | **±0.035 kPa** | **30 %** |
| Low-humidity afternoon, aspirated head | 32.0 °C | 55 % | 4.755 kPa | 2.140 kPa | 0.0476 kPa/%RH | 0.1193 kPa/K | **±0.049 kPa** | **2.3 %** |

Three conclusions follow, and they are design decisions rather than observations. **(a)** At high RH — exactly the Botrytis and condensation window the system exists to manage — VPD uncertainty is about 30 % of the value and is dominated entirely by the RH term; no humidity sensor in this class changes that, so high-RH decisions are taken on measured leaf wetness and dew-point margin, not on a VPD threshold. **(b)** A 1 °C radiation bias in a naturally ventilated shield introduces more VPD error than the entire sensor specification, which is why the robot's head is aspirated and the battery nodes of §9 are cross-calibrated against it rather than trusted in isolation. **(c)** The ±1.0 %RH class part (rather than a ±2–3 %RH part) is load-bearing: at the mid-range case, a ±3 %RH sensor would give ±0.095 kPa, 15 % of VPD, which is not a control-grade input.

### 8.2 Tool-mounted contact sensing

The contact cluster rides on the tool heads of the manipulation subsystem. Each head is an addressable node on the isolated **CAN-FD** segment of §1.2 with a local 3.3 V measurement island, a head serial number in a secure element, and a contact-event counter that the sterilisation interlock reads. Cycle times below are the measurement window only; indexing, rinse and air-blow add 4–6 s per plant and are charged against the work-pass budget.

| Channel | Part class | Measured quantity and accuracy | Measurement window | Interface | Honest limitation |
|---|---|---|---|---|---|
| Stem diameter | Linear-encoder calliper, 1 µm encoder, closed-loop clamp force **1.00 ± 0.10 N** from a 0–5 N load cell with 0.01 N resolution | ±0.1 mm repeatability at fixed force; force and timestamp recorded with every reading | 2–3 s | CAN-FD head node | Absolute diameter is a *force-dependent* measurement on a turgid stem; without the recorded force the number is not comparable between visits, so force is part of the record, not metadata |
| Leaf temperature, contact | Thin-film NTC on a compliant pad, 4-wire | ±0.2 °C after two-point calibration | 4–8 s to equilibrium | ratiometric ADC | Contact itself perturbs leaf energy balance; used as the **truth channel for the radiometric chain on reference plants**, not as a population measurement |
| Leaf temperature, radiometric close range | 32×24 uncooled FIR array (MLX90640-class) with an on-tool reference emitter | spatial leaf-vs-air map; see the budget in §8.3 | < 1 s | I²C island | Uncooled arrays drift with their own core temperature; a published build on this part validated against a porometer reported adequate accuracy for canopy water-stress work ([canopy thermal validation](https://cienciasagricolas.inifap.gob.mx/index.php/agricolas/es/article/download/4097/8571/45402)), and a comparable core lost about 1 °C beyond 1.8 m standoff ([standoff degradation](https://pmc.ncbi.nlm.nih.gov/articles/PMC7762989)) — which is tolerable only because this channel works at 0.05–0.30 m. Manufacturer specification table **unverified** |
| Chlorophyll | Transmittance clamp, factory-calibrated **linear in µg·cm⁻²** (Dualex-class), closed on the lamina against a compliant platen at controlled pressure | linear physical units; see the deviation note below | 6–10 s | serial to head node | A transmittance clamp must close a calibrated optical gap on a flat lamina. On a moving canopy this is a pinch-injury risk to the leaf, which is why it is restricted to the reference subset |
| Light-adapted fluorescence | OEM PAM module with a defined actinic level, actinic PPFD at the leaf recorded per reading | Fq′/Fm′, ΦPSII, ETR, NPQ | 8–15 s | serial to head node | Dark-adapted Fv/Fm needs 20–30 min of dark adaptation and **cannot** be obtained in a daytime visit; it is a night-pass measurement on 20–40 reference plants with a dark-adapting cuvette |
| Free water on the lamina (`LEAF_WET` gate) | Two gold-plated traces on the clamp platen, AC impedance measurement | binary wet/dry plus a conductance value | < 0.2 s | head node ADC | **This is not a leaf-wetness measurement.** Dielectric leaf wetness is an equilibrium quantity on a leaf-mimicking surface whose reading depends on mounting angle and height ([PHYTOS 31 manual](https://publications.metergroup.com/Manuals/10386_PHYTOS31_Pages.pdf)); a two-second clamp cannot produce a comparable number. Its only job is to invalidate the thermal, fluorescence and chlorophyll readings taken on a wet leaf. Quantitative wetness-hours come from the fixed nodes of §9 |
| Clamp force / contact confirmation | 6-axis F/T at the wrist, 0.1 N resolution, plus the head load cell | confirms contact before any reading is accepted | continuous | CAN-FD | A reading taken without confirmed contact is written `INVALID`, not imputed |
| Leaf punch sampler | Single-use indexed tips, 24-well cassette, per-well plant ID written at ejection | chain of custody per sample | 5–8 s | head node + cassette ID reader | Electronics obligation is the custody record and the tip-present interlock, nothing more |

**Why the chlorophyll clamp is the linear class and not the common fixed-band meter.** The wrist cluster carries the **linear µg·cm⁻² clamp class** rather than SPAD-502-class optics, because the SPAD-502 response to leaf chlorophyll is non-linear and the linear instrument class outperformed both SPAD-502 and CCM-200 for actual leaf chlorophyll across four crops with a single conversion function ([linear clamp comparison](https://pmc.ncbi.nlm.nih.gov/articles/PMC3666089), [SPAD transmittance bands and non-linearity](https://pmc.ncbi.nlm.nih.gov/articles/PMC6277906)). The crop set matters here: in sweet pepper, the closest published crop to the client's capsicum, the fixed-head 660/940 nm meter class was the *least* accurate of the three compared (R² 0.76 against 0.85 and 0.87) ([pepper meter comparison](https://agris.fao.org/search/en/records/6473aa5e96fdec8b71b49584)). The resulting architecture is the one the published work supports: **the clamp is the ground-truth and labelling instrument on the reference subset and in the agronomist's hand, and the population-scale chlorophyll and nitrogen proxies are inferred from the multispectral channel of §6, regressed against those clamp readings and published with the conversion** — the way the inter-meter literature does it ([published inter-meter regression](https://pmc.ncbi.nlm.nih.gov/articles/PMC6277906/table/T3), [multi-meter cross-calibration against destructive chlorophyll](https://eprints.soton.ac.uk/467917/1/1_s2.0_S0168192322002489_main.pdf)). This keeps a fragile mechanism on a short leash without dropping the measurement.

### 8.3 The thermal chain and the in-frame reference emitter

There are **three radiometric thermal channels** on the machine: the mast radiometric camera (§6), and one close-range array per arm tool head (§8.2). Rule 2 of §8.0 applies per channel, so the parts list carries **three reference emitters, not one**.

| Element | Specification |
|---|---|
| Reference emitter | Peltier-stabilised blackbody plate, ε > 0.95, PT100 embedded, setpoint tracked to **±0.1 °C**, 25 × 25 mm minimum apparent size, positioned to fall inside every frame of its channel |
| Emitter power | 4–6 W average per emitter at a 10 K differential from ambient, 12 W peak during pull-in; three channels ≈ 15 W average, carried in the payload budget of §10 |
| Emitter placement | Mast channel: on a fixed stub in the lower corner of the field. Tool channels: on the clamp jaw, inside the array's field at the working standoff |
| Window | DLC-coated germanium, field-replaceable, **no silver-based IR coatings** — sublimed sulphur from the mildew vaporisers attacks silver |
| Emissivity handling | Leaf ε = 0.96 ± 0.015 applied as a declared constant; the uncertainty is carried in the budget rather than hidden in a corrected number |
| Air temperature pairing | Leaf-to-air ΔT is formed against the **aspirated** air temperature of §8.1 at the same location and time, never against a bay node reading taken 15 m away |

The uncertainty budget is the main proposal's §5.1.5 budget, carried here because the electronics choices are what set three of its rows:

| Error term | Magnitude | Contribution to leaf T |
|---|---|---|
| NETD (20 mK), 4-frame average | 20 mK | 0.01 °C |
| Detector/ambient drift, **no in-frame emitter** | ±2.0 °C | — (unusable) |
| Detector drift **with** the emitter above | — | 0.30 °C |
| Leaf emissivity uncertainty (±0.015) | — | 0.40 °C |
| Reflected LWIR from glazing, structure, heating pipes (T_surr ±10 °C, 1−ε = 0.04) | — | 0.40 °C |
| Leaf angle / directional emissivity beyond 40° incidence | — | 0.35 °C |
| Window and lens transmission uncertainty | — | 0.20 °C |
| Atmospheric path, 0.6 m at 90 %RH | — | < 0.10 °C |
| **RSS, absolute leaf temperature** | | **±0.75–0.80 °C (1σ)** |
| **Day-over-day trend, same plant, same pose, same calibration set** | | **±0.25–0.30 °C** |
| **Leaf-to-air ΔT** (RSS with aspirated air T at ±0.15 °C) | | **±0.80 °C absolute, ±0.30 °C trend** |

**R15 is met on the differential and trend channel, not on absolute leaf temperature, and no decision uses the absolute figure.** That distinction is stated here because the two numbers are easy to conflate: absolute leaf temperature is a ±0.75–0.80 °C quantity on this machine, while the leaf-to-air ΔT *trend* on the same plant, pose and calibration set closes inside the ±0.5 °C that R15 requires because the emissivity, reflected-background and window terms are common-mode and cancel. The error-budget table in §15.1 is the verification artefact for that claim, and the contact NTC channel of §8.2 on reference plants is what proves it on site. We do not headline CWSI: it was developed for advective field crops with VPD-based non-water-stressed baselines, and in a humid, low-advection polyhouse it is weakly diagnostic without site- and crop-specific baselines plus wet and dry reference surfaces — which is why those reference surfaces are mounted on the fixed reference-plant stations of §8.4.

### 8.4 Fixed reference-plant stations

Two sets of four plants on the 2 ha design case (8 plants), sited in the two reference blocks that run on the 2-day loop. These are wired, mains- or PoE-powered stations: they carry continuous, high-resolution physiology that a 3–4 day robot visit cycle cannot produce, and they are the calibration anchor for the population-scale vision measurements.

| Channel | Part class | Specification | Sampling | Interface |
|---|---|---|---|---|
| Stem micro-variation | DD-S-class dendrometer, quick-mount frame, designed for stems under 5 cm and herbaceous plants | **±2 µm at the class level; the numeric resolution, accuracy and temperature coefficient are unverified** and are read from the manufacturer's manual before any resolution figure is quoted in §13. The temperature coefficient is the one that matters: a steel quick-mount frame over a 10 K day swing moves a comparable fraction of the daily shrinkage amplitude, so the frame material and a frame temperature channel are specified with the sensor | 300 s | analogue DC mV into the 24-bit front end of §8.1.1 |
| Sap flow | Heat-balance or heat-ratio class | **Unverified** — specification to be established for a named part class; carried as a research option in the de-scoped node set of §9.1 | 300 s | analogue / RS-485 |
| Wet and dry thermal references | Water-saturated and dry leaf mimics with embedded PT1000 | ±0.2 °C | 60 s | ratiometric ADC |
| Leaf wetness at **wound height** | PHYTOS 31 at a fixed 45° at the de-leafing and truss-pruning height | onset/duration | 60 s | analogue |
| Contact leaf temperature | Thin-film NTC pad on a fixed leaf | ±0.2 °C | 60 s | ratiometric ADC |
| Plant mass | Weighing gutter interface, 4 × 50 kg stainless shear beam, **OIML C3**, cell-integrated plus gutter PT1000 compensation | 5–10 g **repeatability on a change** after 60 s averaging on a 60–150 kg live load — the quantity transpiration needs; absolute accuracy is the cell-class figure (tens of grams on a 200 kg assembly) and is not claimed as resolution. 5–10 g·plant⁻¹·h⁻¹ transpiration resolution on a 15 min window, against a 100–200 g·plant⁻¹·h⁻¹ peak | 60 s raw, 15 min aggregate | 24-bit bridge ADC, RS-485 to the node |

**The dendrometer data model is published, so we adopt it rather than invent one.** A tomato study logged stem diameter hourly at 10 cm above the ground with this dendrometer class and found that **the diameter at 03:00 is the representative daily baseline** for tomato ([tomato dendrometer methodology](https://mail.pakbs.org/pjbot/papers/1502352431.pdf)); stem-diameter variation is an established plant-water-status indicator in tomato, validated against LVDT sensors ([SDV as a water-status indicator](https://link.springer.com/article/10.1007/s00271-005-0025-5)); and combining SDV with mechanistic modelling allows inference of xylem and phloem water potential, which are otherwise unmeasurable on a commercial crop ([SDV to water potential](https://pmc.ncbi.nlm.nih.gov/articles/PMC3523646)). The two features the Farm Brain consumes are therefore defined in the firmware: **03:00 baseline diameter** and **daily shrinkage amplitude**. Two electronics consequences: the station must hold a clock good enough to attribute a 03:00 sample correctly across a power cut (§9.8), and the amplitude feature requires the full 300 s series rather than a daily uplink, so these stations are wired rather than battery nodes.

**Re-siting is a scheduled maintenance event, not a fault.** A high-wire plant is lowered and leaned weekly, so a dendrometer clamped at a fixed height drifts off its measurement point; the quick-mount frame class is specified for exactly this reason. Each re-siting writes a `SENSOR_RESITED` marker into the series so no growth model fits across the discontinuity, and the station's four plants are re-selected at each crop cycle with a new plant-ID binding.

### 8.5 Root-zone sensing and the delta-EC instrument chain

Substrate EC is the control variable the client's agronomists already steer on, and the honest instrument position is narrower than the marketing around these sensors suggests.

| Channel | Part class | Specification | Position | Interface and power |
|---|---|---|---|---|
| Substrate water content, temperature, bulk EC | TEROS 12-class stainless electrode array, SDI-12 | WC, T and bulk EC; factory calibration is for **mineral soils**, so a cocopeat calibration is mandatory ([TEROS 11/12 manual](https://data.ornldaac.earthdata.nasa.gov/public/above/Permafrost_ActiveLayer_NSlope/comp/20587_TEROS11-12_Manual_Web.pdf)) | 1 per 2 bays plus 1 per valve group | SDI-12, **wired or mains node only** (§8.1.1 rule) |
| Stone-wool alternative | GroSens-class wireless WC/EC/T, LoRa radio, IPX4 | Designed and calibrated for stone wool, not cocopeat; no pH channel; IPX4 only ([GroSens](https://www.grodan.com/product-overview/grosens)) | Only where the client runs stone wool | own radio |
| **Drip-line EC and temperature** | Inline toroidal or 4-electrode conductivity cell, PT1000 | ±1 % of reading plus temperature compensation to 25 °C; cleaning and 2-point calibration at a stated interval | 1 per mixing unit outlet | RS-485 to the fertigation node, mains |
| **Drain-gutter EC and temperature** | As above, in a flooded sump section | ±1 % of reading | 1 per irrigation section | RS-485 to the drain node, wired |
| Drain volume and drain fraction | Tipping bucket or flow sensor | per-shot volume, drain % | 1 per irrigation section | pulse input |
| Supply and drain pH | Industrial glass electrode with auto-clean where the mixing unit supports it | continuous **inline only**; electrode replacement is a planned consumable | supply and drain | isolated high-impedance pH front end, mains |
| Slab pH | Weekly manual slab-squeeze sampling to the standard protocol, entered by the client's crop registration team | weekly, sampled quantity with an explicit measurement type | per valve group | not an electronics channel |

**Delta EC now has instruments, and that is the point of this table.** Delta EC — drain or slab EC minus drip EC — is the stated control variable, and bulk substrate EC from a dielectric probe is not pore-water EC without a conversion. The chain above therefore measures **both ends of the subtraction directly** with inline cells on the drip line and in the drain gutter, so delta EC is a measured difference rather than an inference from a single bulk reading. The extension literature is blunt about the dependency this creates: an EC sensor is only as good as its calibration, and daily calibration before measuring is the standard instruction ([substrate EC practice](https://www.grodan.com/learning/ec), [pH/EC in soilless substrates](https://www.purdue.edu/hla/sites/cea/ph-ec-measurements-in-soilless-substrates/), [pour-thru methodology](https://www.extension.purdue.edu/extmedia/HO/HO-286-w.pdf), [pH and EC monitoring](https://www.canr.msu.edu/resources/ph-and-ec-monitoring)). Two inline cells with a documented cleaning and two-point calibration interval, plus the robot's scheduled grab sampling, is what makes a continuous delta-EC claim defensible.

**Continuous per-slab pH is not offered.** Glass ISE electrodes drift, need frequent two-point calibration and have a finite wet life; an in-slab probe in commercial fertigation service does not hold calibration over a crop cycle. pH is inline on supply and drain, plus weekly slab-squeeze sampling, and the digital twin records substrate pH as a weekly sampled quantity with its measurement type attached.

**Cocopeat calibration has an owner and a method.** A 10-point gravimetric calibration per coir lot — samples packed to the client's own slab bulk density, oven-dried at 105 °C for 24 h, paired with sensor readings across the working WC range, EC calibrated against a 1:1.5 volume extract on a certified bench meter — performed jointly with the client's agronomy team, repeated for each coir lot or source, with the calibration curve ID stored against every reading. Sensor placement density follows an instrumented commercial coco pepper trial that covered pH, EC and moisture at six plants and six drippers per slab ([instrumented coco substrate trial](https://www1.agric.gov.ab.ca/$department/deptdocs.nsf/ba3468a2a8681f69872569d60073fde1/a8c4299f1ebd92b787257bc7004ef42e!OpenDocument)).

### 8.6 Consolidated parts and accuracy table

Status column: **M** = figure quoted from the manufacturer's published document; **U** = figure carried from the part class and flagged for confirmation against the manufacturer's document before the §13 freeze; **D** = derived or budgeted in this document.

| Role | Reference part class | Key accuracy / resolution | Position | Status |
|---|---|---|---|---|
| Air T | SHT45-AD1F | ±0.1 °C typ. | mast aspirated head; every bay node | M |
| RH | SHT45-AD1F | ±1.0 %RH typ. over 25–75 %RH, widening to ~±1.5 %RH at the ends of the range | mast aspirated head; every bay node | M |
| VPD (derived) | — | ±0.032 kPa mid-range; ±0.035 kPa at 95 %RH (30 % of value) | both layers | D (§8.1.2) |
| Independent T/RH reference | HMP110-class | ±0.2 °C / ±1.5 %RH class | mast top; vertical profile stacks | U |
| CO₂, reference grade | GMP252-class NDIR | ±(2 ppm + 2 % of reading) class | mast; 4 mains bay nodes | U |
| CO₂, gradient mapping | SCD41 photoacoustic | **±(50 ppm + 2.5 % of reading), 400–5,000 ppm**; ASC must be disabled in an enriched house, which removes its only drift correction | optional mains nodes only | M (corrected from the datasheet; see §9.1) |
| PAR / PPFD | Full-spectrum quantum, self-powered mV output | ±5 % class | mast; every bay node | U |
| Air velocity | 2-axis ultrasonic | ±0.1 m/s or ±3 % | mast only | U |
| Leaf wetness | PHYTOS 31 dielectric | onset/duration; angle- and height-dependent, fixed at 45° by the install SOP | bay nodes; reference stations at wound height | M |
| Leaf temperature, radiometric | 640×512 radiometric core (mast); 32×24 FIR array (tools) | ±0.80 °C absolute, **±0.30 °C ΔT trend** with the in-frame emitter | mast + 2 tool heads | D (§8.3) |
| Leaf temperature, contact | Thin-film NTC pad | ±0.2 °C | tool head; reference stations | D |
| Reference emitter | Peltier blackbody, ε > 0.95, PT100 | setpoint ±0.1 °C | one per thermal channel (3) | D |
| Chlorophyll | Linear µg·cm⁻² transmittance clamp | linear physical units; population values inferred from multispectral and regressed against this | reference subset + handheld | M |
| Fluorescence | OEM PAM, light-adapted by day | Fq′/Fm′, ΦPSII, ETR, NPQ with actinic PPFD recorded | reference subset | D |
| Stem diameter, per plant | Encoder calliper at 1.00 ± 0.10 N | ±0.1 mm repeatability | tool head | D |
| Stem diameter, continuous | DD-S-class dendrometer | ±2 µm claimed, **unverified**; 03:00 baseline and daily amplitude as the features | 8 reference plants | U |
| Plant mass / transpiration | 4 × 50 kg OIML C3 shear beam | 5–10 g after 60 s; 5–10 g·plant⁻¹·h⁻¹ per 15 min | 3 weighing gutters | D |
| Substrate WC / T / bulk EC | TEROS 12-class, SDI-12 | manufacturer figures apply only after the cocopeat calibration | 18 substrate nodes | M |
| Drip and drain EC | Inline conductivity cell + PT1000 | ±1 % of reading, temperature compensated | 2 supply, 8 drain | U |
| Supply and drain pH | Industrial glass electrode | continuous inline; planned electrode replacement | 2 supply, 8 drain | U |
| Sap flow | Heat-balance class | **unverified; specification to be established if the research option is taken** | research option | U |

### 8.7 Calibration, drift and who owns it

| Item | Method | Cadence |
|---|---|---|
| Mast T/RH against travelling reference | Side-by-side in the aspirated head | monthly |
| PAR | Manufacturer recalibration | 2 years |
| CO₂ | Certified 1,000 ppm span gas with an analysis certificate, field span | annual, and after any sensor replacement |
| Thermal chain | In-frame emitter continuously; contact NTC cross-check on 10 reference leaves | continuous + daily |
| Calliper | Certified 0.01 mm gauge block at the working force | monthly |
| Inline EC cells | Two-point standard solutions, cell cleaned first | per the stated interval, monthly minimum |
| pH electrodes | Two-point buffer calibration | weekly, electrode replaced on a planned interval |
| Substrate probes | Cocopeat gravimetric curve per coir lot | per lot, and on any substrate change |
| Fixed-node audit by the robot | **Stationary 60 s dwell beside each node, 3 repeats over 3 days**; a maintenance event is raised only when the median offset exceeds 0.5 °C or 3 %RH with p < 0.05 across repeats | monthly |
| Travelling references | NABL / ISO 17025 accredited laboratory | annual; never used as working sensors |

The statistical gate on the node audit is deliberate: a single drive-past disagreement between the robot and a bay node is an artefact of the response times in §8.1, not a fault, and raising a maintenance event on it would bury the client's technician in false alarms. A **10 % rotation pool of spare nodes and sensors** of each type lets a unit be pulled for calibration without a data gap; the replacement inherits the slot ID and a calibration-transition marker is written into the series.

---

## 9 Fixed IoT network design

### 9.1 Bay definition, node set and derived counts

Everything in this section derives from **one** stated bay count and **one** stated rule per bay, so the counts can be checked rather than taken on trust. Design case: **2 ha covered area (20,000 m²), 24 bays of ~833 m²**, 50,000 stems at 2.5 stems/m² for high-wire tomato. The 1 ha and 4 ha variants scale on the same rules.

| Node type | Measurands (counted once, inside the node) | Density rule | Count, 2 ha | Transport | Power |
|---|---|---|---|---|---|
| Bay climate node | Air T and RH at **2 heights**, PAR, leaf wetness | 1 per bay | **24** | LoRaWAN | battery, or PV-assisted |
| Bay climate + CO₂ node | As above plus reference-grade NDIR CO₂ | 1 per ~5,000 m² | **4** | Ethernet | **PoE — never battery (§9.5)** |
| Vertical profile stack | T/RH/PAR/CO₂ at 3 heights | 2 reference bays | **2** | Ethernet | PoE |
| Substrate node | Substrate WC, T, bulk EC (2 probes) | 1 per 2 bays plus 1 per valve group | **18** | LoRaWAN | battery or wired |
| Drain / return node | Drain volume, drain %, inline drain EC, inline drain pH | 1 per irrigation section | **8** | wired RS-485 | mains |
| Fertigation meter node | Supply flow, supply EC and pH, per-valve shot volume, tank level | 1 per mixing unit | **2** | wired | mains |
| Weighing gutter | Plant and substrate mass | 2–4 per house | **3** | wired | mains |
| Reference-plant physiology set | Dendrometers, sap flow option, wet/dry thermal references, wound-height wetness (§8.4) | 4 plants per set | **2 sets (8 plants)** | wired | mains |
| Sticky-trap camera node | Insect morphotype counts, trap-ID barcode in frame | 1 per bay | **24** | Wi-Fi | PV + battery, or PoE |
| Outdoor weather station | T, RH, global radiation, wind, rain | 1 per site | **1** | Modbus | mains + battery |
| Climate-computer read tap | Screen and vent position, pipe T, fan state, pump pressure, setpoints | 1 per site | **1** | read-only Modbus TCP / OPC-UA | mains |
| **Total nodes** | | | **89** | | |
| LoRaWAN gateway | — | 1 per 2–4 ha plus 1 redundant | **2** | Ethernet / PoE | PoE |
| IP65 Wi-Fi 6 AP | — | 1 per 2 bays | **12** | PoE | PoE |
| **Infrastructure total** | | | **14** | | |

Two counting rules are applied explicitly, because this is where node schedules usually double-count. **(a)** Sensors inside a node are counted once with the node: the two T/RH heights, the PAR head and the wetness sensor are *inside* the bay climate node, so there are 24 bay nodes and not 48 or 58 line items. **(b)** The CO₂ nodes and vertical stacks are *separate node types with their own count*, not an upgrade applied to the 24, because their power transport differs — which is the whole point of §9.5.

**The CO₂ node is mains-powered because the arithmetic says so, not as a preference.** Reference-grade NDIR is specified for the four CO₂ nodes and for the mast (§8.1), with a photoacoustic part available for gradient mapping only. The gradient-mapping part's accuracy is **±(50 ppm + 2.5 % of reading) over 400–5,000 ppm** — at 1,000 ppm that is ±75 ppm — and its automatic self-calibration assumes periodic exposure to roughly 400 ppm fresh air, which a closed, CO₂-enriched house may never provide, so the self-calibration must be disabled and the only drift correction the part has is removed with it. That part class is therefore adequate for mapping spatial and vertical CO₂ gradients and trends, and **is not an enrichment-setpoint control instrument**. Closed-loop enrichment reads the reference-grade channel, and the fleet is trued against it and against certified span gas on the cadence in §8.7.

**Scope levels.** The 89-node set is a research-grade instrument count and is heavier than a first installation needs. Two admissible levels are carried: **(a)** the full set, which supports every acceptance gate; or **(b)** a pilot set — bay climate, substrate and drain nodes, the fertigation tap, one weather station, the gateways and APs — with the weighing gutters, reference-plant physiology, vertical profile stacks and the 24 trap cameras reinstated as a separately scoped research option. Level (b) is the recommendation for the pilot, and the instruments it defers are named rather than quietly dropped, because three acceptance gates depend on them.

### 9.2 Node architecture

Four node variants, chosen by what the measurement needs rather than by a wish for one platform everywhere.

```mermaid
flowchart LR
  subgraph A["Variant A - battery scalar node, 24+18 off"]
    A1["STM32WL LoRa SoC<br/>stop mode ~2 uA"] --- A2["SHT45-AD1F x2<br/>I2C island"]
    A1 --- A3["24-bit ADC<br/>PAR mV + wetness"]
    A1 --- A4["Secure element<br/>per-device keys"]
    A5["2x Li-SOCl2 D, parallel<br/>+ HLC pulse buffer<br/>+ low-Iq buck 3.0 V"] --- A1
  end
  subgraph B["Variant B - PoE node, 4+2 off"]
    B1["MCU + PHY<br/>802.3af PoE"] --- B2["NDIR CO2, SDI-12/Modbus sensors"]
  end
  subgraph C["Variant C - Wi-Fi camera node, 24 off"]
    C1["ESP32-S3 + PSRAM"] --- C2["5 MP module<br/>diffuse illumination"]
    C3["PV + LiFePO4<br/>or PoE"] --- C1
  end
  subgraph D["Variant D - wired irrigation node, 8+2+3+2 off"]
    D1["MCU + RS-485"] --- D2["Inline EC/pH, flow,<br/>load cells, dendrometers"]
  end
  A1 -->|"LoRaWAN IN865"| GW["Gateway x2<br/>IP67, 8-channel, PoE"]
  B1 -->|"Ethernet"| SW["Field switch / PoE"]
  C1 -->|"Wi-Fi 2.4 GHz"| AP["IP65 Wi-Fi 6 AP x12"]
  D1 -->|"RS-485"| SW
  GW --> ES["Farm edge server<br/>LoRaWAN NS, MQTT, TSDB"]
  AP --> ES
  SW --> ES
```

| Variant | MCU / radio | Why this part class | Sensor interfaces | Count |
|---|---|---|---|---|
| **A — battery scalar node** | **STM32WL-class LoRa SoC module (RAK3172-class)**: the LoRa radio is integrated in the SoC, so the node is one certified module rather than an MCU plus a discrete transceiver | Lowest part count, lowest sleep current and a certified stack on the node class that has to live for years on primary cells | I²C island for T/RH, 24-bit differential ADC for the mV PAR head and the dielectric wetness channel, switched excitation | 42 (24 bay climate + 18 substrate) |
| **B — PoE scalar node** | Ethernet MCU with 802.3af PoE | Powered nodes can sustain continuous sensor excitation, so SDI-12 and NDIR become admissible here and only here | SDI-12, Modbus RTU, analogue | 6 |
| **C — Wi-Fi camera node** | **ESP32-S3** with PSRAM | PSRAM is required to buffer and encode a 5 MP frame; images belong on Wi-Fi and never on LoRaWAN | camera module, diffuse or cross-polarised illumination, trap-ID barcode in frame | 24 |
| **D — wired process node** | MCU with isolated RS-485 and a 24-bit bridge ADC | Load cells, inline EC/pH and dendrometers are all low-level analogue in an electrically noisy, wet plant room; they get a wired node with a real analogue front end | RS-485, bridge ADC, pulse inputs, isolated pH front end | 15 (8 drain + 2 fertigation + 3 gutter + 2 reference sets) |

Variant counts close against §9.1: 42 + 6 + 24 + 15 = 87, plus the two site-level wired units (outdoor weather station and the read-only climate-computer tap) = **89 nodes**.

Four part-selection notes that are easy to get wrong:

- **No ESP32 variant has an integrated LoRa radio.** Every "ESP32 LoRa" board is an ESP32 plus a discrete SX1262-class transceiver on SPI; combined modules of that form do exist and are usable ([one such module's datasheet](https://resource.heltec.cn/download/RadioCore/RCC6/datasheet/RCC6_Datasheet_1.0.0.pdf)), but the transceiver must be budgeted explicitly in parts, firmware and certification. For variant A the integrated-radio SoC removes that whole axis.
- **Industrial temperature range is a hard filter.** A polyhouse node enclosure reaches 45–55 °C in summer, so −40…+85 °C module variants are specified and parts rated only to +65 °C are rejected. The same caution applies to combined modules: at least one such module's plastic-housing variant is rated only −30…+65 °C, which is inside the range this installation will see.
- **Where an 802.15.4 mesh fallback is wanted** — a bay where the gateway link is awkward behind a metal truss — the ESP32-C6 class is the middle option, since it carries native 802.15.4 alongside Wi-Fi. It is a fallback, not the baseline.
- **Per-device keys from a secure element at manufacture**, never a shared or default key: an ATECC608B-class element, or the SoC's own eFuse with flash encryption. A node that can be made to report false climate data can be made to drive a wrong irrigation decision, so this is a crop-level control, not an IT one. Firmware is signed (Ed25519) with A/B slots, anti-rollback counters and a staged rollout; signing keys live offline.

### 9.3 Radio plan: IN865, with the regulatory position stated as provisional

India's LoRaWAN plan is **IN865**: three mandatory channels at **865.0625, 865.4025 and 865.985 MHz, all 125 kHz**, inside the 865–867 MHz band, which has been licence-exempt for short-range devices since 2021 ([frequency plans by country](https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/By-Country), [regional comparison](https://www.actility.com/?p=198542)).

**What we treat as settled, and what we do not.** The channel plan and bandwidth are settled. The **power limit, its unit (ERP or EIRP — a 2.15 dB difference) and the carrier-bandwidth condition are read from secondary summaries only**, and the gazette notification itself has not been consulted; R13 therefore carries this as provisional, and the design does not depend on it: nodes transmit at **+14 dBm conducted**, which is inside any reading of the limit, and §9.3's link budget shows that is sufficient. Similarly, the regional parameters record no duty-cycle or dwell-time limit for this band, which would permit a denser sampling regime than an EU-derived design; **we do not spend that allowance**. The sampling rates in §9.7 are set by the measurement and by node energy, and would be legal under a 1 % duty cycle as well. The one operational consequence we do act on: some stacks ship the IN865 region file with duty-cycle enforcement enabled even where it is not required ([region configuration option](https://docs.zephyrproject.org/2.5.0/reference/kconfig/CONFIG_LORAMAC_REGION_IN865.html)), so the region configuration is checked and recorded at commissioning rather than assumed, and the gateway's **IN865 firmware build variant** is verified before configuration — on much of this hardware the frequency plan is a build option, not a runtime setting.

**Link budget, worst case inside the house.** Free-space loss at 865 MHz over the longest in-house path (150 m) is `32.44 + 20·log₁₀(0.15 km) + 20·log₁₀(865 MHz) = 32.44 − 16.48 + 58.74 = 74.7 dB`. A polyhouse is not free space: a wet canopy, a steel-and-poly structure and multipath add an estimated 15–25 dB, so the planning figure is **90–100 dB**.

| Term | Value |
|---|---|
| Node TX power, conducted | +14 dBm |
| Node antenna gain (λ/4 whip or stub, inside a polycarbonate enclosure) | +1 dBi, after enclosure and detuning loss |
| Path loss, 150 m with canopy and structure | −100 dB (worst case) |
| Gateway antenna gain, 3 dBi at gutter height, cable loss 1 dB | +2 dB |
| **Received level** | **−83 dBm** |
| Gateway sensitivity, SF7 / 125 kHz | −123 dBm |
| Gateway sensitivity, SF9 / 125 kHz | −129 dBm |
| **Margin at SF7** | **40 dB** |

The margin says the fleet should run at **SF7–SF9 with ADR enabled**, not at SF12, and that is what sets airtime. A 24-byte payload with LoRaWAN overhead is ~70 ms at SF7 and ~210 ms at SF9; the planning figure is **100 ms per uplink**.

**Channel occupancy, computed both ways.** 42 LoRaWAN nodes at one uplink per 10 minutes is 6,048 uplinks/day, ~605 s of airtime, spread across three channels: **0.23 % per channel**. The conservative bound that treats all 89 nodes as radio endpoints is 12,800 uplinks/day and ~1,280 s/day, which is **0.49 % per channel, or 1.5 % if traffic is ever forced onto a single channel**. At that offered load the pure-ALOHA collision probability is on the order of 1 %, and transmit slots are staggered deterministically from the device address so nodes do not self-synchronise after a gateway restart. Headroom is ample; we re-compute per site rather than assume, because row length and gateway placement move the SF distribution.

### 9.4 Gateways, backhaul and failure behaviour

| Element | Specification | Notes |
|---|---|---|
| LoRaWAN gateway | 8-channel, **outdoor IP67**, PoE, GNSS or NTP time source, −30…+70 °C class | Indoor-rated gateways are unsuitable at 90 %+ RH. Several industrial outdoor 8-channel gateway classes meet this envelope; for whichever is selected, the **IN865 SKU, firmware build variant, PoE class, IP rating and operating-temperature range are unverified** and are confirmed against the manufacturer's document before the §13 freeze |
| Quantity and siting | 2 per 2 ha, with **overlapping coverage** rather than split coverage | A single gateway is a single point of failure for 42 nodes. Two gateways with overlapping footprints mean a gateway outage degrades SF and duplicate-reception diversity, not availability. Antenna survey at install, gateway above the gutter line, clear of the screen package |
| Network server | On the farm edge server (§3.2), on-premises join server | The network must keep working with no internet link |
| Image path | 12 IP65 Wi-Fi 6 APs, one per 2 bays, dedicated VLAN; 2.4 GHz for nodes, 5 GHz where line of sight down a path exists | A wet canopy attenuates 5 GHz badly; the robot buffers locally and bulk-uploads over wired 2.5 GbE at the dock, so no robot function depends on Wi-Fi |
| Store-and-forward | Node holds 24–72 h in flash and backfills after an outage; gateway holds 30 days; MQTT QoS 1 with persistent sessions | An outage becomes a latency event instead of a data loss |
| Segmentation | Separate VLANs for nodes, robot and dock, the climate-computer read tap, and office; no inbound WAN; outbound-only mutually authenticated tunnel for remote support | The read tap into the grower's climate computer is read-only **by construction** — read-only credentials where supported, otherwise a one-way gateway with no physical write path, galvanically isolated, with written sign-off from the controller manufacturer and the grower before commissioning |
| Spoofing containment | Cross-node median voting within a bay plus the per-channel quality gate | This is the control that makes a compromised or failed node an availability problem rather than a crop problem |

### 9.5 Node power: the energy budget, worked

Battery life claims on sensor nodes are usually asserted. Below is the arithmetic, per node class, with the sampling interval that the life figure actually assumes. Charge figures are at the node's 3.0–3.3 V supply.

**Variant A, bay climate node — 60 s local sampling, 10 min aggregated uplink.**

| Contributor | Arithmetic | Charge per day |
|---|---|---|
| Quiescent (SoC stop mode ~2 µA, ADC and reference shut down, board leakage) | 15 µA × 24 h | 0.36 mAh |
| MCU wake and conversion, 1,440 cycles | 5 mA × 120 ms × 1,440 | 0.24 mAh |
| 2 × T/RH measurement, 1,440 cycles | 0.4 mA × 8.2 ms × 2 × 1,440 | < 0.01 mAh |
| PAR, self-powered head, chopper amp only | 120 µA × 20 ms × 1,440 | < 0.01 mAh |
| Dielectric wetness, switched excitation | 2 mA × 50 ms × 1,440 | 0.04 mAh |
| Radio, 144 uplinks: warm-up 15 ms at 8 mA, TX 70 ms at 45 mA, two RX windows 40 ms at 6 mA | (0.12 + 3.15 + 0.48) mAs × 144 | 0.15 mAh |
| **Measured-basis subtotal** | | **0.80 mAh** |
| **Budget carried**, covering join retries, occasional confirmed uplinks, SF9 operation and ADR link checks | 1.5× margin | **1.2 mAh/day → 0.44 Ah/yr** |

**Cell topology and the regulator, specified rather than implied.** Two Li-SOCl₂ D cells (~19 Ah each) **in parallel**, diode-OR'd with ideal-diode controllers — *not* in series, which would present 7.2 V to a 3.6 V-rated module. Nominal 38 Ah, derated to ~26 Ah for pulse capability, passivation and 50 °C operation. Against 0.44 Ah/yr the charge budget is not the limit; the limit is **calendar life and passivation**, so the specification is a **48-month replacement cycle** on primary-cell nodes and a periodic depassivation load pulse in firmware. Li-SOCl₂ cannot source the transceiver's 45 mA transmit pulse without voltage sag, so a **hybrid-layer capacitor or supercapacitor pulse buffer** sits across the cell pair, and a **low-quiescent (< 2 µA) buck to 3.0 V** feeds the SoC — a cell pair at 3.6 V open-circuit sits at the top of the module's rating and must not be connected directly. The alternative topology, for nodes installed where no cell change is wanted, is 2 × 18650 LiFePO₄ with a PV panel sized on measured interior irradiance (§9.6), on a **36-month** replacement cycle.

**Variant A with a photoacoustic CO₂ sensor fitted — why this node cannot be battery-powered.**

| Contributor | Arithmetic | Charge per day |
|---|---|---|
| Single-shot CO₂ measurement at 60 s | ~0.8 J per shot × 1,440 = 1,152 J/day; at 3.3 V that is 349 A·s | **97 mAh** |
| Everything else in the node | from the table above | 1.2 mAh |
| **Total** | | **98 mAh/day → 36 Ah/yr** |

Against the ~26 Ah usable from the cell pair below, that consumes the node's entire cell capacity in **about nine months** — and that is the low-power photoacoustic part; a reference-grade NDIR part, which draws considerably more, is further out of reach again. **CO₂ nodes are PoE or mains. This is settled by arithmetic, not by preference**, and it is the reason the node schedule in §9.1 lists them as a separate type with their own transport.

**Variant C, trap camera node — 1 image per 4 h.**

| Contributor | Arithmetic | Charge per day |
|---|---|---|
| Deep sleep | 60 µA × 24 h | 1.44 mAh |
| Capture and encode, 6 events | 90 mA × 2.5 s × 6 | 0.38 mAh |
| Diffuse illumination during capture | 300 mA × 1.0 s × 6 | 0.50 mAh |
| Wi-Fi associate, DHCP and 1.5 MB upload, with retries | 160 mA × 4–15 s × 6 | 1.1–4.0 mAh |
| Worst-case sum of the rows above | 1.44 + 0.38 + 0.50 + 4.0 | 6.3 mAh |
| **Budget carried** | 1.5× on the worst case; association retries dominate and are the variable term | **9.5 mAh/day → 3.5 Ah/yr** |

3.5 Ah/yr against the ~5–6 Ah a 2-cell 18650 pack usefully delivers is well under two years before replacement, and under one year once high-temperature calendar derating is applied — so **PV assistance or PoE is mandatory** on the trap nodes, which is what the node schedule says.

**Variant B and D** are powered, and their consumption is a PoE and mains load carried in §10, not a battery question.

**High-temperature derating, stated because it breaks naive PV designs.** Any compliant charger blocks lithium-ion charging above 45 °C, so a PV node simply stops charging on the hottest afternoons — exactly when its panel is producing most. Calendar life at 50 °C is roughly a quarter of the 25 °C figure. Three responses: **LiFePO₄** rather than Li-ion on rechargeable nodes (wider charge window, better calendar life at temperature) or primary Li-SOCl₂ where no charging is wanted; every node in a **ventilated white enclosure under the gutter or on the north column face**, never in direct sun; and sizing that assumes **battery-only operation through the monsoon**.

**PV reality.** Inside a whitewashed polyhouse a panel yields roughly 15–30 % of its outdoor output. Panels are sized on **measured interior irradiance at the actual mounting position** during the site survey, not on datasheet figures.

### 9.6 Enclosure, mounting and survivability

| Threat | Effect on a node | Design response |
|---|---|---|
| Fertigation aerosol, hypochlorite / quaternary / peroxygen disinfection, pesticide fog | Ingress, corrosion, film on the PAR diffuser and the trap window | **IP66** UV-stabilised polycarbonate or ASA enclosure; M12 glanded entries only; stainless or polymer fasteners; no exposed silver finishes; PAR diffuser and trap window wiped on the install SOP cadence |
| Sublimed sulphur from mildew vaporisers | Attacks silver — silver-plated contacts, silver-terminated thick-film resistors, exposed immersion-silver PCB finish | **Anti-sulphur resistors**, gold-plated or sealed contacts, conformal-coated boards, sealed relays, ENIG or immersion-tin board finish |
| Condensation and diurnal pressure cycling | A sealed enclosure pumps moist air in and out as it heats and cools, and the water stays | **Hydrophobic pressure-equalising vent membrane** in every enclosure; the sensing elements are filter-membrane parts, so the humidity channel tolerates a wet event; no desiccant on a multi-year node, since a spent desiccant pouch is worse than no pouch |
| Direct solar beam on the enclosure | Radiation bias on air temperature, enclosure over-temperature, PV charge lockout | White enclosure, naturally ventilated multi-plate radiation shield for the T/RH elements, mounted under the gutter or on the north column face |
| Radiation bias **that remains** | A naturally ventilated shield can read **0.5–1.5 °C high** below ~0.5 m/s air movement, which §8.1.2 shows introduces more VPD error than the whole sensor specification | Aspirating 24 nodes is not compatible with the energy budget above (a 20 mA fan run for 30 s before each of 1,440 samples is 240 mAh/day, 200× the node's entire budget). The honest resolution: accept the bias, **measure it** against the robot's aspirated head on the monthly node audit (§8.7) and against the two PoE vertical-profile stacks, which are powered and can therefore be aspirated, and carry a per-node correction with the node's calibration record |
| Dust in naturally ventilated houses | Fouls the PAR diffuser and the trap window | Cleaning on the install SOP cadence; the trap-ID barcode in every frame doubles as a focus and clarity check |
| Mechanical interference with crop work and with the robot | Staff, hand carts and the robot's own passing envelope knock nodes off their fixed position, which silently destroys comparability | Nodes on structural columns and gutter brackets only, never on the crop wire, and clear of the robot's swept envelope and of the stabiliser-leg footprints recorded in the farm map; position and height recorded in the commissioning pack; the dielectric wetness sensor's **45° mounting angle and canopy height are fixed in the install SOP**, because this sensor's reading depends on both and data from differently mounted sensors is not comparable between bays |

**One in-canopy addition over a flat per-bay rule.** Leaf wetness at a single fixed height gives a bay-level infection-risk index, but the robot's own de-leafing and truss-pruning create wounds at a specific height, and the micro-climate at those wounds is what sets the Botrytis risk the machine itself has created. The reference-plant stations of §8.4 therefore carry a **second wetness sensor and contact leaf temperature at wound height**, and the risk rules read the pair (bay index plus wound-height measurement) rather than the bay index alone.

### 9.7 Sampling rates, data volumes and retention

| Node type | Local sampling | Uplink or poll | Channels | Rationale for the interval |
|---|---|---|---|---|
| Bay climate node | 60 s | 10 min, aggregated (min / mean / max / last) | 5 | 60 s resolves screen and vent transitions; a 60 s *uplink* would be radio-dominated and wasteful at 4.5 mAh/day for no measurement benefit, so aggregation sits in the node |
| Bay climate + CO₂ (PoE) | 60 s | 60 s | 6 | Powered, and enrichment control wants the full-rate series |
| Vertical profile stack (PoE) | 60 s | 60 s | 12 | The cross-calibration reference for the battery fleet |
| Substrate node | 300 s | 10 min | 6 | Substrate state does not move faster than the irrigation shot |
| Drain / return node | 60 s plus event-triggered per irrigation | 60 s | 4 | Drain fraction is a per-shot quantity; a time-only sample misses it |
| Fertigation node | per shot plus 60 s | 60 s | 6 | Delta EC needs the drip reading time-aligned to the shot |
| Weighing gutter | 60 s raw, 15 min aggregate | 15 min | 2 | Transpiration is fitted on the 15 min window; mass during and for 20 min after a shot is flagged `IRRIGATION_TRANSIENT` and excluded |
| Reference-plant station | 300 s | 300 s | 8–10 | The 03:00 baseline and daily amplitude features of §8.4 need the full series |
| Trap camera | 1 image / 4 h | on capture | 1 image | Insect counts are a daily trend, not a real-time signal |
| Weather station | 60 s | 60 s | 6 | Outdoor reference only |
| Climate-computer tap | 60 s | 60 s | 20–40 | Read-only |

| Volume line | Arithmetic | Per day |
|---|---|---|
| LoRaWAN traffic on the air | 6,048 uplinks × 24 B (12–24 B compact custom codec) | **~145 kB** |
| Fixed scalar telemetry, stored in the time-series database | 89 nodes × 8 channels × 1,440 samples × 30 B | **0.03 GB** |
| Trap-camera images | 24 cameras × 6 images × 1.5 MB | **0.22 GB** |
| **Fixed-layer total** | | **~0.25 GB/day** |

The fixed layer is **~0.1 %** of the farm's daily data volume; the robot's imaging dominates by three orders of magnitude (§6 and the main proposal's §5.2.6). That asymmetry is worth stating plainly, because it means the fixed network's engineering problem is **node lifetime, mounting discipline and calibration**, not bandwidth or storage. Retention follows the platform policy: scalar series indefinitely (they are small and they are the asset), trap images 12 months with all frames tied to a label or an incident kept indefinitely.

### 9.8 Time synchronisation and event-time correctness

| Domain | Mechanism | Target | Why that is enough |
|---|---|---|---|
| Robot perception (LiDAR, cameras, edge server) | PTPv2, hardware-timestamped where the carrier NIC supports it, with an external boundary clock and a hardware sync line as the designed-in fallback (R12) | < 50 µs network-wide | Mast-camera-to-LiDAR fusion and per-plant twin timestamping. The navigation LiDAR class supports IEEE 1588-2008 natively ([Mid-360 specification](https://www.livoxtech.com/mid-360/specs)) |
| PoE and wired nodes | NTP from the edge server | ±100 ms | Minute-scale sampling |
| LoRaWAN nodes | **Network-server receive timestamp** is the time of record; the node contributes a monotonic sample counter and an uptime, not a wall clock | **±1 s** | A node sampling at 60 s and uplinking at 10 min does not need a better clock than the aggregation window, and a battery node should not spend charge holding one |
| Gateways | GNSS or NTP, with holdover | ±1 ms | Sets the receive timestamp above |

**Three correctness details that matter more than the sync figure.** **(a)** Because the uplink is aggregated, each aggregated value carries the **node-local sample counter range** it covers, and the network server reconstructs sample times by counting back from the receive timestamp at the node's nominal interval. Without that, a 10-minute aggregate silently becomes a point sample at the wrong time, and leaf-wetness *hours* — a duration, not an instant — would be wrong. **(b)** After a power interruption, a node that has no battery-backed clock must not invent one: it reports `CLOCK_UNSYNCED` with a fresh counter base until the network server re-anchors it, and the samples in that window are stored with a widened time uncertainty rather than a guessed timestamp. The 03:00 dendrometer baseline (§8.4) is the measurement most exposed to this, which is one reason those stations are wired and NTP-synchronised rather than battery LoRaWAN nodes. **(c)** Irrigation-event alignment is done on the **fertigation node's** clock, not by matching timestamps across transports, because delta EC is a difference between two measurements that must refer to the same shot.

### 9.9 Install, commissioning and node health

The install SOP is part of the measurement system, not paperwork: for the angle-dependent and position-dependent sensors in this section, the SOP rather than the sensor determines whether data is comparable between bays.

| Step | Recorded in the commissioning pack |
|---|---|
| Node siting | Bay ID, column or gutter reference, height above floor, orientation, distance from the nearest screen edge and heating pipe, photograph |
| Dielectric wetness sensor | **45° mounting angle** and canopy height, fixed per bay |
| T/RH shield | Shield type, exposure, confirmation that no direct beam reaches it at any hour |
| Substrate probe | Insertion depth and orientation per the cocopeat calibration protocol, slab and dripper position, coir lot ID |
| Radio | Measured RSSI and SNR to both gateways, resulting SF under ADR, region configuration and duty-cycle setting as found and as left |
| Keys | Per-device key provisioning confirmed from the secure element; no default keys present |
| Clock | NTP or network-server anchoring verified |
| Baseline | 72 h of data reviewed against the bay's peers before the node is marked in service |

Node health is a first-class telemetry channel: battery voltage under load (not open-circuit), uplink success ratio, SF and RSSI trend, sample-counter gaps, enclosure temperature, and the per-channel quality state (`VALID` / `SUSPECT` / `INVALID` / `STALE_CAL` / `MISSING`). A node missing for more than three uplink intervals raises a health alarm and the platform falls back to the bay peer median; if a whole bay is dark, it falls back to the grower's own climate-computer setpoints and says so. **No value is imputed silently** — a derived metric with an invalid decisive input is reported as missing, and no irrigation, climate or spray recommendation is issued from it.

### 9.10 Verification rows this section hands to §15

| # | Test | Pass criterion |
|---|---|---|
| V8.1 | Aspirated head against the travelling T/RH reference, 48 h | Median offset ≤ 0.15 °C and ≤ 1.5 %RH |
| V8.2 | VPD error propagation check at three (T, RH) points | Measured spread consistent with the §8.1.2 budget |
| V8.3 | Thermal chain with and without the in-frame emitter, against the contact NTC on 10 reference leaves | ΔT trend within ±0.38 °C with the emitter; the no-emitter case recorded to evidence rule 2 |
| V8.4 | Calliper repeatability on a certified gauge and on 20 live stems at 1.00 ± 0.10 N | ±0.1 mm repeatability; force logged on every reading |
| V8.5 | Delta-EC chain: inline drip and drain cells against bench-meter grab samples across a shot | Agreement within ±5 % of the measured delta |
| V8.6 | Cocopeat gravimetric calibration, 10 points per coir lot | Curve fitted, curve ID written to every reading |
| V9.1 | Node energy: measured charge per day on a bench node at the specified sampling rates | Within 1.5× of the §9.5 budget; projected life stated from the measurement |
| V9.2 | Radio survey: RSSI, SNR and SF for every node to both gateways; one gateway then powered down | All nodes reachable on the surviving gateway; occupancy recomputed from measured SF |
| V9.3 | IN865 region configuration audit on node and gateway firmware | Documented as found and as left; no unintended duty-cycle enforcement |
| V9.4 | Store-and-forward: 72 h network outage | Node and gateway buffers backfill with no gaps and with correct reconstructed sample times |
| V9.5 | Enclosure: IEC 60529 to the declared IP code, IEC 60068-2-30 damp-heat cyclic, disinfectant wipe-down exposure | To the declared codes; no ingress, no condensation-induced false 100 %RH persisting beyond the specified recovery time |
| V9.6 | Clock behaviour across 50 hard power removals on a node and a gateway | `CLOCK_UNSYNCED` asserted and cleared correctly; no fabricated timestamps |

### 9.11 Open items and asks

1. **Manufacturer documents to retrieve before the §13 freeze**, with the figure marked **U** in §8.6 until then: the quantum PAR sensor's calibration-source and spectral-error statement for the exact SKU; the reference-grade NDIR CO₂ specification; the HMP-class T/RH probe; the dendrometer's numeric resolution, accuracy and temperature coefficient; the inline EC and pH cell specifications; the gateway's IN865 SKU, PoE class, IP rating and operating-temperature range; and a sap-flow sensor class if the research option is taken.
2. **The WPC gazette notification for the 865–867 MHz exemption**, read directly, to settle the power limit, its unit and the carrier-bandwidth condition. R13 stays provisional until then; the design does not depend on the outcome.
3. **From the client:** the planting plan (stems/m², bays, valve groups, irrigation sections) so the node counts in §9.1 are derived from their house rather than from the design case; the coir lot source and slab bulk density for the calibration campaign; the climate-computer make, model and the manufacturer's position on a read-only tap; the biosecurity officer's label contact time for the disinfectant, which sizes the tool carousel; and permission to site two reference blocks that will carry fixed instrumentation for a full crop cycle.
4. **Measured interior irradiance** at candidate PV mounting positions during the site survey, for the nodes where PV rather than primary cells is wanted.

## 10 Power system

The power system is sized for the **wheeled 4WD skid-steer platform of the main proposal §3**: gross design load **370 kg** in the two-arm P2 configuration (230 kg in the one-arm P1 scouting configuration) — that is the platform and arms at the main proposal's kerb-mass target plus payload, crates, tools and water, and it is the figure traction, braking and stability are sized on — four BLDC hub motors driving on sand, soil, gravel, tarpaulin, mulch film and concrete, a 1.75 m two-stage mast, four electric stabiliser legs, one arm on the mast and one on a fixed low mount, and **a single dock at the head-house**. The machine is free-ranging and battery-borne: every joule it uses it carries, and the drive line pays rolling resistance on every metre.

Three statements govern this section and are repeated here because everything downstream depends on them:

1. **The bus is 48 V class, 15S LiFePO₄, and is deliberately held below 60 V DC** so that the whole machine stays inside the **PELV limit of IEC 60204-1 cl. 6.4** ([IEC 60204-1 scope](https://webstore.iec.ch/p-preview/info_iec60204-1%7Bed5.0%7Db.pdf)) and so that 58 V-class bolt-down protection devices remain legitimately in rating ([Littelfuse high-current fuses](https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses.aspx)). A 16S pack peaks at 58.4 V and would violate both.
2. **Every average and peak figure in §10.1 is an engineering estimate**, derived from force × speed ÷ efficiency or from a manufacturer figure, and is to be **replaced by measurement in Phase 1**. Fine-granularity on-robot power logging is a Phase 1 deliverable (§15, test T-01), following the published practice of logging a mobile agricultural robot's consumption at fine time granularity across field scenarios rather than modelling it ([Loukatos et al. 2024](https://mdpi.com/1996-1073/17/5/1244)).
3. **No published greenhouse-robot power budget is available to benchmark against.** The nearest usable datum from the literature is that electrically driven agricultural robots suffer accelerated battery depletion off hard surfaces because of higher rolling and traction resistance ([Olt et al. 2024](https://reference-global.com/2/v2/download/article/10.2478/rtuect-2024-0021.pdf)), which is exactly the penalty a tyred, free-ranging platform accepts in exchange for going anywhere on the farm. We state our estimate and the method rather than quoting someone else's headline.

### 10.1 Energy budget per consumer

P2 two-arm configuration, 370 kg gross. "Scout avg" is the scouting-rotation duty mix of main proposal §3.9 (55 % travel duty, 15 % arm motion duty); "Harvest avg" is the selective-harvest mix (30 % travel, 45 % arm motion). Peak is the consumer's own worst case; the peaks are **non-coincident** and the column must not be read as a simultaneous load.

| # | Consumer | Scout avg | Harvest avg | Peak | Basis and arithmetic |
|---|---|---|---|---|---|
| P1 | Compute and networking: AGX Orin-class module + carrier + NVMe + 10G switch + LTE/Wi-Fi router | 95 W | 85 W | 125 W | Module 60 W at its top power mode (the §6 perception stack runs near the cap) + carrier/NVMe 12 W + network 11 W = 83 W, ÷ 0.88 DC-DC = 94 W. **The module's per-power-mode figures are to be confirmed against its own documentation before the compute rail is frozen**; until then the 60 W ceiling is the planning number |
| P2 | Arm A (UR10e class, on the mast) **at the DC bus** | 190 W | 261 W | 667 W | Manufacturer control-box figures 140 W idle / 350 W typical operating; at 15 % / 45 % motion duty → 171 W / 235 W **at the AC input**, ÷ 0.90 for the DC-AC stage (below) |
| P3 | Arm B (xArm6 class, fixed low mount) **at the DC bus** | 91 W | 118 W | 444 W | Manufacturer 70 W idle / 150 W typical; same duties → 82 W / 106 W at AC, ÷ 0.90 |
| P4 | Mast lift, 1.75 m stroke | 10 W | 18 W | 350 W | 554 N × 0.15 m/s ÷ 0.70 (screw + motor + drive) = 119 W raising; 8–15 % duty; spring brake holds when parked, so 0 W static |
| P5 | **Drive: 4 BLDC hub motors + 4 FOC drives**, mixed surfaces | 70 W | 42 W | 900 W | 370 kg × 9.81 × f, with f = 0.05 as the **surface-weighted effective rolling coefficient** (concrete 0.015, firm soil 0.05, mulch film 0.04, loose sand 0.12–0.15) → 182 N. The duty-weighted mean travel speed is 0.50 m/s on the scouting mix (mostly in-row at 0.2–0.4 m/s with some path transit) and 0.55 m/s on the harvest mix (less travel, but a larger share of it is path transit to the crate station and the dock): 182 N × 0.50 ÷ 0.72 (motor + inverter) = 126 W while moving, × 55 % travel duty = 70 W; 182 N × 0.55 ÷ 0.72 = 139 W, × 30 % = 42 W. Peak is a standing start up a 10 % grade on loose sand, where the rolling term is taken at its own coefficient rather than the surface-weighted one: (3,630 × 0.13 = 472 N) + (3,630 × 0.10 = 363 N) = 835 N × 0.5 m/s ÷ 0.72 = 580 W steady-state climb; 900 W is specified to cover the 0.3 s torque ramp and single-wheel slip-recovery transients on top of it |
| P6 | 4 electric stabiliser legs | 3 W | 4 W | 250 W | 4 × 60 W screw jacks, 12–18 s per deploy or retract cycle, ≈1.5 % duty; self-locking screws, so 0 W while standing |
| P7 | Imaging illumination (strobed LED + fill) | 35 W | 25 W | 140 W | 120 W panel at 10 % strobe duty = 12 W + 15 W continuous fill + 8 W driver standby; peak is set by the constant-current driver, not by energy |
| P8 | Tools: vacuum/blower, tool-changer and tool axes, induction hot knife, dosing pump | 0 W | 35 W | 300 W | Vacuum 250 W × 12 % = 30 W (harvest only) + hot knife 80 W × 4 % = 3.2 W + tool axes ≈2 W. Peak = 2 simultaneous micro-actuators (200 W) + hot knife 80 W + solenoids 20 W — **the simultaneity rule is two, and it is enforced in the tool controller**, which is what makes the 24 V rail sizing in §10.5 closeable |
| P9 | Thermal management (sealed air-to-air exchanger + enclosure circulation) | 50 W | 55 W | 70 W | Continuous; derived in §12.4 |
| P10 | Sensors, safety and I/O | 48 W | 43 W | 65 W | Nav LiDAR 10 W, 2 × safety scanner 16 W, 2 × 60 GHz radar 6 W, stereo + downward camera 9 W, thermal 3 W, inclinometers/encoders/misc 4 W |
| | **Total at the DC bus** | **592 W** | **686 W** | **≈3.31 kW non-coincident** | Pack specified for **2.4 kW continuous, 4.0 kW for 2 s** |

**Design point: 640 W.** Arithmetic check on the peak: 3,311 W ÷ 45 V (bus at the low-voltage end) = **73.6 A**; the 2 s pack rating of 4.0 kW is **89 A at 45 V**. Continuous average 640 W ÷ 48 V = **13.3 A**, at which the pack's internal I²R self-heating is on the order of a watt and is not a thermal factor; the thermal factor is charging (§10.3).

**Why the arm lines are carried at the DC bus, and what it costs in watts.** The manufacturer figures for the two arms — **171 W / 235 W** and **82 W / 106 W** on the two duty mixes — are **AC-input** figures: a collaborative arm of this class takes mains AC at its control box, so the machine needs a **48 V DC → 230 V AC pure-sine inverter**, and those loads have to be accounted at the bus rather than at the AC terminal. Adding the inverter's 0.90 efficiency raises the arm pair from 253 W to 281 W at scouting and from 341 W to 379 W at harvest, which puts the machine totals at **592 W / 686 W** and the design point at **640 W** rather than the 600 W an AC-terminal accounting would show. Where a DC-input variant of the arm control box is offered, the inverter and this 10 % penalty both disappear, and that is the configuration we prefer; the inverter is specified at **1.5 kW continuous / 3.0 kW surge** so that either path is buildable without a redesign.

### 10.2 Battery sizing arithmetic for a 10–12 h working day

**Usable energy from the pack of record.** Nameplate **15S × 150 Ah × 3.2 V = 7.2 kWh**. Three derating factors, each stated rather than bundled:

```
operational depth of discharge        0.85   (100 % → 15 % state of charge; 15 % is the return-to-dock + reserve band of §10.4)
end-of-life capacity fade             0.90   (pack quoted at 80 % SoH end of warranted life; 0.90 is the mid-life planning figure)
converter + BMS + wiring efficiency   0.93   (48→24/12 V conversion, contactor and harness I²R, BMS quiescent)
                                      -----
combined usable factor                0.711
usable energy = 7.2 kWh x 0.711    =  5.12 kWh
```

**One-charge autonomy.**

```
scouting mix:  5.12 kWh / 0.592 kW = 8.65 h  ->  8.6 h
harvest mix:   5.12 kWh / 0.686 kW = 7.46 h  ->  7.5 h
```

**How 10–12 h is actually reached, stated honestly.** One charge gives **7.5–8.6 h**. The requirement is 10–12 h of operation per working day without manual intervention, and it is met with **one mid-shift opportunity charge**, not with a bigger pack:

```
45 min on the dock at 2.4 kW x 0.92 charge efficiency = 1.66 kWh  -> +2.6 h at 0.64 kW
60 min on the dock at 2.4 kW x 0.92                   = 2.21 kWh  -> +3.5 h at 0.64 kW
8.6 h + 2.6 h = 11.2 h  (scouting-weighted day)
7.5 h + 3.5 h = 11.0 h  (harvest-weighted day)
```

That charge is scheduled into the **midday derating window** (§12.4), when the machine is already working at reduced capability, so it takes little productive time. **We do not claim 12 h on one charge, and we do not claim 24 h of continuous work from one pack.**

**Cross-check against the duty-cycle table.** Main proposal §3.6 budgets 15.5 productive hours plus 0.9 h of row-head turning and path transit on 1 ha = **16.4 h of load-bearing time**. At 640 W that is **10.5 kWh**, i.e. **2.05 charge cycles per day** at 5.12 kWh usable, i.e. **5.3 h on the dock** at 2.6 h per full cycle, against the 4.7 h the §3.6 duty-cycle table allows. The 0.6 h difference is carried openly: it reduces productive hours from 15.5 to **≈15.0 h/day** at the corrected design point, and the hot-season derated figure from 12.5 to **≈12.1 h/day**. The scouting-cycle arithmetic of §3.9 moves by the same few per cent and is not re-tabulated here.

**Why not a bigger pack.** Adding a third 75 Ah module takes the pack to 225 Ah / 10.8 kWh and **+30 kg**, which puts the P2 machine at roughly **400 kg gross** and invalidates the traction sizing, the 100 N·m brake set, the ground-pressure target and the tip-over margin of main proposal §3.3/§3.4/§3.7 all at once. **The third module is therefore explicitly not in the baseline**, and the availability it would buy is bought instead by the §10.4 hot-swap tray, at zero standing mass penalty. The same conclusion is reached in practice elsewhere in mobile-robot work: opportunity charging at high current in short windows, rather than run-to-empty on an oversized pack, is what keeps a machine out of a long recharge and in service (practitioner field account in the [WirelessCharger](https://conductix.ch/en/node/18551) material — a field report, not a datasheet). With one robot per farm the limitation has to be stated plainly: there is no second machine to cover the charge window, so availability rests on short, frequent top-ups, the on-board charger fallback and the hot-swap tray, and that is why §10.2 sizes the pack for a real 7.5–8.6 h of work.

### 10.3 Pack architecture, BMS and the 45 °C problem

| Parameter | Specification | Reason |
|---|---|---|
| Chemistry | Prismatic LiFePO₄ | Thermal-abuse behaviour inside a film structure full of high-value crop; ≥3,000 cycles to 80 % SoH; the energy-density penalty is acceptable because the pack is also ballast at the bottom of the chassis |
| Series count | **15S**, 48.0 V nominal | Window 45.0–54.0 V in service (3.00 V/cell BMS low-voltage disconnect, 3.60 V/cell daily charge); 2.50 V/cell absolute minimum reserved for the BMS fault case. Keeps the machine under 60 V DC (PELV) and under the 58 V bolt-down fuse family's rating. A 14S pack gives more margin and **6.7 %** less energy per cell set; 16S gives 6.7 % more and peaks at 58.4 V, which exceeds both limits. 15S is also the configuration used by at least one commercial heavy-duty AMR pack platform at 37.5–54.75 V ([Bonnen AMR pack platform](https://www.bonnenbatteries.com/product/48v-96v-144v-heavy-duty-amr-battery-systems/)) |
| Modularity | **2 × (15S, 75 Ah) modules in parallel** = 150 Ah / 7.2 kWh | Each module is independently fused and contactor-isolated onto the common 48 V bus; a single-module fault leaves the robot able to crawl to the dock on half capacity instead of stopping in a row. Each module is ~30 kg — still a two-person lift with the tray, never a hand lift |
| Pack mass and density | **60 ± 4 kg**, 120 Wh/kg at pack level | Stated **including** the steel enclosure, busbars, BMS, contactor and fuse, deliberately not the cell-level figure. For scale, a commercial 51.2 V / 210 Ah / 10.7 kWh AMR pack with integrated CAN BMS weighs ~117 kg ([Flux Power C48](https://www.fluxpower.com/product/c48)) |
| Enclosure | Steel, IP67, pressure-equalising membrane vent, downward-directed pressure-relief path aimed away from crop and structure | A fully blind seal breathes moisture through any imperfect gasket as it cools overnight; the membrane vent is the standard answer and it is not optional in a condensing house |
| Position | Lowest mass in the vehicle, in the floor pan between the axles, shaded from the mast electronics | This is a **stability requirement** (main proposal §3.3) before it is packaging |
| Current rating | 100 A continuous, 150 A for 2 s | Against 73.6 A worst-case peak and 89 A at the 2 s pack rating |
| Charge/discharge envelope | Charge 0–45 °C, discharge −20 to +60 °C, cell-temperature target < 50 °C | No charging below 0 °C; **charge current limited to 30 A above 40 °C cell temperature**, which extends a full cycle from 2.6 h to ~4.2 h (5.12 kWh ÷ 1.44 kW ÷ 0.92 = 3.9 h plus taper) |

**BMS requirements, written as interface requirements rather than as a part choice.** An industrial programmable CAN BMS of the [Orion BMS 2](https://www.orionbms.com/products/orion-bms-standard/) class is the reference example: 2 × programmable CAN 2.0B at 125/250/500/1000 kbit/s, 0.1 mV cell-voltage reporting resolution, up to 8 on-board thermistor channels, ±200/500/800/1000 A current-sensor options, 200 mA passive balancing, and a fully published CAN map ([specifications](https://www.orionbms.com/downloads/documents/orionbms2_specifications.pdf), [wiring manual](https://www.orionbms.com/manuals/pdf/orionbms2_wiring_manual.pdf)). Per-module monitoring uses the smaller sibling of the same family ([Orion Jr 2](https://www.orionbms.com/downloads/documents/orionjr2_specifications.pdf)). Whatever part is finally fitted must satisfy all of the following:

| # | BMS interface requirement | Why |
|---|---|---|
| B1 | CAN frames at ≥1 Hz: pack V, pack I, SOC, SOH, min/max cell V with indices, min/max cell temperature, fault/warning bitfield, contactor state | Published as a ROS 2 `BatteryState` topic and logged per module to the farm edge server; SOH per module is what makes a multi-year service story measurable instead of asserted. The CANopen **CiA 418** battery profile is the convention AGV controllers expect and is the preferred mapping where the part supports it ([AMR pack design practice](https://cmbatteries.com/?p=22699)) |
| B2 | **Charge-current limit and discharge-current limit (CCL/DCL) published on CAN, and binding** | The charger and the mission planner obey the BMS, never the reverse. This is the mechanism by which a 45 °C afternoon becomes a derate instead of a fault |
| B3 | The contactor-open path belongs to the **safety controller, not to Linux** | A BMS fault must be able to open the pack without the compute module agreeing (§11) |
| B4 | Active balancing, or a scheduled full-charge balance routine written into the night schedule | A pack that cycles at partial state of charge in heat will not rebalance on 200 mA of passive bleed. If the chosen part is passive-only, the scheduled balance is a **requirement on the Farm Brain**, not a hope |
| B5 | Cell-temperature telemetry at ≥4 points per module, with BMS-enforced temperature derating of both charge and discharge | §10.3 thermal case |

**The thermal case, stated as the largest open risk in this section.** LFP charge acceptance is BMS-limited to ≤45 °C cell temperature. In a house at 40–45 °C ambient, with the pack in a sealed IP67 enclosure, **full-rate opportunity charging in the afternoon cannot be assumed** — charge current derates exactly when the machine most wants a top-up. Four measures, all in the baseline: the pack sits low and shaded; it is cooled by a **sealed** path (cold plate to the §12.4 exchanger, never an open vent, because of dust, spray and disinfectant aerosol); the BMS enforces temperature-based derating as a hard limit; and the Farm Brain **front-loads heavy charging into the cool part of the day** as a scheduling rule. Equally, the published 3,000–6,000-cycle headline figures for LFP are 25 °C figures, and in this climate calendar ageing at sustained high temperature will dominate cycle ageing. **We will not quote a vendor cycle-life number to the client as expected service life.** We quote a warranted figure with an explicit temperature caveat and commit to measuring SOH per module through the BMS, which is the only honest basis for a replacement forecast.

### 10.4 Charging, the head-house dock and opportunity charging

**Topology: split, two paths, one dock.**

| Path | Specification | Role |
|---|---|---|
| **Dock charger (primary)** | **48 V / 50 A, 2.4 kW**, off-board, in an IP-rated cabinet outside the growing area, wide AC input for Indian supply variability, CAN link to the robot's BMS so that CCL governs the actual current | The working charger. 5.12 kWh at 92 % efficiency = **2.3 h + ~0.3 h taper = 2.6 h** per full cycle; **≈4.2 h** when the 40 °C cell-temperature derate to 30 A applies. A programmable-output supply of the [Mean Well NPB-1700-48](https://www.meanwell.com/Upload/PDF/NPB,NPP-E.pdf) class (42–80 V programmable, 25 A, 94 %, 90–264 VAC, CAN control of output voltage, current and curve) is the reference example for the dock-side electronics; note that **at this pack's voltage such a unit delivers its 25 A, i.e. ~1.2 kW at 48 V and ~1.35 kW at 54 V — its ~1.7 kW nameplate is only reached above ~67 V**, so two units in parallel are required to reach the specified 2.4 kW / 50 A |
| **On-board charger (fallback)** | **IP67, 700 W, 48 V / 15 A, CANopen + SAE J1939 + UDS, 85–270 VAC, 93 % peak** | Lets the machine work in a house where no dock has been commissioned yet, charging overnight from any 230 V socket: 5.12 kWh ÷ 0.7 kW ÷ 0.93 = **7.9 h**. A sealed CAN charger of the [Delta-Q RQ700](https://connect.delta-q.com/rq-series) class is the reference example; its certification set already includes CE, UL 1564, EN 60335-2-29 and CISPR 14.2 / EN 61000-6-2 industrial EMC ([RQ0700 CE EMC certificate](https://delta-q.com/wp-content/uploads/2024/10/RQ0700_Series_CE_EMC_Class_B_2023.09.05_signed.pdf)), which transfers a real share of the §12.3 EMC burden |

**The dock interface.** Nothing mechanically constrains the final approach, so the dock itself has to absorb the residual pose error that the navigation stack leaves:

| Element | Specification |
|---|---|
| Mechanical capture | Passive **V-funnel, ±60 mm lateral and ±5° yaw**, deliberately wider than a guided dock's because the approach is sensed, not guided. Final 0.5 m at 0.1 m/s under LiDAR map localisation plus a dock AprilTag |
| Contacts | **Spring-loaded self-wiping silver-graphite power contacts, 60 A rated**, plus **gold-plated pilot pins** that make first and break last for the handshake. Contact engagement is verified electrically **before** the contactor closes |
| Make/break rule | **Main contacts never break current.** The contactor opens and the DC bus is pre-discharged before the robot moves. This removes the arcing case entirely |
| Contact health | Contact resistance measured at every dock event and trended; a rising trend raises a maintenance event before it becomes a failed charge |
| Apron | Concrete or compacted pad with a low kerb on three sides, sited **≥1.5 m from crop rows and from the film and structure**, non-combustible, with a smoke/heat detector wired to open the charge contactor |
| Wheel wash | Four-nozzle wheel-wash arch with a brush bar, triggered on return and on every block change (biosecurity hardware, main proposal §3.8, powered from the dock) |
| **Inductive option** | **Default in houses that vapourise sulphur**, where silver and copper contacts sulphide. A 3 kW-class inductive link (15–60 V, 60 A, 15–40 mm air gap, ±30 mm position tolerance, IP65/IP68 on the mobile side, up to 93 %, CAN) such as the [Wiferion etaLINK 3000](https://www.wiferion.com/en/products/etalink-3000-inductive-charging-with-3-kw/) class, with the [Conductix WirelessCharger 3.0 / IPS 3.0](https://www.conductix.us/sites/default/files/downloads/TNB_0083_IPS30_2_en_GB.pdf) class as the qualified second source. On a wheeled base this is close to a no-penalty upgrade: nothing is exposed to chlorinated aerosol or condensation, there is no wear interface, engagement is electrical in about a second, and a ±30 mm tolerance with a 15–40 mm gap is far more forgiving of a sensed approach than contacts are. The trade-offs are honest: 7–15 % of the transferred power becomes heat at both pads in a 45 °C house (≈210 W at 3 kW), the stationary unit of the second-source family is rated only IP54 and must sit out of the wash zone, and pad ground clearance must be designed into the chassis from the start |
| Rejected for routine docking | High-cycle conductive AGV interfaces of the [Stäubli CombiTac align](https://solutions.staubli.com/agv-and-amr-industries) class (100,000 mating cycles, up to 350 A) and blind-mating interfaces of the [TE AMR](https://www.te.com/en/products/connectors/pcb-connectors/wire-to-board-connectors/intersection/blind-mating-mobile-charging-connector.html) class (±15 mm X / ±10 mm Y / ±5°, 50 A, first-make-last-break, touch-safe, UL 1977 recognised, ≥12,000 cycles) are better engineered than our dock plate but are **over-specified for one dock and ten dockings a day**; the TE-class interface is retained as the **pack hot-swap tray connector**, where current and cycle life matter and the mating happens in a sheltered, dry location |

**Opportunity charging, and what it is worth.** Any stop longer than about five minutes on the dock is useful energy: 10 min at 2.4 kW × 0.92 = **0.37 kWh = +35 min of runtime** at 640 W. The schedule therefore treats crate changes, tool swaps, tank refills and the midday derating window as charge windows rather than as idle time. **With one dock at the head-house this is a scheduling gain, not an in-row capability** — the robot must travel to the dock, so a top-up is only worth taking when the planner already wants the machine at the head-house. That is the honest limit of opportunity charging on a single-dock, single-robot farm, and it is why §10.2 sizes the pack for a real 7.5–8.6 h rather than relying on frequent small top-ups.

**Return-to-dock thresholds, computed on the surface-weighted path.** Worst-case transit from mid-row to dock: row exit by reverse-out 30 s + 120 m of path at 0.9 m/s (133 s) + dock approach and alignment 60 s ≈ **225 s at 686 W = 43 Wh**; × 3 for a re-attempt, a detour around a blocked path or a soft-ground back-out = 129 Wh; + 150 Wh to hold brakes, legs and compute through a fault wait = **279 Wh reserve = 5.4 % of usable**. Therefore **refuse a new row below 18 % usable, return to dock at 10 %, hard reserve 6 %** — and the energy check is made against the **surface-weighted** return path, because 120 m of loose sand consumes roughly three times the energy of 120 m of concrete.

**Hot-swap option.** The pack sits on a sliding tray with a high-current blind-mating connector plus CAN, swappable by two technicians in under 5 minutes once the machine is isolated at the dock. **60 kg: the tray and a trolley are mandatory and hand-lifting is prohibited.** It is justified only where the duty cycle needs more than about 16 productive hours, because at that point the single dock is on the critical path.

**Solar is explicitly not on the robot**: the film transmits 60–80 % PAR, the machine works under canopy, and its roof area is ~0.8 m². Where the client wants renewable supply, rooftop or ground PV feeding the dock is a facilities project sized from measured consumption, not from nameplate — which is also what the published sizing work for greenhouse-robot PV concludes ([ACTA 2025 PV sizing](https://acta.fih.upt.ro/pdf/2025-3/ACTA-2025-3-11.pdf)).

### 10.5 DC-DC tree and rail sizing

Four rails, with isolation chosen per domain rather than uniformly. The motion and control domains are **PELV** and therefore bonded at one point; the compute and measurement domains are **SELV**, isolated and unbonded, with the isolation barrier in the converters rather than in the chassis bond.

| Rail | Loads | Peak demand, item by item | Converter specification |
|---|---|---|---|
| **48 V direct** (motion PDB) | 4 traction FOC drives, lift drive, 4 leg drives, arm DC-AC inverter, strobe LED constant-current drivers | drive 900 + lift 350 + legs 250 + arms 1,111 + illumination 140 = **2,751 W → 61 A at 45 V** | No conversion. Branch-fused at **80 A** (MIDI class, 58 V family) |
| **24 V isolated** (control and safety) | Safety controller and I/O 25 W, 2 safety scanners 24 W, 2 radars 6 W, 5 brake-release coils 100 W (economised holding), main contactor coil 12 W, 2 simultaneous tool micro-actuators 200 W, hot knife driver 80 W, dosing pump 30 W, solenoids 20 W | **497 W** | **700 W continuous, derated for 50 °C internal air**, i.e. ≥40 % headroom at temperature. This is the rail most often undersized in a design like this, which is why the §10.1 note P8 simultaneity rule of two is a *controller* rule and not an assumption |
| **12 V isolated** (compute and comms) | 8 GMSL cameras 24 W, deserialiser board 15 W, nav LiDAR 10 W, Ethernet switch 11 W, LTE/Wi-Fi router 11 W, wrist USB hubs and cameras 15 W, measurement regulators 5 W | **91 W** | **150 W continuous at 50 °C**, galvanically isolated |
| **Compute module rail** | AGX Orin-class module + carrier + NVMe | **125 W** | **200 W continuous at 50 °C**, isolated, at the voltage the chosen carrier's input window requires |
| **5 V / 3.3 V** | Leaf-clip sensors, dendrometer and leaf-wetness analogue chains, mast climate stack | ~5 W | Locally regulated from 12 V, **separate star return** — these chains are the first victims of inverter common-mode noise |

**Why isolated, in one sentence:** the measurement chains and the drive inverters share nothing but the chassis, and a ground loop between a 900 W PWM inverter and a dendrometer bridge destroys the measurement, not the inverter.

**Converter selection posture.** For Phase 1 and 2 the rails are **isolated brick or DIN-rail converters inside an IP-rated electrical bay**, each sized with ≥30 % headroom **and explicitly derated against its 50 °C internal-air curve** — most industrial converters derate hard above 40–50 °C, and ignoring that curve is a routine design error in a 45 °C house. High-density non-isolated modules of the [Vicor DCM3717](https://www.vicorpower.com/documents/datasheets/ds-DCM3717S60E13G5TN1-VICOR.pdf) class (40–60 V in, 750 W, 96.5 % efficient, 36.7 × 17.3 mm, PMBus telemetry) are attractive on mass and volume and have robotics as a stated target application, but they are surface-mount parts that require a custom board with serious thermal design, and they are non-isolated, so they do not solve the problem this tree exists to solve. **Deferred to a Phase 3 production chassis**, stated as a deferral and not as a plan.

### 10.6 Protection, pre-charge and isolation

| Element | Specification | Arithmetic / reason |
|---|---|---|
| Pack terminal fuse | **Class T, 200 A**, at the pack terminal inside the enclosure | Chosen for its DC interrupting rating against the pack's prospective short-circuit current, with a time delay that tolerates the 89 A 2 s rating — **not** as the machine's overcurrent protection, which is done per branch below. Stated explicitly because a 200 A fuse on a 13 A average bus otherwise looks like an error |
| Per-module fuse and contactor | One fuse and one contactor per 75 Ah module | A single-module fault isolates without grounding the robot |
| Branch distribution | **Three waterproof, internally bussed MIDI-class fuse PDBs** (58 V family, legitimate because the pack peaks at 54.0 V): motion **80 A**, compute+sensing **20 A**, tools **15 A**; charger inlet branch **60 A** | A waterproof bussed PDB removes a cabinet full of exposed busbar from a condensing environment. Per-branch fusing is what stops a shorted tool taking the compute module offline mid-row ([Littelfuse bolt-down fuse families](https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses.aspx)) |
| Main contactor + **pre-charge** | ELV DC contactor, **22 Ω / 50 W pre-charge resistor**, sequenced close owned by the safety controller | Total drive DC-link capacitance is estimated at **10 mF** (4 traction × 1.5 mF + lift 1 mF + 2 arm-drive groups × 1.5 mF). Closing directly onto it through ~20 mΩ of harness gives a prospective inrush of **2.7 kA**, which welds contacts on the first close. With 22 Ω: τ = RC = 0.22 s, 95 % charged in **3τ = 0.66 s**, peak current 54/22 = **2.45 A**, resistor energy ½CV² = **14.6 J** per close (≈22 W average over the 0.66 s), duty-limited to one close per 10 s |
| **Regen clamp** | Shared chopper + **2.0 Ω, 300 W continuous, ≥20 kJ pulse** resistor on the motion PDB, clamp threshold **55.5 V** | Worst case is a hot pack at CCL = 0 refusing all regen current while the mast descends and both arms decelerate. Mast descent: 554 N × 0.15 m/s × 0.70 = 58 W at the bus over the 11.7 s stroke = **680 J**; simultaneous arm deceleration ≈200 J; total **≈880 J** per event, which a 20 kJ pulse rating absorbs with a long cooling margin. The chopper modulates, so mean resistor dissipation over the 11.7 s event is 880 J ÷ 11.7 s ≈ **75 W** against the 300 W continuous rating; instantaneous dissipation while the chopper conducts is 55.5² ÷ 2.0 = **1.54 kW**, which is a pulse condition and is covered by the ≥20 kJ pulse rating at the conduction duty this event produces |
| Drive voltage margin | **All motion drives rated ≥60 V DC input**; clamp at 55.5 V, absolute bus maximum 56.5 V | Leaves ≥3.5 V between the absolute bus maximum and the drive rating. A 58 V-maximum drive sees only **2.5 V between the 55.5 V clamp threshold and its own absolute maximum**, with no brake chopper of its own, and we will not ship that combination. This is a deliberate exclusion, not an oversight |
| Isolation and bonding | **Single-point chassis bond**; isolation monitoring between the 48 V bus and chassis, tripping below **500 Ω/V** (24 kΩ at 48 V); PELV rails bonded at that point, SELV rails floating | At ≤60 V the bus is PELV and insulation monitoring is not legally mandated, but fertigation water, salt film and disinfectant create real leakage paths, and a first fault that is reported is a maintenance event rather than a hazard |
| AC side | Dedicated distribution board for the dock and for the on-board charger inlet: **4-pole 30 mA Type B RCBO** (DC-sensitive), IP65 enclosure with anti-condensation heater, TN-S earthing with a ≤1 Ω local electrode, equipotential bonding of gutters, structure and the dock pad | **This is where the genuine shock hazard lives** — not on the 48 V bus. Installation by a licensed electrical contractor |
| Energy removal | E-stop removes **motion power only**; the 24 V control domain and the compute domain stay alive so the machine can report its state | ISO 3691-4:2023 treats automatic battery charging as a safety function in its own right ([ISO 3691-4:2023 preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO+3691-4-2023.pdf)), and a design that kills its own diagnostics on e-stop cannot satisfy it. The contactor topology is built for this from day one, not retrofitted |
| Hub-motor branch | Each of the four hub-motor harnesses individually fused and current-monitored at its own FOC drive | A wheel harness on a vibrating, washed, dust-laden base is a known early failure; per-wheel current is also the §11 slip and dig-in observable |
| Permit to work | Robot at dock or on deployed legs with wheel chocks fitted; battery isolator locked out; arm brakes engaged; **DC-bus residual-energy check below 60 V after a 2-minute discharge**; mast lowered or mechanically propped; legs fully stowed or mechanically propped | Never resting on an unpowered jack under the chassis alone. No work inside the pack or the arms by client staff |

---

## 11 Safety electronics

The safety functions themselves are defined in main proposal §3.7 as **SF-01 to SF-14**. This section specifies the **electronics that implement them**: the chain, the controller, the performance levels and their arithmetic, the interlocks and the brake control. Conformity intent is declared against **ISO 18497-1/-2/-3:2024** — the 2024 revision that replaced ISO 18497:2018 and split it into machine design principles, obstacle protection systems and autonomous operating zones ([ISO 18497-1:2024](https://www.iso.org/standard/82684.html), [-2:2024](https://www.iso.org/standard/82686.html), [-3:2024](https://www.iso.org/standard/82687.html)) — with **ISO 13849-1** for control-system performance levels, **EN ISO 12100** for the risk assessment, and **ISO 3691-4:2023** practice as the implementation pattern for zone switching and automatic charging. A free-ranging wheeled machine that shares paths and rows with people carries the full obstacle-protection burden of an autonomous mobile machine, and the electronics in this section are sized for that burden rather than for a confined-motion case.

### 11.1 Chain architecture

```mermaid
graph LR
  ES["4 x E-stop mushroom<br/>+ wireless pendant"] --> RING["Dual-channel 24V<br/>e-stop ring"]
  SC1["Safety scanner front<br/>OSSD pair"] --> SPLC
  SC2["Safety scanner rear<br/>OSSD pair"] --> SPLC
  TILT["Dual-channel<br/>inclinometer"] --> SPLC
  MAST["Mast height switch<br/>+ absolute encoder"] --> SPLC
  LEGS["4 x leg position switch<br/>+ 4 x leg load cell"] --> SPLC
  ENC["4 x hub encoder<br/>dual-channel speed"] --> SPLC
  BMSF["BMS fault output"] --> SPLC
  RING --> SPLC["Safety controller<br/>PL d / PL e capable"]
  SPLC -->|"STO, dual channel"| DRV["4 traction drives<br/>lift, arm drives"]
  SPLC -->|"brake release<br/>2 monitored relays"| BRK["5 x spring-applied brake"]
  SPLC -->|"contactor open"| CTR["Main + module contactors"]
  SPLC -->|"zone select"| SC1
  SPLC -->|"SLS request"| ARM["Arm safety inputs"]
  SPLC -->|"diagnostics, Ethernet"| ORIN["Compute module<br/>non-safety"]
```

**Two layers, and the division of labour is the point.** Layer one is a **hardwired, dual-channel 24 V e-stop ring**: four mushroom heads (one at each end of the chassis, one at the mast base, one at the service pendant) plus a **wireless e-stop carried by every worker in the house**, feeding the safety controller, which drops **STO on every axis simultaneously** and removes release power from all five spring-applied brakes. Layer two is the safety controller performing zone switching, safely-limited-speed supervision, mast/leg permissives and arm-base synchronisation monitoring. The compute module sits **outside** both layers: it receives diagnostics over Ethernet and can request states, but **no safety reaction depends on it**, which is what makes the claim "a camera dropout can never become a safety event" true rather than rhetorical.

**Drive-level STO is specified in preference to contactor-only stopping.** A 48 V DC contactor interrupting a 70–120 A inductive load in humid air is itself a reliability and arcing problem; a drive that stops producing torque while the bus stays up is both faster and kinder to the hardware. The contactor remains, as the second channel and as the energy-removal means for the permit-to-work case.

**Safety controller.** Two reference platforms, both verified: a configurable safety controller of the [Pilz PNOZmulti 2](https://www.pilz.com/en-INT/company/press/messages/articles/239220) class, which ships function blocks explicitly targeted at ISO 3691-4 AMR applications including **safe synchronisation monitoring of AMR axes** — directly applicable to a two-arm-plus-mast machine — and safe operating-mode selection that maps cleanly onto the autonomy-level guardrails; or a modular controller of the [SICK Flexi Compact](https://www.sick.com/in/en/c/g547438) class, which reaches **PL e** and carries a Safety-over-EtherCAT backplane. The choice follows the scanner choice to keep one configuration toolchain. The older [SICK Flexi Soft](https://www.sick.com/nl/en/c/g186176) platform is **not** selected for a new design: no discontinuation notice exists and its documentation is current, but the newer platform is where the vendor's unified tooling is going, and that is a lifecycle risk we take as read (§16).

### 11.2 Safety functions, performance levels and the PFHd arithmetic

| ID | Function (main proposal §3.7) | Implementing electronics | Target PL | Reaction |
|---|---|---|---|---|
| SF-01 | In-row human presence | Two vertically stacked safety scanners (150 mm for feet, 1,100 mm along-row) + 2 × 60 GHz FMCW radar + non-safety stereo torso classification as a supervisory layer only | PL c (PL d where the foliage environment permits validation) | Reduce to 0.1 m/s, then stop drive and request arm SLS |
| SF-02 | Path and reverse obstacle or person | Front **and** rear safety scanners, the one in the direction of travel active, + compliant bumpers front and rear with monitored switches | **PL d** | Category 1 stop |
| SF-03 | Overspeed / runaway on a slope | Dual-channel speed from four independent hub encoders, cross-checked against the IMU; safe speed and safe brake control; surface- and slope-dependent limit from the farm map | **PL d** | Spring brakes on all four wheels |
| SF-04 | Fail-safe holding brake | Spring-applied, electrically released brakes in all four hub motors and on the mast; **dual-channel release through two monitored relays** | **PL d** | Applied on any power loss or fault |
| SF-05 | Arm reach-envelope limiting | Safety-rated soft axis and space limits in the arm controller, parameterised per row from the digital twin | **PL d** | Arm stop |
| SF-06 | Speed and separation monitoring | Scanner zone output → arm TCP safely-limited speed input | **PL d** | SLS 250 mm/s, then stop |
| SF-07 | Tilt / stability | Two independent MEMS inclinometers + IMU, thresholds referenced to the surveyed slope of that row | PL c | Arm stop, mast retract |
| SF-08 | Emergency stop | ISO 13850: 4 mushroom heads + wireless pendant, dual-channel ring | **PL d, Cat 3** | Category 1 stop |
| SF-09 | Row-occupancy lockout | Row-head flag read optically + portable wireless row-mouth beacon (PL c) + Farm Brain lease service | PL c + administrative control | Row entry refused |
| SF-10 | Transit interlock | Mast-below-1.5 m proof (limit switch **and** absolute encoder, two channels), arm-stowed proof, legs-stowed proof | **PL d** | Drive inhibit |
| SF-11 | Dock contact | Pilot-pin mate/de-mate sequence, engagement verified electrically before the contactor closes | PL c | No energisation |
| SF-12 | Mast-height permissive / stabiliser proof | All four leg position switches made **and** all four leg load cells above threshold **and** suspension-lock proof **and** IMU level within 0.5° | **PL d** | Mast raise inhibited; on loss during work, arm stop + mast retract |
| SF-13 | Leg deployment zone clear | Scanner zones around the four leg footprints before and during extension | PL c | Leg motion inhibited or stopped |
| SF-14 | Traction loss / dig-in | Per-wheel slip estimate from hub encoders vs LiDAR/IMU ground speed, plus per-wheel drive current | PL c (functional, not personnel safety) | Torque limit, controlled reverse-out, event raised |

**PFHd arithmetic for the dominant chain (SF-02).** Using the verified figure for the reference scanner — PFHd **7.8 × 10⁻⁸** with master-slave interconnection off, **1.6 × 10⁻⁷** with it on, at T1 = 20 years ([Hokuyo UAM safety ratings](https://www.hokuyo-aut.jp/products/data.php?id=29)):

```
2 scanners, master-slave on      1.6e-7
safety controller (Cat 3 logic)  1.0e-8
2 monitored output relays        2.0e-8
                                 -------
chain PFHd                       1.9e-7 /h
```

PL d spans 1 × 10⁻⁷ to 1 × 10⁻⁶ per hour, so the chain sits inside PL d with roughly a factor of five of margin to the PL c boundary — **and it cannot reach PL e without a different scanner**, because the scanner pair alone accounts for 84 % of the chain total. That is stated plainly so that the consequence of a PL e finding in the risk assessment is visible before the risk assessment happens, not after.

**Scanner choice, and the one place where it does not meet the environment of record.** The verified-best environmental envelope in this class is **IP65, 5 m protective range, 270° scan, −10 to +50 °C, 95 % RH, Type 3 / SIL 2 / PL d Cat 3, 30 ms scan, 60–510 ms OSSD response, up to 32 area patterns, on-scanner encoder inputs for speed-dependent zone switching, 100BASE-TX distance and intensity output, and up to four units interconnected** ([Hokuyo UAM-05LP](https://www.hokuyo-aut.jp/search/single.php?serial=174)). Three things must be said honestly about it:

1. **It is rated 95 % RH *non-condensing*, and the environment of record is condensing.** The part therefore does **not** meet the specification on the one parameter that will actually fail it. The baseline adds a **heated, dry-air-purged optical window housing** and requires the manufacturer to confirm the rating with that housing in place; if they will not, the design escalates to an outdoor-rated scanner certified to **IEC 62998**, which is the class of part written for sun, dust and condensation ([SICK outdoorScan3 announcement](https://www.therobotreport.com/rbr50-company/sick-launches-extra-compact-2d-safety-laser-scanner/)). **Until that confirmation exists the scanner line in §13 is marked provisional**, and the escalation path's effect on PFHd, mounting and zone count is carried as risk R-04.
2. **32 area patterns is the binding constraint, not range.** Zones must vary with speed, mast height, arm extension and tool state, and those multiply fast. Where 32 is not enough the alternatives are a 70-pattern class scanner integrated with the matching safety controller ([Pilz PSENscan](https://www.pilz.com/en-INT/company/press/messages/articles/239220)) or a 100-field-pair class scanner with 0.1° angular resolution and <30 mm error ([Leuze RSL 400](https://www.leuze.com/en-in/products/safety/safety-laser-scanners)) — whose **IP, temperature and humidity ratings are not stated in the documentation available** and which therefore cannot be selected on environmental grounds until they are.
3. **No official ROS 2 driver is published for the recommended scanner part.** Either an in-house driver over its 100BASE-TX output is budgeted, or the scan data is taken only through the safety controller and the separate navigation LiDAR serves Nav2. This is a real consequence of the pick and it is in the plan, not in a footnote. Where the scanner choice lands on a family with a maintained open-source driver, that driver is used instead.

**Protective-field sizing, from the stopping distances of main proposal §3.7.** Reaction allowance 150 ms (60 ms detect + 30 ms logic + 60 ms brake engage); deceleration **capped at 1.5 m/s² by stability, not by friction**, on a 0.42 m centre of gravity and a 1.2 m wheelbase, and reduced to 1.2 m/s² where a downgrade subtracts from it:

| Condition | Speed | Braking | Reaction | Total | Protective field specified |
|---|---|---|---|---|---|
| Path, dry or wet concrete | 1.0 m/s | 333 mm | 150 mm | **483 mm** | **600 mm** forward (483 mm + 70 mm scanner measurement tolerance + 47 mm ground-clearance and reflectivity allowance) |
| Path, 8 % downgrade, wet | 0.8 m/s | 267 mm (at 1.2 m/s²) | 120 mm | **387 mm** | 600 mm (same field, speed-limited by the map) |
| In-row, wet film | 0.3 m/s | 30 mm | 45 mm | **75 mm** | **150 mm** |
| In-row, loose sand | 0.3 m/s | ≤30 mm | 45 mm | **≤75 mm** | 150 mm |

Where the mapped path is too narrow for the 600 mm field, **speed is reduced automatically** rather than the field being shrunk. The scanner's detection capability degrades with range — φ30 mm at ≤1.8 m, φ50 mm at ≤3.0 m, φ70 mm at ≤5.0 m — so an ankle at 5 m is **not** reliably detected, which is one more reason the main-path speed limit is 1.0 m/s and not higher.

**Speed and separation monitoring, and the honest conclusion it leads to.** Applying the ISO/TS 15066 separation formula to the mast arm, with human approach speed vₕ = 1.6 m/s, reaction time T<sub>r</sub> = 0.10 s, arm stopping time T<sub>s</sub> = 0.15 s, arm speed under SLS v<sub>r</sub> = 0.25 m/s, arm braking distance B<sub>s</sub> = 0.05 m, position uncertainty Z<sub>d</sub> = 0.10 m and arm position uncertainty Z<sub>r</sub> = 0.04 m:

```
S = vh(Tr+Ts) + vr(Tr+Ts) + Bs + Zd + Zr
  = 1.6 x 0.25 + 0.25 x 0.25 + 0.05 + 0.10 + 0.04
  = 0.40 + 0.0625 + 0.19
  = 0.65 m
```

**A 0.65 m separation distance cannot be maintained in a 0.8 m path.** We therefore do **not** claim speed-and-separation monitoring in-row. In-row the machine runs permanently at **SLS 250 mm/s on the arm and 0.3 m/s on the base, with a protective stop on any detection**, which is a reduced-speed regime with a stop reaction rather than a maintained separation; SSM is claimed only on open paths and in the head-house, where the geometry allows it. The corresponding **manned mode** is specified explicitly: operating-mode selection is a **safety-rated** selection (not a software flag), manned mode caps the base at 0.1 m/s and the arm at 150 mm/s, requires a three-position enabling device on the service pendant in addition to its e-stop, and **muting of any protective function is not implemented at all** — there is no code path for it, which is the only reliable way to prevent the field defeat that an over-sensitive in-row scanner would otherwise provoke.

### 11.3 Brake control, and the brake test that is usually missing

Direct-drive hub motors mean **no gear reduction between the brake and the ground**, so a holding brake sees full wheel torque. Worst case at 10 % slope, 370 kg gross: 370 × 9.81 × 0.10 = **363 N**; at the 0.165 m wheel radius that is **60 N·m total**. Specified: **25 N·m spring-applied, electrically released brakes in all four hub motors = 100 N·m, a 1.65× margin**, plus a **5 N·m** brake on the mast screw (2.4× the 2.12 N·m continuous screw torque; the 10 mm lead is backdrivable, so the mast brake is a safety function and not a convenience).

| Brake-control requirement | Specification |
|---|---|
| Release path | Two monitored safety relays in series, dual channel, from the safety controller; coil current economised after 150 ms to limit 24 V rail load to the §10.5 figure |
| Release confirmation | Each brake provides a **release-proof signal** (microswitch or coil-current signature) read by the safety controller. A commanded release without proof within 200 ms is a fault: drive enable is refused and an event is raised |
| Failed-output behaviour | A monitored release output that fails energised is detected at the next automatic test and the machine is placed in a safe state at the dock; it is **not** permitted to continue on the remaining brakes |
| **Automatic brake test** | A **daily** automatic test at the dock on deployed legs: each brake in turn is commanded applied while its drive applies 60 % of the brake's rated torque in both directions; rotation beyond 1.5° is a failure. Result logged per brake with the measured slip angle, so wear is a trend rather than a surprise |
| Wear monitoring | Trended slip angle plus brake-release current signature; thresholds raise a maintenance event before the hold margin falls below 1.2× |
| Mechanical backup | Spring-returned manual brake-release lever at each wheel, manual mast-lowering crank, manual leg-retraction drive. **Two mechanical wheel chocks live in the rescue kit** and are fitted before any maintenance on a slope |
| Parking policy | The robot does not park on slopes above 4 %; for any stop longer than a work station the **four self-locking stabiliser legs are the parking brake of record**, holding the vehicle independently of tyre friction |

Traction cross-check on wet film at µ = 0.2: available friction 370 × 9.81 × 0.2 = **726 N** against 363 N required = **2.0×** — acceptable but thin, which is exactly why the chocks and the legs-as-parking-brake rules above are hardware and procedure rather than advice.

### 11.4 Degraded-mode behaviour

A machine whose architecture claims that non-safety faults cannot become safety events has to say what it does on each of them. This table is the specification, and each row is a test case in §15.

| Loss | Immediate behaviour | Continued operation |
|---|---|---|
| One perception camera | Flag the stream, continue; tasks that need it are skipped and re-queued | Yes, degraded task set |
| GMSL capture plane (deserialiser or link) | All arm motion stops at the current pose; mast retracts; base may still transit under LiDAR | Transit and return to dock only |
| Navigation LiDAR | Stop. In-row row-following cannot be sustained on stereo alone at speed | No; technician recovery |
| PTP time sync | Continue, but every fused measurement is tagged `time_suspect` and withheld from the growth models | Yes, data quarantined |
| LoRaWAN / Wi-Fi link | Finish the current row, continue the standing mission plan for up to 4 h on the onboard map and markers, then park at the dock and alarm | Yes, 4 h |
| Occupancy service unreachable | Restrict to rows whose row-head flag the robot can read **and** which the standing plan already cleared | Yes, restricted |
| BMS fault mid-row | Safety controller opens the pack contactor; brakes apply; event raised. If the fault is a single-module fault, the robot crawls to the dock on the remaining module at 0.1 m/s | Crawl-out only |
| One safety scanner | Travel in that direction is inhibited entirely. The machine may still reverse out under the remaining scanner at 0.1 m/s | Recovery motion only |
| Tool changer fails with a tool attached | Arm freezes, tool power removed, sterilisation cycle forced to complete, event raised; the row is flagged `ROW_BLOCKED` | No |
| Inclinometer channel disagreement | Arm stop, mast retract, drive inhibited above creep | Creep to dock |
| Loss of a brake release-proof | Drive enable refused; machine held; recovery is manual | No |
| Localisation divergence (two of three sources unavailable or disagreeing) | Stop and raise an event rather than guess | No; technician drives it out on the pendant |

---

## 12 Harness, connectors, EMC, thermal management and IP

### 12.1 Harnessing rules

The people who will maintain this machine work in a polyhouse, not a laboratory, and the harness is where that fact bites first. The following are **specifications, not guidance**, and each is verifiable at build inspection (§15, T-22):

| # | Rule | Reason |
|---|---|---|
| H1 | **No screw terminals anywhere outside a sealed cabinet.** Crimped, sealed, keyed connectors only | A screw terminal in a condensing, vibrating environment is a future intermittent fault |
| H2 | **Every connector face oriented downward or side-facing, never upward.** Drip loop and service loop at every connector | Condensation and spray pool on upward faces and wick into the contact cavity |
| H3 | Continuous abrasion sleeving on every run that moves with the mast or an arm; cables flex-rated to ≥2 million cycles | The mast makes ~1,500 strokes/day, so 2 M cycles ≈ 3.6 years — chain and cable inspection is a preventive-maintenance item, not a lifetime assumption |
| H4 | **Separate routing**: ≥100 mm of separation or a grounded barrier between motor-drive power and the analogue sensing bundle; crossings at 90° only | The leaf-clip, dendrometer and multispectral chains are the first victims of inverter common-mode noise |
| H5 | Each of the four hub-motor harnesses routed inside the frame with a service loop at its wheel arch | A wheel harness on a washed, dust-laden, vibrating base is a known early failure |
| H6 | Pressure-equalising membrane vent on every sealed enclosure; conformal coating on every PCB | Every controller and converter shortlisted for this machine is open-frame or IP20, so sealing and coating are cross-cutting requirements rather than per-part details |
| H7 | A numbered harness drawing set, with every connector, pin, wire gauge and label recorded, issued as part of the as-built documentation | A field technician cannot repair what is not drawn |
| H8 | Conductor sizing: pack-to-PDB **16 mm²** (73.6 A peak, 13 A average, ≤3 % drop over the 2 m run at 50 °C derating), motion branches 6 mm², control 1.0–1.5 mm², all 105 °C-rated, oil- and sunlight-resistant insulation | Derating at 50 °C inside the bay, not at 25 °C |

### 12.2 Connector families

The machine standardises on the **sealed off-highway rectangular/circular footprint for the vehicle backbone and M12/M8 at every sensor leaf**, with factory-overmoulded hybrid assemblies bridging the two rather than field-built adapters.

| Family | Rating and role | Where |
|---|---|---|
| Sealed heavy-duty rectangular, **IP68/IP69K** mated, ~13 A per contact | All washdown-exposed 24 V and 12 V power and mixed-pin harnesses across chassis and mast. IP69K is the correct rating for a disinfectant-washdown machine ([connectors in harsh applications](https://te.com/en/industries/commercial-industrial-vehicles/insights/connectors-in-harsh-applications.html)) | Chassis backbone, mast branch, leg harnesses |
| Same family, miniature variant, **IP67**, 6–22 AWG | Smaller branches where 13 A is not needed | Tool-changer interface, sensor pods |
| Sealed off-highway circulars with **IP67 / IP69K and USCAR2 sealing**, −50 to +105 °C cable assemblies, −40 °C cold bend, sunlight- and oil-resistant, with high-speed data variants | The off-highway-vehicle standard, and the footprint is mechanically interchangeable across three manufacturers — an interchangeability property of the footprint, and the reason it is the backbone standard | Vehicle backbone |
| **M12 X-code / D-code** | Ethernet: navigation LiDAR, mast camera plane, safety-controller diagnostics, edge uplink | Every Ethernet leaf |
| **M12 A-code, M8** | Analogue and digital probes, fixed IoT nodes, mast climate sensors, dendrometers, leaf-wetness, substrate probes | Everything an agronomist or technician touches, because M12 is the sensor-industry default and a failed node can be replaced with a commodity cable |
| Single-pole high-current, touch-safe | 13 A per contact is not enough for traction or pack current, so these get dedicated single-pole interfaces | Pack-to-PDB, charger inlet |
| High-cycle blind-mating | **±15 mm X, ±10 mm Y, ±5°, 50 A, first-make-last-break, touch-safe, UL 1977 recognised, ≥12,000 mating cycles** ([blind-mating mobile charging interface](https://www.te.com/en/products/connectors/pcb-connectors/wire-to-board-connectors/intersection/blind-mating-mobile-charging-connector.html)) | Pack hot-swap tray only |

**Material compatibility is a connector requirement, not only a housing one.** IP codes say nothing about chemicals: avoid **anodised aluminium** where alkaline quats or hypochlorite land; **SS304 pits under chlorides → SS316L or non-metallic** in the wetted zone; **silver and copper contacts sulphide in sulphur-vapourising houses** → self-wiping silver-graphite with a scheduled contact-resistance check, or the inductive dock of §10.4; **polycarbonate crazes in alcohols and ammonia** → glass camera windows; EPDM for hypochlorite service, FKM for general.

### 12.3 EMC

The three aggressors on this machine are the **strobed LED driver**, the **servo and traction inverters** and, where fitted, the **inductive charging link**. The three victims are the **multispectral chain**, the **leaf-clip and dendrometer analogue chains** and the **CAN segments**. One **pre-compliance iteration is planned in Phase 1**, on the bench and then on the first integrated machine — not discovered in Phase 2.

| Aspect | What we test to | Notes |
|---|---|---|
| Emissions, machine as a whole | **IEC 61000-6-4** (industrial generic emission), radiated 30 MHz–6 GHz, in all operating modes including strobing and inverter-loaded | The robot is battery-powered with no mains connection while operating, so conducted mains emission applies only in the charging state |
| Emissions, dock and charger while charging | **CISPR 11 Group 1 Class A** plus the conducted limits in the charger's own certification set; **IS 6873** is the corresponding Indian series and is confirmed against the current BIS listing before test | Class A is correct for industrial-environment equipment and is declared as such in the user documentation |
| Immunity | **IEC 61000-6-2** (industrial generic immunity), per port: ESD ±4 kV contact / ±8 kV air; radiated RF 10 V/m 80 MHz–1 GHz and 3 V/m 1.4–2.7 GHz; conducted RF 10 V 150 kHz–80 MHz; EFT ±2 kV on the AC inlet; surge ±1 kV line-to-line and ±2 kV line-to-earth on the AC inlet; power-frequency magnetic field 30 A/m | Pass criterion is **performance criterion A for every safety function and for CAN** (no interruption, no degradation) and **criterion B for imaging** (self-recovering degradation permitted, with affected frames discarded and re-taken, never silently used) |
| Pre-certified building blocks | The charger and converter families named in §10 already carry industrial EMC certification — for example CISPR 14.2 and EN 61000-6-2 on the sealed on-board charger class ([RQ0700 CE EMC certificate](https://delta-q.com/wp-content/uploads/2024/10/RQ0700_Series_CE_EMC_Class_B_2023.09.05_signed.pdf)) | This transfers a large share of the burden; it does **not** transfer the machine-level test |
| Design measures | Shielded twisted motor leads with the shield bonded at the drive end only; galvanically isolated CAN transceivers on every segment, with the arm CAN-FD segment physically separate from the safety-relevant CANopen segment; common-mode chokes on the four hub-motor phase bundles; strobe drivers in a shielded sub-enclosure with their return routed back to the driver rather than through the chassis; the inductive pad's field zone kept clear of the measurement bay by layout | Isolated encoder-feedback inputs on the arm drives are a **selection criterion** precisely because PWM inverters, LED strobing and a moving mast cable chain all share one machine |
| Radio coexistence | The 60 GHz presence radars, Wi-Fi 6 APs, LoRaWAN node radios and the LTE modem are tested for coexistence at integration, with LoRaWAN uplink success measured while every other radio transmits | A link budget that only closes with the other radios off is not a link budget |

### 12.4 Thermal management

**Dissipation into the sealed electrical bay, worst case:**

```
compute module + carrier + NVMe        125 W
4 traction FOC drives + lift drive      75 W   (they run harder on sand than on a hard surface)
DC-DC converter losses                  40 W
48 V DC -> 230 V AC inverter losses     42 W   (379 W arm load at 0.90 efficiency; see the §10.1 deviation)
                                       ------
total                                  282 W
```

With a 45–50 °C house and a 60 °C maximum inlet at the compute module, the available ΔT is **10–15 K**, so the bay needs

```
282 W / 15 K = 18.8 W/K  ...  282 W / 10 K = 28.2 W/K
```

i.e. **19–28 W/K of conductance** — far beyond any passive finned box. Specified: a **sealed air-to-air heat exchanger** (30–60 W/K class) or a **cold plate to an external finned surface with a shrouded fan**, ~45 W of fan power, **filter-free**, because there are no mats to clog in a dusty, humid house. Active compressor and thermoelectric cooling are rejected as a 400–600 W parasitic load — roughly a tenth of the usable pack energy for every hour they run, and comparable to the whole rest of the machine's average draw. This figure is **higher than main proposal §3.6's 240 W / 16–24 W/K** by exactly the inverter's 42 W, which is the same deviation declared in §10.1.

| Thermal element | Specification |
|---|---|
| Pack cooling | Cold plate from the pack enclosure into the same sealed loop; **no vent to house air** (dust, spray, disinfectant aerosol); cell-temperature telemetry on CAN; BMS-enforced derating |
| Hub motors | **Outside** the sealed envelope, air-cooled by their own rims; winding temperature telemetered; the drive derates above 100 °C, which in practice only occurs on sustained sand climbs — a case the path planner avoids by routing and which is reported if it recurs |
| Converter derating | Every converter sized against its **50 °C internal-air** curve, with ≥30 % headroom at temperature |
| Condensation | Membrane vents rather than blind seals; conformal coating; enclosure heaters are **not** used in the main bay (they would fight the 282 W problem) but are used in the dock cabinet, where the duty is the opposite |
| Derating policy, stated so the client can plan around it | Above 45 °C ambient or 60 °C internal, compute drops to a low power mode and perception frame rate halves; above 65 °C internal, manipulation stops and the robot returns to dock. **Expect 2–4 h/day of derated operation in April–June midday**, scheduled as the opportunity charge, crate logistics and low-mast transit work, with heavy phenotyping imaging shifted to 22:00–06:00 |

### 12.5 Ingress protection, by zone

| Zone | Rating | Verified by |
|---|---|---|
| Electronics bay | **IP66** | IEC 60529 jet test at an accredited Indian laboratory in Phase 2 (§15, T-18) |
| Battery enclosure | **IP67** with membrane vent | IEC 60529 |
| **Hub-motor and wheel-bearing assemblies** | **IP65 minimum, IP66 target at the shaft seal and cable gland** | Manufacturer declaration **plus our own spray and dust test** — these are the most exposed moving parts on the vehicle and they live in the splash and cocopeat-dust zone |
| Stabiliser-leg jacks | IP66, with a bellows or scraper over the screw | Manufacturer + assembly test |
| Mast and lift housings | IP66, sealed and conditioned column | Manufacturer + assembly test |
| Washdown-exposed connectors | **IP67 / IP69K** mated | IEC 60529 to the declared codes |
| Plant-contacting actuator housings | IP67 | Manufacturer |
| Arms | Manufacturer only — collaborative arm bodies in this class are typically **IP65 with IP54 control boxes**, so **the arms are the ingress bottleneck of the whole machine**; washdown sleeves and bellows are added at the mechanical level | Manufacturer |
| Machine level | **Low-pressure rinse below 2 bar plus wipe only. No high-pressure washing of the arms, per manufacturer limit.** Wheels, arches and legs may be rinsed at ≤2 bar and need to be, daily | Documented cleaning SOP |
| Condensation endurance | — | **IEC 60068-2-30 damp-heat cyclic**, which is the test the environment of record actually demands and which an IP code does not cover (§15, T-19) |

---

## 13 Electronics bill of materials (structure)

Scope: **electronics only**, P2 two-arm configuration. Mechanical structure, arm bodies, tool mechanics and the mast column are in document 01. Quantities are per robot unless the table says otherwise. No commercial information appears here or anywhere in this document.

### 13.1 Per robot

| # | Item | Qty | Specification |
|---|---|---|---|
| | **Compute and networking** | | |
| 1 | Edge AI module, 64 GB class, + rugged production carrier | 1 | Dense throughput as the planning figure, sparse figure parenthetical only; 60 W ceiling; **the carrier must have datasheet-stated IEEE 1588 hardware timestamping, or risk R-10's fallback applies** |
| 2 | NVMe storage | 1 | 2 TB, industrial temperature; store-and-forward buffer for ~8 imaging passes |
| 3 | GMSL2 deserialiser board | 1 | 8 camera channels, power over coax, FAKRA |
| 4 | Industrial Ethernet switch | 1 | 8-port GbE, M12 X-code, PTPv2 transparent or boundary clock |
| 5 | LTE / Wi-Fi 6 client router | 1 | IP65, external antennas, dual SIM |
| 6 | Vision sync board | 1 | Hardware strobe and exposure trigger on differential pairs to every camera and strobe channel |
| 7 | Powered industrial USB hub | 2 | One per arm base; locking connectors, watchdog-resettable |
| | **Power** | | |
| 8 | Battery module, 15S 75 Ah LiFePO₄ | 2 | Prismatic cells, steel IP67 enclosure, membrane vent, per-module fuse and contactor, ~30 kg each; 150 Ah / 7.2 kWh / 60 ± 4 kg as a pack |
| 9 | Pack BMS, programmable CAN | 1 | 2 × CAN 2.0B, CCL/DCL publication, ≥8 thermistor channels, ±200 A class current sensor, published CAN map, CiA 418 mapping preferred |
| 10 | Per-module monitoring unit | 2 | Cell-level monitoring reporting to the pack BMS |
| 11 | Active balancer, or a documented scheduled-balance routine | 1 | Required by §10.3 B4; passive-only balancing is insufficient for partial-SOC cycling in heat |
| 12 | Class T pack fuse | 1 | 200 A, DC interrupting rating matched to the prospective fault current |
| 13 | Main contactor + pre-charge assembly | 1 | ELV-class DC contactor, 22 Ω / 50 W pre-charge resistor, sequenced close owned by the safety controller |
| 14 | Waterproof bussed MIDI-class PDB | 3 | 58 V family; motion 80 A, compute/sensing 20 A, tools 15 A |
| 15 | Isolated DC-DC 48→24 V | 1 | 700 W continuous **at 50 °C internal air** |
| 16 | Isolated DC-DC 48→12 V | 1 | 150 W continuous at 50 °C |
| 17 | Isolated DC-DC, compute module rail | 1 | 200 W continuous at 50 °C, output voltage per the carrier's input window |
| 18 | 48 V DC → 230 V AC pure-sine inverter | 1 | 1.5 kW continuous / 3.0 kW surge; **deleted where DC-input arm control boxes are available** |
| 19 | Regen clamp assembly | 1 | Chopper + 2.0 Ω / 300 W continuous / ≥20 kJ pulse resistor; clamp threshold 55.5 V |
| 20 | On-board charger | 1 | IP67, 700 W, 48 V/15 A, CANopen + J1939, 85–270 VAC |
| 21 | Insulation monitoring device | 1 | 48 V bus to chassis, trip below 500 Ω/V |
| 22 | Hot-swap tray blind-mating interface | 1 | Optional; ≥50 A power + CAN, first-make-last-break, touch-safe |
| | **Motion** | | |
| 23 | Hub-motor FOC drive | 4 | ≥60 V DC input, CANopen CiA 402, board-level STO, per-wheel current monitoring |
| 24 | Mast lift drive | 1 | ≥60 V DC input, CiA 402, absolute feedback, brake output, shared regen clamp |
| 25 | Stabiliser-leg drive | 4 | 48 V, CiA 402, position and load-cell feedback |
| 26 | Hub-motor spring-applied brake | 4 | 25 N·m holding, 24 V release, **release-proof output** |
| 27 | Mast spring-applied brake | 1 | 5 N·m holding, 24 V release, release-proof output |
| 28 | Arm joint drive set | 2 sets | The arm manufacturer's own controller; isolated encoder feedback, CAN-FD segment, STO behind the safety controller |
| 29 | Tool-axis drive | 6–10 | CiA 402, 24 V or 48 V per axis; conformal-coated, in a sealed desiccant-conditioned enclosure |
| 30 | In-tool micro-actuator drive | 6–9 | 24 V, CAN-FD; **the tool controller enforces a maximum of 2 energised simultaneously** (§10.5) |
| 31 | Leg load cell + amplifier | 4 | SF-12 proof, and the leg-contact proof |
| | **Safety** | | |
| 32 | Safety controller | 1 | Configurable, PL d minimum and PL e capable; AMR / axis-synchronisation function blocks; safety-rated operating-mode selection |
| 33 | Safety laser scanner | 2 | **Provisional.** IP65, ≥5 m protective range, 270°, Type 3 / SIL 2 / PL d Cat 3, encoder inputs for speed-dependent zones, ≥32 area patterns. **The chosen class is rated non-condensing and is therefore out of specification against the environment of record** — this line carries a heated, purged window housing and an escalation path to an IEC 62998 outdoor-rated scanner (risk R-04) |
| 34 | Heated, dry-air-purged scanner window housing | 2 | Required by the above; manufacturer confirmation of the rating with the housing fitted is a gate |
| 35 | 60 GHz FMCW presence radar | 2 | Foliage-tolerant in-row human presence; supervisory layer for SF-01 |
| 36 | Dual-channel safety inclinometer | 1 | Two independent MEMS channels; SF-07 and SF-12 |
| 37 | E-stop mushroom head | 4 | ISO 13850, dual channel; chassis ends and mast base, plus the pendant's own |
| 38 | Wireless e-stop pendant | 3 baseline | One per worker present in the house during robot operation; the quantity scales with the crew size on site, and the robot refuses autonomous motion if fewer pendants than registered workers report in |
| 39 | Service pendant with three-position enabling device | 1 | Manned mode per §11.2 |
| 40 | Compliant bumper with monitored switch | 2 | Front and rear |
| 41 | Monitored safety relay, brake release | 2 | Dual channel, with release-proof readback |
| 42 | Mast height limit switch + absolute encoder channel | 1 each | Two independent channels for the SF-10 / SF-12 proof |
| 43 | Leg position switch | 4 | SF-12 proof |
| 44 | Row-mouth interlock beacon, portable wireless | 2 | PL c; makes the row refusal independent of the Farm Brain and of the camera |
| | **Imaging, sensing and tool electronics** | | |
| 45 | GMSL2 camera, canopy and mast | 4 | Per §6; IP67 housings, glass windows |
| 46 | Navigation stereo camera | 1 | On its own capture path; see the §6 interface-plane note |
| 47 | Wrist and arm close-range depth camera | 4 | USB3 on the mitigated path of §1.2 |
| 48 | Radiometric thermal camera + in-frame reference emitter | 1 + 1 | One temperature-controlled reference emitter **per thermal channel**, not one per machine |
| 49 | Wrist thermal array + reference emitter | 2 + 2 | As above |
| 50 | Snapshot multispectral camera | 1 | Per §6 |
| 51 | Downward surface-classification camera + LED | 1 | Surface tagging, slip ground truth, bunched-film detection |
| 52 | Row-marker reading camera | 1 | AprilTag/QR row-head markers and plant tags |
| 53 | 3D navigation LiDAR | 1 | Roof-mounted, IEEE 1588 capable |
| 54 | Chassis IMU | 1 | Non-safety; heading, slip and dig-in observables |
| 55 | Strobed LED illumination channel + constant-current driver | 2 | 48 V input, hardware-triggered, shielded sub-enclosure |
| 56 | Mast climate sensor stack | 1 | Air temperature, RH and PAR at the working height |
| 57 | Crate load cell + amplifier | 2 | Per-crate yield weighing |
| 58 | Sterilisation-station instrumentation | 1 set | Induction hot-knife temperature sensing with closed-loop control, dwell timer, disinfectant level and conductivity sensing, dosing-pump flow sensing, and a **cycle-complete signal read by the safety/tool controller that blocks the next cut if the cycle did not complete**; cycle logged per plant |
| 59 | Micro-sprayer instrumentation | 1 set | Flow sensor, pressure transducer, tank-level sensor, nozzle-blockage detection by pressure signature; all wetted materials declared pesticide-compatible |
| 60 | Wheel-wash arch control and flow sensing (dock-mounted) | 1 | Triggered on return and on every block change |

### 13.2 Per hectare: fixed IoT and infrastructure

Built from **one stated bay count and one node-per-bay rule**: a 1 ha house is taken as **10 bays**, one climate node per bay, and the sensors inside a node are counted once — never again as separate line items.

| # | Item | Qty per ha | Specification |
|---|---|---|---|
| 1 | Bay climate node | **10** (1 per bay) | One node carrying **two** air temperature/RH sensors at two heights, one CO₂ sensor and one PAR sensor; LoRaWAN IN865; M12 sensor interfaces; per-node energy budget in §9 |
| 2 | Root-zone node | **10** (1 per bay) | Substrate water content, bulk EC and temperature, drain-tray flow, **plus inline EC and temperature on the drip line and in the drain gutter** so that the delta-EC control variable actually has an instrument |
| 3 | Leaf-wetness node | **10** (1 per bay) | Fixed 45° sensor at canopy height, plus one sensor per node at the **stem-wound height** that the robot's own de-leafing creates |
| 4 | Sticky-trap camera node | **6** | Placement rule: one per bay in the six bays nearest doorways, vents and the previous season's hotspots; **yellow and blue traps both**; diffuse or cross-polarised illumination; resolution derived from pest size in §9 |
| 5 | Fixed thermal reference node | **2** | Named for what it is: a **sampled bay-level reference**, not a per-bay instrument. Ethernet, air-purge housing |
| 6 | Reference-grade CO₂ instrument | 1 | The unit the node fleet is trued against, with a stated recalibration interval. Node-class sensors map gradients and trends, **not** closed-loop enrichment setpoints |
| 7 | LoRaWAN gateway | **1 per 2 ha** (so 1 for a ≤2 ha farm), redundant pair above 2 ha | IN865. **The exact regional SKU and its WPC conformity are unverified and must be confirmed** |
| 8 | Wi-Fi 6 access point | **6–10** | IP65, mounted above the crop wire at 4.2–4.5 m on row centrelines, sealed PoE runs; control plane on 2.4 GHz for range margin. The link budget closes at ~40 m along a row |
| 9 | Industrial PoE switch, 8-port | 2 | M12 or sealed RJ45, PTPv2 capable |
| 10 | Farm edge server | **1 per farm** | CPU + GPU class sized for the §8 workload; RAM and storage sized from the imaging volume (**12–18 GB per pass** of derived features and sampled frames, not the ~250 GB of raw data, which is never uploaded); documented retention policy |
| 11 | Online UPS for the edge server and network | 1 per farm | Sized for a clean shutdown plus 30 min of ride-through; grid quality is a site variable |
| 12 | Dock-side charger assembly | 1 per farm | 48 V / 50 A, 2.4 kW total, IP-rated cabinet outside the growing area, anti-condensation heater, CAN link to the robot's BMS |
| 13 | Dock distribution board | 1 per farm | 4-pole 30 mA Type B RCBO, IP65, TN-S with ≤1 Ω local electrode, equipotential bonding of gutters, structure and pad |
| 14 | Dock smoke/heat detector interlocked to the charge contactor | 1 per farm | Opens the charge contactor on alarm |
| 15 | Row-head marker and plant-ID tag set | per row / per 5–10 m | AprilTag or QR row-head and row-end markers; plant-ID tags, RFID from Phase 2 |
| 16 | Row-end magnet + reed switch | 1 per row | Hard-wired into the drive permissive, independent of perception |

---

## 14 Certification and compliance

**The honest headline first: no Indian mandatory certification currently applies to an off-road autonomous farm machine.** We will not claim a certification that does not exist. The route is therefore an evidence route rather than a certificate route, and it is set out item by item below.

### 14.1 Battery and pack

| Instrument | Status and applicability | Our position |
|---|---|---|
| **IEC 62619** — secondary lithium cells and batteries for **industrial** applications, Edition 2.0 (2022) ([Ed 2.0 preview](https://webstore.ansi.org/preview-pages/iec/preview_iec62619%7Bed2.0.cmv%7Den.pdf)) | Adopted in India as **IS 16805**, dual-numbered to IEC 62619 ([BIS IS 16805 record](https://services.bis.gov.in/php/BIS_2.0/bisconnect/knowyourstandards/Indian_standards/isdetails/MjM2ODc=)). A later IS 16805 edition appears in the BIS catalogue and **its edition and date must be confirmed directly with BIS** | **The primary pack standard for this robot.** An autonomous industrial machine's traction pack is an industrial application, not a portable or L-category EV battery. Design and test to it |
| **IEC 62133-2 / IS 16046** — portable sealed secondary lithium cells and batteries | **Mandatory in India under BIS CRS**, model by model; a foreign mark does not substitute. Rated-capacity verification guidelines apply to IS 16046 Part 2 ([rated-capacity verification](https://mercomindia.com/bis-mandates-rated-capacity-verification-guidelines-for-lithium-batteries)) | **Not applicable to the traction pack, but applicable to every portable battery we ship**: handheld terminals, the leaf-punch sampler, portable lateral-flow kit power, spare tool batteries, the wireless e-stop pendants. An easy compliance miss, so it is on the Phase 2 gate list. Imported **cells** also need their own IEC 62133 / 62619 test reports |
| **UN 38.3** | Mandatory for transporting cells or packs by air, sea or road. Treated as established transport practice; the applicable edition is confirmed with the test laboratory before shipment | Required before a robot or a spare pack leaves the factory; test reports confirmed for the chosen cells |
| **AIS-156** — Indian Automotive Industry Standard, aligned to UN R136 ([AIS-156 Amendment 2](https://morth.nic.in/sites/default/files/ASI/AIS%20156_Amend%202.pdf)) | **Its legal scope is L-category vehicles: electric two- and three-wheelers and e-cycles. It does not apply to a non-road greenhouse robot**, and claiming otherwise would be wrong | **Certify formally to IEC 62619 / IS 16805, and voluntarily run the AIS-156 pack-level abuse suite** — thermal propagation, overcharge, over-discharge, short circuit, mechanical shock and crush, vibration, water immersion — at an Indian laboratory, because that is the suite Indian laboratories are tooled for. Stated as a voluntary deliverable, with its legal scope stated alongside |
| **BIS Quality Control Order scope for industrial lithium packs** | **No Quality Control Order covering industrial lithium traction packs has been identified.** The recent QCO activity concerns **primary** batteries, a different product class ([BIS battery standards list](https://www.services.bis.gov.in/php/BIS_2.0/dgdashboard/published/sub_sub_grp_stn_list/280)) | **Unresolved and time-sensitive.** Indian battery regulation is moving quickly. No definitive compliance claim is made without confirmation from compliance counsel or an accredited laboratory, and a **standing quarterly re-check is written into the project plan** |
| **UL 1973 / UL 2271 / UL 2580** | Export-oriented pack standards | Relevant only if the robot is exported; UL 2271 is the closest existing standard to a battery-electric light industrial vehicle. Market signal: commercial AMR packs in this class are marketed as UL Listed ([an AMR pack example](https://www.fluxpower.com/product/c48)) |

### 14.2 Machine, control system and radio

| Instrument | Applicability | Our position |
|---|---|---|
| **ISO 18497-1/-2/-3:2024** — safety of partially automated, semi-autonomous and autonomous agricultural machinery ([-1](https://www.iso.org/standard/82684.html), [-2](https://www.iso.org/standard/82686.html), [-3](https://www.iso.org/standard/82687.html)) | **This is the applicable autonomy standard.** It replaced ISO 18497:2018 and split it into machine design principles, **obstacle protection systems** (-2) and **autonomous operating zones** (-3), which map almost exactly onto a polyhouse block | **Conformity intent declared against ISO 18497:2024.** The superseded 2018 edition is not cited anywhere |
| **ISO 3691-4:2023** — driverless industrial trucks ([preview](https://webstore.ansi.org/preview-pages/ISO/preview_ISO+3691-4-2023.pdf)) | Clause 4.1.3 electrical requirements and clause 4.4 **automatic battery charging**; a published AGV safety analysis tabulates 27 safety functions with a minimum PLr each, and **automatic battery charging is among them** ([AGV safety whitepaper](https://tuv.com/content-media-files/master-content/services/industrial-services/pdf/tuv-rheinland-automated-guided-vehicle-whitepaper-2021.pdf)) | Used as the **implementation pattern** for zone switching and automatic charging. **Automatic charging is designed, documented and validated as a safety function with a determined PLr**, not as a convenience feature. A revision of this standard is already in development |
| **ISO 13849-1** | Performance level per safety function | PLr per function from the risk assessment; PFHd computed per chain (§11.2) and documented with architecture category, diagnostic coverage and MTTFd per channel |
| **EN ISO 12100** | The risk assessment the whole safety case rests on | Documented, reviewed with the client, and the source of every PLr in §11.2 |
| **IEC 60204-1 Ed 6.1 (2016 + Amd 1:2021)** ([scope document](https://webstore.iec.ch/p-preview/info_iec60204-1%7Bed5.0%7Db.pdf) — note this link is the Edition 5.0 preview; the edition we build to is 6.1) | Electrical equipment of machines: disconnection and isolation, protective bonding, protection against direct and indirect contact, emergency-stop categories, marking, and the technical documentation set | Governs the whole electrical build. **Holding the bus ≤60 V DC (PELV, cl. 6.4) materially simplifies the direct and indirect contact requirements in a wet house** — the single largest reason for the 15S choice |
| **ISO 13850** | Emergency stop | 4 mushroom heads plus a wireless pendant, Category 1 stop, PL d Cat 3 |
| **EN ISO 10218-1/-2 and ISO/TS 15066** | The arms and collaborative operation | The arm manufacturer's own conformity plus our integration. The separation-distance arithmetic and the honest conclusion it forces are in §11.2 |
| **IEC 61000-6-2 / -6-4, CISPR 11 Group 1 Class A, IS 6873** | EMC | §12.3. One pre-compliance iteration in Phase 1 at an NABL-accredited laboratory, then the formal test on the first integrated machine |
| **IEC 60529; IEC 60068-2-30; IEC 60068-2-6 / -2-64** | Ingress; damp-heat cyclic; vibration and random vibration | §12.5 and §15. An IP code does not cover condensation, which is why damp-heat cyclic is a separate named test |
| **WPC / DoT radio** | LoRaWAN **IN865 (865–867 MHz)** licence-exempt use, Wi-Fi 6, LTE, 60 GHz radar | **The power limit, its unit (the Indian exemption expresses ERP, not EIRP — a 2.15 dB difference) and the carrier-bandwidth condition are to be read from the WPC gazette notification itself.** Until that is done the node sampling regime is **provisional**, and the widely repeated claim that there is no duty-cycle limit is not treated as a design licence. ETA/WPC equipment approval is confirmed for every radio module fitted |
| **CEA Measures Relating to Safety and Electric Supply** | The dock's AC installation | Installed and signed off by a licensed electrical contractor |
| **Insecticides Act / CIB&RC** | Autonomous spot spraying | **No Indian regulation currently addresses autonomous application equipment.** We state that, and the contractual position that follows: application happens under the client's own licensed supervision, the robot's spray log is an auditable record, and the robot is excluded from a block during application and until the label re-entry interval expires |
| **Export route**, if and when | **Machinery Regulation (EU) 2023/1230** — replacing 2006/42/EC, applicable from January 2027, inside the Phase 3 window, and introducing specific requirements for machinery with self-evolving behaviour — plus the **EU Battery Regulation 2023/1542**, **RED** for the radios, and EN ISO 12100 | The self-evolving-behaviour clauses are mapped against the autonomy levels in document 03. UL 2271 is a separate US-market line, not an EU answer |

**The route, in order:** EN ISO 12100 risk assessment → PL calculation per safety function → **third-party functional-safety review by an accredited assessor**, with particular attention to the two genuinely new items (the stabiliser-leg permissive chain SF-12/SF-13, and the braking performance of a direct-drive wheeled vehicle on low-µ surfaces SF-03/SF-04) → EMC pre-compliance, then formal test → **CE-equivalent self-declaration with the third-party review attached** → factory and site acceptance tests against a written protocol countersigned by the client's engineering team. Separately: **unattended night operation and the LFP pack are declared to the client's insurer before the pilot**, and we supply the technical file.

---

## 15 Test plan

Every row has a method and a numeric pass criterion. Phase: **P1** bench and first integrated machine, **P2** prototype on site, **P3** production.

| # | Test | Method | Pass criterion | Phase |
|---|---|---|---|---|
| T-01 | **Energy budget measurement** | Per-consumer shunt and CAN logging at ≥10 Hz streamed to the farm time-series database, across scouting, harvest, transit and leg cycles, on each of the six surfaces | Measured per-consumer averages and peaks published, and §10.1 replaced by them; every line's discrepancy explained rather than averaged away | P1 |
| T-02 | Pack capacity and usable energy | Constant-power discharge at 640 W to the 15 % state-of-charge cut-off, at 25 °C and at 45 °C | ≥5.12 kWh at 25 °C; the 45 °C value recorded as the hot-season planning figure | P1 |
| T-03 | One-charge autonomy | Mission-representative duty cycle to the return-to-dock threshold | ≥7.5 h on the harvest mix and ≥8.6 h on the scouting mix, ±10 % | P2 |
| T-04 | Charge cycle time | Full cycle from 10 % to 100 % at 2.4 kW, cells at 25 °C and at 42 °C | 2.6 h ± 0.2 h cold; ≤4.2 h with the 30 A derate active | P1 |
| T-05 | **BMS CCL/DCL authority** | Force cell temperature above 40 °C and above 45 °C with a heated jig, then command full charge | Charger current follows CCL within 2 s; **no fault, no trip, no override**; the mission planner respects DCL | P1 |
| T-06 | Opportunity-charge value | 10 min dock session; measure delivered energy and the runtime it buys | ≥0.35 kWh delivered; ≥30 min of runtime at 640 W | P2 |
| T-07 | Pre-charge and contactor | 50 close/open cycles against the full 10 mF drive bus; measure inrush and contact condition | Peak inrush ≤3 A; no contact welding or measurable erosion; 3τ ≤0.7 s | P1 |
| T-08 | Regen clamp | Full 1.75 m mast descent with both arms decelerating and the pack CCL forced to zero | Bus never exceeds 56.5 V; resistor temperature within rating; ≥880 J absorbed per event at ≤20 % duty | P1 |
| T-09 | Insulation monitoring | Inject a calibrated 20 kΩ leakage between bus and chassis, wet and dry | Trip and event raised below 500 Ω/V; **no nuisance trip during a 2 bar wheel rinse** | P2 |
| T-10 | AC-side protection | Type B RCBO trip test with a DC residual component injected | Trips within the standard time at 30 mA | P2 |
| T-11 | **Pack abuse suite** | IEC 62619 / IS 16805 programme, plus the voluntary AIS-156 pack suite at an Indian laboratory | Pass per standard; thermal propagation contained; report issued | P2 |
| T-12 | **Dock capture envelope** | 200 autonomous docking attempts with deliberate ±60 mm lateral and ±5° yaw offsets, on wet and dusty aprons | ≥99 % first-attempt capture, 100 % within two attempts; pilot-pin sequence correct every time | P2 |
| T-13 | Dock contact endurance | 10,000 mating cycles with periodic contact-resistance measurement under disinfectant aerosol exposure | Contact-resistance rise ≤50 % of initial; no arcing; the trend visible in telemetry before failure | P3 |
| T-14 | **E-stop chain timing** | Trigger each of the 4 heads and the wireless pendant in every operating state | Motion power removed and brakes applied within 150 ms; **control and compute domains stay alive and report state**; Category 1 stop confirmed | P1 |
| T-15 | Scanner response and zone switching | Standard test body at each field boundary, at each speed and each mast-height zone | OSSD within the rated response time; the correct zone active for every speed / height / tool-state combination; no gap between zone sets | P1 |
| T-16 | **Stopping distance per surface** | Measured on dry concrete, wet concrete, wet film, loose sand and an 8 % wet downgrade, at the specified speeds | ≤600 mm on paths, ≤150 mm in-row, matching §11.2 within 15 % | P2 |
| T-17 | **Brake hold and automatic brake test** | Static hold on a 10 % slope at gross mass, then the daily automatic test routine on each of the five brakes | Hold with ≥1.65× margin; rotation ≤1.5° in the automatic test; **a deliberately weakened brake is detected** and the machine goes to a safe state | P1 |
| T-18 | Ingress | IEC 60529 to each declared code per §12.5, including the 2 bar rinse on wheels, arches and legs | No ingress to the declared code; results recorded quantitatively | P2 |
| T-19 | **Condensation endurance** | IEC 60068-2-30 damp-heat cyclic, 25→45 °C, 95 % RH, 6 cycles, powered and unpowered | No functional failure, no corrosion, and no optical-window fogging that degrades a safety function; membrane vents verified | P2 |
| T-20 | Vibration and shock | IEC 60068-2-6 sine and -2-64 random, to a profile **measured on the real machine** over hose crossings, film folds and a 40 mm sill | No connector back-out, no solder or conformal-coating failure, no intermittent CAN | P2 |
| T-21 | **EMC** | IEC 61000-6-4 emissions and IEC 61000-6-2 immunity per port at the §12.3 levels, with strobe, inverters and inductive link all active; dock equipment to CISPR 11 Group 1 Class A | Criterion A for every safety function and for CAN; criterion B for imaging with affected frames discarded and re-taken; limits met with ≥6 dB margin where achievable | P2 |
| T-22 | Harness build inspection | Inspection against rules H1–H8 and the numbered harness drawing | 100 % compliance; any deviation redlined into the drawing before sign-off | P1 |
| T-23 | Harness flex endurance | 2 × 10⁶ mast strokes on the energy chain with all cable types fitted | No conductor or shield failure; insulation resistance within specification at the end | P3 |
| T-24 | **Thermal soak and derating** | 8 h at 45 °C ambient at full compute and perception load, then a forced ramp to 50 °C | Compute inlet ≤60 °C; the stated derating steps occur at the stated thresholds and are **logged and reported, not silent**; no thermal shutdown below 65 °C internal | P2 |
| T-25 | **Mast / leg permissive (SF-12)** | Attempt to raise the mast above 1.5 m with each of the four leg proofs, the suspension-lock proof and the level proof defeated in turn | Raise inhibited in every single-fault case; loss during work produces arm stop and mast retract within 500 ms | P1 |
| T-26 | Transit interlock (SF-10) | Attempt transit motion with mast high, arm unstowed and legs down, in all combinations | Drive inhibited in every case | P1 |
| T-27 | Tilt interlock (SF-07) | Hose and film-fold crossings as a nuisance test; a deliberate 10° tilt as the function test | No nuisance trip on a 40 mm hose crossing; arm stop and mast retract on >1.5° pitch or >1.0° roll deviation from the surveyed slope; drive stop at the 10° absolute limit | P2 |
| T-28 | Absolute position retention | 50 hard power removals at random mast and tool-axis positions | No re-homing required; position error ≤1 mm on resume | P1 |
| T-29 | PTP time sync | Hardware-timestamped comparison of LiDAR, camera trigger and edge-server clocks over 24 h | Offset ≤100 µs across all nodes. If the carrier cannot deliver it, R-10's external boundary clock plus hardware sync line is adopted **in P1, not P2** | P1 |
| T-30 | **Sterilisation efficacy and interlock** | ToBRFV lateral-flow and swab culture (with RT-PCR on a sample set) of tool surfaces after a cycle on deliberately contaminated tools; plus an interlock test with the cycle aborted | No detectable transfer above the method's limit; **the next cut blocked in 100 % of aborted-cycle trials**; per-plant cycle log complete | P2 |
| T-31 | Micro-sprayer instrumentation | Blocked-nozzle and empty-tank injection | Blockage detected within 2 s from the pressure signature; spray inhibited; event raised | P2 |
| T-32 | **Degraded-mode matrix** | Each row of the §11.4 table induced deliberately | Observed behaviour matches the specified behaviour in every row; no row produces an unspecified state | P2 |
| T-33 | Radio coexistence and link budget | LoRaWAN uplink success and Wi-Fi throughput measured along a full row with every other radio transmitting and the canopy wet | ≥99 % uplink success at the planned sampling interval; Wi-Fi closes to 40 m along a row; no measurable effect on the 60 GHz presence function | P2 |
| T-34 | Energy-per-task dataset | 30 days of continuous logging across all tasks and surfaces | A published energy-per-task table against which the Farm Brain's mission-energy prediction is trained and validated | P2 |

---

## 16 Risks and end-of-life watch-list

### 16.1 Risks

Likelihood (L) and impact (I) are H/M/L. The owner is the discipline that closes the risk, not a person.

| # | Risk | L | I | Mitigation and trigger |
|---|---|---|---|---|
| R-01 | **The §10.1 energy budget is wrong**, because no published greenhouse-robot power budget exists to calibrate against and rolling resistance on sand is the most uncertain term in it | H | H | T-01 measures it in Phase 1 on all six surfaces; the pack is sized with the 0.711 usable factor rather than an optimistic one; if measured consumption exceeds 800 W the answer is the hot-swap tray, **not** a third module, which would invalidate the traction and brake sizing |
| R-02 | **Charge derating at 40–45 °C removes the midday top-up** exactly when it is needed, turning an 11 h day into an 8 h day in April–June | H | H | Pack mounted low and shaded with sealed cold-plate cooling; BMS-enforced derating; the Farm Brain front-loads charging into cool hours; T-04 and T-24 quantify it; the hot-season column of main proposal §3.6 already carries the penalty |
| R-03 | **Calendar ageing at sustained high temperature dominates cycle ageing**, so vendor cycle-life figures (measured at 25 °C) overstate service life in this climate | H | M | No vendor cycle figure is quoted to the client as expected life; SOH measured per module and logged; the replacement forecast is built from measured SOH after one season |
| R-04 | **The recommended safety scanner class is rated non-condensing and the environment of record is condensing** | H | H | Heated, dry-air-purged window housing with manufacturer confirmation of the rating as a **gate**; a fully specified escalation path to an IEC 62998 outdoor-rated scanner; the §13 line stays marked provisional until the gate passes |
| R-05 | **The risk assessment finds PL e** for the protective stop, which the chosen scanner cannot reach — the scanner pair already accounts for 84 % of the chain PFHd | M | H | The PFHd arithmetic is published now (§11.2) so the consequence is visible before the assessment, not after; escalation to a PL e scanner family and controller is pre-identified with its zone-count and mounting consequences listed |
| R-06 | **No official ROS 2 driver verified for the recommended scanner class** | H | M | Either an in-house driver over its 100BASE-TX output is budgeted in Phase 1, or scan data is taken only through the safety controller and the navigation LiDAR serves Nav2 |
| R-07 | **Speed-and-separation monitoring cannot be satisfied in a 0.8 m path** — the formula gives 0.65 m | H | M | Not claimed. In-row operation is a permanent reduced-speed regime with a protective stop; manned mode is a safety-rated selection; **no muting path is implemented at all** |
| R-08 | **Arm control boxes need AC**, so a DC-AC inverter adds 42 W of loss and a failure point that was not in the original budget | H | M | Declared openly in §10.1; inverter specified at 1.5 kW / 3.0 kW; a DC-input control-box variant deletes it, and that is the preferred configuration |
| R-09 | **Regen with a hot pack refusing current** pushes the bus onto the drives' absolute maximum | M | H | All motion drives specified ≥60 V; shared clamp sized on energy per event (880 J) with a 55.5 V threshold; T-08 proves it with CCL forced to zero |
| R-10 | **No carrier board with datasheet-stated IEEE 1588 hardware timestamping has been identified**, yet hardware-timestamped PTP is a hard requirement | M | M | Fallback designed now — external PTP-capable switch as boundary clock plus a hardware trigger line as the real time base — and **decided in Phase 1 (T-29)** rather than by a late board change |
| R-11 | **The 24 V rail is the classic undersizing failure**: tool micro-actuators plus brake coils plus scanners can exceed a nominally adequate converter | M | M | Simultaneity capped at two micro-actuators by the tool controller; a 700 W converter derated at 50 °C against a 497 W computed peak; T-01 measures the real rail peak |
| R-12 | **Dock contacts degrade** under disinfectant aerosol, fertigation salt film and sulphur vapour | M | M | Self-wiping silver-graphite contacts, contact-resistance trending at every dock event, and the **inductive link as the default** in sulphur-vapourising houses |
| R-13 | **A single dock is a single point of failure**, and with one robot it is the only scheduled charging path | M | H | The on-board IP67 charger works from any 230 V socket as a full fallback; a second dock is offered as a resilience option; the hot-swap tray removes the dock from the critical path entirely |
| R-14 | **BIS QCO scope for industrial lithium packs is unresolved and the regulation is moving** | M | H | No definitive compliance claim without counsel or laboratory confirmation; a standing quarterly re-check in the project plan; portable-battery CRS obligations identified separately so they are not missed |
| R-15 | **WPC radio limits taken from secondary sources** (ERP vs EIRP, carrier bandwidth, duty cycle) | M | M | The gazette notification is read directly before the node sampling regime is frozen; until then the regime is provisional |
| R-16 | **EMC discovered late.** Three aggressors and three victims share one machine | M | H | One pre-compliance iteration in Phase 1; the §12.3 design measures built in from the start; pre-certified power electronics chosen deliberately |
| R-17 | **Hub-motor harness failure** — a known early failure on washed, vibrating, dust-laden bases | M | M | Harnesses inside the frame with service loops at each arch; per-wheel current monitoring as early warning; IP65/66 at the gland; T-20's vibration profile measured on the real machine |
| R-18 | **Brake wear on a direct-drive machine is invisible** until the hold fails on a slope | M | H | Daily automatic brake test with logged slip angle; release-proof on every brake; a maintenance event before the margin falls below 1.2×; chocks and legs-as-parking-brake as procedure |
| R-19 | **Thermal design is at the edge**: 282 W into a 45–50 °C house with a 10–15 K budget | M | H | 19–28 W/K specified against a 30–60 W/K exchanger class; the derating policy published so the client can plan around it; T-24 verifies that the thresholds fire and are logged |
| R-20 | **The sterilisation interlock becomes the production bottleneck** if the cycle is slow or trips often | M | M | Thermal hot knife (3–5 s, no consumable) as the primary method for cutting tools; instrumented cycle with per-plant logging; T-30 measures both efficacy and false-abort rate |
| R-21 | **Imaging illumination cannot beat ambient** at the mast working distance in midday sun through film | M | M | A photometric budget computed per imaging role in §6 rather than asserted; heavy phenotyping imaging shifted to 22:00–06:00, which is better for controlled lighting in any case |
| R-22 | **Pack hot-swap introduces a manual-handling and electrical-safety hazard** — 30 kg modules, 60 kg pack | L | H | Tray and trolley mandatory and hand-lifting prohibited in the SOP; touch-safe first-make-last-break interface; pre-balance before paralleling modules |
| R-23 | **Parallel-module current sharing** can produce circulating currents if the two modules sit at different states of charge | M | M | Contactor-sequenced bus join with a pre-balance check before paralleling; per-module current telemetry on CAN; module imbalance above a threshold raises a maintenance event |
| R-24 | **Localisation accuracy, which on an unguided wheeled platform rests entirely on the sensing and fusion stack**, proves worse than ±3–5 cm on the client's own floor, and plant indexing drifts | M | H | Electronics-side mitigations only are listed here: per-wheel encoder quality, hardware-timestamped sensor fusion, row-end magnet and reed switch as a perception-independent end stop, and `index_suspect` flagging of any traverse whose odometry-to-tag residual exceeds 120 mm over 10 m. The localisation stack itself is main proposal §3.5 |

### 16.2 End-of-life and lifecycle watch-list

Reviewed annually. Each item has a named successor or a second source before it is designed in.

| Item | Status | Action |
|---|---|---|
| **Low-power open-source servo controller, v3.x class** | **Not recommended for new designs** by its own vendor, for new *and* existing designs | Excluded. The near-superset successor in the same family is used instead |
| **Compact controllers that are electrically unsuitable at 48 V** | One widely used compact controller derates to 400 W above 38 V; its successor is firmware- and CAN-compatible | Only the successor is designed in, and the older part is **not** an acceptable field substitution |
| **Older modular safety-controller platform** | No discontinuation notice found and the documentation is current, but the vendor's newer platform carries the forward-looking backplane and the unified configuration tool | Treated as a lifecycle risk; **the newer platform is specified for a new design** |
| **Traction/drive controller family ownership** | The family has changed corporate ownership; the most recent datasheet revision found in the relevant brushless line is dated August 2024 and no newer product was found | A second source in the same power and protocol class is identified. CiA 402 over CANopen is the portable abstraction, so a swap is an object-dictionary exercise rather than a rewrite |
| **"IP65 connectors in planning"** on one servo family | Stated as planned, i.e. **not available today** | Not relied on; any such part sits inside a sealed, conditioned enclosure |
| **Telescopic lift pillar line** | The product line has moved corporate owner and the brand naming has changed; current documentation must be obtained from the present owner | Specifications re-confirmed against current manufacturer documentation before the mast design freezes; a second pillar source is qualified because the mast is on the critical path |
| **Inductive charging system ownership** | The recommended inductive system's brand has changed corporate owner. This is the **single-source item with the longest service-life exposure** in the power system | The second source ([WirelessCharger 3.0 class](https://conductix.ch/en/node/18551)) is qualified in parallel, and the conductive dock remains the baseline so the inductive link stays an option rather than a dependency |
| **Edge AI module generations** | Successor families with far higher throughput are published, and at least one member of the newest family appears only in prose, with no specification table and no date | The planning pick is the member with a **full published specification table**. The unspecified member is a **watch item only**, with no dates or software-version numbers quoted until the manufacturer publishes them. Dense throughput is always the planning figure; sparse figures stay parenthetical |
| **ISO 18497:2018** | **Superseded** by ISO 18497-1/-2/-3:2024 | The 2018 edition is not cited anywhere |
| **ISO 3691-4:2023** | A revision is already in development | Annual re-check; the safety file is written so that clause renumbering is a documentation edit, not a redesign |
| **IS 16805 edition** | A later edition appears in the BIS catalogue; the edition and date are **unconfirmed** | Confirmed directly with BIS before the pack test programme is booked |
| **EU Machinery Regulation 2023/1230** | Applicable from January 2027, **inside the Phase 3 window**, with specific requirements for machinery with self-evolving behaviour | The export route is planned against 2023/1230 from the start, not against the superseded directive |
| **Battery cell size class** | The preferred ~75–105 Ah prismatic LFP cell specifications are **unverified** against current manufacturer documentation. The only prismatic cell class fully specified at the time of writing is a 280 Ah part, which is too large to give a modular, two-person-serviceable pack (one indivisible 15S cell block of that cell is ~13.4 kWh and ~81 kg) | Cell specifications confirmed from manufacturer spec sheets, with a second-source cell qualified to the same mechanical envelope, before the pack enclosure is tooled |

## 17 Sources

Links cited in this document, in order of first use.

1. <https://sensirion.com/products/catalog/SHT45-AD1F>
2. <https://github.com/ros-industrial/ros2_canopen>
3. <https://index.ros.org/p/canopen_402_driver/>
4. <https://www.pilz.com/en-INT/company/press/messages/articles/239220>
5. <https://www.sick.com/in/en/c/g547438>
6. <https://www.livoxtech.com/mid-360/specs>
7. <https://www.beckhoff.com/pt-br/company/applications-and-references/farm-to-fleet-engineering-the-future-of-robotic-greenhouse-harvesting.html>
8. <https://www.iso.org/standard/82684.html>
9. <https://www.iso.org/standard/82686.html>
10. <https://www.iso.org/standard/82687.html>
11. <https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/>
12. <https://connecttech.com/wp-content/uploads/2026/07/Product-Guide-2026_Interactive.pdf>
13. <https://nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-thor/>
14. <https://developer.nvidia.com/blog/introducing-nvidia-jetson-thor-the-ultimate-platform-for-physical-ai/>
15. <https://www.eenewseurope.com/en/nvidia-expands-jetson-thor-lineup-with-t3000-and-t2000-edge-ai-modules/>
16. <https://connecttech.com/ftp/pdf/AGX203_Rogue-RX_SpecSheet.pdf>
17. <https://connecttech.com/product/forge-carrier-for-nvidia-jetson-agx-orin/>
18. <https://www.forecr.io/blogs/news-press-releases/forecr-launches-five-new-edge-ai-platforms-powered-by-nvidia-jetson-agx-thor-and-jetson-agx-orin-processor>
19. <https://files.seeedstudio.com/wiki/reComputer-Jetson/seeed_jetson_agx_new_series.pdf>
20. <https://www.eenewseurope.com/en/seeed-launches-recomputer-j601-carrier-board-for-jetson-agx-thor/>
21. <https://reference-global.com/2/v2/download/article/10.2478/rtuect-2024-0021.pdf>
22. <https://mdpi.com/1996-1073/17/5/1244>
23. <https://directindustry.com/prod/ketterer/product-27646-2384453.html>
24. <https://acim.nidec.com/motors/motion-control/-/media/MotionControl/Products/PDS_SU-Series-AGV-subassembly.pdf>
25. <https://www.directindustry.com/prod/framo-morat/product-12812-2438018.html>
26. <https://directindustry.com/prod/electrocraft/product-9175-2414967.html>
27. <https://www.directindustry.com/prod/suzhou-honpine-precision-industry-co-ltd/product-4614476-2861089.html>
28. <https://moen.nidec.com/automation/Products/AGV-Solutions/AGV-Motors/LD-AGV-Motor>
29. <https://www.roboteq.com/products/products-brushless-dc-motor-controllers>
30. <https://www.generationrobots.com/media/roboteq/can-networking-manual.pdf>
31. <https://cdn.robotshop.com/media/R/Rob/RB-Rob-170/pdf/roboteq-sblg2360t-gen-4-brushless-dc-motor-controller-2-x-30a--60v-datasheet.pdf>
32. <https://www.maxongroup.com/maxon/view/content/epos-detailsite>
33. <https://www.maxongroup.com/medias/sys_master/root/9567255691294/EPOS4-Feature-Chart-En.pdf>
34. <https://www.maxongroup.com/medias/sys_master/root/9567255756830/EPOS4-Communication-Guide-En.pdf>
35. <https://leadshine.com/product_two/network-14-15.html>
36. <https://rosindustrial.org/news/2026/6/30/ros2canopen-natively-integrating-canopen-devices-into-the-ros-2-ecosystem>
37. <https://docs.odriverobotics.com/v/latest/hardware/pro-datasheet.html>
38. <https://docs.odriverobotics.com/v/latest/hardware/s1-datasheet.html>
39. <https://docs.odriverobotics.com/v/latest/hardware/micro-datasheet.html>
40. <https://mjbots.github.io/moteus/reference/hardware>
41. <https://github.com/mjbots/moteus>
42. <https://docs.odriverobotics.com/v/latest/hardware/odrive-comparison.html>
43. <https://www.hokuyo-aut.jp/search/single.php?serial=174>
44. <https://www.delta-emea.com/en-GB/products/Servo-Systems-AC-Servo-Motors-and-Drives/ASDA-B3-Series>
45. <https://webstore.iec.ch/p-preview/info_iec60204-1%7Bed5.0%7Db.pdf>
46. <https://www.surgicalroboticstechnology.com/company/ewellix/cpmt/>
47. <https://www.skf.com/in/products/motion-technologies/actuation-systems/telescopic-pillars/index.html>
48. <https://www.crossco.com/wp-content/uploads/2020/09/Ewelix-Liftkit-Brochure-and-Technical-Specifications.pdf>
49. <https://www.slsbearings.com/uploads/pdf/Ewellix_LIFTKIT-TM.pdf>
50. <https://www.skf.com/fr/products/motion-technologies/actuation-systems/telescopic-pillars/cpsm/index.html>
51. <https://www.priva.com/blog/horticulture/kompano-automated-leaf-cutting-robot>
52. <https://futurefarming.com/tech-in-focus/field-robots/kompano-is-fully-automated-leaf-cutting-robot-for-tomato-crops>
53. <https://www.universal-robots.com/manuals/latest/en/datasheets/ur5e/>
54. <https://www.universal-robots.com/manuals/EN/DataSheets/comparison_e-series_pdf_online/comparison_e-Series_en.pdf>
55. <https://www.doosanrobotics.com/en/product-solutions/product/e-series/e0509>
56. <https://www.boschrexroth.com/en/us/c/cobots-from-kassow-robots/>
57. <https://www.ufactory.cc/xarm-collaborative-robot/>
58. <https://fairino-doc-de.readthedocs.io/latest/_downloads/bd8a0e09a044448752c2d1bc3273832e/FAIRINO%20Product%20Catalogue.pdf>
59. <https://github.com/Kinovarobotics/ros2_kortex>
60. <https://www.littelfuse.com/products/fuses/automotive-passenger-car/high-current-fuses.aspx>
61. <https://goldberg.berkeley.edu/pubs/CASE2018-ron-tool-changer-submitted.pdf>
62. <https://ati-ia.com/Products/toolchanger/QC.aspx?ID=QC-11>
63. <https://www.ati-ia.com/app_content/Documents/9610-20-2254.pdf>
64. <https://www.ati-ia.com/Library/documents/ati_qc_cat.pdf>
65. <https://www.staubli.com/in/en/fluid-connectors/products/end-of-arm-tooling/automatic-robotic-tool-changers/model-overview.html>
66. <https://schunk.com/konfigurator-werkzeugwechsler-schnell>
67. <https://onrobot.com/en/products/quick-changer>
68. <https://onrobot.com/storage/datasheets/quick-changers/datasheet_quick_changers_v2.0_en.pdf>
69. <https://te.com/en/industries/commercial-industrial-vehicles/insights/connectors-in-harsh-applications.html>
70. <https://realsenseai.com/compare-depth-cameras/>
71. <https://orbbec.com/?p=26597>
72. <https://docs.luxonis.com/hardware/products/OAK-D%20SR.md>
73. <https://orbbec.com/products/stereo-vision-camera/gemini-335lg>
74. <https://www.stereolabs.com/products/zed-x>
75. <https://docs.luxonis.com/hardware/products/OAK%204%20D%20Pro>
76. <https://www.baslerweb.com/en-in/portfolios/embedded-vision/nvidia/>
77. <https://www.baslerweb.com/en-us/cameras/ace2/>
78. <https://www.baslerweb.com/en-us/cameras/gmsl/>
79. <https://oem.flir.com/en-au/products/boson-plus/>
80. <https://oem.flir.com/boson-family/>
81. <https://oem.flir.com/lepton>
82. <https://pmc.ncbi.nlm.nih.gov/articles/PMC7762989>
83. <https://optris.com/us/products/thermal-cameras/compact-line/xi-410-lt/>
84. <https://pmc.ncbi.nlm.nih.gov/articles/PMC6476550>
85. <https://pmc.ncbi.nlm.nih.gov/articles/PMC7308974>
86. <https://www.imec-int.com/drupal/sites/default/files/inline-files/SNm4x4%20snapshot%20hyperspectral%20imaging%20sensor_0.pdf>
87. <https://www.imec-int.com/drupal/sites/default/files/inline-files/XIMEA%20SNm4x4%20VIS%20range%20snapshot%20hyperspectral%20imaging%20camera_0.pdf>
88. <https://www.imec-int.com/drupal/sites/default/files/inline-files/Photonfocus%20SNm5x5%20NIR%20range%20snapshot%20hyperspectral%20imaging%20camera_0.pdf>
89. <https://dronelife.com/2025/08/19/ageagle-launches-rededge-p-green-camera-for-precision-agriculture/>
90. <https://www.globenewswire.com/de/news-release/2025/10/21/3170148/0/en/p.html>
91. <https://www.livingoptics.com/product/>
92. <https://ora.ox.ac.uk/objects/uuid:3c20ec97-8065-499b-955c-8e23067d156f/files/skw52jb03b>
93. <https://www.specim.com/products/specim-fx10/>
94. <https://www.automate.org/vision/case-studies/transformative-impact-of-hyperspectral-imaging-on-plant-phenotyping-case-phenotrait/boa>
95. <https://www.imec-int.com/drupal/sites/default/files/inline-files/CUBERT%20dual%20SNm%20snapshot%20hyperspectral%20imaging%20camera.pdf>
96. <https://ps.ueb.cas.cz/pdfs/phs/2025/02/12.pdf>
97. <https://www.eurekalert.org/news-releases/1092244>
98. <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4916182/>
99. <https://pmc.ncbi.nlm.nih.gov/articles/PMC10934453/>
100. <https://www.mdpi.com/1424-8220/24/5/1442>
101. <https://smartvisionlights.com/resources/lighting-basics-resources/machine-vision-lighting-technology/>
102. <https://www.automate.org/vision/news/2g-overdrive-series-2-000-strobes-per-second>
103. <https://www.imveurope.com/sites/default/files/LED%20Controllers%20White%20Paper%20-%20English.pdf>
104. <https://cordis.europa.eu/project/id/880753>
105. <https://www.thepacker.com/news/packer-tech/precision-over-pressure-how-eternal-ag-solving-hardest-challenges-autonomous-tom>
106. <https://ouster.com/insights/blog/introducing-rev8-os-family>
107. <https://ouster.com/rev8>
108. <https://www.hesaitech.com/product/jt16/>
109. <https://hesaitech.com/product/xt32>
110. <https://community.bosch-sensortec.com/mems-sensors-forum-jrmujtaw/post/bmi088-bias-instability-and-alignment-errors-not-specified-in-the-datasheet-UswQwo3Gr0OwqxD>
111. <https://www.sick.com/us/en/catalog/products/safety/safety-laser-scanners/nanoscan3/c/g568648>
112. <https://sensirion.com/media/documents/33FD6951/6A7C10A0/HT_DS_Datasheet_SHT4x_V7.3.pdf>
113. <https://publications.metergroup.com/Manuals/10386_PHYTOS31_Pages.pdf>
114. <https://library.metergroup.com/Manuals/20937_ATMOS41_Gen2_Manual_Web.pdf>
115. <https://cienciasagricolas.inifap.gob.mx/index.php/agricolas/es/article/download/4097/8571/45402>
116. <https://pmc.ncbi.nlm.nih.gov/articles/PMC3666089>
117. <https://pmc.ncbi.nlm.nih.gov/articles/PMC6277906>
118. <https://agris.fao.org/search/en/records/6473aa5e96fdec8b71b49584>
119. <https://pmc.ncbi.nlm.nih.gov/articles/PMC6277906/table/T3>
120. <https://eprints.soton.ac.uk/467917/1/1_s2.0_S0168192322002489_main.pdf>
121. <https://mail.pakbs.org/pjbot/papers/1502352431.pdf>
122. <https://link.springer.com/article/10.1007/s00271-005-0025-5>
123. <https://pmc.ncbi.nlm.nih.gov/articles/PMC3523646>
124. <https://data.ornldaac.earthdata.nasa.gov/public/above/Permafrost_ActiveLayer_NSlope/comp/20587_TEROS11-12_Manual_Web.pdf>
125. <https://www.grodan.com/product-overview/grosens>
126. <https://www.grodan.com/learning/ec>
127. <https://www.purdue.edu/hla/sites/cea/ph-ec-measurements-in-soilless-substrates/>
128. <https://www.extension.purdue.edu/extmedia/HO/HO-286-w.pdf>
129. <https://www.canr.msu.edu/resources/ph-and-ec-monitoring>
130. <https://www1.agric.gov.ab.ca/$department/deptdocs.nsf/ba3468a2a8681f69872569d60073fde1/a8c4299f1ebd92b787257bc7004ef42e!OpenDocument>
131. <https://resource.heltec.cn/download/RadioCore/RCC6/datasheet/RCC6_Datasheet_1.0.0.pdf>
132. <https://www.thethingsnetwork.org/wiki/LoRaWAN/Frequencies/By-Country>
133. <https://www.actility.com/?p=198542>
134. <https://docs.zephyrproject.org/2.5.0/reference/kconfig/CONFIG_LORAMAC_REGION_IN865.html>
135. <https://conductix.ch/en/node/18551>
136. <https://www.bonnenbatteries.com/product/48v-96v-144v-heavy-duty-amr-battery-systems/>
137. <https://www.fluxpower.com/product/c48>
138. <https://www.orionbms.com/products/orion-bms-standard/>
139. <https://www.orionbms.com/downloads/documents/orionbms2_specifications.pdf>
140. <https://www.orionbms.com/manuals/pdf/orionbms2_wiring_manual.pdf>
141. <https://www.orionbms.com/downloads/documents/orionjr2_specifications.pdf>
142. <https://cmbatteries.com/?p=22699>
143. <https://www.meanwell.com/Upload/PDF/NPB,NPP-E.pdf>
144. <https://connect.delta-q.com/rq-series>
145. <https://delta-q.com/wp-content/uploads/2024/10/RQ0700_Series_CE_EMC_Class_B_2023.09.05_signed.pdf>
146. <https://www.wiferion.com/en/products/etalink-3000-inductive-charging-with-3-kw/>
147. <https://www.conductix.us/sites/default/files/downloads/TNB_0083_IPS30_2_en_GB.pdf>
148. <https://solutions.staubli.com/agv-and-amr-industries>
149. <https://www.te.com/en/products/connectors/pcb-connectors/wire-to-board-connectors/intersection/blind-mating-mobile-charging-connector.html>
150. <https://acta.fih.upt.ro/pdf/2025-3/ACTA-2025-3-11.pdf>
151. <https://www.vicorpower.com/documents/datasheets/ds-DCM3717S60E13G5TN1-VICOR.pdf>
152. <https://webstore.ansi.org/preview-pages/ISO/preview_ISO+3691-4-2023.pdf>
153. <https://www.sick.com/nl/en/c/g186176>
154. <https://www.hokuyo-aut.jp/products/data.php?id=29>
155. <https://www.therobotreport.com/rbr50-company/sick-launches-extra-compact-2d-safety-laser-scanner/>
156. <https://www.leuze.com/en-in/products/safety/safety-laser-scanners>
157. <https://webstore.ansi.org/preview-pages/iec/preview_iec62619%7Bed2.0.cmv%7Den.pdf>
158. <https://services.bis.gov.in/php/BIS_2.0/bisconnect/knowyourstandards/Indian_standards/isdetails/MjM2ODc=>
159. <https://mercomindia.com/bis-mandates-rated-capacity-verification-guidelines-for-lithium-batteries>
160. <https://morth.nic.in/sites/default/files/ASI/AIS%20156_Amend%202.pdf>
161. <https://www.services.bis.gov.in/php/BIS_2.0/dgdashboard/published/sub_sub_grp_stn_list/280>
162. <https://tuv.com/content-media-files/master-content/services/industrial-services/pdf/tuv-rheinland-automated-guided-vehicle-whitepaper-2021.pdf>
