# Mobile Security Project Repo Structure

This repository is organized for a **Security Report** project focused on Android companion apps for Bluetooth headphones.

## Targets
- Main target: **Sennheiser Smart Control Plus**
- Secondary target: **Philips Headphones**
- Fallback target: **Xiaomi Earbuds**

## Top-level structure

```text
mobile_security_project_templates/
├── 00_scope/
├── 01_lab_setup/
├── 02_apk/
├── 03_static_sennheiser/
├── 04_static_philips/
├── 05_dynamic_sennheiser/
├── 06_dynamic_philips/
├── 07_network/
├── 08_storage/
├── 09_privacy/
├── 10_bluetooth/
├── 11_instrumentation/
├── 12_firmware_bonus/
├── 13_findings/
├── 14_report/
├── 15_appendix/
├── screenshots/
└── notes/
```

## Directory purpose

### `00_scope/`
Project framing and fixed decisions.
- `scope_freeze.md`
- `research_questions.md`
- `success_criteria.md`
- `ethics_and_constraints.md`

### `01_lab_setup/`
Lab preparation and environment tracking.
- `lab_inventory.md`
- `tool_setup_checklist.md`
- `device_matrix.md`
- `proxy_setup_notes.md`

### `02_apk/`
APK acquisition, hashes, versions, metadata.
- APK files or references
- `apk_inventory.md`
- `hashes.txt`

### `03_static_sennheiser/`
Static analysis notes and outputs for the main target.
- Manifest review
- MobSF outputs
- JADX/apktool notes
- trackers, endpoints, BLE and update references

### `04_static_philips/`
Static analysis notes and outputs for the secondary target.
- Same structure as Sennheiser, but lighter depth if needed

### `05_dynamic_sennheiser/`
Dynamic testing notes and runtime observations for Sennheiser.

### `06_dynamic_philips/`
Dynamic testing notes and runtime observations for Philips.

### `07_network/`
Traffic captures, endpoint maps, auth notes, telemetry notes, request tampering notes.

### `08_storage/`
Local storage inventory, preferences, databases, caches, logs, and artifacts.

### `09_privacy/`
Permission matrix, telemetry matrix, identifier persistence, claim-vs-observation notes.

### `10_bluetooth/`
Bluetooth-related workflow notes, HCI/BTSnoop logs, app-to-device correlation notes.

### `11_instrumentation/`
Frida, Objection, runtime hooks, pinning bypass attempts, what worked and failed.

### `12_firmware_bonus/`
Version checks, update flows, local artifacts, integrity/signature observations.

### `13_findings/`
Findings register, evidence mapping, severity review, deduplicated findings.

### `14_report/`
Report drafts, chapter outlines, final sources.

### `15_appendix/`
Technical appendix, commands, environment details, extra tables.

### `screenshots/`
All screenshots, grouped by session or feature.

### `notes/`
Session logs, ad hoc notes, temporary observations.

## Recommended naming convention

### App prefix
- `SENN_` = Sennheiser
- `PHIL_` = Philips
- `XIAO_` = Xiaomi fallback

### Area prefix
- `STATIC`
- `DYN`
- `NET`
- `STORE`
- `PRIV`
- `BT`
- `INST`
- `FW`

### Example filenames
- `SENN_STATIC_manifest_review_v1.md`
- `SENN_NET_login_flow_burp_01.txt`
- `PHIL_PRIV_permissions_matrix_v1.md`
- `SENN_BT_eq_toggle_hci_01.pcapng`
- `SENN_FW_update_flow_notes_v1.md`

## Rule of use
Every artifact saved in this repo should make clear:
1. what app it refers to,
2. what test area it belongs to,
3. when it was collected,
4. why it matters.
