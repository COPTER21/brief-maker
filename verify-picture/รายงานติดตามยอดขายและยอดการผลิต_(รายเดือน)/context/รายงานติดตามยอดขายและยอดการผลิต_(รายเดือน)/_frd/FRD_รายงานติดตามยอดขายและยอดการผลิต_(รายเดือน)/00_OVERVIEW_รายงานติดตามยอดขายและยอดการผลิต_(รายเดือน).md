# 00_OVERVIEW — F-TMP-009 รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (Sales & Production Monitoring Report)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-009 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-009-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-009_v2 · FORM_SPEC FM-PRO-07 · DECISIONS.lock (19 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Module / Area | Sales / Product Planning (ติดตามแผนความต้องการเทียบยอดจริง) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04/06 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · รายการสินค้าไม่จำกัด) · หัวรายงาน Product Requirement · Period · Area · Update · เดือนที่แสดง · cutoff · คำนวณ %Dif/Avg./month/TOTAL · ระบายสี %Dif · ดู 4 แท็บ · DOA dynamic 1 ขั้น · ไม่ผ่านการตรวจสอบ→กลับร่าง · ยกเลิก · แนบไฟล์ · PDF FM-PRO-07 Replica (หลายหน้าตามแถว) · เลข SPM
### Out of Scope
เปลี่ยนค่า/ส่งต่อระบบอื่น (DEC-01 · DEC-02) · นำเข้า Excel/CSV · ดึงยอดจริงจาก Sales history อัตโนมัติ · ทำซ้ำ · ประกาศ (DEC-11)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำ | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้จัดทำ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (อ่าน — CTR · Status · รหัส · ชื่อ · Pack Size) · SalesProductionReportConfig (avg_windows · dif_thresholds · print_months · areas) · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type SPM · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (spm_cancelled) · ENG-DOC-STORE (approved_final) · ระบบอื่น (ประกาศ event `spm.approved` — **ไม่ยิงรอบนี้** DEC-02)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/spm` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/sales-production-reports` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/แผนความต้องการ/ยอดจริง · Confidential(PII): ชื่อผู้จัดทำ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-line-manager ไม่อยู่ใน DOA master (อยู่ในตาราง "ใช้งานจริงแต่ยังไม่อยู่ใน master") · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY + master พื้นที่ขาย + รหัส feature จริงแทน F-TMP-009 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | นำเข้าแผนความต้องการ/ยอดจริงจาก Excel/CSV | ลูกค้า | – |
| OQ-06 | Product มี CTR · Status · Pack Size แบบข้อความไหม · ยอดจริงรายเดือนอ่านจากไหน | Strike | ก่อน dev |
| OQ-07 | รหัส SPM · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | แบบพิมพ์ A4 แนวตั้งหลายหน้า หรือพิมพ์ทีละกลุ่ม CTR/แนวนอน | ลูกค้า | – |

## §0.9 Glossary
Requirement = แผนความต้องการรายเดือนต่อสินค้า · Actual = ยอดจริงรายเดือน · %Dif = Actual ÷ Requirement · Period = ช่วงเดือนอ้างอิงของแผน (เลือกเอง) · เดือนที่แสดง = 3 เดือนที่ขึ้นในตาราง/ตัวพิมพ์ · cutoff = เดือนล่าสุดที่มียอดจริง ใช้หา Avg./month · Avg./month P12M/P9M/P6M/P3M = ยอดจริงเฉลี่ยย้อนหลัง N เดือน

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F01–F04 · F22 (FORM_SPEC) | plan_year · period · area · updated_on · cutoff_month | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องรายการ F05–F21 | items[].category/status/item_code/item_name/pack_size · req_m{n} · produced_m{n} · actual_m{n} · pct_dif_m{n} · actual_2025_m{1..12} · total_2025 · avg_p12m..avg_p3m · req/actual_m4..m12 · totals 2026 | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| สูตร 6 | pct_dif · total_2025 · avg ×4 · totals 2026 | 03 FN-01 · 05 BR-01..04 |
| ค่าคงที่ 4 | avg_windows · dif_thresholds · print_months · areas | 03 FN-10 (อ่าน config) · 05 BR-02/09 |
| ลงนาม S1–S2 | ผู้จัดทำ · ผู้ตรวจสอบ | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-10 | stories | 06 AC-01..AC-14 |
| BRD BR-01..17 · VR-01..05 · EC-01..13 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..19 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..04 | 01 §1.1 |
ไม่มี requirement หล่น
