# F-TMP-009 DevPack — รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (REQ-TMP-009)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 0
- มติ 19 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 64 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0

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
| `07_Print` | แบบพิมพ์: template · data contract · PDF ทุกสถานะ · print-spec · print_config | 15 |
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 12 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-line-manager ไม่อยู่ใน DOA master (อยู่ในตาราง "ใช้งานจริงแต่ยังไม่อยู่ใน master") · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY + master พื้นที่ขาย + รหัส feature จริงแทน F-TMP-009 · พี่เบิร์ด · ก่อน dev
- OQ-05 · นำเข้าแผนความต้องการ/ยอดจริงจาก Excel/CSV · ลูกค้า · –
- OQ-06 · Product มี CTR · Status · Pack Size แบบข้อความไหม · ยอดจริงรายเดือนอ่านจากไหน · Strike · ก่อน dev
- OQ-07 · รหัส SPM · taxonomy class/function · เลข REQ จริง · Strike · ก่อน register
- OQ-08 · แบบพิมพ์ A4 แนวตั้งหลายหน้า หรือพิมพ์ทีละกลุ่ม CTR/แนวนอน · ลูกค้า · –
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-line-manager · วงเง
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "P12M / P9M / P6M / P3M" → SalesProductionReportConfig.a
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการสินค้า (1 แถว = 1 Item Code): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 103 แถวตามก
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส SPM
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `e4715fcc` | prototype |
| `02_BRD/BRD_F-TMP-009.docx` | `e38f828e` | brd_docx |
| `02_BRD/BRD_F-TMP-009.md` | `bf9c24e3` | brd |
| `03_FRD/FRD_F-TMP-009_Pack/00_OVERVIEW.md` | `7909595c` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/01_UI.md` | `0b756918` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/02_API.md` | `08f6a877` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/03_LOGIC.md` | `4cecef26` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/04_DB.md` | `c5b05018` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/05_RULES.md` | `a23aaf4a` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/06_TESTS.md` | `00d01558` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/07_LOCKED_DECISIONS.md` | `2ad48acb` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/INDEX.md` | `88c88292` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/_SECTION_N.md` | `f4847c57` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/DOA_BRIEF_F-TMP-009.md` | `19d8a6c5` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/DOCCFG_BRIEF_F-TMP-009.md` | `c5d46bba` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/MDOC_BRIEF_SPM.md` | `e25ec1a2` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/NTF_BRIEF_F-TMP-009.md` | `01522e32` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/SPM.doa.yaml` | `0833ef77` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/SPM.doccfg.yaml` | `ebc888f9` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/SPM.mdoc.yaml` | `acfa2844` | frd_pack |
| `03_FRD/FRD_F-TMP-009_Pack/declarations/SPM.ntf.yaml` | `586b2a18` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-009.md` | `4a7291aa` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `beb8895f` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `5f919a2f` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-009.md` | `19d8a6c5` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-009.md` | `c5d46bba` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_SPM.md` | `e25ec1a2` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-009.md` | `01522e32` | ntf_brief |
| `05_Governance/SPM.doa.yaml` | `0833ef77` | doa_yaml |
| `05_Governance/SPM.doccfg.yaml` | `ebc888f9` | doccfg_yaml |
| `05_Governance/SPM.mdoc.yaml` | `acfa2844` | mdoc_yaml |
| `05_Governance/SPM.ntf.yaml` | `586b2a18` | ntf_yaml |
| `05_Governance/decisions.yaml` | `99b2bc2e` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-009.md` | `488763c4` | qa_audit |
| `06_Test/cases.json` | `eeefa9a5` | cases_json |
| `06_Test/shot-spec.json` | `f1e8afe4` | shot_spec |
| `06_Test/testcase-F-TMP-009.html` | `2d914a82` | testcases_uat |
| `06_Test/testcases-F-TMP-009.md` | `b0201a78` | testcases_ai |
| `07_Print/approved-doa6steps.data.json` | `6d3d9b4d` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `a44341f9` | print_data_approved_data |
| `07_Print/draft.data.json` | `84ed940b` | print_data_draft_data |
| `07_Print/form.tpl.html` | `8ecc1a58` | print_template |
| `07_Print/long-24rows.data.json` | `433556ba` | print_data_long_24rows_data |
| `07_Print/print_config.json` | `0d859b40` | print_config |
| `07_Print/profile.json` | `9a25fab1` | print_profile |
| `07_Print/rejected.data.json` | `68c42cac` | print_data_rejected_data |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_approved-doa6steps.pdf` | `5ceded06` | print_pdf_approved_doa6steps |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_approved.pdf` | `f7df5c32` | print_pdf_approved |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_draft.pdf` | `9ad6ab20` | print_pdf_draft |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_long-24rows.pdf` | `26ea5d34` | print_pdf_long_24rows |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_print-spec.md` | `00a11d91` | print_spec |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_rejected.pdf` | `85b71efa` | print_pdf_rejected |
| `07_Print/รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_template.html` | `fd73d8ea` | print_extra_template |
| `08_Reference/7. FM-PRO-07 รายงานติดตามยอดขายและยอดการผลิต (รายเดือน).xlsx` | `6e17be6c` | original_7_fm_pro_07 |
| `08_Reference/FORM_SPEC.check.json` | `a7c637b2` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `c471e5be` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-009.html` | `0a608d31` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-009_v2.md` | `015aa5b3` | prebrief |
| `08_Reference/RUN_LOG.md` | `435e345b` | run_log |
| `08_Reference/SAMPLE.pdf` | `06c4083d` | original_sample |
| `08_Reference/logo_placeholder.png` | `a00870de` | original_logo_placeholder |
| `08_Reference/page-1.png` | `59250bbf` | original_page_1 |
| `08_Reference/reports/_SECTION_N.md` | `f4847c57` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `602baa6d` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `0621ee77` | report_e2e |
