# PRINT SPEC — รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (SPM · FM-PRO-07)

> เอกสารประกอบสำหรับ Dev — แนบคู่กับ FRD/UI Brief ของ F-TMP-009
> ไฟล์คู่: `รายงานติดตามยอดขายและยอดการผลิต_(รายเดือน)_template.html` + `…_<สถานะ>.pdf` (A4 · 5 สถานะ)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-07) · thai-doc-pdf-generator v2.2

## 1. สรุป
- **ประเภทเอกสาร:** รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) — Requirement เทียบ Actual ต่อสินค้า
- **ขนาด:** A4 แนวตั้ง ขอบ 14mm · **2 หน้า** ตาม R10 ในทุกสถานะตัวอย่าง (page_total ตามจำนวนแถวจริง)
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำ ไม่บีบต่ำกว่า) · หัวตารางเทา #D9D9D9 · หมึกเดียว
- **Renderer:** Playwright/Chromium (render ใน container ของ Claude เพราะเครื่องผู้ใช้ไม่มี browser)

## 2. Field Mapping
ดู `…_data-contract.md` · ช่องหัว: Product Requirement {ปี} · Period · Area · Update · ตาราง 15 คอลัมน์ (CTR · Status · Item Code · Description · Pack Size · JAN: Requirement/ยอดผลิต/Actual/%Dif · FEB, MAR: Requirement/Actual/%Dif) · ผู้จัดทำ · ผู้ตรวจสอบ (ตำแหน่ง · วันที่)

## 3. กติกาคำนวณ (ใน backend/data — template ไม่มี logic)
- `%Dif = Actual ÷ Requirement` ว่างเมื่อ Requirement ว่าง/0 · จัดรูป `#,##0%`
- `m{n}_cls = g-b` เมื่อ |%Dif − 100%| > 30% (เกณฑ์สูงสุดจาก config dif_thresholds)
- ตัวเลขทุกช่อง `#,##0` เป็น string ก่อนส่ง template

## 4. กติกาการพิมพ์
- A4 แนวตั้ง · หัวตารางซ้ำทุกหน้า · แถวไม่ถูกตัดกลาง · บล็อกลงชื่อ `.signs-block` ไม่ตัดข้ามหน้า
- หน้า 1 = โลโก้ + ชื่อรายงาน + Product Requirement/Period/Area/Update + รายการ ≤13 แถว + "มีต่อหน้าถัดไป"
- หน้าถัดไป (ใบต่อ) = ชื่อ (ต่อ) + แถวย่อ + รายการ ≤14 แถว · หน้าสุดท้ายมีลงชื่อ
- footer ทุกหน้า: เลขที่ · (ร่าง) · Doc. No. : FM-PRO-07 · หน้า X/N
- ตารางพิมพ์เฉพาะ 3 เดือน (ตามตัวพิมพ์ต้นฉบับ: คอลัมน์ Actual 2025 · TOTAL · Avg./month · APR–DEC · TOTAL 2026 ซ่อน) · เลือก 3 เดือนติดกันได้จากหน้าจอ

## 5. วิธี build ใหม่
```bash
TD=<thai-doc-pdf-generator> python3 make_data.py
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "รายงานติดตามยอดขายและยอดการผลิต (รายเดือน)" --max-pages 2
python3 $TD/scripts/build_html.py form.tpl.html --title "…" --mode replica --profile profile.json -o <DOC>_template.html
```

## 6. Checklist
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน (render_states --max-pages 2 ✅ 5/5)
- [x] ตัวเลขชิดขวา `#,##0` · ไม่มี placeholder หลง · หัวตารางไม่ถูกตัดคำ
- [x] ลายเซ็นครบสาย + วันที่ · DOA 6 ขั้น = 7 ช่อง 2 แถว (4+3)
- [x] ฟอนต์ ≥ 8pt

## 7. (Replica) ต้นฉบับลูกค้า + ความต่างที่ตั้งใจ
- ต้นฉบับ: `7. FM-PRO-07 รายงานติดตามยอดขายและยอดการผลิต (รายเดือน).xlsx` ชีต BKK-Total(Actual) · ไม่มี Doc.No./Rev. บนกระดาษ (FM-PRO-07 จากชื่อไฟล์)
- Profile: `profile.json` — form_fs 8pt · form_grid_head_bg #D9D9D9 · form_grid_pad 0.5px · form_grid_row_h 5mm
- ความต่างจากกระดาษ (ตั้งใจ + เหตุผล):
  1. ต้นฉบับพิมพ์ 103 แถวใน 1 หน้าที่ scale 32% (ตัวอักษรเล็กกว่า 8pt) → ออกแบบหลายหน้าที่ 8pt (R10) · ตัวอย่าง DevPack ใช้ 4–24 แถว (2 หน้า) · รายงานเต็ม 103 แถว ≈ 8 หน้า → พิมพ์ทีละกลุ่ม CTR ได้
  2. คอลัมน์ในตารางจัดความกว้างตามความยาวข้อความจริง (ตาราง 364 หน่วย) เพื่อไม่ให้หัวตาราง/ตัวเลขถูกตัด · คอลัมน์ Description แคบลง ข้อความตัดบรรทัด
  3. สีพื้น %Dif 4 ระดับ (แดง/ส้มเข้ม/ส้ม/ส้มอ่อน) ของต้นฉบับ → ตัวพิมพ์ใช้หมึกเดียว: ตัวหนาเมื่อส่วนต่าง > 30% · หน้าจอระบายสีครบ 4 ระดับ
  4. หัวคอลัมน์ "Descprition" แก้เป็น Description · ไม่พิมพ์เลขช่วย 22/25/28 เหนือหัวเดือน · ชื่อรายงาน + ชื่อบริษัท/โลโก้จาก Organization
  5. ลงชื่อย้ายเป็นแถวล่างตารางกรอบ 1 ช่องต่อขั้น DOA (กระดาษ: ผู้จัดทำ/ผู้ตรวจสอบ มีเส้น ตำแหน่ง วันที่)
- ผล compare_original: score 0.182 (WARN) · region 0:1 — ดูภาพวางคู่แล้ว: ลำดับ/ถ้อยคำคอลัมน์ตรง 1:1 · คะแนนต่ำเพราะต้นฉบับ 103 แถวในหน้าเดียว ตัวอักษรจิ๋ว (เทียบแถวเส้นไม่ได้) และฟอนต์ไทยในภาพต้นฉบับ render เป็นกล่อง

## 8. (Replica) Data contract + สถานะที่ทดสอบ
- ตาราง contract: `…_data-contract.md` · parity JS ↔ Python: IDENTICAL 5/5
- สถานะ: ร่าง (4 แถว) · อนุมัติแล้ว (16 แถว 13+3) · ไม่อนุมัติ (ผู้ตรวจสอบไม่ผ่าน) · ยาว 24 แถว (13+11) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
ดู `print_config.json` (doc_type SPM · form_code FM-PRO-07 · A4-portrait · page1_max_rows 13 · next_max_rows 14 · sign_boxes requester + doa_step:* · decision_words by_role role-line-manager = ตรวจสอบแล้ว/ไม่ผ่านการตรวจสอบ)
