# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Smart HVAC Energy Optimizer — an educational IoT simulation. It simulates environmental sensors, applies decision logic to control a virtual AC unit, tracks energy consumption, and displays results on a Streamlit web dashboard. No physical hardware; software-only simulation.

## Project Structure

```
SmartHVACEnergyOptimizer/
├── src/               # All Python source files
│   ├── config.py      # All constants — edit here to change any default
│   ├── sensor.py      # SensorSimulator
│   ├── engine.py      # DecisionEngine
│   ├── calculator.py  # EnergyCalculator
│   ├── logger.py      # DataLogger
│   ├── dashboard.py   # Streamlit entry point
│   └── main.py        # Terminal-only runner
├── Docs/              # SRS, HLD, LLD
├── requirements.txt
└── README.md
```

## Tech Stack

- **Language:** Python (only — no other languages)
- **Dashboard:** Streamlit
- **Constraints:** Must run on standard student laptops; no external hardware dependencies

## Architecture

Three-layer pipeline:

```
Simulation Layer → Core System → Interface Layer
SensorSimulator → DecisionEngine → EnergyCalculator → DataLogger → Dashboard
```

### Five Core Classes

| Class | Responsibility |
|---|---|
| `SensorSimulator` | Generates simulated temperature, humidity, occupancy, and time data |
| `DecisionEngine` | Evaluates sensor data against thresholds; controls AC ON/OFF state; implements hysteresis to prevent rapid switching |
| `EnergyCalculator` | Computes per-cycle and cumulative energy consumption from device state |
| `DataLogger` | Stores sensor readings, device states, and energy records in memory |
| `Dashboard` | Streamlit app; displays real-time sensor data, device status, and energy metrics; auto-refreshes using `st.empty()` + `time.sleep()`; triggers alerts for high temperature or excessive energy use |

### Decision Logic (Activity Flow)

1. Generate sensor data
2. Check occupancy — if unoccupied, AC OFF
3. If occupied, check temperature against threshold — AC ON if above threshold
4. Calculate energy for the cycle
5. Update dashboard (1–5 second refresh interval)

### Alert Conditions

- Temperature exceeds high-temperature threshold
- Cumulative energy usage exceeds defined limit

## Development Setup

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run the simulation engine (terminal only)
python3 src/main.py

# Run Streamlit dashboard (recommended)
streamlit run src/dashboard.py
```

## Implementation Status

All five core classes are fully implemented and tested. The terminal runner and Streamlit dashboard are complete and verified working.

| File | Class | Status |
|---|---|---|
| `src/config.py` | Constants | ✅ Complete |
| `src/sensor.py` | `SensorSimulator` | ✅ Complete |
| `src/engine.py` | `DecisionEngine` | ✅ Complete |
| `src/calculator.py` | `EnergyCalculator` | ✅ Complete |
| `src/logger.py` | `DataLogger` | ✅ Complete |
| `src/main.py` | Terminal runner | ✅ Complete |
| `src/dashboard.py` | Streamlit dashboard | ✅ Complete |

## Key Requirements Reference

Full functional and non-functional requirements, UML diagrams (component, use case, sequence, activity, class), and acceptance criteria are in `Docs/requirements.md`. All diagrams use Mermaid syntax and render natively on GitHub.

## Future Scope (out of current implementation)

Multi-room simulation, cloud REST API integration, ML-based prediction, mobile app interface.
