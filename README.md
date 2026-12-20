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
| ST NUCLEO-F411RE (dev board) | 1 | ~$14 (€11.97) | [Farnell España](https://es.farnell.com/stmicroelectronics/nucleo-f411re/placa-desarrollo-mcu-cortex-m4/dp/2433469) |
| 2.8" TFT LCD 240×320, ILI9341 (Adafruit 1770, resistive touch + microSD socket) | 1 | ~$22 (€20.50) | [Opencircuit ES](https://opencircuit.es/producto/2.8-inch-tft-display-resistive-touchscreen) (also [Adafruit #1770](https://www.adafruit.com/product/1770), $37.25 at [Jameco](https://www.jameco.com/z/1770-Adafruit-Industries-2-8-TFT-LCD-with-Touchscreen-Breakout-Board-with-MicroSD-Socket-Ili9341_2506687.html)) |
| Si4012-C1001GT RF transmitter IC (MSOP-10) | 1 | $3.50 (Mouser €2.98) |  [Mouser ES](https://www.mouser.es/ProductDetail/Silicon-Labs/SI4012-C1001GT?qs=p9T7GgSe1IFVCkrLCEhlOg%3D%3D),  |
| PN532 NFC/RFID module v3 (I²C/SPI/HSU) | 1 | ~$6 (€11.49 for a 2-pack) | [Amazon.es](https://www.amazon.es/Escritura-Compatible-Comunicaci%C3%B3n-Proyectos-Bricolaje/dp/B0FRSF45RZ) |
| u-blox MAX-M10S GNSS module (bare LCC, MAX-M10S-00B) | 1 | $12.72 | [Mouser](https://www.mouser.com/c/embedded-solutions/wireless-rf-modules/gnss-gps-modules/?m=u-blox&series=MAX-M10) |
| Vishay TSOP38238 IR receiver | 1 | $0.67 | [DigiKey](https://www.digikey.com/en/products/detail/vishay-semiconductor-opto-division/TSOP38238/1681362) (drops to ~$0.49 at 100 pcs) |
| TP4056 Li-Ion charger + protection module | 1 | $1.25 | [Addicore](https://www.addicore.com/products/tp4056-tc4056a-lithium-battery-charger-and-protection-module) |
| LiPo battery 3.7 V 1000 mAh (803040, with protection, JST plug) | 1 | ~$2–4 | [AliExpress](https://es.aliexpress.com/w/wholesale-3.7v-1000mah-lipo-battery.html) |
| Tactile push button 6×6 mm (e.g. Kinghelm KH-6X6X5H-STM, C2837531) | 5 | $0.01 | [LCSC](https://www.lcsc.com/product-detail/C2837531.html) |
| microSD/TF card slot (push-push, e.g. SOFNG TF-004) | 1 | $0.06 | [LCSC](https://www.lcsc.com/product-detail/C428454.html)  |
| Custom PCB, 2-layer, ≤100×100 mm | 5 | $0.40–1/board ($2–5 total) | [JLCPCB](https://jlcpcb.com/) instant quote ([price comparison](https://pcbtools.eu/pcb-price-comparison)) |
---

The firmware is from the flipperziro, I will adapt it to fit my components because they are a bit different and I want different functions but having something to first work with will be nice
