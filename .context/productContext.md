# Product Context — Sentinels Bed Operations Pilot

## Application Name (Public-Facing)
"Hospital Reception" — the user-facing product is called **Hospital Reception**.
The internal ServiceNow app remains Sentinels Bed Operations Pilot (x_2307780_sentin_0).

## Business Problem
Hospital administrators lack real-time visibility into bed occupancy, patient movement, and ward utilization.
Manual coordination between admission teams, nursing staff, and ward administrators causes:
- Delays in patient placement
- Under-utilized capacity
- Operational inefficiencies

## Solution Scope (This Iteration: Reception Only)
- Receptionist logs in → opens /hsp_reception → sees hospital-branded page
- Sees two folder cards: (01) New admission, (02) Waiting queue
- New Admission: 3-stage form (Patient Identity → Relative & Guarantor → Ward, Bed & Confirm)
- Can reserve a bed (creates held allocation for 120 min) or join waiting queue
- Can log family contact calls
- Can release a hold (release back to queue or explicit cancellation)
- Returning patient search shows active stay warning

## Inventory Seed Specification (New Iteration)
- 6 departments: GEN-MED, GEN-SURG, CRIT, PED, OBS, ORTHO
- 9 wards: MED-M, MED-W, SURG-M, SURG-W, HDU, ICU, PED-C, OBS-PN, ORTHO-IP
- 25 rooms: non-critical (2×shared 3-bed + 1×private), critical (1×4-bay + 1×single)
- 59 beds: codes like MED-M-101-01, default: vacant, not_assessed, in_service=true
- At least one isolation-capable room per ward

## Plain-Language Label Map
| Old | New |
|---|---|
| "Sentinels BedOps · Reception" | "Hospital Reception" |
| "Save & lock patient identity" | "Save patient and continue" |
| "Atomic transaction summary" | "Review admission" |
| "Allocation target" | "Bed or waiting list" |
| "Care: hdu" | "High dependency care" |
| "Policy: open" | "Accepting patients" |
| Held (bed state) | Reserved |
| awaiting_cleaning | Waiting for cleaning |
| cleaning_in_progress | Cleaning |
| awaiting_nurse_check | Waiting for nurse check |
| blocked | Out of use |
| not_assessed | Needs a check |
| "Create and hold" | "Reserve this bed" |
| "Offer" | "Offer a bed" |
| "Log contact" | "Record call" |
| "Release hold" | "Release bed" |
| "Expected delivery date" | "Expected discharge date" |

## Staffing Data Gap (Documented, Not Implemented This Iteration)
- No staffing tables (nurse_shift, staff_assignment) in current schema
- Reception cannot see ward staffing levels
- Nursing/Housekeeping/Maintenance/Capacity/Family/Admin interfaces: separate iterations
