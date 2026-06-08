# Frugal Data Governance for Reliable Digital Twins

A prototype implementing intelligent data governance for industrial digital twins.
The core idea: instead of transmitting all sensor data continuously, the system decides
**when** to transmit, **handles** unreliable wireless channels, and **predicts** missing
data — all while keeping the digital twin accurate.

---

## Problem

Industrial environments (factories, robotic lines) have hundreds of sensors feeding
a digital twin in real-time. Transmitting everything continuously is unsustainable:

- High bandwidth and energy consumption
- Wireless channels with packet loss and interference
- Most data is redundant — a stable sensor sends the same value thousands of times

---

## Solution — 3 pillars

**Pillar 1 — Event-triggered sampling**
A sensor only transmits when its value changes by more than a threshold δ since the
last transmission. If nothing changed, it stays silent.

**Pillar 2 — Wireless channel simulation**
Each transmission passes through a simulated industrial channel with realistic packet
loss probabilities. Machines near high-interference equipment (welding robots) have
higher loss rates (up to 20%).

**Pillar 3 — Kalman filter + uncertainty quantification**
When data is missing, the digital twin predicts the system state using a Kalman filter.
Uncertainty grows over time without new data. When it exceeds a critical threshold,
an urgency flag forces a new transmission — closing the feedback loop back to Pillar 1.

---

## The unified feedback loop

The 3 pillars are not independent. They run together at every time step:

```
At each second t:
  1. Digital twin computes uncertainty → raises urgent flag if too high
  2. Sensor decides to transmit if value changed (δ) OR urgent flag raised
  3. Wireless channel: packet may be lost
  4. Digital twin updates state (if received) or keeps predicting (if lost)
```

This closed loop is the core contribution — the twin actively requests data
when it needs it, rather than passively waiting.

---

## What's in the notebook

| Cell | Content |
|------|---------|
| 1 | Imports |
| 2 | Parameters (δ, packet loss, uncertainty thresholds) |
| 3 | Physical data generation — 3 machines, 3 sensors, 500 time steps |
| 4 | Visualization of raw physical data |
| 5 | Unified frugal loop (fixed δ) — 90.3% bandwidth saved |
| 6 | Digital twin vs reality — uncertainty bands + forced transmissions |
| 7 | Adaptive δ — threshold adjusts dynamically with uncertainty |
| 8 | Frugal vs naive comparison — same accuracy, 90.8% less data |
| 9 | Anomaly detection — slope-based, detected at t=277s, 0 false positives |
| 10 | Executive summary |
| 11 | Tradeoff curve — δ vs bandwidth savings vs MAE (Pareto frontier) |

---

## Results

| Metric | Value |
|--------|-------|
| Bandwidth saved | ~90.8% |
| Transmissions sent | 414 / 4500 |
| MAE temperature (frugal) | 0.473°C |
| MAE temperature (naive) | 0.0°C |
| Urgency-forced transmissions | 21 |
| Anomaly detection delay | +77s |
| False positives | 0 |

---

## Simulated environment

- 3 robotic assembly stations
- 3 sensors per machine: temperature, vibration, current
- 500 time steps (seconds)
- Packet loss: 5% (M1), 10% (M2), 20% (M3)
- Overheating anomaly injected on machine 2 between t=200 and t=350

---

## Stack

- Python
- NumPy
- Matplotlib

---

## Run

```bash
git clone https://github.com/ton-username/frugal-digital-twin
cd frugal-digital-twin
pip install numpy matplotlib
jupyter notebook
```
