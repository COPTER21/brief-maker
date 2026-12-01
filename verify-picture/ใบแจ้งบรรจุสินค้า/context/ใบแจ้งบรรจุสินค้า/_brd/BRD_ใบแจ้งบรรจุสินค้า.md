# BRD: ใบแจ้งบรรจุสินค้า (Product Requirement)

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-003-001 |
| Feature | F-TMP-003 ใบแจ้งบรรจุสินค้า (รหัส feature ชั่วคราว) |
| ชื่อเรียกอื่น | Product Requirement (MEMORANDUM) — ถ้อยคำในเนื้อกระดาษ |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | Sales (ผลิตภัณฑ์/ส่งเสริมการค้า → แจ้งฝ่ายผลิต) · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Customer | แบบฟอร์ม FM-PRO-011 Rev.00 : 01/07/2569 (ชื่อไฟล์ใช้ FM-PRO-11) |
| Request | REQ-TMP-003 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-003_v2 · FORM_SPEC.json (22 ช่อง) · DECISIONS.lock (19 DEC · พร้อมเริ่มทำ) · feature.html (audit FAIL 0 · e2e 21/21) |
| Created / Updated | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์และส่งเสริมการค้าแจ้งความต้องการบรรจุ/ผลิตสินค้าล่วงหน้า 3 เดือนถึงฝ่ายผลิต (โรงงาน) ด้วย Excel แบบ MEMORANDUM (FM-PRO-011) 1 ชีตต่อกลุ่มผลิตภัณฑ์ — ยอดสต็อกและยอดต้องการดึงด้วย VLOOKUP จากไฟล์ภายนอก (FM-PD-09 บน SharePoint) · ไม่มีเลขที่เอกสาร · ลงนามผู้จัดทำ/ผู้ตรวจสอบ/ผู้อนุมัติด้วยภาพลายเซ็น · ครั้งที่แก้ไข (REV.) พิมพ์เองในหัวเรื่อง · ฟุตเตอร์บางชีตยังเป็นรหัสฟอร์มเก่า (FM-PD-16) · ฝ่ายผลิตไม่รู้ว่าใบไหนอนุมัติแล้ว
### 1.2 เป้าหมาย
1. ขึ้นแบบฟอร์มเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 · PDF หน้าตาแบบเดิม (Replica · 2 หน้า A4)
2. เลือกสินค้า (Item Code → รายการสินค้า · Pack Size) และผู้รับจากข้อมูลหลัก (อ่านอย่างเดียว) · Total/Period/เรื่อง คำนวณให้
3. ผ่านผู้ตรวจสอบและผู้อนุมัติตามสาย DOA กลาง · อนุมัติครบแล้วแจ้งผู้รับบันทึก (ช่อง "เรียน") อัตโนมัติ · ประวัติ append-only
4. ส่งออก CSV ระดับรายการสินค้าเพื่อวางแผนต่อ
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข) · เสนอให้ลูกค้าเลือก: เวลาตั้งแต่ส่งถึงอนุมัติครบ · % ใบที่ถูกส่งกลับแก้ไข · ความคลาดเคลื่อนยอดต้องการ vs ยอดผลิตจริง
### 1.4 ที่มา
แบบฟอร์มลูกค้า (xlsx 3 ชีต: RP_Sugar = ฉบับหลัก footer FM-PRO-011 · WPP_Tissue = ฟอร์มเดียวกันกลุ่มทิชชู · WPP_FACTORY = ชีตซ่อนมีข้อมูลจริง) → FORM_SPEC 22 ช่อง (หัว MEMORANDUM 11 + รายการ 11 คอลัมน์) + ลงนาม 3 จุด · gate 10 หมวดตอบอัตโนมัติ (โหมดไม่เฝ้า) = AI-DEFAULT ทุกหมวด

## 2. Scope
### 2.1 In Scope
- รายการใบแจ้งบรรจุ (ค้นหา · กรอง สถานะ/รอบ/กลุ่มผลิตภัณฑ์ · แบ่งหน้า 10/25/50 · CSV ระดับรายการสินค้า)
- สร้าง/แก้ร่าง wizard 3 ขั้น (ข้อมูลหลักใบแจ้งบรรจุ › เอกสารแนบ › ตรวจสอบและยืนยัน) · รายการสินค้าไม่จำกัดแถว
- หัว MEMORANDUM: เดือนแรกของรอบ (→ Period · MM/YY 3 เดือน · ปี) · เรียน · กลุ่มผลิตภัณฑ์ · All Stock ณ วันที่ · จาก/วันที่ ระบบใส่ · เรื่อง สร้างอัตโนมัติ (REV.nn)
- รายการ: Status (4 ค่า) · Item Code → รายการสินค้า/Pack Size · All Stock · จำนวนต้องการ 3 เดือน · Total (คำนวณ) · REV. · Remarks
- ดูรายละเอียด 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ)
- ส่งอนุมัติ DOA dynamic (ค่าเริ่ม 2 ขั้น: ผู้ตรวจสอบ → ผู้อนุมัติ · เลือกคนต่อขั้น) · ไม่ผ่าน/ไม่อนุมัติ → กลับร่างเลขเดิม (REV. +1) · ยกเลิก (เหตุผลบังคับ)
- เตือน (ไม่บล็อก): Item Code ซ้ำในใบเดียวกัน · รายการที่ไม่มีจำนวนต้องการ · บล็อก: จำนวนติดลบ/ไม่ใช่จำนวนเต็ม
- แนบไฟล์ระดับเอกสาร · PDF FM-PRO-011 Replica ทุกสถานะ · เลขที่ PKR จาก ENG-DOC-NUM · แจ้งผู้รับเมื่ออนุมัติครบ (pkr_issued)
### 2.2 Out of Scope
- วางแผนการผลิต/สั่งผลิต/ตัดสต็อก (ไม่ส่งต่อระบบอื่น · DEC-01/02) · ดึงยอด forecast FM-PD-09 อัตโนมัติ
- ยอด All Stock จาก Inventory (ยังไม่มีในระบบ → ผู้ใช้กรอก · OQ-05) · ทำซ้ำเอกสาร · ประกาศ (DEC-11)
- แถวคั่นสีเทา/ไฮไลต์สีในต้นฉบับ (แสดงผลเท่านั้น · DEC-19)
### 2.3 Assumptions
- Product (F-PRODUCT-MASTER-001) มี Item Code · ชื่อ · Pack Size · กลุ่ม (ItemCategory) · Employee (F-EMP-001) มีผู้รับฝ่ายผลิต
- 1 ใบ = 1 กลุ่มผลิตภัณฑ์ × 1 รอบ 3 เดือน (ตามชีตต้นฉบับ)
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา |
|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ใน FRD แต่ไม่ยิง) | AI-DEFAULT |
| DEC-03 | G2 | DOA dynamic · ค่าเริ่ม 2 ขั้น role-line-manager (ผู้ตรวจสอบ) → role-mgr-sales (ผู้อนุมัติ) · ไม่มีวงเงิน | AI-DEFAULT |
| DEC-04 | G3 | Total = เดือนที่ 1+2+3 (ระบบคำนวณ) · เดือน 2/3 = เดือน 1 +1/+2 · ติดลบ = บล็อก · Item ซ้ำ/แถวไม่มีจำนวน = เตือน · เรื่องเติมอัตโนมัติ | AI-DEFAULT |
| DEC-05 | G4 | ไม่จำกัดแถว · PDF ≥ 37 แถวตามกระดาษ | AI-DEFAULT |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง | AI-DEFAULT |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ข้อความ "ส่งในระบบ/พิจารณาในระบบ" ไม่ใช้ภาพ | AI-DEFAULT |
| DEC-08 | G7 | ไม่อนุมัติ = กลับร่างเลขเดิม · ยกเลิกได้ เจ้าของ + admin role · ร่าง/รออนุมัติ · เหตุผลบังคับ | AI-DEFAULT |
| DEC-09 | G8 | เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role ของหน่วยงานเจ้าของเห็นทั้งหมด | AI-DEFAULT |
| DEC-10 | G9 | ออกเลขตอนบันทึกครั้งแรก · รหัส PKR | AI-DEFAULT |
| DEC-11 | G10 | แนบไฟล์ ✓ · CSV ✓ · ทำซ้ำ ✗ · ประกาศ ✗ | AI-DEFAULT |
| DEC-12 | VALID | form_code ยึด FM-PRO-011 Rev.00 : 01/07/2569 (ไม่ใช้ FM-PD-16 เก่า) | FORM_SPEC |
| DEC-13 | VALID | ชื่อเอกสาร = หัวกระดาษ "ใบแจ้งบรรจุสินค้า" · Product Requirement = alias · ถ้อยคำคง 1:1 | FORM_SPEC |
| DEC-14 | VALID | เรื่อง: แก้แม่แบบ MMYYY → "MM/YYYY - MM/YYYY" | FORM_SPEC |
| DEC-15 | VALID | Pack Size ดึงจาก Product master เป็นข้อความ · ห้ามตัวเลขติดลบ | FORM_SPEC |
| DEC-16 | VALID | Item Code ซ้ำในใบเดียวกัน = เตือน | FORM_SPEC |
| DEC-17 | VALID | จำนวนต้องการ ≥ 0 · Total = ผลรวม 3 เดือน · แถวต้องมีอย่างน้อย 1 เดือน > 0 (เตือน) | FORM_SPEC |
| DEC-18 | VALID | ข้อมูลบุคคลในชีตลูกค้า (pdpa) ห้ามเป็นข้อมูลตัวอย่าง | FORM_SPEC |
| DEC-19 | VALID | แถวคั่นสีเทา/ไฮไลต์ = แสดงผล ไม่ใช่ช่องกรอก · เรียงตาม Status | FORM_SPEC |

## 3. Roles & Permissions (COSO)
| Role | COSO | ทำอะไร |
|---|---|---|
| ผู้จัดทำ (เจ้าหน้าที่ผลิตภัณฑ์/ส่งเสริมการค้า) | Maker | สร้าง/แก้ร่าง · ส่ง · ยกเลิกของตัวเอง (ร่าง/รออนุมัติ) |
| role-line-manager (ผู้ตรวจสอบ) | Checker | ขั้น 1 ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ |
| role-mgr-sales (ผู้อนุมัติ) | Approver | ขั้น 2 อนุมัติ / ไม่อนุมัติ |
| ผู้รับบันทึก (ช่อง "เรียน" ฝ่ายผลิต) | Receiver | ได้รับแจ้งเมื่ออนุมัติครบ (pkr_issued) · ไม่มีสิทธิ์ตัดสิน (OQ-06 สิทธิ์ดูใบ) |
| admin role หน่วยงานเจ้าของ (เจ้าหน้าที่ควบคุมเอกสาร) | Monitor | เห็นทั้งหมด · ยกเลิกได้ · CSV |

| Action | Maker | ผู้ตรวจสอบ | ผู้อนุมัติ | Admin |
|---|:-:|:-:|:-:|:-:|
| ดูใบ | ของตน | หลังส่ง (อยู่ในสาย) | หลังส่ง (อยู่ในสาย) | ทั้งหมด |
| สร้าง/แก้ร่าง | ✓ ของตน | – | – | – |
| ตัดสินขั้น | – | ขั้น 1 | ขั้น 2 | – |
| ยกเลิก | ✓ ของตน | – | – | ✓ |
SoD: ผู้จัดทำพิจารณาใบตัวเองไม่ได้ (BR-DOA-04)

## 4. User Journey
### 4.1 Happy Path
1. ผู้จัดทำ: สร้าง → เลือกเดือนแรกของรอบ (ระบบเติม Period · MM/YY 3 เดือน · เรื่อง) → เลือกผู้รับ (เรียน) · กลุ่มผลิตภัณฑ์ · วันที่ยอดสต็อก → เพิ่มรายการ (Status · Item Code · All Stock · จำนวน 3 เดือน · REV. · Remarks — Total คำนวณสด) → แนบไฟล์ → บันทึก (ได้เลข PKR) → ส่ง เลือกคนต่อขั้น
2. ขั้น 1 ผู้ตรวจสอบ "ตรวจสอบแล้ว" → ขั้น 2 ผู้อนุมัติ "อนุมัติ" → **อนุมัติแล้ว** · แจ้งผู้รับ (pkr_issued) · PDF เก็บสำเนา (approved_final)
### 4.2 Alternative
- ไม่ผ่านการตรวจสอบ / ไม่อนุมัติ → กลับร่างเลขเดิม + เหตุผล + REV. +1 → ผู้จัดทำแก้แล้วส่งใหม่ (resolve สายใหม่)
- Item Code ซ้ำ / แถวไม่มีจำนวน → เตือนในฟอร์ม ตรวจสอบ และรายละเอียด · บันทึกได้
- เปลี่ยนกลุ่มผลิตภัณฑ์ → สินค้าที่ไม่อยู่ในกลุ่มถูกล้าง ต้องเลือกใหม่
- ยกเลิก (ร่าง/รออนุมัติ) โดยเจ้าของหรือ admin
```mermaid
flowchart LR
A[ร่าง] -->|ส่ง| B[รออนุมัติ ขั้น1 ผู้ตรวจสอบ]
B -->|ตรวจสอบแล้ว| C[ขั้น2 ผู้อนุมัติ]
C -->|อนุมัติ| E[อนุมัติแล้ว → แจ้งผู้รับ]
B & C -->|ไม่ผ่าน/ไม่อนุมัติ REV+1| A
A & B & C -->|ยกเลิก| X[ยกเลิก]
```

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
### 5.1 packing_requirement (header)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| (เลขที่ — ระบบ) | doc_no | text | auto ENG-DOC-NUM (PKR) | ✓ |
| Product Requirement …… | requirement_year | int (พ.ศ.) | auto จาก req_month_1 | ✓ |
| Period : | period_label | text | computed req_month_1 – req_month_3 | ✓ |
| วันที่ | doc_date | date | auto (วันบันทึก) | ✓ |
| เรียน | to_employee_id → snapshot name/position | ref | system Employee F-EMP-001 (PII) | ✓ |
| จาก | employee_id → snapshot name/position/dept | ref | system Employee (ผู้จัดทำ) | ✓ |
| เรื่อง | subject | text | computed (DEC-14) "Product Requirement as of "MM/YYYY - MM/YYYY" REV.nn" | ✓ |
| กลุ่มผลิตภัณฑ์สินค้า… | item_category_id → name snapshot | ref | system ItemCategory | ✓ |
| All Stock …./…./…. | stock_as_of | date | user | – |
| TOTAL REQ. MM/YY (1) | req_month_1 | YYYY-MM | user | ✓ |
| MM/YY (2) · (3) | req_month_2 · req_month_3 | YYYY-MM | computed +1/+2 | ✓ |
| (REV. ของใบ) | revision_no | int | auto (+1 เมื่อถูกส่งกลับ) | ✓ |
| + DOA fields | approval_status · doa_ref · approval_chain (jsonb snapshot) · approved_by · approved_at | | DOA | |
| + returned_reason · returned_by · returned_at · cancel_reason | | | DEC-08 | |
### 5.2 packing_requirement_line (repeat group 37 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| Status | line_status | enum Regular / New-Item / Repackaged / Supply Clearance | user | ✓ |
| Item Code | product_id → product_code snapshot | ref | system F-PRODUCT-MASTER-001 | ✓ |
| รายการสินค้า | item_name | text snapshot | system Product.name | ✓ |
| Pack Size | pack_size | text snapshot | system Product (DEC-15) | ✓ |
| All Stock | stock_qty | int ≥0 | user (ระหว่างยังไม่มี Inventory) | – |
| MM/YY ×3 | qty_m1 · qty_m2 · qty_m3 | int ≥0 | user | – |
| Total | qty_total | int | computed qty_m1+qty_m2+qty_m3 | ✓ |
| REV. | line_rev | text | user | – |
| Remarks | remarks | text | user | – |
### 5.3 attachments → Document Center (ไฟล์ระดับเอกสาร)

## 6. User Stories
| ID | Story | AC หลัก |
|---|---|---|
| S-01 | ผู้จัดทำสร้างใบแจ้งบรรจุของรอบ 3 เดือน | เลือกเดือนแรก/เรียน/กลุ่ม บังคับ · ≥1 รายการ · บันทึกได้เลข PKR |
| S-02 | ระบบเติม Period · MM/YY · เรื่อง ให้อัตโนมัติ | เปลี่ยนเดือนแรก → หัวคอลัมน์ + เรื่องเปลี่ยนตาม · REV.nn ตามครั้งที่ส่งกลับ |
| S-03 | ผู้จัดทำบันทึกจำนวนต้องการทีละสินค้า | Item Code จาก master ในกลุ่มที่เลือก · Total คำนวณสด · ไม่จำกัดแถว |
| S-04 | ระบบกันจำนวนผิด | ติดลบ/ไม่ใช่จำนวนเต็ม = บล็อกพร้อมข้อความ · Item ซ้ำ/แถวไม่มีจำนวน = เตือน |
| S-05 | ผู้จัดทำส่งอนุมัติ | slot ต่อขั้นค่าเริ่มจาก DOA · ผู้จัดทำไม่อยู่ในรายชื่อ · บังคับเลือกครบ |
| S-06 | ผู้ตรวจสอบตัดสินขั้น 1 | ปุ่มเฉพาะผู้พิจารณาขั้นปัจจุบัน · "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" |
| S-07 | ผู้อนุมัติตัดสินขั้น 2 | "อนุมัติ / ไม่อนุมัติ" · ไม่อนุมัติบังคับเหตุผล → กลับร่าง REV.+1 |
| S-08 | ผู้รับบันทึกได้รับแจ้งเมื่ออนุมัติครบ | pkr_issued in-app+email ถึงคนในช่อง "เรียน" |
| S-09 | พิมพ์/ดาวน์โหลด PDF FM-PRO-011 | ทุกสถานะ 2 หน้าเท่ากัน · ≥37 แถว · ลายเซ็น = ผู้จัดทำ + 1 ช่องต่อขั้น DOA |
| S-10 | ยกเลิกเอกสาร | เจ้าของ/admin · ร่างหรือรออนุมัติ · เหตุผลบังคับ |
| S-11 | admin ดูทุกใบ + ส่งออก CSV | 1 แถว CSV ต่อ 1 รายการสินค้า ตามตัวกรอง |

## 7. Status & Lifecycle
| จาก | Action | ไป | ใคร |
|---|---|---|---|
| — | บันทึกครั้งแรก | draft | Maker |
| draft | ส่ง | pending (ขั้น 1) | Maker |
| pending | อนุมัติขั้น n<N | pending (ขั้น n+1) | ผู้พิจารณาขั้น n |
| pending | อนุมัติขั้น N | approved (+ pkr_issued) | ขั้น N |
| pending | ไม่ผ่าน/ไม่อนุมัติ | draft (เลขเดิม · returned_* · revision_no+1) | ผู้พิจารณาขั้นปัจจุบัน |
| draft / pending | ยกเลิก | cancelled | Maker / Admin |
approved = ล็อกแก้ไข (ไม่มียกเลิก)

## 8. Business Rules + Validation
| ID | Rule | Tag | Type |
|---|---|:-:|---|
| BR-01 | qty_total = qty_m1 + qty_m2 + qty_m3 (ระบบคำนวณ แก้ไม่ได้) | FIXED | Calculation (DEC-04 · DEC-17) |
| BR-02 | req_month_2 = req_month_1 + 1 · req_month_3 = req_month_1 + 2 · period_label/requirement_year จาก req_month_1 | FIXED | Calculation (DEC-04) |
| BR-03 | subject = Product Requirement as of "MM/YYYY - MM/YYYY" REV.{revision_no:00} | FIXED | Format (DEC-14) |
| BR-04 | จำนวน (stock/qty) ต้องเป็นจำนวนเต็ม ≥ 0 — ผิด = บล็อก | FIXED | Validation (DEC-17) |
| BR-05 | Item Code ซ้ำในใบเดียวกัน = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | Validation (DEC-16) |
| BR-06 | รายการที่จำนวน 3 เดือนรวม = 0 = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | Validation (DEC-17) |
| BR-07 | สินค้า/ผู้รับ/กลุ่ม อ่านจาก master และ snapshot ลงเอกสารตอนบันทึก · สินค้าต้องอยู่ในกลุ่มที่เลือก | FIXED | Master (แบบ 2 · DEC-15) |
| BR-08 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | FIXED | DOA (BR-DOA-02) |
| BR-09 | ไม่ผ่าน/ไม่อนุมัติ → draft เลขเดิม · revision_no +1 · resolve ใหม่ตอนส่งรอบถัดไป | FIXED | DEC-08 |
| BR-10 | ออกเลขตอนบันทึกครั้งแรก · no-gap ✗ | CONFIGURABLE | DOCCFG (DEC-10) |
| BR-11 | ร่างเห็นเฉพาะเจ้าของ (+ admin) | FIXED | Visibility #109 (DEC-09) |
| BR-12 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic ไม่ fix) · แถวละ ≤4 · คำตัดสินตาม role | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-13 | PDF ≥ 37 แถว · 2 หน้า A4 แนวตั้ง (หน้า 1 ≤24 แถว · หน้าต่อ ≤24 แถว + ลงชื่อ) | CONFIGURABLE (print_config) | DEC-05 |
| BR-14 | ป้าย/ถ้อยคำตามกระดาษ 1:1 (MEMORANDUM · Please schedule production as follows : · ขอแสดงความนับถือ) · form_code FM-PRO-011 | FIXED | DEC-06 · DEC-12/13 |
| BR-15 | อนุมัติครบ → แจ้งผู้รับช่อง "เรียน" (pkr_issued) ผ่าน ENG-NOTIFY | FIXED | NTF (DEC-02 ไม่ส่งข้อมูลต่อระบบ) |

| VR | ช่อง | เงื่อนไข | ข้อความ |
|---|---|---|---|
| VR-01 | req_month_1 | required | เลือกเดือนแรกของรอบ |
| VR-02 | to_employee_id | required | เลือกผู้รับบันทึก |
| VR-03 | item_category_id | required | เลือกกลุ่มผลิตภัณฑ์ |
| VR-04 | lines | ≥1 แถว · Status/Item Code required | กรอกช่องที่มี * ให้ครบ |
| VR-05 | stock_qty · qty_m1..3 | จำนวนเต็ม ≥ 0 | จำนวนต้องเป็นจำนวนเต็มไม่ติดลบ |
| VR-06 | slot ผู้พิจารณา | ทุกขั้นต้องเลือก · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-07 | เหตุผล ไม่ผ่าน/ไม่อนุมัติ/ยกเลิก | required | กรุณาระบุเหตุผล |

### 8.5 ระดับความยืดหยุ่น
BR-05/06 → ✅ Admin Panel (นโยบายเอกสาร — ระดับเตือน/บล็อก) · BR-10 → ✅ F-DOCCFG · BR-12 → ✅ DOA กลาง · BR-13 → ✅ print_config (F-DOCCFG) · ชุดค่า Status → ✅ master (OQ-07) · 🤖 ไม่มีค่าระดับสูงที่ AI ตัดสินเอง นอกจาก DEC AI-DEFAULT (OQ-02)

## 9. Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | รายการ > 48 แถว | PDF เพิ่มหน้าใบต่อทีละ 24 แถว (page_total ตามจริง) · ลงชื่อหน้าสุดท้าย |
| EC-02 | Item Code ซ้ำในใบ | เตือนทุกจอ (DEC-16) · บันทึกได้ |
| EC-03 | Supply Clearance จำนวน 0 ทุกเดือน | เตือน "ยังไม่มีจำนวนต้องการ" · บันทึกได้ |
| EC-04 | ใส่จำนวนติดลบ / ทศนิยม | บล็อก VR-05 (ต้นฉบับเคยมีสูตรอ้างแถวติดลบ) |
| EC-05 | เปลี่ยนกลุ่มผลิตภัณฑ์หลังเลือกสินค้า | ล้าง Item Code ที่ไม่อยู่ในกลุ่ม → ต้องเลือกใหม่ |
| EC-06 | รอบข้ามปี (11/2569 – 01/2570) | Period/MM/YY ข้ามปีถูกต้อง · requirement_year = ปีของเดือนแรก |
| EC-07 | ผู้จัดทำเป็นผู้ตรวจสอบเอง | slot ว่าง ต้องเลือกคนอื่น (BR-DOA-04) |
| EC-08 | แก้ DOA ระหว่างใบรออนุมัติ | ใบเดิมใช้สาย snapshot |
| EC-09 | ส่ง/อนุมัติชนกัน (stale) | 409 → toast รีเฟรช สถานะไม่เปลี่ยน |
| EC-10 | แบบเอกสารปิดใช้ (F-DOCCFG) | ปุ่มสร้าง disabled + แถบแดง |
| EC-11 | สินค้า/ผู้รับถูกแก้ใน master ภายหลัง | เอกสารใช้ snapshot ตอนบันทึก |

## 10. Value Stream & Downstream Impact
Positioning: Sales & Marketing → Production — ยอดขาย/Forecast ช่องทาง (นอกระบบ FM-PD-09) → **แจ้งความต้องการบรรจุ 3 เดือน (feature นี้)** → [ฝ่ายผลิตวางแผน/บรรจุ — นอกระบบรอบนี้]
| ปลายทาง | ข้อมูล | Trigger | หมายเหตุ |
|---|---|---|---|
| วางแผนการผลิต (MPS/ใบสั่งผลิต) | รายการ + จำนวน 3 เดือน | approved | **ปิดรอบนี้ (DEC-02)** — ประกาศ event `pkr.approved` ใน FRD ไม่ยิง |
| ENG-NOTIFY | pkr_issued (ผู้รับช่อง เรียน) · pkr_cancelled | approved · pending→cancelled | ฝ่ายผลิตรู้ทันทีเมื่ออนุมัติครบ |
| F-DOCCFG / ENG-DOC-STORE | PDF snapshot | approved_final | เก็บสำเนา |
| Inventory (ยังไม่มี) | All Stock | — | อนาคตดึง on_hand ณ stock_as_of (OQ-05) |

## 11. Delivery
Phase 1 = ทุกอย่างใน §2.1 · Phase 2 (เสนอ) = ดึง All Stock จาก Inventory + ยอด forecast อัตโนมัติ + ส่งต่อแผนการผลิต (FM-PRO-12 ใบแจ้งการผลิตสินค้า)

## 12. Dev Summary "ใบสั่ง"
- Config: DOA entry F-TMP-003 (2 ขั้น) · doc_type PKR (F-DOCCFG + print_config) · ระดับเตือน BR-05/06 · ชุดค่า Status
- Declaration: DOA_BRIEF · NTF_BRIEF (pkr_cancelled · pkr_issued) · DOCCFG_BRIEF · MDOC_BRIEF (ฉบับจริงหลัง FRD)
- Screen Inventory: P-01 รายการ · P-02 สร้าง/แก้ (drawer wide 3 ขั้น · หัว MEMORANDUM + ตารางรายการ + แถวแก้ไขกาง + การ์ดสรุปสด) · P-03 ดู (drawer 4 แท็บ) · M-01..05 modal ส่ง/ตัดสิน/ไม่ผ่าน/ยกเลิก/ทิ้งข้อมูล
- UI Signals: เอกสาร + พิมพ์ + ลายเซ็น = ใช่ · Q-form · ไม่มี NON-STANDARD

## 13. Open Questions
| OQ | คำถาม | เจ้าของ | Block? |
|---|---|---|---|
| OQ-01 | ตัวชี้วัดความสำเร็จ | ลูกค้า | ไม่ |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC-01..11 (AI-DEFAULT) — โดยเฉพาะสาย 2 ขั้น · กลับร่าง REV.+1 · คำ "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" | Strike → ลูกค้า | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยืนยันกับ DOA กลาง · role-mgr-sales ใช้แทน "ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า" ได้ไหม | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | feature ใหม่ "ใบแจ้งบรรจุสินค้า / Product Requirement" ยังไม่อยู่ใน FEATURE_REGISTRY — วางใต้ Sales หรือ Production Planning | พี่เบิร์ด | ก่อน dev |
| OQ-05 | All Stock ดึงจาก Inventory (ยังไม่มี) หรือกรอกเอง · ยอดต้องการดึงจาก FM-PD-09 ได้ไหม | ลูกค้า + Strike | ไม่ |
| OQ-06 | ผู้รับในช่อง "เรียน" ต้องเปิดดูใบในระบบได้ไหม (ตอนนี้ได้แค่แจ้งเตือน) | ลูกค้า | ไม่ |
| OQ-07 | ชุดค่า Status ครบไหม (พบ 4 ค่า · list ต้นฉบับอ้าง 5 ช่อง) | ลูกค้า | ไม่ |
| OQ-08 | รหัส PKR · taxonomy class INT/function_code · เลข REQ จริง | Strike | ก่อน register |

## 14. Security & Compliance
Preset: Standard Internal · PII: ชื่อ/ตำแหน่งผู้รับและผู้จัดทำ (snapshot) — ข้อมูลตัวอย่างใน prototype/แบบพิมพ์เป็นข้อมูลสมมติ (ชีตลูกค้ามีชื่อบุคคลจริง + ภาพลายเซ็น → ไม่นำมาใช้ · DEC-18) · ไม่เก็บภาพลายเซ็น · Audit append-only ทุก action · SoD ผู้จัดทำ≠ผู้พิจารณา · ไฟล์แนบตาม file_policy Document Center (≤20MB)

## 15. Health Check / Monitoring
SLA ต่อขั้น: ไม่กำหนดรอบนี้ (→ OQ-01) · KPI เสนอ: ใบที่ยังไม่อนุมัติก่อนเดือนแรกของรอบ · จำนวนครั้งส่งกลับ (REV.) ต่อรอบ · Widget: จำนวนต้องการรวมต่อกลุ่ม/เดือน

## Appendix — Screen List
P-01 `#/pkr` · P-02 `#/pkr/create` · `#/pkr/edit/:id` · P-03 `#/pkr/view/:id`

---

## AI REVIEW REPORT — BRD Generator Full (Prebrief Mode · Lane)
BRD: BRD-TMP-003-001 — ใบแจ้งบรรจุสินค้า · ประเภท New Feature · วันที่ตรวจ 2026-10-11

| ข้อ | ผล | หมายเหตุ |
|---|:-:|---|
| C01 Objective | ✅ | §1.2 |
| C02 Roles | ✅ | §3 |
| C03 Scope In/Out | ✅ | §2 |
| C04 Journey | ✅ | §4 |
| C05 Story ไม่มี "และ" | ✅ | S-01..S-11 |
| C06 AC | ✅ | §6 |
| C07 Data ตามกระดาษ | ✅ | §5 (22 ช่อง) |
| C08 State | ✅ | §7 |
| C09 Rules | ✅ | §8 |
| C10 Tag ครบ | ✅ | BR-01..15 |
| C11 Validation | ✅ | VR-01..07 |
| C12 Edge case | ✅ | EC-01..11 |
| C13 Edge ครบหมวด | ✅ | data/permission/concurrency/config/print/calc |
| C14 Value stream | ✅ | §10 |
| C15 Delivery | ✅ | §11 |
| C16 Dev summary | ✅ | §12 |
| C17 Security | ✅ | §14 |
| C18 WARNING มีแผน | ✅ | OQ ระบุเจ้าของ |
| C19 ใบสั่งครบ | ✅ | §12 |
| C20 Scope Lock | ✅ | DEC-01..19 ครบ + OQ-02 รอใบเซ็น (Prebrief Mode) |
| C21 Value Stream | ✅ | ทุกแถวตอบ "แล้วไงต่อ" |
| C22 ตัวชี้วัด | ✅ | ไม่มีใน input → OQ-01 (ไม่แต่งตัวเลข · Prebrief Mode) |
| C23 §8.5 marker | ✅ | |
| PE01 COSO ทุก step | ✅ | |
| PE02 SoD | ✅ | BR-DOA-04 |
| PE03 Security preset | ✅ | |
| PE04 SLA/KPI | ✅ | ระบุ "ไม่กำหนดรอบนี้" + OQ-01 |
| PE05 Cross-section | ✅ | BR↔EC↔AC |

ผ่าน 28/28 · **สถานะ: ✅ APPROVED** → พร้อมเข้า frd-generator-v6
