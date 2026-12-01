# 05_RULES — F-TMP-003

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | qty_total = qty_m1 + qty_m2 + qty_m3 (ว่าง = 0) · server คำนวณ แก้ไม่ได้ | FIXED | DEC-04 · DEC-17 (VALID) |
| BR-02 | req_month_2/3 = req_month_1 +1/+2 · period_label · requirement_year จาก req_month_1 | FIXED | DEC-04 |
| BR-03 | subject = Product Requirement as of "MM/YYYY - MM/YYYY" REV.{revision_no:00} | FIXED | DEC-14 (VALID) |
| BR-04 | stock_qty · qty_m1..3 = จำนวนเต็ม ≥ 0 · ผิด = บล็อก | FIXED | DEC-17 (VALID) |
| BR-05 | Item Code ซ้ำในใบเดียวกัน = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-16 (VALID) |
| BR-06 | แถวที่ qty_total = 0 = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-17 (VALID) |
| BR-07 | สินค้า/ผู้รับ/กลุ่ม อ่านจาก master + snapshot ตอนบันทึก · product ต้องอยู่ในกลุ่มที่เลือก · Pack Size เป็นข้อความจาก master | FIXED | FORM_SPEC (system) · DEC-15 (VALID) |
| BR-08 | ไม่จำกัดแถว · PDF ≥ 37 แถว · แบ่งหน้าตาม print_config.page_split | CONFIGURABLE | DEC-05 |
| BR-09 | ไม่ผ่าน/ไม่อนุมัติ → draft เลขเดิม · revision_no +1 | FIXED | DEC-08 |
| BR-10 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · MEMORANDUM / Please schedule production as follows : / ขอแสดงความนับถือ คงไว้ · แถวคั่นสีเทาไม่ทำ | FIXED [AI-DEFAULT] | DEC-06 · DEC-19 (VALID) |
| BR-11 | form_code = FM-PRO-011 Rev.00 : 01/07/2569 · ชื่อเอกสาร = หัวกระดาษ "ใบแจ้งบรรจุสินค้า" | FIXED | DEC-12 · DEC-13 (VALID) |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้จัดทำพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-12 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-13 | approved ล็อกแก้ไขและยกเลิกไม่ได้ | FIXED | DEC-08 |
| BR-14 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤4 · คำตัดสินตาม role · บล็อกลงชื่อหน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-15 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งข้อมูลต่อระบบอื่น · แจ้งผู้รับ pkr_issued เมื่ออนุมัติครบ · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |
| BR-16 | ข้อมูลตัวอย่าง/ทดสอบ = ข้อมูลสมมติ ห้ามใช้ชื่อ/ลายเซ็นจากชีตลูกค้า | FIXED | DEC-18 (VALID) |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(1) | owner · assignees ครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n |
| pending(n) | reject | draft (revision_no+1) | assignee ขั้น n · เหตุผล |
| draft/pending | cancel | cancelled | owner/admin · เหตุผล |

## §5.3 Permission Matrix
| Action | owner | ผู้พิจารณาขั้นปัจจุบัน | อยู่ในสาย (ไม่ใช่ขั้นปัจจุบัน) | admin role | อื่น |
|---|:-:|:-:|:-:|:-:|:-:|
| ดู draft | ✓ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/approved/cancelled | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ | ✗ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ✓ | ✗ | ✗ | ✗ |
| ยกเลิก | ✓ | ✗ | ✗ | ✓ | ✗ |
ผู้รับ (เรียน) ได้แจ้งเตือน pkr_issued · สิทธิ์ดูใบ → OQ-06

## §5.4 Validation
| VR | ช่อง | กฎ | ข้อความ |
|---|---|---|---|
| VR-01 | req_month_1 | required | เลือกเดือนแรกของรอบ |
| VR-02 | to_employee_id | required | เลือกผู้รับบันทึก |
| VR-03 | item_category_id | required | เลือกกลุ่มผลิตภัณฑ์ |
| VR-04 | lines | ≥1 · line_status/product required | กรอกช่องที่มี * ให้ครบ |
| VR-05 | stock_qty · qty_m1..3 | จำนวนเต็ม ≥ 0 | จำนวนต้องเป็นจำนวนเต็มไม่ติดลบ |
| VR-06 | assignees | ครบทุกขั้น · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-07 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | product | ซ้ำในใบ (เตือน) | {n} รายการ Item Code ซ้ำในใบเดียวกัน — ตรวจอีกครั้ง (บันทึกได้) |
| VW-02 | qty_m1..3 | รวม = 0 (เตือน) | {n} รายการยังไม่มีจำนวนต้องการ — ตรวจอีกครั้ง (บันทึกได้) |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | > 48 รายการ | PDF เพิ่มหน้าใบต่อทีละ 24 · ลงชื่อหน้าสุดท้าย | DEC-05 |
| EC-02 | Item Code ซ้ำ | เตือน VW-01 | DEC-16 |
| EC-03 | Supply Clearance จำนวน 0 | เตือน VW-02 | DEC-17 |
| EC-04 | จำนวนติดลบ/ทศนิยม | บล็อก VR-05 | DEC-17 |
| EC-05 | เปลี่ยนกลุ่มหลังเลือกสินค้า | ล้าง Item Code นอกกลุ่ม | BR-07 |
| EC-06 | รอบข้ามปี | MM/YY/Period ข้ามปีถูก · requirement_year = ปีเดือนแรก | BR-02 |
| EC-07 | ผู้จัดทำ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-08 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-09 | อนุมัติชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-10 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-11 | master ถูกแก้ภายหลัง | ใช้ snapshot | BR-07 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · VALIDATION 422 · NEGATIVE_QTY 422 · PRODUCT_NOT_IN_GROUP 422

## §5.7 Security
D7 PII: ชื่อผู้จัดทำ/ผู้รับ snapshot · SoD · D9 Audit append-only · ไม่มีภาพลายเซ็น

## §5.8 Notifications (NTF_BRIEF)
pkr_cancelled · pkr_issued — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
