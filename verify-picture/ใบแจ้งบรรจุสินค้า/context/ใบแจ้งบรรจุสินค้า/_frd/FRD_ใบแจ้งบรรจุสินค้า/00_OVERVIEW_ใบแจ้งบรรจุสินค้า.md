# 00_OVERVIEW — F-TMP-003 ใบแจ้งบรรจุสินค้า (Product Requirement)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-003 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-003-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-003_v2 · FORM_SPEC FM-PRO-011 · DECISIONS.lock (19 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · e2e 21/21) |
| Module / Area | Sales (ผลิตภัณฑ์/ส่งเสริมการค้า → แจ้งฝ่ายผลิต) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง สถานะ·รอบ·กลุ่ม/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · หัว MEMORANDUM + รายการสินค้าไม่จำกัด) · Total/Period/MM/YY/เรื่อง คำนวณ · ดู 4 แท็บ · DOA dynamic 2 ขั้น · ไม่ผ่าน/ไม่อนุมัติ→กลับร่าง REV.+1 · ยกเลิก · แนบไฟล์ · PDF FM-PRO-011 Replica (2 หน้า) · เลข PKR · เตือน Item ซ้ำ/แถวไม่มีจำนวน · แจ้งผู้รับเมื่ออนุมัติครบ
### Out of Scope
วางแผน/สั่งผลิต/ตัดสต็อก (DEC-01/02) · ดึง All Stock จาก Inventory / forecast FM-PD-09 อัตโนมัติ · ทำซ้ำ · ประกาศ (DEC-11)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำ (จาก) | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| ผู้อนุมัติ | Approver | role-mgr-sales |
| ผู้รับบันทึก (เรียน · ฝ่ายผลิต) | Receiver (แจ้งเตือนเท่านั้น) | to_employee_id |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee F-EMP-001 (อ่าน — ผู้จัดทำ/ผู้รับ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (อ่าน — Item Code · ชื่อ · Pack Size) · ItemCategory (อ่าน — กลุ่มผลิตภัณฑ์) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type PKR · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (pkr_cancelled · pkr_issued) · ENG-DOC-STORE (approved_final) · วางแผนการผลิต (ประกาศ event `pkr.approved` — **ไม่ยิงรอบนี้** DEC-02) · Report area (อ่าน)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/pkr` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/packing-requirements` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/รายการสินค้า/จำนวน · Confidential(PII): ชื่อผู้จัดทำ/ผู้รับ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยืนยันกับ DOA กลาง · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY (Sales หรือ Production Planning) + รหัส feature จริงแทน F-TMP-003 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | All Stock จาก Inventory / ยอดต้องการจาก FM-PD-09 | ลูกค้า + Strike | – |
| OQ-06 | ผู้รับ (เรียน) เปิดดูใบในระบบได้ไหม | ลูกค้า | – |
| OQ-07 | ชุดค่า Status ครบไหม | ลูกค้า | – |
| OQ-08 | รหัส PKR · taxonomy class/function_code · เลข REQ จริง | Strike | ก่อน register |

## §0.9 Glossary
ใบแจ้งบรรจุ (Product Requirement) = บันทึกแจ้งความต้องการบรรจุ/ผลิตสินค้าล่วงหน้า 3 เดือนถึงฝ่ายผลิต · รอบ (Period) = เดือนแรก–เดือนที่ 3 · All Stock = ยอดคงเหลือ ณ วันที่ระบุ · REV. = ครั้งที่แก้ไข

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F01–F07 · F13–F16 (FORM_SPEC) | requirement_year · period_label · doc_date · to_person · from_person · subject · product_group · stock_as_of · req_month_1..3 | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องรายการ F08–F12 · F17–F22 | lines[].status/item_code/item_name/pack_size/stock_qty/qty_m1/qty_m2/qty_m3/qty_total/rev/remarks | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ลงนาม S1–S3 | ผู้จัดทำ · ผู้ตรวจสอบ · ผู้อนุมัติ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-11 | stories | 06 AC-01..AC-13 |
| BRD BR-01..15 · VR-01..07 · EC-01..11 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..19 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..05 | 01 §1.1 |
ไม่มี requirement หล่น
