# Flight Data Monitoring (FDM) & FOQA Exceedance Engine

A Python-based validation and exceedance-detection pipeline for Flight Data Recorder (FDR/DFDR) time-series parameters.

## Objectives
- Validate flight recorder telemetry (altitude, airspeed, pitch, roll, vertical acceleration, engine N1) for missing timestamps, dropped frames, and sensor spikes.
- Detect operational exceedances using a configurable JSON-driven FOQA rule engine (hard landings, unstabilized approaches, excessive bank angles, overspeed).
- Generate structured Excel validation reports (Pivot Tables, conditional formatting) and flight-profile visualizations.

## Planned Structure
```text
fdm-foqa-exceedance-engine/
├── config/
│   └── parameters_config.json   # Configurable FOQA thresholds & bounds
├── data/                        # Raw and validated flight CSV samples
├── src/                         # Data validation & exceedance scripts
├── reports/                     # Automated Excel & chart outputs
└── README.md
