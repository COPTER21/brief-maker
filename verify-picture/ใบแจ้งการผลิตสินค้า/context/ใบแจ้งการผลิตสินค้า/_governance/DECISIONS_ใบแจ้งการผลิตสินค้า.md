# DECISIONS.lock — REQ-TMP-004

> สถานะ: **พร้อมเริ่มทำ** · ใช้แทน Scope Lock ชั่วคราวจนมีใบเซ็นลูกค้า (BRD §3.4 · FRD 07 §7.0) · ห้ามสกิลปลายน้ำตัดสินขัดกับไฟล์นี้
> **โหมดไม่เฝ้า (doc-master-batch)** — AI ตัดสินทุกหมวดตาม ERP standard → ติด AI-DEFAULT ทั้งหมด (รวม G1) · ต้องให้ลูกค้ายืนยันในใบเซ็นก่อน UAT
> `AI-DEFAULT` = ใช้ค่าเสนอเพราะไม่ได้ตอบ — ทุกสกิลต้องติดป้ายนี้ต่อในเอกสารที่อ้าง

| ID | หมวด | มติ | ที่มา | ใช้ที่ |
|---|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT | html, thai-doc, brd, frd, tests, ntf-declaration |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง) | AI-DEFAULT | brd, frd |
| DEC-03 | G2 | สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-mgr-sales · วงเงิน: ไม่มี | AI-DEFAULT | html, doa-declaration, frd, tests |
| DEC-04 | G3 | ค่าคงที่อ่านจาก config: "P12M / P9M / P6M / P3M" → ProductionNoticeConfig.avg_windows, "3 คอลัมน์เดือน (JUL/AUG/SEP)" → ProductionNoticeConfig.horizon_months, "WPP" → ProductionNoticeConfig.default_producer (Vendor/Plant) · คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · Avg./month P12M/P9M/P6M/P3M = ยอดขายจริงเฉลี่ยต่อเดือนย้อนหลังจากเดือนก่อนเดือนเริ่ม (ช่วงอ่านจาก config) · Total = JUL + AUG + SEP (ผลรวม 3 เดือน) เสมอ · ยอดสั่งซื้อจากWPP = max(เดือนที่ 1 − STOCK, 0) ตามต้นฉบับ · ความต้องการรายเดือน ≥ 0 (บล็อกค่าติดลบ) · STOCK ว่าง = 0 (เตือน) · Item Code ซ้ำในใบเดียวกัน = บล็อก · ช่วงความต้องการ (เดือนเริ่ม) ซ้ำกับใบอื่นที่ยังไม่ยกเลิก = เตือน · ใบใหม่ได้ REV. ถัดไป | AI-DEFAULT | html, thai-doc, brd, frd, tests |
| DEC-05 | G4 | รายการสินค้าที่แจ้งผลิต: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 13 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) | AI-DEFAULT | html, thai-doc, brd, frd |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณาในระบบ) | AI-DEFAULT | thai-doc, html, doccfg-declaration, frd |
| DEC-08 | G7 | ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ draft, pending · ต้องมีเหตุผล | AI-DEFAULT | html, frd, tests, doa-declaration |
| DEC-09 | G8 | มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT | html, frd, tests |
| DEC-10 | G9 | ออกเลขเมื่อบันทึกครั้งแรก · รหัส PDR | AI-DEFAULT | doccfg-declaration, html, frd |
| DEC-11 | G10 | ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV | AI-DEFAULT | html, brd, frd, ntf-declaration |
| DEC-12 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Period = ช่วงข้อมูลอ้างอิง ผู้ใช้เลือก จาก ≤ ถึง (บล็อก) · ไม่บังคับความสัมพันธ์กับช่วงความต้องการ (ตัวอย่างลูกค้าซ้อนกัน 2 เดือน) · ค่าเริ่ม = เดือนก่อนเดือนเริ่ม ถึง เดือนหลังเดือนเริ่ม (พบ: Period : JUN'2026 - AUG'2026 แต่เรื่อง Product Requirement as of "JUL'2026 - SEP'2026" — คนละช่วง (ช่วงข้อมูลเฉลี่ย vs ช่วงความต้องการ) ไม่มีคำอธิบายบนกระดาษ) | FORM_SPEC | html, frd, tests |
| DEC-13 | VALID | กฎตรวจจากตัวอย่างลูกค้า: order_qty = max(req_m1 − stock_qty, 0) ตามต้นฉบับ · Total ต้องเท่ากับผลรวม 3 เดือนเสมอ (พบ: คิดจากเดือนแรก (JUL) − STOCK เท่านั้น ไม่ใช่ Total 3 เดือน · ตัวอย่างแถวแรก Total 292 แต่ JUL/AUG/SEP ว่าง (ลิงก์ภายนอกขาด) ยอดสั่ง 105) | FORM_SPEC | html, frd, tests |
| DEC-14 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ในระบบคำนวณจากประวัติยอดขาย/นำเข้าความต้องการแทนไฟล์ภายนอก (พบ: Avg./month และ TOTAL REQ. ดึงจากไฟล์ภายนอก 2 ไฟล์ (refreshError) → ค่าที่เห็นเป็นแคชเก่า) | FORM_SPEC | html, frd, tests |
| DEC-15 | VALID | กฎตรวจจากตัวอย่างลูกค้า: stock_as_of เป็นวันที่เต็ม · STOCK ว่าง = 0 (เตือน) (พบ: บนกระดาษพิมพ์แค่วัน '01' ไม่มีเดือน/ปี และคอลัมน์ STOCK ว่างทุกแถว) | FORM_SPEC | html, frd, tests |
| DEC-16 | VALID | กฎตรวจจากตัวอย่างลูกค้า: คง 1:1 ตาม G5 · ไม่ใช่ช่องกรอก (พบ: 'ขอแสดงความนับถือ' เป็นคำลงท้ายจดหมายบนตาราง) | FORM_SPEC | html, frd, tests |
| DEC-17 | VALID | กฎตรวจจากตัวอย่างลูกค้า: req_m1..3 ≥ 0 (บล็อก) · Avg = 0 แต่มีความต้องการ = ไม่เตือน (พบ: บางแถว Avg./month = 0 (สินค้าใหม่) แต่มีความต้องการ) | FORM_SPEC | html, frd, tests |
