# F-TMP-002 DevPack — สรุปรายงานสินค้ามีปัญหา (REQ-TMP-002)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 16 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 62 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.164

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.164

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
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 19 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY (CRM หรือ Sales) + รหัส feature จริงแทน F-TMP-002 · พี่เบิร์ด · ก่อน dev
- OQ-05 · ชุดค่าสถานะข้อร้องเรียน · ลูกค้า · –
- OQ-06 · เดือนไม่มีข้อร้องเรียนต้องออกเอกสารไหม · ลูกค้า · –
- OQ-07 · รหัส PCR · taxonomy function_code · เลข REQ จริง · Strike · ก่อน register
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · ลำดับรันอัตโนมัติ 1..N ตาม
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการข้อร้องเรียน (สินค้ามีปัญหา): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 7 แถวตามกระ
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส PCR
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `b853b8e4` | prototype |
| `02_BRD/BRD_F-TMP-002.docx` | `78e6a8f9` | brd_docx |
| `02_BRD/BRD_F-TMP-002.md` | `602c296a` | brd |
| `03_FRD/FRD_F-TMP-002_Pack/00_OVERVIEW.md` | `1d75d8d7` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/01_UI.md` | `59e8ed08` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/02_API.md` | `b3ee2e68` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/03_LOGIC.md` | `325e2298` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/04_DB.md` | `a55a7643` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/05_RULES.md` | `7b1554c8` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/06_TESTS.md` | `b119815d` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/07_LOCKED_DECISIONS.md` | `046be996` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/INDEX.md` | `9197cacf` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/_SECTION_N.md` | `14681f16` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/DOA_BRIEF_F-TMP-002.md` | `36be3672` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/DOCCFG_BRIEF_F-TMP-002.md` | `f7296bee` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/MDOC_BRIEF_PCR.md` | `886acc08` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/NTF_BRIEF_F-TMP-002.md` | `7ef230cd` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/PCR.doa.yaml` | `8b9f607c` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/PCR.doccfg.yaml` | `4329b0fb` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/PCR.mdoc.yaml` | `b7bf7d0b` | frd_pack |
| `03_FRD/FRD_F-TMP-002_Pack/declarations/PCR.ntf.yaml` | `ebd53f61` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-002.md` | `943805df` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `b49e71b3` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `39fb5273` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-002.md` | `36be3672` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-002.md` | `f7296bee` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_PCR.md` | `886acc08` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-002.md` | `7ef230cd` | ntf_brief |
| `05_Governance/PCR.doa.yaml` | `8b9f607c` | doa_yaml |
| `05_Governance/PCR.doccfg.yaml` | `4329b0fb` | doccfg_yaml |
| `05_Governance/PCR.mdoc.yaml` | `b7bf7d0b` | mdoc_yaml |
| `05_Governance/PCR.ntf.yaml` | `ebd53f61` | ntf_yaml |
| `05_Governance/decisions.yaml` | `8edbb433` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-002.md` | `370f9efe` | qa_audit |
| `06_Test/cases.json` | `d4563532` | cases_json |
| `06_Test/shot-spec.json` | `3ab692b6` | shot_spec |
| `06_Test/testcase-F-TMP-002.html` | `c0507854` | testcases_uat |
| `06_Test/testcases-F-TMP-002.md` | `c4ac3582` | testcases_ai |
| `07_Print/_states_sheet.png` | `6b896cbb` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `4d899b45` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `5e765abd` | print_data_approved_data |
| `07_Print/compare.json` | `f44308bc` | report_compare |
| `07_Print/compare_side.png` | `07fa82af` | print_image_compare_side |
| `07_Print/draft.data.json` | `741135c3` | print_data_draft_data |
| `07_Print/form.tpl.html` | `5e99b938` | print_template |
| `07_Print/long-14rows.data.json` | `6866cb3f` | print_data_long_14rows_data |
| `07_Print/print_config.json` | `f8f9311d` | print_config |
| `07_Print/profile.json` | `feb6844b` | print_profile |
| `07_Print/rejected.data.json` | `ef37c85e` | print_data_rejected_data |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_approved-doa6steps.pdf` | `087bb5bd` | print_pdf_approved_doa6steps |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_approved.pdf` | `6b7f9aa1` | print_pdf_approved |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_draft.pdf` | `f3f43045` | print_pdf_draft |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_long-14rows.pdf` | `ee4f2c3f` | print_pdf_long_14rows |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_print-spec.md` | `03211105` | print_spec |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_rejected.pdf` | `1e619f07` | print_pdf_rejected |
| `07_Print/สรุปรายงานสินค้ามีปัญหา_template.html` | `2cde74bd` | print_extra_template |
| `08_Reference/01_list.png` | `ef4b2e17` | original_01_list |
| `08_Reference/02_view.png` | `4619cea7` | original_02_view |
| `08_Reference/03_pdf.png` | `f059a39d` | original_03_pdf |
| `08_Reference/04_sign.png` | `b3e47ac7` | original_04_sign |
| `08_Reference/05_create_err.png` | `d7767d17` | original_05_create_err |
| `08_Reference/06_edit.png` | `76fe0c58` | original_06_edit |
| `08_Reference/07_bedate.png` | `6976d865` | original_07_bedate |
| `08_Reference/10. FM-PRO-10 จัดทำทะเบียนคุมข้อร้องเรียนและสรุปข้อร้องเรียบประจำเดือน.xlsx` | `28ea1093` | original_10_fm_pro_10 |
| `08_Reference/FORM_SPEC.check.json` | `9ee895ea` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `daecc730` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-002.html` | `4b677a78` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-002_v2.md` | `0d7353e2` | prebrief |
| `08_Reference/RUN_LOG.md` | `e45ce3d8` | run_log |
| `08_Reference/SAMPLE.pdf` | `375b4d95` | original_sample |
| `08_Reference/logo_from_xlsx.png` | `f6e9ffeb` | original_logo_from_xlsx |
| `08_Reference/page-1.png` | `ad4ebb0b` | original_page_1 |
| `08_Reference/reports/_SECTION_N.md` | `14681f16` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `76e75af4` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `41c0489d` | report_e2e |
