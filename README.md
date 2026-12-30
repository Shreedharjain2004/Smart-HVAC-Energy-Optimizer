# ⚡ Smart HVAC Energy Optimizer

A Python-based IoT simulation that demonstrates intelligent HVAC control for commercial buildings. The system simulates temperature and occupancy sensors, applies rule-based decision logic to control a virtual AC unit, and visualises energy consumption in real time.

This repository contains the complete Python implementation and documentation for the simulation.

---

## What It Does

- Simulates room temperature, humidity, and occupancy every 2 seconds
- Decides whether the AC should be ON or OFF based on configurable rules
- Shows exactly **which rule fired** and why — in plain English, on the dashboard
- Plots temperature against the hysteresis threshold bands so you can watch the control loop in action
- Lets you adjust thresholds live via sidebar sliders and observe the impact immediately

---

## Project Structure

```
SmartEnergyOptimizationSystem/
│
├── src/                         # Reference implementation (complete)
│   ├── config.py                # All default constants (thresholds, rates, ranges)
│   ├── sensor.py                # SensorSimulator — generates temperature, humidity, occupancy
│   ├── engine.py                # DecisionEngine  — applies control rules, sets AC state
│   ├── calculator.py            # EnergyCalculator — computes per-cycle and cumulative energy
│   ├── logger.py                # DataLogger — stores cycle records in memory
│   ├── dashboard.py             # Streamlit app — entry point for the full system
│   └── main.py                  # Terminal runner — runs the simulation without the dashboard
│
├── Docs/
│   ├── requirements.md          # Software Requirements Specification (SRS)
│   ├── hld.md                   # High-Level Design — architecture and design decisions
│   └── lld.md                   # Low-Level Design — class detail, pseudocode, algorithms
│
├── requirements.txt
└── README.md
```

---

## Setup

```bash
# 1. Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt
```

---

## Running the System

### Full dashboard (recommended)
```bash
streamlit run src/dashboard.py
```
Opens in your browser at `http://localhost:8501`. The simulation starts automatically.

### Terminal only (no dashboard)
```bash
python3 src/main.py
```
Useful for testing the core logic without Streamlit. Press `Ctrl+C` to stop.

---

## Using the Dashboard

### Sidebar controls
Adjust these at any time — changes take effect in the next cycle:

| Control | Default | Effect |
|---|---|---|
| Temperature Threshold | 26°C | The target temperature for the room |
| Hysteresis Buffer | 1.5°C | AC turns ON above `threshold + buffer`, OFF below `threshold - buffer` |
| Energy Limit | 50 units | Alert fires when cumulative energy exceeds this |
| Operational Hours | 06:00–23:00 | AC is disabled outside these hours |

### Decision reason banner
Every cycle, the dashboard shows which rule determined the AC state:

| Colour | Rule | Meaning |
|---|---|---|
| 🟡 Yellow | Rule 1 | Room is unoccupied — AC forced OFF |
| 🟡 Yellow | Rule 2 | Outside operational hours — AC forced OFF |
| 🔴 Red | Rule 3 | Temperature above upper threshold — AC turning ON |
| 🟢 Green | Rule 4 | Temperature below lower threshold — AC turning OFF |
| 🔵 Blue | Rule 5 | Temperature in hysteresis band — holding current state |

### Charts
- **Temperature vs Thresholds** — watch the temperature oscillate between the upper and lower threshold lines
- **Cycle Energy** — 2.0 units when AC is ON, 0.1 units when OFF; the spike pattern mirrors AC state

---

## How the Control Logic Works

```
Each cycle (every 2 seconds):

1. Is the room unoccupied?          → AC OFF  (Rule 1)
2. Is it outside operational hours? → AC OFF  (Rule 2)
3. Is temp > threshold + buffer?    → AC ON   (Rule 3)
4. Is temp < threshold - buffer?    → AC OFF  (Rule 4)
5. Otherwise                        → Hold current state (Rule 5 — Hysteresis)
```

The hysteresis buffer prevents rapid ON/OFF switching when temperature is near the threshold.

---

## Documentation

| Document | Description |
|---|---|
| [`Docs/requirements.md`](Docs/requirements.md) | Full SRS with background, functional requirements, UML diagrams, and acceptance criteria |
| [`Docs/hld.md`](Docs/hld.md) | Architecture, design decisions, module map, data flow |
| [`Docs/lld.md`](Docs/lld.md) | Class-by-class design, method pseudocode, Streamlit session state pattern |

