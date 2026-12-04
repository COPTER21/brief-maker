# 00_OVERVIEW — F-TMP-005 Feasibility Product (Tissue)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-005 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-005-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-005_v2 · FORM_SPEC FM-PRO-02 · DECISIONS.lock (26 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Module / Area | Sales / Product Pricing (Feasibility) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04/06 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV ระดับช่องทาง) · สร้าง/แก้ร่าง (3 ขั้น · สินค้าไม่จำกัด · ช่องทางออนไลน์ไม่จำกัด) · คำนวณต้นทุน/Transfer Price/Net receive/Margin ทุกช่องทาง · เตือน Margin ติดลบ · ดู 4 แท็บ · DOA dynamic 2 ขั้น · ไม่ผ่าน/ไม่อนุมัติ→กลับร่าง · ยกเลิก · แนบไฟล์ · PDF FM-PRO-02 Replica (2 หน้า · ไม่พิมพ์ต้นทุน) · เลข FPT
### Out of Scope
อัปเดต Price List/Transfer Price/Product Master · ส่งต่อระบบอื่น (DEC-02) · ดึงต้นทุนจากบัญชีต้นทุน · Margin คันรถกระบะ (OQ-08) · ทำซ้ำ · ประกาศ (DEC-12)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้นำเสนอ | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| ผู้อนุมัติ | Approver | role-mgr-sales |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้นำเสนอ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (อ่าน — รหัส · แบรนด์ · ชื่อ · Category · UOM · สเปกค่าเริ่ม · OQ-06) · TaxConfig (vat_rate) · FeasibilityConfig (target_gp_pct · parcel_loss_pct · online_channels · gt_price_steps — ใหม่ OQ-04) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type FPT · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (fpt_cancelled) · ENG-DOC-STORE (approved_final) · Price List / ตั้งราคาช่องทาง (ประกาศ event `fpt.approved` — **ไม่ยิงรอบนี้** DEC-02)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/fpt` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/feasibilities` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07) · สูตรคำนวณชุดเดียว `print/fpt_calc.py` ↔ `calcP/calcC` (prototype)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/ราคาช่องทาง/Transfer Price ใหม่ · **Confidential (ต้นทุน)**: parent_roll_cost · cost_* · total_cost · tp_prev · tp_current · margin_current (ไม่พิมพ์ · ไม่ส่งออก) · Confidential(PII): ชื่อผู้นำเสนอ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT (12 ข้อ) | Strike | ก่อน UAT |
| OQ-03 | role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ + FeasibilityConfig ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-005 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ต้นทุนดึงจากบัญชีต้นทุนได้ไหม | ลูกค้า + ทีมบัญชี | – |
| OQ-06 | Product มี attribute สเปกกระดาษไหม | Strike | ก่อน dev |
| OQ-07 | รหัส FPT · taxonomy RPT/F01 · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | Margin คันรถกระบะ · ค่าขนส่ง WH-Cust. ต่อขั้น GT | ลูกค้า | – |

## §0.9 Glossary
Feasibility = ใบวิเคราะห์ต้นทุน–ราคา–Margin ของสินค้า · Transfer Price = ราคาโอนจากผู้ผลิต WPP (ปัจจุบัน/ใหม่ ตามวันมีผล) · LTP = ราคาขายส่ง · RSP = ราคาขายปลีกรวม VAT · Net receive = รายรับสุทธิหลังหักค่าช่องทาง · MT = Modern Trade · GT = General Trade · Yield = จำนวนลังต่อตันม้วนแม่

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F001–F006 | price_year · price_prev_year · tp_current_effective · tp_new_effective · license_calc_year · license_calc_date | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องสินค้า F007–F097 | products[] สเปก · ต้นทุน · Transfer Price · MT/GT | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องช่องทาง F098–F126 | channels[] | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| สูตร 55 | FORM_SPEC.formulas | 03 FN-01 · 05 BR-001..007 |
| ค่าคงที่ 6 | VAT · GP เป้าหมาย · สูญเสียพัสดุ · ค่าขนส่งออนไลน์ · ช่องทาง · ขั้นราคา GT | 03 FN-01 (อ่าน config) · 05 BR-004 |
| ข้อมูลขัดกัน 14 | anomalies → DEC-13..26 (VALID) | 05 §5.1/§5.4/§5.5 · 07 |
| ลงนาม S1–S3 | ผู้นำเสนอ · ผู้ตรวจสอบ · ผู้อนุมัติ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-11 | stories | 06 AC-01..AC-16 |
| BRD BR-01..19 · VR-01..06 · EC-01..12 | rules | 05 §5.1 / §5.4 / §5.5 (รหัส 3 หลัก) |
| DEC-01..26 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..05 | 01 §1.1 |
ไม่มี requirement หล่น
