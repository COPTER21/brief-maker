# 00_OVERVIEW — F-TMP-002 สรุปรายงานสินค้ามีปัญหา (Product Complaint Summary)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-002 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-002-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-002_v2 · FORM_SPEC FM-PRO-010 · DECISIONS.lock (16 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Module / Area | Sales / CRM (ข้อร้องเรียนลูกค้า) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · รายการข้อร้องเรียนไม่จำกัด) · ดู 4 แท็บ · DOA dynamic 2 ขั้น · ไม่ผ่าน/ไม่อนุมัติ→กลับร่าง · ยกเลิก · แนบไฟล์ · PDF FM-PRO-010 Replica (2 หน้า) · เลข PCR · เตือนเดือนซ้ำ/วันที่ย้อน
### Out of Scope
ระบบรับเรื่องร้องเรียนรายใบ / เอกสารเคลม · ส่งต่อ QC/Sales Return/CN (DEC-02) · ทำซ้ำ · ประกาศ (DEC-11) · dashboard

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำ | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| ผู้อนุมัติ | Approver | role-mgr-sales |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้จัดทำ/ตำแหน่ง/หน่วยงาน) · OrgUnit (Organization/Department · อ่าน) · Product F-PRODUCT-MASTER-001 (อ่าน) · Customer (sales-module · อ่าน) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type PCR · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (pcr_cancelled) · ENG-DOC-STORE (approved_final) · QC/Sales Return (ประกาศ event `pcr.approved` — **ไม่ยิงรอบนี้** DEC-02) · Report area (อ่าน)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/pcr` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/product-complaint-summaries` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/ข้อร้องเรียน · Confidential(PII): ชื่อ/ที่อยู่ลูกค้า snapshot · ชื่อผู้จัดทำ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-line-manager ไม่อยู่ใน DOA master · role-mgr-sales แทนผู้จัดการฝ่ายผลิตภัณฑ์ฯ ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY (CRM หรือ Sales) + รหัส feature จริงแทน F-TMP-002 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ชุดค่าสถานะข้อร้องเรียน | ลูกค้า | – |
| OQ-06 | เดือนไม่มีข้อร้องเรียนต้องออกเอกสารไหม | ลูกค้า | – |
| OQ-07 | รหัส PCR · taxonomy function_code · เลข REQ จริง | Strike | ก่อน register |

## §0.9 Glossary
ข้อร้องเรียน (Complaint) = ปัญหาสินค้าที่ลูกค้าแจ้ง · Doc. No. = เลขเอกสารเคลม/ร้องเรียนต้นทาง (อ้างอิง) · สรุปรายงาน = เอกสาร 1 ใบต่อเดือนต่อหน่วยงาน

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องในฟอร์ม F01–F12 (FORM_SPEC) | report_month · lines[].seq/ref_doc_no/product/complaint_detail/customer/received_by_unit/claim_sent_date/cause/corrective_action/reply_received_date/status | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ลงนาม S1–S3 | ผู้จัดทำ · ผู้ตรวจสอบ · ผู้อนุมัติ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-09 | stories | 06 AC-01..AC-12 |
| BRD BR-01..11 · VR-01..04 · EC-01..09 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..16 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..05 | 01 §1.1 |
ไม่มี requirement หล่น
