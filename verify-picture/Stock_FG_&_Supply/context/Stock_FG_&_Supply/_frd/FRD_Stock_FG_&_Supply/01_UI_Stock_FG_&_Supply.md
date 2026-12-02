# 01_UI — F-TMP-010 Stock FG & Supply
> Source of truth = `feature.html` (html-generator-v9.4 · Q-form · ผ่าน gate) — FRD สกัด+บันทึก ไม่เขียนสวนจอ

## §1.0 Layout Decision Log
| หน้า | Pattern | เหตุผล |
|---|---|---|
| P-01 | A list (no-scorecard #115 · ตัวเลขเป็น badge ใน sub) + filter (ค้นหา · สถานะ · มี/ไม่มีรายการต้องสั่ง · รีเซ็ต) + pagination 10/25/50 | Q-form surface 1 · v9.4 U1–U6 |
| P-02 | B drawer `.wide` · stepper 3 ขั้นล็อก (#100F) · `.wz-split` ฟอร์มซ้าย + `sumCard` ขวา · การ์ด ① REV · Update · การ์ด ② สินค้า/วัสดุ = ตาราง + แถวแก้ไขกาง (ช่องซ้ำในแถว > 4 → ตาราง #107) · การ์ด ③ วัตถุดิบน้ำตาล | Q-form surface 2 |
| P-03 | C drawer 920 · header lean (Update · จำนวนรายการ) · tabs รายละเอียด › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ (#101 · #119) | Q-form surface 3 |
| M-01..04 | D modal · backdrop ปิดด้วย mousedown (#122) | ส่ง (slot ต่อขั้น #108) · ตัดสิน · ไม่ผ่าน/ยกเลิก · ทิ้งข้อมูล |

## §1.1 Page Inventory
| ID | Route | ชื่อ | ผู้ใช้ |
|---|---|---|---|
| P-01 | `#/sfg` | รายการรายงาน | ทุก role (เห็นตาม 05 §5.3) |
| P-02 | `#/sfg/create` · `#/sfg/edit/:id` | สร้าง/แก้ร่าง | Maker |
| P-03 | `#/sfg/view/:id` | รายละเอียด | ผู้มีสิทธิ์เห็น |

## §1.2 Per-Page Detail
### P-01 รายการ
- หัว: "Stock FG & Supply (Stock FG & Supply Report)" · sub "เทียบความต้องการ (Requirement) กับสต็อก คำนวณ Cover (เดือน) และสั่งผลิต/สั่งซื้อ พร้อมแผนผลิตน้ำตาลกระสอบ · ส่งตรวจสอบโดยหัวหน้า" + badge "N รายการ · เปิดอยู่ n" · ปุ่ม ส่งออก CSV · สร้างรายงาน (disabled เมื่อ F-DOCCFG ปิดใช้ + แถบแดง)
- ตัวกรอง: ค้นหา (เลขที่/ผู้จัดทำ/รหัสสินค้า) · สถานะเอกสาร · มี/ไม่มีรายการต้องสั่ง · รีเซ็ต
- คอลัมน์ (1 ข้อมูล = 1 คอลัมน์ · 1 บรรทัด): เลขที่ · Update · เดือน Requirement · ผู้จัดทำ (วงกลมรูปคน + ชื่อ #118) · รายการสินค้า (จำนวน) · น้ำตาลกระสอบ (จำนวน) · Cover ต่ำกว่าเกณฑ์ (จำนวนรายการ · badge) · สถานะเอกสาร · ลายเซ็น n/N + แถบ · ⋮ (ดูรายละเอียด · แก้ไข[ร่างของตน] · พิมพ์ · ยกเลิกเอกสาร[สิทธิ์])
- สถานะ: ร่าง · รออนุมัติ · อนุมัติแล้ว · ยกเลิก
### P-02 สร้าง/แก้ (ขั้น 1 ข้อมูลรายงาน)
| การ์ด | ช่อง (ป้ายตามกระดาษ) | คีย์ | ชนิด |
|---|---|---|---|
| ① REV · Update | REV | `rev` | อ่านอย่างเดียว (จาก doc_type) |
| | Update* | `updated_on` | bedate พ.ศ. (ค่าเริ่มวันนี้) |
| | เดือน Requirement (3 เดือน · ตั้งค่า) | `req_months` | อ่านอย่างเดียว (config StockSupplyConfig) |
| | จาก (ผู้จัดทำ) | `requester` | อ่านอย่างเดียว (ผู้ใช้ที่ login) |
| ② รายการสินค้า/วัสดุ | ตารางสรุปแถว: ลำดับ · ITEM CODE · DESCRIPTION · PACK SIZE · TOTAL REQ. · STOCK TOTAL · COVER · REPEAT ORDER (เตือน · ลบ · กาง) | `items[]` | คลิกแถว = กางฟอร์มแก้ไขใต้แถว (ทีละแถว) |
| ②-แถวแก้ไข | Item Code / Description* `items[].item_code` (combobox Product) → ป้ายอ่านอย่างเดียว CTR `items[].category` · Sub-CTR `items[].pack_type` · Type `items[].item_type` · Pack Size `items[].pack_size` · Requirement เดือน 1..3 `items[].req_m1..m3` · Stock WH 01 `items[].stock_wh01` · Stock WPP / RP `items[].stock_wpp_rp` · QTY `items[].order_qty` (ตัวเลข ≥0 ไม่บังคับ) → ป้ายคำนวณสด Total Req. `items[].req_total` · Stock Total `items[].stock_total` · Cover `items[].cover_months` · Repeat Order `items[].repeat_order` · ปุ่มขยายข้อมูลซ่อนในตัวพิมพ์: AVG.Sale `items[].avg_sale` · Status `items[].po_status` · วันส่งมอบ `items[].delivery_date` (bedate) | | ปุ่ม "เสร็จ" ยุบแถว · "เพิ่มรายการ" เพิ่ม+กาง |
| ③ วัตถุดิบน้ำตาล | Item Code น้ำตาล* `sugar[].item_code` (combobox · แสดงกก./กระสอบ) · Stock WH 01 · WPP / RP `sugar[].stock_cover` · จำนวนรอเรียกเข้าภายในสัปดาห์ `sugar[].pending_in` · แผนผลิต 1-6 `sugar[].plan_1_6` · แผนผลิต 8-13 `sugar[].plan_8_13` → ป้ายคำนวณสด Requirement (กระสอบ) `sugar[].req_sack` · น้ำตาลรวม `sugar[].total_sack` · คงเหลือ `sugar[].remain_1` · ยอดยกมา `sugar[].carry_over` · คงเหลือหลังแผน 8-13 `sugar[].remain_2` · สั่งซื้อ `sugar[].buy_qty` (ติดลบ = สีเตือน) | | ปุ่ม "เสร็จ" · "เพิ่มน้ำตาล" |
- sumCard: จาก (ผู้จัดทำ) · หน่วยงาน · Update · เดือน Requirement · จำนวนรายการสินค้า/วัสดุและน้ำตาล · จำนวน Cover ต่ำกว่าเกณฑ์ · สายอนุมัติค่าเริ่มต้น (ขั้น 1 ผู้ตรวจสอบ จาก DOA resolve)
- ขั้น 2 เอกสารแนบ: upload zone (≤20MB · pdf/doc/xls/รูป)
- ขั้น 3 ตรวจสอบ: ข้อมูลเอกสาร · ตารางรายการตามกระดาษ + ปุ่มสลับคอลัมน์ซ่อน + legend Cover · แถบเตือน · ตารางแผนผลิตน้ำตาล · เอกสารแนบ
- footer: ย้อนกลับ · ยกเลิก · ถัดไป / บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ปิดตอนกรอกค้าง = M-04
- ร่างที่ถูกส่งกลับ: แถบแดง "ถูกส่งกลับแก้ไข — {เหตุผล}" ที่ขั้น 1 และแท็บรายละเอียด
### P-03 ดู
- หัว: kicker ชื่อเอกสาร · เลขที่ + pill สถานะ · sub "Update {วันที่} · {n} รายการ" (lean)
- ปุ่มตามสถานะ: ร่าง(เจ้าของ) = ยกเลิก · แก้ไข · ส่งอนุมัติ · รอ(ผู้พิจารณาขั้นปัจจุบัน) = "ไม่ผ่านการตรวจสอบ / ตรวจสอบแล้ว" · อื่นที่มีสิทธิ์ยกเลิก = ยกเลิกเอกสาร · ไอคอน พิมพ์/ดาวน์โหลด/ปิด (ไม่มีทำซ้ำ DEC-12)
- แท็บรายละเอียด: แถบสถานะ · ข้อมูลเอกสาร (เลขที่ · สถานะ · REV · Update · เดือน Requirement · ผู้จัดทำ · หน่วยงาน) · แถบเตือน (Cover ต่ำกว่าเกณฑ์ · น้ำตาลคงเหลือติดลบ) · ตารางสินค้า/วัสดุ (ITEM CODE · Description · Pack Size · Requirement 3 เดือน + Total Req. · Stock WH 01/WPP-RP/Total · Cover + สัญลักษณ์ · Repeat Order · QTY · ปุ่มแสดงคอลัมน์ซ่อน CTR/Sub-CTR/Type/AVG.Sale/Status/วันส่งมอบ · legend Cover · scroll แนวนอน · แถว Cover ต่ำกว่าเกณฑ์ไฮไลต์) · ตารางแผนผลิตน้ำตาล · เอกสารแนบ · ข้อมูลระบบ
- แท็บ PDF: iframe srcdoc A4 FM-PRO-08 (หลายหน้า) · ดาวน์โหลด/พิมพ์
- แท็บลายเซ็น: สาย DOA (doa_ref · N ขั้น) · timeline ส่งอนุมัติ (ผู้จัดทำ) → ขั้น 1..N → ผลลัพธ์ · ปุ่มตัดสิน inline เฉพาะขั้นปัจจุบัน
- แท็บประวัติ: timeline append-only (คน = วงกลมรูปคน + เวลา · เหตุผลเป็น quote)

## §1.3 Journey
สร้าง → Update → เพิ่มสินค้า/วัสดุ (กรอก Requirement/Stock) → เพิ่มวัตถุดิบน้ำตาล (กรอก Stock/แผนผลิต) → บันทึก (ได้เลข) → ส่ง (M-01 เลือกคนต่อขั้น ค่าเริ่มจาก DOA · ผู้จัดทำไม่อยู่ในรายชื่อ) → ขั้น 1 ตรวจสอบแล้ว → อนุมัติแล้ว
### Branch
ไม่ผ่านการตรวจสอบ (M-03 เหตุผลบังคับ + chip preset) → ร่าง เลขเดิม · ยกเลิก (M-03)

## §1.4 COSO Touchpoints
Maker P-02 · Checker P-03 แท็บลายเซ็น + ปุ่มหัว · Admin เห็นทุกใบ

## §1.5 Notifications
badge sidebar = จำนวนรอฉันพิจารณา · toast ทุก action · event ดู 03 FN-08

## §1.6 Empty/Error
ว่าง: "ยังไม่มีรายงาน Stock FG & Supply" + สร้างรายงาน · กรองไม่เจอ: "ไม่พบรายการที่ค้นหา" + ล้างตัวกรอง · ตารางย่อยว่าง: แผง "ไม่มีข้อมูล" · API ล้ม: toast error สถานะไม่เปลี่ยน · 409: "ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่"

## §1.7 สัญลักษณ์ Cover (หน้าจอ) / ตัวพิมพ์
หน้าจอ: ไอคอนข้างค่า Cover 3 ระดับ (ต่ำกว่าเกณฑ์ = แดง x · ใกล้เกณฑ์ = ส้ม ! · เพียงพอ = เขียว ✓) ตามค่า config · ไอคอนสีไม่เป็นตัวสื่อความหมายเดียว (มีตัวเลขและคำ Repeat Order กำกับ) · ตัวพิมพ์: ขาวดำ ตัวหนาเมื่อต่ำกว่าเกณฑ์ (DEC-04 · DEC-19)

## §1.8 References
feature.html · print/form.tpl.html · html-generator-v9.4 Pattern Q2 + Golden Skeleton (U1–U28)
