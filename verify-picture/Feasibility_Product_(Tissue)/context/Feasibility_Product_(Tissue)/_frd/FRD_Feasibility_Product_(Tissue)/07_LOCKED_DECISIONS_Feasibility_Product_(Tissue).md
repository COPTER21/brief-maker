# 07_LOCKED_DECISIONS — F-TMP-005

## §7.0 Scope Lock — IMMUTABLE (= DECISIONS.lock REQ-TMP-005 · แทนใบเซ็นจนลูกค้าเซ็น · OQ-02)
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

## §7.1 Locked Decisions (LD)
| LD | ตัดสิน | เหตุผล |
|---|---|---|
| LD-01 | คำตัดสินขั้นผู้ตรวจสอบ (role-line-manager) = "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" | ตรงช่องลงนามบนกระดาษ · ผลเหมือนกัน = กลับร่าง (DEC-09) |
| LD-02 | ไม่อนุมัติ/ไม่ผ่าน → draft (ไม่มี status rejected) | DEC-09 · ร่างไม่รั่วให้ผู้อนุมัติ (#109) |
| LD-03 | แบบพิมพ์ A4 แนวตั้ง 2 หน้า (R10) วางกลุ่มคอลัมน์เป็นแถบซ้อนกัน แทนแนวนอน 3 หน้าตามต้นฉบับ | thai-doc ล็อก A4 portrait · ~70 คอลัมน์บีบไม่ได้ต่ำกว่า 8pt · compare WARN 0.44 อธิบายใน print-spec §7 |
| LD-04 | สินค้าหนึ่งรายการอยู่ตาราง A หรือ B (choice price_table) — ไม่ซ้ำ 2 ตาราง | ตรงโครงกระดาษ (2 ตารางแยกสินค้า) · ใส่สินค้าเดียวกันใน 2 ตารางได้โดยเพิ่ม 2 แถว |
| LD-05 | ฟอร์มสร้าง = ตารางสินค้า + แถวแก้ไขกาง + แท็บย่อย segmented ตามกลุ่มหัวตาราง · ช่องทางออนไลน์ = ตารางย่อยกางในแถวสินค้า | ช่องต่อสินค้ามาก (#107) |
| LD-06 | Margin ทุกช่องทางใช้ Transfer Price ใหม่ · ต้นฉบับที่ใช้ราคาปัจจุบัน/พิมพ์ทับสูตร ไม่ลอก | DEC-13 |
| LD-07 | ต้นทุน (คอลัมน์ซ่อนตอนพิมพ์) เก็บในระบบเห็นเฉพาะผู้มีสิทธิ์เห็นใบ · ไม่พิมพ์ · ไม่ส่งออก | DEC-26 · DEC-10 |
| LD-08 | % ใน UI กรอกเป็นเปอร์เซ็นต์ · เก็บ/ส่ง API เป็นสัดส่วน | ตรงการกรอกบนกระดาษ (35%) และสูตร |

## §7.2 Convention Deviations
CD-01: action endpoints `/submit` `/decide` `/cancel` (POST) แทน PATCH status — ตาม pattern DOA เดิม · CD-02: `/calc-preview` (POST ไม่บันทึก) สำหรับป้ายคำนวณสด

## §7.3 Open Questions → 00 §0.8 (OQ-01..08)

## §7.5 Deferred
ดึงต้นทุนจากบัญชีต้นทุน · ส่ง Margin/ราคาไป Price List · Margin คันรถกระบะ · dashboard Margin ต่อช่องทาง
