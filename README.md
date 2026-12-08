# ArenaBot 🏖️🤖

**Low-cost, open-source autonomous "Spot-Sifter" beach-cleaning robot** — designed from the ground up to be affordable, repairable, and deployable by coastal municipalities in Argentina (**Necochea, Mar del Plata, Pinamar**) and beyond.

![ArenaBot concept operating on Playa de Necochea, Argentina](docs/assets/arenabot-necochea-concept.jpg)
*Concept visualization of ArenaBot spot-sifting cigarette butts and bottle caps on Playa de Necochea while detecting a partially buried tire for human-crew alerting.*

> **Core philosophy — Triage & Act:**
> 1. **Small trash** (cigarette butts, bottle caps, wrappers, microplastics) → **Autonomously scoop & sift on the spot.**
> 2. **Large objects** (tires/wheels, bulky debris, broken chairs, large bags) → **Avoid, snap a photo + GPS pin, and alert a human operator via Telegram/WhatsApp.**
> 3. **Natural & protected items** (shells, seaweed, birds, beachgoers) → **Ignore & preserve the coastal ecosystem.**

---

## Why ArenaBot?

Commercial beach cleaners fall into two extremes:
- **Tractor-towed rakes** (e.g., Barber Surf Rake): Heavy, fossil-fueled, compact sand, damage dunes/wildlife, and miss small plastics.
- **Commercial electric rovers** (e.g., BeBot): ~\$50,000+ USD, require a dedicated human RC operator, and sift all sand indiscriminately.

**ArenaBot** targets a **\$700–\$1,200 USD DIY BOM** using off-the-shelf, locally repairable components (hoverboard BLDC hub motors, wide low-pressure balloon tires, Raspberry Pi 5 / Jetson Orin Nano, retractable vibrating spot-sifter) and **starts in simulation (\$0)** to validate feasibility before building hardware.

---

## System Architecture

```mermaid
flowchart LR
    CAM[RGB Camera] --> YOLO[Fine-Tuned YOLO11n/s<br/>3-Class Triage]
    GPS[GPS + IMU] --> NAV[Coverage Planner<br/>Boustrophedon Grid]
    ULTRA[Ultrasonic Bumpers] --> NAV

    YOLO -->|small_trash| SCOOP[Retractable Front Scoop<br/>+ Vibrating Sifter]
    YOLO -->|large_trash| ALERT[Alert Service<br/>Photo + GPS Pin]
    YOLO -->|obstacle / natural| NAV

    ALERT --> TG[Telegram / WhatsApp Bot<br/>Municipal Crew]
    NAV --> DRIVE[4WD Balloon-Tire Chassis<br/>Hoverboard Hub Motors]
```

---

## Documentation

- **[Technical Plan](docs/TECHNICAL_PLAN.md)** — Upkie-inspired modular hardware architecture, two-stage simulation plan (MuJoCo + ROS 2 Jazzy / Gazebo Harmonic / Nav2), RTX 4060 (8 GB VRAM) fine-tuning strategy, and Costa Atlántica municipal pilot roadmap.
- **[Bill of Materials (BOM)](hardware/BOM.md)** — Linked, itemized COTS + 3D-printable parts list with local Argentina sourcing notes (~\$700–\$1,200 USD).
- **[SOTA Research & Datasets](docs/SOTA_AND_DATASETS.md)** — Survey of existing robots, academic papers, open-source GitHub repos, and public beach-litter datasets (TACO, PlastOPol, BePLi v2, cigarette butts).

---

## Repository Layout

```text
arena-bot/
├── docs/
│   ├── assets/                # Concept renders & field media
│   ├── TECHNICAL_PLAN.md      # Detailed engineering, sim, vision & municipal plan
│   └── SOTA_AND_DATASETS.md   # Papers, GitHub repos, and training datasets
├── sim/                       # Phase 1A (MuJoCo) & Phase 1B (ROS 2 Jazzy + Gazebo + Nav2)
├── vision/                    # Phase 2: Dataset remapping & YOLO fine-tuning scripts
├── alerts/                    # Phase 2: Telegram/WhatsApp GPS + photo alert bot
└── hardware/                  # Phase 3: Upkie-style BOM.md, CAD (parts/) & URDF/MJCF (description/)
```

---

## Roadmap

- [ ] **Phase 1A — Fast Physics Sim (MuJoCo, \$0):** 4WD rover on sloped sand, lawnmower coverage, spot-sifting actuation, energy estimates, and mock large-object alerts.
- [ ] **Phase 1B — Hardware-Parity Autonomy (ROS 2 Jazzy + Gazebo Harmonic + Nav2, \$0):** Shared URDF/Xacro, `ros2_control`, GPS+IMU EKF (`robot_localization`), Nav2 coverage & avoidance, and `yolo_ros` + Telegram alert node.
- [ ] **Phase 2 — Vision & Alert Pipeline (\$0):** Fine-tune YOLO11s on merged open datasets (TACO + PlastOPol + cigarette butts + local beach photos) using local RTX 4060 8 GB GPU; deploy Telegram alert bot.
- [ ] **Phase 3 — Benchtop & Sand MVP:** Build 4WD hoverboard-motor chassis + balloon tires + retractable spot-sifter following [hardware/BOM.md](hardware/BOM.md); stress-test on dry/wet sand.
- [ ] **Phase 4 — Costa Atlántica Pilot:** 1-hour timed autonomous demo on a 500 m² test strip for Pinamar, Mar del Plata, or Necochea.

---

## License

MIT License — see [LICENSE](LICENSE).
