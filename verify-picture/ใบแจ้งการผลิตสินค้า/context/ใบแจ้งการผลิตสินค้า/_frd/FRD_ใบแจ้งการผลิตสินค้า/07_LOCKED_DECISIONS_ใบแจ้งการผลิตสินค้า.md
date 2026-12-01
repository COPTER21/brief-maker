# 07_LOCKED_DECISIONS — F-TMP-004

## §7.0 Scope Lock — IMMUTABLE (= DECISIONS.lock REQ-TMP-004 · แทนใบเซ็นจนลูกค้าเซ็น · OQ-02)
| DEC | หมวด | มติ | ที่มา | ใช้ที่ |
|---|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT | html, thai-doc, brd, frd, tests, ntf-declaration |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง) | AI-DEFAULT | brd, frd |
| DEC-03 | G2 | สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-mgr-sales · วงเงิน: ไม่มี | AI-DEFAULT | html, doa-declaration, frd, tests |
| DEC-04 | G3 | ค่าคงที่อ่านจาก config: "P12M / P9M / P6M / P3M" → ProductionNoticeConfig.avg_windows, "3 คอลัมน์เดือน (JUL/AUG/SEP)" → ProductionNoticeConfig.horizon_months, "WPP" → ProductionNoticeConfig.default_producer (Vendor/Plant) · คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · Avg./month P12M/P9M/P6M/P3M = ยอดขายจริงเฉลี่ยต่อเดือนย้อนหลังจากเดือนก่อนเดือนเริ่ม (ช่วงอ่านจาก config) · Total = JUL + AUG + SEP (ผลรวม 3 เดือน) เสมอ · ยอดสั่งซื้อจากWPP = max(เดือนที่ 1 − STOCK, 0) ตามต้นฉบับ · ความต้องการรายเดือน ≥ 0 (บล็อกค่าติดลบ) · STOCK ว่าง = 0 (เตือน) · Item Code ซ้ำในใบเดียวกัน = บล็อก · ช่วงความต้องการ (เดือนเริ่ม) ซ้ำกับใบอื่นที่ยังไม่ยกเลิก = เตือน · ใบใหม่ได้ REV. ถัดไป | AI-DEFAULT | html, thai-doc, brd, frd, tests |
| DEC-05 | G4 | รายการสินค้าที่แจ้งผลิต: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 13 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) | AI-DEFAULT | html, thai-doc, brd, frd |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณาในระบบ) | AI-DEFAULT | thai-doc, html, doccfg-declaration, frd |
| DEC-08 | G7 | ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ draft, pending · ต้องมีเหตุผล | AI-DEFAULT | html, frd, tests, doa-declaration |
| DEC-09 | G8 | มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด · ผู้รับ (เรียน) เห็นเมื่ออนุมัติแล้ว (raw: addressee after_approved) | AI-DEFAULT | html, frd, tests |
| DEC-10 | G9 | ออกเลขเมื่อบันทึกครั้งแรก · รหัส PDR | AI-DEFAULT | doccfg-declaration, html, frd |
| DEC-11 | G10 | ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV | AI-DEFAULT | html, brd, frd, ntf-declaration |
| DEC-12 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Period = ช่วงข้อมูลอ้างอิง ผู้ใช้เลือก จาก ≤ ถึง (บล็อก) · ไม่บังคับความสัมพันธ์กับช่วงความต้องการ (ตัวอย่างลูกค้าซ้อนกัน 2 เดือน) · ค่าเริ่ม = เดือนก่อนเดือนเริ่ม ถึง เดือนหลังเดือนเริ่ม (พบ: Period : JUN'2026 - AUG'2026 แต่เรื่อง Product Requirement as of "JUL'2026 - SEP'2026" — คนละช่วง (ช่วงข้อมูลเฉลี่ย vs ช่วงความต้องการ) ไม่มีคำอธิบายบนกระดาษ) | FORM_SPEC | html, frd, tests |
| DEC-13 | VALID | กฎตรวจจากตัวอย่างลูกค้า: order_qty = max(req_m1 − stock_qty, 0) ตามต้นฉบับ · Total ต้องเท่ากับผลรวม 3 เดือนเสมอ (พบ: คิดจากเดือนแรก (JUL) − STOCK เท่านั้น ไม่ใช่ Total 3 เดือน · ตัวอย่างแถวแรก Total 292 แต่ JUL/AUG/SEP ว่าง (ลิงก์ภายนอกขาด) ยอดสั่ง 105) | FORM_SPEC | html, frd, tests |
| DEC-14 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ในระบบคำนวณจากประวัติยอดขาย/นำเข้าความต้องการแทนไฟล์ภายนอก (พบ: Avg./month และ TOTAL REQ. ดึงจากไฟล์ภายนอก 2 ไฟล์ (refreshError) → ค่าที่เห็นเป็นแคชเก่า) | FORM_SPEC | html, frd, tests |
| DEC-15 | VALID | กฎตรวจจากตัวอย่างลูกค้า: stock_as_of เป็นวันที่เต็ม · STOCK ว่าง = 0 (เตือน) (พบ: บนกระดาษพิมพ์แค่วัน '01' ไม่มีเดือน/ปี และคอลัมน์ STOCK ว่างทุกแถว) | FORM_SPEC | html, frd, tests |
| DEC-16 | VALID | กฎตรวจจากตัวอย่างลูกค้า: คง 1:1 ตาม G5 · ไม่ใช่ช่องกรอก (พบ: 'ขอแสดงความนับถือ' เป็นคำลงท้ายจดหมายบนตาราง) | FORM_SPEC | html, frd, tests |
| DEC-17 | VALID | กฎตรวจจากตัวอย่างลูกค้า: req_m1..3 ≥ 0 (บล็อก) · Avg = 0 แต่มีความต้องการ = ไม่เตือน (พบ: บางแถว Avg./month = 0 (สินค้าใหม่) แต่มีความต้องการ) | FORM_SPEC | html, frd, tests |

## §7.1 Locked Decisions (LD)
| LD | ตัดสิน | เหตุผล |
|---|---|---|
| LD-01 | คำตัดสินขั้นผู้ตรวจสอบ (role-line-manager) = "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" | ไม่ชนคำ "แก้ไข" ในด่าน e2e #109 · ผลเหมือนกัน = กลับร่าง (DEC-08) |
| LD-02 | ไม่อนุมัติ/ไม่ผ่าน → draft (ไม่มี status rejected) | DEC-08 · ร่างไม่รั่วให้ผู้อนุมัติ (#109) |
| LD-03 | แบบพิมพ์ A4 แนวตั้ง 2 หน้า (R10) แทนแนวนอน 1 หน้าตามต้นฉบับ | thai-doc ล็อก A4 portrait · 15 คอลัมน์ + ลงชื่อบีบไม่ได้ต่ำกว่า 8pt · compare WARN 0.423 อธิบายใน print-spec §7 |
| LD-04 | รายการสินค้าในฟอร์มสร้าง = ตาราง + แถวแก้ไขกาง (ทีละแถว) · ค่าจาก master/คำนวณเป็นป้ายอ่านอย่างเดียว | แถวซ้ำ 15 ช่อง > 4 (#107) |
| LD-05 | ยอดสั่งซื้อคิดจากเดือนที่ 1 ตามสูตรต้นฉบับ | DEC-13 · ทางเลือก Total → OQ-08 |
| LD-06 | ผู้รับ (เรียน) เห็นใบเมื่ออนุมัติแล้ว + ได้แจ้งเตือน pdr_issued_to_addressee | DEC-09 (raw visibility.addressee = after_approved · AI-DEFAULT) |
| LD-07 | Period เป็นช่วงที่ผู้ใช้เลือก (ค่าเริ่ม เดือนก่อน..เดือนถัดไปของเดือนเริ่ม) ไม่คำนวณบังคับ | DEC-12 · ตัวอย่างลูกค้า Period ซ้อนช่วงความต้องการ |
| LD-08 | REV. = จำนวนใบช่วงเดียวกันที่ยังไม่ยกเลิก (ระบบตั้ง ไม่ให้แก้) | BR-06 |

## §7.2 Convention Deviations
CD-01: action endpoints `/submit` `/decide` `/cancel` (POST) แทน PATCH status — ตาม pattern DOA เดิม

## §7.3 Open Questions → 00 §0.8 (OQ-01..08)

## §7.5 Deferred
นำเข้าความต้องการจาก Excel · STOCK จาก Inventory 4.0 · ส่งต่อใบสั่งผลิต/สั่งซื้อ · dashboard ความต้องการเทียบยอดขาย
