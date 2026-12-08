# ECG Monitoring, Analysis & Visualization Simulator (MATLAB)

**Course:** High Integrity Systems (HIS) — Safety-Critical Systems Lab (Winter Semester 2026/2027)  
**Institution:** Frankfurt University of Applied Sciences  
**Supervisor:** Prof. em. Dr. Matthias F. Wagner  
**Team ECG:** Hammad Zamir Khan, Shawal Khan, Muhammad Abdullah, Michelle Ruto

---

## Project Overview

The ECG Simulator is an **educational MATLAB software prototype** for demonstrating the main functions of an ECG monitoring, analysis and visualization system.

The planned simulator will work with synthetic ECG signals and, where implemented, recorded public ECG data. It will demonstrate signal filtering, R-peak detection, basic heart-rate and interval calculations, alarm handling, and different views for Physician, Nurse and Patient roles.

> **Educational-use disclaimer:** This project is not a certified medical device. It must not be used for clinical diagnosis, real patient monitoring or patient care.

## Main Planned Features

- **ECG signal input:** Generate synthetic ECG signals for selected scenarios and support loading suitable public ECG records.
- **Signal processing:** Apply digital filters to reduce baseline drift and unwanted noise.
- **ECG analysis:** Detect R-peaks using the Pan–Tompkins approach and calculate heart rate and selected ECG intervals.
- **Alarm handling:** Demonstrate heart-rate limits, simulated rhythm alarms and technical warnings such as lead-off, stale signal and poor signal quality.
- **Role-based interface:** Provide separate Physician, Nurse and Patient views with the actions defined in the project Use Cases.
- **Events and reports:** Record alarm and user events and provide a session summary.

These are planned project capabilities. Their implementation and testing will be recorded as development progresses.

## User Roles

| Role | Main responsibilities in the simulator |
|---|---|
| **Physician** | View ECG and measurements, configure heart-rate limits, review event history and handle alarms (UC3). |
| **Nurse** | Start patient monitoring (UC2), monitor the signal and handle alarms (UC3). |
| **Patient** | View a simplified heart-rate/status screen and use the “Call Nurse” function. |

The role descriptions are summarised here; the detailed Use Cases and permissions are defined in the Project Plan.

## Technical Approach

- **Development environment:** MATLAB with the Signal Processing Toolbox.
- **Signal model:** Synthetic ECG generation based on the planned five-wave model; recorded public ECG data may also be used.
- **Filtering and analysis:** Stateful digital filtering followed by Pan–Tompkins R-peak detection and heart-rate calculation.
- **Software modules:** Signal Source, Signal Processing, Analysis, Alarm Management, Visualization, and User Roles & Logging.
- **Timing approach:** The design separates signal analysis and alarm evaluation from graphical waveform updates. Desktop MATLAB does not provide hard real-time guarantees.

The detailed algorithms, assumptions and proposed parameters are documented in the Project Plan. Proposed values are project targets and are not claims of clinical performance or standards compliance.

## Safety and Project Limitations

The team identifies potential hazards and analyses them using methods such as:

- Preliminary Hazard Analysis (PHA)
- Fault Tree Analysis (FTA)
- Software and Process Failure Mode and Effects Analysis (FMEA)
- Event Tree Analysis (ETA)

The team will check important functions with MATLAB test scripts and/or practical checklists. Automated testing will be used where it is feasible for the project.

Standards such as IEC 61508, IEC 62304, ISO 14971 and relevant IEC 60601 standards are used as references for the academic work. **Compliance or certification is not claimed, and no Safety Integrity Level (SIL) is assigned.**

**Out of scope:** real patient hardware or electrodes, clinical use, full 12-lead diagnostic interpretation, and hospital/EHR integration.

## Repository Structure

The following is the **planned** structure as implementation develops:

```text
his-ecg-simulator-matlab/
├── README.md
├── docs/       # Project Plan and other agreed project documents
├── src/        # MATLAB application and supporting functions
├── tests/      # Test scripts and checklists
└── data/       # Suitable public/sample ECG data, where permitted
```

The folders and files will be added as the corresponding work begins.

## Team Responsibilities

| Member | Main responsibility |
|---|---|
| **Hammad Zamir Khan** | Project Lead; requirements, safety coordination, planning and team follow-up |
| **Shawal Khan** | GUI Developer and Repository Coordinator |
| **Muhammad Abdullah** | Signal Processing and Core Logic Developer |
| **Michelle Ruto** | Verification and Validation / Test Engineer |

## Collaboration

- `main` is intended for stable, agreed versions.
- `develop` is the shared working branch.
- Tasks should have one responsible person, a clear expected result and a target date.
- The team will use GitHub Issues/Projects and Pull Requests as members become comfortable with the workflow. The repository maintainer can help members who are new to GitHub.
- Coordinate changes to the MATLAB GUI file through one designated editor to avoid overwriting one another's work.
- WhatsApp is for quick communication; agreed project files and code are kept in the repository.

## Project Documentation

The `docs/` folder contains the Project Plan and other agreed documents. The **Project Plan and Software Specification** is the main reference for the project scope, requirements, Use Cases, architecture, algorithms, safety analysis, team responsibilities and schedule.
