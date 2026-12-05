# Bill of materials

Moved here from the main [README](../README.md) to keep it focused on the system and its tests.

The list below is what actually goes into the station. Small passives and the display come from an Arduino starter kit — you don't have to buy them individually if you already own a kit.

## Core boards

| Component | Qty | Role | Indicative price (PLN) |
| --- | --- | --- | --- |
| ESP32-DevKitC (ESP-WROOM-32) | 2 | Sensor node + gateway | ~50 each → ~100 |
| Arduino Uno Rev3 | 1 | Local LCD display | ~100 (original) / ~35 (compatible clone) |
| Raspberry Pi Zero 2 WH *(planned)* | 1 | Backend migration target | ~80 |

## Sensors

| Component | Qty | Measures | Indicative price (PLN) |
| --- | --- | --- | --- |
| BMP280 (I²C/SPI) | 1 | Temperature + pressure | ~10–15 |
| DHT11 | 1 | Humidity (+ rough temp) | ~8–12 |
| LM35 *(optional)* | 1 | Analog temperature (ADC exercise) | ~6–10 |
| Photoresistor (LDR) | 1 | Light intensity | ~1–2 |

## Display, interface & prototyping *(typically from a starter kit)*

| Component | Qty | Role | Indicative price (PLN) |
| --- | --- | --- | --- |
| LCD 16×2 (HD44780) | 1 | Local readout | starter-kit item |
| Push buttons | few | Switch LCD view | starter-kit item |
| Breadboard 830 pts | 1 | Prototyping | starter-kit item |
| Jumper wires (M-M / M-F / F-F) | set | Wiring | starter-kit item |
| Resistor assortment | set | Pull-ups, dividers, LEDs | starter-kit item |

## Rough total

| Build option | Estimated cost (PLN) | ≈ EUR |
| --- | --- | --- |
| Components bought individually (excl. Pi) | ~250–350 | ~€60–80 |
| Extended Arduino starter kit (~150–200) + 2× ESP32 (~100) + BMP280 (~12) | ~260–310 | ~€60–75 |

> **Pricing note.** All figures are *indicative* — based on Polish retail (Botland) around mid-2026 — and will drift over time. Prices vary a lot between original and compatible parts: an original Arduino Uno runs ~100 PLN, while a compatible clone is ~35 PLN. Treat the total as an order-of-magnitude estimate, not a quote.
