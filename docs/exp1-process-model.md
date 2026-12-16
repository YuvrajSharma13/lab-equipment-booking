# Experiment 1: Analysis and Identification of Suitable Process Models

**Course:** BCSE301P Software Engineering Lab  
**Faculty:** Prof Anil Kumar K, SCOPE, VIT Vellore  
**Project:** Laboratory Equipment Booking System (Project 10)  
**Student:** Yuvraj Sharma (`24BCE2337`), Individual project  
**Date:** 9 December 2026  

---

## 1. Project title, team members and roles
**Project:** Laboratory Equipment Booking System (Project 10 in the team project list)  
**Student:** Yuvraj Sharma, `24BCE2337`. This is an individual project, so I hold all four roles and they do not rotate.

| Role | How I carry it out |
| :--- | :--- |
| Product owner | Keep the backlog in order and decide the scope before each sprint |
| Architect | Draw the models in Modelio and draw.io |
| Quality lead | Check each diagram against the earlier ones with a checklist, on a different day from drawing it |
| Scrum master and repository owner | Update the board, manage the Git repository and submit on time |

---

## 2. Project description
The Laboratory Equipment Booking System manages lab instrument reservations in one place instead of through paper logbooks, emails and spreadsheets. A researcher checks available instruments, views their specifications and sees open time slots on a calendar. To use an instrument, the researcher submits a booking request for a date and time window. The system checks for overlapping bookings and existing maintenance blocks so two people cannot book the same slot. For restricted instruments, the lab in-charge reviews and approves the request. When an instrument needs repair or calibration, the lab in-charge or maintenance technician adds a maintenance block, which locks those slots and flags any booked slots that get affected. The main users are researchers, the lab in-charge, the maintenance technician and the admin; an external notification service sends email and SMS messages for approvals, reminders and maintenance cancellations.

### Actors and what they do
| Actor | What they do in the system |
| :--- | :--- |
| Researcher | Browses instruments, checks free slots, books or cancels slots, views past usage |
| Lab in-charge | Approves restricted bookings, sets maintenance blocks, logs issue and return condition, views reports |
| Maintenance technician | Records repair or calibration work and updates equipment status |
| Admin | Manages labs, instruments, user accounts and weekly booking limits |
| Notification service (external system) | Sends email and SMS alerts for approvals, reminders and maintenance blocks |

**In scope:** user login, instrument list, slot calendar, conflict checks, maintenance blocks, approvals, issue/return logs and notifications. **If time allows:** weekly booking limits, utilization reports, waitlist and QR check-in. **Out of scope:** buying new equipment, chemical stock tracking and live sensor readings.

---

## 3. Project characteristics
Rated from 1 (low) to 5 (high):

| Factor | Rating | Reason |
| :--- | :---: | :--- |
| Requirement clarity | 4 | The basic flow (check slot, book, approve, use) is clear. Some rules are not, such as weekly hour limits or who gets priority when maintenance blocks a booked slot. |
| Expected requirement change | 3 | Slot conflict rules are steady, but each lab has its own safety rules, cutoff times and quota limits that may change. |
| Technical risk | 4 | Overlapping time checks, two users booking the same slot at once, and maintenance blocks cancelling existing bookings are easy to get wrong. |
| Need for early delivery | 4 | Viewing open slots and stopping double-bookings is useful right away, even before reports and alerts are built. |
| Availability of users for feedback | 4 | Researchers and lab staff are on campus, though lab in-charges are busy during lab hours and need short scheduled reviews. |
| Need for formal documentation or compliance | 3 | No outside regulator is involved, but the lab needs records of who used each machine and why a booking was blocked, and the course needs consistent models in Experiments 2 to 10. |

---

## 4. Models considered
I shortlisted six models from the lab manual:

| Model | Short description | What it would mean for this project |
| :--- | :--- | :--- |
| Waterfall | Requirements, design, code, test and deployment are done once, in order. | Easy to document, but conflict-checking bugs and maintenance override cases would only be found at the end. |
| Incremental | The system is built in planned parts, each adding features. | Catalog and booking first, then maintenance blocks, then reports. Works only if the database and slot rules are planned right at the start. |
| Prototyping | A quick version is shown to users to settle unclear requirements. | Good for testing the slot calendar and maintenance-block screen, but a prototype is not a working booking system. |
| Spiral | Repeated cycles of planning, risk analysis, engineering and evaluation. | Fits the technical risk of overlapping bookings and race conditions, but has too much risk-analysis overhead for one student. |
| Unified Process (RUP) | Use cases drive four iterative phases: inception, elaboration, construction and transition. | Matches the UML work in this lab, but has too many roles and documents for one person. |
| Scrum | Fixed-length sprints deliver working increments from an ordered product backlog. | Each sprint gives a working slice that researchers can test, and feedback goes straight into the next sprint. |

**Not shortlisted:** V-Model, because no safety regulator is involved; XP, because pair programming is impossible alone (though I borrow test-first checks for overlap rules); and Kanban, because it has no fixed sprint dates to match weekly lab submissions.

---

## 5. Weighted decision matrix
I multiplied the rating of the five related factors from Section 3 by 5: change `3 × 5 = 15`, early delivery `4 × 5 = 20`, feedback `4 × 5 = 20`, risk `4 × 5 = 20`, and documentation `3 × 5 = 15`. The remaining `10` goes to fit for a one-person project. The total is `100`.

| Criterion | Weight | Waterfall | Incremental | Prototyping | Spiral | RUP | Scrum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Handles changing requirements | 15 | 2 | 3 | 4 | 4 | 3 | 5 |
| Early working release | 20 | 1 | 4 | 2 | 2 | 3 | 5 |
| Frequent user feedback | 20 | 1 | 3 | 5 | 3 | 3 | 4 |
| Risk control | 20 | 2 | 3 | 3 | 5 | 4 | 4 |
| Documentation and traceability | 15 | 5 | 3 | 2 | 4 | 5 | 2 |
| Fits a one-person project | 10 | 4 | 4 | 4 | 2 | 2 | 4 |
| **Weighted score (out of 5)** | **100** | **2.25** | **3.30** | **3.30** | **3.40** | **3.40** | **4.05** |

### Calculation (`Weighted score = Σ (weight × score) ÷ 100`)
- **Waterfall:** `(15×2 + 20×1 + 20×1 + 20×2 + 15×5 + 10×4) ÷ 100 = 225 ÷ 100 = 2.25`
- **Incremental:** `(15×3 + 20×4 + 20×3 + 20×3 + 15×3 + 10×4) ÷ 100 = 330 ÷ 100 = 3.30`
- **Prototyping:** `(15×4 + 20×2 + 20×5 + 20×3 + 15×2 + 10×4) ÷ 100 = 330 ÷ 100 = 3.30`
- **Spiral:** `(15×4 + 20×2 + 20×3 + 20×5 + 15×4 + 10×2) ÷ 100 = 340 ÷ 100 = 3.40`
- **RUP:** `(15×3 + 20×3 + 20×3 + 20×4 + 15×5 + 10×2) ÷ 100 = 340 ÷ 100 = 3.40`
- **Scrum:** `(15×5 + 20×5 + 20×4 + 20×4 + 15×2 + 10×4) ÷ 100 = 405 ÷ 100 = 4.05`

---

## 6. Selected model and justification
**Decision:** The project will use **Scrum adapted for one person**, with one-week sprints and a **prototyping sprint (Sprint 0)** at the start.

1. **The riskiest features are tested early:** Slot conflict checking (`US03`) and maintenance blocks (`US04`) are planned for Sprints 3 and 4, leaving six sprints to fix edge cases.
2. **A small part is useful right away:** Once researchers can browse instruments and book non-overlapping slots (`US01`–`US05`), the lab can stop using paper registers even before reports and alerts are built.
3. **Lab rules can still change:** Quotas, cancellation cutoffs and approval rules differ across labs; Scrum lets me update them in the backlog between sprints.
4. **Users are close by:** Classmates and researchers on campus can test each weekly increment, which helps catch mistakes when working alone.

---

## 7. Tailoring
- **Iteration length:** 1 week, matching Experiments 2 to 10 (Sprint 0 = Exp 1; Sprints 1–9 = Exp 2–10).
- **Ceremonies (for one person):** Sprint planning (20 min, max 6 points), Daily check-in (5 min written note on board), Sprint review (20 min demo to a student/researcher, and lab in-charge at releases), Retrospective (10 min note).
- **Definition of done:** Acceptance criterion passes, automated overlap tests pass, next-day self-review checklist passes, and affected UML/ER/DFD diagrams are updated.
- **Tools:** GitHub & GitHub Projects (`Backlog`, `Sprint`, `In progress`, `Review`, `Done`), draw.io, Modelio, ProjectLibre, MySQL Workbench, MS Word & Excel, JUnit, Selenium, JMeter.

---

## 8. Risks of the chosen model and mitigation
| Risk | How I will reduce it | When I check |
| :--- | :--- | :--- |
| Nobody else reviews my work | Self-review with a checklist on a later day, automated overlap tests, and a student user at each review | Every pull request |
| Documentation falls behind the code | Updating the Exp 3–8 diagrams is part of the definition of done | Before closing a card |
| Illness or exams slow down progress | Plan at most 6 points per sprint; finish lab models first; leave `US11` and `US12` for later | Sprint planning |
| New lab requests keep growing scope | Put new ideas in the backlog for later; drop `Could` stories first | Sprint planning |
| Meetings are skipped when working alone | Write short dated notes directly on the GitHub Projects board | Retrospective |
| Sprint 0 prototype is reused as code | Keep it only as draw.io or Figma screens and discard it after Sprint 0 | End of Sprint 0 |
