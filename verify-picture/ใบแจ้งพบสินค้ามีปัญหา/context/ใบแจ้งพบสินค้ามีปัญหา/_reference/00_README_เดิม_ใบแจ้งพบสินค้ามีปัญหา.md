# F-TMP-011 DevPack — ใบแจ้งพบสินค้ามีปัญหา (REQ-TMP-011)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 18 ข้อ (AI-DEFAULT 11) · พร้อมเริ่มทำ
- test case AI 42 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.487

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.487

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
| `07_Print` | แบบพิมพ์: template · data contract · PDF ทุกสถานะ · print-spec · print_config | 20 |
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 19 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role "Assistant Marketing Product & Trade Manager" ไม่อยู่ใน doa-roles-contract · role-mgr-sales แทนได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY (CRM) + รหัส feature จริงแทน F-TMP-011 + เชื่อม F-TMP-002 · พี่เบิร์ด · ก่อน dev
- OQ-05 · ผู้ใช้ฝ่ายผลิตผูกกับ department/role ใด · Strike + พี่เบิร์ด · ก่อน wire
- OQ-06 · SLA นับจากวันที่อนุมัติหรือวันที่รับแจ้ง · ลูกค้า · –
- OQ-07 · อายุเก็บข้อมูลส่วนบุคคลของผู้แจ้ง · ลูกค้า + Policy Center · ก่อน go-live
- OQ-08 · รหัส PPN · taxonomy function_code · เลข REQ จริง · Strike · ก่อน register
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-mgr-sales · วงเงิน:
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "ดำเนินการแล้วเสร็จภายในระยะเวลา 3 วันทำการ" → ProblemNo
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการซ้ำ: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย None แถวตามกระดาษ
- DEC-06 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-07 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-08 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-09 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-10 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส PPN
- DEC-11 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `3f57321c` | prototype |
| `02_BRD/BRD_F-TMP-011.docx` | `a6f21a99` | brd_docx |
| `02_BRD/BRD_F-TMP-011.md` | `0741d9ea` | brd |
| `03_FRD/FRD_F-TMP-011_Pack/00_OVERVIEW.md` | `146b7055` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/01_UI.md` | `8b930146` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/02_API.md` | `18b255fa` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/03_LOGIC.md` | `eb0180c9` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/04_DB.md` | `30f9edca` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/05_RULES.md` | `f96ed5c4` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/06_TESTS.md` | `05fb299c` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/07_LOCKED_DECISIONS.md` | `5788277c` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/INDEX.md` | `3eadcfcf` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/_SECTION_N.md` | `e564e857` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/DOA_BRIEF_F-TMP-011.md` | `eabd455b` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/DOCCFG_BRIEF_F-TMP-011.md` | `ea3345b4` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/MDOC_BRIEF_PPN.md` | `deb393f1` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/NTF_BRIEF_F-TMP-011.md` | `9baac900` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/PPN.doa.yaml` | `d4f83e27` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/PPN.doccfg.yaml` | `7834a4d6` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/PPN.mdoc.yaml` | `809386b9` | frd_pack |
| `03_FRD/FRD_F-TMP-011_Pack/declarations/PPN.ntf.yaml` | `0c2321cb` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-011.md` | `956423be` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `709799f0` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `54bb1dc0` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-011.md` | `eabd455b` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-011.md` | `ea3345b4` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_PPN.md` | `deb393f1` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-011.md` | `9baac900` | ntf_brief |
| `05_Governance/PPN.doa.yaml` | `d4f83e27` | doa_yaml |
| `05_Governance/PPN.doccfg.yaml` | `7834a4d6` | doccfg_yaml |
| `05_Governance/PPN.mdoc.yaml` | `809386b9` | mdoc_yaml |
| `05_Governance/PPN.ntf.yaml` | `0c2321cb` | ntf_yaml |
| `05_Governance/decisions.yaml` | `04cbe396` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-011.md` | `e2a9ed2c` | qa_audit |
| `06_Test/cases.json` | `5e3ddf48` | cases_json |
| `06_Test/shot-spec.json` | `f9dbeb8b` | shot_spec |
| `06_Test/testcase-F-TMP-011.html` | `21416ced` | testcases_uat |
| `06_Test/testcases-F-TMP-011.md` | `b075a94b` | testcases_ai |
| `07_Print/_states_sheet.png` | `000fd220` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `b710dd8e` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `16daa3b1` | print_data_approved_data |
| `07_Print/awaiting-production.data.json` | `2772dd3b` | print_data_awaiting_production_data |
| `07_Print/compare.json` | `0f2800c6` | report_compare |
| `07_Print/compare_side.png` | `d839b962` | print_image_compare_side |
| `07_Print/draft.data.json` | `432d21d2` | print_data_draft_data |
| `07_Print/form.tpl.html` | `81e3ed6e` | print_template |
| `07_Print/long-text-4images.data.json` | `ff66ca0f` | print_data_long_text_4images_data |
| `07_Print/print_config.json` | `9cc93d14` | print_config |
| `07_Print/profile.json` | `75b23eee` | print_profile |
| `07_Print/rejected.data.json` | `beb4ac43` | print_data_rejected_data |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_approved-doa6steps.pdf` | `2243fd0d` | print_pdf_approved_doa6steps |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_approved.pdf` | `ec01e16f` | print_pdf_approved |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_awaiting-production.pdf` | `3fa39818` | print_pdf_awaiting_production |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_draft.pdf` | `5b536300` | print_pdf_draft |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_long-text-4images.pdf` | `11c16839` | print_pdf_long_text_4images |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_print-spec.md` | `f373b2bf` | print_spec |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_rejected.pdf` | `2874a63c` | print_pdf_rejected |
| `07_Print/ใบแจ้งพบสินค้ามีปัญหา_template.html` | `33cef6e6` | print_extra_template |
| `08_Reference/01_list_owner.png` | `be061dbe` | original_01_list_owner |
| `08_Reference/02_wizard1.png` | `282c2d60` | original_02_wizard1 |
| `08_Reference/05_view_prod.png` | `9118306d` | original_05_view_prod |
| `08_Reference/06_analyze.png` | `68b16075` | original_06_analyze |
| `08_Reference/07_pdf.png` | `c16c19cc` | original_07_pdf |
| `08_Reference/9. FM-PRO-09 ใบแจ้งพบสินค้ามีปัญหา.docx` | `7c5f1c48` | original_9_fm_pro_09 |
| `08_Reference/FORM_SPEC.check.json` | `baf072b5` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `77d595a4` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-011.html` | `34cbdee2` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-011_v2.md` | `0bdf4871` | prebrief |
| `08_Reference/RUN_LOG.md` | `03770d44` | run_log |
| `08_Reference/SAMPLE.pdf` | `61ccd367` | original_sample |
| `08_Reference/logo_credence.png` | `29297367` | original_logo_credence |
| `08_Reference/page-1.png` | `d7ce4ce8` | original_page_1 |
| `08_Reference/page-2.png` | `4cc8a561` | original_page_2 |
| `08_Reference/page-3.png` | `75d05fdc` | original_page_3 |
| `08_Reference/reports/_SECTION_N.md` | `e564e857` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `105ac7df` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `eed6f23a` | report_e2e |
