# 🌦 IoT Weather Station — Testing a System Before It Exists

<p align="center">
  <a href="#">
    <img src="https://img.shields.io/badge/status-early--stage%20(WIP)-orange">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/focus-test%20automation%20%7C%20IoT-blue">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/hardware-ESP32%20%7C%20Arduino-green">
  </a>
  <a href="#">
    <img src="https://img.shields.io/badge/license-MIT-lightgrey">
  </a>
</p>

A hands-on weather station built to learn how to test a whole IoT system, from the device to the cloud. The point isn't the weather — it's building a small but *realistic* IoT system (**sensor node → gateway → cloud**) together with its tests, and showing how to test parts that don't physically exist yet. Security testing comes later, on top of a system that is already built and tested.

This repository is part of a *learn-in-public* journey documented on [**Testspective**](https://testspective.com/) — notes and experiments from a QA engineer who is expanding his experience towards IoT. It is a **learning project**, not a production system or a reference design. Expect rough edges, questions left open, and decisions revisited as I learn more.


## The idea

I'm building a weather station, but the weather data is just the excuse. What I actually want is a complete system I fully own and understand — hardware, backend and tests — so I can:

1. **Build it** — a full ecosystem: sensor node, gateway, broker, ingest service and database.
2. **Test it** — automate tests from the start, including parts that don't exist yet, using a contract (JSON Schema) and a simulator in place of the missing hardware.
3. **Attack it (later)** — map and probe its attack surface *on my own hardware*, without touching anyone else's systems. Not the current priority, but deliberately kept in the plan.

The guiding principle is **contract first, hardware later**: agree on what a message looks like, test everything against a simulated device, and then let the real hardware prove it passes the same tests. Security analysis is added as a later layer — as tests, too. Security observations are collected along the way (see [Security](#security-planned)), but they don't drive the order of work.

### Why a weather station?

Because its natural shape mirrors how a huge class of real IoT products is built:

- a **sensor node** out in the field, cheap and battery-minded,
- talking to a **gateway** that concentrates data and bridges it to IP,
- which forwards everything to a **backend / "cloud."**

That's the same node → gateway → cloud pattern you find in smart-home hubs (e.g. a Zigbee bulb → bridge → cloud) and in fleet-telematics gateways. The gateway is the point where a non-IP radio meets the network, so it is where a simulator and the real hardware have to behave identically — and, later, the most interesting thing to attack.


## Architecture

```mermaid
flowchart LR
    node["<b>Sensor Node</b><br/>ESP32 #1<br/>BMP280, DHT11, LM35, photoresistor"]
    gw["<b>Gateway</b><br/>ESP32 #2"]
    lcd["<b>LCD Display</b><br/>Arduino Uno, LCD"]
    sim["<b>Device Simulator</b><br/>Python"]
    tests["<b>Tests</b><br/>pytest"]

    subgraph server["<b>Ubuntu (later Raspberry Pi)</b>"]
        broker["<b>Mosquitto</b><br/>MQTT broker"]
        ingest["<b>Ingest</b><br/>Python, validate + store"]
        db[("<b>Database</b><br/>SQLite")]
        broker --> ingest --> db
    end

    node -->|ESP-NOW| gw
    gw -->|UART| lcd
    gw -->|"Wi-Fi, MQTT"| broker
    sim -.->|MQTT| broker
    tests -.-> sim
    tests -.-> ingest

    classDef real fill:#1d4ed8,stroke:#1e3a8a,color:#ffffff,stroke-width:2px
    classDef test fill:#fbbf24,stroke:#b45309,color:#1c1917,stroke-width:3px,stroke-dasharray:6 4
    class node,gw,lcd,broker,ingest,db real
    class sim,tests test
    style server fill:#f1f5f9,stroke:#475569,color:#0f172a,stroke-width:2px
```

Blue is the system itself, orange (dashed) is test tooling. The simulator stands in for the node and the gateway together: from the broker's point of view, only the message on the MQTT topic matters. *Ingest* is the service that takes data in: it subscribes to the broker, validates every message against the contract and stores the valid readings.

**Roles**

| Component | Role | Notes |
| --- | --- | --- |
| **ESP32 #1** | Sensor node | Reads sensors, sends readings via ESP-NOW. USB-powered for now; batteries later. |
| **ESP32 #2** | Gateway | Receives from the node, publishes to MQTT over Wi-Fi, and pushes to the Uno over UART. Where the non-IP radio meets the network. |
| **Arduino Uno** | Local display | Shows readings on the LCD. Physical buttons change the *view*, not what the server receives. |
| **Ubuntu PC** | Backend / "cloud" | Runs the Mosquitto MQTT broker, the ingest service and the database. Interim stand-in for the Raspberry Pi. |
| **Raspberry Pi Zero 2 WH** | Backend (planned) | Ordered but delayed; migrating the backend onto it is planned as a future write-up. |
| **Device simulator** (Python) | Test double | Stands in for the node and the gateway: publishes valid and deliberately broken messages to the broker. |
| **Ingest** (Python) | Backend service | Subscribes to MQTT, validates messages against the contract, stores valid readings. |


## How the system is tested

The system is built around one contract: the JSON message that ends up on the MQTT topic. Everything else can be swapped as long as the message matches it.

1. **Contract** — a JSON Schema describing a valid reading (fields, types, ranges taken from the sensors' datasheets), shared by the firmware, the simulator and the ingest service.
2. **Simulator** — generates valid readings and deliberately broken ones (malformed JSON, missing fields, wrong types, out-of-range values, duplicates, late messages).
3. **Validator** — the part of ingest that decides whether a message may be stored.
4. **pytest** — runs the simulator and checks that valid data passes and invalid data is rejected.
5. **CI** — the same tests run on every push, with no hardware attached.

When the real node and gateway come online, they have to pass the same tests without changing them.

| Component | Real | Simulated by | Status |
| --- | --- | --- | --- |
| Sensor node | ESP32 #1 | device simulator | sensors read, simulator planned |
| Gateway | ESP32 #2 | device simulator | planned |
| MQTT broker | Mosquitto | — | planned |
| Ingest | Python service | — (system under test) | planned |
| Database | SQLite | — | planned |
| LCD display | Arduino Uno | — | planned |


## Roadmap

Stage status only; the detailed plan lives outside this repository.

- [x] Sensor node reads BMP280, DHT11, photoresistor and LM35 ([`firmware/sensor-node`](firmware/sensor-node))
- [ ] **E1** — contract (JSON Schema), device simulator, validator and the first pytest tests
- [ ] **E2** — Mosquitto, ingest service and SQLite in Docker Compose, with integration tests
- [ ] **E3** — GitHub Actions: tests run on every push
- [ ] **E4** — real firmware: node (ESP-NOW sender) and gateway (ESP-NOW → MQTT, UART to the display); the hardware passes the same tests, PlatformIO build runs in CI
- [ ] **E5** — security as tests: first a test that detects the problem, then the fix
- [ ] **E6** — REST API for the stored readings

Power management (LiPo, solar, charging, deep sleep) is intentionally deferred until the full data pipeline is stable.


## Software & stack

- **Firmware:** Arduino framework / ESP-IDF on the ESP32s, built with PlatformIO; standard Arduino on the Uno.
- **Backend and tests:** Python (the main language of the project), pytest, jsonschema, uv.
- **Node ↔ gateway link:** ESP-NOW (lightweight, connectionless, no IP layer).
- **Gateway ↔ backend:** Wi-Fi + MQTT.
- **Broker / backend:** Mosquitto on Ubuntu (interim), moving to Raspberry Pi; SQLite for storage.
- **Gateway ↔ display:** UART.
- **Infrastructure (planned):** Docker Compose, GitHub Actions.


## Hardware

Two ESP32-DevKitC boards (node and gateway), an Arduino Uno with a 16×2 LCD, and four sensors: BMP280, DHT11, photoresistor and an optional LM35. Small passives and the display come from an Arduino starter kit. The whole build is roughly 250–350 PLN; the full list with indicative prices is in [`hardware/bom.md`](hardware/bom.md).


## Repository structure

Proposed layout — evolving as the project grows. Items marked *(planned)* don't exist yet.

```
.
├── contract/               # (planned) JSON Schema + example messages shared by firmware, simulator and ingest
├── experiments/            # small, self-contained learning experiments
│   ├── exp-1.0-chip-id/    #   each is a standalone PlatformIO project
│   ├── exp-1.1-barometer/
│   ├── exp-1.2-dht11/
│   ├── exp-1.3-photoresistor/
│   └── exp-1.4-lm35/
├── firmware/
│   ├── sensor-node/        # ESP32 #1 — sensors (ESP-NOW sender planned)
│   ├── gateway/            # (planned) ESP32 #2 — ESP-NOW receiver + MQTT + UART
│   └── display-uno/        # (planned) Arduino Uno — LCD + buttons
├── server/                 # (planned)
│   ├── ingest/             #   validator, MQTT subscriber, storage
│   ├── simulator/          #   device simulator
│   ├── tests/              #   pytest
│   └── mosquitto/          #   broker config
├── hardware/
│   ├── wiring/             # KiCad schematic of the sensor node + pinouts
│   └── bom.md              # bill of materials
├── docs/
│   ├── conventional_commits.md  # commit message convention
│   └── platformio.md       # pio CLI setup & daily commands (build/upload/monitor)
├── LICENSE
└── README.md
```


## Security (planned)

Security is not the current priority, but it stays part of the plan: the system is built so that it can be attacked and hardened later, on my own hardware. A few early observations (to be explored properly in later phases):

- **The gateway is the crown jewel.** It's where data concentrates and where the jump from a non-IP radio (ESP-NOW) to IP (Wi-Fi/MQTT) happens — the natural primary target, isomorphic to real hub-and-cloud IoT systems.
- **Attack surface to probe later:** the ESP-NOW link (pairing, encryption defaults), MQTT (authentication, topic access control, TLS or lack of it), the UART channel, and OTA/provisioning as update-path vectors.
- **Security as tests (E5):** every finding starts as a test that detects the problem; only then comes the fix.

> Scope: this is defensive, educational work on my own hardware. Nothing here is meant to target systems I don't own.


## A note on the "learn in public" framing

I'm not writing this as an expert handing down answers — I'm documenting what I'm figuring out as I go. Some choices here are provisional and some questions are deliberately left open. If you spot something wrong or naive, that's kind of the point: corrections are welcome.


## License

MIT — see [LICENSE](LICENSE).

## Author

Tomasz Sas

QA Engineer • Creator of Testspective

https://testspective.com
