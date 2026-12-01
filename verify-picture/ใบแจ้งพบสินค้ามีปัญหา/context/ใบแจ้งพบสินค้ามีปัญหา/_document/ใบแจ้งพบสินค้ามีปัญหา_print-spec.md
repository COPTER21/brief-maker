# PRINT SPEC — ใบแจ้งพบสินค้ามีปัญหา (PPN · FM-PRO-09)

> เอกสารประกอบสำหรับ Dev — แนบคู่กับ FRD/UI Brief ของ F-TMP-011
> ไฟล์คู่: `ใบแจ้งพบสินค้ามีปัญหา_template.html` (master, fonts ฝัง) + `ใบแจ้งพบสินค้ามีปัญหา_<สถานะ>.pdf` (A4 · 6 สถานะ)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-09) · thai-doc-pdf-generator v2.2

## 1. สรุป
- **ประเภทเอกสาร:** ใบแจ้งพบสินค้ามีปัญหา / Product Problem Notice
- **ขนาด:** A4 แนวตั้ง (210×297mm) · **2 หน้า** (ต้นฉบับ Word 3 หน้า — หน้า 3 ว่าง และตำแหน่งผู้อนุมัติล้นไปหัวหน้า 2)
- **ฟอนต์:** Sarabun 9.6pt (≥ 8pt) ฝังใน HTML · **หมึก:** หมึกเดียวตามต้นฉบับ · โลโก้ Credence ครีเดนซ์ (snapshot จาก Organization)
- **Renderer:** Playwright/Chromium (render ใน container ของ Claude เพราะเครื่องผู้ใช้ไม่มี browser)

## 2. Field Mapping (UI/DB → ช่องในเอกสาร)
| ช่องในเอกสาร | Source | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| เลขที่เอกสาร | ENG-DOC-NUM รหัส PPN | `PPN-พ.ศ.-running` | ✓ | ออกตอนบันทึกครั้งแรก (DEC G9) |
| วันที่ | doc_date | วันที่ไทย | ✓ | |
| 1.1 ผู้รับแจ้ง · ตำแหน่ง · แผนก | Employee (F-EMP-001) | — | ✓ | |
| วันที่พบปัญหา/รับแจ้ง | ผู้ใช้กรอก | วันที่ไทย | ✓ | ไม่หลังวันที่เอกสาร (เตือน) |
| 1.2 ข้อมูลลูกค้า/บุคคลภายนอกที่แจ้ง · ที่อยู่ · โทรศัพท์ | ผู้ใช้กรอก | — | ชื่อ ✓ | pdpa |
| 2.1 ชื่อสินค้า · รหัสสินค้า · การบรรจุ | Product Master | — | ✓ | รหัส/การบรรจุตามสินค้า |
| วัน/เดือน/ปี ผลิต · หมดอายุ | ผู้ใช้กรอก | วันที่ไทย | | หมดอายุไม่ก่อนวันผลิต (เตือน) |
| 3. รายละเอียดปัญหา | ผู้ใช้กรอก | ข้อความ ≤ 900 อักขระ | ✓ | 4 แถวขั้นต่ำ |
| 4. เอกสารประกอบ | เลือกได้หลายตัว | ☑/☐ | ✓ | "ไม่มีเอกสารประกอบ" เลือกเดี่ยว |
| ลงชื่อ ผู้รับแจ้งปัญหา / อนุมัติ Assistant Marketing Product & Trade Manager | requester + approval_chain (DOA dynamic) | — | ✓ | 1 ช่องต่อขั้น DOA |
| 5.1 สาเหตุ · 5.2 วิธีการแก้ไข/ป้องกัน | ผู้ใช้ฝ่ายผลิต | ≤ 500 / ≤ 600 อักขระ | ✓ (ตอนบันทึกข้อ 5) | หลังใบอนุมัติ |
| 5.3 กำหนดแล้วเสร็จ | ผู้ใช้ฝ่ายผลิต | วันที่ไทย | ✓ | เกิน 3 วันทำการนับจากอนุมัติ = เตือน |
| ผู้วิเคราะห์ปัญหา · ตำแหน่ง · วันที่ | ผู้บันทึกข้อ 5 (ระบบใส่) | — | ✓ | |
| หมายเหตุ ภายใน N วันทำการ | ProblemNoticePolicy.sla_working_days | ตัวเลข | ✓ | ค่าเริ่ม 3 |
| ภาพประกอบ | ไฟล์แนบ | ≤4 รูปในแบบพิมพ์ | | |

## 3. กติกาคำนวณ
- ไม่มีสูตรคำนวณเงิน/จำนวน · มีกฎวันที่ (เตือน ไม่บล็อก) ตาม DEC G3 · ข้อความยาวตัดบรรทัดใน data (≤100 อักขระ/บรรทัด) ไม่ใช่ใน template

## 4. กติกาการพิมพ์
- A4 แนวตั้ง · หน้า 1 = หัวกระดาษ + ข้อ 1–4 + ช่องลงชื่อแถวล่าง (ตามขั้น DOA) + "มีต่อหน้าถัดไป" · หน้า 2 = โลโก้ + ข้อ 5 ฝ่ายผลิต + หมายเหตุ + ภาพประกอบ
- บล็อกลงชื่อ `.signs-block` ไม่ตัดข้ามหน้า (R10: ตัดหน้าก่อนข้อ 5) · footer ทุกหน้า: เลขที่ · (ร่าง) · Doc. No. : FM-PRO-09 · Rev.00 : 01/07/2569 · หน้า X/2
- ข้อความยาวเกินพื้นที่ = จำกัดจำนวนอักขระต่อช่องที่หน้าจอ ไม่เพิ่มหน้า (ทดสอบสถานะ long-text-4images)

## 5. วิธี build ใหม่
```bash
TD=<thai-doc-pdf-generator> python3 make_data.py
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "ใบแจ้งพบสินค้ามีปัญหา" --max-pages 2
python3 $TD/scripts/build_html.py form.tpl.html --title "ใบแจ้งพบสินค้ามีปัญหา" --mode replica --profile profile.json -o ใบแจ้งพบสินค้ามีปัญหา_template.html
```

## 6. Checklist ก่อนส่งมอบ
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน (render_states --max-pages 2 ✅ 6/6)
- [x] ไม่มี placeholder หลง · parity IDENTICAL 6/6
- [x] ลายเซ็นครบสาย + วันที่ · DOA 6 ขั้น = 7 ช่อง 2 แถว (4+3)
- [x] ฟอนต์ ≥ 8pt

## 7. (Replica) ต้นฉบับลูกค้า + ความต่างที่ตั้งใจ
- ต้นฉบับ: `9. FM-PRO-09 ใบแจ้งพบสินค้ามีปัญหา.docx` · Doc. No. FM-PRO-09 · Rev.00 : 01/07/2569
- Profile: `profile.json` — token ที่ต่าง: form_fs 9.6pt · form_lh 1.5 · form_title_gap 8px · form_logo_h 13mm · form_row_gap 5px · form_para_gap 10px · form_num_w 9mm
- ความต่างจากกระดาษ (ตั้งใจ + เหตุผล):
  1. ต้นฉบับ 3 หน้า (หน้า 3 ว่าง) → 2 หน้า · ตำแหน่ง "Assistant Marketing Product & Trade Manager" อยู่ใต้ช่องอนุมัติเสมอ (ต้นฉบับล้นไปหัวหน้า 2)
  2. ลงชื่อย้ายเป็นแถวล่างของหน้า 1 ช่องละ 1 ขั้น DOA (กระดาษ: เส้น "ลงชื่อ …… ผู้รับแจ้งปัญหา" และ "อนุมัติ …… Assistant …") · ใช้ข้อความ "พิจารณาในระบบ …" แทนลายมือ
  3. ช่องข้อความยาว (ข้อ 3, 5.1, 5.2) ใช้เส้นประต่อบรรทัดแบบ data-driven จำนวนแถวขั้นต่ำเท่ากระดาษ
  4. ชื่อเอกสารไม่ขีดเส้นใต้ (token ของ replica ไม่มีขีดเส้นใต้ชื่อ) · เพิ่มเลขที่เอกสาร/วันที่จากระบบ · ภาพประกอบพิมพ์ ≤ 4 รูป
- ผล compare_original: score 0.487 (WARN) · region 0:1 · ภาพ `compare_side.png` — ดูภาพวางคู่แล้ว: ลำดับและถ้อยคำทุกข้อตรง 1:1 (ภาพต้นฉบับ render ฟอนต์ไทยเป็นกล่องและตัดบรรทัดเกินจริง จึงนับ 34 บรรทัดเทียบ 21 → คะแนนต่ำ ไม่ใช่ความต่างของโครง)

## 8. (Replica) Data contract + สถานะที่ทดสอบ
- ตาราง contract: `ใบแจ้งพบสินค้ามีปัญหา_data-contract.md`
- parity JS ↔ Python: IDENTICAL 6/6
- สถานะที่ render: ร่าง · อนุมัติแล้ว รอฝ่ายผลิต · อนุมัติแล้ว + ฝ่ายผลิตวิเคราะห์ครบ · ไม่อนุมัติ · ข้อความยาว + ภาพ 4 รูป · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config (ค่าเริ่มต้นส่งให้ F-DOCCFG ผ่าน doccfg-declaration)
```json
{
  "doc_type": "PPN",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-09",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "paper_note": "ต้นฉบับ Word 3 หน้า (หน้า 3 ว่าง · ตำแหน่งผู้อนุมัติล้นหน้า 2) → ระบบ 2 หน้า: หน้า 1 = ข้อ 1–4 + ลงชื่อ (แถวล่าง) · หน้า 2 = ข้อ 5 ฝ่ายผลิต + หมายเหตุ + ภาพประกอบ",
  "pages": 2,
  "page_split": {
    "page1": "หัวกระดาษ + ข้อ 1–4 + ช่องลงชื่อ (ตามขั้น DOA)",
    "page2": "ข้อ 5 ฝ่ายผลิต + หมายเหตุ + ภาพประกอบ ≤4 รูป",
    "signs_on": "page_1",
    "more_rows": "ข้อความยาวเกินพื้นที่ = จำกัดจำนวนอักขระต่อช่อง (ข้อ 3 ≤ 900 · ข้อ 5.1 ≤ 500 · ข้อ 5.2 ≤ 600) ไม่เพิ่มหน้า"
  },
  "min_rows": 4,
  "dense_when_rows_over": 99,
  "text_areas": {
    "problem_detail": {
      "min_lines": 4,
      "max_chars": 900,
      "wrap": 100
    },
    "cause": {
      "min_lines": 4,
      "max_chars": 500,
      "wrap": 100
    },
    "corrective_action": {
      "min_lines": 5,
      "max_chars": 600,
      "wrap": 100
    }
  },
  "images": {
    "max_print": 4,
    "width_px": 300,
    "note": "ภาพประกอบแสดงในแบบพิมพ์สูงสุด 4 รูปแรก · รูปที่เหลือดูในระบบ"
  },
  "header_source": "organization_snapshot_at_numbering",
  "sign_boxes": [
    {
      "box": "requester",
      "label": "ผู้รับแจ้งปัญหา",
      "show_date": true
    },
    {
      "box": "doa_step:*",
      "label": "from_doa_step",
      "show_decision": true,
      "show_date": true
    }
  ],
  "decision_words": {
    "default": {
      "approve": "อนุมัติ",
      "reject": "ไม่อนุมัติ"
    },
    "by_role": {}
  },
  "config_reads": {
    "sla_days": "ProblemNoticePolicy.sla_working_days (ค่าเริ่ม 3 → หมายเหตุ 'ดำเนินการแล้วเสร็จภายในระยะเวลา N วันทำการ')"
  },
  "footer_left": "เลขที่ {doc.no} · (ร่าง) · เอกสารนี้จัดทำโดยระบบ CUBE NATIVE",
  "footer_right": "Doc. No. : {form_code} · {revision} · หน้า {page_no}/{page_total}",
  "sign_layout": {
    "source": "approval_chain snapshot (ผู้รับแจ้งปัญหา + จำนวนขั้นตามที่ตั้งใน DOA)",
    "max_per_row": 4,
    "split": "even",
    "dense_when_steps_over": 4,
    "keep_together": true
  }
}
```
