# FedMesh

**Infrastructure-Free BLE Mesh Routing via Decentralized Q-Learning, Gossip Federated Averaging, and Sinkhole Defense**

[![Python 3.12+](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)](#quick-start-local)
[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B%20(API%2026%2B)-3DDC84?logo=android&logoColor=white)](#android-ble-testbed-app)
[![Bluetooth LE + Coded PHY](https://img.shields.io/badge/BLE-1M%20%2B%205%20Long%20Range-0082FC?logo=bluetooth&logoColor=white)](#6-bluetooth-5-long-range-le-coded-phy--link-survival-prediction)
[![CI](https://img.shields.io/badge/CI-Python%20Tests%20%7C%20Virtual%20Phones%20%7C%20Emulator-2ea44f)](#ci--verification)

> **When the cellular towers go dark, the phones carry the message.**

Offline Bluetooth Low Energy (BLE) messengers such as BitChat, Bridgefy, and Briar typically rely on **blind flooding**: every device that hears a frame rebroadcasts it. Flooding works in small rooms, but collapses under density—neighbors burn battery receiving duplicate copies and same-slot rebroadcasts collide.

**FedMesh** replaces flooding with an on-device **store-carry-forward Multi-Agent Reinforcement Learning (MARL) router** trained via **TD(0)** and **PRoPHET encounter predictability**, synchronized peer-to-peer through **decentralized gossip Federated Averaging (FedAvg)**—with **zero central servers** and **zero shared location or contact logs**. It pairs learned routing with a **label-free CUSUM sinkhole defense**, **semantic SOS triage compression**, a **32-byte linear-counting survivor census**, **self-calibrating delivery forecasting**, and **Bluetooth 5 Long Range (LE Coded PHY)** support across both a **real-time Digital Twin simulator** and a **native Android BLE testbed**.

---

## Key Highlights

- **2.2×–7.2× Lower Energy & Zero Broadcast Collisions:** Cuts battery energy per delivered message from `1.77 → 0.81` (16 nodes), `6.54 → 1.35` (32 nodes), and `13.54 → 1.88` (48 nodes) compared to BitChat-style TTL=7 flooding, reducing collisions from `18–528` per message to **`0.00`**.
- **Privacy-Preserving Gossip Federated Learning:** Devices exchange only a **7-float** weight vector (`w`) and sample count (`n_samples`) on encounter (`30 s` cooldown), accelerating cold-start 120 s packet delivery ratio (PDR) from **`0.56` → `0.72`**.
- **Label-Free Sinkhole Defense:** Two-hop ACKs (`2ACK`) combined with an ego-graph-normalized **CUSUM change detector** quarantine blackhole/sinkhole attackers in **`12/12` runs** (`43.84 ± 11.28 s`, **`0` false positives** across 30 runs), cutting swallowed packets from `75.58` to `17.42`.
- **Semantic SOS Triage & Compression:** Classifies emergency texts on device, compresses SOS packets from **`113 B → 29.53 B`** (~30 B on air including 24-byte header) and routine messages from `95.27 B → 56.23 B` (lossless codebook), achieving **`0.92–0.96` SOS PDR**.
- **Infrastructure-Free Survivor Census & Delivery Forecast:** Estimates total mesh headcount (`±6%` up to 100 phones) and unanswered SOS calls using **256-bit (32-byte)** linear-counting sketches merged by bitwise `OR`, alongside self-calibrating `DIRECT` / `ROUTED` / `CARRY` delivery forecasts.
- **Bluetooth 5 Long Range (LE Coded PHY) Synergy:** Extending physical range with Coded PHY (`S=8`, `+12 dB`) raises MARL delivery to **`0.99`** at 8, 16, and 32 nodes while halving hop counts—whereas flooding with Long Range degrades at 32 nodes (`0.96 → 0.88`) due to broadcast collisions.
- **Real Hardware + Interactive Digital Twin:** Pure-Kotlin routing engine ([`MarlRouter.kt`](app/src/main/kotlin/com/bitchat/android/marl/MarlRouter.kt)) running over real Android BLE advertising/GATT ([`BleTransport.kt`](app/src/main/kotlin/com/bitchat/android/mesh/BleTransport.kt)) with a 3D Three.js mobile UI, mirrored in a live WebSocket + HTML5 Canvas Digital Twin ([`digital_twin_server.py`](digital_twin_server.py)).

---

## System Architecture

```mermaid
flowchart TB
    subgraph Device["Per-Device Edge Stack (Python Node / Android Kotlin Engine)"]
        direction TB
        Radio["BLE Transport (1M PHY + BT 5 Coded PHY S=8)"]
        Enc["Encounter Exchange (HELLO: PRoPHET P + 7-float Model)"]
        LinkPred["Online Link-Survival Predictor (Logistic SGD on RSSI Slope)"]
        Triage["On-Device Triage (SOS Classifier + Semantic/Zlib Codec)"]
        Router["7-Feature Linear Q-Router (Forward vs. CARRY)"]
        TD["TD(0) Update via Piggybacked Hop-ACK V_y(d)"]
        FL["Gossip FedAvg (Sample-Weighted Merge, 30s Cooldown)"]
        IDS["Trust IDS (2-Hop ACK + Ego-Graph CUSUM Quarantine)"]
        Census["32B Linear-Counting Census & Outage Delivery Forecast"]

        Radio --> Enc
        Radio --> LinkPred
        Triage --> Router
        Enc --> Router
        IDS --> Router
        Router --> Radio
        Radio --> TD --> Router
        Enc --> FL --> Router
        Radio --> IDS
        Enc --> Census
    end

    subgraph Twin["Digital Twin & Verification"]
        Sim["Python Mesh Engine (simulation/mesh_engine.py)"]
        WS["WebSocket + HTTP Server (localhost:8080 / 8765)"]
        Bench["Multi-Seed Ablation & DTN Benchmarks (benchmark.py)"]
        Tests["68 Python Tests + Robolectric Virtual-Phone Suite"]
        Sim --> WS
        Sim --> Bench
        Sim --> Tests
    end

    Device <-->|"Algorithmic Parity (MarlRouter.kt ↔ mesh_engine.py)"| Twin
```

---

## How Each Layer Works

Every metric in FedMesh is computed dynamically—nothing is hard-coded.

### 1. Expected-Transmission-Aware MARL Routing (`Q-Routing + CARRY`)
Each node maintains a 7-weight linear Q-function $Q_x(d, a) = w_x \cdot \phi(x, a, d)$ over local actions $a \in \{\text{forward to neighbor } y,\ \text{CARRY}\}$:

- **Local Feature Vector (`N_FEAT = 7`):** `[bias, P(dest), link_q, neighbor_battery, neighbor_buffer, is_dest, is_carry]`
  Derived purely from neighbor beacons, RSSI, and local device state—no node ever sees global topology.
- **Link-Aware Action Scoring:** Forwarding accounts for frame loss probability $\ell = \text{link\_q}(x, y)$:
  $$\text{Score}(x \to y) = \ell \cdot Q_x(d, y) + (1 - \ell) \cdot \text{PENALTY\_LINK}$$
  If no neighbor beats holding the message, the node selects **`CARRY`** (store-carry-forward) until mobility brings a better relay into range.
- **Online TD(0) Learning:** On each hop $x \to y$, receiver $y$ piggybacks $V_y(d) = \max_a Q_y(d, a)$ on the link-layer `HopAck`. Sender $x$ runs a clipped TD(0) update ($\alpha = 0.02, \gamma = 0.9, \epsilon = 0.05$).

### 2. PRoPHET Mobility Predictability
On every encounter ($>5\text{ s}$ gap), nodes update direct delivery predictability ($P_{\text{init}} = 0.75$), propagate transitive predictability from the peer's top-8 advertised vector ($P_{\beta} = 0.25$), and exponentially age stale entries ($0.985^t$).

### 3. Decentralized Gossip Federated Learning (`FedAvg`)
When two non-quarantined nodes meet outside a `30 s` cooldown window, they perform sample-weighted Federated Averaging over their 7-float Q-weights:
$$w_{\text{merged}} = \frac{(n_a + 1)\,w_a + (n_b + 1)\,w_b}{(n_a + 1) + (n_b + 1)}, \qquad n_{\text{samples}} \leftarrow \left\lfloor \frac{(n_a + 1) + (n_b + 1)}{2} \right\rfloor$$
Only 7 floats + sample count cross the air—raw messages, locations, and contact histories never leave the phone.

### 4. Two-Hop ACK & Ego-Graph CUSUM Sinkhole Defense
Sinkhole attackers advertise $P = 1.0$ and fake ACK values $V = 9.9$ to attract and silently drop packets.
- **2-Hop Confirmation (`2ACK`):** After forwarding $x \to y$, $x$ watches for a `FwdAck` confirming $y$ actually relayed to a next hop $z$ within `20 s`.
- **Ego-Graph CUSUM:** Each node compares a peer's observed forwarding outcomes against the local 1-hop neighborhood forwarding rate $p_0$ via a one-sided log-likelihood CUSUM detector and quarantines the peer once `CUSUM ≥ 12` (simulator) / `6` (Android testbed).

### 5. On-Device Semantic Triage & Compression
[`simulation/triage.py`](simulation/triage.py) / [`Triage.kt`](app/src/main/kotlin/com/bitchat/android/mesh/Triage.kt) scores incoming messages with a weighted hazard lexicon (`ROUTINE`, `URGENT`, `EMERGENCY_SOS`):
- **SOS Messages:** Lossy semantic encoding (intent code + up to 4 hazard tokens + people count) shrinks average payloads from **`113 B → 29.53 B`** on air (24-byte header included). Dispatched with priority, **2 copies**, and **0 exploration**.
- **Routine Chat:** Lossless `zlib` compression with a shared preset mesh codebook reduces average size from **`95.27 B → 56.23 B`**.

### 6. Bluetooth 5 Long Range (`LE Coded PHY`) & Link-Survival Prediction
- **Dual-PHY Routing:** Devices advertise on both 1M PHY and Bluetooth 5 Coded PHY (`S=8`, `+12 dB` sensitivity, `~2×` range at `125 kbit/s`, modeled at `8×` energy and `2×` hop duration). The Q-router naturally weighs fast short hops against slower long-range links.
- **Online Link-Survival Prediction:** [`simulation/link_predictor.py`](simulation/link_predictor.py) / [`LinkPredictor.kt`](app/src/main/kotlin/com/bitchat/android/mesh/LinkPredictor.kt) trains per-node prequential (test-then-train) logistic regression on `[1, RSSI, 5s RSSI slope, link age]` to predict whether a link stays alive for the next `3 s`.

### 7. Survivor Census & Delivery Forecast
- **Survivor Census ([`Census.kt`](app/src/main/kotlin/com/bitchat/android/mesh/Census.kt)):** Three 256-bit (32-byte) linear-counting sketches per 10-minute window track active devices, SOS calls raised, and SOS calls answered. Sketches merge via bitwise `OR` so repeated contacts never double-count and payload size stays fixed at 32 bytes regardless of mesh size.
- **Delivery Forecast ([`Forecast.kt`](app/src/main/kotlin/com/bitchat/android/mesh/Forecast.kt)):** Predicts round-trip confirmation time and success probability before sending (`DIRECT`, multi-hop `ROUTED`, or `CARRY` using learned per-peer outage intervals $P(\text{path within } H) = 1 - e^{-H / \bar{\tau}}$) and self-calibrates on every `DeliveryAck`.

---

## Measured Benchmark Results

All results below are measured across **6 random seeds × 300 s** simulated runs under identical mobility traces, packet-loss curves, slotted collisions, and per-byte TX/RX energy accounting (`results/summary.md`, `results/dtn_baselines.md`, `results/long_range.md`).

### Scaling vs. Flooding (`16 / 32 / 48` Nodes)

| Nodes | Protocol | PDR | Latency (s) | Tx / Delivered | Energy / Delivered | Collisions / Msg | SOS PDR |
|---:|---|---:|---:|---:|---:|---:|---:|
| **16** | Flooding (BitChat TTL=7) | `0.78 ± 0.09` | `0.89 ± 0.06` | `15.05 ± 0.76` | `1.77 ± 0.13` | `17.80 ± 5.12` | `0.77 ± 0.10` |
| **16** | **MARL (Full)** | **`0.89 ± 0.05`** | `7.29 ± 2.62` | `17.95 ± 2.71` | **`0.81 ± 0.06`** | **`0.00 ± 0.00`** | **`0.96 ± 0.05`** |
| **32** | Flooding (BitChat TTL=7) | **`0.96 ± 0.01`** | `0.92 ± 0.05` | `30.86 ± 0.21` | `6.54 ± 0.18` | `180 ± 17` | `0.95 ± 0.05` |
| **32** | **MARL (Full)** | `0.92 ± 0.02` | `4.65 ± 0.37` | **`24.79 ± 1.53`** | **`1.35 ± 0.06`** | **`0.00 ± 0.00`** | **`0.96 ± 0.04`** |
| **48** | Flooding (BitChat TTL=7) | **`0.99 ± 0.01`** | `0.89 ± 0.04` | `47.03 ± 0.18` | `13.54 ± 0.64` | `528 ± 39` | **`0.99 ± 0.01`** |
| **48** | **MARL (Full)** | `0.90 ± 0.01` | `3.93 ± 0.15` | **`31.76 ± 0.95`** | **`1.88 ± 0.07`** | **`0.00 ± 0.00`** | `0.92 ± 0.04` |

| Energy vs. Density | Delivery Ratio vs. Density |
|---|---|
| ![Energy vs Density](results/energy_vs_density.png) | ![PDR vs Density](results/pdr_vs_density.png) |

### Cold-Start Federated Learning Convergence (`32` Nodes from Zero Weights)

When nodes initialize with zero knowledge (`w = [0, ..., 0]`), gossip FedAvg significantly accelerates early learning (`results/summary.md`):

| Variant | 60s | 120s | 180s | 300s | 420s | 540s | 600s |
|---|---:|---:|---:|---:|---:|---:|---:|
| Cold start, no learning | `0.18` | `0.21` | `0.21` | `0.26` | `0.24` | `0.22` | `0.25` |
| Cold start + TD learning | `0.32` | `0.56` | `0.68` | `0.67` | `0.78` | `0.83` | `0.76` |
| **Cold start + TD + Gossip FL** | **`0.35`** | **`0.72`** | **`0.72`** | **`0.77`** | **`0.86`** | **`0.86`** | **`0.80`** |

### Sinkhole Attack Resilience (`16` Nodes, Most Central Node Compromised at `t = 30 s`)

| Variant | PDR After Attack | Packets Swallowed | Detection Time (s) | False Positives |
|---|---:|---:|---:|---:|
| Flooding (BitChat TTL=7) | `0.77 ± 0.08` | `0.00 ± 0.00` | – | `0` |
| MARL (No IDS) | `0.64 ± 0.08` | `75.58 ± 15.97` | – | `0` |
| **MARL (Full + CUSUM IDS)** | **`0.85 ± 0.04`** | **`17.42 ± 2.61`** | **`43.84 ± 11.28` (12/12 detected)** | **`0`** |

| Cold-Start Learning Curve | Sinkhole Attack Resilience |
|---|---|
| ![Cold-Start Learning](results/coldstart_learning.png) | ![Sinkhole Attack PDR](results/attack_pdr.png) |

### Bluetooth 5 Long Range & DTN Baselines

- **Bluetooth 5 Long Range (`results/long_range.md`):** With MARL, Coded PHY boosts delivery to **`0.99`** across 8, 16, and 32 nodes (`2.36–2.66 s` latency, `0.00` collisions). With Flooding at 32 nodes, Long Range increases energy to `26.78` and *drops* PDR from `0.96 → 0.88` due to collisions (`244.86` collisions/msg).
- **Standard DTN Baselines (`results/dtn_baselines.md`):** On the same simulator, `MARL (full)` beats `Direct delivery` (`0.62–0.65` PDR) and uses less energy at 32/48 nodes than `Epidemic` (`1.96 / 2.94`) and `PRoPHET GRTR` (`2.10 / 3.12`), while multi-copy `Spray-and-Wait (L=8)` achieves higher delivery (`0.93–0.95` PDR) and lower energy (`0.50–0.51`)—documented transparently in [`IDEA.md`](IDEA.md).

![Long Range Comparison](results/long_range.png)

---

## Interactive Digital Twin & Android BLE Testbed

### Live Digital Twin (`digital_twin_server.py` + `web/index.html`)
- Hosts an HTML5 Canvas mesh visualizer on **`http://localhost:8080`** and streams 30-FPS simulation snapshots over **`ws://localhost:8765`**.
- Supports **MARL**, **Legacy Flooding**, and **Side-by-Side Comparison** modes, interactive node inspection (Q-values, predictabilities, update counts), live Event Logcat, and 4 built-in scenarios (including live sinkhole injection & CUSUM quarantine).
- Control WebSocket enforces **same-origin validation** by default (`localhost` / `127.0.0.1`), with `--host 0.0.0.0` opt-in for LAN viewing.

### Android BLE Testbed (`app/`)
- **Real BLE Stack:** [`BleTransport.kt`](app/src/main/kotlin/com/bitchat/android/mesh/BleTransport.kt) runs BLE advertising (legacy + BT 5 Coded PHY extended adverts), scanning, and GATT inbox/write queues, orchestrated by [`MeshEngine.kt`](app/src/main/kotlin/com/bitchat/android/mesh/MeshEngine.kt).
- **Interactive 3D UI:** [`app/src/main/assets/web/`](app/src/main/assets/web/index.html) renders a 3D Three.js spatial mesh inside an Android `WebView` across 6 chapters (**Mesh**, **Send**, **Route**, **Defend**, **Lab**, and **Guide**), and also runs standalone in any desktop browser via an embedded demo engine.
- **BitChat Integration Point:** Drop `MarlRouter.decide()` into BitChat's `BluetoothMeshService` relay hook in place of unconditional rebroadcasting.

---

## Quick Start (Local)

### 1. Python Simulator, Tests & Live Dashboard

```bash
# Install dependencies (websockets>=12, matplotlib>=3.7)
pip install -r requirements.txt

# Run all 68 Python unit tests
python3 -m unittest discover tests

# Launch the live Digital Twin dashboard -> open http://localhost:8080
python3 digital_twin_server.py
# (Add --host 0.0.0.0 to view from another device on your LAN)

# Run headless benchmarks -> writes CSV, tables, and charts to results/
python3 benchmark.py --quick        # ~20s smoke run
python3 benchmark.py                # full 6-seed run (~3 min)
python3 benchmark.py --workers 2    # limit CPU cores on a laptop
```

### 2. Specialized Benchmarks & Field-Log Analysis

```bash
python3 tools/dtn_baselines_benchmark.py    # Compare MARL vs Epidemic / Spray-and-Wait / PRoPHET
python3 tools/long_range_benchmark.py       # Normal BLE vs Bluetooth 5 Coded PHY
python3 tools/link_prediction_benchmark.py  # Prequential AUC/Brier evaluation
python3 tools/analyze_field_logs.py field_logs/  # Aggregate Android testbed CSV logs
```

### 3. Android App & Standalone 3D UI

- **Desktop preview of the mobile 3D UI** (requires a local HTTP server for ES modules):
  ```bash
  python3 -m http.server 8081 --directory app/src/main/assets/web
  # Open http://localhost:8081
  ```
- **Android Build & Virtual-Phone Tests** (requires Java 17, Gradle 8.9+, and Android SDK 34):
  ```bash
  gradle :app:testDebugUnitTest   # Pure-Kotlin MarlRouter + Robolectric virtual-phone scenarios
  gradle :app:assembleDebug       # Builds app/build/outputs/apk/debug/app-debug.apk
  ```
  Pre-built APKs are published automatically on push to `main` via GitHub Actions under **Releases → latest** (`MeshTestbed.apk`). Follow [`FIELD_TEST.md`](FIELD_TEST.md) for 3–5 phone real-world experiments.

---

## Repository Structure

| Path | Description |
|---|---|
| [`simulation/mesh_engine.py`](simulation/mesh_engine.py) | Core simulator: Gauss-Markov mobility, BLE path loss & packet loss, Q-routing (`CARRY`), PRoPHET, gossip FedAvg, 2ACK + CUSUM IDS, Coded PHY, TTL flooding |
| [`simulation/triage.py`](simulation/triage.py) | On-device hazard classifier, semantic SOS encoder/decoder, and shared-codebook `zlib` compression |
| [`simulation/link_predictor.py`](simulation/link_predictor.py) | Online prequential logistic regression for 3-second link-survival prediction |
| [`simulation/dtn_baselines.py`](simulation/dtn_baselines.py) | Standard DTN baselines: Epidemic, binary Spray-and-Wait (`L=8`), PRoPHET (GRTR), Direct delivery |
| [`digital_twin_server.py`](digital_twin_server.py) | Live HTTP (`8080`) + WebSocket (`8765`) Digital Twin server |
| [`web/index.html`](web/index.html) | Real-time HTML5 Canvas Digital Twin UI, node inspector, and event logcat |
| [`benchmark.py`](benchmark.py) | Multi-seed ablation & benchmark runner outputting `results/` |
| [`results/`](results/summary.md) | Reproducible CSV traces, summary Markdown reports, and matplotlib plots |
| [`app/`](app/src/main/kotlin/com/bitchat/android/) | Native Android testbed: `MarlRouter.kt`, `MeshEngine.kt`, `BleTransport.kt`, `Census.kt`, `Forecast.kt`, `LinkPredictor.kt`, `Triage.kt`, Three.js WebView UI, and Robolectric virtual-phone tests |
| [`tools/`](tools/analyze_field_logs.py) | Field CSV log analyzer and standalone DTN / Long Range / Link Prediction / Census accuracy benchmarks |
| [`tests/`](tests/) | 68 Python unit tests covering routing, radio physics, FedAvg, CUSUM IDS, triage edge cases, and server security |
| [`.github/workflows/android.yml`](.github/workflows/android.yml) | CI pipeline: `ruff` + Python unit tests, Gradle APK build + GitHub Release, Robolectric virtual-phone scenarios, and Android 14 emulator smoke test |
| [`IDEA.md`](IDEA.md) & [`FIELD_TEST.md`](FIELD_TEST.md) | Architectural design notes, honest audit log & negative results, and 3–5 phone BLE test guide |

---

## CI & Verification

The GitHub Actions workflow ([`.github/workflows/android.yml`](.github/workflows/android.yml)) validates four stages on every push to `main`:
1. **`python-tests`:** `ruff check --select E9,F .` + `python -m unittest discover tests -v` (68 tests).
2. **`apk`:** Builds debug APK on Java 17 + Gradle 8.9 and publishes `MeshTestbed.apk`.
3. **`virtual-mesh-tests`:** Executes JVM + Robolectric virtual-phone radio simulations (`MarlRouterTest`, `CensusForecastTest`, `MeshScenarioTest`).
4. **`emulator`:** Boots an Android 14 (`API 34`) emulator and runs UI/navigation smoke tests (`ci/emulator-smoke.sh`).

---

## Limitations & Future Work

- **Multi-Copy Learned Routing:** Single-copy MARL uses far less energy than flooding, but binary Spray-and-Wait (`L=8`) outperforms single-copy routing in PDR (`0.93–0.95`). Learning a dynamic copy budget would unify both strengths.
- **Link-Survival Policy:** Online RSSI-trend regression predicts link breaks well at high mobility (`0.85` AUC at `4×`), but discounting links at walking pace showed no PDR gain because most hops finish in `0.4 s` and walking-away nodes still serve as carriers ([`IDEA.md`](IDEA.md)).
- **Cryptographic Frame Auth:** 2-hop ACKs and survivor census bit-sketches are currently unsigned; integrating BitChat's Ed25519 keys and per-sender sketch saturation limits would harden against spoofing and sketch poisoning.
- **Multi-Phone Field Validation:** Virtual-phone scenarios pass in CI; real-world 3–5 phone indoor/outdoor logging (`FIELD_TEST.md`) is the next validation milestone.

---

## Authors & Context

Built by **Team 8** for *Introduction to Computer Networks (23AID206)* under **Dr. Sundharesan S**:
- **C Sai Hardhik Reddy**
- **Kavali Charan Saatvikh Reddy**
- **R Gagan Chowdary**
