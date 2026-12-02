# BRD: Master Plan - Product Development (Year) — แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-001 (รหัสชั่วคราว — รอรหัส feature จริง) |
| Feature | F-TMP-001 Master Plan - Product Development (Year) |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม — ผู้รับผิดชอบหลักจาก F-EMP-001) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane · unattended)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | Marketing (ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า) — ไม่มีใน FEATURE_REGISTRY (เสนอ feature ใหม่ · OQ-05) |
| Customer | แบบฟอร์ม FM-PRO-01 Rev.00 : 01/07/2569 (xlsx) |
| Request | REQ-TMP-001 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-001_v2 · FORM_SPEC.json (22 ช่อง · แถวซ้ำ 4 · ตัวเลือก 5) · DECISIONS.lock (21 DEC · พร้อมเริ่มทำ · AI-DEFAULT 14) · feature.html (audit FAIL 0 · self_audit PASS · e2e ข้าม [NO-BROWSER]) |
| Created | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์และส่งเสริมการค้าวางแผนพัฒนาผลิตภัณฑ์ประจำปีด้วย Excel FM-PRO-01 (Gantt รายสัปดาห์ 57 คอลัมน์) — งบประมาณถูกพิมพ์ปนในคอลัมน์ Type/Channel/Main Responsible · ลำดับซ้ำ · ชื่อสินค้าคัดลอกผิด · ยอดงบคัดลอกจากรายการอื่น · ไม่มีผู้รับผิดชอบหลัก · อนุมัติด้วยการเซ็นกระดาษ (ผู้ช่วยผู้จัดการฝ่ายฯ → กรรมการผู้จัดการ)
### 1.2 เป้าหมาย
1. แผนแม่บทเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 (DEC-09) · PDF Replica ที่ลูกค้าจำแบบเดิมได้
2. แยกโครงข้อมูล: ผลิตภัณฑ์ · ขั้นตอน + แถบเวลา · งบประมาณ · Back up Plan — ตรวจได้ (DEC-15..20)
3. เสนออนุมัติผ่าน DOA กลาง (dynamic · ค่าเริ่มกรรมการผู้จัดการ 1 ขั้น · DEC-03)
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข)
### 1.4 ที่มา
แบบฟอร์มลูกค้า FM-PRO-01 (xlsx 3 หน้า A4 แนวนอน) → FORM_SPEC · gate 10 หมวดตอบโดย AI ตาม unattended-policy (AI-DEFAULT ทุกหมวด)

## 2. Scope
### 2.1 In Scope
- รายการแผน (ค้นหา · กรองสถานะ/ปีแผน · CSV) · สร้าง/แก้ร่าง wizard 3 ขั้น · ดู 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น/อนุมัติ › ประวัติ)
- ต่อแผน: ปีแผน · สัปดาห์แรกของตาราง (จำนวนสัปดาห์จาก config) · ผลิตภัณฑ์ N รายการ · ขั้นตอน Process + สัปดาห์เริ่ม–สิ้นสุด + ป้าย · งบประมาณ · Back up Plan · หมายเหตุ
- Gantt รายสัปดาห์บนจอ · PDF FM-PRO-01 Replica 2 หน้า (รวมเป็นรายเดือน)
- ส่งอนุมัติ DOA (เลือกคนต่อขั้น) · อนุมัติ · ไม่อนุมัติ → กลับร่างเลขเดิม · ยกเลิก (เหตุผลบังคับ) · แนบไฟล์ · เลขที่ MPD จาก ENG-DOC-NUM
### 2.2 Out of Scope
- จองงบ/ตัดงบจริงกับ Budget Control (F117) หรือใบขอใช้งบ (F-BUD-REL) — รหัสงบเป็นข้อความอ้างอิง (DEC-01/02 · OQ-04)
- สร้าง Product Master / BOM จากแผน · ติดตามความคืบหน้าจริงเทียบแผน · ทำซ้ำเอกสาร · ประกาศ (DEC-14)
### 2.3 Assumptions
- พนักงาน (ผู้จัดทำ/ผู้รับผิดชอบหลัก) อยู่ใน F-EMP-001 · ตัวเลือก Brand/Category/Type/Channel/Process ตั้งเป็น config ของ feature (ค่าเริ่มจาก data validation ในไฟล์ลูกค้า)
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา |
|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ | AI-DEFAULT |
| DEC-03 | G2 | DOA dynamic · ค่าเริ่ม 1 ขั้น role-ceo (กรรมการผู้จัดการ) · ไม่มีวงเงิน | AI-DEFAULT |
| DEC-04 | G3 | จำนวนสัปดาห์จาก PlanConfig.timeline_weeks · สัปดาห์ = วันเริ่ม + 7 วัน | AI-DEFAULT |
| DEC-05 | G4 | คอลัมน์สัปดาห์ไม่จำกัด (config) — แบบพิมพ์รวมเป็นเดือน (OQ-03) | AI-DEFAULT |
| DEC-06 | G4 | ผลิตภัณฑ์ไม่จำกัด · ขั้นต่ำ 1 | AI-DEFAULT |
| DEC-07 | G4 | ขั้นตอนต่อผลิตภัณฑ์ไม่จำกัด · ขั้นต่ำ 1 | AI-DEFAULT |
| DEC-08 | G4 | งบประมาณต่อผลิตภัณฑ์ไม่จำกัด · ขั้นต่ำ 0 | AI-DEFAULT |
| DEC-09 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง | AI-DEFAULT |
| DEC-10 | G6 | ลายเซ็นแถวล่าง 1 ช่อง/ขั้น DOA · ข้อความ "ส่ง/พิจารณาในระบบ" | AI-DEFAULT |
| DEC-11 | G7 | ไม่อนุมัติ = กลับร่างเลขเดิม · ยกเลิก: เจ้าของ + admin · ร่าง/รออนุมัติ · เหตุผลบังคับ | AI-DEFAULT |
| DEC-12 | G8 | เจ้าของ · ผู้อนุมัติหลังส่ง · admin ฝ่ายผลิตภัณฑ์เห็นทั้งหมด | AI-DEFAULT |
| DEC-13 | G9 | ออกเลขตอนบันทึกครั้งแรก · รหัส MPD | AI-DEFAULT |
| DEC-14 | G10 | แนบไฟล์ ✓ · CSV ✓ · ทำซ้ำ ✗ · ประกาศ ✗ | AI-DEFAULT |
| DEC-15 | VALID | แยกตารางงบประมาณ · Main Responsible = คนในระบบ | FORM_SPEC |
| DEC-16 | VALID | ลำดับระบบรันให้ ไม่ซ้ำ | FORM_SPEC |
| DEC-17 | VALID | ชื่อผลิตภัณฑ์ซ้ำ = เตือน · Back up Plan บังคับก่อนส่ง | FORM_SPEC |
| DEC-18 | VALID | บรรทัดงบต้องมีรหัสงบ + จำนวนเงิน > 0 | FORM_SPEC |
| DEC-19 | VALID | แยกช่องปีเป้าหมาย · แถบเกินช่วง = ลูกศร | FORM_SPEC |
| DEC-20 | VALID | Process เลือกจากรายการมาตรฐาน | FORM_SPEC |
| DEC-21 | VALID | แก้เฉพาะคำสะกดผิดชัดเจน | FORM_SPEC |

## 3. Roles & Permissions (COSO)
| Role | COSO | ทำอะไร |
|---|---|---|
| ผู้จัดทำแผน (ผู้ช่วยผู้จัดการฝ่ายผลิตภัณฑ์ & ส่งเสริมการค้า) | Maker | สร้าง/แก้ร่าง · ส่ง · ยกเลิกของตน (ร่าง/รออนุมัติ) |
| role-ceo (กรรมการผู้จัดการ) | Approver | ขั้น 1 อนุมัติ/ไม่อนุมัติ (จำนวนขั้นปรับที่ DOA กลาง) |
| admin ฝ่ายผลิตภัณฑ์ (admin_role · OQ-06) | Custodian | เห็นทุกแผน · ยกเลิกได้ |
| ผู้รับผิดชอบหลัก (Main Responsible) | Informed | รับแจ้งเมื่ออนุมัติ (mpd_responsible_assigned) |

| Action | Maker | Approver | Admin |
|---|:-:|:-:|:-:|
| ดูแผน | ของตน | หลังส่ง (อยู่ในสาย) | ทั้งหมด |
| สร้าง/แก้ร่าง | ✓ ของตน | – | – |
| อนุมัติ/ไม่อนุมัติ | – | ขั้นปัจจุบัน | – |
| ยกเลิก | ✓ ของตน | – | ✓ |
SoD: ผู้จัดทำพิจารณาแผนตัวเองไม่ได้ (BR-DOA-04)

## 4. User Journey
### 4.1 Happy Path
ผู้จัดทำ สร้างแผน → ใส่ปี/สัปดาห์แรก → เพิ่มผลิตภัณฑ์ (Brand · Category · Type · Channel · ชื่อ · ปีเป้าหมาย · ผู้รับผิดชอบ) → ขั้นตอน + สัปดาห์ → งบประมาณ → Back up Plan → แนบไฟล์ → ตรวจสอบ → บันทึกและส่ง (เลือกผู้อนุมัติ) → กรรมการผู้จัดการอนุมัติ → ผู้รับผิดชอบหลักได้รับแจ้ง
### 4.2 Alternative
- บันทึกร่างก่อน (Back up Plan ยังไม่บังคับ) · ไม่อนุมัติ → กลับร่างเลขเดิมพร้อมเหตุผล → แก้แล้วส่งใหม่ · ยกเลิก (ร่าง/รออนุมัติ)

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
| ช่อง (ป้าย) | key | ที่มา | บังคับ |
|---|---|---|---|
| ปีแผน (หัวเรื่อง) | plan_year | user | ✓ |
| สัปดาห์แรก (WK) | timeline_start | user (ปัดเป็นวันจันทร์) | ✓ |
| WK × N | week_start | computed (config) | – |
| ลำดับ | seq | auto | ✓ |
| Brand · Category · Type · Channel | brand · category · product_type · channel | user (ตัวเลือก) | ✓ |
| Product Name · ชื่อไทย | product_name_en · product_name_th | user | ✓ · – |
| ปีเป้าหมาย | target_year | user | – |
| Main Responsible | main_responsible | system F-EMP-001 (PDPA) | – |
| Process · สัปดาห์เริ่ม · สิ้นสุด · ป้าย | process · week_from · week_to · milestone_label | user | ✓ · – · – · – |
| งบประมาณ · รหัสบัญชี · รหัสงบ · จำนวนเงิน | item · account_code · budget_code · amount | user | ✓ ทุกช่องเมื่อมีบรรทัด |
| Back up Plan · หมายเหตุบนแถบเวลา | backup_plan · timeline_note | user | ✓ ก่อนส่ง · – |

## 6. User Stories
| ID | Story | DEC |
|---|---|---|
| S-01 | ผู้จัดทำ สร้างแผนปีใหม่พร้อมผลิตภัณฑ์อย่างน้อย 1 รายการ | DEC-06 |
| S-02 | ผู้จัดทำ กำหนดขั้นตอนและช่วงสัปดาห์ของแต่ละผลิตภัณฑ์ | DEC-04/07/20 |
| S-03 | ผู้จัดทำ บันทึกงบประมาณต่อผลิตภัณฑ์พร้อมรหัสงบ | DEC-08/15/18 |
| S-04 | ผู้จัดทำ ระบุแผนสำรองของแต่ละผลิตภัณฑ์ | DEC-17 |
| S-05 | ผู้จัดทำ ส่งแผนให้ผู้อนุมัติตามสาย DOA | DEC-03 |
| S-06 | กรรมการผู้จัดการ อนุมัติแผน | DEC-03 |
| S-07 | กรรมการผู้จัดการ ส่งแผนกลับเป็นร่างพร้อมเหตุผล | DEC-11 |
| S-08 | ผู้จัดทำ ยกเลิกแผนที่ไม่ใช้ | DEC-11 |
| S-09 | ผู้ใช้ พิมพ์แผนเป็น PDF แบบฟอร์ม FM-PRO-01 | DEC-05/10 |
| S-10 | admin ดูทุกแผนพร้อมส่งออก CSV | DEC-12/14 |

## 7. Status & Lifecycle
draft →(ส่ง)→ pending →(อนุมัติครบ)→ approved · pending →(ไม่อนุมัติ)→ draft (เลขเดิม · DEC-11) · draft/pending →(ยกเลิก)→ cancelled · approved = ล็อกแก้ไข

## 8. Business Rules + Validation
| ID | กฎ | Tag |
|---|---|---|
| BR-01 | ออกเลข MPD ตอนบันทึกครั้งแรก (ENG-DOC-NUM) | CONFIGURABLE (F-DOCCFG) · DEC-13 |
| BR-02 | จำนวนสัปดาห์ = PlanConfig.timeline_weeks (ค่าเริ่ม 57) · ห้าม hardcode | CONFIGURABLE · DEC-04 |
| BR-03 | สัปดาห์เริ่มต้นตาราง/ขั้นตอน ปัดเป็นวันจันทร์ | FIXED (ตามต้นฉบับ WK) |
| BR-04 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | CONFIGURABLE (DOA) · DEC-03 |
| BR-05 | ไม่อนุมัติ = กลับร่างเลขเดิม · เหตุผลบังคับ | AI-DEFAULT · DEC-11 |
| BR-06 | Back up Plan บังคับก่อนส่ง (ไม่บังคับตอนบันทึกร่าง) | DEC-17 |
| VR-01 | ปีแผน 4 หลัก · สัปดาห์แรกบังคับ · ผลิตภัณฑ์ ≥ 1 | DEC-06 |
| VR-02 | Brand · Category · Product Name · Type · Channel บังคับ | DEC-09 |
| VR-03 | สัปดาห์สิ้นสุด ≥ สัปดาห์เริ่ม (บล็อก) · Process เลือกจากรายการ | DEC-19/20 |
| VR-04 | บรรทัดงบ: รายการ · รหัสบัญชี · รหัสงบ บังคับ · จำนวนเงิน > 0 | DEC-18 |
| VR-05 | ปีเป้าหมาย ≥ ปีแผน | DEC-19 |
| VR-06 | ชื่อผลิตภัณฑ์ซ้ำในแผน = เตือน ไม่บล็อก | DEC-17 |
### 8.5 ระดับความยืดหยุ่น
ตัวเลือก Brand/Category/Type/Channel/Process = config ของ feature · จำนวนสัปดาห์ = config · สาย DOA = DOA กลาง

## 9. Edge Cases
| EC | กรณี | ผล | DEC |
|---|---|---|---|
| EC-01 | ลำดับซ้ำในต้นฉบับ | ระบบรันลำดับเอง | DEC-16 |
| EC-02 | งบปนในคอลัมน์ Type/Channel | ตารางงบแยก | DEC-15 |
| EC-03 | ช่วงเวลาเกินตาราง (ปีถัดไป) | ลูกศร → ท้ายแถว + ปีเป้าหมาย | DEC-19 |
| EC-04 | Process สะกดไม่ตรงมาตรฐาน | เลือกจากรายการ | DEC-20 |
| EC-05 | ผู้จัดทำเป็นผู้ถือ role-ceo เอง | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-06 | doc_type MPD ปิดใช้ | ปุ่มสร้าง disabled + แถบแดง | DEC-13 |
| EC-07 | แผนมีขั้นตอน > 36 แถว | PDF โหมด dense · เกินมากต่อหน้าเพิ่ม (หัวตารางซ้ำ) | DEC-05 |
| EC-08 | ข้อมูลถูกแก้โดยผู้อื่นระหว่างอนุมัติ | 409 แจ้งรีเฟรช | — |

## 10. Value Stream & Downstream Impact
| ทิศ | ระบบ | ผล |
|---|---|---|
| upstream | F-EMP-001 พนักงาน · DOA กลาง (F-DLG-001) · F-DOCCFG | อ่านอย่างเดียว |
| downstream | Budget Preparation/Release · Product Master | **ปิดรอบนี้** (DEC-02) — แผนเป็นข้อมูลอ้างอิง · แล้วไงต่อ: ฝ่ายงบใช้ PDF/CSV ประกอบการเสนองบ (OQ-04) |
| notify | ENG-NOTIFY | mpd_cancelled · mpd_responsible_assigned |

## 11. Delivery
1 sprint FE+BE (หน้า 3 · modal 5) · ไม่มี migration ข้อมูลเก่า

## 12. Dev Summary "ใบสั่ง"
ตาราง master_plan / master_plan_product / master_plan_step / master_plan_budget · API 10 · FN 9 · PDF form.tpl.html · declaration DOA/NTF/DOCCFG/MDOC

## 13. Open Questions
| OQ | คำถาม | สถานะ |
|---|---|---|
| OQ-01 | ตัวชี้วัด (เช่น เวลาจัดทำแผน · แผนตรงเวลา) | ⚠️ รอ |
| OQ-02 | ลูกค้ายืนยัน DEC-01..21 (AI-DEFAULT 14 ข้อ) ในใบลงนาม | ⚠️ รอ |
| OQ-03 | แบบพิมพ์ A4 แนวตั้งรวมสัปดาห์เป็นเดือน รับได้ไหม (ต้นฉบับแนวนอน 57 สัปดาห์) | ⚠️ รอ |
| OQ-04 | ต้องผูกรหัสงบกับ Budget Preparation (F115) จริงไหม | ⚠️ รอ |
| OQ-05 | ตั้ง feature id / module (Marketing) จริง · "กรรมการผู้จัดการ" = role-ceo ไหม | ⚠️ รอ |
| OQ-06 | admin_role ของฝ่ายผลิตภัณฑ์คือ role ใด (ไม่มีใน DOA contract) | ⚠️ รอ |

## 14. Security & Compliance
Main Responsible / ชื่อผู้ลงนาม = PII (PDPA) · ข้อมูลตัวอย่างใช้ชื่อสมมติ · RLS tenant · audit append-only

## 15. Health Check / Monitoring
แผนรออนุมัติ > 7 วัน (DOA escalate · DOA engine) · จำนวนแผนต่อปี/สถานะ (รายงาน)

## AI Review (C01–C23 · PE01–PE05)
ผ่าน 28/28 — C20 ผ่านด้วย DECISIONS.lock + OQ-02 · C22 ตัวชี้วัดไม่มีใน input → OQ-01 (Prebrief Mode อนุญาต) · **สถานะ: ✅ APPROVED**

## Appendix — Screen List
P-01 รายการแผน · P-02 Wizard สร้าง/แก้ (3 ขั้น) · P-03 Drawer ดู 4 แท็บ · M-01 ส่งอนุมัติ · M-02 อนุมัติ · M-03 ไม่อนุมัติ · M-04 ยกเลิก · M-05 ทิ้งข้อมูล
