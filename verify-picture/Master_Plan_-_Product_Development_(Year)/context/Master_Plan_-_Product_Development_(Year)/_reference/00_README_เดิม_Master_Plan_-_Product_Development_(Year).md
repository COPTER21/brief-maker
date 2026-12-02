# F-TMP-001 DevPack — Master Plan - Product Development (Year) (REQ-TMP-001)

> ชุดส่ง dev = **01_Prototype (หน้าจอจริง) + 03_FRD (ระบบ) + 04_UI_Brief (แผนที่โค้ด)** · ที่เหลือเป็นเอกสารประกอบ · ประกอบจาก FEATURE_MANIFEST.json (devpack-assembler)

**สถานะ:** ✅ READY — consistency BLOCK 0 · WARN 2
- มติ 21 ข้อ (AI-DEFAULT 14) · พร้อมเริ่มทำ
- test case AI 40 เคส
- ไม่มี report e2e_standard (html-generator v9.2 #111)
- frd_lint BLOCK 0

**ข้อที่ยังไม่ผ่าน / ต้องรู้:**
- WARN K3 — run_log: ไฟล์ถูกแก้หลังลงทะเบียน — รัน manifest_scan ใหม่
- WARN K9 — ไม่มี report e2e_standard (html-generator v9.2 #111)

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
| `06_Test` | test case AI + UAT ฉบับคน + QA audit | 4 |
| `07_Print` | แบบพิมพ์: template · data contract · PDF ทุกสถานะ · print-spec · print_config | 10 |
| `08_Reference` | PREBRIEF · FORM_SPEC · สรุปผลกระทบ · ต้นฉบับลูกค้า · report | 11 |

## เรื่องค้าง (ต้องปิดก่อน dev / deploy)
- OQ-01 · ตัวชี้วัด · BRD §1.3
- OQ-02 · ลูกค้ายืนยัน DEC-01..21 (AI-DEFAULT) ในใบลงนามก่อน UAT · ทั้งหมด
- OQ-03 · แบบพิมพ์ A4 แนวตั้ง 2 หน้า รวมสัปดาห์เป็นเดือน · 07_Print · DEC-05
- OQ-04 · ผูกรหัสงบกับ Budget Preparation (F115) · 04_DB budget_code
- OQ-05 · feature id/module จริง · "กรรมการผู้จัดการ" = role-ceo · DOA_BRIEF
- OQ-06 · admin_role ของฝ่ายผลิตภัณฑ์ (ไม่มีใน doa-roles-contract) · canSee/cancel
- DEC-01 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: อนุมัติแล้วไม่เปลี่ยนค่าในระบบ
- DEC-02 (G1) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง)
- DEC-03 (G2) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-ceo · วงเงิน: ไม่มี
- DEC-04 (G3) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ค่าคงที่อ่านจาก config: "57 สัปดาห์ (1-Dec-25 → 28-Dec-26)" → plan.timeline_star
- DEC-05 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: คอลัมน์สัปดาห์ (WK): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 57 แถวตามกระดาษ
- DEC-06 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: รายการผลิตภัณฑ์ในแผน (ลำดับ 1–N): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 1 แถวตามกระดา
- DEC-07 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ขั้นตอน Process ต่อผลิตภัณฑ์ (แถวย่อย + แถบเวลา): ไม่จำกัดจำนวนแถว · PDF อย่างน้
- DEC-08 (G4) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: งบประมาณต่อผลิตภัณฑ์: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 0 แถวตามกระดาษ
- DEC-09 (G5) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ)
- DEC-10 (G6) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณา
- DEC-11 (G7) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ 
- DEC-12 (G8) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด
- DEC-13 (G9) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ออกเลขเมื่อบันทึกครั้งแรก · รหัส MPD
- DEC-14 (G10) ใช้ค่าเสนอ — ยืนยันกับลูกค้า: ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV

## md5
| ไฟล์ | md5 | artifact |
|---|---|---|
| `01_Prototype/feature.html` | `6053ee73` | prototype |
| `02_BRD/BRD_F-TMP-001.docx` | `97a4e126` | brd_docx |
| `02_BRD/BRD_F-TMP-001.md` | `5af108a6` | brd |
| `03_FRD/FRD_F-TMP-001_Pack/00_OVERVIEW.md` | `282a7e1a` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/01_UI.md` | `1c8f72ce` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/02_API.md` | `b35ef4c7` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/03_LOGIC.md` | `c854bde6` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/04_DB.md` | `a100b49f` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/05_RULES.md` | `5fe259f7` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/06_TESTS.md` | `909399d9` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/07_LOCKED_DECISIONS.md` | `d81ef08f` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/INDEX.md` | `f6e4fc81` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/_SECTION_N.md` | `f0d780b7` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/DOA_BRIEF_F-TMP-001.md` | `f110ab5c` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/DOCCFG_BRIEF_F-TMP-001.md` | `d95caa59` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/MDOC_BRIEF_MPD.md` | `282409e5` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/MPD.doa.yaml` | `d1a943b6` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/MPD.doccfg.yaml` | `28aa5c55` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/MPD.mdoc.yaml` | `51c7a3fe` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/MPD.ntf.yaml` | `fa72e32c` | frd_pack |
| `03_FRD/FRD_F-TMP-001_Pack/declarations/NTF_BRIEF_F-TMP-001.md` | `fc33d570` | frd_pack |
| `04_UI_Brief/UI_BRIEF_F-TMP-001.md` | `01923db3` | ui_brief |
| `05_Governance/DECISIONS.lock.json` | `72437e38` | decisions_lock |
| `05_Governance/DECISIONS.lock.md` | `528e91e2` | decisions_md |
| `05_Governance/DOA_BRIEF_F-TMP-001.md` | `f110ab5c` | doa_brief |
| `05_Governance/DOCCFG_BRIEF_F-TMP-001.md` | `d95caa59` | doccfg_brief |
| `05_Governance/MDOC_BRIEF_MPD.md` | `282409e5` | mdoc_brief |
| `05_Governance/MPD.doa.yaml` | `d1a943b6` | doa_yaml |
| `05_Governance/MPD.doccfg.yaml` | `28aa5c55` | doccfg_yaml |
| `05_Governance/MPD.mdoc.yaml` | `51c7a3fe` | mdoc_yaml |
| `05_Governance/MPD.ntf.yaml` | `fa72e32c` | ntf_yaml |
| `05_Governance/NTF_BRIEF_F-TMP-001.md` | `fc33d570` | ntf_brief |
| `05_Governance/decisions.yaml` | `6d4e5257` | decisions_yaml |
| `06_Test/QA_AUDIT_F-TMP-001.md` | `6d498f27` | qa_audit |
| `06_Test/cases.json` | `8118868c` | cases_json |
| `06_Test/testcase-F-TMP-001.html` | `44f067f4` | testcases_uat |
| `06_Test/testcases-F-TMP-001.md` | `7828f657` | testcases_ai |
| `07_Print/MPD_print-spec.md` | `9d917ec4` | print_spec |
| `07_Print/MPD_template.html` | `b309a5e3` | print_extra_mpd_template |
| `07_Print/approved-doa6steps.data.json` | `63793a09` | print_data_approved_doa6steps_data |
| `07_Print/approved.data.json` | `ce913afe` | print_data_approved_data |
| `07_Print/draft.data.json` | `4b6c7612` | print_data_draft_data |
| `07_Print/form.tpl.html` | `d17cd2bc` | print_template |
| `07_Print/long-5products.data.json` | `631d1369` | print_data_long_5products_data |
| `07_Print/print_config.json` | `b262b498` | print_config |
| `07_Print/profile.json` | `38d02c94` | print_profile |
| `07_Print/rejected.data.json` | `6f2b8bbf` | print_data_rejected_data |
| `08_Reference/1. FM-PRO-01 Master Plan - Product Development (Year).xlsx` | `297d1be1` | original_1_fm_pro_01_master_plan_product_developm |
| `08_Reference/FORM_SPEC.check.json` | `e8a63d57` | form_spec_check |
| `08_Reference/FORM_SPEC.json` | `8ecf3852` | form_spec |
| `08_Reference/IMPACT_SUMMARY_REQ-TMP-001.html` | `caa8140f` | impact_summary |
| `08_Reference/PREBRIEF_REQ-TMP-001_v2.md` | `dbd6fc68` | prebrief |
| `08_Reference/RUN_LOG.md` | `3fc73422` | run_log |
| `08_Reference/SAMPLE.pdf` | `a2f23bf1` | original_sample |
| `08_Reference/page-1.png` | `e72a504c` | original_page_1 |
| `08_Reference/page-2.png` | `5da2c498` | original_page_2 |
| `08_Reference/page-3.png` | `c71de6ed` | original_page_3 |
| `08_Reference/reports/_SECTION_N.md` | `f0d780b7` | report_frd_lint |
