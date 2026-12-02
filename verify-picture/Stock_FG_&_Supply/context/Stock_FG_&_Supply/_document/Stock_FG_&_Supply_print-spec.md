# PRINT SPEC — Stock FG & Supply (SFG · FM-PRO-08)

> เอกสารประกอบสำหรับ Dev — แนบคู่กับ FRD/UI Brief ของ F-TMP-010
> ไฟล์คู่: `Stock_FG_&_Supply_template.html` + `…_<สถานะ>.pdf` (A4 · 5 สถานะ)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-08) · thai-doc-pdf-generator v2.2

## 1. สรุป
- **ประเภทเอกสาร:** Stock FG & Supply — ความต้องการ 3 เดือน เทียบสต็อก คำนวณ Cover และสั่งผลิต/สั่งซื้อ + แผนผลิตวัตถุดิบน้ำตาล (กระสอบ)
- **ขนาด:** A4 แนวตั้ง ขอบ 14mm · **2 หน้า** ตาม R10 ในทุกสถานะตัวอย่าง (page_total ตามจำนวนแถวจริง)
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำ) · หัวตารางเทา #D9D9D9 · หมึกเดียว
- **Renderer:** Playwright/Chromium (render ใน container ของ Claude เพราะเครื่องผู้ใช้ไม่มี browser)

## 2. Field Mapping
ดู `…_data-contract.md` · หัว: REV · Update · ตารางหลัก 13 คอลัมน์ (ITEM CODE · Description · Pack Size · Requirement JUN/JUL/AUG/Total · Stock WH 01/WPP-RP/Total · Cover Months · Repeat Order · QTY) · ตารางแผนผลิตน้ำตาล 10 คอลัมน์ · ผู้จัดทำ · ผู้ตรวจสอบ

## 3. กติกาคำนวณ (ใน backend/data — template ไม่มี logic)
- Total Req = JUN+JUL+AUG · Stock Total = WH+WPP · Cover = Stock Total ÷ (Total Req ÷ 3) · Repeat Order = Cover < 2.5 → สั่งผลิต/สั่งซื้อ
- แผนผลิตน้ำตาล: รวม = Stock + รอเรียกเข้า · คงเหลือ = รวม − แผน 1-6 · ยอดยกมา = คงเหลือ · คงเหลือ = ยอดยกมา − แผน 8-13 · สั่งซื้อ = MAX(แผน 8-13 − ยอดยกมา, 0)
- ตัวเลขทุกช่อง `#,##0` เป็น string ก่อนส่ง template

## 4. กติกาการพิมพ์
- A4 แนวตั้ง · หัวตารางซ้ำทุกหน้า · แถวไม่ถูกตัดกลาง · ตารางแผนผลิต + `.signs-block` อยู่หน้าสุดท้าย ไม่ตัดข้ามหน้า
- หน้า 1 = โลโก้ + ชื่อรายงาน + REV/Update + รายการ ≤20 แถว + "มีต่อหน้าถัดไป" · ใบต่อ ≤24 แถว (ถ้าหน้าสุดท้ายเหลือ >12 แถว ขึ้นหน้าใหม่ให้ตารางแผนผลิต+ลงชื่อ)
- footer ทุกหน้า: เลขที่ · (ร่าง) · Doc. No. : FM-PRO-08 · หน้า X/N

## 5. วิธี build ใหม่
```bash
TD=<thai-doc-pdf-generator> python3 make_data.py
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "Stock FG & Supply" --max-pages 2
python3 $TD/scripts/build_html.py form.tpl.html --title "Stock FG & Supply" --mode replica --profile profile.json -o <DOC>_template.html
```

## 6. Checklist
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน (render_states --max-pages 2 ✅ 5/5)
- [x] ตัวเลขชิดขวา · ไม่มี placeholder หลง · หัวตารางไม่ถูกตัดคำ
- [x] ลายเซ็นครบสาย + วันที่ · DOA 6 ขั้น = 7 ช่อง 2 แถว (4+3)
- [x] ฟอนต์ ≥ 8pt

## 7. (Replica) ต้นฉบับลูกค้า + ความต่างที่ตั้งใจ
- ต้นฉบับ: `8. FM-PRO-08 Stock FG & Supply.xlsx` ชีตที่มองเห็น "FM-PD-10 Stock ." (ชีตอื่น 20 ชีตซ่อน) · A4 แนวนอน 3 หน้า scale 35% · Doc. No. FM-PRO-08 Rev.00 : 01/07/2569 ท้ายกระดาษ
- Profile: `profile.json` — form_fs 8pt · form_grid_head_bg #D9D9D9 · form_grid_pad 0.5px · form_grid_row_h 5mm
- ความต่างจากกระดาษ (ตั้งใจ + เหตุผล):
  1. ต้นฉบับพิมพ์แนวนอน scale 35% (ตัวอักษรเล็กกว่า 8pt) → A4 แนวตั้ง 8pt หลายหน้า (R10) · ตัวอย่าง DevPack 4–22 แถว (2 หน้า) · รายงานเต็ม 111 แถว + ตารางน้ำตาล ≈ 6–8 หน้า
  2. ตารางน้ำตาลกระสอบ 21 คอลัมน์ (แถว 116–124) แยกเป็น 2 ส่วนเพื่อให้พิมพ์แนวตั้งได้ที่ 8pt: แถวน้ำตาลอยู่ท้ายตารางหลัก (โครงคอลัมน์เดียวกับกระดาษ) + ตารางแผนผลิต 10 คอลัมน์ (รอเรียกเข้า · น้ำตาลรวม · แผน 1-6 · คงเหลือ · ยอดยกมา · แผน 8-13 · คงเหลือ · สั่งซื้อ) · ถ้อยคำหัวคอลัมน์ตามกระดาษ
  3. คอลัมน์ซ่อนในกระดาษ (CTR · Sub-CTR · Type · AVG.Sale · Status · วันส่งมอบ) ไม่พิมพ์ ตามต้นฉบับ
  4. ไอคอนสัญลักษณ์ Cover (3 ระดับ) ของต้นฉบับ → ตัวพิมพ์หมึกเดียว: ตัวหนาเมื่อ Cover < เกณฑ์ · หน้าจอแสดงไอคอน
  5. หัวคอลัมน์ "Descprition" แก้เป็น Description · ไม่พิมพ์ข้อความ "Update : 5/3/2025" ที่ A1 (ลิงก์ภายนอกค้าง) · โลโก้/ชื่อบริษัทจาก Organization · ชื่อรายงานจาก header
  6. ลงชื่อเป็นแถวล่าง 1 ช่องต่อขั้น DOA (กระดาษไม่มีช่องลงชื่อ — AI-DEFAULT รอลูกค้ายืนยัน)
- ผล compare_original: score 0.391 (WARN) — ดูภาพวางคู่แล้ว: ลำดับ/ถ้อยคำคอลัมน์ตรง · คะแนนต่ำเพราะต้นฉบับ 111 แถวต่อหน้าแนวนอน ตัวอักษรจิ๋ว และฟอนต์ไทยในภาพต้นฉบับ render เป็นกล่อง

## 8. (Replica) Data contract + สถานะที่ทดสอบ
- ตาราง contract: `…_data-contract.md` · parity JS ↔ Python: IDENTICAL 5/5
- สถานะ: ร่าง (4 แถว) · อนุมัติแล้ว (16 แถว) · ไม่อนุมัติ · ยาว 22 แถว (20+2) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
ดู `print_config.json` (doc_type SFG · form_code FM-PRO-08 · A4-portrait · page1_max_rows 20 · next_max_rows 24 · sign_boxes requester + doa_step:* · decision_words by_role role-line-manager = ตรวจสอบแล้ว/ไม่ผ่านการตรวจสอบ)
