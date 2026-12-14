# 🐋 Cetacean Zero

A compact, open-source multi-tool handheld device inspired by the Flipper Zero, built around the **STMicroelectronics NUCLEO-F411RE** development board. It packs wireless communication, GNSS, NFC, IR transceiving, and a game-controller-style input layout into a single portable PCB.

---

## Overview
<img width="774" height="732" alt="image" src="https://github.com/user-attachments/assets/a336569c-fd51-47f4-843d-178d080de288" />
<img width="1176" height="776" alt="image" src="https://github.com/user-attachments/assets/a08ea83c-30e1-4a7b-ac20-871da27b608e" />


| Capability | Hardware | Interface |
|---|---|---|
| Sub-GHz RF transmit | Si4012-C1001xT | I²C (SPI-like via SCL/SDA) |
| NFC (contactless) | PN5321A3HN | I²C/SPI |
| GNSS positioning | u-blox MAX-M10S | UART |
| IR transmit/receive | Si4012 TX + TSOP38238 RX | GPIO / Timer PWM |
| Display | 2.8″ HS280S010B TFT (240×320) | SPI |
| Storage | MicroSD card slot | SPI |
| Power | USB-C input + TP4056 LiPo charger | — |
| Input | 8-button game controller layout | GPIO |
| Audio | Passive speaker/buzzer | GPIO (driver TBD) |

## BOM
| Part | Qty | Unit price | Link / source |
| --- | --- | --- | --- |
| ST NUCLEO-F411RE (dev board) | 1 | ~$14 (€11.97) | [Farnell España](https://es.farnell.com/stmicroelectronics/nucleo-f411re/placa-desarrollo-mcu-cortex-m4/dp/2433469) (also [ST eStore](https://estore.st.com/en/nucleo-f411re-cpn.html)) |
| 2.8" TFT LCD 240×320, ILI9341 (Adafruit 1770, resistive touch + microSD socket) | 1 | ~$22 (€20.50) | [Opencircuit ES](https://opencircuit.es/producto/2.8-inch-tft-display-resistive-touchscreen) (also [Adafruit #1770](https://www.adafruit.com/product/1770), $37.25 at [Jameco](https://www.jameco.com/z/1770-Adafruit-Industries-2-8-TFT-LCD-with-Touchscreen-Breakout-Board-with-MicroSD-Socket-Ili9341_2506687.html)) |
| Si4012-C1001GT RF transmitter IC (MSOP-10) | 1 | $3.50 (Mouser €2.98) | [DigiKey](https://www.digikey.com/en/products/detail/silicon-labs/SI4012-C1001GT/2340769) (also [Mouser ES](https://www.mouser.es/ProductDetail/Silicon-Labs/SI4012-C1001GT?qs=p9T7GgSe1IFVCkrLCEhlOg%3D%3D), [Octopart ~$1.54 bulk](https://octopart.com/part/silicon-labs/SI4012-C1001GT)) |
| PN532 NFC/RFID module v3 (I²C/SPI/HSU) | 1 | ~$6 (€11.49 for a 2-pack) | [Amazon.es](https://www.amazon.es/Escritura-Compatible-Comunicaci%C3%B3n-Proyectos-Bricolaje/dp/B0FRSF45RZ) (premium option: [Adafruit #364](https://www.adafruit.com/product/364) $39.95) |
| u-blox MAX-M10S GNSS module (bare LCC, MAX-M10S-00B) | 1 | $12.72 | [Mouser](https://www.mouser.com/c/embedded-solutions/wireless-rf-modules/gnss-gps-modules/?m=u-blox&series=MAX-M10) (ready-made board with SMA: [GNSS Store](https://gnss.store/products/elt0151) €46.99) |
| Vishay TSOP38238 IR receiver | 1 | $0.67 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/TSOP38238/1681362) (drops to ~$0.49 at 100 pcs) |
| TP4056 Li-Ion charger + protection module | 1 | $1.25 | [Addicore](https://www.addicore.com/products/tp4056-tc4056a-lithium-battery-charger-and-protection-module) (or multi-packs on [Amazon.es](https://www.amazon.es/APKLVSR-TP-4056-bater%C3%ADa-Cargador-protecci%C3%B3n/dp/B0CNGWHS5N)) |
| LiPo battery 3.7 V 1000 mAh (803040, with protection, JST plug) | 1 | ~$2–4 | [AliExpress](https://es.aliexpress.com/w/wholesale-3.7v-1000mah-lipo-battery.html) (bulk: [Alibaba, $1.30–1.55, MOQ 10](https://www.alibaba.com/product-detail/Lipo-battery-3-7V-1000mAh-Lithium_1600253123733.html)) |
| Tactile push button 6×6 mm (e.g. Kinghelm KH-6X6X5H-STM, C2837531) | 5 | $0.01 | [LCSC](https://www.lcsc.com/product-detail/C2837531.html) |
| microSD/TF card slot (push-push, e.g. SOFNG TF-004) | 1 | $0.06 | [LCSC](https://www.lcsc.com/product-detail/C428454.html) (premium Molex 5045280892: [$0.26](https://www.lcsc.com/product-detail/SD-Card-Connectors_MOLEX-5045280892_C127346.html)) |
| Custom PCB, 2-layer, ≤100×100 mm | 5 | $0.40–1/board ($2–5 total) | [JLCPCB](https://jlcpcb.com/) instant quote ([price comparison](https://pcbtools.eu/pcb-price-comparison)) |
---

## Hardware Architecture

### Compute — NUCLEO64-F411RE
The STM32F411RE sits at the heart of the system. It runs at up to 100 MHz with an FPU (Cortex-M4), has 512 KB Flash and 128 KB RAM, and connects to all peripherals via its two 2×32 morpho connectors. The Nucleo's onboard ST-Link provides USB programming and UART debug out of the box.

### Power
USB-C (5 V) charges a single-cell LiPo battery via a **TP4056** linear charger IC. The CC1/CC2 pull-down resistors (5.1 kΩ each) are present for correct USB-C sink detection. Four 22 Ω series resistors cover the USB D+/D− pads for signal integrity.

> ⚠ **A 3.3 V LDO regulator and LiPo protection circuit are required** but not yet placed in the schematic. See the schematic review for details.

### Wireless
- **Sub-GHz RF (Si4012):** Transmits in the sub-GHz ISM bands. Frequency is set by an external 30 MHz crystal reference (not yet placed). Useful for replaying garage doors, remote controls, and other OOK/ASK signals.
- **NFC (PN5321A3HN):** Supports ISO 14443 / ISO 18092 for reading and emulating NFC-A/B/F cards and tags. Requires an external PCB coil antenna and matching circuit (not yet placed).
- **IR (TSOP38238 + Si4012):** 38 kHz IR receiver decodes remote control signals. IR transmission is handled via the Si4012's output stage driving an IR LED.

### GNSS
The **u-blox MAX-M10S** provides GPS/GNSS positioning. It communicates over UART to the STM32.

### Display & Storage
A 2.8″ 240×320 TFT (**HS280S010B**) connects over SPI for the main UI. A MicroSD card slot shares the SPI bus for firmware assets, signal capture logs, and config storage.

### Input
Eight tactile push buttons provide a Flipper-style navigation layout: D-pad (Up/Down/Left/Right), Back, and two shoulder buttons. A DPDT slide switch handles power on/off.

---

## Bill of Materials

See [`cetacean_zero_bom.csv`](./cetacean_zero_bom.csv) for the full component list with recommended footprints, LCSC part numbers where available, and per-component notes on outstanding issues.
