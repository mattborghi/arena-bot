# SOTA Review: Beach-Cleaning Robots, Papers & Datasets

A curated survey of existing commercial/prototype beach robots, academic SOTA, open-source repositories, and public training datasets relevant to **ArenaBot**.

---

## 1. Existing Robots & Projects

| Project | Type | Locomotion | Pickup Method | Autonomy | Notes / Gaps |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[BeBot](https://www.searial-cleaners.com/en/bebot/)** (Poralu Marine / 4ocean) | Commercial | Wide rubber tracks | Full-width vibrating sand sifter (up to 10 cm deep, ≥1 cm² debris) | Remote-controlled (150–300 m range) | Electric + solar, cleans ~3,000 m²/hr, but **very expensive (\$50k+)** and requires a human operator. |
| **BeachBot / Project.BB** (TechTics) | Prototype | Compact rubber tracks | Vision-guided targeted gripper/scoop | Autonomous (AI vision) | Specifically targets **cigarette butts**; great concept for low-impact cleaning, lower bulk throughput. |
| **Barber Surf Rake** | Commercial | Tractor-towed | Heavy mechanical tine conveyor | Human-driven tractor | Industry standard, but fossil-fueled, heavy, compacts sand, and misses small plastics/butts. |

**Key Takeaway for ArenaBot:** There is a clear gap for an **affordable (< \$1,200), fully autonomous, low-impact** rover that combines **targeted spot-sifting** (for small trash) with **human-in-the-loop alerts** (for bulky debris).

---

## 2. Relevant Academic Papers (SOTA)

### Robotics & Beach Navigation
1. **Deep Reinforcement Learning for Sim-to-Real Robot Navigation with a Minimal Sensor Suite for Beach-Cleaning Applications** *(MDPI)*
   - Studies autonomous beach-cleaning navigation on loose sand with minimal sensors (wheel odometry + LiDAR/range) using Sim-to-Real RL.
2. **Theoretical and Simulated Design of an Autonomous Beach-Cleaning Robot** *(NHSJS)*
   - Analyzes mechanical rake/sand-sifting torque requirements vs. vacuum/filtration mechanisms for sandy terrain.

### Beach Litter Computer Vision (SOTA)
3. **TACO: Trash Annotations in Context for Litter Detection** *(Proença & Simões, arXiv)*
   - Foundational benchmark paper introducing hierarchical wild-litter classification (including beaches) and showing why training on real-world backgrounds is critical.
4. **Litter Detection with Deep Learning: A Comparative Study** *(PMC / Sensors, 2022)*
   - Introduces the **PlastOPol** dataset and benchmarks Faster R-CNN, Mask R-CNN, EfficientDet, RetinaNet, and **YOLO**. Confirms YOLO offers the best accuracy/speed trade-off for edge/mobile deployment.
5. **Efficient and Accurate Beach Litter Detection Method Based on QSB-YOLO** *(2026)*
   - Beach-specific YOLO improvements (QARepVGG + SimAM attention + BiFPN) focused on suppressing false positives from sand textures, shells, rocks, and driftwood.
6. **Detection of Marine Litter on Arctic Beaches Based on Aerial Photography Using the YOLOv8s CNN** *(MDPI, 2026)*
   - Evaluates YOLOv8s on coastline imagery under harsh lighting and small-object scales.
7. **Real-Time Beach Litter Detection and Counting: A Comparative Analysis of RT-DETR Model Variants** *(arXiv)*
   - Benchmarks real-time Vision Transformer detectors (RT-DETR) against YOLO for dense coastal litter.

---

## 3. Open-Source GitHub Repositories

- **[RamonDijkstra/Autonomous-Beach-Cleaning-Robot](https://github.com/RamonDijkstra/Autonomous-Beach-Cleaning-Robot)** — Combines YOLO marine-debris detection with area-coverage path planning for beach cleaning.
- **[Roxonn-FutureTech/OceanGuardian](https://github.com/Roxonn-FutureTech/OceanGuardian)** — Open platform targeting marine/beach pollution with ML waste classification and terrain-adaptive locomotion.
- **[mgonzs13/yolo_ros](https://github.com/mgonzs13/yolo_ros)** — Production-grade Ultralytics YOLO wrapper for ROS 2 (detection, tracking, segmentation on Jetson/Pi).
- **[Lapland-Robotics/AI.R-Autonomous_Robot](https://github.com/Lapland-Robotics/AI.R-Autonomous_Robot)** — Modular containerized ROS 2 + Nav2 outdoor ground rover architecture.
- **[pedropro/TACO](https://github.com/pedropro/TACO)** — Official TACO dataset repository and download/conversion scripts.
- **[EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC)** — Standard open-source FOC firmware for repurposing cheap hoverboard BLDC hub motors into high-torque robotics drives.

---

## 4. Public Datasets for Fine-Tuning

All of these can be remapped into ArenaBot's 3-class schema (`small_trash`, `large_trash`, `ignore_natural`) and fine-tuned locally on an **RTX 4060 (8 GB VRAM)**:

| Dataset | Size / Scope | Best Used For | Link / Source |
| :--- | :--- | :--- | :--- |
| **TACO** (Trash Annotations in Context) | ~1,500+ images, 60+ classes (COCO format) | Bottles, cans, caps, wrappers, cigarette butts in wild/beach scenes | [github.com/pedropro/TACO](https://github.com/pedropro/TACO) |
| **PlastOPol** | 2,400+ images, real-world outdoor litter | Edge/mobile plastic & coastal litter generalization | Referenced in *Litter Detection with Deep Learning* (2022) |
| **BePLi v2** (Beach Plastic Litter) | Specialized beach/strandline imagery | Macro/micro-plastics, Styrofoam, sand-background robustness | SEANOE (`seanoe.org`) |
| **Cigarette Butt Datasets** (TACO subset + Roboflow Universe) | 1,000–3,000+ labeled butts | Improving recall on tiny, partially buried cigarette filters | Roboflow Universe (`cigarette-butt`) |
| **COCO (Pretrained + Tire/Obstacle classes)** | Built into `yolo11s.pt` | Recognizing large hazards (`tire`, `person`, `dog`, `bird`, `chair`, `backpack`) out of the box | Ultralytics COCO pretrained weights |
| **Custom Costa Atlántica Mini-Set** *(To collect)* | 200–300 smartphone photos | Local domain adaptation (Argentine beach sand color, yerba/snack wrappers, harsh coastal glare) | Self-collected in Necochea / Mar del Plata / Pinamar |

---

## 5. Recommended Dataset Fusion Strategy for Phase 2

1. Download **TACO** + a **Cigarette Butt** YOLO dataset + **BePLi** beach samples.
2. Run a mapping script (`vision/prepare_dataset.py`, Phase 2) to collapse labels into:
   - `0: small_trash` (butts, caps, wrappers, cans, bottles, plastic fragments)
   - `1: large_trash` (tires, bulky bags, broken furniture/debris)
   - `2: ignore_natural` (shells, seaweed, rocks/wood — hard negatives)
3. Fine-tune `yolo11s.pt` at `imgsz=800` with `batch=16` and FP16 AMP on the RTX 4060 (8 GB) — fits comfortably under ~5.5 GB VRAM.
