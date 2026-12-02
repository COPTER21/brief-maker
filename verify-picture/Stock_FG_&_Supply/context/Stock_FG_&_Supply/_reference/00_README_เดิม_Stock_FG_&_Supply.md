# F-TMP-010 DevPack — Stock FG & Supply (REQ-TMP-010)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 1
- มติ 20 ข้อ (AI-DEFAULT 12) · พร้อมเริ่มทำ
- test case AI 67 เคส
- e2e_standard 21/21
- anchor ที่ไม่พบบนจอ 0
- เทียบต้นฉบับ WARN 0.391

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K9 — เทียบต้นฉบับ WARN 0.391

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
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 21 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · ลูกค้า · –
- OQ-02 · ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT · Strike · ก่อน UAT
- OQ-03 · role-line-manager ไม่อยู่ใน DOA master · admin_role ของหน่วยงาน · owner role role-mgr-sales ตรวจกับ doa-roles-contract · Strike + พี่เบิร์ด · ก่อน wire
- OQ-04 · วาง feature ใหม่ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-010 · พี่เบิร์ด · ก่อน dev
- OQ-05 · นำเข้าสต็อก/ความต้องการ/AVG.Sale · เสนอ Requirement แถววัสดุจาก BOM · ลูกค้า · –
- OQ-06 · Product มี CTR · Sub-CTR · Type · Pack Size · น้ำหนักกระสอบ ไหม · Stock WH 01 / WPP-RP อ่านจากไหน · Strike · ก่อน dev
- OQ-07 · รหัส SFG · taxonomy class/function · เลข REQ จริง · Strike · ก่อน register
- OQ-08 · แบบพิมพ์ A4 แนวตั้งหลายหน้า หรือแนวนอนตามต้นฉบับ · ลูกค้า · –
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-line-manager · วงเง
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "< 2.5 (เดือน)" → StockSupplyConfig.cover_threshold_mont
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการสินค้า/วัสดุ (1 แถว = 1 Item Code): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 111 แ
- DEC-06 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: วัตถุดิบน้ำตาล (กระสอบ): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 9 แถวตามกระดาษ
- DEC-07 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-08 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-09 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-10 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-11 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส SFG
- DEC-12 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `149d6415` | prototype |
| `02_BRD/BRD_F-TMP-010.docx` | `b59bd5a1` | brd_docx |
| `02_BRD/BRD_F-TMP-010.md` | `9d2efb15` | brd |
| `03_FRD/FRD_F-TMP-010_Pack/00_OVERVIEW.md` | `1e62ae5f` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/01_UI.md` | `97f94b50` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/02_API.md` | `b3eedff4` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/03_LOGIC.md` | `d1a6adac` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/04_DB.md` | `c7e1484f` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/05_RULES.md` | `b495d9bb` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/06_TESTS.md` | `97cdadc0` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/07_LOCKED_DECISIONS.md` | `d9ed58f9` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/INDEX.md` | `a479e4eb` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/_SECTION_N.md` | `df54a459` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/DOA_BRIEF_F-TMP-010.md` | `dabf29d3` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/DOCCFG_BRIEF_F-TMP-010.md` | `25c4597d` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/MDOC_BRIEF_SFG.md` | `102ebcd3` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/NTF_BRIEF_F-TMP-010.md` | `3e736f4c` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/SFG.doa.yaml` | `3879aa97` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/SFG.doccfg.yaml` | `d439deba` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/SFG.mdoc.yaml` | `948ddabf` | frd_pack |
| `03_FRD/FRD_F-TMP-010_Pack/declarations/SFG.ntf.yaml` | `7f8068eb` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-010.md` | `9773efa1` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `56db89d4` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `33651d11` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-010.md` | `dabf29d3` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-010.md` | `25c4597d` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_SFG.md` | `102ebcd3` | mdoc_brief |
| `05_Governance/NTF_BRIEF_F-TMP-010.md` | `3e736f4c` | ntf_brief |
| `05_Governance/SFG.doa.yaml` | `3879aa97` | doa_yaml |
| `05_Governance/SFG.doccfg.yaml` | `d439deba` | doccfg_yaml |
| `05_Governance/SFG.mdoc.yaml` | `948ddabf` | mdoc_yaml |
| `05_Governance/SFG.ntf.yaml` | `7f8068eb` | ntf_yaml |
| `05_Governance/decisions.yaml` | `d2315fbc` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-010.md` | `160fa907` | qa_audit |
| `06_Test/cases.json` | `85b5d288` | cases_json |
| `06_Test/shot-spec.json` | `25982e85` | shot_spec |
| `06_Test/testcase-F-TMP-010.html` | `479eeb33` | testcases_uat |
| `06_Test/testcases-F-TMP-010.md` | `cf2623f8` | testcases_ai |
| `07_Print/Stock_FG_&_Supply_approved-doa6steps.pdf` | `b1bf1c33` | print_pdf_stock_fg_supply_approved_doa6steps |
| `07_Print/Stock_FG_&_Supply_approved.pdf` | `64fbe8cb` | print_pdf_stock_fg_supply_approved |
| `07_Print/Stock_FG_&_Supply_draft.pdf` | `38a1861e` | print_pdf_stock_fg_supply_draft |
| `07_Print/Stock_FG_&_Supply_long-22rows.pdf` | `80cad377` | print_pdf_stock_fg_supply_long_22rows |
| `07_Print/Stock_FG_&_Supply_print-spec.md` | `6ec3dbde` | print_spec |
| `07_Print/Stock_FG_&_Supply_rejected.pdf` | `f3578d55` | print_pdf_stock_fg_supply_rejected |
| `07_Print/Stock_FG_&_Supply_template.html` | `50f153aa` | print_extra_stock_fg_supply_template |
| `07_Print/approved-doa6steps.data.json` | `b33aded3` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `1a9455f2` | print_data_approved_data |
| `07_Print/compare.json` | `a9adcd51` | report_compare |
| `07_Print/compare_overlay.png` | `b96e88d9` | print_image_compare_overlay |
| `07_Print/compare_side.png` | `b90de059` | print_image_compare_side |
| `07_Print/draft.data.json` | `e71aa089` | print_data_draft_data |
| `07_Print/form.tpl.html` | `06600cfa` | print_template |
| `07_Print/long-22rows.data.json` | `f110f020` | print_data_long_22rows_data |
| `07_Print/print_config.json` | `7d938fac` | print_config |
| `07_Print/profile.json` | `337d41e1` | print_profile |
| `07_Print/rejected.data.json` | `d7ef48bb` | print_data_rejected_data |
| `08_Reference/8. FM-PRO-08 Stock FG & Supply.xlsx` | `4b170343` | original_8_fm_pro_08_stock_fg_supply |
| `08_Reference/FORM.xlsx` | `7dcda7e2` | original_form |
| `08_Reference/FORM_SPEC.check.json` | `d6406fe3` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `9f2117a5` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-010.html` | `3512dab8` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-010_v2.md` | `e5935cc0` | prebrief |
| `08_Reference/RUN_LOG.md` | `51649ef0` | run_log |
| `08_Reference/SAMPLE.pdf` | `e00be96a` | original_sample |
| `08_Reference/logo_placeholder.png` | `a00870de` | original_logo_placeholder |
| `08_Reference/page-1.png` | `acddb916` | original_page_1 |
| `08_Reference/page-2.png` | `0e5743f6` | original_page_2 |
| `08_Reference/page-3.png` | `103ba0bc` | original_page_3 |
| `08_Reference/reports/anchors.json` | `bb989d36` | report_anchors |
| `08_Reference/reports/e2e_report.json` | `0621ee77` | report_e2e |
| `08_Reference/v_detail.png` | `deb21a2e` | original_v_detail |
| `08_Reference/v_list.png` | `64e3fb93` | original_v_list |
| `08_Reference/v_pdf.png` | `f49454b9` | original_v_pdf |
| `08_Reference/v_sign.png` | `040cfc3e` | original_v_sign |
| `08_Reference/v_wiz1.png` | `23fc00be` | original_v_wiz1 |
| `08_Reference/w3.png` | `899f669d` | original_w3 |
| `08_Reference/w_after_next.png` | `962479b0` | original_w_after_next |
