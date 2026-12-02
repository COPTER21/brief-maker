# 01_UI — F-TMP-001 (source of truth = feature.html)

## §1.1 Routes
| Route | หน้า |
|---|---|
| `#/master-plan` | P-01 รายการแผน |
| `#/master-plan/create` | P-02 Wizard สร้าง |
| `#/master-plan/edit/:id` | P-02 Wizard แก้ร่าง (เจ้าของ · ร่างเท่านั้น) |
| `#/master-plan/view/:id` | P-03 Drawer ดู (4 แท็บ) |

## §1.2 P-01 รายการ
- ph: "แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี (Master Plan - Product Development (Year))" + sub badge จำนวน · รออนุมัติ · รอฉันพิจารณา (ไม่มีการ์ดตัวเลข U1)
- ปุ่ม: ส่งออก CSV (secondary) · สร้างแผน (primary · disabled เมื่อ doc_type ปิดใช้)
- filter: ค้นหา (เลขที่/ปี/ผู้จัดทำ/ผลิตภัณฑ์) · สถานะ (+ รอฉันพิจารณา) · ปีแผน · ล้างตัวกรอง
- ตาราง: เลขที่ · วันที่จัดทำ · ปีแผน · ผู้จัดทำ · ผลิตภัณฑ์ · สถานะเอกสาร · ลายเซ็น n/N · งบประมาณ (บาท) · ⋮ (แก้ไข[ร่าง] · พิมพ์ · ยกเลิกเอกสาร) · 25 รายการ/หน้า

## §1.3 P-02 Wizard (drawer 1290) — ข้อมูลหลักแผน › เอกสารแนบ › ตรวจสอบและยืนยัน
| ส่วน | ช่อง (key) | control |
|---|---|---|
| ① แผนปีไหน | plan_year · timeline_start (week_start คำนวณ) | number · bedate (ปัดวันจันทร์) |
| ② ผลิตภัณฑ์ (การ์ดพับได้ ต่อรายการ) | brand · category · product_type · channel · product_name_en · product_name_th · target_year · main_responsible | select · text · number · select พนักงาน |
| ขั้นตอนและช่วงเวลา | process · week_from · week_to · milestone_label | select (รายการมาตรฐาน) · bedate · text · + Gantt ย่อ |
| งบประมาณ | item · account_code · budget_code · amount | text · number |
| แผนสำรอง | backup_plan · timeline_note | textarea |
- การ์ดสรุปขวา: ผู้จัดทำ · ผู้อนุมัติค่าเริ่ม (DOA) · ปีแผน · ผลิตภัณฑ์/ขั้นตอน · งบประมาณรวม (สด)
- footer: ย้อนกลับ · ยกเลิก · ถัดไป / บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ปิดตอนกรอกค้าง = "ทิ้งข้อมูลที่กรอกไว้?"

## §1.4 P-03 View (drawer 920)
- header: เลขที่ + สถานะ · sub "แผนปี YYYY · N ผลิตภัณฑ์" · ปุ่มตามสถานะ (ร่าง/เจ้าของ: ยกเลิก · แก้ไข · ส่งอนุมัติ — รอ/ผู้พิจารณา: ไม่อนุมัติ · อนุมัติ — อื่น: ยกเลิกเอกสาร)
- แท็บ รายละเอียด (ข้อมูลเอกสาร · ผู้จัดทำ · ผลิตภัณฑ์ · แผนงานรายสัปดาห์ Gantt · งบประมาณ · Back up Plan · เอกสารแนบ · ข้อมูลระบบ) › PDF Preview › ลายเซ็น / อนุมัติ › ประวัติ

## §1.5 Modals
M-01 ส่งอนุมัติ (1 slot ต่อขั้น DOA) · M-02 อนุมัติ (ความเห็นไม่บังคับ) · M-03 ไม่อนุมัติ (เหตุผลบังคับ) · M-04 ยกเลิก (เหตุผลบังคับ) · M-05 ทิ้งข้อมูล
