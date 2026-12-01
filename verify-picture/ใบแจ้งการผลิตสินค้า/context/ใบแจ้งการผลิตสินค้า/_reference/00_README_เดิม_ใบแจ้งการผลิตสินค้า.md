# F-TMP-004 DevPack — ใบแจ้งการผลิตสินค้า (REQ-TMP-004)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 17 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 60 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.423

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.423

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
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 17 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY (Sales หรือ Production/Supply Planning) + รหัส feature จริงแทน F-TMP-004 · พี่เบิร์ด · ก่อน dev
- OQ-05 · STOCK จาก Inventory 4.0 (คลังไหน · เมื่อไร) · ลูกค้า + ทีม Inventory · –
- OQ-06 · Product มี Pack Size แบบข้อความไหม · ยอดขายจริงรายเดือนอ่านจาก feature ไหน · Strike · ก่อน dev
- OQ-07 · รหัส PDR · taxonomy class/function · เลข REQ จริง · Strike · ก่อน register
- OQ-08 · ยอดสั่งซื้อคิดจากเดือนที่ 1 (ต้นฉบับ) หรือ Total · ลูกค้า · –
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "P12M / P9M / P6M / P3M" → ProductionNoticeConfig.avg_wi
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการสินค้าที่แจ้งผลิต: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 13 แถวตามกระดาษ
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส PDR
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `bf74e74d` | prototype |
| `02_BRD/BRD_F-TMP-004.docx` | `a79cff3a` | brd_docx |
| `02_BRD/BRD_F-TMP-004.md` | `d20cfbf3` | brd |
| `03_FRD/FRD_F-TMP-004_Pack/00_OVERVIEW.md` | `2e85cc64` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/01_UI.md` | `5af15d7a` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/02_API.md` | `16f2d88d` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/03_LOGIC.md` | `4ec95665` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/04_DB.md` | `b23d2ad9` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/05_RULES.md` | `a9c96095` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/06_TESTS.md` | `f35618fb` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/07_LOCKED_DECISIONS.md` | `ae290052` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/INDEX.md` | `1ef9d461` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/_SECTION_N.md` | `54ea87e6` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/DOA_BRIEF_F-TMP-004.md` | `3be0f5c4` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/DOCCFG_BRIEF_F-TMP-004.md` | `c8e76a6b` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/MDOC_BRIEF_PDR.md` | `34b64604` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/NTF_BRIEF_F-TMP-004.md` | `b3aec1e7` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/PDR.doa.yaml` | `e1fda0c6` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/PDR.doccfg.yaml` | `f930b2c4` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/PDR.mdoc.yaml` | `0f30b363` | frd_pack |
| `03_FRD/FRD_F-TMP-004_Pack/declarations/PDR.ntf.yaml` | `a3579a33` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-004.md` | `3af6388d` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `08ed6bf8` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `e60ed3e5` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-004.md` | `3be0f5c4` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-004.md` | `c8e76a6b` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_PDR.md` | `34b64604` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-004.md` | `b3aec1e7` | ntf_brief |
| `05_Governance/PDR.doa.yaml` | `e1fda0c6` | doa_yaml |
| `05_Governance/PDR.doccfg.yaml` | `f930b2c4` | doccfg_yaml |
| `05_Governance/PDR.mdoc.yaml` | `0f30b363` | mdoc_yaml |
| `05_Governance/PDR.ntf.yaml` | `a3579a33` | ntf_yaml |
| `05_Governance/decisions.yaml` | `1137ac55` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-004.md` | `5a2cbd17` | qa_audit |
| `06_Test/cases.json` | `36648e2d` | cases_json |
| `06_Test/shot-spec.json` | `d6e6280b` | shot_spec |
| `06_Test/testcase-F-TMP-004.html` | `15536e70` | testcases_uat |
| `06_Test/testcases-F-TMP-004.md` | `0617a405` | testcases_ai |
| `07_Print/_states_sheet.png` | `2659e42a` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `c19f395a` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `f09c61eb` | print_data_approved_data |
| `07_Print/compare.json` | `0f0308fd` | report_compare |
| `07_Print/compare_side.png` | `8659d856` | print_image_compare_side |
| `07_Print/draft.data.json` | `936ed61b` | print_data_draft_data |
| `07_Print/form.tpl.html` | `c20f7f6e` | print_template |
| `07_Print/long-24rows.data.json` | `150d0037` | print_data_long_24rows_data |
| `07_Print/print_config.json` | `581ce8a0` | print_config |
| `07_Print/profile.json` | `1f292248` | print_profile |
| `07_Print/rejected.data.json` | `73c7047e` | print_data_rejected_data |
| `07_Print/ใบแจ้งการผลิตสินค้า_approved-doa6steps.pdf` | `a8f4c787` | print_pdf_approved_doa6steps |
| `07_Print/ใบแจ้งการผลิตสินค้า_approved.pdf` | `ab5c6de9` | print_pdf_approved |
| `07_Print/ใบแจ้งการผลิตสินค้า_draft.pdf` | `e9ee8748` | print_pdf_draft |
| `07_Print/ใบแจ้งการผลิตสินค้า_long-24rows.pdf` | `583d394f` | print_pdf_long_24rows |
| `07_Print/ใบแจ้งการผลิตสินค้า_print-spec.md` | `3eeed949` | print_spec |
| `07_Print/ใบแจ้งการผลิตสินค้า_rejected.pdf` | `051315d6` | print_pdf_rejected |
| `07_Print/ใบแจ้งการผลิตสินค้า_template.html` | `d54e4e53` | print_extra_template |
| `08_Reference/01_list.png` | `094c8aa4` | original_01_list |
| `08_Reference/02_view.png` | `2637d50d` | original_02_view |
| `08_Reference/03_pdf.png` | `e1e316c1` | original_03_pdf |
| `08_Reference/04_wizard.png` | `47d0b102` | original_04_wizard |
| `08_Reference/05_review.png` | `7b19a5c0` | original_05_review |
| `08_Reference/12. FM-PRO-12 ใบแจ้งการผลิตสินค้า.xlsx` | `572be27f` | original_12_fm_pro_12 |
| `08_Reference/FORM_SPEC.check.json` | `8a96af89` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `2420d66c` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-004.html` | `ca8e4e38` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-004_v2.md` | `449509b2` | prebrief |
| `08_Reference/RUN_LOG.md` | `1586a926` | run_log |
| `08_Reference/SAMPLE.pdf` | `ba20eb1f` | original_sample |
| `08_Reference/logo_from_xlsx.png` | `b5cf272b` | original_logo_from_xlsx |
| `08_Reference/page-1.png` | `a0fb464a` | original_page_1 |
| `08_Reference/reports/_SECTION_N.md` | `54ea87e6` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `6754a264` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `1cefddc8` | report_e2e |
