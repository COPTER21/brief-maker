# F-TMP-005 DevPack — Feasibility Product (Tissue) (REQ-TMP-005)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 26 ข้อ (AI-DEFAULT 12) · พร้อมเริ่มทำ
- test case AI 53 เคส
- e2e_standard 21/21
- frd_lint BLOCK 0
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.44

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.44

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
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT (12 ข้อ) · Strike · ก่อน UAT
- OQ-03 · role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ + FeasibilityConfig ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-005 · พี่เบิร์ด · ก่อน dev
- OQ-05 · ต้นทุนดึงจากบัญชีต้นทุนได้ไหม · ลูกค้า + ทีมบัญชี · –
- OQ-06 · Product มี attribute สเปกกระดาษไหม · Strike · ก่อน dev
- OQ-07 · รหัส FPT · taxonomy RPT/F01 · เลข REQ จริง · Strike · ก่อน register
- OQ-08 · Margin คันรถกระบะ · ค่าขนส่ง WH-Cust. ต่อขั้น GT · ลูกค้า · –
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "1.07 (÷1.07 ใน Net Ex-vat · Price EX-VAT)" → TaxConfig.
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT): ไม่จำกัดจำนวน
- DEC-06 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องทางขายออนไลน์ของสินค้า (ตาราง B): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 10 แถวตาม
- DEC-07 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-08 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-09 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-10 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-11 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส FPT
- DEC-12 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `5ffb33fa` | prototype |
| `02_BRD/BRD_F-TMP-005.docx` | `b6feedc1` | brd_docx |
| `02_BRD/BRD_F-TMP-005.md` | `fb0be488` | brd |
| `03_FRD/FRD_F-TMP-005_Pack/00_OVERVIEW.md` | `871549b9` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/01_UI.md` | `e2fd9035` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/02_API.md` | `cd440330` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/03_LOGIC.md` | `7d0bd3a7` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/04_DB.md` | `20c1dbe2` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/05_RULES.md` | `750c731a` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/06_TESTS.md` | `9293e73f` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/07_LOCKED_DECISIONS.md` | `aea6e59e` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/INDEX.md` | `df845ba5` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/_SECTION_N.md` | `eba35273` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/DOA_BRIEF_F-TMP-005.md` | `c89ea5dd` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/DOCCFG_BRIEF_F-TMP-005.md` | `26f02158` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/FPT.doa.yaml` | `d40595d3` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/FPT.doccfg.yaml` | `a53a90ca` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/FPT.mdoc.yaml` | `82fc4620` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/FPT.ntf.yaml` | `701b86df` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/MDOC_BRIEF_FPT.md` | `a91c19f6` | frd_pack |
| `03_FRD/FRD_F-TMP-005_Pack/declarations/NTF_BRIEF_F-TMP-005.md` | `c3c60eb4` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-005.md` | `38acfa44` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `b565dc11` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `28f5e940` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-005.md` | `c89ea5dd` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-005.md` | `26f02158` | doccfg_brief |
| `05_Governance/FPT.doa.yaml` | `d40595d3` | doa_yaml |
| `05_Governance/FPT.doccfg.yaml` | `a53a90ca` | doccfg_yaml |
| `05_Governance/FPT.mdoc.yaml` | `82fc4620` | mdoc_yaml |
| `05_Governance/FPT.ntf.yaml` | `701b86df` | ntf_yaml |
| `05_Governance/MDOC_BRIEF_FPT.md` | `a91c19f6` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-005.md` | `c3c60eb4` | ntf_brief |
| `05_Governance/decisions.yaml` | `f8da9741` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-005.md` | `d93aa8d6` | qa_audit |
| `06_Test/cases.json` | `c8da2bea` | cases_json |
| `06_Test/shot-spec.json` | `94e5fcc7` | shot_spec |
| `06_Test/testcase-F-TMP-005.html` | `5307262f` | testcases_uat |
| `06_Test/testcases-F-TMP-005.md` | `dd1508b4` | testcases_ai |
| `07_Print/Feasibility_Product_Tissue_approved-doa6steps.pdf` | `9059df62` | print_pdf_feasibility_product_tissue_approved_doa6 |
| `07_Print/Feasibility_Product_Tissue_approved.pdf` | `de5068bf` | print_pdf_feasibility_product_tissue_approved |
| `07_Print/Feasibility_Product_Tissue_draft.pdf` | `dbbb128a` | print_pdf_feasibility_product_tissue_draft |
| `07_Print/Feasibility_Product_Tissue_long-17rows.pdf` | `5e780e72` | print_pdf_feasibility_product_tissue_long_17rows |
| `07_Print/Feasibility_Product_Tissue_print-spec.md` | `40c74e4a` | print_spec |
| `07_Print/Feasibility_Product_Tissue_rejected.pdf` | `fe0f4512` | print_pdf_feasibility_product_tissue_rejected |
| `07_Print/Feasibility_Product_Tissue_template.html` | `4b1cc3f4` | print_extra_feasibility_product_tissue_template |
| `07_Print/_states_sheet.png` | `31669d27` | print_image_states_sheet |
| `07_Print/approved-doa6steps.data.json` | `fc62a5de` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `96054fdf` | print_data_approved_data |
| `07_Print/compare.json` | `66f97558` | report_compare |
| `07_Print/compare_side.png` | `22663006` | print_image_compare_side |
| `07_Print/draft.data.json` | `5e98374f` | print_data_draft_data |
| `07_Print/form.tpl.html` | `aea95298` | print_template |
| `07_Print/long-17rows.data.json` | `8d39bb26` | print_data_long_17rows_data |
| `07_Print/print_config.json` | `faf62c2e` | print_config |
| `07_Print/profile.json` | `ad8e7d60` | print_profile |
| `07_Print/rejected.data.json` | `1faafadd` | print_data_rejected_data |
| `08_Reference/01_list.png` | `9d7a2aec` | original_01_list |
| `08_Reference/02_view.png` | `10fcc826` | original_02_view |
| `08_Reference/03_pdf.png` | `449bc39c` | original_03_pdf |
| `08_Reference/04_wizard.png` | `0b3ec830` | original_04_wizard |
| `08_Reference/05_review.png` | `c2d52ebe` | original_05_review |
| `08_Reference/2. FM-PRO-02 Feasibility Product (Tissue).xlsx` | `e3dbf22a` | original_2_fm_pro_02_feasibility_product_tissue |
| `08_Reference/FORM_SPEC.check.json` | `85bef54b` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `6a930429` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-005.html` | `7c4eb15d` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-005_v2.md` | `60a61cf1` | prebrief |
| `08_Reference/RUN_LOG.md` | `f265693e` | run_log |
| `08_Reference/SAMPLE.pdf` | `d2462a18` | original_sample |
| `08_Reference/logo_from_xlsx.png` | `b5cf272b` | original_logo_from_xlsx |
| `08_Reference/page-1.png` | `a67c56e2` | original_page_1 |
| `08_Reference/page-2.png` | `0a307ed6` | original_page_2 |
| `08_Reference/page-3.png` | `4fdb6753` | original_page_3 |
| `08_Reference/reports/_SECTION_N.md` | `eba35273` | report_frd_lint |
| `08_Reference/reports/anchors.json` | `cb411a80` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `1cefddc8` | report_e2e |
