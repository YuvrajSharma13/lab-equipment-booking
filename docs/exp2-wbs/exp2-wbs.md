# Experiment 2: Work Breakdown Structure and Estimation

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof Anil Kumar K, SCOPE, VIT Vellore  
**Project:** Laboratory Equipment Booking System (Project 10)  
**Student:** Yuvraj Sharma (`24BCE2337`), Individual project  
**Date:** 16 December 2026  

---

## 1. Aim
To decompose the Laboratory Equipment Booking System into a work breakdown structure (WBS) across four views (product, process, geographic and role-based), estimate size, effort, duration, staffing and cost using Basic COCOMO and PERT, and build a levelled baseline schedule.

---

## 2. Work Breakdown Structure (Four Views & Dictionary)

### 2.1 Scope & 100% Rule Check
The WBS covers all 10 stories scheduled for Sprints 1 to 9 in Experiment 1 (`US01`–`US10`), plus Sprint 0 wireframes, database schema, background UML/DFD modelling, testing, release and sprint management. Stories `US11` and `US12` stay in `Later` outside this baseline WBS.

The **product-based WBS** (`exp2-wbs-views.drawio`) divides total work into **7 branches and 19 work packages**:
1. **1 Access & Catalog:** `1.1` Role-based login (`US01`), `1.2` Equipment catalog (`US02`), `1.3` Live slot calendar (`US02`)
2. **2 Booking & Conflict Engine:** `2.1` Slot booking & overlap check (`US03`), `2.2` Concurrent booking lock & tests (`US03`), `2.3` Restricted approval queue (`US05`), `2.4` Cancel & cutoff check (`US06`)
3. **3 Maintenance & Usage Audit:** `3.1` Maintenance & calibration blocks (`US04`), `3.2` Booking preemption & status update (`US04`), `3.3` Issue, return & runtime log (`US07`)
4. **4 Quotas, Alerts & Reports:** `4.1` Notification service & retry (`US08`), `4.2` Weekly quota rules & admin (`US09`), `4.3` Utilization & downtime reports (`US10`)
5. **5 Architecture & Design:** `5.1` Rules confirmation & Sprint 0 mockup, `5.2` Database ER schema & `schema.sql`, `5.3` UML, DFD & storyboard models
6. **6 Verification & Release:** `6.1` CI setup & conflict test harness, `6.2` System, load testing & final release
7. **7 Project Management:** `7.1` Sprint tracking, reviews & lab records

All 19 packages appear once and cover 100% of planned work; each package takes between `8.7` and `18.8` hours (within the 8 to 80 hour guide). The **process**, **geographic** (assumed Vellore core/DB, Chennai UI/models, Cloud hosting/APIs), and **role-based** views rearrange these exact 19 packages.

### 2.2 WBS Dictionary (8 Key Packages)
| ID & Package | Description | Deliverable | Role (Owner) | Acceptance Criterion |
| :--- | :--- | :--- | :--- | :--- |
| `1.1` Role-based login | Login and role checks across all 4 user roles | Login view & role middleware | Developer (Yuvraj) | Researcher cannot open Lab in-charge approval or Admin endpoints |
| `2.1` Slot booking & overlap check | Booking form and interval-overlap validation | Booking API & overlap checker | Developer (Yuvraj) | Overlapping start/end times against any Confirmed booking are rejected |
| `2.2` Concurrent booking lock | Database locking and edge-case tests | Transaction lock & unit tests | Developer (Yuvraj) | Two simultaneous requests for the same slot yield 1 Confirmed and 1 Conflict |
| `3.1` Maintenance blocks | Form for scheduled/emergency blocks | Maintenance block form & table | Developer (Yuvraj) | New block prevents any future booking inside the blocked window |
| `3.2` Booking preemption | Marks overlapping bookings `Preempted` | Preemption handler & state log | Developer (Yuvraj) | Overlapping `Confirmed` bookings move to `Preempted` with reason logged |
| `4.1` Notification integration | Connects to external email/SMS service | Notification adapter & retry log | Developer (Yuvraj) | Failed external delivery logs retry without rolling back booking state |
| `5.2` Database ER & `schema.sql` | Tables for labs, instruments, bookings, blocks | ER model & `schema.sql` | Architect (Yuvraj) | Script runs cleanly on empty DB; supports all fields for `US01`–`US10` |
| `6.2` System testing & release | End-to-end tests and final release | Test report & release tag | Quality lead (Yuvraj) | Every acceptance criterion in `US01`–`US10` passes verification |

---

## 3. Macro & Micro Estimation (COCOMO & PERT)

### 3.1 Size and Basic COCOMO (Organic Mode)
Estimated application size (excluding framework boilerplate and test code): **2,300 LOC (2.30 KLOC)** (`420` Access/Catalog + `680` Booking/Conflict + `520` Maintenance/Audit + `440` Quotas/Alerts/Reports + `140` Schema + `100` CI).

- **Effort:** `E = 2.4 × 2.30^1.05 = 5.75 person-months` (`874.3` hours at `152 hrs/PM`)
- **Duration:** `D = 2.5 × 5.75^0.38 = 4.86 months`
- **Average staffing:** `5.75 ÷ 4.86 = 1.18` (~1 person, matching an individual project)
- **Cost (assumed ₹45,000/person-month):** `5.75 × ₹45,000 ≈ ₹2.59 lakh`

### 3.2 PERT Three-Point Estimates (`exp2-estimation.xlsx`)
I assumed a solo capacity of **62.5% of an 8-hour day (5.0 hours/day)**. Foreground packages receive `50%` (`4.0 hrs/day`), background UML/DFD modelling (`5.3`) receives `7.5%`, and background sprint management (`7.1`) receives `5%`.

- **Total PERT effort:** **225.3 hours** (about 26% of Basic COCOMO's 874 hours, because COCOMO reflects industrial baselines whereas student prototypes leverage web frameworks; actual hours will be checked after Sprint 2).
- **Unlevelled logical critical path:** `5.1 → 1.1 → 5.2 → 1.3 → 2.1 → 3.1 → 3.2 → 3.3 → 4.3 → 6.2` = **27.00 days** (exceeds solo daily capacity with peak load `> 150%`).
- **Levelled schedule (sequential sprint order):** max daily load stays at **62.5%**, total duration = **46.33 working days** (16 Dec 2026 to 18 Feb 2027), leaving **3.67 days** of buffer inside the 50-day 10-sprint semester (`z = (50 − 46.33) ÷ 2.20 = 1.66`, ~**95%** probability before exam/holiday deductions).

---

## 4. Consistency Check with Experiment 1
- **Actors & States:** `Researcher`, `Lab in-charge`, `Maintenance technician`, `Admin`, `Notification service`, Equipment states, and Booking states remain identical to Experiment 1.
- **Stories:** `US01`–`US10` map 1-to-1 to work packages; `US11` and `US12` stay in `Later`.
- **Minor addition:** `Developer` is explicitly shown in the role-based WBS alongside the four manual lab roles (consistent with Experiment 1 Section 6.1).
