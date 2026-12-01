# 00_OVERVIEW — F-TMP-011 ใบแจ้งพบสินค้ามีปัญหา (Product Problem Notice)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-011 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-011-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-011_v2 · FORM_SPEC FM-PRO-09 · DECISIONS.lock (18 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · e2e 21/21) |
| Module / Area | Sales / CRM (ปัญหาสินค้าจากลูกค้า) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · ผู้กรอกข้อ 5 ฝ่ายผลิต |
| Status | Ready for Dev (หลัง OQ-03/04/05 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น) · ดู 4 แท็บ · DOA dynamic (ค่าเริ่ม 1 ขั้น) · ไม่อนุมัติ→กลับร่าง · ยกเลิก · บันทึกผลวิเคราะห์ข้อ 5 โดยฝ่ายผลิต · แนบไฟล์/ภาพประกอบ · PDF FM-PRO-09 Replica (2 หน้า) · เลข PPN · เตือนวันที่/SLA
### Out of Scope
ส่งต่อระบบอื่น (DEC-02) · ขั้นอนุมัติฝ่ายผลิต (DEC-17) · ทำซ้ำ · ประกาศ (DEC-11) · dashboard · แจ้งลูกค้าอัตโนมัติ

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้รับแจ้งปัญหา | Maker | owner |
| Assistant Marketing Product & Trade Manager (ตามกระดาษ) | Approver | role-mgr-sales |
| ผู้ใช้ฝ่ายผลิต | Processor (ข้อ 5) | department:production (OQ-05) |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้รับแจ้ง/ตำแหน่ง/แผนก/ผู้วิเคราะห์) · Product F-PRODUCT-MASTER-001 (อ่าน) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type PPN · status · print_config) · Organization (header_snapshot/logo) · ProblemNoticePolicy (config SLA)
### Downstream
ENG-NOTIFY (ppn_cancelled · ppn_awaiting_production · ppn_analysis_completed) · ENG-DOC-STORE (approved_final) · F-TMP-002 สรุปรายงานสินค้ามีปัญหา / QC (ประกาศ event `ppn.approved` — **ไม่ยิงรอบนี้** DEC-02) · Report area (อ่าน)
### External
Document Center (ไฟล์แนบ/ภาพประกอบ)

## §0.6 Stack
FE: SPA module `#/ppn` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/product-problem-notices` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-08)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/ผลวิเคราะห์ · Confidential(PII): ชื่อ/ที่อยู่/โทรศัพท์ของผู้แจ้ง · ชื่อผู้รับแจ้งและผู้วิเคราะห์ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role "Assistant Marketing Product & Trade Manager" ไม่อยู่ใน doa-roles-contract · role-mgr-sales แทนได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY (CRM) + รหัส feature จริงแทน F-TMP-011 + เชื่อม F-TMP-002 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ผู้ใช้ฝ่ายผลิตผูกกับ department/role ใด | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-06 | SLA นับจากวันที่อนุมัติหรือวันที่รับแจ้ง | ลูกค้า | – |
| OQ-07 | อายุเก็บข้อมูลส่วนบุคคลของผู้แจ้ง | ลูกค้า + Policy Center | ก่อน go-live |
| OQ-08 | รหัส PPN · taxonomy function_code · เลข REQ จริง | Strike | ก่อน register |

## §0.9 Glossary
ใบแจ้งพบสินค้ามีปัญหา (PPN) = เอกสาร 1 ใบต่อ 1 เรื่องที่ลูกค้าแจ้ง · ผู้แจ้ง = ลูกค้า/บุคคลภายนอก · ข้อ 5 = ส่วนวิเคราะห์ของฝ่ายผลิต (สาเหตุ · วิธีแก้ไข/ป้องกัน · กำหนดแล้วเสร็จ · ผู้วิเคราะห์) · SLA = ระยะเวลาวันทำการที่ฝ่ายผลิตต้องวิเคราะห์ (อ่านจาก ProblemNoticePolicy)

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องในฟอร์ม F01–F23 (FORM_SPEC) | found_date · reporter_* · product · mfg_date · exp_date · problem_detail · attachments_kind · cause · corrective_action · due_date · analyst · images | 01 §1.2 P-02/M-05 · 04 §4.2 · 03 FN-01/FN-07/FN-08 |
| ลงนาม S1–S2 | ผู้รับแจ้งปัญหา · ผู้อนุมัติ | 03 FN-08 sign_rows · 04 approval_chain |
| BRD S-01..S-11 | stories | 06 AC-01..AC-14 |
| BRD BR-01..13 · VR-01..06 · EC-01..12 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..18 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/03/09 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..06 | 01 §1.1 |
ไม่มี requirement หล่น
