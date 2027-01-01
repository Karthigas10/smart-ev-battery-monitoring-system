# Smart EV Battery Monitoring and Protection System

A prototype Battery Management System (BMS) that monitors voltage, current and temperature, estimates State of Charge, and disconnects the battery on unsafe conditions.

## Features
- Over/under voltage, over current, over temperature and cold-charging protection
- SOC estimation by coulomb counting (simulation)
- Latched faults with relay cut-off
- Streamlit dashboard with graphs and CSV download
- ESP32 firmware for a hardware prototype

## Run the simulation
```bash
pip install -r requirements.txt
streamlit run app.py
```
Tests: `pip install pytest` then `python -m pytest`

## Hardware
| Part | ESP32 pin |
|---|---|
| Voltage divider (30k / 7.5k) | GPIO34 |
| ACS712-5A output via 10k / 20k divider | GPIO35 |
| 10k NTC (with 10k pull-up to 3V3) | GPIO32 |
| Relay module (active HIGH) | GPIO26 |
| Buzzer | GPIO27 |

Use a common ground. Power the ESP32 from a regulated supply.

## Block diagram
```mermaid
flowchart LR
  B[3S Li-ion pack] --> S[Voltage / Current / Temp sensors] --> E[ESP32]
  E --> R[Relay] --> L[Load]
  B --> R
  E --> A[Buzzer / Serial monitor]
```

## Limitations
- Educational prototype, not for a real vehicle.
- Firmware measures total pack voltage only, not each cell. Use a certified 3S BMS board and a fuse with real cells.
- Firmware and dashboard are independent; live data link is future work.

## Future scope
Per-cell monitoring, cell balancing, Wi-Fi/IoT dashboard, better SOC estimation.
