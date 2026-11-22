# 🏎️ Model Race Car – Fall 2026

> Design and build of a remotely controlled, electrically driven model race car with mechanical steering and braking, for the **Machine Elements Design** (MDP211 / MDP311) and **Mechatronics System Integration** (MCT331) courses at the Faculty of Engineering, Ain Shams University.

![status](https://img.shields.io/badge/status-in%20development-orange)
![course](https://img.shields.io/badge/course-MDP211%20%7C%20MDP311%20%7C%20MCT331-blue)
![semester](https://img.shields.io/badge/semester-Fall%202026-green)

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Competition Schedule](#-competition-schedule)
3. [Design Constraints](#-design-constraints)
4. [The Track](#-the-track)
5. [Scoring: Performance Index](#-scoring-performance-index)
6. [System Architecture](#-system-architecture)
7. [Reference Design Calculations](#-reference-design-calculations)
8. [Technical Inspection Checklist](#-technical-inspection-checklist)
9. [Mission 2: Mechatronics](#-mission-2-mechatronics)
10. [Deliverables](#-deliverables)
11. [Repository Structure](#-repository-structure)
12. [Getting Started](#-getting-started)
13. [Project Management](#-project-management)
14. [Team](#-team)
15. [Acknowledgements](#-acknowledgements)

---

## 🎯 Project Overview

The goal is to design and manufacture a model race car that:

- is driven by an **electric motor**,
- is **steered mechanically** around a figure-8 track,
- is stopped by a **mechanical brake**,
- is **controlled remotely** over any wireless protocol,
- carries an **11 kg dead weight** (the car's weight is measured **without** the payload).

Teams are evaluated on **fastest run**, **shortest braking distance**, and **lightest weight**.

### Subsystems

| Subsystem | Scope |
|---|---|
| **Mechanical** | Chassis (as light as possible), powertrain, wheel assemblies (shafts and bearings), steering, brakes |
| **Electrical** | Battery power optimisation and management for all systems |
| **Control** | Remote drive, steer and brake; **automatic stop on remote-link loss** |
| **Project Management** | Gantt chart, responsibility matrix, follow-up and monitoring plan |

---

## 📅 Competition Schedule

| Day | Date | Event |
|---|---|---|
| **Day 1** | Tuesday, **26 January 2027** | Static events, 10:00 – 20:00. Scrutineering and design report marking |
| **Day 2** | Wednesday, **27 January 2027** | Dynamic events (Mission 1 and Mission 2), starts 10:00 |

> ⚠️ A car that has not passed technical inspection by **20:00 on Day 1** is considered failed to compete.

---

## 🔒 Design Constraints

| # | Constraint |
|---|---|
| 1 | All car components must be **steel**. Exceptions for standard parts: brakes and pads, wheels, electronics, electric box, belts, tyres, bearings. Any other exception must be granted **in writing by email**. |
| 2 | Track is a **figure of 8**, travel distance **80.69 m**. |
| 3 | **One** battery for the motor drive. Max **10,000 mAh**, **24 V** (see note below). No external power supply. |
| 4 | A **separate battery** is allowed for the microcontroller. |
| 5 | Car starts from the start line **at rest**. The timer starts on the signal and the car must then start moving remotely. |
| 6 | Remote control via **any wireless protocol**. |
| 7 | Dead weight: hollow cylinder, **Ø220 mm outer, Ø30 mm inner, 60 mm thick, 11 kg**. |
| 8 | Minimum clear distance between wheels (straight position): **350 mm wide × 50 mm high**. The ground clearance also applies to Mission 2 sensors. |
| 9 | Flat **Ø125 mm** surface on the upper front nose, on the centreline, for inspection stickers. |

> 📝 **Note:** The written brief states a 12 V limit, but the lecture slides correct this to **24 V**. Confirm the current value with the course staff before finalising the electrical design.

---

## 🛣️ The Track

A figure-8 laid out on a **40 m × 20 m handball court**.

| Parameter | Value |
|---|---|
| Total distance | 80.69 m |
| Straights | 2 × 20 m (slope 1:2), crossing at O |
| Loops | 2 × radius **5 m** (centreline) |
| Lane width | 2 m (edges at 4 m and 6 m from each loop centre) |
| Loop centres | ±11.180 m from O along the long axis |
| Tangent points | (±8.944, ±4.472) m |
| Track overall | 34.36 m long, 12 m wide |

**Route:** start at **O** heading toward the right-hand loop → drive that loop **clockwise** → pass through O → drive the other loop **counter-clockwise** → finish at **O**. Checkpoint gates **CP1** and **CP2** sit at the loop apexes.

---

## 🏆 Scoring: Performance Index

```
PI = 100 × (0.6·S_t + 0.2·S_d + 0.2·S_w)
```

Each factor is `clip((worst − actual) / (worst − best), 0, 1)`:

| Factor | Weight | Best | Worst (scores 0) |
|---|---|---|---|
| **S_t** – 80 m run time | 60 % | 10 s | 100 s |
| **S_d** – braking distance after finish line | 20 % | 0.05 m | 10 m |
| **S_w** – car mass (without payload) | 20 % | 2 kg | 10 kg |

**Rounds**
1. **Preliminary:** up to 3 attempts per team, best PI counts. An attempt is lost if the car does not move or has a technical failure.
2. **Final:** top 10 teams run once more. **Final scores come from the final round only.**

**Minimum acceptance:** passes scrutineering, operates remotely, completes the 80 m course, and brakes clearly and effectively.

**Judges may also consider:** neat and compact design, manufacturing quality, well-defined fits, wireless communication and data display, creativity and additional features.

---

## 🧩 System Architecture

```
 ┌────────────┐   wireless   ┌──────────────────────────────────────────┐
 │ Remote     │ ───────────▶ │  Controller (microcontroller + own batt) │
 │ controller │ ◀─────────── │  • link-loss watchdog → AUTO BRAKE       │
 └────────────┘  telemetry   └───────┬───────────┬───────────┬──────────┘
                                     │           │           │
                              ┌──────▼─────┐ ┌───▼──────┐ ┌──▼────────┐
                              │ Drive motor│ │ Steering │ │ Brake     │
                              │ + driver   │ │ actuator │ │ actuator  │
                              └──────┬─────┘ └───┬──────┘ └──┬────────┘
                                     │           │           │
                              Reduction stage  Steering   Disc brakes
                              (belt/gear)      mechanism  (calipers)
                                     │           │           │
                                     └─────────  Wheels  ────┘

                 Main battery (≤ 24 V, ≤ 10 Ah) → motor drive
                 Master switch → cuts power in an emergency
```

*(Replace with your final architecture once the design is frozen.)*

---

## 🧮 Reference Design Calculations

The course slides give a worked example. **Every value is a teaching assumption, not a measurement.** Replace each with your own numbers and state their source.

### Drive motor sizing (worst case: acceleration to top speed)

| Parameter | Example value |
|---|---|
| Car mass (with payload) | 16 kg (≈ 5 kg car + 11 kg payload) |
| Target acceleration | 2 m/s² |
| Design top speed | 7 m/s |
| Rolling resistance C_rr | 0.02 |
| Wheel radius | 0.1 m |
| Tyre friction μ | 0.6 |
| Weight on driven wheels | 60 % |
| Overall efficiency | 0.70 (0.90 gear × 0.80 motor × 0.97 controller) |
| Motor no-load speed at 24 V | 6,000 rpm |
| Torque constant k_t | 0.038 N·m/A |
| Armature resistance R_a | 0.2 Ω |

| Step | Result |
|---|---|
| Traction force `F = m·a + C_rr·m·g` | 35.1 N |
| Wheel torque / speed | 3.51 N·m / 668 rpm |
| Wheel power / electrical power | 246 W / 351 W (≈ 14.6 A from the battery) |
| Gear ratio `G = 0.75·N₀ / N_w` | 6.7 : 1 |
| Motor torque / current | 0.58 N·m / 15.2 A |
| Voltage check | 20.9 V required, below 24 V ✅ |
| Traction check | 56.5 N available vs 35.1 N needed ✅ |
| Heating (30 s on a 0.3 kg motor) | ≈ 11 K rise |

**Selection rules of thumb:** motor max power `V²/(4·R_a)` ≥ 2× required shaft power; controller current rating above peak motor current (≥ 25 A here); N₀ between 4,000 and 8,000 rpm for a single 4:1 to 12:1 stage; keep a 20 to 25 % torque margin.

### Braking system

| Parameter | Example value |
|---|---|
| Speed at brake application | 7 m/s |
| Total delay before brakes act | 0.2 s |
| Target deceleration | 4 m/s² (≈ 68 % of grip limit) |
| Disc effective radius | 50 mm (120 mm OD / 80 mm ID) |
| Pad–disc friction μ_p | 0.4 |
| Clamp-force safety factor | 1.25 |

| Step | Result |
|---|---|
| Stopping distance `v₀·t_d + v₀²/(2·a_b)` | 1.4 + 6.1 = **7.5 m** (inside the 10 m run-out) |
| Brake torque per wheel | 1.6 N·m |
| Clamp force per caliper | 50 N |
| Servo torque (4:1 lever, 20 mm horn) | ≈ 1.1 N·m, so choose ≥ 1.5 N·m |
| Heat per stop (392 J over 4 discs) | ≈ 1.4 K per disc |

**Tips:** the delay costs distance (0.2 s at 7 m/s = 1.4 m), and braking distance scales with v². Finishing at 5 m/s instead of 7 m/s cuts the stop from 7.5 m to about 4.1 m. Validate deceleration by testing at 3, 5 and 7 m/s on the actual court.

### Steering

Key relations used in the course material:

- Ackermann geometry: `tan δᵢ = L / (R − T/2)`, `tan δₒ = L / (R + T/2)` (L = wheelbase, T = track, R = turn radius)
- Scrub moment: `M_s = μₑ · W · h`, with `h = √(d² + (a/3)²)`
- Track-rod force: `F = (M_T1 / a₁)·cos γ₁ + (M_T2 / a₂)·cos γ₂`

> Useful design target: the car must negotiate the **5 m radius** loops, so check the required steering angles and the steering actuator torque against this radius.

---

## ✅ Technical Inspection Checklist

The car must be presented **ready to race**. The team appoints one **inspection responsible person** who knows the car and can demonstrate compliance autonomously. **No changes are allowed after passing inspection.**

### Functional
- [ ] Operates remotely (drive, steer, brake)
- [ ] Operative mechanical steering
- [ ] Operative mechanical braking
- [ ] Design report, innovation page and marketing brochure presented

### Mechanical: fasteners
- [ ] Critical fasteners at least **M4, grade 8.8**, hex bolts or socket head cap screws
- [ ] Positive locking on critical fasteners (safety wire, cotter pin, nylon lock nut ≤ 80 °C, prevailing-torque nut, locking plate, tab washer). **Pre-tension and adhesives do not count.**
- [ ] At least **2 full threads** project beyond any lock nut
- [ ] Adjustable tie-rod ends have **jam nuts**
- [ ] Wheel studs: steel or titanium, not hollow, not extended or composite
- [ ] Single-nut wheel mounts have a device retaining the nut and wheel
- [ ] Washers under every nut or rotating screw head

### Mechanical: dimensions and structure
- [ ] Static ground clearance **≥ 50 mm** and width **≥ 350 mm** (excluding tyres and sensors), with battery and dead weight fitted
- [ ] **≥ 5 mm** radial clearance between rim and any non-rotating part at full steering lock
- [ ] Steering free play **≤ 7°** measured at the steering motor
- [ ] Positive **steering stops on the rack**
- [ ] Bolted joints in primary structure: edge-distance ratio **e/D ≥ 1.5**
- [ ] Welded seams not mechanically altered
- [ ] Clear Ø125 mm flat area on the upper nose for stickers

### Electrical
- [ ] All circuits inside electrical boxes
- [ ] Wires fixed to the chassis and covered
- [ ] **Master switch** for emergency power cut
- [ ] **Automatic stop on remote-link loss**

---

## 🤖 Mission 2: Mechatronics

Applies to students registered in **MCT331** (any car may be used for MCT331-only students). All modes are assessed **without the dead weight**.

| Mode | Description |
|---|---|
| 1. Remote Control | Manual drive via mobile app (Bluetooth) or RC |
| 2. Obstacle Avoidance | Detect and re-route around randomly placed obstacles |
| 3. Line Following | Navigate the figure-8 using a line-follower module |
| 4. Line Following with PID | PID-based precise trajectory tracking |

**Safety:** no sharp edges, battery ventilated and exposed to air, colour-coded and neat wiring.

**Submissions (online, before final submission day):** Bill of Materials (classification, function, material), CAD working and construction drawings, PCB layouts, battery sizing, interconnection diagram, simulations (if any), control flow charts and code documentation, mechatronic block diagram and functional structure diagram, plus a **3 to 5 minute video** showing development phases, integration milestones and a demo of each module.

---

## 📦 Deliverables

### Mission 1 design report (5 marks), presented on scrutineering day

1. **Product brochure** highlighting main specs and key dimensions
2. **One A4 innovation page** (innovations must work in the prototype, or be used in design or manufacturing)
3. **Report** containing:
   - Final construction drawings (identical to the built prototype)
   - Working drawings of all parts (matching the construction drawings)
   - Final calculation sheet (electrical and mechanical), covering:
     1. Drive motor selection and analysis
     2. Powertrain design (shafts, gears, belts, …)
     3. Steering mechanism design and motor torque
     4. Brake design and motor torque
     5. Initial tension on all bolts
     6. Bearing selection
     7. Sensor and actuator selection criteria
     8. **Cost of the car**
4. **Two separate contribution sheets** (one for the report, one for the prototype), with percentages summing to 100. Identical contributions cost the report **2 marks**.

### Awards

| Award | Reward |
|---|---|
| Working prototype achieving the task | +3 bonus marks and an achievement certificate |
| Best Design Report | +5 bonus marks (max 2 to the midterm) |
| Best Manufacturing | +5 bonus marks (max 2 to the midterm) |
| Best Innovation | +5 bonus marks (max 2 to the midterm) |
| Best Marketing Brochure | +2 bonus marks (max 2 to the midterm) |
| Top 5 % teams (max 3 teams) | Possible full yearwork mark and an achievement certificate |

> The slides update the certificate value to the equivalent of **2 training weeks** (the written brief says 1).

---

## 🗂️ Repository Structure

*Suggested layout, so adapt as needed:*

```
model-race-car/
├── README.md
├── docs/
│   ├── report/                # Design report (PDF + sources)
│   ├── brochure/              # Marketing brochure
│   ├── innovation/            # A4 innovation page
│   ├── project-management/    # Gantt chart, responsibility matrix, meeting notes
│   └── contribution-sheets/   # Report + prototype contribution sheets
├── cad/
│   ├── assembly/              # Final construction drawing/assembly
│   ├── parts/                 # Individual part models
│   └── drawings/              # Working drawings (PDF/DXF)
├── calculations/
│   ├── motor_selection.xlsx   # Parametric spreadsheet (re-run if mass changes)
│   ├── braking.xlsx
│   ├── steering.xlsx
│   ├── bolts_preload.xlsx
│   └── bearings.xlsx
├── electrical/
│   ├── schematics/
│   ├── pcb/
│   └── battery_sizing/
├── firmware/
│   ├── car_controller/        # Drive, steer, brake, failsafe
│   ├── remote/                # Transmitter / app code
│   └── mission2/              # Obstacle avoidance, line following, PID
├── tests/                     # Test logs (deceleration runs, lap times, ...)
├── bom/                       # Bill of materials and cost sheet
└── media/                     # Photos, renders, demo video
```

---

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/<your-org>/model-race-car.git
cd model-race-car
```

**Firmware** *(fill in once your toolchain is chosen)*

```bash
# Example: PlatformIO
cd firmware/car_controller
pio run --target upload
```

**Pre-run safety checklist**
1. Master switch **OFF** while connecting the battery
2. Wires secured and covered; electrical boxes closed
3. Wheels off the ground for the first power-up
4. Verify **link-loss → automatic brake** by switching off the transmitter
5. Verify steering stops and free play (≤ 7°)
6. Weigh the car **without** payload and record the mass

---

## 📊 Project Management

- **Gantt chart:** `docs/project-management/gantt.*`
- **Responsibility matrix (RACI):** `docs/project-management/responsibility_matrix.*`
- **Follow-up and monitoring:** weekly meetings, with minutes and action items logged in the repo
- **Issue tracking:** use GitHub Issues and Projects, with one issue per task and milestones aligned to the semester plan and the **26 to 27 January 2027** competition

Suggested milestones: concept selection → motor and powertrain sizing → CAD freeze → manufacturing → electrical and control integration → testing and tuning → report and brochure → scrutineering.

---

## 👥 Team

| Name | Role | Responsibility | Contribution |
|---|---|---|---|
| _Member 1_ | Team lead / Inspection responsible person | | _%_ |
| _Member 2_ | Chassis and wheel assemblies | | _%_ |
| _Member 3_ | Powertrain and motor | | _%_ |
| _Member 4_ | Steering | | _%_ |
| _Member 5_ | Brakes | | _%_ |
| _Member 6_ | Electrical and control | | _%_ |

**Instructors:** Prof. Tamer Elnady (tamer.elnady@eng.asu.edu.eg), Dr. Ayman Abdelwahab (Ayman_aly@eng.asu.edu.eg)

---

## ⚖️ Competition Ethics

- The car must be **conceived, designed and maintained by the student team**. Professionals may not make design decisions or drawings.
- Outside advice is acceptable only as a **discussion of alternatives with pros and cons**.
- Students should manufacture and assemble **as much of the car as possible**.
- Follow all official instructions. Disobedience or arguing with officials leads to **disqualification**. Unsportsmanlike conduct costs **5 penalty marks**, and a second violation means disqualification.

---

## 🙏 Acknowledgements

Project specification and lecture material: Mechanical Engineering Programs, **Faculty of Engineering, Ain Shams University**.

Spec version: *Version 1, 261028* (Fall 2026).

---

<sub>This README summarises the official project brief and lecture slides. If anything here conflicts with an official announcement, **the official announcement wins** (announcements are part of the rules).</sub>
