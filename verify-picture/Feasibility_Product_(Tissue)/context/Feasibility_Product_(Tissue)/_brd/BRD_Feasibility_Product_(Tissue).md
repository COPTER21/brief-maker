# BRD: Feasibility Product (Tissue) (วิเคราะห์ต้นทุนและ Margin ต่อช่องทาง)

| Field | Value |
|---|---|
| BRD ID | BRD-TMP-005-001 |
| Feature | F-TMP-005 Feasibility Product (Tissue) (รหัส feature ชั่วคราว) |
| BRD Type | New Feature (แบบ 2 · ดึงข้อมูลเดิม) |
| Version | 1.0 |
| Status | **APPROVED (Prebrief Mode · Lane)** — DEC แทน Scope Lock จนมีใบเซ็นลูกค้า |
| Module | Sales / Product Pricing (Feasibility ต้นทุน–ราคา–Margin) · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Customer | แบบฟอร์ม FM-PRO-02 Rev.00 : 01/07/2569 (ไฟล์ xlsx ชีต FM-PRO-02) |
| Request | REQ-TMP-005 (ชั่วคราว — รอเลขจริงจาก F186) |
| Input | PREBRIEF_REQ-TMP-005_v2 · FORM_SPEC.json (126 ช่อง · สูตร 55 · ค่าคงที่ 6 · ข้อมูลขัดกัน 14) · DECISIONS.lock (26 DEC · พร้อมเริ่มทำ) · feature.html (audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Created / Updated | 2026-10-11 |

## Changelog
- v1.0 (2026-10-11): สร้างผ่าน brd-generator-full v2.3 Prebrief Mode (doc-master-pipeline ขั้น 7 · โหมดไม่เฝ้า)

---

## 1. Business Context
### 1.1 ปัญหา / โอกาส
ฝ่ายผลิตภัณฑ์และส่งเสริมการค้าทำ Feasibility ของสินค้ากระดาษทิชชูใน Excel (FM-PRO-02) — คำนวณต้นทุนต่อลังจากม้วนแม่และค่าแปรรูป เทียบ Transfer Price (ราคาโอนจากผู้ผลิต WPP) แล้วคิด Net receive/Margin ต่อช่องทางขาย Modern Trade (Normal · In-store · Mail) · General Trade (ขั้นราคาตามจำนวนลัง) และออนไลน์ (Shopee/Lazada/Tiktok/Makro pro/Platform) · สูตรในไฟล์ไม่สม่ำเสมอ (Margin MT ใช้ราคาปัจจุบันแต่ GT ใช้ราคาใหม่ · ตาราง B Margin = 100% เพราะอ้างช่องว่าง · ค่าขนส่งพิมพ์ตายตัว · #DIV/0!) · ค่าทับสูตรด้วยมือ · ไม่มีเลขที่ · ลงนามผู้นำเสนอ/ผู้ตรวจสอบ/ผู้อนุมัติบนกระดาษ · ต้นทุนเป็นข้อมูลลับแต่อยู่ไฟล์เดียวกับที่ส่งต่อ
### 1.2 เป้าหมาย
1. ขึ้นแบบฟอร์มเป็นเอกสารในระบบ ช่องตรงกระดาษ 1:1 · PDF หน้าตาแบบเดิม (Replica · 2 หน้า A4 · ไม่พิมพ์ต้นทุน)
2. ข้อมูลสินค้า (รหัส · แบรนด์ · ชื่อ · Category · สเปกค่าเริ่ม) ดึงจาก Product Master
3. คำนวณต้นทุน · Transfer Price ต่อหน่วย · Net receive · Margin ทุกช่องทางให้อัตโนมัติด้วยสูตรชุดเดียว (แก้สูตรที่ขัดกันในต้นฉบับ)
4. ผ่านผู้ตรวจสอบและผู้อนุมัติตามสาย DOA กลาง · เตือน Margin ติดลบก่อนส่งและตอนพิจารณา
### 1.3 ตัวชี้วัด
ไม่มีใน input → **OQ-01** (ห้ามแต่งตัวเลข) · เสนอให้ลูกค้าเลือก: จำนวนช่องทางที่ Margin ติดลบต่อใบ · เวลาจากจัดทำถึงอนุมัติ · จำนวนรอบส่งกลับแก้
### 1.4 ที่มา
แบบฟอร์มลูกค้า (xlsx · ชีต FM-PRO-02 · A4 แนวนอน 3 หน้า · คอลัมน์ต้นทุนซ่อนตอนพิมพ์) → FORM_SPEC 126 ช่อง (หัว 6 · สินค้า 92 · ช่องทางออนไลน์ 28) + ลงนาม 3 จุด · สูตร 55 · gate 10 หมวดตอบอัตโนมัติ (โหมดไม่เฝ้า) = AI-DEFAULT ทุกหมวด

## 2. Scope
### 2.1 In Scope
- รายการ Feasibility (ค้นหา · กรอง สถานะ/ปีราคา/หน่วยงาน · แบ่งหน้า 10/25/50 · CSV 1 แถวต่อช่องทาง ไม่รวมต้นทุน)
- สร้าง/แก้ร่าง wizard 3 ขั้น (ข้อมูลหลัก Feasibility › เอกสารแนบ › ตรวจสอบและยืนยัน) · สินค้าไม่จำกัดแถว · ช่องทางออนไลน์ไม่จำกัดแถวต่อสินค้า
- หัวใบ: ปีราคา · วันมีผล Transfer Price ปัจจุบัน/ใหม่ · คำนวณลิขสิทธิ์ (ปี/วันที่ ไม่บังคับ)
- สินค้าแต่ละรายการเลือก ตาราง A (Modern Trade / General Trade) หรือ ตาราง B (ออนไลน์) — สเปก · ต้นทุน 8 รายการ · Transfer Price · ราคา/ค่าใช้จ่ายช่องทาง
- คำนวณ Net Weight · Yield · Cost Paper · Total Cost · +GP เป้าหมาย · THB/unit · Margin · Net receive/Margin ทุกช่องทาง
- ดูรายละเอียด 4 แท็บ (รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ) · ต้นทุนแสดงเป็นหมวดข้อมูลลับ
- ส่งอนุมัติ DOA dynamic (ค่าเริ่ม 2 ขั้น: ผู้ตรวจสอบ → ผู้อนุมัติ · เลือกคนต่อขั้น) · ไม่ผ่าน/ไม่อนุมัติ → กลับร่างเลขเดิม · ยกเลิก (เหตุผลบังคับ)
- บล็อก: ค่าติดลบ · % ≥ 100 · หน่วย ≤ 0 · สินค้าซ้ำในตาราง · ช่องทาง+หน่วยขายซ้ำ · ไม่มี Length หรือ L+Sheets · สินค้าออนไลน์ไม่มีช่องทาง · วันมีผลใหม่ก่อนปัจจุบัน · เตือน: Margin ติดลบ · ช่องทางออนไลน์ยังไม่มีราคา
- แนบไฟล์ระดับเอกสาร · PDF FM-PRO-02 Replica ทุกสถานะ · เลขที่ FPT จาก ENG-DOC-NUM
### 2.2 Out of Scope
- อัปเดต Price List / Transfer Price / Product Master / ต้นทุนมาตรฐาน · ส่งต่อระบบอื่น (DEC-01 · DEC-02)
- ดึงต้นทุนม้วนแม่/ค่าแปรรูปจากบัญชีต้นทุนอัตโนมัติ (เสนอ Phase 2 · OQ-05) · คิด Margin คันรถกระบะ (OQ-08)
- ทำซ้ำเอกสาร · ประกาศ (DEC-12)
### 2.3 Assumptions
- Product (F-PRODUCT-MASTER-001) มี รหัส · แบรนด์ · ชื่อ · Category · UOM conversion (units/ctn) — สเปกกระดาษ (GSM · PLY · ขนาด · Length · Sheets · Pulp · WPP Code) ถ้า Product ยังไม่มี attribute ให้ผู้ใช้กรอกในเอกสาร (OQ-06)
- ผู้นำเสนอ/ตำแหน่ง/หน่วยงานมาจาก Employee · อัตรา VAT จาก TaxConfig · GP เป้าหมาย/อัตราสูญเสียพัสดุ/รายการช่องทาง/ขั้นราคา GT จาก FeasibilityConfig (feature ตั้งค่าใหม่ → OQ-04)
### 2.4 Scope Lock (ชั่วคราว = DECISIONS.lock · ยังไม่มีใบเซ็น → OQ-02)
| DEC | หมวด | มติ | ที่มา | ใช้ที่ |
|---|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT | html, thai-doc, brd, frd, tests, ntf-declaration |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง) | AI-DEFAULT | brd, frd |
| DEC-03 | G2 | สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-mgr-sales · วงเงิน: ไม่มี | AI-DEFAULT | html, doa-declaration, frd, tests |
| DEC-04 | G3 | ค่าคงที่อ่านจาก config: "1.07 (÷1.07 ใน Net Ex-vat · Price EX-VAT)" → TaxConfig.vat_rate, "GP10% (Total Cost +GP10%)" → FeasibilityConfig.target_gp_pct, "สูญเสีย 3%" → FeasibilityConfig.parcel_loss_pct, "32 (=IFERROR(32/AP,0))" → products[].cost_freight (Cost Freight ของสินค้า), "Shopee · Lazada · Tiktok · Makro pro · Platfrom (+ CTN.)" → FeasibilityConfig.online_channels, "Step 1 1-4 Ctn. · Step 2 5 Ctn. Up · คันรถ" → FeasibilityConfig.gt_price_steps · คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · VAT 1.07 อ่านจาก TaxConfig.vat_rate · GP เป้าหมาย 10% · สูญเสียพัสดุ 3% · รายการช่องทางออนไลน์ · ขั้นราคา GT อ่านจาก FeasibilityConfig · ทุกช่องทาง (MT Normal/In-store/Mail · GT · ออนไลน์) คิด Margin จาก Transfer Price ใหม่ (วันมีผลล่าสุด) ของสินค้าแถวนั้น — แก้ต้นฉบับที่ MT ใช้ราคาปัจจุบัน/พิมพ์ 0 ทับสูตร · THB/unit = Transfer Price ÷ units/ctn ทุกตาราง (แก้ =AK/AP) · ออนไลน์: ค่าขนส่ง WPP-WH = Cost Freight ของสินค้า ÷ Pack Per Carton (แก้ 32 ตายตัว) · Margin = Net receive − Transfer Price ใหม่ ÷ Pack Per Carton (แก้ =BM-AJ) · ตัวหาร 0 → แสดง 0 ไม่ error · Margin ติดลบ = เตือน (สีแดง) ไม่บล็อก · ราคา/ต้นทุน/จำนวนติดลบ = บล็อก · % ต้อง 0–99.99 (≥100 บล็อก) · units/ctn และ Pack Per Carton > 0 (บล็อก) · สินค้าซ้ำในตารางเดียวกัน = บล็อก · ช่องทาง+หน่วยขายซ้ำในสินค้าเดียวกัน = บล็อก · สินค้าตาราง B ต้องมีช่องทางอย่างน้อย 1 แถว (บล็อก) · In-store GP/Trade term/DC/ขนส่ง/Licensing เว้นว่าง = ใช้ค่าของ Normal (แก้ได้) ตามสูตรต้นฉบับ =AS =AW =AY =BA =BC · ช่องทาง MT/GT ที่ยังไม่มีราคา (RSP/ราคา Step = 0 หรือว่าง) ไม่คิด Net receive/Margin (แสดง -) · Mail คิดต่อจาก In-store · สินค้าระบุแบบม้วน (Length) หรือแบบแผ่น (L + Sheets) อย่างน้อยหนึ่งแบบ (บล็อก) · Net Weight เลือกสูตรตามแบบ · วันมีผล Transfer Price ใหม่ต้องไม่ก่อนวันมีผลปัจจุบัน (บล็อก) · Margin % เมื่อ Net receive ≤ 0 แสดง 0 | AI-DEFAULT | html, thai-doc, brd, frd, tests |
| DEC-05 | G4 | รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 3 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-06 | G4 | ช่องทางขายออนไลน์ของสินค้า (ตาราง B): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 10 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-07 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) | AI-DEFAULT | html, thai-doc, brd, frd |
| DEC-08 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณาในระบบ) | AI-DEFAULT | thai-doc, html, doccfg-declaration, frd |
| DEC-09 | G7 | ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ draft, pending · ต้องมีเหตุผล | AI-DEFAULT | html, frd, tests, doa-declaration |
| DEC-10 | G8 | มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT | html, frd, tests |
| DEC-11 | G9 | ออกเลขเมื่อบันทึกครั้งแรก · รหัส FPT | AI-DEFAULT | doccfg-declaration, html, frd |
| DEC-12 | G10 | ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV | AI-DEFAULT | html, brd, frd, ntf-declaration |
| DEC-13 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ทุกช่องทางคิด Margin จาก Transfer Price ใหม่ (tp_new) · ไม่ให้พิมพ์ค่าทับสูตร (พบ: MT คิด Margin จาก Transfer Price ปัจจุบัน (AF มีผล 1 มี.ค.) แต่ GT คิดจาก Transfer Price ใหม่ (AK มีผล 1 ก.ค.) · แถว 7, 9 พิมพ์ 0 ทับสูตร Margin MT) | FORM_SPEC | html, frd, tests |
| DEC-14 | VALID | กฎตรวจจากตัวอย่างลูกค้า: THB/unit = Transfer Price ÷ units/ctn ทุกตาราง (พบ: =AK/AP หาร Pack Per Carton แต่ AG และตาราง B หาร units/ctn — แถว 8 ต่างกัน (AP 12 · P 144 → 43.75 vs 3.65)) | FORM_SPEC | html, frd, tests |
| DEC-15 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Margin = Net receive − (Transfer Price ใหม่ ÷ Pack Per Carton ของแถว) (พบ: =BM-AJ แต่ AJ ว่าง → Margin = Net receive (100%) ทุกแถว) | FORM_SPEC | html, frd, tests |
| DEC-16 | VALID | กฎตรวจจากตัวอย่างลูกค้า: แถวช่องทางใช้ Transfer Price ของสินค้าที่ผูก (product_no) (พบ: อ้าง $AF$7 (สินค้าแถวแรกตาราง A = 205) แทนสินค้าของตัวเอง (320)) | FORM_SPEC | html, frd, tests |
| DEC-17 | VALID | กฎตรวจจากตัวอย่างลูกค้า: อ่าน Cost Freight ของสินค้า ÷ Pack Per Carton (พบ: =IFERROR(32/AP,0) — 32 พิมพ์ตายตัว) | FORM_SPEC | html, frd, tests |
| DEC-18 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ตัวหาร 0 → แสดง 0 และเตือน "ยังไม่มีราคาขาย" (พบ: Price (EX-VAT) = 0 → #DIV/0!) | FORM_SPEC | html, frd, tests |
| DEC-19 | VALID | กฎตรวจจากตัวอย่างลูกค้า: สูตรเดียวกันทุกแถว Margin ÷ Net receive (พบ: สูตรอ้างช่องผิด (=CL8/CK8 · =CN8/CM8 · =CP8/CO8)) | FORM_SPEC | html, frd, tests |
| DEC-20 | VALID | กฎตรวจจากตัวอย่างลูกค้า: คง 1:1 เป็นราคาแสดงอย่างเดียว · รอลูกค้ายืนยันว่าต้องคิด Margin คันรถกระบะไหม (พบ: มีราคาแต่ไม่มี Net receive/Margin ของคันรถกระบะ (Net คันรถใช้ คันรถใหญ่)) | FORM_SPEC | html, frd, tests |
| DEC-21 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ใบเดียวใช้วันมีผลชุดเดียว (tp_current_effective · tp_new_effective) ทั้ง 2 ตาราง (พบ: คอลัมน์ AK ตาราง B หัว "มีผล 1 มีนา 69" แต่ตาราง A "มีผล 1 กรกฎาคม 69") | FORM_SPEC | html, frd, tests |
| DEC-22 | VALID | กฎตรวจจากตัวอย่างลูกค้า: คง 1:1 เป็นช่องไม่บังคับ ไม่เข้าสูตร (พบ: คำนวน ลิขสิทธิ์ (AU/AV) ว่างทุกแถว · Price (EX-VAT) % (BF) = 0 ทุกแถว · ไม่มีสูตรใช้) | FORM_SPEC | html, frd, tests |
| DEC-23 | VALID | กฎตรวจจากตัวอย่างลูกค้า: คงความหมายตามต้นฉบับ (ราคาหลังหัก) · ป้ายในระบบเติม "หลังหัก" (พบ: ช่องหัว "GP Baht" เก็บราคาหลังหัก GP (123.75) ไม่ใช่ยอด GP (41.25)) | FORM_SPEC | html, frd, tests |
| DEC-24 | VALID | กฎตรวจจากตัวอย่างลูกค้า: แก้คำสะกดผิดชัดเจน (G5): Yield · Net receive · Margin · Baht · Platform · คำนวณ (พบ: Yeild · Net recive · Magin · Bath · Platfrom · คำนวน) | FORM_SPEC | html, frd, tests |
| DEC-25 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Margin ติดลบ = เตือน (แสดงสีแดง) ไม่บล็อก · ราคา/ต้นทุน/% ติดลบ = บล็อก · % ≥ 100 = บล็อก (พบ: Makro pro / Platform PC. ราคา 0 → Net receive ติดลบ (12.91) · GT Step 2 Margin ติดลบ (5.00)) | FORM_SPEC | html, frd, tests |
| DEC-26 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ไม่พิมพ์ลงแบบพิมพ์ · ในระบบเห็นเฉพาะเจ้าของ ผู้พิจารณา และ admin role (พบ: คอลัมน์ต้นทุน (F,H,I,Q–AI) ซ่อนตอนพิมพ์ — ข้อมูลลับทางการค้า) | FORM_SPEC | html, frd, tests |

## 3. Roles & Permissions (COSO)
| Role | COSO | ทำอะไร |
|---|---|---|
| ผู้นำเสนอ (เจ้าหน้าที่พัฒนาผลิตภัณฑ์/ส่งเสริมการค้า) | Maker | สร้าง/แก้ร่าง · ส่ง · ยกเลิกของตัวเอง (ร่าง/รออนุมัติ) |
| role-line-manager (ผู้ตรวจสอบ) | Checker | ขั้น 1 ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ |
| role-mgr-sales (ผู้อนุมัติ) | Approver | ขั้น 2 อนุมัติ / ไม่อนุมัติ |
| admin role หน่วยงานเจ้าของ (เจ้าหน้าที่ควบคุมเอกสาร) | Monitor | เห็นทั้งหมด · ยกเลิกได้ · CSV |

| Action | Maker | ผู้ตรวจสอบ | ผู้อนุมัติ | Admin |
|---|:-:|:-:|:-:|:-:|
| ดูใบ (รวมต้นทุน) | ของตน | หลังส่ง (อยู่ในสาย) | หลังส่ง (อยู่ในสาย) | ทั้งหมด |
| สร้าง/แก้ร่าง | ✓ ของตน | – | – | – |
| ตัดสินขั้น | – | ขั้น 1 | ขั้น 2 | – |
| ยกเลิก | ✓ ของตน | – | – | ✓ |
SoD: ผู้นำเสนอพิจารณาใบตัวเองไม่ได้ (BR-DOA-04) · ต้นทุนไม่พิมพ์ลงแบบพิมพ์และไม่อยู่ใน CSV (DEC-10 · DEC-26)

## 4. User Journey
### 4.1 Happy Path
1. ผู้นำเสนอ: สร้าง → ปีราคา + วันมีผล Transfer Price ปัจจุบัน/ใหม่ → เพิ่มสินค้า (เลือกตาราง A หรือ B → เลือกสินค้า → สเปกขึ้นค่าเริ่ม → กรอกต้นทุน · Transfer Price → ตาราง A: ราคา MT Normal/In-store/Mail + GT · ตาราง B: เพิ่มช่องทางออนไลน์ทีละแถว) → เห็น Total Cost · Net receive · Margin สด → แนบไฟล์ → บันทึก (ได้เลข FPT) → ส่ง เลือกคนต่อขั้น
2. ขั้น 1 ผู้ตรวจสอบ "ตรวจสอบแล้ว" → ขั้น 2 ผู้อนุมัติ "อนุมัติ" → **อนุมัติแล้ว** · PDF เก็บสำเนา (approved_final)
### 4.2 Alternative
- ไม่ผ่านการตรวจสอบ / ไม่อนุมัติ → กลับร่างเลขเดิม + เหตุผล → แก้แล้วส่งใหม่ (resolve สายใหม่)
- Margin ติดลบ / ช่องทางยังไม่มีราคา → เตือนในฟอร์ม · หน้าตรวจสอบ · modal ส่ง/อนุมัติ · บันทึกได้
- ยกเลิก (ร่าง/รออนุมัติ) โดยเจ้าของหรือ admin → ใบรออนุมัติแจ้งผู้พิจารณาขั้นปัจจุบัน (fpt_cancelled)
```mermaid
flowchart LR
A[ร่าง] -->|ส่ง| B[รออนุมัติ ขั้น1 ผู้ตรวจสอบ]
B -->|ตรวจสอบแล้ว| C[ขั้น2 ผู้อนุมัติ]
C -->|อนุมัติ| E[อนุมัติแล้ว]
B & C -->|ไม่ผ่าน/ไม่อนุมัติ| A
A & B & C -->|ยกเลิก| X[ยกเลิก]
```

## 5. Data (จาก FORM_SPEC — ป้ายตามกระดาษ)
### 5.1 feasibility (header)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ | หมายเหตุ |
|---|---|---|---|:-:|---|
| (เลขที่ — ระบบ) | doc_no | text | auto ENG-DOC-NUM (FPT) | ✓ | |
| Transfer Price 2026 | price_year | number | ผู้ใช้กรอก | ✓ | คอลัมน์ AF5/AK5 · ปีราคา (ค.ศ.) ที่แสดงในหัว Transfer Price 2026 · Margin_2026 · |
| Transfer Price 2025 | price_prev_year | number | คำนวณ (server) |  | คอลัมน์ AE5 · ปีก่อนหน้า = ปีราคา − 1 |
| มีผล 1 มีนา 69 | tp_current_effective | date | ผู้ใช้กรอก | ✓ | คอลัมน์ AF6 · วันมีผล Transfer Price ปัจจุบัน |
| มีผล 1 กรกฎาคม 69 | tp_new_effective | date | ผู้ใช้กรอก | ✓ | คอลัมน์ AK6 · วันมีผล Transfer Price ใหม่ที่ใช้คิด Margin (ตาราง B หัว AK15 เขีย |
| คำนวน ลิขสิทธิ์ | license_calc_year | number | ผู้ใช้กรอก |  | คอลัมน์ AU5:AU6 · หัวคอลัมน์ AU6 = 2026 (ไม่มีค่าในแถว) · ไม่บังคับ |
| คำนวน ลิขสิทธิ์ (วันที่) | license_calc_date | date | ผู้ใช้กรอก |  | คอลัมน์ AV6 · หัวคอลัมน์ AV6 = 1-Mar-25 (ไม่มีค่าในแถว) · ไม่บังคับ |
| (ผู้นำเสนอ) | employee_id → name/position/dept snapshot | ref | Employee (ผู้สร้าง) | ✓ | ลงนามผู้นำเสนอ |
| + DOA fields | approval_status · doa_ref · approval_chain (jsonb snapshot) · approved_by · approved_at | | DOA | | |
### 5.2 feasibility_product (สินค้า — ตาราง A/B · 3 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ | คอลัมน์ต้นฉบับ |
|---|---|---|---|:-:|---|
| ตารางราคาของสินค้า | price_table (mt_gt / online) | enum | ผู้ใช้เลือก | ✓ | ตำแหน่งตาราง |
| No. | seq | numeric(14,4) | ระบบ | ✓ | A  |
| Code | product_code | uuid + snapshot | Product Master (snapshot) | ✓ | C  |
| Brand | brand | varchar(200) | Product Master (snapshot) | ✓ | B  |
| Description | description | varchar(200) | Product Master (snapshot) | ✓ | D  |
| Category | category | varchar(200) | Product Master (snapshot) | ✓ | E  |
| WPP Code | wpp_code | varchar(200) | ผู้ใช้กรอก |  | F · ไม่พิมพ์ |
| Pulp | pulp | varchar(200) | ผู้ใช้กรอก | ✓ | G  |
| Parent roll Base sheet | parent_roll_grade | varchar(200) | ผู้ใช้กรอก |  | H · ไม่พิมพ์ |
| Parent roll Cost | parent_roll_cost | numeric(14,4) | ผู้ใช้กรอก | ✓ | I · ไม่พิมพ์ |
| GSM | gsm | numeric(14,4) | ผู้ใช้กรอก | ✓ | J  |
| PLY | ply | numeric(14,4) | ผู้ใช้กรอก | ✓ | K  |
| Sheet Size (cm.) W | sheet_w_cm | numeric(14,4) | ผู้ใช้กรอก | ✓ | L  |
| Sheet Size (cm.) L | sheet_l_cm | numeric(14,4) | ผู้ใช้กรอก |  | M  |
| Length m. | length_m | numeric(14,4) | ผู้ใช้กรอก |  | N  |
| Sheets | sheets | numeric(14,4) | ผู้ใช้กรอก |  | O  |
| units/ctn | units_per_ctn | numeric(14,4) | ผู้ใช้กรอก | ✓ | P  |
| Net Weight kg/ctn | net_weight_kg | numeric(14,4) | คำนวณ (server) |  | Q · ไม่พิมพ์ |
| %Loss | loss_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก | ✓ | R · ไม่พิมพ์ |
| Yeild | yield_ctn_per_ton | numeric(14,4) | คำนวณ (server) |  | S · ไม่พิมพ์ |
| Cost Paper | cost_paper | numeric(14,4) | คำนวณ (server) |  | T · ไม่พิมพ์ |
| Cost Core | cost_core | numeric(14,4) | ผู้ใช้กรอก |  | U · ไม่พิมพ์ |
| Cost Elec | cost_elec | numeric(14,4) | ผู้ใช้กรอก |  | V · ไม่พิมพ์ |
| Cost Labour | cost_labour | numeric(14,4) | ผู้ใช้กรอก |  | W · ไม่พิมพ์ |
| Cost Packaging | cost_packaging | numeric(14,4) | ผู้ใช้กรอก |  | X · ไม่พิมพ์ |
| Cost Conฯ | cost_conversion | numeric(14,4) | ผู้ใช้กรอก |  | Y · ไม่พิมพ์ |
| Cost Dep. | cost_depreciation | numeric(14,4) | ผู้ใช้กรอก |  | Z · ไม่พิมพ์ |
| Cost Freight | cost_freight | numeric(14,4) | ผู้ใช้กรอก |  | AA · ไม่พิมพ์ |
| Total Cost | total_cost | numeric(14,4) | คำนวณ (server) |  | AB · ไม่พิมพ์ |
| Total Cost +GP10% | total_cost_gp | numeric(14,4) | คำนวณ (server) |  | AC · ไม่พิมพ์ |
| Transfer Price 2025 | tp_prev | numeric(14,4) | ผู้ใช้กรอก |  | AE · ไม่พิมพ์ |
| Transfer Price 2026 (มีผล 1 มีนา 69) | tp_current | numeric(14,4) | ผู้ใช้กรอก | ✓ | AF · ไม่พิมพ์ |
| THB/unit (มีผล 1 มีนา 69) | tp_current_per_unit | numeric(14,4) | คำนวณ (server) |  | AG · ไม่พิมพ์ |
| Margin_2026 THB (มีผล 1 มีนา 69) | margin_current | numeric(14,4) | คำนวณ (server) |  | AH · ไม่พิมพ์ |
| Margin_2026 % (มีผล 1 มีนา 69) | margin_current_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | AI · ไม่พิมพ์ |
| Transfer Price 2026 (มีผล 1 กรกฎาคม 69) | tp_new | numeric(14,4) | ผู้ใช้กรอก | ✓ | AK  |
| THB/unit | tp_new_per_unit | numeric(14,4) | คำนวณ (server) |  | AL  |
| Margin_2026 THB | margin_new | numeric(14,4) | คำนวณ (server) |  | AM  |
| Margin_2026 % | margin_new_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | AN  |
| Packing size Pack Per Carton | pack_per_carton | numeric(14,4) | ผู้ใช้กรอก | ✓ | AP  |
| Modern Trade Normal LTP | mt_ltp | numeric(14,4) | ผู้ใช้กรอก |  | AQ  |
| Normal RSP In-vat / pack | mt_rsp | numeric(14,4) | ผู้ใช้กรอก |  | AR  |
| Normal GP % | mt_gp_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | AS  |
| Normal Net Ex-vat/Ctn | mt_net_exvat_ctn | numeric(14,4) | คำนวณ (server) |  | AT  |
| คำนวน ลิขสิทธิ์ 2026 | mt_license_calc_a | numeric(14,4) | ผู้ใช้กรอก |  | AU  |
| คำนวน ลิขสิทธิ์ 1-Mar-25 | mt_license_calc_b | numeric(14,4) | ผู้ใช้กรอก |  | AV  |
| Normal Trade term % | mt_trade_term_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | AW  |
| Normal Trade term Baht | mt_trade_term_amt | numeric(14,4) | คำนวณ (server) |  | AX  |
| Normal DC % | mt_dc_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | AY  |
| Normal DC Baht | mt_dc_amt | numeric(14,4) | คำนวณ (server) |  | AZ  |
| Normal ขนส่ง WPP-DC | mt_freight_dc | numeric(14,4) | ผู้ใช้กรอก |  | BA  |
| Normal Net /Ctn | mt_net_ctn | numeric(14,4) | คำนวณ (server) |  | BB  |
| Normal Licensing Fee % | mt_license_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BC  |
| Normal Licensing Fee Baht | mt_license_amt | numeric(14,4) | คำนวณ (server) |  | BD  |
| Normal Net receive | mt_net_receive | numeric(14,4) | คำนวณ (server) |  | BE  |
| Normal Margin (2026) Baht | mt_margin | numeric(14,4) | คำนวณ (server) |  | BF  |
| Normal Margin (2026) % | mt_margin_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | BG  |
| In-store RSP In-vat / pack | is_rsp | numeric(14,4) | ผู้ใช้กรอก |  | BH  |
| In-store GP % | is_gp_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BI  |
| In-store Net Ex-vat/Ctn | is_net_exvat_ctn | numeric(14,4) | คำนวณ (server) |  | BJ  |
| In-store Trade term % | is_trade_term_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BK  |
| In-store Trade term Baht | is_trade_term_amt | numeric(14,4) | คำนวณ (server) |  | BL  |
| In-store DC % | is_dc_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BM  |
| In-store DC Baht | is_dc_amt | numeric(14,4) | คำนวณ (server) |  | BN  |
| In-store ขนส่ง WPP-DC | is_freight_dc | numeric(14,4) | ผู้ใช้กรอก |  | BO  |
| In-store Net /Ctn | is_net_ctn | numeric(14,4) | คำนวณ (server) |  | BP  |
| In-store Licensing Fee % | is_license_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BQ  |
| In-store Licensing Fee Baht | is_license_amt | numeric(14,4) | คำนวณ (server) |  | BR  |
| In-store Net receive | is_net_receive | numeric(14,4) | คำนวณ (server) |  | BS  |
| In-store Margin (2026) Baht | is_margin | numeric(14,4) | คำนวณ (server) |  | BT  |
| In-store Margin (2026) % | is_margin_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | BU  |
| Mail (Compensate) RSP In-vat / pack | mail_rsp | numeric(14,4) | ผู้ใช้กรอก |  | BV  |
| Compensate per pack | mail_comp_pack | numeric(14,4) | คำนวณ (server) |  | BW  |
| Compensate per Carton | mail_comp_ctn | numeric(14,4) | คำนวณ (server) |  | BX  |
| Mail Net recive | mail_net_receive | numeric(14,4) | คำนวณ (server) |  | BY  |
| Mail Magin (2026) Baht | mail_margin | numeric(14,4) | คำนวณ (server) |  | BZ  |
| Mail Magin (2026) % | mail_margin_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | CA  |
| General Trade LTP | gt_ltp | numeric(14,4) | ผู้ใช้กรอก |  | CB  |
| GT Price List Step 1 1-4 Ctn. | gt_step1 | numeric(14,4) | ผู้ใช้กรอก |  | CC  |
| GT Price List Step 2 5 Ctn. Up | gt_step2 | numeric(14,4) | ผู้ใช้กรอก |  | CD  |
| GT Price List คันรถใหญ่ | gt_truck | numeric(14,4) | ผู้ใช้กรอก |  | CE  |
| GT Price List คันรถกระบะ | gt_pickup | numeric(14,4) | ผู้ใช้กรอก |  | CF  |
| ค่าขนส่ง WPP-WH | gt_freight_wh | numeric(14,4) | ผู้ใช้กรอก |  | CG  |
| ค่าขนส่ง WH-Cust. | gt_freight_cust | numeric(14,4) | ผู้ใช้กรอก |  | CH  |
| Net receive Step 1 1-4 Ctn. | gt_net_step1 | numeric(14,4) | คำนวณ (server) |  | CI  |
| Net receive Step 2 5 Ctn. Up | gt_net_step2 | numeric(14,4) | คำนวณ (server) |  | CJ  |
| Net receive คันรถ | gt_net_truck | numeric(14,4) | คำนวณ (server) |  | CK  |
| GT Margin Step 1 1-4 Ctn. (2026) Baht | gt_margin_step1 | numeric(14,4) | คำนวณ (server) |  | CL  |
| GT Margin Step 1 1-4 Ctn. (2026) % | gt_margin_step1_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | CM  |
| GT Margin Step 2 5 Ctn. Up (2026) Baht | gt_margin_step2 | numeric(14,4) | คำนวณ (server) |  | CN  |
| GT Margin Step 2 5 Ctn. Up (2026) % | gt_margin_step2_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | CO  |
| GT Margin คันรถ (2026) Baht | gt_margin_truck | numeric(14,4) | คำนวณ (server) |  | CP  |
| GT Margin คันรถ (2026) % | gt_margin_truck_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | CQ  |
### 5.3 feasibility_channel (ช่องทางออนไลน์ — ตาราง B · 10 แถวบนกระดาษ)
| ช่องบนกระดาษ | field | ชนิด | ที่มา | บังคับ | คอลัมน์ต้นฉบับ |
|---|---|---|---|:-:|---|
| สินค้า (No.) | product_no | uuid + snapshot | ผู้ใช้กรอก | ✓ | A16:A25  |
| Pack Per Carton | units_per_carton | numeric(14,4) | ผู้ใช้กรอก | ✓ | AP  |
| Channel | channel | varchar(50) | ผู้ใช้กรอก | ✓ | AQ  |
| Unit of Sale | unit_of_sale | varchar(50) | ผู้ใช้กรอก | ✓ | AR  |
| Pack size | pack_size | numeric(14,4) | ผู้ใช้กรอก | ✓ | AS  |
| Pack Sale | pack_sale | numeric(14,4) | ผู้ใช้กรอก | ✓ | AT  |
| PRICE LIST In-store | price_instore | numeric(14,4) | ผู้ใช้กรอก |  | AU  |
| PRICE LIST Mail | price_mail | numeric(14,4) | ผู้ใช้กรอก |  | AV  |
| Online Per 1 Pc. | price_online_pc | numeric(14,4) | ผู้ใช้กรอก | ✓ | AW  |
| Online (Pack) | price_online_pack | numeric(14,4) | คำนวณ (server) |  | AX  |
| (RSP) (IN-VAT) Baht | rsp_invat | numeric(14,4) | คำนวณ (server) |  | AY  |
| GP % | gp_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก | ✓ | AZ  |
| GP Baht | after_gp | numeric(14,4) | คำนวณ (server) |  | BA  |
| MARKETING COST % | mkt_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BB  |
| MARKETING COST Baht | after_mkt | numeric(14,4) | คำนวณ (server) |  | BC  |
| Total Price Baht | total_price | numeric(14,4) | คำนวณ (server) |  | BD  |
| Price (EX-VAT) PER PACK SALE Baht | price_exvat | numeric(14,4) | คำนวณ (server) |  | BE  |
| Price (EX-VAT) % | price_exvat_pct | numeric(7,4) (สัดส่วน) | ผู้ใช้กรอก |  | BF  |
| ขนส่ง WPP-WH (Ctn.) Baht | freight_wh_amt | numeric(14,4) | คำนวณ (server) |  | BH  |
| ขนส่ง WPP-WH % | freight_wh_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | BG  |
| ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ (Pack.) | parcel_pack_cost | numeric(14,4) | ผู้ใช้กรอก |  | BI  |
| สูญเสีย 3% (Pack.) | parcel_loss | numeric(14,4) | คำนวณ (server) |  | BJ  |
| ค่าขนส่งเอกชน | private_freight | numeric(14,4) | ผู้ใช้กรอก |  | BK  |
| ค่าโครงสร้างพื้นฐานแพลตฟอร์ม | platform_fee | numeric(14,4) | ผู้ใช้กรอก |  | BL  |
| Net receive (CTN.) Baht | net_receive | numeric(14,4) | คำนวณ (server) |  | BM  |
| Transfer Price ต่อหน่วยขาย | tp_per_sale_unit | numeric(14,4) | คำนวณ (server) |  | AF17:AK25  |
| Margin Bath | margin | numeric(14,4) | คำนวณ (server) |  | BN  |
| Margin % | margin_pct | numeric(7,4) (สัดส่วน) | คำนวณ (server) |  | BO  |
### 5.4 attachments → Document Center (ไฟล์ระดับเอกสาร)

## 6. User Stories
| ID | Story | AC หลัก |
|---|---|---|
| S-01 | ผู้นำเสนอสร้าง Feasibility ของปีราคา | ปีราคา/วันมีผล 2 ชุดบังคับ · ≥1 สินค้า · บันทึกได้เลข FPT |
| S-02 | ผู้นำเสนอใส่สินค้าตาราง A | เลือกสินค้าจาก master · สเปกขึ้นค่าเริ่ม · ต้นทุน/Transfer Price/Pack Per Carton บังคับ · ราคาช่องทางไม่บังคับ |
| S-03 | ผู้นำเสนอใส่สินค้าตาราง B | สินค้า + ช่องทาง ≥1 แถว · Channel/Unit/Pack/ราคา/GP บังคับ · ช่องทาง+หน่วยไม่ซ้ำ |
| S-04 | ระบบคำนวณต้นทุนและ Margin | สูตรชุดเดียวกับ PDF · Margin เทียบ Transfer Price ใหม่ · อัปเดตทันที |
| S-05 | ระบบเตือน Margin ติดลบ | แสดงสีแดง + แถบเตือนในฟอร์ม/รีวิว/รายละเอียด/modal · ไม่บล็อก |
| S-06 | ผู้นำเสนอส่งอนุมัติ | slot ต่อขั้นค่าเริ่มจาก DOA · ผู้นำเสนอไม่อยู่ในรายชื่อ · บังคับเลือกครบ |
| S-07 | ผู้ตรวจสอบตัดสินขั้น 1 | ปุ่มเฉพาะผู้พิจารณาขั้นปัจจุบัน · "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" |
| S-08 | ผู้อนุมัติตัดสินขั้น 2 | "อนุมัติ / ไม่อนุมัติ" · ไม่อนุมัติบังคับเหตุผล → กลับร่าง |
| S-09 | พิมพ์/ดาวน์โหลด PDF FM-PRO-02 | ทุกสถานะ 2 หน้าเท่ากัน · แถบคอลัมน์ตามกลุ่มหัวตารางเดิม · ไม่พิมพ์ต้นทุน · ลายเซ็น = ผู้นำเสนอ + 1 ช่องต่อขั้น DOA |
| S-10 | ยกเลิกเอกสาร | เจ้าของ/admin · ร่างหรือรออนุมัติ · เหตุผลบังคับ |
| S-11 | admin ดูทุกใบ + ส่งออก CSV | 1 แถว CSV ต่อช่องทาง ตามตัวกรอง · ไม่มีคอลัมน์ต้นทุน |

## 7. Status & Lifecycle
| จาก | Action | ไป | ใคร |
|---|---|---|---|
| — | บันทึกครั้งแรก | draft | Maker |
| draft | ส่ง | pending (ขั้น 1) | Maker |
| pending | อนุมัติขั้น n<N | pending (ขั้น n+1) | ผู้พิจารณาขั้น n |
| pending | อนุมัติขั้น N | approved | ขั้น N |
| pending | ไม่ผ่าน/ไม่อนุมัติ | draft (เลขเดิม · returned_*) | ผู้พิจารณาขั้นปัจจุบัน |
| draft / pending | ยกเลิก | cancelled | Maker / Admin |
approved = ล็อกแก้ไข (ต้องการแก้ ให้ทำ Feasibility ใบใหม่)

## 8. Business Rules + Validation
| ID | Rule | Tag | Type |
|---|---|:-:|---|
| BR-01 | Total Cost = Cost Paper (ม้วนแม่ ÷ Yield) + ค่าแปรรูป 7 รายการ · Yield = ปัดลง(1000 × (1 − %Loss) ÷ Net Weight) · Net Weight เลือกสูตรม้วน/แผ่น | FIXED | Formula (DEC-04) |
| BR-02 | THB/unit = Transfer Price ÷ units/ctn ทุกตาราง | FIXED | Formula (DEC-14) |
| BR-03 | Margin ทุกช่องทาง = Net receive − Transfer Price ใหม่ (ออนไลน์ ÷ Pack Per Carton ของแถว) · Margin % = Margin ÷ Net receive (Net receive ≤ 0 → 0) | FIXED [AI-DEFAULT] | Formula (DEC-04 · DEC-13 · DEC-15) |
| BR-04 | VAT · GP เป้าหมาย · อัตราสูญเสียพัสดุ · รายการช่องทาง · ขั้นราคา GT อ่านจาก config · ค่าขนส่ง WPP-WH ออนไลน์ = Cost Freight ของสินค้า ÷ Pack Per Carton | CONFIGURABLE | Config (DEC-04 · DEC-17) |
| BR-05 | MT: Net Ex-vat/Ctn = RSP × (1 − GP) ÷ (1 + VAT) × Pack Per Carton → หัก Trade term · DC · ขนส่ง → Licensing → Net receive · In-store เว้นว่าง = ค่าของ Normal · Mail = In-store − Compensate | FIXED | Formula (DEC-04) |
| BR-06 | GT: Net Step 1/2 = ราคา − ขนส่ง WPP-WH − WH-Cust. · Net คันรถ = คันรถใหญ่ − ขนส่ง WPP-WH · คันรถกระบะแสดงอย่างเดียว | FIXED [AI-DEFAULT] | Formula (DEC-20) |
| BR-07 | ช่องทางที่ยังไม่มีราคา ไม่คิด Margin (แสดง -) · ตัวหาร 0 → 0 | FIXED | DEC-04 · DEC-18 |
| BR-08 | ค่าติดลบ / % ≥ 100 / units/ctn · Pack Per Carton · Pack size · Pack Sale ≤ 0 = บล็อก · Margin ติดลบ = เตือน | FIXED [AI-DEFAULT] | Validation (DEC-04 · DEC-25) |
| BR-09 | สินค้าซ้ำในตารางเดียวกัน · ช่องทาง+หน่วยขายซ้ำในสินค้าเดียวกัน = บล็อก · สินค้าตาราง B ต้องมีช่องทาง ≥1 | FIXED [AI-DEFAULT] | Validation (DEC-04) |
| BR-10 | ใบเดียวใช้วันมีผลชุดเดียวทั้ง 2 ตาราง · วันมีผลใหม่ ≥ ปัจจุบัน | FIXED | DEC-21 · DEC-04 |
| BR-11 | สินค้า/แบรนด์/ชื่อ/Category อ่านจาก master + snapshot ตอนบันทึก · สเปกค่าเริ่มจาก master แก้ได้ | FIXED | Master (แบบ 2) |
| BR-12 | สายอนุมัติ resolve จาก DOA ตอนส่ง แล้ว freeze | FIXED | DOA (BR-DOA-02) |
| BR-13 | ไม่ผ่าน/ไม่อนุมัติ → draft เลขเดิม · resolve ใหม่ตอนส่งรอบถัดไป | FIXED | DEC-09 |
| BR-14 | ออกเลขตอนบันทึกครั้งแรก · no-gap ✗ | CONFIGURABLE | DOCCFG (DEC-11) |
| BR-15 | ร่างเห็นเฉพาะเจ้าของ (+ admin) · ต้นทุนไม่พิมพ์ ไม่อยู่ใน CSV | FIXED | Visibility #109 (DEC-10 · DEC-26) |
| BR-16 | ช่องลงชื่อใน PDF = ผู้นำเสนอ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic ไม่ fix) · แถวละ ≤4 · คำตัดสินตาม role | FIXED (จำนวน = DOA) | DEC-03 · DEC-08 |
| BR-17 | PDF 2 หน้า A4 แนวตั้ง (หน้า 1 ตาราง A ≤ 3 สินค้า · หน้า 2 ตาราง B ≤ 12 ช่องทาง + ลงชื่อ) · เกินเพิ่มหน้า | CONFIGURABLE (print_config) | DEC-05 · DEC-06 |
| BR-18 | ป้าย/ถ้อยคำตามกระดาษ 1:1 (แก้คำสะกดผิดชัดเจน) รวม "ขอแสดงความนับถือ" · form_code FM-PRO-02 | FIXED | DEC-07 · DEC-24 |
| BR-19 | GP Baht / MARKETING COST Baht ตาราง B = ราคาหลังหัก (ความหมายตามต้นฉบับ) · คำนวณลิขสิทธิ์ / Price (EX-VAT) % เป็นช่องไม่บังคับ ไม่เข้าสูตร | FIXED | DEC-22 · DEC-23 |

| VR | ช่อง | เงื่อนไข | ข้อความ |
|---|---|---|---|
| VR-01 | price_year · tp_current_effective · tp_new_effective | required · ปี 4 หลัก · ใหม่ ≥ ปัจจุบัน | ระบุปี ค.ศ. 4 หลัก / เลือกวันมีผล / วันมีผลราคาใหม่ต้องไม่ก่อนราคาปัจจุบัน |
| VR-02 | products | ≥1 · ช่อง * ครบ · ตัวเลข ≥0 · % < 100 · หน่วย > 0 · Length หรือ L+Sheets | กรอกช่องที่มี * ให้ครบ / ค่าติดลบ / % ต้องน้อยกว่า 100 / หน่วยต้องมากกว่า 0 / ระบุ Length (สินค้าม้วน) หรือ L + Sheets (สินค้าแผ่น) |
| VR-03 | products (ซ้ำ) | สินค้าเดียวกันในตารางเดียวกัน | สินค้า {code} ซ้ำในตาราง … |
| VR-04 | channels | ≥1 ต่อสินค้าตาราง B · ช่อง * ครบ · ช่องทาง+หน่วยไม่ซ้ำ | สินค้าออนไลน์ต้องมีช่องทางอย่างน้อย 1 แถว / ช่องทาง … ซ้ำในสินค้านี้ |
| VR-05 | slot ผู้พิจารณา | ทุกขั้นต้องเลือก · ≠ ผู้นำเสนอ | กรุณาเลือกผู้พิจารณา |
| VR-06 | เหตุผล ไม่ผ่าน/ไม่อนุมัติ/ยกเลิก | required | กรุณาระบุเหตุผล |

### 8.5 ระดับความยืดหยุ่น
BR-04 → ✅ FeasibilityConfig / TaxConfig · BR-08/09 → ✅ Admin Panel (นโยบายเอกสาร — ระดับเตือน/บล็อก) · BR-14 → ✅ F-DOCCFG · BR-16 → ✅ DOA กลาง · BR-17 → ✅ print_config (F-DOCCFG) · 🤖 ไม่มีค่าระดับสูงที่ AI ตัดสินเอง นอกจาก DEC AI-DEFAULT (OQ-02)

## 9. Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | สินค้าตาราง A ยังไม่มีราคา MT/GT บางช่องทาง | ช่องทางนั้นแสดง "-" ไม่คิด Margin |
| EC-02 | ช่องทางออนไลน์ราคา 0 | Net receive ติดลบ · เตือน "ยังไม่มีราคาขาย" · บันทึกได้ |
| EC-03 | Price (EX-VAT) = 0 | ขนส่ง % = 0 (ไม่ #DIV/0!) |
| EC-04 | Net receive ≤ 0 | Margin % = 0 · Margin แสดงติดลบ (วงเล็บ) |
| EC-05 | สินค้า MT/GT > 3 หรือช่องทาง > 12 | PDF เพิ่มหน้าตาราง A/B · ลงชื่อหน้าสุดท้าย |
| EC-06 | ผู้นำเสนอเป็นผู้ตรวจสอบเอง | slot ว่าง ต้องเลือกคนอื่น (BR-DOA-04) |
| EC-07 | แก้ DOA ระหว่างใบรออนุมัติ | ใบเดิมใช้สาย snapshot |
| EC-08 | ส่ง/อนุมัติชนกัน (stale) | 409 → toast รีเฟรช สถานะไม่เปลี่ยน |
| EC-09 | แบบเอกสารปิดใช้ (F-DOCCFG) | ปุ่มสร้าง disabled + แถบแดง |
| EC-10 | ข้อมูลสินค้า/config เปลี่ยนภายหลัง | เอกสารใช้ snapshot ตอนบันทึก |
| EC-11 | เปลี่ยนตาราง A → B ของสินค้า | ค่าราคา MT/GT ไม่เข้าสูตร/ไม่พิมพ์ · เพิ่มช่องทางว่าง 1 แถว |
| EC-12 | In-store เว้นว่าง GP/Trade term/DC/ขนส่ง/Licensing | ใช้ค่าของ Normal |

## 10. Value Stream & Downstream Impact
Positioning: Product & Trade Marketing — ต้นทุนม้วนแม่/แปรรูป + Transfer Price (WPP) → **Feasibility ต้นทุน–Margin ต่อช่องทาง (feature นี้)** → ตั้งราคาขาย/Price List ช่องทาง [นอกระบบรอบนี้]
| ปลายทาง | ข้อมูล | Trigger | หมายเหตุ |
|---|---|---|---|
| Price List / ตั้งราคาช่องทาง | ราคา + Margin ต่อช่องทาง | approved | **ปิดรอบนี้ (DEC-02)** — ประกาศ event `fpt.approved` ใน FRD ไม่ยิง · registry ยังไม่มี Price List |
| F-DOCCFG / ENG-DOC-STORE | PDF snapshot | approved_final | เก็บสำเนา |
| ENG-NOTIFY | fpt_cancelled | pending→cancelled | ผู้พิจารณาขั้นปัจจุบันรู้ว่าไม่ต้องพิจารณา |

## 11. Delivery
Phase 1 = ทุกอย่างใน §2.1 · Phase 2 (เสนอ) = ดึงต้นทุนจากบัญชีต้นทุน · ส่ง Margin/ราคาไป Price List · เปรียบเทียบหลายปีราคา

## 12. Dev Summary "ใบสั่ง"
- Config: DOA entry F-TMP-005 (2 ขั้น) · doc_type FPT (F-DOCCFG + print_config) · FeasibilityConfig (target_gp_pct · parcel_loss_pct · online_channels · gt_price_steps) + TaxConfig.vat_rate · ระดับเตือน BR-08
- Declaration: DOA_BRIEF · NTF_BRIEF · DOCCFG_BRIEF · MDOC_BRIEF (ฉบับจริงหลัง FRD)
- Screen Inventory: P-01 รายการ · P-02 สร้าง/แก้ (drawer wide 3 ขั้น · การ์ดหัว + ตารางสินค้า + แถวแก้ไขกางพร้อมแท็บย่อย segmented + ตารางช่องทางกางในแถว) · P-03 ดู (drawer 4 แท็บ) · M-01..05 modal ส่ง/ตัดสิน/ไม่ผ่าน/ยกเลิก/ทิ้งข้อมูล
- UI Signals: เอกสาร + พิมพ์ + ลายเซ็น = ใช่ · Q-form · ไม่มี NON-STANDARD

## 13. Open Questions
| OQ | คำถาม | เจ้าของ | Block? |
|---|---|---|---|
| OQ-01 | ตัวชี้วัดความสำเร็จ | ลูกค้า | ไม่ |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT 12 ข้อ — โดยเฉพาะ Margin ทุกช่องทางเทียบ Transfer Price ใหม่ · THB/unit ÷ units/ctn · Margin ออนไลน์ ÷ Pack Per Carton · สาย 2 ขั้น | Strike → ลูกค้า | ก่อน UAT |
| OQ-03 | role-line-manager (relative) ยังไม่อยู่ใน DOA master · role-mgr-sales ใช้แทน "ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า" ได้ไหม · admin_role ของหน่วยงาน | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | feature ใหม่ "Feasibility Product" + FeasibilityConfig ยังไม่อยู่ใน FEATURE_REGISTRY — วางใต้ Sales / Pricing | พี่เบิร์ด | ก่อน dev |
| OQ-05 | ต้นทุนม้วนแม่/ค่าแปรรูปดึงจากบัญชีต้นทุนได้ไหม (ตอนนี้กรอกเอง) | ลูกค้า + ทีมบัญชี | ไม่ |
| OQ-06 | Product Master มี attribute สเปกกระดาษ (GSM · PLY · ขนาด · Length · Sheets · Pulp · WPP Code) หรือไม่ | Strike | ก่อน dev |
| OQ-07 | รหัส FPT · taxonomy class RPT / function F01 · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | ต้องคิด Net receive/Margin คันรถกระบะไหม · GT Step ใช้ค่าขนส่ง WH-Cust. เท่ากันทุกขั้นไหม | ลูกค้า | ไม่ |

## 14. Security & Compliance
Preset: Standard Internal + Confidential (ต้นทุน) · PII: ชื่อผู้นำเสนอ/ผู้พิจารณา (snapshot) — ข้อมูลตัวอย่างใน prototype เป็นข้อมูลสมมติ (แบรนด์/รหัส/ชื่อสินค้าในไฟล์ลูกค้าไม่นำมาใช้) · ต้นทุน = Confidential (ไม่พิมพ์ · ไม่ส่งออก · เห็นเฉพาะเจ้าของ/ผู้พิจารณา/admin) · Audit append-only ทุก action · SoD ผู้นำเสนอ≠ผู้พิจารณา · ไฟล์แนบตาม file_policy Document Center (≤20MB)

## 15. Health Check / Monitoring
SLA ต่อขั้น: ไม่กำหนดรอบนี้ (→ OQ-01) · KPI เสนอ: ใบที่มี Margin ติดลบ · เวลาจัดทำถึงอนุมัติ · Widget: Margin เฉลี่ยต่อช่องทางต่อปีราคา

## Appendix — Screen List
P-01 `#/fpt` · P-02 `#/fpt/create` · `#/fpt/edit/:id` · P-03 `#/fpt/view/:id`

---

## AI REVIEW REPORT — BRD Generator Full (Prebrief Mode · Lane)
BRD: BRD-TMP-005-001 — Feasibility Product (Tissue) · ประเภท New Feature · วันที่ตรวจ 2026-10-11

| ข้อ | ผล | หมายเหตุ |
|---|:-:|---|
| C01 Objective | ✅ | §1.2 |
| C02 Roles | ✅ | §3 |
| C03 Scope In/Out | ✅ | §2 |
| C04 Journey | ✅ | §4 |
| C05 Story ไม่มี "และ" | ✅ | S-01..S-11 |
| C06 AC | ✅ | §6 |
| C07 Data ตามกระดาษ | ✅ | §5 (126 ช่อง) |
| C08 State | ✅ | §7 |
| C09 Rules | ✅ | §8 |
| C10 Tag ครบ | ✅ | BR-01..19 |
| C11 Validation | ✅ | VR-01..06 |
| C12 Edge case | ✅ | EC-01..12 |
| C13 Edge ครบหมวด | ✅ | data/permission/concurrency/config/print/formula |
| C14 Value stream | ✅ | §10 |
| C15 Delivery | ✅ | §11 |
| C16 Dev summary | ✅ | §12 |
| C17 Security | ✅ | §14 |
| C18 WARNING มีแผน | ✅ | OQ ระบุเจ้าของ |
| C19 ใบสั่งครบ | ✅ | §12 |
| C20 Scope Lock | ✅ | DEC-01..26 ครบ + OQ-02 รอใบเซ็น (Prebrief Mode) |
| C21 Value Stream | ✅ | ทุกแถวตอบ "แล้วไงต่อ" |
| C22 ตัวชี้วัด | ✅ | ไม่มีใน input → OQ-01 (ไม่แต่งตัวเลข · Prebrief Mode) |
| C23 §8.5 marker | ✅ | |
| PE01 COSO ทุก step | ✅ | |
| PE02 SoD | ✅ | BR-DOA-04 |
| PE03 Security preset | ✅ | |
| PE04 SLA/KPI | ✅ | ระบุ "ไม่กำหนดรอบนี้" + OQ-01 |
| PE05 Cross-section | ✅ | BR↔EC↔AC |

ผ่าน 28/28 · **สถานะ: ✅ APPROVED** → พร้อมเข้า frd-generator-v6
