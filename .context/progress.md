# Progress Ledger — Sentinels Bed Operations Pilot

## [BUILT]
- [2026-11-26] Initial app commit e6195ef — tables, BedOpsCommandHandler, ACLs, roles
- [2026-11-26] 9d62ea3 — Reception portal UI, BedOpsCommandHandler fixes, ACLs
- [2026-11-27] 69a05fd — reception_workspace.do UI Page, ReceptionAjax, BR bed locks
- [2026-11-27] ab4cfad — XML SAX fix (closing sys_name tags, nested CDATA), Admit Patient menu route
- [2026-11-27] 68fe6f1 — roomWardMap fix in ReceptionAjax, remove scoped GlideMutex
- [2026-11-27] Verified live: /x_2307780_sentin_0_reception_workspace.do renders folder cards
- [2026-11-27] Verified live: /sentinels-reception redirects cleanly
- [2026-11-27] Verified live: create admission, hold bed, log contact, release, queue — all pass
- [2026-11-27] Verified live: 390px mobile layout OK

## [BROKEN]
- Hold-expiry timezone bug: badge shows "Expired" incorrectly (UTC vs local comparison) — FIX IN PROGRESS
- /sentinels-reception body: redirect widget sends to .do page, page title says "Sentinels" — REBRANDING IN PROGRESS
- No non-admin receptionist test user with x_2307780_sentin_0.reception role assigned

## [LEFT TO DO]
- /hsp_reception SP Portal route (new portal record + page + widget instance)
- Hospital branding (remove "Sentinels", use "Hospital Reception" everywhere)
- Plain-language label substitutions (spec section 4)
- Seed inventory: 6 dept, 9 wards, 25 rooms, 59 beds (old demo data cleanup first)
- Compact bed map (Ward map card — 3rd folder card)
- Create reception_test_user and assign reception role
- Acceptance tests: all 11 scenarios + screenshots
- Git commit feat(hsp-reception)

## [2026-11-30 11:20] Iteration 2 Redesign & /hsp_reception Rename
- Renamed `sys_ui_page` `a10000201b30db50b87da8a5624bcb20` to `hsp_reception` (`x_2307780_sentin_0_hsp_reception.do`).
- Converted `/hsp_reception` (`sp_widget_b20000091b30db50b87da8a5624bcb09`) from iframe to full-tab redirect to `/x_2307780_sentin_0_hsp_reception.do`.
- Added compatibility redirect `sys_ui_page_b20000101b30db50b87da8a5624bcb10` (`reception_workspace.do` → `hsp_reception.do`).
- Updated `sp_widget_aa64e712d14d4fb483c3814f53ace2e1` and `sp_rectangle_menu_item_25579034605a4f31a47b0a3c91c1b8cf` to target `hsp_reception.do`.
- Redesigned Home: 2 folder cards (`01 New admission`, `02 Waiting list`), Reserved beds section, unified lower Wards and beds compact bed map.
- Hardened CSS under `#hspReceptionRoot` with Google Fonts (`Plus Jakarta Sans`, `Inter`), `#F4FAFE` surface, rounded pill buttons/inputs/selects.
- Fixed `ReceptionAjax`: unified `_computeBedEffectiveState` + `_getActiveHeldBedMap` for consistent counts/tiles, priority rank sort (`emergency`→`urgent`→`routine`→`elective`), `getBedDetails` on-demand endpoint, translated labels (`At reception`, `Accepting patients`, `Waiting for cleaning` vs `Cleaning in progress`).
- Validated 955 XML files (0 errors), built and deployed to `dev475475` (`rollback sys_id=c508ccf21bbc9790b87da8a5624bcb58`).
- Cleanup & SeedInventory NOT executed yet; awaiting user approval of cleanup preview manifest.

## [2026-11-30 11:38] Jelly XML White-Screen Fix
- Root cause: unescaped `&` in CSS comments (`/* Hardened Button & Link Controls ... */` and `/* Hardened Form Inputs & Selects */`) inside `<j:jelly>` XML of `sys_ui_page_a10000201b30db50b87da8a5624bcb20.xml` caused Jelly XML `EntityName` parse failure, rendering a blank white page.
- Fix: replaced `&` with `and` in both CSS comments; verified outer XML, inner Jelly XML (`XmlDocument.LoadXml`), and `client_script` (`node --check`) for both `hsp_reception` and `reception_workspace`.
- Built and deployed to `dev475475` (`rollback sys_id=f11c04fe1bbc9790b87da8a5624bcbca`).
- Status: Deployed, browser verification pending (user requested manual testing).

## [2026-11-30 12:18] Hospital Nursing (hsp_nurse) Built & Deployed
- Added scoped tables `x_2307780_sentin_0_nurse_shift` (`c1000001...`) and `x_2307780_sentin_0_nurse_assign` (`c1000002...`) with dictionary columns and ACLs (`nurse`, `ward_manager`, `hospital_admin`, `bed_admin`).
- Added concurrency Business Rules: `Prevent Duplicate Open Bed Work` (`c1000030...`) and `Enforce Bed Alloc Valid Transitions` (`c1000031...`).
- Enhanced `BedOpsCommandHandler`: `confirmReady` (checks `in_service`, no open `maintenance_repair`, no active alloc), `returnForRecleaning(bedId, reason)`, `dischargeAndTurnover` (revokes active `acc_grant` on departure), `confirmArrival` (checks `in_service` & ward `placement_status`).
- Fixed `ReceptionAjax.getBedDetails` to query `bed_alloc` (`status=occupied`) + `expected_discharge_day`.
- Created `NurseAjax` (`c1000040...`): shift/ward authority resolution, deterministic auto-assignment, optimistic locking (`expected_mod` / `assign_version`), handover, manager shift/absence controls, and full nursing actions.
- Created `hsp_nurse.do` (`c1000050...`) + `/hsp_nurse` entry portal (`c1000051...`–`c1000057...`); preserved `/bedops` (`f839d25d...`) untouched.
- Validated `1013` XML files (0 errors), Jelly XML + JS checks passed, built and deployed (`b31550361b30d790b87da8a5624bcb32`).
- Live browser verification pending manual testing.
