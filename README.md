# ArenaBot 🏖️🤖

**Low-cost, open-source autonomous "Spot-Sifter" beach-cleaning robot** — designed from the ground up to be affordable, repairable, and deployable by coastal municipalities in Argentina (**Necochea, Mar del Plata, Pinamar**) and beyond.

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

- **[Technical Plan](docs/TECHNICAL_PLAN.md)** — Full hardware/software architecture, RTX 4060 (8 GB VRAM) fine-tuning strategy, simulation design, BOM, and Costa Atlántica municipal pilot roadmap.
- **[SOTA Research & Datasets](docs/SOTA_AND_DATASETS.md)** — Survey of existing robots, academic papers, open-source GitHub repos, and public beach-litter datasets (TACO, PlastOPol, BePLi v2, cigarette butts).

---

## Repository Layout

```text
arena-bot/
├── docs/
│   ├── TECHNICAL_PLAN.md      # Detailed engineering, sim, vision & municipal plan
│   └── SOTA_AND_DATASETS.md   # Papers, GitHub repos, and training datasets
├── sim/                       # Phase 1: Physics & autonomy simulation (MuJoCo / ROS 2)
├── vision/                    # Phase 2: Dataset remapping & YOLO fine-tuning scripts
├── alerts/                    # Phase 2: Telegram/WhatsApp GPS + photo alert bot
└── hardware/                  # Phase 3: CAD, wiring diagrams & BOM
```

---

## Roadmap

- [ ] **Phase 1 — Simulation (\$0):** Physics simulation of 4WD rover on sloped sand, lawnmower coverage, spot-sifting actuation, and mock large-object alerts.
- [ ] **Phase 2 — Vision & Alert Pipeline (\$0):** Fine-tune YOLO11n/s on merged open datasets (TACO + PlastOPol + cigarette butts + local beach photos) using local RTX 4060 8 GB GPU; deploy Telegram alert bot.
- [ ] **Phase 3 — Benchtop & Sand MVP:** Build 4WD hoverboard-motor chassis + balloon tires + retractable spot-sifter; stress-test on dry/wet sand.
- [ ] **Phase 4 — Costa Atlántica Pilot:** 1-hour timed autonomous demo on a 500 m² test strip for Pinamar, Mar del Plata, or Necochea.

---

## License

MIT License — see [LICENSE](LICENSE).
