# ECG Monitoring, Analysis & Visualization Simulator (MATLAB)

**Course:** High Integrity Systems (HIS) — Safety-Critical Systems Lab Exercise (Winter Semester 2026/2027)  
**Institution:** Frankfurt University of Applied Sciences  
**Supervisor:** Prof. em. Dr. Matthias F. Wagner  
**Team ECG:** Hammad Zameer Khan, Muhammad Shawal Hussain, Muhammad Abdullah, Michelle Ruto

---

## Overview

A safety-critical software simulation of a clinical bedside ECG monitoring, analysis, and visualization system developed in MATLAB. The simulator provides a graphical simulation of the monitor display and hardware buttons across three distinct user roles (**Physician**, **Nurse**, and **Patient**), integrating real-time signal conditioning, automated QRS and interval analysis, prioritized alarm handling, and classical safety engineering artifacts.

> **Disclaimer:** This software is an academic prototype developed strictly for educational purposes in the HIS Safety-Critical Systems lab. It is **not** a certified medical device and must not be used for clinical diagnosis, monitoring, or patient care.

---

## Scope & Core Capabilities

### In Scope
* **Signal Sources:** Synthetic ECG generation (multi-Gaussian / McSharry dynamical model across normal sinus, bradycardia, tachycardia, arrhythmia, and asystole with adjustable heart rate, baseline drift, $50\text{ Hz}$ mains interference, and noise) as well as recorded data playback (e.g., PhysioNet MIT-BIH Arrhythmia Database).
* **Signal Processing:** Stateful causal IIR Butterworth band-pass filtering ($0.5\text{--}40\text{ Hz}$), baseline wander removal, and a $50\text{ Hz}$ notch filter ($Q = 35$) operating at $250\text{--}500\text{ Hz}$.
* **Rhythm & Interval Analysis:** Five-stage Pan-Tompkins R-peak detection with a $200\text{ ms}$ refractory blanking window, heart rate (BPM) calculation updated at least every $1.0\text{ s}$, and RR, PR, QRS, and QT interval measurements.
* **Alarm Management:** Configurable heart-rate thresholds, critical rhythm alerts (asystole detection target $\le 10\text{ s}$ per IEC 60601-2-27), lead-off and stale-stream watchdog detection ($\le 2.0\text{ s}$), IEC 60601-1-8 priority levels (*High / Red*, *Medium / Yellow*, *Low / Cyan*), alarm acknowledgement, and time-bounded audio silencing ($\le 120\text{ s}$).
* **Role-Based Graphical User Interface:**
  * **Physician:** Calibrated scrolling ECG waveform ($25\text{ mm/s}$ standard sweep, optional $50\text{ mm/s}$ zoom, $10\text{ mm/mV}$ scale), interval readouts, display freeze/calipers (without halting background monitoring), alarm history, threshold configuration, and summary export.
  * **Nurse:** Live patient monitoring, visual and acoustic alarms, alarm acknowledgement, and temporary audio silence controls.
  * **Patient:** Simplified, calm status display showing heart rate, status indicator, and a **Call Nurse** button—with no raw diagnostic waveforms or alarm configuration controls.
* **Safety, Verification & Documentation:** Preliminary Hazard Analysis (PHA), Fault Tree Analysis (FTA), Software FMEA (SFMEA), Process FMEA (PFMEA), Event Tree Analysis (ETA), `matlab.unittest` test suites, and LaTeX / project documentation.

### Out of Scope
* Real patient hardware, sensors, or electrodes
* Clinical certification or regulatory approval for medical use
* Full 12-lead diagnostic interpretation
* Hospital network or EHR integration (e.g., HL7 / FHIR)

---

## Real-Time & Safety Architecture

* **Soft Real-Time Decoupling (Buttazzo Framework):** Because desktop MATLAB runs on a non-deterministic operating system, acquisition, filtering, QRS detection, and alarm evaluation execute on a non-blocking $100\text{ ms}$ timer loop decoupled from GUI waveform redraws ($\ge 10\text{ Hz}$) using pre-allocated buffers.
* **Safety Invariants:** Freezing the waveform view only pauses display updates—never background rhythm analysis or alarm triggering. Stalled streams or frozen displays are flagged as `"Signal Stale"` within $2.0\text{ s}$, and no real patient personal data (PII) is stored or processed.

---

## Repository Structure

```text
├── src/
│   ├── signal/       # Synthetic ECG generator & MIT-BIH data loader
│   ├── analysis/     # Digital filters, Pan-Tompkins QRS & interval metrics
│   ├── alarms/       # IEC 60601-1-8 alarm state machine, watchdog & event log
│   └── gui/          # Role-based UI views (.mlapp / programmatic uifigure)
├── tests/            # Automated matlab.unittest unit, fault-injection & system tests
├── data/             # Benchmark test signals & anonymized sample datasets
└── docs/             # Project Plan, SRS, Literature Review, FTA/FMEA/ETA & slides
