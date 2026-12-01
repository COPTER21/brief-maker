# BRD: รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (Sales & Production Monitoring Report)

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-009-001 |
| Feature | F-TMP-009 รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (รหัส feature ชั่วคราว) |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | Sales / Product Planning (ติดตามแผนความต้องการเทียบยอดจริง) · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Customer | แบบฟอร์ม FM-PRO-07 (ไฟล์ xlsx ชีต BKK-Total(Actual)) |
| Request | REQ-TMP-009 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-009_v2 · FORM_SPEC.json (22 ช่อง · สูตร 6 · ค่าคงที่ 4) · DECISIONS.lock (19 DEC · พร้อมเริ่มทำ) · feature.html (audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Created / Updated | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้าติดตามยอดขายจริงเทียบแผนความต้องการรายเดือนด้วย Excel (FM-PRO-07 · 103 รายการสินค้า · 6 กลุ่ม CTR) — แผนความต้องการ (Requirement) ดึงจากไฟล์ภายนอกด้วย VLOOKUP (ลิงก์ขาดแล้วค่าที่เห็นเป็นแคชเก่า) · ตัวเลขยอดจริงบางช่องเก็บเป็นข้อความ · สูตรยอดเฉลี่ย (Avg./month) ใช้ฟังก์ชันเฉพาะ Excel 365 · ไม่มีเลขที่เอกสาร · ลงนามผู้จัดทำ/ผู้ตรวจสอบบนกระดาษ · Period (JUN–AUG) กับเดือนที่พิมพ์ (JAN–MAR) คนละช่วงโดยไม่มีคำอธิบาย
### 1.2 เป้าหมาย
1. ขึ้นแบบฟอร์มเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 · PDF หน้าตาแบบเดิม (Replica · A4 แนวตั้ง หลายหน้าตามจำนวนแถว)
2. ข้อมูลสินค้า (CTR · Status · Item Code · Description · Pack Size) ดึงจากระบบ แทนการพิมพ์เอง
3. คำนวณ %Dif · Avg./month · TOTAL ให้อัตโนมัติตามสูตรต้นฉบับ · ระบายสี %Dif 4 ระดับตามเกณฑ์จาก config
4. ผ่านผู้ตรวจสอบตามสาย DOA กลาง · คุมรายงานซ้ำของพื้นที่/ปี/เดือนเดียวกัน
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข) · เสนอให้ลูกค้าเลือก: ความถูกต้องของแผนความต้องการเทียบยอดจริง (ค่าเฉลี่ย |%Dif − 100%|) · จำนวนรายการเกินเกณฑ์สูงสุดต่อรอบ · เวลาจากจัดทำถึงตรวจสอบ
### 1.4 ที่มา
แบบฟอร์มลูกค้า (xlsx · ชีต BKK-Total(Actual) · A4 แนวตั้ง) → FORM_SPEC 22 ช่อง (หัว 4 + รายการ 17 + ตัวช่วย 1) + ลงนาม 2 จุด · สูตรต้นฉบับ 6 · gate 10 หมวดตอบอัตโนมัติ (โหมดไม่เฝ้า) = AI-DEFAULT ทุกหมวด

## 2. Scope
### 2.1 In Scope
- รายการรายงาน (ค้นหา · กรอง สถานะ/พื้นที่/ปีแผน · แบ่งหน้า 10/25/50 · CSV ระดับสินค้า)
- สร้าง/แก้ร่าง wizard 3 ขั้น (ข้อมูลหลักรายงาน › เอกสารแนบ › ตรวจสอบและยืนยัน) · รายการสินค้าไม่จำกัดแถว
- หัวรายงาน: Product Requirement (ปีแผน) · Period (จาก–ถึง) · Area · Update · เดือนที่แสดง 3 เดือน · เดือนล่าสุดของข้อมูลจริง (cutoff)
- ต่อสินค้า: Requirement · ยอดผลิต · Actual รายเดือน · Actual ปีก่อน 12 เดือน · คำนวณ %Dif · Avg./month P12M/P9M/P6M/P3M · TOTAL ปีก่อน · TOTAL ปีนี้
- ตารางหน้าจอแสดง 3 เดือนตามกระดาษ + ปุ่มแสดงคอลัมน์ Avg./month และ TOTAL (ซ่อนในตัวพิมพ์เหมือนต้นฉบับ) · %Dif สี 4 ระดับ
- ดูรายละเอียด 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ)
- ส่งตรวจสอบ DOA dynamic (ค่าเริ่ม 1 ขั้น: ผู้ตรวจสอบ · เลือกคนต่อขั้น) · ไม่ผ่านการตรวจสอบ → กลับร่างเลขเดิม · ยกเลิก (เหตุผลบังคับ)
- บล็อก: จำนวนติดลบ · Item Code ซ้ำในรายงานเดียวกัน · Period จาก > ถึง · เตือน: รายงานซ้ำ · มี Actual แต่ไม่มี Requirement
- แนบไฟล์ระดับเอกสาร · PDF FM-PRO-07 Replica ทุกสถานะ · เลขที่ SPM จาก ENG-DOC-NUM
### 2.2 Out of Scope
- เปลี่ยนค่าหรือส่งต่อข้อมูลไประบบอื่น (DEC-01 · DEC-02) · ตัดสินใจสั่งผลิตหรือแก้แผนอัตโนมัติจาก %Dif
- นำเข้าแผนความต้องการ/ยอดจริงจากไฟล์ Excel/CSV (Phase 2 · OQ-05) — รอบนี้กรอกในระบบ
- ดึงยอดจริงจาก Sales history อัตโนมัติ (ยังไม่ยืนยันเจ้าของข้อมูล · OQ-06)
- ทำซ้ำเอกสาร · ประกาศ (DEC-11)
### 2.3 Assumptions
- Product (F-PRODUCT-MASTER-001) มี CTR (category) · Status (lifecycle_status) · รหัส · ชื่อ · Pack Size แบบข้อความ — ถ้ายังไม่มี field ที่ใช้ ให้เสนอเพิ่ม (OQ-06)
- ผู้จัดทำ/ตำแหน่ง/หน่วยงาน มาจาก Employee · พื้นที่ (Area) ยังไม่มี master ใน FEATURE_REGISTRY → รอบนี้อ่านจาก config areas (OQ-04)
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา |
|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ใน FRD แต่ไม่ยิง) | AI-DEFAULT |
| DEC-03 | G2 | DOA dynamic · ค่าเริ่ม 1 ขั้น role-line-manager (ผู้ตรวจสอบ) · ไม่มีวงเงิน | AI-DEFAULT |
| DEC-04 | G3 | ค่าคงที่ (ช่วงเฉลี่ย 12/9/6/3 · เกณฑ์สี 30/21/11/6 · จำนวนเดือนในตัวพิมพ์ · พื้นที่) อ่านจาก config · %Dif = Actual ÷ Requirement · Avg./month · TOTAL คำนวณอัตโนมัติ · ติดลบ/Item Code ซ้ำ/Period จาก>ถึง = บล็อก · รายงานซ้ำ = เตือน | AI-DEFAULT |
| DEC-05 | G4 | ไม่จำกัดแถว · PDF แบ่งหน้าตามแถวจริง (≥103 แถวตามกระดาษ) | AI-DEFAULT |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (แก้ Descprition → Description) | AI-DEFAULT |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ข้อความ "ส่งในระบบ/พิจารณาในระบบ" ไม่ใช้ภาพ | AI-DEFAULT |
| DEC-08 | G7 | ไม่อนุมัติ = กลับร่างเลขเดิม · ยกเลิกได้ เจ้าของ + admin role · ร่าง/รออนุมัติ · เหตุผลบังคับ | AI-DEFAULT |
| DEC-09 | G8 | เจ้าของ · ผู้พิจารณาเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT |
| DEC-10 | G9 | ออกเลขตอนบันทึกครั้งแรก · รหัส SPM | AI-DEFAULT |
| DEC-11 | G10 | แนบไฟล์ ✓ · CSV ✓ · ทำซ้ำ ✗ · ประกาศ ✗ | AI-DEFAULT |
| DEC-12 | VALID | Period = ช่วงเดือนอ้างอิงของแผน ผู้ใช้เลือก จาก ≤ ถึง · ไม่ผูกกับเดือนที่แสดง | FORM_SPEC |
| DEC-13 | VALID | ไม่นำเลขช่วยคำนวณ (22/25/28) ไปแสดง · cutoff เป็นช่องเดือนที่ผู้ใช้เลือก | FORM_SPEC |
| DEC-14 | VALID | กรอกยอดผลิตได้ทุกเดือน (ไม่บังคับ ≥0) · ตัวพิมพ์แสดงเฉพาะเดือนแรก | FORM_SPEC |
| DEC-15 | VALID | แผนความต้องการเก็บเป็นข้อมูลของรายงาน · ไม่พบแผน = ว่าง ไม่ใช่ 0 | FORM_SPEC |
| DEC-16 | VALID | ช่องตัวเลขรับเฉพาะตัวเลข ≥0 · ว่าง ≠ 0 | FORM_SPEC |
| DEC-17 | VALID | Requirement ว่าง/0 → ไม่แสดง %Dif · สีเฉพาะเมื่อมี Actual | FORM_SPEC |
| DEC-18 | VALID | Description แก้คำสะกดผิดบนหัวคอลัมน์ · ค่า Fish Sause เป็นของ Product Master | FORM_SPEC |
| DEC-19 | VALID | DOA ค่าเริ่ม 1 ขั้น = ผู้ตรวจสอบ · ลายเซ็น 1 ช่องต่อขั้น | FORM_SPEC |

## 3. Roles & Permissions (COSO)
| Role | COSO | ทำอะไร |
|---|---|---|
| ผู้จัดทำ (เจ้าหน้าที่วางแผนผลิตภัณฑ์) | Maker | สร้าง/แก้ร่าง · ส่ง · ยกเลิกของตัวเอง (ร่าง/รออนุมัติ) |
| role-line-manager (ผู้ตรวจสอบ) | Checker | ขั้น 1 ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ |
| admin role หน่วยงานเจ้าของ (เจ้าหน้าที่ควบคุมเอกสาร) | Monitor | เห็นทั้งหมด · ยกเลิกได้ · CSV |

| Action | Maker | ผู้ตรวจสอบ | Admin |
|---|:-:|:-:|:-:|
| ดูรายงาน | ของตน | หลังส่ง (อยู่ในสาย) | ทั้งหมด |
| สร้าง/แก้ร่าง | ✓ ของตน | – | – |
| ตัดสินขั้น | – | ขั้น 1 | – |
| ยกเลิก | ✓ ของตน | – | ✓ |
SoD: ผู้จัดทำพิจารณารายงานตัวเองไม่ได้ (BR-DOA-04)

## 4. User Journey
### 4.1 Happy Path
1. ผู้จัดทำ: สร้าง → เลือก Area · ปีแผน · Period · Update → เลือกเดือนที่แสดง (ระบบตั้ง cutoff ค่าเริ่ม) → เพิ่มสินค้าทีละรายการ (เลือกสินค้า → เห็น CTR/Status/Pack Size → กรอก Requirement · Actual · ยอดผลิต 3 เดือน + Actual ปีก่อน → เห็น %Dif · Avg. · TOTAL) → แนบไฟล์ → บันทึก (ได้เลข SPM) → ส่ง เลือกคนตรวจสอบ
2. ผู้ตรวจสอบ "ตรวจสอบแล้ว" → **อนุมัติแล้ว** · PDF เก็บสำเนา (approved_final)
### 4.2 Alternative
- ไม่ผ่านการตรวจสอบ → กลับร่างเลขเดิม + เหตุผล → ผู้จัดทำแก้แล้วส่งใหม่ (resolve สายใหม่)
- รายงานซ้ำ (พื้นที่ + ปีแผน + เดือนที่แสดง) → เตือน + บอกเลขใบเดิม · มี Actual แต่ไม่มี Requirement → เตือน %Dif ว่าง · บันทึกได้
- ยกเลิก (ร่าง/รออนุมัติ) โดยเจ้าของหรือ admin
```mermaid
flowchart LR
A[ร่าง] -->|ส่ง| B[รออนุมัติ ขั้น1 ผู้ตรวจสอบ]
B -->|ตรวจสอบแล้ว| E[อนุมัติแล้ว]
B -->|ไม่ผ่านการตรวจสอบ| A
A & B -->|ยกเลิก| X[ยกเลิก]
```

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
### 5.1 spm_report (header)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| (เลขที่ — ระบบ) | doc_no | text | auto ENG-DOC-NUM (SPM) | ✓ |
| Product Requirement | plan_year | int | user (ค่าเริ่มปีปัจจุบัน) | ✓ |
| Period : | period_from · period_to | YYYY-MM | user | ✓ |
| Area : | area_code | ref | config areas (รอ master · OQ-04) | ✓ |
| Update : | updated_on | date | user (ค่าเริ่มวันที่บันทึก) | ✓ |
| (หัวคอลัมน์เดือน Jan-26…) | show_from_month | 1–10 | user (แสดง 3 เดือน) | ✓ |
| Jan=13 (ตัวช่วย) | cutoff_month | 1–12 | user (ค่าเริ่มเดือนสุดท้ายที่แสดง) | ✓ |
| (ผู้จัดทำ) | employee_id → name/position/dept snapshot | ref | system Employee (ผู้สร้าง) | ✓ |
| + DOA fields | approver_role · approved_by · approval_chain (jsonb snapshot) · approval_status · doa_ref · approved_at · TODO: DOA engine | | DOA | |
| + returned_reason · returned_by · returned_at · cancel_reason | | | DEC-08 | |
### 5.2 spm_report_line (รายการ — 1 แถว = 1 Item Code · 103 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| CTR | category snapshot | text | system F-PRODUCT-MASTER-001 | ✓ |
| Status | lifecycle_status snapshot | text | system | ✓ |
| Item Code | product_id → product_code snapshot | ref | system | ✓ |
| Description | product_name snapshot | text | system | ✓ |
| Pack Size | pack_size snapshot | text | system | ✓ |
| Requirement (12 เดือน) | req_m1..req_m12 | numeric ≥0 · ว่างได้ | user | – |
| ยอดผลิต (12 เดือน) | produced_m1..produced_m12 | numeric ≥0 · ว่างได้ | user (ตัวพิมพ์แสดงเดือนแรก) | – |
| Actual (12 เดือน) | actual_m1..actual_m12 | numeric ≥0 · ว่างได้ | user | – |
| %Dif | pct_dif_m{n} | numeric | computed (ไม่เก็บ) | – |
| Actual ปีก่อน (Jan–Dec) | actual_prev_m1..m12 | numeric ≥0 · ว่างได้ | user (ซ่อนในตัวพิมพ์) | – |
| TOTAL ปีก่อน | total_prev | numeric | computed | – |
| P12M / P9M / P6M / P3M | avg_p12m · avg_p9m · avg_p6m · avg_p3m | numeric | computed ตาม cutoff_month | – |
| TOTAL ปีนี้ | total_req · total_actual · total_pct | numeric | computed | – |
### 5.3 attachments → Document Center (ไฟล์ระดับเอกสาร)

## 6. User Stories
| ID | Story | AC หลัก |
|---|---|---|
| S-01 | ผู้จัดทำสร้างรายงานประจำเดือน | Area/ปีแผน/Period/Update/เดือนที่แสดง/cutoff บังคับ · ≥1 รายการ · บันทึกได้เลข SPM |
| S-02 | ผู้จัดทำใส่สินค้าทีละรายการ | สินค้าเลือกจาก master · CTR/Status/Pack Size ขึ้นเอง · ตัวเลข ≥0 · Item Code ซ้ำบล็อก |
| S-03 | ระบบคำนวณ %Dif | Actual ÷ Requirement · ว่างเมื่อ Requirement ว่าง/0 · สี 4 ระดับตามเกณฑ์ config · อัปเดตทันที |
| S-04 | ระบบคำนวณยอดเฉลี่ยรายเดือน | Avg./month ย้อนหลัง 12/9/6/3 เดือนนับถึง cutoff · ช่องว่างนับ 0 · TOTAL = ผลรวม 12 เดือน |
| S-05 | ระบบเตือนข้อมูลน่าสงสัย | รายงานซ้ำ (บอกเลขใบเดิม) · มี Actual แต่ไม่มี Requirement — เตือน ไม่บล็อก |
| S-06 | ผู้จัดทำส่งตรวจสอบ | slot ต่อขั้นค่าเริ่มจาก DOA · ผู้จัดทำไม่อยู่ในรายชื่อ · บังคับเลือกครบ |
| S-07 | ผู้ตรวจสอบตัดสินขั้น 1 | ปุ่มเฉพาะผู้พิจารณาขั้นปัจจุบัน · "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" · ไม่ผ่านบังคับเหตุผล → กลับร่าง |
| S-08 | ผู้ใช้พิมพ์/ดาวน์โหลด PDF FM-PRO-07 | ทุกสถานะ · หัวตารางซ้ำทุกหน้า · ลายเซ็น = ผู้จัดทำ + 1 ช่องต่อขั้น DOA หน้าสุดท้าย |
| S-09 | ผู้จัดทำยกเลิกเอกสาร | เจ้าของ/admin · ร่างหรือรออนุมัติ · เหตุผลบังคับ |
| S-10 | admin ดูทุกรายงาน | 1 แถว CSV ต่อ 1 สินค้า ตามตัวกรอง |

## 7. Status & Lifecycle
| จาก | Action | ไป | ใคร |
|---|---|---|---|
| — | บันทึกครั้งแรก | draft | Maker |
| draft | ส่ง | pending (ขั้น 1) | Maker |
| pending | ตรวจสอบแล้วขั้น N (สุดท้าย) | approved | ผู้พิจารณาขั้น N |
| pending | ตรวจสอบแล้วขั้น n<N | pending (ขั้น n+1) | ผู้พิจารณาขั้น n |
| pending | ไม่ผ่านการตรวจสอบ | draft (เลขเดิม · returned_*) | ผู้พิจารณาขั้นปัจจุบัน |
| draft / pending | ยกเลิก | cancelled | Maker / Admin |
approved = ล็อกแก้ไข (ไม่มียกเลิก — ต้องการแก้ ให้ออกรายงานใหม่)

## 8. Business Rules + Validation
| ID | Rule | Tag | Type |
|---|---|:-:|---|
| BR-01 | %Dif = Actual ÷ Requirement · ว่างเมื่อ Actual ว่าง หรือ Requirement ว่าง/0 | FIXED | Formula (DEC-04 · DEC-17) |
| BR-02 | สี %Dif ตาม \|%Dif − 100%\| : > 30% แดง · ≥ 21% ส้มเข้ม · ≥ 11% ส้ม · ≥ 6% ส้มอ่อน เฉพาะเมื่อมี Actual · ตัวพิมพ์ขาวดำ ตัวหนาเมื่อเกินเกณฑ์สูงสุด | CONFIGURABLE [AI-DEFAULT] | Config dif_thresholds (DEC-04) |
| BR-03 | Avg./month P12M/P9M/P6M/P3M = ผลรวม N เดือนล่าสุดนับถึง cutoff_month บนชุด Actual ปีก่อนต่อปีนี้ ÷ N · ช่องว่างนับ 0 | CONFIGURABLE | Formula (DEC-04 · DEC-13 · DEC-16) |
| BR-04 | TOTAL ปีก่อน = Σ Actual 12 เดือน · TOTAL ปีนี้ = Σ Requirement · Σ Actual · %Dif รวม | FIXED | Formula (DEC-04) |
| BR-05 | Requirement · ยอดผลิต · Actual · Actual ปีก่อน เป็นตัวเลข ≥ 0 — ติดลบ/ข้อความ = บล็อก · ว่าง ≠ 0 | FIXED [AI-DEFAULT] | Validation (DEC-04 · DEC-16) |
| BR-06 | Item Code ซ้ำในรายงานเดียวกัน = บล็อก | FIXED [AI-DEFAULT] | Validation (DEC-04) |
| BR-07 | Period จาก ≤ ถึง (บล็อก) · ไม่ผูกกับเดือนที่แสดง | FIXED [AI-DEFAULT] | Validation (DEC-12) |
| BR-08 | รายงานซ้ำ (พื้นที่ + ปีแผน + เดือนที่แสดง) ที่ยังไม่ยกเลิก = เตือน | CONFIGURABLE [AI-DEFAULT] | Policy (DEC-04) |
| BR-09 | จำนวนเดือนที่แสดงในตัวพิมพ์/หน้าจอ · รายการพื้นที่ อ่านจาก config | CONFIGURABLE | Config (DEC-04) |
| BR-10 | สินค้า/CTR/Status/Pack Size อ่านจาก master และ snapshot ตอนบันทึก | FIXED | Master (แบบ 2) |
| BR-11 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | FIXED | DOA (BR-DOA-02) |
| BR-12 | ไม่ผ่านการตรวจสอบ → draft เลขเดิม · resolve ใหม่ตอนส่งรอบถัดไป | FIXED | DEC-08 |
| BR-13 | ออกเลขตอนบันทึกครั้งแรก · no-gap ✗ | CONFIGURABLE | DOCCFG (DEC-10) |
| BR-14 | ร่างเห็นเฉพาะเจ้าของ (+ admin) · ผู้พิจารณาเห็นหลังส่ง | FIXED | Visibility #109 (DEC-09) |
| BR-15 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic ไม่ fix) · แถวละ ≤4 · คำตัดสินตาม role | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-16 | PDF หน้า 1 ≤ 13 แถว · หน้าถัดไป ≤ 14 แถว · ลงชื่อหน้าสุดท้าย · หัวตารางซ้ำ · page_total ตามจริง | CONFIGURABLE (print_config) | DEC-05 |
| BR-17 | ป้าย/ถ้อยคำตามกระดาษ 1:1 · form_code FM-PRO-07 · ไม่แสดงเลขช่วยคำนวณ | FIXED | DEC-06 · DEC-13 |

| VR | ช่อง | เงื่อนไข | ข้อความ |
|---|---|---|---|
| VR-01 | plan_year · area · period_from/to · updated_on · show_from · cutoff | required | เลือกพื้นที่ / เลือกเดือนเริ่มของ Period / เลือกเดือนสิ้นสุดของ Period / เลือกวันที่ปรับปรุงข้อมูล / เลือกเดือนที่แสดง |
| VR-02 | period_from ≤ period_to | บล็อก | เดือนเริ่มต้องไม่หลังเดือนสิ้นสุด |
| VR-03 | lines | ≥1 แถว · Item Code required · ตัวเลข ≥0 · Item Code ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในรายงานแล้ว |
| VR-04 | slot ผู้พิจารณา | ทุกขั้นต้องเลือก · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | เหตุผล ไม่ผ่านการตรวจสอบ/ยกเลิก | required | กรุณาระบุเหตุผล |

### 8.5 ระดับความยืดหยุ่น
BR-05/06/08 → ✅ Admin Panel (นโยบายเอกสาร — ระดับเตือน/บล็อก) · BR-02/03/09 → ✅ SalesProductionReportConfig (avg_windows · dif_thresholds · print_months · areas) · BR-13 → ✅ F-DOCCFG · BR-15 → ✅ DOA กลาง · BR-16 → ✅ print_config (F-DOCCFG) · 🤖 ไม่มีค่าระดับสูงที่ AI ตัดสินเอง นอกจาก DEC AI-DEFAULT (OQ-02)

## 9. Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | Requirement = 0 หรือว่าง แต่มี Actual (เช่น สินค้า Discontinued ยังขายได้) | %Dif ว่าง · เตือนในแถว (ไม่บล็อก) |
| EC-02 | %Dif สูงมาก (เช่น 2,355%) | แสดงตามจริง · สีระดับสูงสุด |
| EC-03 | รายการ > 103 แถว หรือเกินหน้า | PDF เพิ่มหน้าใบต่อทีละ 14 แถว (page_total ตามจริง) · ลงชื่อหน้าสุดท้าย |
| EC-04 | ผู้จัดทำเป็นผู้ตรวจสอบเอง | slot ว่าง ต้องเลือกคนอื่น (BR-DOA-04) |
| EC-05 | แก้ DOA ระหว่างรายงานรออนุมัติ | ใบเดิมใช้สาย snapshot |
| EC-06 | ส่ง/ตรวจสอบชนกัน (stale) | 409 → toast รีเฟรช สถานะไม่เปลี่ยน |
| EC-07 | แบบเอกสารปิดใช้ (F-DOCCFG) | ปุ่มสร้าง disabled + แถบแดง |
| EC-08 | ข้อมูลสินค้าเปลี่ยนภายหลัง | เอกสารใช้ snapshot ตอนบันทึก |
| EC-09 | Period (JUN–AUG) ไม่ตรงเดือนที่แสดง (JAN–MAR) | ยอมรับ · Period เป็นช่วงอ้างอิง ไม่บล็อก (DEC-12) |
| EC-10 | cutoff ก่อนเดือนที่มี Actual | Avg. นับช่องว่างเป็น 0 ตามสูตรต้นฉบับ |
| EC-11 | เดือนที่แสดง + 2 เกินสิ้นปี | เลือกเดือนเริ่มได้ถึง ต.ค. เท่านั้น (3 เดือนในปีแผนเดียว) |
| EC-12 | ยอดจริงเป็นข้อความ เช่น "0" จากไฟล์เดิม | ช่องรับเฉพาะตัวเลข · ข้อความ = บล็อก |
| EC-13 | รายงานเดิมของช่วงเดียวกันถูกยกเลิกแล้ว | ไม่นับเป็นรายงานซ้ำ |

## 10. Value Stream & Downstream Impact
Positioning: Sales/Product Planning — แผนความต้องการ (Requirement) + ยอดจริง (Actual) → **รายงานติดตามยอดขายและยอดการผลิต (feature นี้)** → ฝ่ายผลิตภัณฑ์ทบทวนแผนรอบถัดไป [นอกระบบรอบนี้]
| ปลายทาง | ข้อมูล | Trigger | หมายเหตุ |
|---|---|---|---|
| ระบบอื่น (วางแผนผลิต/จัดซื้อ) | รายการ + %Dif | approved | **ปิดรอบนี้ (DEC-02)** — ประกาศ event `spm.approved` ใน FRD ไม่ยิง |
| F-DOCCFG / ENG-DOC-STORE | PDF snapshot | approved_final | เก็บสำเนา |
| ENG-NOTIFY | spm_cancelled | pending→cancelled | ผู้พิจารณาขั้นปัจจุบันรู้ว่าไม่ต้องพิจารณา |
| DOA engine | doa_pending · doa_result | ส่ง/ตัดสิน | DOA ยิงเอง ไม่ประกาศซ้ำ |

## 11. Delivery
Phase 1 = ทุกอย่างใน §2.1 · Phase 2 (เสนอ) = นำเข้าแผนความต้องการ/ยอดจริงจาก Excel/CSV · ดึงยอดจริงจาก Sales history · master พื้นที่ขาย · พิมพ์ทีละกลุ่ม CTR

## 12. Dev Summary "ใบสั่ง"
- Config: DOA entry F-TMP-009 (1 ขั้น) · doc_type SPM (F-DOCCFG + print_config) · SalesProductionReportConfig (avg_windows · dif_thresholds · print_months · areas) · ระดับเตือน BR-05/06/08
- Declaration: DOA_BRIEF · NTF_BRIEF · DOCCFG_BRIEF · MDOC_BRIEF (ฉบับจริงหลัง FRD)
- Screen Inventory: P-01 รายการ · P-02 สร้าง/แก้ (drawer wide 3 ขั้น · การ์ดหัว + ตารางสินค้า + แถวแก้ไขกาง) · P-03 ดู (drawer 4 แท็บ · ตาราง 3 เดือน + สลับคอลัมน์ Avg./TOTAL) · M-01..04 modal ส่ง/ตัดสิน/ยกเลิก/ทิ้งข้อมูล
- UI Signals: เอกสาร + พิมพ์ + ลายเซ็น = ใช่ · Q-form · ไม่มี NON-STANDARD

## 13. Open Questions
| OQ | คำถาม | เจ้าของ | Block? |
|---|---|---|---|
| OQ-01 | ตัวชี้วัดความสำเร็จ | ลูกค้า | ไม่ |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC-01..19 (AI-DEFAULT) — โดยเฉพาะสาย 1 ขั้น · เกณฑ์สี 30/21/11/6 · ความหมาย Period | Strike → ลูกค้า | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยังไม่อยู่ใน DOA master (อยู่ในตาราง "ใช้งานจริงแต่ยังไม่อยู่ใน master") — ยืนยันใช้กับ F-TMP-009 | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | feature ใหม่ "รายงานติดตามยอดขายและยอดการผลิต" ยังไม่อยู่ใน FEATURE_REGISTRY · master พื้นที่ขาย (Area) ยังไม่มี | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ต้องการนำเข้าแผนความต้องการ/ยอดจริงจาก Excel/CSV ในรอบแรกหรือไม่ (ต้นฉบับดึงจากไฟล์ภายนอก) | ลูกค้า | ไม่ (Phase 2) |
| OQ-06 | Product Master มี CTR · Status · Pack Size แบบข้อความหรือไม่ · ยอดจริงรายเดือนอ่านจากไหน | Strike | ก่อน dev |
| OQ-07 | รหัส SPM · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | แบบพิมพ์ต้นฉบับ 103 แถวใน 1 หน้า (ย่อ 32%) — ลูกค้ารับ A4 แนวตั้งหลายหน้า (≥8pt) หรือต้องการพิมพ์ทีละกลุ่ม CTR/แนวนอน | ลูกค้า | ไม่ |

## 14. Security & Compliance
Preset: Standard Internal · PII: ชื่อผู้จัดทำ (snapshot) — ข้อมูลตัวอย่างใน prototype เป็นข้อมูลสมมติ (รหัส/ชื่อสินค้า/ตัวเลขในไฟล์ลูกค้าไม่นำมาใช้) · ยอดขาย/แผน = Internal · Audit append-only ทุก action · SoD ผู้จัดทำ≠ผู้พิจารณา · ไฟล์แนบตาม file_policy Document Center (≤20MB)

## 15. Health Check / Monitoring
SLA ต่อขั้น: ไม่กำหนดรอบนี้ (→ OQ-01) · KPI เสนอ: รายงานที่ยังไม่ตรวจสอบเกินรอบ · จำนวนรายการ %Dif เกินเกณฑ์สูงสุด · Widget: สัดส่วนรายการตามระดับสี %Dif ต่อพื้นที่

## Appendix — Screen List
P-01 `#/spm` · P-02 `#/spm/create` · `#/spm/edit/:id` · P-03 `#/spm/view/:id`

---

## AI REVIEW REPORT — BRD Generator Full (Prebrief Mode · Lane)
BRD: BRD-TMP-009-001 — รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) · ประเภท New Feature · วันที่ตรวจ 2026-10-11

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
| C10 Tag ครบ | ✅ | BR-01..17 |
| C11 Validation | ✅ | VR-01..05 |
| C12 Edge case | ✅ | EC-01..13 |
| C13 Edge ครบหมวด | ✅ | data/permission/concurrency/config/print/formula |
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
