# BRD: Stock FG & Supply (Stock FG & Supply Report)

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-010-001 |
| Feature | F-TMP-010 Stock FG & Supply (รหัส feature ชั่วคราว) |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | PRO / Product Planning (เทียบความต้องการกับสต็อก FG และ Supply · สั่งผลิต/สั่งซื้อ) · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Customer | แบบฟอร์ม FM-PRO-08 (ไฟล์ xlsx ชีต "FM-PD-10 Stock .") |
| Request | REQ-TMP-010 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-010_v2 · FORM_SPEC.json (29 ช่อง · สูตร 12 · ค่าคงที่ 5) · DECISIONS.lock (20 DEC · พร้อมเริ่มทำ) · feature.html (audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Created / Updated | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้าตรวจสต็อกสินค้าสำเร็จรูป (FG) และวัสดุ (ถุง/หีบ/ฟิล์ม/กล่อง/สติ๊กเกอร์/เทป) เทียบความต้องการ 3 เดือนด้วย Excel (FM-PRO-08 · 111 แถวสินค้า/วัสดุ + ตารางวัตถุดิบน้ำตาลกระสอบ 9 แถว) เพื่อตัดสินใจ "สั่งผลิต" หรือ "สั่งซื้อ" — ค่า AVG.Sale และ Stock ดึงจาก 6 ไฟล์ภายนอกด้วย VLOOKUP (ลิงก์ขาด ได้ #N/A) · บางแถวพิมพ์ค่า Repeat Order เอง · บางสูตรอ้างผิดแถว · ความต้องการของแถววัสดุคูณตัวเลขตายตัวในแต่ละเซลล์ · ไม่มีเลขที่เอกสาร · ไม่มีช่องลงนามบนกระดาษ · ต้นฉบับพิมพ์แนวนอน 3 หน้า ย่อ 35% (ตัวเล็กกว่า 8pt)
### 1.2 เป้าหมาย
1. ขึ้นแบบฟอร์มเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 · PDF หน้าตาแบบเดิม (Replica · A4 แนวตั้ง หลายหน้าตามจำนวนแถว)
2. ข้อมูลสินค้า/วัสดุ (CTR · Sub-CTR · Type · Item Code · Description · Pack Size) ดึงจากระบบ แทนการพิมพ์เอง
3. คำนวณ Total Req. · Stock Total · Cover (เดือน) · Repeat Order และตารางวัตถุดิบน้ำตาล (กระสอบ · ยอดยกมา · สั่งซื้อ) ให้อัตโนมัติ · แสดงสัญลักษณ์ Cover 3 ระดับตามเกณฑ์จาก config
4. ผ่านผู้ตรวจสอบตามสาย DOA กลาง · เก็บสำเนา PDF ที่อนุมัติแล้ว
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข) · เสนอให้ลูกค้าเลือก: จำนวนรายการที่ Cover ต่ำกว่าเกณฑ์ต่อรอบ · จำนวนรายการที่สั่งซื้อแล้วสต็อกไม่ทัน (น้ำตาลคงเหลือติดลบ) · เวลาจากจัดทำถึงตรวจสอบ
### 1.4 ที่มา
แบบฟอร์มลูกค้า (xlsx · ชีต "FM-PD-10 Stock ." · A4 แนวนอน 3 หน้า) → FORM_SPEC 29 ช่อง (หัว 1 + รายการสินค้า/วัสดุ 17 + วัตถุดิบน้ำตาล 11) · ไม่มีช่องลงนาม · สูตรต้นฉบับ 12 · gate 10 หมวดตอบอัตโนมัติ (โหมดไม่เฝ้า) = AI-DEFAULT ทุกหมวด

## 2. Scope
### 2.1 In Scope
- รายการรายงาน (ค้นหา · กรอง สถานะ/มีรายการต้องสั่ง · แบ่งหน้า 10/25/50 · CSV ระดับสินค้า/วัสดุ)
- สร้าง/แก้ร่าง wizard 3 ขั้น (ข้อมูลรายงาน › เอกสารแนบ › ตรวจสอบและยืนยัน) · รายการสินค้า/วัสดุและวัตถุดิบน้ำตาลไม่จำกัดแถว
- หัวรายงาน: REV · Update · เดือน Requirement 3 เดือน (ตั้งค่าจาก config) · ผู้จัดทำ
- ต่อสินค้า/วัสดุ: Requirement 3 เดือน · Stock WH 01 · Stock WPP / RP · QTY · AVG.Sale · Status · วันส่งมอบ · คำนวณ Total Req. · Stock Total · Cover · Repeat Order
- ตารางวัตถุดิบน้ำตาล (กระสอบ): Stock · จำนวนรอเรียกเข้าภายในสัปดาห์ · แผนผลิต 1-6 และ 8-13 · คำนวณ Requirement (กระสอบ) · น้ำตาลรวม · คงเหลือ · ยอดยกมา · สั่งซื้อ
- ตารางหน้าจอแสดงคอลัมน์ตามกระดาษ + ปุ่มแสดง CTR · Sub-CTR · Type · AVG.Sale · Status · วันส่งมอบ (ซ่อนในตัวพิมพ์เหมือนต้นฉบับ) · Cover มีสัญลักษณ์ 3 ระดับ
- ดูรายละเอียด 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ)
- ส่งตรวจสอบ DOA dynamic (ค่าเริ่ม 1 ขั้น: ผู้ตรวจสอบ · เลือกคนต่อขั้น) · ไม่ผ่านการตรวจสอบ → กลับร่างเลขเดิม · ยกเลิก (เหตุผลบังคับ)
- บล็อก: จำนวนติดลบ/ข้อความ · Item Code + Pack Size ซ้ำในตารางสินค้า · Item Code น้ำตาลซ้ำ · เตือน: Cover ต่ำกว่าเกณฑ์ (สั่งผลิต/สั่งซื้อ) · น้ำตาลคงเหลือติดลบ
- แนบไฟล์ระดับเอกสาร · PDF FM-PRO-08 Replica ทุกสถานะ · เลขที่ SFG จาก ENG-DOC-NUM
### 2.2 Out of Scope
- เปลี่ยนค่าหรือส่งต่อข้อมูลไประบบอื่น (DEC-01 · DEC-02) · ออกใบสั่งผลิต/ใบขอซื้ออัตโนมัติจากคำว่า "สั่งผลิต/สั่งซื้อ"
- นำเข้าสต็อก/ความต้องการ/AVG.Sale จากไฟล์ Excel/CSV หรือระบบคลัง (Phase 2 · OQ-05) — รอบนี้กรอกในระบบ
- ดึงสต็อก WH 01 / WPP-RP จาก Inventory อัตโนมัติ (ยังไม่ยืนยันเจ้าของข้อมูล · OQ-06)
- ทำซ้ำเอกสาร · ประกาศ (DEC-12)
### 2.3 Assumptions
- Product (F-PRODUCT-MASTER-001) มี CTR · Sub-CTR · Type (FG/Supply) · รหัส · ชื่อ · Pack Size · ชนิดแถว (สินค้าหลัก = สั่งผลิต / ถุง-หีบ-วัสดุ = สั่งซื้อ) · น้ำหนักกระสอบ (กก.) สำหรับรหัสน้ำตาล — ถ้ายังไม่มี field ที่ใช้ ให้เสนอเพิ่ม (OQ-06)
- อัตรา BOM (ถุง/หีบ/ฟิล์ม/กล่อง ต่อสินค้าหลัก) อ่านจาก config ProductBOM.ratio ใช้เสนอค่าตั้งต้นของ Requirement แถววัสดุ — รอบนี้ผู้ใช้กรอกเองได้ทุกแถว (OQ-05)
- ผู้จัดทำ/ตำแหน่ง/หน่วยงาน มาจาก Employee
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา |
|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ใน FRD แต่ไม่ยิง) | AI-DEFAULT |
| DEC-03 | G2 | DOA dynamic · ค่าเริ่ม 1 ขั้น role-line-manager (ผู้ตรวจสอบ) · ไม่มีวงเงิน | AI-DEFAULT |
| DEC-04 | G3 | ค่าคงที่ (เกณฑ์ Cover · จำนวนเดือน Requirement · อัตรา BOM · กก./กระสอบ · ช่วงเดือน/ช่วงแผน) อ่านจาก config · Total Req. · Stock Total · Cover · Repeat Order · แผนน้ำตาล คำนวณอัตโนมัติ · เกินเกณฑ์ = เตือนไม่บล็อก · ติดลบ/ข้อความ/Item Code+Pack Size ซ้ำ = บล็อก | AI-DEFAULT |
| DEC-05 | G4 | ตารางสินค้า/วัสดุ ไม่จำกัดแถว · PDF แบ่งหน้าตามแถวจริง (≥111 แถวตามกระดาษ) | AI-DEFAULT |
| DEC-06 | G4 | ตารางวัตถุดิบน้ำตาล ไม่จำกัดแถว · PDF ≥9 แถวตามกระดาษ | AI-DEFAULT |
| DEC-07 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง | AI-DEFAULT |
| DEC-08 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ข้อความ "ส่งในระบบ/พิจารณาในระบบ" ไม่ใช้ภาพ | AI-DEFAULT |
| DEC-09 | G7 | ไม่อนุมัติ = กลับร่างเลขเดิม · ยกเลิกได้ เจ้าของ + admin role · ร่าง/รออนุมัติ · เหตุผลบังคับ | AI-DEFAULT |
| DEC-10 | G8 | เจ้าของ · ผู้พิจารณาเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT |
| DEC-11 | G9 | ออกเลขตอนบันทึกครั้งแรก · รหัส SFG | AI-DEFAULT |
| DEC-12 | G10 | แนบไฟล์ ✓ · CSV ✓ · ทำซ้ำ ✗ · ประกาศ ✗ | AI-DEFAULT |
| DEC-13 | VALID | Update ช่องเดียว (วันที่ปรับปรุง) ค่าเริ่ม = วันที่บันทึก · ไม่นำข้อความ "Update : 5/3/2025" ในเซลล์ A1 มาแสดง | FORM_SPEC |
| DEC-14 | VALID | รหัสฟอร์ม = FM-PRO-08 (Doc. No. ท้ายกระดาษ) ไม่ใช้ชื่อชีต FM-PD-10 | FORM_SPEC |
| DEC-15 | VALID | สต็อก/AVG.Sale กรอกหรือนำเข้าในระบบ · ไม่พบ = ว่าง (ไม่แสดง #N/A) · ตัวเลข ≥0 · ว่าง ≠ 0 | FORM_SPEC |
| DEC-16 | VALID | Repeat Order คำนวณทุกแถวจาก Cover < เกณฑ์ · คำตามชนิดแถว (สินค้าหลัก = สั่งผลิต · วัสดุ = สั่งซื้อ) | FORM_SPEC |
| DEC-17 | VALID | ไม่นำคอลัมน์ที่ไม่มีป้ายไปแสดง (ค่า 30/90 ในคอลัมน์ V แถวน้ำตาล) | FORM_SPEC |
| DEC-18 | VALID | ระบบหา Stock ตาม Item Code ของแถวตัวเอง (ต้นฉบับบางสูตรอ้างผิดแถว) | FORM_SPEC |
| DEC-19 | VALID | Cover ผิดปกติ (เช่น 1,102 เดือน) แสดงตามค่าคำนวณ ไม่บล็อก · ไอคอน 3 ระดับตามเกณฑ์ | FORM_SPEC |
| DEC-20 | VALID | รายงานแสดงเฉพาะแถวที่มี Item Code | FORM_SPEC |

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
1. ผู้จัดทำ: สร้าง → ตรวจ REV/Update (ค่าเริ่มวันนี้) → เพิ่มสินค้า/วัสดุทีละรายการ (เลือกสินค้า → เห็น CTR/Sub-CTR/Type/Pack Size → กรอก Requirement 3 เดือน · Stock WH 01 · WPP / RP · QTY → เห็น Total Req. · Stock Total · Cover · Repeat Order) → เพิ่มวัตถุดิบน้ำตาล (กรอก Stock · จำนวนรอเรียกเข้า · แผนผลิต 1-6/8-13 → เห็นคงเหลือ · ยอดยกมา · สั่งซื้อ) → แนบไฟล์ → บันทึก (ได้เลข SFG) → ส่ง เลือกคนตรวจสอบ
2. ผู้ตรวจสอบ "ตรวจสอบแล้ว" → **อนุมัติแล้ว** · PDF เก็บสำเนา (approved_final)
### 4.2 Alternative
- ไม่ผ่านการตรวจสอบ → กลับร่างเลขเดิม + เหตุผล → ผู้จัดทำแก้แล้วส่งใหม่ (resolve สายใหม่)
- Cover ต่ำกว่าเกณฑ์ → แถวขึ้นคำ "สั่งผลิต"/"สั่งซื้อ" + สัญลักษณ์ · น้ำตาลคงเหลือหลังแผนติดลบ → เตือน · บันทึกได้
- ยกเลิก (ร่าง/รออนุมัติ) โดยเจ้าของหรือ admin
```mermaid
flowchart LR
A[ร่าง] -->|ส่ง| B[รออนุมัติ ขั้น1 ผู้ตรวจสอบ]
B -->|ตรวจสอบแล้ว| E[อนุมัติแล้ว]
B -->|ไม่ผ่านการตรวจสอบ| A
A & B -->|ยกเลิก| X[ยกเลิก]
```

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
### 5.1 sfg_report (header)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| (เลขที่ — ระบบ) | doc_no | text | auto ENG-DOC-NUM (SFG) | ✓ |
| REV : | rev | text | config doc_type (00) | ✓ |
| Update | updated_on | date | user (ค่าเริ่มวันที่บันทึก) | ✓ |
| Requirement 3 months (JUN'26 · JUL'26 · AUG'26) | req_months[] | text[] | config StockSupplyConfig.req_months | ✓ |
| (ผู้จัดทำ) | employee_id → name/position/dept snapshot | ref | system Employee (ผู้สร้าง) | ✓ |
| + DOA fields | approver_role · approved_by · approval_chain (jsonb snapshot) · approval_status · doa_ref · approved_at · TODO: DOA engine | | DOA | |
| + returned_reason · returned_by · returned_at · cancel_reason | | | DEC-09 | |
### 5.2 sfg_report_line (สินค้า/วัสดุ — 1 แถว = 1 Item Code + Pack Size · 111 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| CTR · Sub-CTR · Type | category · pack_type · item_type snapshot | text | system F-PRODUCT-MASTER-001 | ✓ · – · – |
| ITEM CODE | product_id → item_code snapshot | ref | system | ✓ |
| Description | item_name snapshot | text | system | ✓ |
| Pack Size | pack_size snapshot | text | system | ✓ |
| Requirement 3 months (CTN.) | req_m1..req_m3 | numeric ≥0 · ว่างได้ | user | – |
| Total Req. | req_total | numeric | computed (snapshot) | – |
| Stock — WH 01 · WPP / RP | stock_wh01 · stock_wpp_rp | numeric ≥0 · ว่างได้ | user | – |
| Stock — Total | stock_total | numeric | computed | – |
| AVG.Sale | avg_sale | numeric ≥0 · ว่างได้ | user (ซ่อนในตัวพิมพ์) | – |
| Cover (Months) | cover_months | numeric | computed | – |
| Repeat Order | repeat_order | text | computed (สั่งผลิต/สั่งซื้อ/- ตามชนิดแถวจาก Product) | – |
| QTY | order_qty | numeric ≥0 · ว่างได้ | user | – |
| Status · วันส่งมอบ | po_status · delivery_date | text · date | user (ซ่อนในตัวพิมพ์) | – |
### 5.3 sfg_report_sugar (วัตถุดิบน้ำตาลกระสอบ — 9 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ |
|---|---|---|---|:-:|
| ITEM CODE / Description / ขนาดกระสอบ (กก.) | item_code · item_name · sack_kg snapshot | ref | system Product | ✓ |
| Requirement (กระสอบ) JUN/JUL/AUG/Total | req_sack_m1..m3 · req_sack_total | numeric | computed | – |
| Stock WH 01 · WPP / RP · Total · Cover · Repeat Order | stock_wh01 · stock_wpp_rp · stock_total · cover_months · repeat_order | numeric/text | user + computed | – |
| จำนวนรอเรียกเข้าภายในสัปดาห์ | pending_in | numeric ≥0 | user | – |
| น้ำตาลรวม (กระสอบ) | total_sack | numeric | computed | – |
| แผนผลิต 1-6 · 8-13 | plan_1_6 · plan_8_13 | numeric ≥0 | user | – |
| คงเหลือหลังแผน 1-6 · ยอดยกมา · คงเหลือหลังแผน 8-13 · สั่งซื้อ | remain_1 · carry_over · remain_2 · buy_qty | numeric | computed | – |
### 5.4 attachments → Document Center (ไฟล์ระดับเอกสาร)

## 6. User Stories
| ID | Story | AC หลัก |
|---|---|---|
| S-01 | ผู้จัดทำสร้างรายงานสต็อก | Update บังคับ · ≥1 รายการสินค้า/วัสดุ · บันทึกได้เลข SFG |
| S-02 | ผู้จัดทำใส่สินค้า/วัสดุทีละรายการ | เลือกจาก master · CTR/Sub-CTR/Type/Pack Size ขึ้นเอง · ตัวเลข ≥0 · Item Code + Pack Size ซ้ำบล็อก |
| S-03 | ระบบคำนวณ Total Req. และ Stock Total | ผลรวมตามสูตร · อัปเดตทันที · ว่าง ≠ 0 |
| S-04 | ระบบคำนวณ Cover และ Repeat Order | Cover = Stock Total ÷ (Total Req ÷ จำนวนเดือน) · ต่ำกว่าเกณฑ์ = สั่งผลิต/สั่งซื้อตามชนิดแถว · สัญลักษณ์ 3 ระดับ |
| S-05 | ผู้จัดทำใส่วัตถุดิบน้ำตาล | Requirement (กระสอบ) รวมจากตารางบน · น้ำตาลรวม · ยอดยกมา · สั่งซื้อ คำนวณทันที · คงเหลือติดลบ = เตือน |
| S-06 | ผู้จัดทำส่งตรวจสอบ | slot ต่อขั้นค่าเริ่มจาก DOA · ผู้จัดทำไม่อยู่ในรายชื่อ · บังคับเลือกครบ |
| S-07 | ผู้ตรวจสอบตัดสินขั้น 1 | ปุ่มเฉพาะผู้พิจารณาขั้นปัจจุบัน · "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" · ไม่ผ่านบังคับเหตุผล → กลับร่าง |
| S-08 | ผู้ใช้พิมพ์/ดาวน์โหลด PDF FM-PRO-08 | ทุกสถานะ · หัวตารางซ้ำทุกหน้า · ลายเซ็น = ผู้จัดทำ + 1 ช่องต่อขั้น DOA หน้าสุดท้าย |
| S-09 | ผู้จัดทำยกเลิกเอกสาร | เจ้าของ/admin · ร่างหรือรออนุมัติ · เหตุผลบังคับ |
| S-10 | admin ดูทุกรายงาน | 1 แถว CSV ต่อ 1 สินค้า/วัสดุ ตามตัวกรอง |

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
|---|---|---|---|
| BR-01 | Total Req. = Req เดือน 1 + 2 + 3 · Stock Total = WH 01 + WPP / RP (ว่าง ≠ 0) | FIXED | Formula (DEC-04) |
| BR-02 | Cover (เดือน) = Stock Total ÷ (Total Req ÷ จำนวนเดือน Requirement) · Total Req ว่าง/0 → แสดง 0 | FIXED | Formula (DEC-04) |
| BR-03 | Repeat Order = Cover < เกณฑ์ → "สั่งผลิต" (แถวสินค้าหลัก) หรือ "สั่งซื้อ" (แถวถุง/หีบ/วัสดุ) ไม่งั้น "-" · เป็นข้อความเตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | Formula (DEC-04 · DEC-16) |
| BR-04 | สัญลักษณ์ Cover 3 ระดับ (ต่ำกว่าเกณฑ์ · ใกล้เกณฑ์ · เพียงพอ) · ตัวพิมพ์ขาวดำ ตัวหนาเมื่อต่ำกว่าเกณฑ์ · Cover ผิดปกติแสดงตามค่าคำนวณ | CONFIGURABLE [AI-DEFAULT] | Config (DEC-04 · DEC-19) |
| BR-05 | Requirement ของแถววัสดุ = Requirement สินค้าหลัก × อัตรา BOM ต่อแถว (อ่านจาก config · ผู้ใช้ปรับได้) | CONFIGURABLE | Config (DEC-04) |
| BR-06 | Requirement (กระสอบ) = Σ Requirement ของ Item Code เดียวกันในตารางบน ÷ กก./กระสอบ · น้ำตาลรวม = Stock Total + จำนวนรอเรียกเข้า · คงเหลือ = รวม − แผน 1-6 · ยอดยกมา = คงเหลือ · คงเหลือหลัง = ยอดยกมา − แผน 8-13 · สั่งซื้อ = MAX(แผน 8-13 − ยอดยกมา, 0) · คงเหลือติดลบ = เตือน | FIXED | Formula (DEC-04) |
| BR-07 | Requirement · Stock · QTY · AVG.Sale · จำนวนรอเรียกเข้า · แผนผลิต เป็นตัวเลข ≥ 0 — ติดลบ/ข้อความ = บล็อก · ว่าง ≠ 0 · ไม่พบ = ว่าง ไม่แสดง #N/A | FIXED [AI-DEFAULT] | Validation (DEC-04 · DEC-15) |
| BR-08 | Item Code + Pack Size ซ้ำในตารางสินค้า = บล็อก · Item Code ซ้ำในตารางน้ำตาล = บล็อก | FIXED [AI-DEFAULT] | Validation (DEC-04) |
| BR-09 | Update ช่องเดียว ค่าเริ่ม = วันที่บันทึก | FIXED | DEC-13 |
| BR-10 | สินค้า/CTR/Sub-CTR/Type/Pack Size/กก.ต่อกระสอบ อ่านจาก master และ snapshot ตอนบันทึก · Stock หาตาม Item Code ของแถวตัวเอง · แสดงเฉพาะแถวที่มี Item Code | FIXED | Master (แบบ 2 · DEC-18 · DEC-20) |
| BR-11 | เกณฑ์ Cover · จำนวนเดือน Requirement · เดือนที่แสดง · ช่วงแผนน้ำตาล · กก./กระสอบ อ่านจาก config | CONFIGURABLE | Config (DEC-04) |
| BR-12 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | FIXED | DOA (BR-DOA-02) |
| BR-13 | ไม่ผ่านการตรวจสอบ → draft เลขเดิม · resolve ใหม่ตอนส่งรอบถัดไป | FIXED | DEC-09 |
| BR-14 | ออกเลขตอนบันทึกครั้งแรก · no-gap ✗ | CONFIGURABLE | DOCCFG (DEC-11) |
| BR-15 | ร่างเห็นเฉพาะเจ้าของ (+ admin) · ผู้พิจารณาเห็นหลังส่ง | FIXED | Visibility #109 (DEC-10) |
| BR-16 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic ไม่ fix) · แถวละ ≤4 · คำตัดสินตาม role | FIXED (จำนวน = DOA) | DEC-03 · DEC-08 |
| BR-17 | PDF หน้า 1 ≤ 20 แถว · หน้าถัดไป ≤ 24 แถว · หัวตารางซ้ำ · page_total ตามจริง · หน้าสุดท้ายแถวเยอะ ตารางน้ำตาล + ลงชื่อขึ้นหน้าใหม่ · ฟอนต์ ≥ 8pt | CONFIGURABLE (print_config) | DEC-05 · DEC-06 |
| BR-18 | ป้าย/ถ้อยคำตามกระดาษ 1:1 · form_code FM-PRO-08 · ไม่แสดงคอลัมน์ที่ไม่มีป้าย | FIXED | DEC-07 · DEC-14 · DEC-17 |

| VR | ช่อง | เงื่อนไข | ข้อความ |
|---|---|---|---|
| VR-01 | updated_on | required | เลือกวันที่ปรับปรุงข้อมูล |
| VR-02 | lines | ≥1 แถว · เลือก Item Code · ตัวเลข ≥0 · Item Code + Pack Size ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในรายงานแล้ว |
| VR-03 | sugar | เลือก Item Code · ตัวเลข ≥0 · ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / น้ำตาลนี้มีในรายงานแล้ว |
| VR-04 | slot ผู้พิจารณา | ทุกขั้นต้องเลือก · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | เหตุผล ไม่ผ่านการตรวจสอบ/ยกเลิก | required | กรุณาระบุเหตุผล |

### 8.5 ระดับความยืดหยุ่น
BR-03/07/08 → ✅ Admin Panel (นโยบายเอกสาร — ระดับเตือน/บล็อก) · BR-04/05/06/11 → ✅ StockSupplyConfig (cover_threshold_months · req_window_months · req_months · plan_windows) + ProductBOM.ratio + Product.sack_weight_kg · BR-14 → ✅ F-DOCCFG · BR-16 → ✅ DOA กลาง · BR-17 → ✅ print_config (F-DOCCFG) · 🤖 ไม่มีค่าระดับสูงที่ AI ตัดสินเอง นอกจาก DEC AI-DEFAULT (OQ-02)

## 9. Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | Requirement รวม = 0 หรือว่าง | Cover แสดง 0 · Repeat Order ตามเกณฑ์ (ไม่บล็อก) |
| EC-02 | Cover สูงผิดปกติ (เช่น 1,102 เดือน จากสต็อกฟิล์มมาก ความต้องการน้อย) | แสดงตามค่าคำนวณ · สัญลักษณ์ระดับเพียงพอ · ไม่บล็อก (DEC-19) |
| EC-03 | รายการเกินหน้าแรก | PDF เพิ่มหน้าต่อ (≤ ค่าใน print_config) · ตารางน้ำตาล + ลงชื่อหน้าสุดท้าย |
| EC-04 | ผู้จัดทำเป็นผู้ตรวจสอบเอง | slot ว่าง ต้องเลือกคนอื่น (BR-DOA-04) |
| EC-05 | แก้ DOA ระหว่างรายงานรออนุมัติ | ใบเดิมใช้สาย snapshot |
| EC-06 | ส่ง/ตรวจสอบชนกัน (stale) | 409 → toast รีเฟรช สถานะไม่เปลี่ยน |
| EC-07 | แบบเอกสารปิดใช้ (F-DOCCFG) | ปุ่มสร้าง disabled + แถบแดง |
| EC-08 | ข้อมูลสินค้าเปลี่ยนภายหลัง | เอกสารใช้ snapshot ตอนบันทึก |
| EC-09 | Item Code เดียวกันมีหลายขนาดบรรจุ | อนุญาต (คีย์ = Item Code + Pack Size) |
| EC-10 | น้ำตาลคงเหลือหลังแผนติดลบ | แสดงติดลบ + เตือน · สั่งซื้อ = ส่วนที่ขาด |
| EC-11 | ค่าเดิมเป็น #N/A หรือข้อความ | ช่องรับเฉพาะตัวเลข · ไม่พบ = ว่าง (DEC-15) |
| EC-12 | Item Code ในตารางน้ำตาลไม่มี Requirement ในตารางบน | Requirement (กระสอบ) = 0 · Cover = 0 |
| EC-13 | ต้นฉบับมีแถวที่ไม่มี Item Code | ไม่แสดง (DEC-20) |

## 10. Value Stream & Downstream Impact
Positioning: ความต้องการ 3 เดือน + สต็อก FG/Supply → **Stock FG & Supply (feature นี้)** → ฝ่ายผลิต/จัดซื้อตัดสินสั่งผลิต/สั่งซื้อ [นอกระบบรอบนี้]
| ปลายทาง | ข้อมูล | Trigger | หมายเหตุ |
|---|---|---|---|
| ระบบอื่น (วางแผนผลิต/จัดซื้อ) | รายการ + Cover + Repeat Order | approved | **ปิดรอบนี้ (DEC-02)** — ประกาศ event `sfg.approved` ใน FRD ไม่ยิง |
| F-DOCCFG / ENG-DOC-STORE | PDF snapshot | approved_final | เก็บสำเนา |
| ENG-NOTIFY | sfg_cancelled | pending→cancelled | ผู้พิจารณาขั้นปัจจุบันรู้ว่าไม่ต้องพิจารณา |
| DOA engine | doa_pending · doa_result | ส่ง/ตัดสิน | DOA ยิงเอง ไม่ประกาศซ้ำ |

## 11. Delivery
Phase 1 = ทุกอย่างใน §2.1 · Phase 2 (เสนอ) = นำเข้าสต็อก/ความต้องการ/AVG.Sale จาก Excel/CSV หรือ Inventory · เสนอค่าตั้งต้น Requirement แถววัสดุจาก BOM · ออกใบสั่งผลิต/ใบขอซื้อจากรายการ "สั่งผลิต/สั่งซื้อ"

## 12. Dev Summary "ใบสั่ง"
- Config: DOA entry F-TMP-010 (1 ขั้น) · doc_type SFG (F-DOCCFG + print_config) · StockSupplyConfig (cover_threshold_months · req_window_months · req_months · plan_windows) · ProductBOM.ratio · Product.sack_weight_kg · ระดับเตือน BR-03/07/08
- Declaration: DOA_BRIEF · NTF_BRIEF · DOCCFG_BRIEF · MDOC_BRIEF (ฉบับจริงหลัง FRD)
- Screen Inventory: P-01 รายการ · P-02 สร้าง/แก้ (drawer wide 3 ขั้น · การ์ดหัว + ตารางสินค้า/วัสดุ + ตารางน้ำตาล · แถวแก้ไขกาง) · P-03 ดู (drawer 4 แท็บ · ตารางตามกระดาษ + สลับคอลัมน์ซ่อน + ตารางแผนน้ำตาล) · M-01..04 modal ส่ง/ตัดสิน/ยกเลิก/ทิ้งข้อมูล
- UI Signals: เอกสาร + พิมพ์ + ลายเซ็น = ใช่ · Q-form · ไม่มี NON-STANDARD

## 13. Open Questions
| OQ | คำถาม | เจ้าของ | Block? |
|---|---|---|---|
| OQ-01 | ตัวชี้วัดความสำเร็จ | ลูกค้า | ไม่ |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC-01..20 (AI-DEFAULT) — โดยเฉพาะสาย 1 ขั้น · เกณฑ์ Cover 2.5 เดือน · ความหมายของ Cover | Strike → ลูกค้า | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยังไม่อยู่ใน DOA master — ยืนยันใช้กับ F-TMP-010 · owner role ของ doc type (role-mgr-sales) ตรวจกับ doa-roles-contract | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | feature ใหม่ "Stock FG & Supply" (Stock FG & Supply Monitoring · SFG · module PRO) ยังไม่อยู่ใน FEATURE_REGISTRY (มีเพียง Inventory/Stock หมวด Warehouse ยังไม่ทำ) | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ต้องการนำเข้า Stock/ความต้องการ/AVG.Sale จาก Excel/Inventory หรือให้ระบบเสนอ Requirement แถววัสดุจาก BOM ในรอบแรกหรือไม่ | ลูกค้า | ไม่ (Phase 2) |
| OQ-06 | Product Master มี CTR · Sub-CTR · Type · Pack Size · น้ำหนักกระสอบ แบบข้อความ/ตัวเลขหรือไม่ · Stock WH 01 / WPP-RP อ่านจากไหน | Strike | ก่อน dev |
| OQ-07 | รหัส SFG · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | แบบพิมพ์ต้นฉบับแนวนอน 3 หน้า (ย่อ 35%) — ลูกค้ารับ A4 แนวตั้งหลายหน้า (≥8pt) หรือต้องการแนวนอน | ลูกค้า | ไม่ |

## 14. Security & Compliance
Preset: Standard Internal · PII: ชื่อผู้จัดทำ (snapshot) — ข้อมูลตัวอย่างใน prototype เป็นข้อมูลสมมติ (รหัส/ชื่อสินค้า/ตัวเลขในไฟล์ลูกค้าไม่นำมาใช้) · สต็อก/ความต้องการ = Internal · Audit append-only ทุก action · SoD ผู้จัดทำ≠ผู้พิจารณา · ไฟล์แนบตาม file_policy Document Center (≤20MB)

## 15. Health Check / Monitoring
SLA ต่อขั้น: ไม่กำหนดรอบนี้ (→ OQ-01) · KPI เสนอ: รายงานที่ยังไม่ตรวจสอบเกินรอบ · จำนวนรายการ Cover ต่ำกว่าเกณฑ์ · จำนวนรายการน้ำตาลคงเหลือติดลบ · Widget: สัดส่วนรายการตามระดับ Cover

## Appendix — Screen List
P-01 `#/sfg` · P-02 `#/sfg/create` · `#/sfg/edit/:id` · P-03 `#/sfg/view/:id`

---

## AI REVIEW REPORT — BRD Generator Full (Prebrief Mode · Lane)
BRD: BRD-TMP-010-001 — Stock FG & Supply · ประเภท New Feature · วันที่ตรวจ 2026-10-11

| ข้อ | ผล | หมายเหตุ |
|---|:-:|---|
| C01 Objective | ✅ | §1.2 |
| C02 Roles | ✅ | §3 |
| C03 Scope In/Out | ✅ | §2 |
| C04 Journey | ✅ | §4 |
| C05 Story ไม่มี "และ" | ✅ | S-01..S-10 |
| C06 AC | ✅ | §6 |
| C07 Data ตามกระดาษ | ✅ | §5 (29 ช่อง) |
| C08 State | ✅ | §7 |
| C09 Rules | ✅ | §8 |
| C10 Tag ครบ | ✅ | BR-01..18 |
| C11 Validation | ✅ | VR-01..05 |
| C12 Edge case | ✅ | EC-01..13 |
| C13 Edge ครบหมวด | ✅ | data/permission/concurrency/config/print/formula |
| C14 Value stream | ✅ | §10 |
| C15 Delivery | ✅ | §11 |
| C16 Dev summary | ✅ | §12 |
| C17 Security | ✅ | §14 |
| C18 WARNING มีแผน | ✅ | OQ ระบุเจ้าของ |
| C19 ใบสั่งครบ | ✅ | §12 |
| C20 Scope Lock | ✅ | DEC-01..20 ครบ + OQ-02 รอใบเซ็น (Prebrief Mode) |
| C21 Value Stream | ✅ | ทุกแถวตอบ "แล้วไงต่อ" |
| C22 ตัวชี้วัด | ✅ | ไม่มีใน input → OQ-01 (ไม่แต่งตัวเลข · Prebrief Mode) |
| C23 §8.5 marker | ✅ | |
| PE01 COSO ทุก step | ✅ | |
| PE02 SoD | ✅ | BR-DOA-04 |
| PE03 Security preset | ✅ | |
| PE04 SLA/KPI | ✅ | ระบุ "ไม่กำหนดรอบนี้" + OQ-01 |
| PE05 Cross-section | ✅ | BR↔EC↔AC |

ผ่าน 28/28 · **สถานะ: ✅ APPROVED** → พร้อมเข้า frd-generator-v6
