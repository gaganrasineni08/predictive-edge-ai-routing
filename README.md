# FedMesh

**Smart offline Bluetooth mesh routing powered by on-device Q-learning, gossip federated learning, and sinkhole defense.**

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](#run-locally)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#android-app)
[![BLE + Long Range](https://img.shields.io/badge/BLE-1M%20%2B%205%20Long%20Range-0082FC?logo=bluetooth&logoColor=white)](#what-it-does)
[![CI](https://img.shields.io/badge/CI-Tests%20%7C%20APK%20%7C%20Emulator-2ea44f)](#android-app)

Offline mesh messengers (like BitChat or Bridgefy) normally broadcast every message to every phone (**flooding**), which drains battery and causes packet collisions.

**FedMesh** replaces blind flooding with a lightweight AI router on each phone that learns *who to relay to* (or *when to carry the message*) without any internet, central server, or location sharing—built across a **Python Digital Twin simulator** and a **native Android BLE app**.

---

## What It Does

- **Learned Smart Routing (MARL + PRoPHET):** Each phone uses a 7-weight Q-router trained via local hop ACKs to balance link quality, battery, buffer load, and encounter history instead of flooding.
- **Gossip Federated Learning (FedAvg):** When phones meet, they average their 7 model weights (`30 s` cooldown)—speeding up cold-start learning (`0.56 → 0.72` PDR at `120 s`) with zero raw data leaving the device.
- **Sinkhole Attack Defense (CUSUM IDS):** Uses 2-hop ACKs to catch nodes that accept and silently drop packets, quarantining attackers in **`12/12` test runs** with **`0` false positives**.
- **SOS Triage & Compression:** Prioritizes emergencies with semantic token encoding (**`113 B → 30 B`** on air) and lossless codebook compression for chat (**`95 B → 56 B`**).
- **Survivor Census & Bluetooth 5 Long Range:** Tracks mesh headcount and unanswered SOS calls in a fixed **32-byte** sketch, and uses LE Coded PHY (`~2×` range) to reach **`0.99` delivery rate** across 8–32 nodes.

---

## How It Works

```mermaid
flowchart LR
    Msg["Message + On-Device SOS Triage"] --> Router["7-Weight Q-Router (Forward or CARRY)"]
    Beacons["BLE Beacons (1M + BT 5 Coded PHY)"] --> Router
    Router --> Hop["Unicast Hop over BLE"]
    Hop -->|"Hop-ACK V_y(d)"| TD["Local TD(0) Update"] --> Router
    Hop -->|"2-Hop ACK Missing"| IDS["CUSUM Quarantine"] --> Router
    Beacons -->|"On Encounter (7 floats)"| FL["Gossip FedAvg"] --> Router
```

---

## Benchmark Highlights

Measured across 6 random seeds × 300 s runs under identical mobility, packet loss, and battery models ([full tables](results/summary.md)):

| Metric | Legacy Flooding | **FedMesh (MARL + FL + IDS)** |
|---|---|---|
| **Energy / delivered msg** (16 / 32 / 48 nodes) | `1.77` / `6.54` / `13.54` | **`0.81` / `1.35` / `1.88`** (**2.2×–7.2× less**) |
| **Network collisions / msg** | `17.8` / `180` / `528` | **`0.00`** |
| **SOS delivery rate** (16 / 32 nodes) | `0.77` / `0.95` | **`0.96` / `0.96`** |
| **Delivery under sinkhole attack** | `0.77` | **`0.85`** (`0.64` without IDS) |
| **Bluetooth 5 Long Range PDR** (8–32 nodes) | `0.88–0.99` | **`0.99`** |

| Energy Savings vs. Density | Sinkhole Defense |
|---|---|
| ![Energy vs Density](results/energy_vs_density.png) | ![Sinkhole Attack PDR](results/attack_pdr.png) |

---

## Run Locally

### 1. Live Digital Twin Dashboard & Simulator

```bash
pip install -r requirements.txt

python3 digital_twin_server.py        # Open http://localhost:8080 (WebSocket on 8765)
python3 -m unittest discover tests    # Run all 73 Python unit tests
python3 benchmark.py --quick          # ~20s benchmark smoke run (full run: python3 benchmark.py)
```

### 2. Preview the 3D Mobile UI (Desktop Browser)

```bash
python3 -m http.server 8081 --directory app/src/main/assets/web
# Open http://localhost:8081
```

---

## Android App

The [`app/`](app/) module ports the exact router (`MarlRouter.kt`) onto real Android BLE advertising, GATT transfers, and Bluetooth 5 Coded PHY with a 3D Three.js WebView UI.

- **Build & virtual-phone tests** (requires Java 17, Gradle 8.9+, Android SDK 34):
  ```bash
  gradle :app:testDebugUnitTest   # Pure-Kotlin + Robolectric virtual-phone scenarios
  gradle :app:assembleDebug       # Builds debug APK
  ```
- **CI/CD:** GitHub Actions ([`.github/workflows/android.yml`](.github/workflows/android.yml)) automatically runs Python tests, virtual-phone tests, an Android 14 emulator smoke check, and publishes `MeshTestbed.apk` on pushes to `main`.
- **Multi-phone field testing:** See [`FIELD_TEST.md`](FIELD_TEST.md) and [`tools/analyze_field_logs.py`](tools/analyze_field_logs.py).

---

## Project Structure

| Path | What It Contains |
|---|---|
| [`simulation/`](simulation/) | Core mesh engine (`mesh_engine.py`), SOS triage (`triage.py`), link predictor, DTN baselines |
| [`digital_twin_server.py`](digital_twin_server.py) & [`web/`](web/) | Real-time HTTP + WebSocket simulator dashboard (`localhost:8080`) |
| [`app/`](app/) | Native Android Kotlin BLE engine (`MarlRouter.kt`, `MeshEngine.kt`, `BleTransport.kt`) + 3D UI |
| [`benchmark.py`](benchmark.py) & [`results/`](results/) | Reproducible multi-seed benchmarks, CSV logs, summary tables, and charts |
| [`tests/`](tests/) | 73 Python unit tests (routing, radio model, FedAvg, CUSUM IDS, triage, server security) |
| [`tools/`](tools/) | Field CSV log analyzer and DTN / Long Range / Link Prediction evaluation scripts |
| [`IDEA.md`](IDEA.md) & [`FIELD_TEST.md`](FIELD_TEST.md) | Design notes, honest limitations & trade-offs, and 3–5 phone test instructions |

---

## Team

Built by **Team 8** (*Introduction to Computer Networks — 23AID206*, instructed by **Dr. Sundharesan S**):  
**R Gagan Chowdary** · **C Sai Hardhik Reddy** · **Kavali Charan Saatvikh Reddy**
