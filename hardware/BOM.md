# ArenaBot — Bill of Materials (BOM)

Inspired by [Upkie's open hardware BOM](https://github.com/upkie/upkie), every component below is either **off-the-shelf (COTS)**, **salvaged/widely available in Argentina (MercadoLibre / local electronics shops)**, or **3D-printable** from `hardware/parts/`.

**Target Prototype Cost:** ~\$700–\$1,200 USD

---

## 1. Drivetrain & Locomotion

| Qty | Component | Spec / Notes | Reference / Sourcing | Est. USD |
| :-: | :--- | :--- | :--- | :---: |
| 4 | Salvaged Hoverboard BLDC Hub Motors | 6.5"–10", 36V, 250–350W each, hall sensors | Local used hoverboards (MercadoLibre AR) | \$80–\$120 |
| 2 | Hoverboard FOC Mainboards *(or Dual VESC)* | Flashed with open-source FOC UART/CAN firmware | [EFeru/hoverboard-firmware-hack-FOC](https://github.com/EFeru/hoverboard-firmware-hack-FOC) · [VESC](https://vesc-project.com/) | \$40–\$60 |
| 4 | Wide Low-Pressure Beach / ATV Tires | ~22–28 cm OD, wide footprint (~10–12 cm) for dry sand flotation | ATV/golf-cart/beach-cart wheels + 3D-printed hub adapters | \$100–\$160 |

## 2. Spot-Sifter Pickup Mechanism

| Qty | Component | Spec / Notes | Reference / Sourcing | Est. USD |
| :-: | :--- | :--- | :--- | :---: |
| 1 | 12V IP65 Linear Actuator | 100–150 mm stroke, ≥200 N force to raise/lower scoop | Standard 12V IP65 actuator | \$35–\$55 |
| 1 | 12V Eccentric Vibration Motor | Waterproof/sealed, 30–50W for sifting dry sand | Industrial mini vibrator motor | \$20–\$35 |
| 1 | Perforated 316 Stainless Steel Mesh | 5–8 mm aperture (passes sand, catches butts/caps) | Local metalworking shop (*metalúrgica*) | \$25–\$50 |

## 3. Compute, Sensors & Comms

| Qty | Component | Spec / Notes | Reference / Sourcing | Est. USD |
| :-: | :--- | :--- | :--- | :---: |
| 1 | Raspberry Pi 5 (8 GB) + AI HAT+ (Hailo-8L) *or* Jetson Orin Nano | Runs ROS 2 Jazzy + quantized YOLO11n/s @ 25–40 FPS | [Raspberry Pi AI HAT+](https://www.raspberrypi.com/products/ai-hat/) · [Jetson Orin Nano](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-orin/) | \$150–\$250 |
| 1 | Wide-Angle USB RGB Camera | 1080p, ≥100° FOV, weatherproof housing, tilted ~35° down | Arducam / ELP USB camera | \$30–\$50 |
| 1 | GPS Module (u-blox M8N or ZED-F9P) | Outdoor geofencing & large-trash Google Maps pins | [u-blox ZED-F9P](https://www.u-blox.com/en/product/zed-f9p-module) | \$20–\$45 |
| 1 | 9-DOF IMU (BNO085) | Heading & dune tilt stability | [Adafruit BNO085](https://www.adafruit.com/product/4754) | \$20–\$25 |
| 4 | Waterproof Ultrasonic Sensors (JSN-SR04T) | Bumper safety ring for people/dogs | [JSN-SR04T Datasheet](https://www.handsontec.com/dataspecs/sensor/JSN-SR04T.pdf) | \$15–\$25 |
| 1 | 4G LTE USB Modem *(+ optional LoRa SX1262)* | Telegram/WhatsApp alerts with photo + GPS | Local 4G dongle / [Meshtastic](https://meshtastic.org/) | \$25–\$45 |

## 4. Power, Frame & Weatherproofing

| Qty | Component | Spec / Notes | Reference / Sourcing | Est. USD |
| :-: | :--- | :--- | :--- | :---: |
| 1 | 36V 15–20 Ah LiFePO4 Battery + BMS | Safer under beach sun than Li-ion; swappable | Local e-bike battery pack | \$150–\$220 |
| 1 | 50–80W Monocrystalline Solar Panel *(Optional)* | Mounted on top standoffs; extends runtime + shades electronics | Standard 12V/36V MPPT solar kit | \$40–\$70 |
| 1 | Frame & Enclosure | 2020/3030 aluminum extrusion, HDPE panels, IP65 box, 316 stainless bolts, PETG/ASA 3D-printed brackets | Local hardware store + `hardware/parts/` | \$100–\$150 |
