# ArenaBot — Detailed Technical Plan

**Goal:** Design, simulate, and prototype a **low-cost (< \$1,200 USD), fully autonomous beach-cleaning rover** tailored to Argentina's Costa Atlántica (**Necochea, Mar del Plata, Pinamar**).

---

## 1. Operational Concept ("Triage & Act")

Continuous mechanical sifting drains batteries rapidly and disturbs coastal ecosystems. ArenaBot uses **vision-triggered spot-sifting** combined with **human-in-the-loop escalation**:

1. **Geofenced Coverage:** Operator defines a beach polygon (e.g., 50 m × 20 m). The rover follows a boustrophedon (lawnmower) sweep pattern using GPS + IMU.
2. **Real-Time Triage (3 Classes):**
   - `small_trash` (cigarette butts, bottle caps, plastic fragments, wrappers, cans, bottles) → Slow down, align, **lower the front scoop & run the vibrating mesh sifter** for 2–4 seconds, then lift and resume.
   - `large_trash` (tires/wheels, large bags, broken chairs, bulky driftwood/nets) → Stop, capture a cropped/annotated frame + GPS coordinates, **dispatch an alert message** to municipal staff, and execute an avoidance arc.
   - `ignore_natural` (shells, seaweed, pebbles, birds, beachgoers) → Ignore or yield safely.
3. **Safety & Failsafes:** Ultrasonic/LiDAR bumper ring halts motors if a person, child, or dog enters within 1.5 m. Low-battery triggers Return-to-Home (RTH).

---

## 2. Mechanical & Electrical Architecture (Low-Cost & Repairable)

Designed around parts that are **cheap and readily available in Argentina**:

| Subsystem | Choice | Rationale |
| :--- | :--- | :--- |
| **Locomotion** | **4WD Oversized Low-Pressure Balloon Tires** + salvaged **hoverboard 6.5"–10" BLDC hub motors** | Hoverboard motors are abundant, sealed, high-torque, and inexpensive. Wide low-pressure tires (or 3D-printed TPU/PETG paddle treads) float on loose dry sand without the sand-jamming failure modes of cheap tracks. |
| **Motor Control** | Dual **VESC** or **FOC hoverboard mainboard** (flashed with open-source `hoverboard-firmware-hack-FOC`) | Supports closed-loop velocity control + regenerative braking + UART/CAN telemetry over serial. |
| **Pickup Mechanism** | **Retractable Front Spot-Sifter** (linear actuator + perforated stainless mesh scoop + 12V eccentric vibration motor) | Stays raised during transit (low drag, high battery life). Drops ~3–5 cm into dry sand only on `small_trash` detections. |
| **Compute** | **Raspberry Pi 5 (8 GB) + AI HAT (Hailo-8L)** *or* **NVIDIA Jetson Orin Nano** | Runs quantized YOLO11n/s at 20–30 FPS at <10–15 W. |
| **Sensors** | Wide-angle global-shutter/USB RGB camera (tilted ~35° downward), **u-blox M8N/F9P GPS**, BNO085 IMU, 4× waterproof **JSN-SR04T** ultrasonic sensors | Minimal sensor suite to keep cost low while maintaining safe outdoor navigation. |
| **Comms** | **4G LTE USB modem** (with local SIM) + optional **LoRa** fallback for remote stretches (e.g., southern Necochea) | Sends Telegram/WhatsApp alerts with Google Maps pin + JPEG thumbnail. |
| **Power** | **36V 15–20 Ah LiFePO4** battery + optional **50–80W solar canopy** | LiFePO4 is safer in hot sun; top solar panel doubles as thermal shade for electronics. |
| **Enclosure** | **IP65/IP66** sealed electronics box + marine-grade aluminum extrusion (2020/3030) or HDPE sheets + 316 stainless fasteners | Quartz sand is abrasive and Atlantic salt spray is highly corrosive; zero exposed gears/chains. |

### Estimated Prototype BOM (Target: \$700–\$1,200 USD)
- 4× Hoverboard BLDC hub motors + flashed FOC controllers: **\$120–\$180**
- 4× Wide beach/ATV tires + hub adapters: **\$100–\$160**
- Frame (aluminum extrusion / HDPE) + IP65 box + 316 hardware: **\$100–\$150**
- Retractable scoop + linear actuator + eccentric vibration motor + mesh bin: **\$80–\$140**
- Compute (Raspberry Pi 5 + AI HAT or Jetson Orin Nano): **\$150–\$250**
- Sensors (Camera, GPS, IMU, 4× waterproof ultrasonics) + 4G dongle: **\$90–\$150**
- 36V LiFePO4 battery + BMS + charger: **\$150–\$220**

---

## 3. Phase 1: Simulation & Feasibility Plan (\$0)

Before spending money on hardware, we validate feasibility in simulation.

### Recommended Simulator: **Python + MuJoCo** (Fastest Iteration)
*(Optional later migration to **ROS 2 Humble/Jazzy + Gazebo Harmonic** for Nav2 hardware parity.)*

**What Phase 1 Simulates:**
1. **Terrain & Sand Dynamics:** Sloped beach heightfield with tunable rolling resistance, lateral slip, and motor torque limits to approximate dry vs. wet sand.
2. **Rover & Scoop Mechanics:** 4WD differential/skid-steer chassis with an articulated front scoop joint that lowers into the surface and collects `small_trash` rigid bodies into an onboard bin.
3. **Synthetic Trash Field:** Randomly scattered `small_trash` (caps, butts, wrappers) and `large_trash` (tires, large boxes) + static obstacles.
4. **Autonomy Loop:**
   - Boustrophedon coverage planner over a 20 m × 20 m beach patch.
   - Simulated camera perception (ground-truth + realistic noise/range limits, later swapped with the real fine-tuned YOLO model).
   - State machine: `PATROL → APPROACH_SMALL → SPOT_SIFT → RESUME` and `DETECT_LARGE → LOG_ALERT → AVOID_ARC → RESUME`.
5. **Feasibility KPIs Measured in Sim:**
   - Coverage rate (m²/hour) and collection recall (% of small trash picked up).
   - Power savings of **spot-sifting** vs. **continuous sifting** (estimated Wh/m²).
   - Large-object alert precision and safe clearance distance.

---

## 4. Phase 2: Vision & Fine-Tuning Strategy (Tailored to Your GPU)

### Detected Local Hardware
- **GPU:** `NVIDIA GeForce RTX 4060 Laptop GPU` (**8 GB VRAM**)
- **System RAM:** **30 GB**

Your RTX 4060 (8 GB VRAM) is **well-suited for fast local fine-tuning** of modern edge object detectors without needing cloud GPUs.

### Model Selection & Training Budget
| Model | Params | Edge Speed (Pi 5 + Hailo / Orin Nano) | RTX 4060 8 GB Training Config | Est. Train Time (5k imgs, 80 epochs) |
| :--- | :--- | :--- | :--- | :--- |
| **YOLO11n** *(Baseline)* | 2.6M | 40–60+ FPS | `imgsz=640`, `batch=32`, FP16 AMP | ~12–18 min |
| **YOLO11s** *(Recommended)* | 9.4M | 25–40 FPS | `imgsz=640` (or `800` for butts), `batch=16`, FP16 AMP | ~25–40 min |
| **RT-DETR-L** *(Optional Benchmark)* | 32M | 10–15 FPS | `imgsz=640`, `batch=4–8`, grad accum | ~60–90 min |

### Fine-Tuning Recipe (Transfer Learning)
1. **Base Weights:** Start from COCO-pretrained `yolo11s.pt` (already understands bottles, cups, tires/wheels, people, dogs, birds).
2. **3-Class Schema Remapping:** Merge and remap public datasets (see [SOTA_AND_DATASETS.md](SOTA_AND_DATASETS.md)) into 3 operational classes:
   - `0: small_trash` — cigarette butts, bottle caps, plastic fragments, cans, bottles, wrappers, straws.
   - `1: large_trash` — tires/wheels, large trash bags, broken beach chairs, bulky debris.
   - `2: ignore_natural` — shells, seaweed, rocks/driftwood (used as hard negatives so the robot doesn't sift shells or seaweed!).
3. **Small-Object Boosters (Critical for Cigarette Butts):**
   - Train at **`imgsz=800`** (or use **SAHI** sliced inference if camera is mounted high).
   - Enable **Mosaic**, **HSV jitter** (bright beach glare vs. overcast), **random shadows**, and **scale augmentation**.
   - Keep ~15–20% **background-only sand images** (pure sand, shells, footprints, seaweed) to slash false positives.
4. **Local Domain Adaptation (Costa Atlántica):**
   - Collect **200–300 smartphone photos** on local Argentine beaches (dry sand, wet sand, bright noon sun, late-afternoon shadows) with real local litter (yerba/snack packets, bottle caps, cigarette butts, a tire).
   - Fine-tune for 20–30 extra epochs with a lower learning rate (`lr0=0.001`) and frozen backbone layers (`freeze=10`) to adapt without overfitting.
5. **Edge Export:** Export to **ONNX / TensorRT (FP16)** for Jetson or **HEF / NCNN (INT8)** for Raspberry Pi 5.

---

## 5. Phase 2B: Human-in-the-Loop Alert Pipeline

When `large_trash` is detected with confidence > 0.65 across ≥ 3 consecutive frames (temporal debouncing to prevent spam):
1. Deduplicate against previously alerted GPS coordinates within a **5-meter radius**.
2. Save annotated JPEG snapshot + timestamp + GPS `(lat, lon)` + class label.
3. Send via **Telegram Bot API** (free, zero friction for municipal crews in Argentina) or **WhatsApp Cloud API**:
   > ⚠️ **Large Debris Detected:** `tire` (conf: 0.89)
   > 📍 [Open in Google Maps](https://maps.google.com/?q=-38.583,-58.736)
   > 📸 *(Annotated photo attached)*
4. If offline (poor signal), queue locally in SQLite and sync automatically once 4G/Wi-Fi reconnects.

---

## 6. Phase 3 & 4: Hardware MVP & Costa Atlántica Municipal Strategy

### Hardware Validation Milestones
1. **Dry-Sand Traction Test:** Verify 4WD balloon-tire rover climbs a 15° loose dry-sand dune without digging in.
2. **Sifter Current Draw Test:** Measure peak amps while sifting dry vs. damp sand; tune vibration frequency and scoop depth (target: 2–4 cm).
3. **1-Hour Endurance Run:** Autonomous 20 m × 20 m beach strip test with live Telegram alerts.

### Municipal Pilot Pitch (Argentina)
- **Pinamar:** Highest municipal budget per capita and strong eco-tourism branding — ideal first paid pilot or sponsorship target.
- **Mar del Plata & Necochea:** Massive tourist volume and wide sandy beaches (Necochea's windy, wide beaches are the ultimate stress test). Great candidates for **university co-development** (**UNMDP** in Mar del Plata, **UNICEN / Quequén** in Necochea) to access workshop space, students, and environmental grants.
- **Pilot Deliverable:** A recorded 1-hour autonomous cleanup demo + one-page report showing: total items/grams collected, battery cost per hectare (near-zero), zero emissions, and live Telegram large-debris dispatch logs.
