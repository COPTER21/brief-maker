# 00_OVERVIEW — F-TMP-008 แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-008 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-008-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-008_v2 · FORM_SPEC FM-PRO-05 · DECISIONS.lock (18 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · e2e 21/21) |
| Module / Area | Sales (ผลิตภัณฑ์/ส่งเสริมการค้า → ประเมินโรงงานก่อนผลิตสินค้าใหม่) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง สถานะ·ผลการประเมิน·สินค้า·Supplier/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · หัวเรื่อง + ให้คะแนน 6 หมวด 26 ข้อ) · คะแนนรวม/ผลการประเมิน คำนวณ · ดู 4 แท็บ · DOA dynamic 1 ขั้น · ไม่อนุมัติ→กลับร่าง · ยกเลิก · แนบไฟล์ · PDF FM-PRO-05 Replica (2 หน้า) · เลข FRA · เตือนข้อคะแนนต่ำไม่มีหมายเหตุ · แจ้งเจ้าของเมื่อผลไม่ใช่ "ผ่าน"
### Out of Scope
อนุญาต/หยุดผลิตอัตโนมัติ · ติดตามแก้ไขข้อบกพร่อง (DEC-01/02) · หน้าตั้งค่าแม่แบบ (OQ-05) · ทำซ้ำ · ประกาศ (DEC-11)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้ประเมิน (ผู้ตรวจ) | Maker | owner |
| ผู้อนุมัติ | Approver | role-mgr-sales |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee F-EMP-001 (ผู้ตรวจ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (ชื่อ · รหัสสินค้า) · Vendor master (Supplier/OEM) · FactoryReadinessTemplate (config หมวด/ข้อ/คะแนนเต็ม/grade_bands) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type FRA · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (fra_cancelled · fra_result_attention) · ENG-DOC-STORE (approved_final) · ติดตามแก้ไข/อนุญาตผลิต (ประกาศ event `fra.approved` — **ไม่ยิงรอบนี้** DEC-02) · Report area (อ่าน)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/fra` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/factory-readiness-assessments` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/คะแนน/ผลการประเมิน · Confidential(PII): ชื่อผู้ตรวจ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-mgr-sales แทนผู้อนุมัติของฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-008 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | หน้าตั้งค่าแม่แบบรายการตรวจ/เกณฑ์ผล | ลูกค้า + Strike | – |
| OQ-06 | ขั้นตอนติดตามแก้ไขหลังผลไม่ผ่าน/มีเงื่อนไข | ลูกค้า | – |
| OQ-07 | ชื่อบริษัทในข้อความข้อ 2.1 | ลูกค้า | – |
| OQ-08 | รหัส FRA · taxonomy class/function_code · เลข REQ จริง | Strike | ก่อน register |

## §0.9 Glossary
แบบประเมินความพร้อมโรงงาน = บันทึกตรวจความพร้อม Supplier/OEM ก่อนผลิตสินค้าใหม่ 6 หมวด 26 ข้อ รวม 100 คะแนน · คะแนนเต็ม = เพดานคะแนนของข้อ (5 หรือ 2) · ผลการประเมิน = ผ่าน / ผ่านแบบมีเงื่อนไข / ไม่ผ่าน ตามคะแนนรวม

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F01–F06 (FORM_SPEC) | product · product_code · supplier · location · inspect_date · inspector | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องรายการ F07–F12 | section · item_no · item_text · max_score · score · remark | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องคำนวณ F13–F14 | total_score · result | 03 FN-10 · 04 §4.2 |
| ลงนาม S1–S2 | ผู้ประเมิน · ผู้อนุมัติ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-12 | stories | 06 AC-01..AC-13 |
| BRD BR-01..15 · VR-01..07 · EC-01..11 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..18 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/03/04/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..05 | 01 §1.1 |
ไม่มี requirement หล่น
