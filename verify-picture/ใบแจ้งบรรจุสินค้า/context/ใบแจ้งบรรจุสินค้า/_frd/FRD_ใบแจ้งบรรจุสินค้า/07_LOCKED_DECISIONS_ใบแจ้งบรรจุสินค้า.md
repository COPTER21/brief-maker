# 07_LOCKED_DECISIONS — F-TMP-003

## §7.0 Scope Lock — IMMUTABLE (= DECISIONS.lock REQ-TMP-003 · แทนใบเซ็นจนลูกค้าเซ็น · OQ-02)
| DEC | หมวด | มติ | ที่มา | ใช้ที่ |
|---|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT | html, thai-doc, brd, frd, tests, ntf-declaration |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง) | AI-DEFAULT | brd, frd |
| DEC-03 | G2 | สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 2 ขั้น: role-line-manager, role-mgr-sales · วงเงิน: ไม่มี | AI-DEFAULT | html, doa-declaration, frd, tests |
| DEC-04 | G3 | คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · Total = MM/YY เดือนที่ 1 + 2 + 3 (ระบบคำนวณ แก้ไม่ได้) · เดือนที่ 2 = เดือนที่ 1 + 1 · เดือนที่ 3 = เดือนที่ 1 + 2 · จำนวนต้องการแต่ละเดือน ≥ 0 (ติดลบ = บล็อก) · Item Code ซ้ำในใบเดียวกัน = เตือน · ทุกแถวต้องมีจำนวนอย่างน้อย 1 เดือน > 0 (เตือน) · เรื่อง = Product Requirement as of "MM/YYYY - MM/YYYY" REV.nn (เติมอัตโนมัติ) | AI-DEFAULT | html, thai-doc, brd, frd, tests |
| DEC-05 | G4 | รายการสินค้าที่ต้องการให้บรรจุ/ผลิต: ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 37 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) | AI-DEFAULT | html, thai-doc, brd, frd |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณาในระบบ) | AI-DEFAULT | thai-doc, html, doccfg-declaration, frd |
| DEC-08 | G7 | ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ draft, pending · ต้องมีเหตุผล | AI-DEFAULT | html, frd, tests, doa-declaration |
| DEC-09 | G8 | มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT | html, frd, tests |
| DEC-10 | G9 | ออกเลขเมื่อบันทึกครั้งแรก · รหัส PKR | AI-DEFAULT | doccfg-declaration, html, frd |
| DEC-11 | G10 | ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV | AI-DEFAULT | html, brd, frd, ntf-declaration |
| DEC-12 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ยึด FM-PRO-011 Rev.00 : 01/07/2569 (พบ: ชื่อไฟล์ FM-PRO-11 · footer ชีต RP_Sugar 'FM-PRO-011' · footer ชีต WPP_Tissue ยังเป็นรหัสเก่า 'FM-PD-16 REV.00 01/08/2025') | FORM_SPEC | html, frd, tests |
| DEC-13 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ชื่อเอกสาร = หัวกระดาษ · Product Requirement เก็บเป็น alias · ถ้อยคำในกระดาษคง 1:1 (พบ: หัวกระดาษ 'ใบแจ้งบรรจุสินค้า' แต่เนื้อเป็น MEMORANDUM 'Product Requirement' และประโยค 'Please schedule production as follows') | FORM_SPEC | html, frd, tests |
| DEC-14 | VALID | กฎตรวจจากตัวอย่างลูกค้า: แก้เป็น MM/YYYY - MM/YYYY (คำสะกดผิดชัดเจน G5) (พบ: แม่แบบ 'MM/YYYY - MMYYY' ขาด '/' ด้านหลัง) | FORM_SPEC | html, frd, tests |
| DEC-15 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Pack Size ดึงจาก Product master เป็นข้อความ · ห้ามเป็นค่าตัวเลขติดลบ (พบ: ตัวอย่างบางแถวเป็นสูตร '=-D48' (อ้างแถวอื่นติดลบ) และ 0 แทนข้อความ) | FORM_SPEC | html, frd, tests |
| DEC-16 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Item Code ซ้ำในใบเดียวกัน = เตือน (VALID) (พบ: สินค้าชุด New-Item ซ้ำกันในหลายชีต/หลายแถว (เช่น TS-N-W-10638)) | FORM_SPEC | html, frd, tests |
| DEC-17 | VALID | กฎตรวจจากตัวอย่างลูกค้า: จำนวนต้องการ ≥ 0 · Total = ผลรวม 3 เดือน (ระบบคำนวณ) · ต้องมีอย่างน้อย 1 เดือน > 0 ต่อแถว (เตือน) (พบ: ต้นฉบับ VLOOKUP จากไฟล์ภายนอก (SharePoint FM-PD-09 All Channel) → ไม่มีค่าในไฟล์) | FORM_SPEC | html, frd, tests |
| DEC-18 | VALID | กฎตรวจจากตัวอย่างลูกค้า: pdpa — ห้ามใช้เป็นข้อมูลตัวอย่าง · ใช้ชื่อสมมติ (พบ: มีชื่อบุคคลจริง (เรียน/จาก) และลายเซ็นภาพในชีต WPP_Tissue) | FORM_SPEC | html, frd, tests |
| DEC-19 | VALID | กฎตรวจจากตัวอย่างลูกค้า: แสดงผลเท่านั้น ไม่ใช่ช่องกรอก · จัดเรียงตาม Status (พบ: ตารางมีแถวคั่นสีเทาแบ่งชุดรายการ (ไม่มีหัวข้อ) และไฮไลต์สีเหลืองใน Remarks) | FORM_SPEC | html, frd, tests |

## §7.1 Locked Decisions (LD)
| LD | ตัดสิน | เหตุผล |
|---|---|---|
| LD-01 | คำตัดสินขั้นผู้ตรวจสอบ (role-line-manager) = "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" | ตรงป้าย "ผู้ตรวจสอบ" บนกระดาษ · ไม่ชนปุ่ม "แก้ไข" ในด่าน e2e #109 · ผล = กลับร่าง (DEC-08) |
| LD-02 | ไม่อนุมัติ/ไม่ผ่าน → draft (ไม่มี status rejected) + revision_no +1 ใช้ใน "เรื่อง REV.nn" | DEC-08 · DEC-14 · แทน REV. ที่ลูกค้าพิมพ์เอง |
| LD-03 | แบบพิมพ์ A4 แนวตั้ง 2 หน้า (R10) แทนแนวนอน 1 หน้าตามต้นฉบับ | thai-doc ล็อก A4 portrait · 11 คอลัมน์ 37 แถวบีบไม่ได้ต่ำกว่า 8pt · compare WARN 0.355 อธิบายใน print-spec §7 |
| LD-04 | รายการสินค้าในฟอร์มสร้าง = ตาราง + แถวแก้ไขกาง (ทีละแถว) | แถวซ้ำ 9 ช่องที่กรอก/เลือก > 4 (#107) |
| LD-05 | Total / Period / MM/YY / เรื่อง / ปี = คำนวณฝั่ง server | FORM_SPEC formulas · ต้นฉบับใช้สูตร Excel + VLOOKUP ไฟล์ภายนอก |
| LD-06 | All Stock + จำนวนต้องการ = ผู้ใช้กรอก (ยังไม่มี Inventory / FM-PD-09 ในระบบ) | DEC-01/02 · OQ-05 |
| LD-07 | 1 ใบ = 1 กลุ่มผลิตภัณฑ์ (ต้นฉบับ 1 ชีตต่อกลุ่ม) | FORM_SPEC F07 |
