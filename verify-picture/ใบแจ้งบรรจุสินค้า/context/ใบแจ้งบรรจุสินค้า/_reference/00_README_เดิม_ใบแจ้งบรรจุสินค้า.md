# F-TMP-003 DevPack — ใบแจ้งบรรจุสินค้า (REQ-TMP-003)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 19 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 65 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.355

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.355

## อ่านอะไรก่อน
| คุณคือ | อ่านตามลำดับ |
|---|---|
| ทุกคน | 03_FRD/…/00_OVERVIEW.md → 07_LOCKED_DECISIONS.md → 05_Governance (มติ) → เปิด 01_Prototype |
| FE | 01_Prototype → 04_UI_Brief → FRD 01_UI |
| BE | FRD 02_API → 03_LOGIC → 04_DB → 05_RULES → 05_Governance → 07_Print |
| QA | 06_Test (UAT ฉบับคน · test case AI) → FRD 06_TESTS |
| PM / Owner | 02_BRD · FRD 00_OVERVIEW (คำถามค้าง) · 08_Reference/IMPACT_SUMMARY |

## โฟลเดอร์
| โฟลเดอร์ | มีอะไร | ไฟล์ |
|---|---|---|
| `01_Prototype` | หน้าจอจริง (source of truth ของ UI) | 1 |
| `02_BRD` | BRD | 2 |
| `03_FRD` | FRD Pack | 18 |
| `04_UI_Brief` | UI Brief AS-BUILT | 1 |
| `05_Governance` | มติ (DECISIONS) + ใบประกาศ DOCCFG / DOA / MDOC / NTF | 11 |
| `06_Test` | test case AI + UAT ฉบับคน + QA audit | 5 |
| `07_Print` | แบบพิมพ์: template · data contract · PDF ทุกสถานะ · print-spec · print_config | 18 |
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 20 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-line-manager (relative) ยืนยันกับ DOA กลาง · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY (Sales หรือ Production Planning) + รหัส feature จริงแทน F-TMP-003 · พี่เบิร์ด · ก่อน dev
- OQ-05 · All Stock จาก Inventory / ยอดต้องการจาก FM-PD-09 · ลูกค้า + Strike · –
- OQ-06 · ผู้รับ (เรียน) เปิดดูใบในระบบได้ไหม · ลูกค้า · –
- OQ-07 · ชุดค่า Status ครบไหม · ลูกค้า · –
- OQ-08 · รหัส PKR · taxonomy class/function_code · เลข REQ จริง · Strike · ก่อน register
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · Total = MM/YY เดือนที่ 1 +
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการสินค้าที่ต้องการให้บรรจุ/ผลิต: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 37 แถวตามก
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส PKR
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `c6c9f886` | prototype |
| `02_BRD/BRD_F-TMP-003.docx` | `3b7daf86` | brd_docx |
| `02_BRD/BRD_F-TMP-003.md` | `d76f186b` | brd |
| `03_FRD/FRD_F-TMP-003_Pack/00_OVERVIEW.md` | `e933eaaa` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/01_UI.md` | `5c4ac517` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/02_API.md` | `a9e3a711` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/03_LOGIC.md` | `a846633d` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/04_DB.md` | `44c95267` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/05_RULES.md` | `6c71ffc1` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/06_TESTS.md` | `6196e2a7` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/07_LOCKED_DECISIONS.md` | `56a7433d` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/INDEX.md` | `834c0200` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/_SECTION_N.md` | `fdce1ab4` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/DOA_BRIEF_F-TMP-003.md` | `5e7b600d` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/DOCCFG_BRIEF_F-TMP-003.md` | `48dfd5fc` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/MDOC_BRIEF_PKR.md` | `c76108fa` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/NTF_BRIEF_F-TMP-003.md` | `cf30b5a7` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/PKR.doa.yaml` | `991d8e85` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/PKR.doccfg.yaml` | `5f75690d` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/PKR.mdoc.yaml` | `01052b7c` | frd_pack |
| `03_FRD/FRD_F-TMP-003_Pack/declarations/PKR.ntf.yaml` | `7800430a` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-003.md` | `fc6a300f` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `10aa4508` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `6f4fcd28` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-003.md` | `5e7b600d` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-003.md` | `48dfd5fc` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_PKR.md` | `c76108fa` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-003.md` | `cf30b5a7` | ntf_brief |
| `05_Governance/PKR.doa.yaml` | `991d8e85` | doa_yaml |
| `05_Governance/PKR.doccfg.yaml` | `5f75690d` | doccfg_yaml |
| `05_Governance/PKR.mdoc.yaml` | `01052b7c` | mdoc_yaml |
| `05_Governance/PKR.ntf.yaml` | `7800430a` | ntf_yaml |
| `05_Governance/decisions.yaml` | `5ca33848` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-003.md` | `bf5fcf02` | qa_audit |
| `06_Test/cases.json` | `7c4c3d7a` | cases_json |
| `06_Test/shot-spec.json` | `b5d95d39` | shot_spec |
| `06_Test/testcase-F-TMP-003.html` | `cc045ba4` | testcases_uat |
| `06_Test/testcases-F-TMP-003.md` | `bb3df637` | testcases_ai |
| `07_Print/_states_sheet.png` | `c216c399` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `e98c9277` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `51a46811` | print_data_approved_data |
| `07_Print/compare.json` | `73efff64` | report_compare |
| `07_Print/compare_side.png` | `a1214dcc` | print_image_compare_side |
| `07_Print/draft.data.json` | `0c128151` | print_data_draft_data |
| `07_Print/form.tpl.html` | `a0341b94` | print_template |
| `07_Print/long-40rows.data.json` | `85894c04` | print_data_long_40rows_data |
| `07_Print/print_config.json` | `bde66aed` | print_config |
| `07_Print/profile.json` | `23973c7d` | print_profile |
| `07_Print/rejected.data.json` | `f8fdba69` | print_data_rejected_data |
| `07_Print/ใบแจ้งบรรจุสินค้า_approved-doa6steps.pdf` | `e543d262` | print_pdf_approved_doa6steps |
| `07_Print/ใบแจ้งบรรจุสินค้า_approved.pdf` | `57687e70` | print_pdf_approved |
| `07_Print/ใบแจ้งบรรจุสินค้า_draft.pdf` | `42483f40` | print_pdf_draft |
| `07_Print/ใบแจ้งบรรจุสินค้า_long-40rows.pdf` | `d61d281e` | print_pdf_long_40rows |
| `07_Print/ใบแจ้งบรรจุสินค้า_print-spec.md` | `04d47a64` | print_spec |
| `07_Print/ใบแจ้งบรรจุสินค้า_rejected.pdf` | `0112e9f1` | print_pdf_rejected |
| `07_Print/ใบแจ้งบรรจุสินค้า_template.html` | `bfc85380` | print_extra_template |
| `08_Reference/01_list.png` | `adf961cc` | original_01_list |
| `08_Reference/02_view_detail.png` | `37ff953a` | original_02_view_detail |
| `08_Reference/03_view_pdf.png` | `4e4adb6c` | original_03_view_pdf |
| `08_Reference/04_view_sign.png` | `4a1d834b` | original_04_view_sign |
| `08_Reference/05_create_step1.png` | `6d07e40a` | original_05_create_step1 |
| `08_Reference/06_edit_returned.png` | `8f25296b` | original_06_edit_returned |
| `08_Reference/11. FM-PRO-11 ใบแจ้งบรรจุสินค้า.xlsx` | `b8d07ecd` | original_11_fm_pro_11 |
| `08_Reference/FORM_SPEC.check.json` | `ac63b1f6` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `6e0ecabf` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-003.html` | `e0f8447e` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-003_v2.md` | `f2401aa4` | prebrief |
| `08_Reference/RUN_LOG.md` | `743fd12a` | run_log |
| `08_Reference/SAMPLE.pdf` | `948340a5` | original_sample |
| `08_Reference/logo_from_xlsx.jpg` | `db10ff58` | original_logo_from_xlsx |
| `08_Reference/page-1.png` | `fec191a7` | original_page_1 |
| `08_Reference/page-2.png` | `d7df0f52` | original_page_2 |
| `08_Reference/page-3.png` | `4696ab98` | original_page_3 |
| `08_Reference/reports/_SECTION_N.md` | `fdce1ab4` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `465aeab1` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `44774fb3` | report_e2e |
