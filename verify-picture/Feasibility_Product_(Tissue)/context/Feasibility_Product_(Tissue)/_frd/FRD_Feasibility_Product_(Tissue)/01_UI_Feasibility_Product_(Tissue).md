# 01_UI — F-TMP-005 Feasibility Product (Tissue)
> Source of truth = `feature.html` (html-generator-v9.4 · Q-form · ผ่าน gate) — FRD สกัด+บันทึก ไม่เขียนสวนจอ

## §1.0 Layout Decision Log
| หน้า | Pattern | เหตุผล |
|---|---|---|
| P-01 | A list (no-scorecard #115 · ตัวเลขเป็น badge ใน sub) + filter (ค้นหา · สถานะ · ปีราคา · หน่วยงาน · รีเซ็ต) + pagination 10/25/50 | Q-form surface 1 · v9.4 U1–U6 |
| P-02 | B drawer `.wide` · stepper 3 ขั้นล็อก (#100F) · `.wz-split` ฟอร์มซ้าย + `sumCard` ขวา · การ์ด ① ปีราคา · วันมีผล · การ์ด ② สินค้า = ตาราง + แถวแก้ไขกาง + แท็บย่อย segmented ในแถว (สเปกและต้นทุน · Transfer Price · Modern Trade · General Trade | ช่องทางออนไลน์) · ช่องทางออนไลน์ = ตารางย่อย + แถวแก้ไขกาง | แถวซ้ำ > 4 ช่อง → ตาราง (#107) · ช่องต่อสินค้ามาก → แบ่งแท็บย่อยตามกลุ่มหัวตารางเดิม |
| P-03 | C drawer 920 · header lean (ปีราคา · จำนวนสินค้า) · tabs รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ (#101 · #119) | Q-form surface 3 |
| M-01..05 | D modal · backdrop ปิดด้วย mousedown (#122) | ส่ง (slot ต่อขั้น #108) · ตัดสิน · ไม่ผ่าน/ไม่อนุมัติ · ยกเลิก · ทิ้งข้อมูล |

## §1.1 Page Inventory
| ID | Route | ชื่อ | ผู้ใช้ |
|---|---|---|---|
| P-01 | `#/fpt` | รายการ Feasibility | ทุก role (เห็นตาม 05 §5.3) |
| P-02 | `#/fpt/create` · `#/fpt/edit/:id` | สร้าง/แก้ร่าง | Maker |
| P-03 | `#/fpt/view/:id` | รายละเอียด | ผู้มีสิทธิ์เห็น |

## §1.2 Per-Page Detail
### P-01 รายการ
- หัว: "Feasibility Product (Tissue) (วิเคราะห์ต้นทุนและ Margin ต่อช่องทาง)" · sub + badge "N รายการ · เปิดอยู่ n" + badge "รอฉันพิจารณา n" (ซ่อนเมื่อ 0) · ปุ่ม ส่งออก CSV · สร้าง Feasibility (disabled เมื่อ F-DOCCFG ปิดใช้ + แถบแดง)
- คอลัมน์ (1 ข้อมูล = 1 คอลัมน์ · 1 บรรทัด): เลขที่ · ปีราคา (มีผล …) · ผู้นำเสนอ (วงกลมรูปคน + ชื่อ #118) · สินค้า · ช่องทางออนไลน์ · Margin ติดลบ (badge แดงเมื่อ > 0) · วันที่จัดทำ · สถานะเอกสาร · ลายเซ็น n/N + แถบ · ⋮ (ดูรายละเอียด · แก้ไข[ร่างของตน] · พิมพ์ · ยกเลิกเอกสาร[สิทธิ์])
### P-02 สร้าง/แก้ (ขั้น 1 ข้อมูลหลัก Feasibility)
| การ์ด | ช่อง (ป้ายตามกระดาษ) | คีย์ | ชนิด |
|---|---|---|---|
| ① ปีราคา · วันมีผล | ปีราคา (Transfer Price 2026)* | `price_year` (→ `price_prev_year` = −1) | number 4 หลัก |
| | มีผล Transfer Price ปัจจุบัน* / ใหม่* | `tp_current_effective` · `tp_new_effective` | bedate พ.ศ. · ใหม่ < ปัจจุบัน = แดง |
| | คำนวณ ลิขสิทธิ์ — ปี / วันที่ | `license_calc_year` · `license_calc_date` | ไม่บังคับ |
| ② สินค้า | ตารางสรุปแถว: ลำดับ · ตาราง (MT/GT · ออนไลน์ n) · Code · Description · Total Cost · TP ใหม่ · Margin (แดงเมื่อติดลบ) · ⚠ · ลบ · ⌄ | | คลิกแถว = กาง |
| ② แถวกาง | ตารางราคาของสินค้า* (radio ตาราง A / ตาราง B) | `price_table` | |
| แท็บ สเปกและต้นทุน | Code / Description* (combobox Product) → Brand · Category อ่านอย่างเดียว · Pulp* · WPP Code · GSM* · PLY* · W* · L · Length · Sheets · units/ctn* · %Loss* · Parent roll Base sheet · Parent roll Cost* · Core · Elec · Labour · Packaging · Conฯ · Dep. · Freight → ป้าย Net Weight · Yield · Paper · Total Cost · +GP | `no` · `product_code` · `brand` · `description` · `category` · `wpp_code` · `pulp` · `parent_roll_grade` · `parent_roll_cost` · `gsm` · `ply` · `sheet_w_cm` · `sheet_l_cm` · `length_m` · `sheets` · `units_per_ctn` · `net_weight_kg` · `loss_pct` · `yield_ctn_per_ton` · `cost_paper` · `cost_core` · `cost_elec` · `cost_labour` · `cost_packaging` · `cost_conversion` · `cost_depreciation` · `cost_freight` · `total_cost` · `total_cost_gp` · `tp_prev` · `tp_current` · `tp_current_per_unit` · `margin_current` · `margin_current_pct` · `tp_new` · `tp_new_per_unit` · `margin_new` · `margin_new_pct` ·  | number ≥0 · % มีหน่วย % |
| แท็บ Transfer Price | Transfer Price ปีก่อน · ปัจจุบัน* · ใหม่* · Pack Per Carton* → THB/unit · Margin (ปัจจุบัน/ใหม่) | `tp_prev` · `tp_current` · `tp_new` · `pack_per_carton` | |
| แท็บ Modern Trade | Normal: LTP · RSP · GP · ขนส่ง WPP-DC · Trade term · DC · Licensing Fee · คำนวณลิขสิทธิ์ ×2 · In-store: RSP · GP · ขนส่ง · Trade term · DC · Licensing (placeholder "= Normal …") · Mail: RSP → ป้าย Net Ex-vat · Net/Ctn · Net receive · Margin · % ต่อกลุ่ม | `mt_*` · `is_*` · `mail_*` | |
| แท็บ General Trade | LTP · Step 1 · Step 2 · คันรถใหญ่ · คันรถกระบะ · ค่าขนส่ง WPP-WH · WH-Cust. → Net/Margin ต่อขั้น | `gt_*` | |
| แท็บ ช่องทางออนไลน์ | ตารางย่อย: ลำดับ · Channel · Unit · Online (Pack) · GP · Net receive · Margin · % · ลบ · ⌄ → แถวกาง: Channel* (select config) · Unit of Sale* · Pack Per Carton* · Pack size* · Pack Sale* · PRICE LIST In-store · Mail · Online Per 1 Pc.* · GP* · MARKETING COST · Price (EX-VAT) % · ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ · ค่าขนส่งเอกชน · ค่าโครงสร้างพื้นฐานแพลตฟอร์ม → ป้าย RSP · GP Baht (หลังหัก) · Total Price · Price (EX-VAT) · ขนส่ง WPP-WH · สูญเสีย · Net receive · Margin | `product_no` · `units_per_carton` · `channel` · `unit_of_sale` · `pack_size` · `pack_sale` · `price_instore` · `price_mail` · `price_online_pc` · `price_online_pack` · `rsp_invat` · `gp_pct` · `after_gp` · `mkt_pct` · `after_mkt` · `total_price` · `price_exvat` · `price_exvat_pct` · `freight_wh_amt` · `freight_wh_pct` · `parcel_pack_cost` · `parcel_loss` · `private_freight` · `platform_fee` · `net_receive` · `tp_per_sale_unit` · `margin` · `margin_pct` | |
| | ปุ่ม "เพิ่มสินค้า MT / GT" · "เพิ่มสินค้าออนไลน์" · "เพิ่มช่องทาง" | | |
- sumCard: ผู้นำเสนอ · หน่วยงาน · ปีราคา · สินค้า MT/GT · ออนไลน์ · ช่องทางออนไลน์ · Margin ติดลบ (จุด) · สายอนุมัติค่าเริ่ม
- ขั้น 2 เอกสารแนบ (upload zone · ≤20MB · pdf/doc/xls/รูป) · ขั้น 3 ตรวจสอบและยืนยัน (แถบเตือน Margin ติดลบ/ไม่มีราคา · ตาราง A · ตาราง B · ไฟล์) · ปุ่ม บันทึกแบบร่าง · บันทึกและส่งอนุมัติ
### P-03 ดู
- header: eyebrow ชื่อเอกสาร · เลขที่ + pill สถานะ · sub "ปีราคา 2026 · n สินค้า" · ปุ่มตามสิทธิ์ (ร่างของตน: ยกเลิก · แก้ไข · ส่งอนุมัติ | ผู้พิจารณาขั้นปัจจุบัน: คำปฏิเสธ · คำอนุมัติของ role) · พิมพ์ · ดาวน์โหลด · ปิด
- แท็บรายละเอียด: แถบสถานะ · แถบเตือน Margin ติดลบ · ข้อมูลเอกสาร · ตาราง A (สเปกย่อ + Margin ทุกช่องทาง) · ตาราง B (แถวสินค้า + ช่องทาง) · ต้นทุนต่อลัง (ข้อมูลลับ — ไม่พิมพ์) · เอกสารแนบ · ข้อมูลระบบ
- แท็บ PDF Preview: iframe A4 ของ `form.tpl.html` + data contract · ดาวน์โหลด · พิมพ์ · แท็บลายเซ็น / อนุมัติ (summary + timeline · คำตัดสินตาม role) · แท็บประวัติ (append-only)

## §1.3 Journey
รายการ → สร้าง (3 ขั้น) → ส่ง (modal slot) → ผู้ตรวจสอบ → ผู้อนุมัติ → อนุมัติแล้ว
### Branch
ไม่ผ่าน/ไม่อนุมัติ → ร่างเลขเดิม (แถบ "ถูกส่งกลับแก้ไข") · ยกเลิก → modal เหตุผล · ทิ้งข้อมูลที่กรอก → modal ยืนยัน

## §1.4 COSO Touchpoints
Maker = P-02 + ส่ง · Checker/Approver = ปุ่มใน P-03 header/แท็บลายเซ็น · Monitor = P-01 ทั้งหมด + CSV

## §1.5 Notifications
toast ทุก action · แถบเตือนในฟอร์ม · fpt_cancelled (ENG-NOTIFY) · doa_* ของ DOA engine

## §1.6 Empty/Error
ไม่มีรายการ → empty state + ปุ่มสร้าง · ตัวกรองไม่เจอ → "ไม่พบรายการที่ค้นหา" + ล้างตัวกรอง · ตารางย่อยว่าง → แผง "ไม่มีข้อมูล" · API ล้ม → toast (stale/denied/error)

## §1.8 References
feature.html · print/form.tpl.html · print/fpt_calc.py · UI_BRIEF_F-TMP-005.md
