# 00_OVERVIEW — F-TMP-001 Master Plan - Product Development (Year) · แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-001 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y, money=Y) |
| Source | BRD-TMP-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-001_v2 · FORM_SPEC FM-PRO-01 · DECISIONS.lock (21 DEC · AI-DEFAULT 14) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e ข้าม [NO-BROWSER]) |
| Module / Area | Marketing (ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า) · Core Cube (Operation) — feature ใหม่ไม่มีใน FEATURE_REGISTRY |
| Status | Ready for Dev (หลัง OQ-02/03/05 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (unattended) |

## §0.3 Scope
### In Scope
รายการ · สร้าง/แก้ร่าง (wizard 3 ขั้น) · ดู 4 แท็บ · Gantt รายสัปดาห์ · งบประมาณต่อผลิตภัณฑ์ · Back up Plan · DOA dynamic (ค่าเริ่ม 1 ขั้น) · ไม่อนุมัติ→กลับร่าง · ยกเลิก · แนบไฟล์ · CSV · PDF FM-PRO-01 Replica 2 หน้า
### Out of Scope
จอง/ตัดงบจริง (F115/F117/F-BUD-REL) · สร้าง Product Master · ติดตามความคืบหน้าจริง · ทำซ้ำ · ประกาศ (DEC-02/14)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำแผน | Maker | owner (employee_id) |
| กรรมการผู้จัดการ | Approver | role-ceo (approver_role · DOA) |
| admin ฝ่ายผลิตภัณฑ์ | Custodian | admin_role (OQ-06 — ไม่มีใน DOA contract) |
| ผู้รับผิดชอบหลัก | Informed | main_responsible_id |

## §0.5 Dependencies
F-EMP-001 (พนักงาน · อ่านอย่างเดียว) · F-DLG-001 DOA กลาง (resolve) · F-DOCCFG + ENG-DOC-NUM (เลข MPD) · ENG-DOC-STORE (สำเนา PDF approved_final) · ENG-NOTIFY · Document Center (ไฟล์แนบ)

## §0.6 Open Questions
| OQ | คำถาม | กระทบ |
|---|---|---|
| OQ-01 | ตัวชี้วัด | BRD §1.3 |
| OQ-02 | ลูกค้ายืนยัน DEC-01..21 (AI-DEFAULT) ในใบลงนามก่อน UAT | ทั้งหมด |
| OQ-03 | แบบพิมพ์ A4 แนวตั้ง 2 หน้า รวมสัปดาห์เป็นเดือน | 07_Print · DEC-05 |
| OQ-04 | ผูกรหัสงบกับ Budget Preparation (F115) | 04_DB budget_code |
| OQ-05 | feature id/module จริง · "กรรมการผู้จัดการ" = role-ceo | DOA_BRIEF |
| OQ-06 | admin_role ของฝ่ายผลิตภัณฑ์ (ไม่มีใน doa-roles-contract) | canSee/cancel |

## §0.7 Coverage Manifest
หน้า P-01..03 · modal M-01..05 · API-01..10 · FN-01..09 · BR-01..06 · VR-01..06 · EC-01..08 · AC-01..14 · TC-D01..05
