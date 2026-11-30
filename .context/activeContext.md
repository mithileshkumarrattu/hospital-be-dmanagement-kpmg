# Active Context — Sentinels Reception Iteration 2

## Current Sprint
Building /hsp_reception SP Portal route + hospital branding + seed inventory + hold-expiry fix + compact bed map.

## Target Files Being Modified
1. NEW: sp_portal_b20000011b30db50b87da8a5624bcb01.xml — /hsp_reception portal
2. NEW: sp_page_b20000021b30db50b87da8a5624bcb02.xml — hsp_reception_home page
3. NEW: sp_instance_b20000031b30db50b87da8a5624bcb03.xml — widget instance on hsp_reception_home
4. MODIFY: sp_portal_195eab0d0764403e9a73e9035d1427de.xml — rename title/sys_name
5. MODIFY: sys_ui_page_a10000201b30db50b87da8a5624bcb20.xml — branding + labels
6. MODIFY: sp_widget_aa64e712d14d4fb483c3814f53ace2e1.xml — update redirect target text
7. MODIFY: sys_script_include_a10000101b30db50b87da8a5624bcb10.xml — hold-expiry GDT fix
8. NEW: sys_script_include_b20000041b30db50b87da8a5624bcb04.xml — SeedInventory script

## Next Operational Action
→ Write all XML files to d:\KPMG\sentinels-sdk\metadata\update\
→ Sync to d:\KPMG\code\d8fe43811b30db50b87da8a5624bcb6c\update\
→ Validate XML → build → deploy → test

## [2026-11-30 11:20] Deployed Canonical hsp_reception
- `sys_ui_page`: `hsp_reception` (`sys_id=a10000201b30db50b87da8a5624bcb20`, endpoint `x_2307780_sentin_0_hsp_reception.do`)
- `sys_ui_page` (legacy redirect): `reception_workspace` (`sys_id=b20000101b30db50b87da8a5624bcb10`)
- `/hsp_reception` (`sp_widget_b20000091b30db50b87da8a5624bcb09`) full-tab redirect to `x_2307780_sentin_0_hsp_reception.do`
- Next: Awaiting user manual verification & DataCleanup/SeedInventory approval.

## [2026-11-30 11:38] Jelly XML Fix Deployed
- Fixed unescaped `&` in CSS comments in `sys_ui_page_a10000201b30db50b87da8a5624bcb20.xml`.
- Deployed (`f11c04fe1bbc9790b87da8a5624bcbca`). Awaiting manual browser verification from user.
