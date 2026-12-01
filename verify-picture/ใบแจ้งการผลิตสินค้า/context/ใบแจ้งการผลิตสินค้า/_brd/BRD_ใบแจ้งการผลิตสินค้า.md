# BRD: ใบแจ้งการผลิตสินค้า (Production Requirement Notice)

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-004-001 |
| Feature | F-TMP-004 ใบแจ้งการผลิตสินค้า (รหัส feature ชั่วคราว) |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | Sales / Supply Planning (แจ้งความต้องการผลิต) · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Customer | แบบฟอร์ม FM-PRO-12 Rev.00 : 01/07/2569 (ไฟล์ xlsx ชีต WPP) |
| Request | REQ-TMP-004 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-004_v2 · FORM_SPEC.json (22 ช่อง · สูตร 7 · ค่าคงที่ 3) · DECISIONS.lock (17 DEC · พร้อมเริ่มทำ) · feature.html (audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Created / Updated | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์และส่งเสริมการค้าแจ้งความต้องการผลิตสินค้า 3 เดือนถึงผู้ผลิต (WPP) ด้วย Excel (FM-PRO-12) — ยอดเฉลี่ยและความต้องการดึงจากไฟล์ภายนอก 2 ไฟล์ด้วย VLOOKUP/XLOOKUP (ลิงก์ขาดแล้วค่าที่เห็นเป็นแคชเก่า) · STOCK กรอกมือและมักว่าง · ไม่มีเลขที่เอกสาร · ลงนามผู้จัดทำ/ผู้ตรวจสอบ/ผู้อนุมัติบนกระดาษ · การออกใบแก้ไข (REV.) ไม่มีที่คุม
### 1.2 เป้าหมาย
1. ขึ้นแบบฟอร์มเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 · PDF หน้าตาแบบเดิม (Replica · 2 หน้า A4)
2. ข้อมูลสินค้า (รหัส · ชื่อ · Pack Size · Pack) และยอดขายจริงเฉลี่ย P12M/P9M/P6M/P3M ดึงจากระบบ แทนไฟล์ภายนอก
3. คำนวณ Total และยอดสั่งซื้อจากผู้ผลิตให้อัตโนมัติตามสูตรต้นฉบับ
4. ผ่านผู้ตรวจสอบและผู้อนุมัติตามสาย DOA กลาง · แจ้งผู้รับ (เรียน) เมื่ออนุมัติ · คุม REV. ของช่วงเดียวกัน
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข) · เสนอให้ลูกค้าเลือก: ความคลาดเคลื่อนความต้องการเทียบยอดขายจริง · จำนวน REV. ต่อช่วง · เวลาจากจัดทำถึงอนุมัติ
### 1.4 ที่มา
แบบฟอร์มลูกค้า (xlsx · ชีต WPP · A4 แนวนอน fitToPage) → FORM_SPEC 22 ช่อง (หัว 7 + รายการ 15 คอลัมน์) + ลงนาม 3 จุด · สูตรต้นฉบับ 7 · gate 10 หมวดตอบอัตโนมัติ (โหมดไม่เฝ้า) = AI-DEFAULT ทุกหมวด

## 2. Scope
### 2.1 In Scope
- รายการใบแจ้งการผลิต (ค้นหา · กรอง สถานะ/เดือนเริ่ม/หน่วยงาน · แบ่งหน้า 10/25/50 · CSV ระดับสินค้า)
- สร้าง/แก้ร่าง wizard 3 ขั้น (ข้อมูลหลักใบแจ้งผลิต › เอกสารแนบ › ตรวจสอบและยืนยัน) · รายการสินค้าไม่จำกัดแถว
- เรื่อง "Product Requirement as of "M1 - M3" REV.nn" + หัวคอลัมน์ 3 เดือน สร้างจากเดือนเริ่ม · REV. รันตามจำนวนใบช่วงเดียวกันที่ยังไม่ยกเลิก
- คำนวณ Avg./month (ยอดขายจริงเฉลี่ย) · Total · ยอดสั่งซื้อจาก WPP
- ดูรายละเอียด 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ)
- ส่งอนุมัติ DOA dynamic (ค่าเริ่ม 2 ขั้น: ผู้ตรวจสอบ → ผู้อนุมัติ · เลือกคนต่อขั้น) · ไม่ผ่าน/ไม่อนุมัติ → กลับร่างเลขเดิม · ยกเลิก (เหตุผลบังคับ)
- แจ้งผู้รับ (เรียน) เมื่ออนุมัติครบ · ผู้รับเปิดดูใบที่อนุมัติแล้วได้
- บล็อก: จำนวนติดลบ · สินค้าซ้ำในใบเดียวกัน · Period จาก > ถึง · เตือน: STOCK ว่าง · ช่วงความต้องการซ้ำ
- แนบไฟล์ระดับเอกสาร · PDF FM-PRO-12 Replica ทุกสถานะ · เลขที่ PDR จาก ENG-DOC-NUM
### 2.2 Out of Scope
- สร้างใบสั่งผลิต/ใบสั่งซื้อจริงถึงผู้ผลิต · ตัด/จอง STOCK · ส่งต่อระบบวางแผนผลิต (DEC-01 · DEC-02)
- ดึง STOCK จาก Inventory อัตโนมัติ (Inventory 4.0 ยังไม่พร้อม → กรอกเอง · OQ-05)
- นำเข้าความต้องการจากไฟล์ Excel (เสนอ Phase 2) · ทำซ้ำเอกสาร · ประกาศ (DEC-11)
### 2.3 Assumptions
- Product (F-PRODUCT-MASTER-001) มี รหัส · ชื่อ · ขนาดบรรจุ (Pack Size) · หน่วยต่อแพ็ก (Pack) · ยอดขายจริงรายเดือนอ่านได้จาก Sales history (เจ้าของ = sales-module) — ถ้า Product ยังไม่มี field ขนาดบรรจุแบบข้อความ ให้เสนอเพิ่ม (OQ-06)
- ผู้จัดทำ/ตำแหน่ง/หน่วยงาน และผู้รับ (เรียน) มาจาก Employee
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา |
|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ใน FRD แต่ไม่ยิง) | AI-DEFAULT |
| DEC-03 | G2 | DOA dynamic · ค่าเริ่ม 2 ขั้น role-line-manager (ผู้ตรวจสอบ) → role-mgr-sales (ผู้อนุมัติ) · ไม่มีวงเงิน | AI-DEFAULT |
| DEC-04 | G3 | ค่าคงที่ (ช่วงเฉลี่ย 12/9/6/3 · ระยะ 3 เดือน · ผู้ผลิต WPP) อ่านจาก config · Total = ผลรวม 3 เดือน · ยอดสั่งซื้อ = max(เดือนที่ 1 − STOCK, 0) · ติดลบ/สินค้าซ้ำ = บล็อก · STOCK ว่าง/ช่วงซ้ำ = เตือน | AI-DEFAULT |
| DEC-05 | G4 | ไม่จำกัดแถว · PDF ≥ 13 แถวตามกระดาษ | AI-DEFAULT |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง | AI-DEFAULT |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ข้อความ "ส่งในระบบ/พิจารณาในระบบ" ไม่ใช้ภาพ | AI-DEFAULT |
| DEC-08 | G7 | ไม่อนุมัติ = กลับร่างเลขเดิม · ยกเลิกได้ เจ้าของ + admin role · ร่าง/รออนุมัติ · เหตุผลบังคับ | AI-DEFAULT |
| DEC-09 | G8 | เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด · ผู้รับ (เรียน) เห็นเมื่ออนุมัติแล้ว | AI-DEFAULT |
| DEC-10 | G9 | ออกเลขตอนบันทึกครั้งแรก · รหัส PDR | AI-DEFAULT |
| DEC-11 | G10 | แนบไฟล์ ✓ · CSV ✓ · ทำซ้ำ ✗ · ประกาศ ✗ | AI-DEFAULT |
| DEC-12 | VALID | Period = ช่วงข้อมูลอ้างอิง ผู้ใช้เลือก จาก ≤ ถึง · ไม่ผูกกับช่วงความต้องการ | FORM_SPEC |
| DEC-13 | VALID | ยอดสั่งซื้อ = max(req_m1 − stock, 0) · Total = ผลรวม 3 เดือนเสมอ | FORM_SPEC |
| DEC-14 | VALID | Avg./month และความต้องการมาจากระบบ/ผู้ใช้ แทนไฟล์ภายนอก | FORM_SPEC |
| DEC-15 | VALID | STOCK as of เป็นวันที่เต็ม · STOCK ว่าง = 0 (เตือน) | FORM_SPEC |
| DEC-16 | VALID | "ขอแสดงความนับถือ" คงไว้ 1:1 · ไม่ใช่ช่องกรอก | FORM_SPEC |
| DEC-17 | VALID | ความต้องการรายเดือน ≥ 0 (บล็อก) · Avg = 0 แต่มีความต้องการ = ไม่เตือน (สินค้าใหม่) | FORM_SPEC |

## 3. Roles & Permissions (COSO)
| Role | COSO | ทำอะไร |
|---|---|---|
| ผู้จัดทำ (เจ้าหน้าที่วางแผนผลิตภัณฑ์) | Maker | สร้าง/แก้ร่าง · ส่ง · ยกเลิกของตัวเอง (ร่าง/รออนุมัติ) |
| role-line-manager (ผู้ตรวจสอบ) | Checker | ขั้น 1 ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ |
| role-mgr-sales (ผู้อนุมัติ) | Approver | ขั้น 2 อนุมัติ / ไม่อนุมัติ |
| ผู้รับ (เรียน · ฝ่ายวางแผนการผลิต) | Recipient | รับแจ้งเตือน + ดูใบที่อนุมัติแล้ว (อ่านอย่างเดียว) |
| admin role หน่วยงานเจ้าของ (เจ้าหน้าที่ควบคุมเอกสาร) | Monitor | เห็นทั้งหมด · ยกเลิกได้ · CSV |

| Action | Maker | ผู้ตรวจสอบ | ผู้อนุมัติ | ผู้รับ | Admin |
|---|:-:|:-:|:-:|:-:|:-:|
| ดูใบ | ของตน | หลังส่ง (อยู่ในสาย) | หลังส่ง (อยู่ในสาย) | เมื่ออนุมัติแล้ว | ทั้งหมด |
| สร้าง/แก้ร่าง | ✓ ของตน | – | – | – | – |
| ตัดสินขั้น | – | ขั้น 1 | ขั้น 2 | – | – |
| ยกเลิก | ✓ ของตน | – | – | – | ✓ |
SoD: ผู้จัดทำพิจารณาใบตัวเองไม่ได้ (BR-DOA-04)

## 4. User Journey
### 4.1 Happy Path
1. ผู้จัดทำ: สร้าง → เลือกผู้รับ (เรียน) → เลือกเดือนเริ่ม (ระบบตั้ง Period/STOCK as of ค่าเริ่ม + เรื่อง REV.) → เพิ่มสินค้าทีละรายการ (เลือกสินค้า → เห็น Pack Size/Pack/Avg 4 ช่วง → กรอกความต้องการ 3 เดือน + STOCK + Remarks → เห็น Total/ยอดสั่งซื้อ) → แนบไฟล์ → บันทึก (ได้เลข PDR) → ส่ง เลือกคนต่อขั้น
2. ขั้น 1 ผู้ตรวจสอบ "ตรวจสอบแล้ว" → ขั้น 2 ผู้อนุมัติ "อนุมัติ" → **อนุมัติแล้ว** · PDF เก็บสำเนา (approved_final) · แจ้งผู้รับ
### 4.2 Alternative
- ไม่ผ่านการตรวจสอบ / ไม่อนุมัติ → กลับร่างเลขเดิม + เหตุผล → ผู้จัดทำแก้แล้วส่งใหม่ (resolve สายใหม่)
- ช่วงความต้องการซ้ำ → เตือน + ใบใหม่ได้ REV. ถัดไป · STOCK ว่าง → เตือน คิดเป็น 0 · บันทึกได้
- ยกเลิก (ร่าง/รออนุมัติ) โดยเจ้าของหรือ admin
```mermaid
flowchart LR
A[ร่าง] -->|ส่ง| B[รออนุมัติ ขั้น1 ผู้ตรวจสอบ]
B -->|ตรวจสอบแล้ว| C[ขั้น2 ผู้อนุมัติ]
C -->|อนุมัติ| E[อนุมัติแล้ว + แจ้งผู้รับ]
B & C -->|ไม่ผ่าน/ไม่อนุมัติ| A
A & B & C -->|ยกเลิก| X[ยกเลิก]
```

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
### 5.1 production_notice (header)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| (เลขที่ — ระบบ) | doc_no | text | auto ENG-DOC-NUM (PDR) | ✓ |
| Period | avg_period_from · avg_period_to | YYYY-MM | user | ✓ |
| เรียน | addressee_id → name snapshot | ref | system Employee | ✓ |
| จาก | employee_id → name/position/dept snapshot | ref | system Employee (ผู้สร้าง) | ✓ |
| เรื่อง | subject | text | computed จาก req_start_month + revision_no | ✓ |
| REV. | revision_no | int | auto (นับใบช่วงเดียวกันที่ไม่ยกเลิก) | ✓ |
| TOTAL REQ. (หัวคอลัมน์เดือน) | req_start_month | YYYY-MM | user | ✓ |
| STOCK as of | stock_as_of | date | user (ค่าเริ่มวันที่ 1 ของเดือนเริ่ม) | ✓ |
| + DOA fields | approval_status · doa_ref · approval_chain (jsonb snapshot) · approved_by · approved_at | | DOA | |
| + returned_reason · returned_by · returned_at · cancel_reason | | | DEC-08 | |
### 5.2 production_notice_line (รายการ — repeat group 13 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| Item Code | product_id → product_code snapshot | ref | system F-PRODUCT-MASTER-001 | ✓ |
| รายการสินค้า | product_name snapshot | text | system | ✓ |
| Pack Size | pack_size snapshot | text | system | ✓ |
| Pack | pack_qty snapshot | int | system | ✓ |
| P12M / P9M / P6M / P3M | avg_p12m · avg_p9m · avg_p6m · avg_p3m | numeric | computed (ยอดขายจริงเฉลี่ย · snapshot ตอนบันทึก) | ✓ |
| JUL / AUG / SEP (เดือน 1–3) | req_m1 · req_m2 · req_m3 | numeric ≥0 | user | ✓ |
| Total | req_total | numeric | computed | ✓ |
| STOCK | stock_qty | numeric ≥0 | user | – |
| ยอดสั่งซื้อจากWPP (REQ-stock01) | order_qty | numeric | computed | ✓ |
| Remarks | remarks | text | user | – |
### 5.3 attachments → Document Center (ไฟล์ระดับเอกสาร)

## 6. User Stories
| ID | Story | AC หลัก |
|---|---|---|
| S-01 | ผู้จัดทำสร้างใบแจ้งของช่วง 3 เดือน | เรียน/เดือนเริ่ม/Period/STOCK as of บังคับ · ≥1 รายการ · บันทึกได้เลข PDR |
| S-02 | ผู้จัดทำใส่สินค้าทีละรายการ | สินค้าเลือกจาก master · ข้อมูลบรรจุ + Avg ขึ้นเอง · ความต้องการ 3 เดือนบังคับ ≥0 · สินค้าซ้ำบล็อก |
| S-03 | ระบบคำนวณ Total และยอดสั่งซื้อ | Total = ผลรวม 3 เดือน · ยอดสั่งซื้อ = max(เดือน 1 − STOCK, 0) · อัปเดตทันที |
| S-04 | ระบบเตือนข้อมูลน่าสงสัย | STOCK ว่าง · ช่วงซ้ำ (บอกเลขใบเดิม + REV. ใหม่) — เตือน ไม่บล็อก |
| S-05 | ผู้จัดทำส่งอนุมัติ | slot ต่อขั้นค่าเริ่มจาก DOA · ผู้จัดทำไม่อยู่ในรายชื่อ · บังคับเลือกครบ |
| S-06 | ผู้ตรวจสอบตัดสินขั้น 1 | ปุ่มเฉพาะผู้พิจารณาขั้นปัจจุบัน · "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" |
| S-07 | ผู้อนุมัติตัดสินขั้น 2 | "อนุมัติ / ไม่อนุมัติ" · ไม่อนุมัติบังคับเหตุผล → กลับร่าง · อนุมัติ → แจ้งผู้รับ |
| S-08 | พิมพ์/ดาวน์โหลด PDF FM-PRO-12 | ทุกสถานะ 2 หน้าเท่ากัน · ≥13 แถว · ลายเซ็น = ผู้จัดทำ + 1 ช่องต่อขั้น DOA |
| S-09 | ยกเลิกเอกสาร | เจ้าของ/admin · ร่างหรือรออนุมัติ · เหตุผลบังคับ |
| S-10 | admin ดูทุกใบ + ส่งออก CSV | 1 แถว CSV ต่อ 1 สินค้า ตามตัวกรอง |

## 7. Status & Lifecycle
| จาก | Action | ไป | ใคร |
|---|---|---|---|
| — | บันทึกครั้งแรก | draft | Maker |
| draft | ส่ง | pending (ขั้น 1) | Maker |
| pending | อนุมัติขั้น n<N | pending (ขั้น n+1) | ผู้พิจารณาขั้น n |
| pending | อนุมัติขั้น N | approved (+แจ้งผู้รับ) | ขั้น N |
| pending | ไม่ผ่าน/ไม่อนุมัติ | draft (เลขเดิม · returned_*) | ผู้พิจารณาขั้นปัจจุบัน |
| draft / pending | ยกเลิก | cancelled | Maker / Admin |
approved = ล็อกแก้ไข (ไม่มียกเลิก — ต้องการแก้ ให้ออกใบใหม่ REV. ถัดไป)

## 8. Business Rules + Validation
| ID | Rule | Tag | Type |
|---|---|:-:|---|
| BR-01 | Total = req_m1 + req_m2 + req_m3 เสมอ | FIXED | Formula (DEC-04 · DEC-13) |
| BR-02 | ยอดสั่งซื้อ = max(req_m1 − stock_qty, 0) · STOCK ว่าง = 0 | CONFIGURABLE [AI-DEFAULT] | Formula (DEC-04 · DEC-13 · DEC-15) |
| BR-03 | Avg./month = ยอดขายจริงเฉลี่ยต่อเดือน ย้อนหลังตามช่วงใน config (ค่าเริ่ม 12/9/6/3) นับจากเดือนก่อนเดือนเริ่ม · snapshot ตอนบันทึก | CONFIGURABLE | Formula (DEC-04 · DEC-14) |
| BR-04 | ความต้องการ/STOCK ≥ 0 — ติดลบ = บล็อก | FIXED [AI-DEFAULT] | Validation (DEC-04 · DEC-17) |
| BR-05 | สินค้าซ้ำในใบเดียวกัน = บล็อก | FIXED [AI-DEFAULT] | Validation (DEC-04) |
| BR-06 | ช่วงความต้องการ (เดือนเริ่ม) ซ้ำกับใบอื่นที่ไม่ยกเลิก = เตือน · REV. = จำนวนใบช่วงเดียวกันที่ไม่ยกเลิก | CONFIGURABLE [AI-DEFAULT] | Policy (DEC-04) |
| BR-07 | เรื่อง/หัวคอลัมน์เดือนสร้างจากเดือนเริ่ม + ระยะ (config) · ผู้ผลิตในหัวคอลัมน์จาก config | CONFIGURABLE | Config (DEC-04) |
| BR-08 | สินค้า/ขนาดบรรจุ/Pack อ่านจาก master และ snapshot ตอนบันทึก | FIXED | Master (แบบ 2) |
| BR-09 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | FIXED | DOA (BR-DOA-02) |
| BR-10 | ไม่ผ่าน/ไม่อนุมัติ → draft เลขเดิม · resolve ใหม่ตอนส่งรอบถัดไป | FIXED | DEC-08 |
| BR-11 | ออกเลขตอนบันทึกครั้งแรก · no-gap ✗ | CONFIGURABLE | DOCCFG (DEC-10) |
| BR-12 | ร่างเห็นเฉพาะเจ้าของ (+ admin) · ผู้รับเห็นเมื่ออนุมัติแล้ว | FIXED | Visibility #109 (DEC-09) |
| BR-13 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic ไม่ fix) · แถวละ ≤4 · คำตัดสินตาม role | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-14 | PDF ≥ 13 แถว · 2 หน้า A4 แนวตั้ง (หน้า 1 ≤14 แถว · หน้าต่อ ≤14 แถว + ลงชื่อ) | CONFIGURABLE (print_config) | DEC-05 |
| BR-15 | ป้าย/ถ้อยคำตามกระดาษ 1:1 รวม "ขอแสดงความนับถือ" · form_code FM-PRO-12 | FIXED | DEC-06 · DEC-16 |

| VR | ช่อง | เงื่อนไข | ข้อความ |
|---|---|---|---|
| VR-01 | addressee · req_start_month · avg_period_from/to · stock_as_of | required | เลือกผู้รับใบแจ้ง / เลือกเดือนเริ่ม / เลือกเดือนเริ่มของ Period / เลือกวันที่ยอด STOCK |
| VR-02 | avg_period_from ≤ avg_period_to | บล็อก | เดือนเริ่มต้องไม่หลังเดือนสิ้นสุด |
| VR-03 | lines | ≥1 แถว · สินค้า/เดือน 1–3 required · ≥0 · สินค้าไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในใบแล้ว |
| VR-04 | slot ผู้พิจารณา | ทุกขั้นต้องเลือก · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | เหตุผล ไม่ผ่าน/ไม่อนุมัติ/ยกเลิก | required | กรุณาระบุเหตุผล |

### 8.5 ระดับความยืดหยุ่น
BR-02/04/05/06 → ✅ Admin Panel (นโยบายเอกสาร — ระดับเตือน/บล็อก) · BR-03/07 → ✅ ProductionNoticeConfig (ช่วงเฉลี่ย · ระยะ · ผู้ผลิต) · BR-11 → ✅ F-DOCCFG · BR-13 → ✅ DOA กลาง · BR-14 → ✅ print_config (F-DOCCFG) · 🤖 ไม่มีค่าระดับสูงที่ AI ตัดสินเอง นอกจาก DEC AI-DEFAULT (OQ-02)

## 9. Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | สินค้าใหม่ไม่มียอดขาย | Avg = 0 · ไม่เตือน (DEC-17) |
| EC-02 | ช่วงความต้องการซ้ำ | เตือน + เลขที่ใบเดิม · ใบใหม่ REV.+1 |
| EC-03 | รายการ > 28 แถว | PDF เพิ่มหน้าใบต่อทีละ 14 แถว (page_total ตามจริง) · ลงชื่อหน้าสุดท้าย |
| EC-04 | ผู้จัดทำเป็นผู้ตรวจสอบเอง | slot ว่าง ต้องเลือกคนอื่น (BR-DOA-04) |
| EC-05 | แก้ DOA ระหว่างใบรออนุมัติ | ใบเดิมใช้สาย snapshot |
| EC-06 | ส่ง/อนุมัติชนกัน (stale) | 409 → toast รีเฟรช สถานะไม่เปลี่ยน |
| EC-07 | แบบเอกสารปิดใช้ (F-DOCCFG) | ปุ่มสร้าง disabled + แถบแดง |
| EC-08 | ข้อมูลสินค้า/ยอดขายเปลี่ยนภายหลัง | เอกสารใช้ snapshot ตอนบันทึก |
| EC-09 | STOCK ≥ ความต้องการเดือน 1 | ยอดสั่งซื้อ = 0 (ไม่ติดลบ) |
| EC-10 | STOCK ว่าง | เตือนทุกจอ · คิดเป็น 0 |
| EC-11 | ช่วงเดิมถูกยกเลิกแล้ว | ไม่นับใน REV. |

## 10. Value Stream & Downstream Impact
Positioning: Sales/Product Planning — ยอดขายจริง (Sales history) → **แจ้งความต้องการผลิต 3 เดือน (feature นี้)** → ผู้ผลิต WPP วางแผนผลิต [นอกระบบรอบนี้]
| ปลายทาง | ข้อมูล | Trigger | หมายเหตุ |
|---|---|---|---|
| ผู้รับ (เรียน) | ใบแจ้ง + ยอดสั่งซื้อรวม | approved | ENG-NOTIFY `pdr_issued_to_addressee` — ผู้รับเริ่มวางแผนผลิต |
| ระบบวางแผนผลิต / จัดซื้อ | รายการ + ยอดสั่งซื้อ | approved | **ปิดรอบนี้ (DEC-02)** — ประกาศ event `pdr.approved` ใน FRD ไม่ยิง |
| F-DOCCFG / ENG-DOC-STORE | PDF snapshot | approved_final | เก็บสำเนา |
| ENG-NOTIFY | pdr_cancelled | pending→cancelled | ผู้พิจารณาขั้นปัจจุบันรู้ว่าไม่ต้องพิจารณา |

## 11. Delivery
Phase 1 = ทุกอย่างใน §2.1 · Phase 2 (เสนอ) = นำเข้าความต้องการจาก Excel · STOCK จาก Inventory 4.0 · ส่งต่อใบสั่งผลิต/สั่งซื้อ

## 12. Dev Summary "ใบสั่ง"
- Config: DOA entry F-TMP-004 (2 ขั้น) · doc_type PDR (F-DOCCFG + print_config) · ProductionNoticeConfig (avg_windows · horizon_months · default_producer) · ระดับเตือน BR-02/06
- Declaration: DOA_BRIEF · NTF_BRIEF · DOCCFG_BRIEF · MDOC_BRIEF (ฉบับจริงหลัง FRD)
- Screen Inventory: P-01 รายการ · P-02 สร้าง/แก้ (drawer wide 3 ขั้น · การ์ดหัว + ตารางสินค้า + แถวแก้ไขกาง) · P-03 ดู (drawer 4 แท็บ) · M-01..05 modal ส่ง/ตัดสิน/ไม่ผ่าน/ยกเลิก/ทิ้งข้อมูล
- UI Signals: เอกสาร + พิมพ์ + ลายเซ็น = ใช่ · Q-form · ไม่มี NON-STANDARD

## 13. Open Questions
| OQ | คำถาม | เจ้าของ | Block? |
|---|---|---|---|
| OQ-01 | ตัวชี้วัดความสำเร็จ | ลูกค้า | ไม่ |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC-01..11 (AI-DEFAULT) — โดยเฉพาะสูตรยอดสั่งซื้อจากเดือนที่ 1 · สาย 2 ขั้น · ผู้รับเห็นใบเมื่ออนุมัติ | Strike → ลูกค้า | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยังไม่อยู่ใน DOA master · role-mgr-sales ใช้แทน "ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า" ได้ไหม | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | feature ใหม่ "ใบแจ้งการผลิตสินค้า" ยังไม่อยู่ใน FEATURE_REGISTRY — วางใต้ Sales หรือ Production/Supply Planning | พี่เบิร์ด | ก่อน dev |
| OQ-05 | STOCK ดึงจาก Inventory ได้เมื่อไร · ณ คลังไหน | ลูกค้า + ทีม Inventory | ไม่ |
| OQ-06 | Product Master มีขนาดบรรจุแบบข้อความ (Pack Size) หรือไม่ · ยอดขายจริงรายเดือนอ่านจากไหน | Strike | ก่อน dev |
| OQ-07 | รหัส PDR · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | ยอดสั่งซื้อควรคิดจาก Total 3 เดือน หรือเดือนที่ 1 ตามต้นฉบับ | ลูกค้า | ไม่ (ใช้ตามต้นฉบับ) |

## 14. Security & Compliance
Preset: Standard Internal · PII: ชื่อผู้จัดทำ/ผู้รับ (snapshot) — ข้อมูลตัวอย่างใน prototype เป็นข้อมูลสมมติ (ชื่อบุคคลในไฟล์ลูกค้าไม่นำมาใช้) · ยอดขายเฉลี่ย = Internal · Audit append-only ทุก action · SoD ผู้จัดทำ≠ผู้พิจารณา · ไฟล์แนบตาม file_policy Document Center (≤20MB)

## 15. Health Check / Monitoring
SLA ต่อขั้น: ไม่กำหนดรอบนี้ (→ OQ-01) · KPI เสนอ: ใบที่ยังไม่อนุมัติก่อนเดือนเริ่ม · จำนวน REV. ต่อช่วง · Widget: ยอดสั่งซื้อรวมต่อเดือนต่อผู้ผลิต

## Appendix — Screen List
P-01 `#/pdr` · P-02 `#/pdr/create` · `#/pdr/edit/:id` · P-03 `#/pdr/view/:id`

---

## AI REVIEW REPORT — BRD Generator Full (Prebrief Mode · Lane)
BRD: BRD-TMP-004-001 — ใบแจ้งการผลิตสินค้า · ประเภท New Feature · วันที่ตรวจ 2026-10-11

| ข้อ | ผล | หมายเหตุ |
|---|:-:|---|
| C01 Objective | ✅ | §1.2 |
| C02 Roles | ✅ | §3 |
| C03 Scope In/Out | ✅ | §2 |
| C04 Journey | ✅ | §4 |
| C05 Story ไม่มี "และ" | ✅ | S-01..S-10 |
| C06 AC | ✅ | §6 |
| C07 Data ตามกระดาษ | ✅ | §5 (22 ช่อง) |
| C08 State | ✅ | §7 |
| C09 Rules | ✅ | §8 |
| C10 Tag ครบ | ✅ | BR-01..15 |
| C11 Validation | ✅ | VR-01..05 |
| C12 Edge case | ✅ | EC-01..11 |
| C13 Edge ครบหมวด | ✅ | data/permission/concurrency/config/print/formula |
| C14 Value stream | ✅ | §10 |
| C15 Delivery | ✅ | §11 |
| C16 Dev summary | ✅ | §12 |
| C17 Security | ✅ | §14 |
| C18 WARNING มีแผน | ✅ | OQ ระบุเจ้าของ |
| C19 ใบสั่งครบ | ✅ | §12 |
| C20 Scope Lock | ✅ | DEC-01..17 ครบ + OQ-02 รอใบเซ็น (Prebrief Mode) |
| C21 Value Stream | ✅ | ทุกแถวตอบ "แล้วไงต่อ" |
| C22 ตัวชี้วัด | ✅ | ไม่มีใน input → OQ-01 (ไม่แต่งตัวเลข · Prebrief Mode) |
| C23 §8.5 marker | ✅ | |
| PE01 COSO ทุก step | ✅ | |
| PE02 SoD | ✅ | BR-DOA-04 |
| PE03 Security preset | ✅ | |
| PE04 SLA/KPI | ✅ | ระบุ "ไม่กำหนดรอบนี้" + OQ-01 |
| PE05 Cross-section | ✅ | BR↔EC↔AC |

ผ่าน 28/28 · **สถานะ: ✅ APPROVED** → พร้อมเข้า frd-generator-v6
