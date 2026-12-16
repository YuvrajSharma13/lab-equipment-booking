# Laboratory Equipment Booking System

**Course:** BCSE301P Software Engineering Lab (VIT Vellore)  
**Faculty:** Prof. Anil Kumar K, SCOPE  
**Author:** Yuvraj Sharma (`24BCE2337`) — Individual Project  
**GitHub:** [https://github.com/Yuvraj13/lab-equipment-booking](https://github.com/Yuvraj13/lab-equipment-booking)

---

## Project Overview
The **Laboratory Equipment Booking System** is a web-based reservation and maintenance-scheduling platform for campus research laboratories. Researchers check instrument availability and book time slots, Lab In-charges approve restricted bookings and schedule calibration/maintenance blocks, Maintenance Technicians update equipment readiness, and Admins manage labs and quotas. An external Notification Service delivers confirmations, reminders, and maintenance-preemption alerts.

The core engineering challenge is **conflict-free slot allocation and maintenance-block enforcement**: preventing overlapping bookings under concurrent requests while allowing authorized maintenance blocks to override affected reservations safely.

## Repository Structure
```text
lab-equipment-booking/
├── README.md
└── docs/
    ├── exp1-process-model.md       # Experiment 1 process-model analysis report
    └── exp1-decision-matrix.xlsx   # Weighted decision matrix, sensitivity check & backlog
```

## Experiments
| Experiment | Topic | Deliverable | Tag |
| :---: | :--- | :--- | :--- |
| 1 | Analysis and Identification of Suitable Process Models | `docs/exp1-process-model.md`, `docs/exp1-decision-matrix.xlsx` | `exp1-final` |
