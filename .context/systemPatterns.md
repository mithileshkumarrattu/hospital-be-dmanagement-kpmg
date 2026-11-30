# System Patterns — Sentinels Bed Operations Pilot

## Technology Stack
- **Platform**: ServiceNow (dev475475.service-now.com)
- **Scope**: x_2307780_sentin_0 | App sys_id: d8fe43811b30db50b87da8a5624bcb6c
- **SDK**: @servicenow/sdk 4.14.3 | Workspace: d:\KPMG\sentinels-sdk
- **Git repo**: d:\KPMG\code (GitHub: mithileshkumarrattu/hospital-be-dmanagement-kpmg.git)
- **Branch**: feat/reception-portal-and-core-fixes | HEAD: 68fe6f1

## Reception Implementation
- **Primary entry point**: /hsp_reception (SP Portal url_suffix=hsp_reception, homepage=hsp_reception_home)
- **Compatibility paths**: /x_2307780_sentin_0_reception_workspace.do, /sentinels-reception, /sentinels-reception?id=x_2307780_sentin_0_reception_home
- **Workspace page**: sys_ui_page reception_workspace (sys_id a10000201b30db50b87da8a5624bcb20)
- **SP Portal (sentinels-reception)**: sys_id 195eab0d0764403e9a73e9035d1427de
- **SP Homepage (reception_home)**: sys_id ccbf0a3a9afc44c098d27df045d361ea
- **SP Widget (redirect)**: Reception Dashboard aa64e712d14d4fb483c3814f53ace2e1
- **Script Include**: ReceptionAjax a10000101b30db50b87da8a5624bcb10
- **NEW SP Portal (hsp_reception)**: sys_id b20000011b30db50b87da8a5624bcb01
- **NEW SP Page (hsp_reception_home)**: sys_id b20000021b30db50b87da8a5624bcb02

## Design System
- Colors: #032D42 navy, #62D84E green, #EAFBE7 green-soft, #F8FAFC surface, #FFFFFF panels
- Fonts: Plus Jakarta Sans (headings), Inter (body), Material Symbols Outlined (icons)
- Folder card components: .folder-card, .folder-tab-shoulder, .folder-tab-left, .folder-tab-fillet, .folder-arrow-btn
- 3-stage form: Stage 1 Patient Identity → Stage 2 Relative & Guarantor → Stage 3 Ward, Bed & Confirm

## Data Model (Key Tables)
- x_2307780_sentin_0_dept → x_2307780_sentin_0_ward → x_2307780_sentin_0_room → x_2307780_sentin_0_bed
- x_2307780_sentin_0_patient → x_2307780_sentin_0_adm → x_2307780_sentin_0_bed_alloc
- x_2307780_sentin_0_adm_cntct (contact/guarantor) | x_2307780_sentin_0_op_event (audit)

## Architectural Rules
- One maintained Reception implementation: BedOpsCommandHandler + ReceptionAjax are the only server-side reception commands
- Availability = vacant + ready + in_service + room.active + ward.active + ward.placement_status=open
- Hold exclusivity: Before-Insert BR "Enforce Exclusive Active Bed Allocation" (not GlideMutex)
- ACLs: role x_2307780_sentin_0.reception, .bed_admin, .hospital_admin, admin
- XML must pass SAX validation (System.Xml.XmlDocument.Load) before build; build success alone is insufficient
- Never silently substitute a bed at commit — server must recheck at createAdmission time
- Never put patient data or PDI credentials in Git
