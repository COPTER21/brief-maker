# F-TMP-008 DevPack — แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่ (REQ-TMP-008)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 2
- มติ 18 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 60 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.311

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K4 — microcopy ใน FRD 06 ที่ไม่พบใน prototype 1/16: ['ให้คะแนนไม่ครบหรือไม่ถูกต้อง n ข้อ']
- WARN K9 — เทียบต้นฉบับ WARN 0.311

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
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 13 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-mgr-sales แทนผู้อนุมัติของฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-008 · พี่เบิร์ด · ก่อน dev
- OQ-05 · หน้าตั้งค่าแม่แบบรายการตรวจ/เกณฑ์ผล · ลูกค้า + Strike · –
- OQ-06 · ขั้นตอนติดตามแก้ไขหลังผลไม่ผ่าน/มีเงื่อนไข · ลูกค้า · –
- OQ-07 · ชื่อบริษัทในข้อความข้อ 2.1 · ลูกค้า · –
- OQ-08 · รหัส FRA · taxonomy class/function_code · เลข REQ จริง · Strike · ก่อน register
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-mgr-sales · วงเงิน:
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "คะแนนเต็มต่อข้อ 5 / 2 และเลขหมวด (20)(10)(20)(15)(25)(1
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการตรวจ (หมวด 1–6 รวม 26 ข้อ): สูงสุด 26 แถว · PDF อย่างน้อย 26 แถวตามกระดาษ
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส FRA
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `230047da` | prototype |
| `02_BRD/BRD_F-TMP-008.docx` | `38a7b349` | brd_docx |
| `02_BRD/BRD_F-TMP-008.md` | `e523953a` | brd |
| `03_FRD/FRD_F-TMP-008_Pack/00_OVERVIEW.md` | `80a843a2` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/01_UI.md` | `6685b444` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/02_API.md` | `a94dac3d` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/03_LOGIC.md` | `51e4a0c7` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/04_DB.md` | `3c2612f6` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/05_RULES.md` | `fd33d515` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/06_TESTS.md` | `515d4cfe` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/07_LOCKED_DECISIONS.md` | `a76c33f8` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/INDEX.md` | `5f5465b6` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/_SECTION_N.md` | `8b7ce6ec` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/DOA_BRIEF_F-TMP-008.md` | `4571db4a` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/DOCCFG_BRIEF_F-TMP-008.md` | `de367cdb` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/FRA.doa.yaml` | `450083cc` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/FRA.doccfg.yaml` | `6a9b03e8` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/FRA.mdoc.yaml` | `13f72385` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/FRA.ntf.yaml` | `ab9cd56b` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/MDOC_BRIEF_FRA.md` | `6e2803a9` | frd_pack |
| `03_FRD/FRD_F-TMP-008_Pack/declarations/NTF_BRIEF_F-TMP-008.md` | `c1e69c10` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-008.md` | `0d945770` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `a1efd79d` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `817bc610` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-008.md` | `4571db4a` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-008.md` | `de367cdb` | doccfg_brief |
| `05_Governance/FRA.doa.yaml` | `450083cc` | doa_yaml |
| `05_Governance/FRA.doccfg.yaml` | `6a9b03e8` | doccfg_yaml |
| `05_Governance/FRA.mdoc.yaml` | `13f72385` | mdoc_yaml |
| `05_Governance/FRA.ntf.yaml` | `ab9cd56b` | ntf_yaml |
| `05_Governance/MDOC_BRIEF_FRA.md` | `6e2803a9` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-008.md` | `c1e69c10` | ntf_brief |
| `05_Governance/decisions.yaml` | `15edf0fc` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-008.md` | `e3fa2653` | qa_audit |
| `06_Test/cases.json` | `551a79da` | cases_json |
| `06_Test/shot-spec.json` | `de1470bd` | shot_spec |
| `06_Test/testcase-F-TMP-008.html` | `e01a1fd6` | testcases_uat |
| `06_Test/testcases-F-TMP-008.md` | `30b0eedb` | testcases_ai |
| `07_Print/_states_sheet.png` | `44bd5479` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `a475a2b8` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `34d97b76` | print_data_approved_data |
| `07_Print/compare.json` | `7c36a743` | report_compare |
| `07_Print/compare_side.png` | `99483be3` | print_image_compare_side |
| `07_Print/draft.data.json` | `b360f784` | print_data_draft_data |
| `07_Print/form.tpl.html` | `1633fb7e` | print_template |
| `07_Print/long-remarks.data.json` | `5ac45ae3` | print_data_long_remarks_data |
| `07_Print/print_config.json` | `c8516a2e` | print_config |
| `07_Print/profile.json` | `b84ca7a8` | print_profile |
| `07_Print/rejected.data.json` | `3eb0729f` | print_data_rejected_data |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_approved-doa6steps.pdf` | `ee9c7cc2` | print_pdf_approved_doa6steps |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_approved.pdf` | `af611847` | print_pdf_approved |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_draft.pdf` | `27f6bb62` | print_pdf_draft |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_long-remarks.pdf` | `c3c72a60` | print_pdf_long_remarks |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_print-spec.md` | `f78ca72a` | print_spec |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_rejected.pdf` | `488e7d3c` | print_pdf_rejected |
| `07_Print/แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่_template.html` | `2825815e` | print_extra_template |
| `08_Reference/5. FM-PRO-05  แบบประเมินความพร้อมโรงงานก่อนผลิตสินค้าใหม่.xlsx` | `80e28734` | original_5_fm_pro_05 |
| `08_Reference/FORM_SPEC.check.json` | `583c788d` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `ca51a454` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-008.html` | `c93e4645` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-008_v2.md` | `c7e1df73` | prebrief |
| `08_Reference/RUN_LOG.md` | `b63ef5c3` | run_log |
| `08_Reference/SAMPLE.pdf` | `f0adf66e` | original_sample |
| `08_Reference/logo_from_xlsx.png` | `a70c1245` | original_logo_from_xlsx |
| `08_Reference/page-1.png` | `bd8d5a5d` | original_page_1 |
| `08_Reference/page-2.png` | `4fdab431` | original_page_2 |
| `08_Reference/reports/_SECTION_N.md` | `8b7ce6ec` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `ad026a97` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `1083e443` | report_e2e |
