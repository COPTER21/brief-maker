# 00_OVERVIEW — F-TMP-004 ใบแจ้งการผลิตสินค้า (Production Requirement Notice)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-004 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-004-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-004_v2 · FORM_SPEC FM-PRO-12 · DECISIONS.lock (17 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Module / Area | Sales / Supply Planning (แจ้งความต้องการผลิต) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04/06 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · รายการสินค้าไม่จำกัด) · เรื่อง/REV./หัวคอลัมน์เดือนอัตโนมัติ · คำนวณ Avg./Total/ยอดสั่งซื้อ · ดู 4 แท็บ · DOA dynamic 2 ขั้น · ไม่ผ่าน/ไม่อนุมัติ→กลับร่าง · ยกเลิก · แจ้งผู้รับเมื่ออนุมัติ · แนบไฟล์ · PDF FM-PRO-12 Replica (2 หน้า) · เลข PDR
### Out of Scope
สร้างใบสั่งผลิต/สั่งซื้อจริง · ตัด/จอง STOCK · ส่งต่อระบบวางแผนผลิต (DEC-02) · STOCK จาก Inventory อัตโนมัติ · นำเข้า Excel · ทำซ้ำ · ประกาศ (DEC-11)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำ | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| ผู้อนุมัติ | Approver | role-mgr-sales |
| ผู้รับ (เรียน) | Recipient (อ่านอย่างเดียว เมื่ออนุมัติแล้ว) | addressee |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้จัดทำ/ผู้รับ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (อ่าน — รหัส · ชื่อ · ขนาดบรรจุ · Pack) · Sales history (อ่าน — ยอดขายจริงรายเดือน · OQ-06) · ProductionNoticeConfig (avg_windows · horizon_months · default_producer) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type PDR · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (pdr_cancelled · pdr_issued_to_addressee) · ENG-DOC-STORE (approved_final) · ระบบวางแผนผลิต/จัดซื้อ (ประกาศ event `pdr.approved` — **ไม่ยิงรอบนี้** DEC-02)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/pdr` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/production-notices` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/ความต้องการ/ยอดเฉลี่ย · Confidential(PII): ชื่อผู้จัดทำ/ผู้รับ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY (Sales หรือ Production/Supply Planning) + รหัส feature จริงแทน F-TMP-004 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | STOCK จาก Inventory 4.0 (คลังไหน · เมื่อไร) | ลูกค้า + ทีม Inventory | – |
| OQ-06 | Product มี Pack Size แบบข้อความไหม · ยอดขายจริงรายเดือนอ่านจาก feature ไหน | Strike | ก่อน dev |
| OQ-07 | รหัส PDR · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | ยอดสั่งซื้อคิดจากเดือนที่ 1 (ต้นฉบับ) หรือ Total | ลูกค้า | – |

## §0.9 Glossary
ใบแจ้งการผลิต = เอกสารแจ้งความต้องการสินค้า 3 เดือนถึงผู้ผลิต · Period = ช่วงข้อมูลอ้างอิงยอดเฉลี่ย · TOTAL REQ. = ความต้องการรายเดือน · REV. = รอบแก้ไขของช่วงเดียวกัน · WPP = ผู้ผลิตค่าเริ่ม (config) · REQ-stock01 = ยอดสั่งซื้อ = ความต้องการเดือนแรก − STOCK

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F01–F07 (FORM_SPEC) | avg_period · addressee · requester · subject · req_start_month · revision_no · stock_as_of | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องรายการ F08–F22 | items[].item_code/item_name/pack_size/pack_qty/avg_p12m/avg_p9m/avg_p6m/avg_p3m/req_m1/req_m2/req_m3/req_total/stock_qty/order_qty/remarks | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| สูตร 7 | subject · avg ×4 · req_total · order_qty | 03 FN-01 · 05 BR-01..03 |
| ค่าคงที่ 3 | avg_windows · horizon_months · default_producer | 03 FN-01 (อ่าน config) · 05 BR-03/07 |
| ลงนาม S1–S3 | ผู้จัดทำ · ผู้ตรวจสอบ · ผู้อนุมัติ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-10 | stories | 06 AC-01..AC-14 |
| BRD BR-01..15 · VR-01..05 · EC-01..11 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..17 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..05 | 01 §1.1 |
ไม่มี requirement หล่น
