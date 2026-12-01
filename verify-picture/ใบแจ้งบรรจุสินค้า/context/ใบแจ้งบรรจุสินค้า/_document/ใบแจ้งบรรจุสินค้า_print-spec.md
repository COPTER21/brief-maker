# PRINT SPEC — ใบแจ้งบรรจุสินค้า (PKR)

> เอกสารประกอบสำหรับ Dev — แนบคู่ FRD/Brief ของ F-TMP-003 (รหัสชั่วคราว)
> ไฟล์คู่: `ใบแจ้งบรรจุสินค้า_template.html` (fonts ฝัง) · `ใบแจ้งบรรจุสินค้า_approved.pdf` (ตัวอย่าง A4 2 หน้า) · `form.tpl.html` (template logic-less)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-011) · มติทั้งหมด AI-DEFAULT รอลูกค้ายืนยัน (DECISIONS.lock)

## 1. สรุป
- **ประเภทเอกสาร:** ใบแจ้งบรรจุสินค้า / Product Requirement (MEMORANDUM ถึงฝ่ายผลิต)
- **ขนาด:** A4 แนวตั้ง · **2 หน้า** (R10) — หน้า 1 หัว + MEMORANDUM + รายการ ≤ 24 แถว · หน้า 2 ใบต่อ (รายการ ≤ 24 แถว + "ขอแสดงความนับถือ" + ลงชื่อ) · ต้นฉบับ 37 แถว → 24 + 13 · เกิน 48 แถว = เพิ่มหน้าใบต่อ
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำตาม R10) · หัวตาราง/แถบกลุ่ม พื้น #D9D9D9 ตามต้นฉบับ
- **Renderer:** Playwright/Chromium (`render_pdf.py`)

## 2. Field Mapping
| ช่องในเอกสาร | Source (entity.field) | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| โลโก้/ชื่อบริษัท | Organization → header_snapshot | data URI | ✓ | snapshot ตอนออกเลข |
| ชื่อเอกสาร | ค่าคงที่ | ใบแจ้งบรรจุสินค้า | ✓ | หัวกระดาษ |
| Product Requirement …… | ปีของเดือนที่ 1 | พ.ศ. | ✓ | auto |
| Period : | เดือน 1 – เดือน 3 | MM/YYYY - MM/YYYY | ✓ | computed |
| วันที่ | pkr.doc_date | วัน เดือนย่อ พ.ศ. | ✓ | ค่าเริ่มวันนี้ |
| เรียน | Employee + Position (F-EMP-001) | ชื่อ (ตำแหน่ง) | ✓ | PDPA |
| จาก | ผู้จัดทำ + Position | ชื่อ (ตำแหน่ง) | ✓ | PDPA |
| เรื่อง | แม่แบบ Product Requirement as of "…" REV.nn | ข้อความ | ✓ | computed (แก้ MMYYY → MM/YYYY) |
| กลุ่มผลิตภัณฑ์สินค้า… | ItemCategory.name | ข้อความ | ✓ | |
| Status | pkr_line.status | ตัวเลือก 4 ค่า | ✓ | |
| Item Code / รายการสินค้า / Pack Size | Product (F-PRODUCT-MASTER-001) | ข้อความ | ✓ | |
| All Stock …./…./…. | Inventory on_hand (ยังไม่มี → กรอก) · หัวคอลัมน์ = stock_as_of | #,##0 | — | |
| TOTAL REQ. MM/YY ×3 | pkr_line.qty_m1..3 · หัวคอลัมน์ = req_month_1..3 | #,##0 | — | ≥ 0 |
| Total | qty_m1+qty_m2+qty_m3 | #,##0 | — | computed |
| REV. / Remarks | pkr_line.rev / remarks | ข้อความ | — | |
| ลงชื่อ ผู้จัดทำ / ผู้ตรวจสอบ / ผู้อนุมัติ | requester + approval_chain (DOA snapshot) | sign_rows | ✓ | 1 + จำนวนขั้น DOA (ไม่ fix) |

## 3. กติกาคำนวณ
- Total = ผลรวม 3 เดือน (backend) · เดือนที่ 2/3 = เดือนที่ 1 + 1/+2 · ตัวเลขจัดรูป #,##0 เป็น string · แบ่งหน้าใน data (`pages[]`) ตาม `print_config.page_split`

## 4. กติกาการพิมพ์
- หัวตาราง (แถบกลุ่ม + หัว 2 ชั้น) ซ้ำทุกหน้า (`thead`) · แถวไม่ถูกตัดกลาง · บล็อกลงชื่อทั้งก้อนอยู่หน้าสุดท้าย (`.signs-block`) · ท้ายหน้า 1 "มีต่อหน้าถัดไป" · หน้า 2 หัว "(ต่อ)" + เรื่อง · footer ทุกหน้า "หน้า X/N" + เลขที่

## 5. วิธี build ใหม่
```bash
python3 make_data.py <thai-doc-dir>   # สร้าง *.data.json 5 สถานะ (ข้อมูลสมมติ)
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "ใบแจ้งบรรจุสินค้า" --max-pages 2
python3 $TD/scripts/compare_original.py ../orig/SAMPLE.pdf out/approved.pdf -o out/compare --page 2
python3 $TD/scripts/build_html.py form.tpl.html --title "ใบแจ้งบรรจุสินค้า" --mode replica --profile profile.json -o ใบแจ้งบรรจุสินค้า_template.html
```

## 6. Checklist
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน · ไม่มี {{}} หลง · ฟอนต์ ≥ 8pt
- [x] ลายเซ็นครบตามสาย (3 ช่อง · DOA 6 ขั้น = 7 ช่อง 4+3)
- [x] ข้อมูลตัวอย่างสมมติทั้งหมด (ไม่ใช้ชื่อบุคคล/ลายเซ็น/สินค้าจากชีตลูกค้า)
- [x] render ใน container ของ Claude (Chromium) — เครื่องผู้ใช้ NO-BROWSER

## 7. (Replica) ต้นฉบับ + ความต่างที่ตั้งใจ
- ต้นฉบับ: `11. FM-PRO-11 ใบแจ้งบรรจุสินค้า.xlsx` — ชีต RP_Sugar (หน้า 2 ของ SAMPLE.pdf · A4 แนวนอน · 37 แถว) · Doc No. FM-PRO-011 · Rev.00 : 01/07/2569
- Profile: form_fs 8pt · lh 1.35 · title 14pt · logo 12mm · grid head #D9D9D9 · pad 2px · row h 5.6mm/5mm
- ความต่าง (ตั้งใจ): (1) **แนวตั้งแทนแนวนอน** — thai-doc ล็อก A4 portrait → 11 คอลัมน์ 37 แถว ออกแบบ 2 หน้าตาม R10 แทนการบีบฟอนต์ (2) บล็อกลงชื่อ + "ขอแสดงความนับถือ" ย้ายไปหน้า 2 (3) ช่องลงชื่อจาก DOA + ข้อความ "ส่งในระบบ/พิจารณาในระบบ" (ไม่ใช้ภาพลายเซ็น) (4) footer เลขที่ + หน้า X/N (5) MEMORANDUM ทำเป็นตารางกรอบ (เดิมกล่องเดียว) (6) แถวคั่นสีเทา/ไฮไลต์เหลืองในต้นฉบับไม่ทำ (ไม่ใช่ข้อมูล) (7) กริด 32 ส่วน
- compare_original: score 0.355 (**WARN**) · page 2 · region 0:1 · `compare_side.png` — เหตุผล: เปลี่ยนแนวกระดาษ + แบ่ง 2 หน้า + ย้ายลงชื่อ ทำให้พิกัดเส้นไม่ตรง · ตรวจภาพวางคู่แล้ว: ลำดับคอลัมน์ 11 ช่อง + หัวตาราง 2 ชั้น (TOTAL REQ. ×3 MM/YY) + ถ้อยคำ MEMORANDUM/เรียน/จาก/เรื่อง/Please schedule… + Doc No./Rev. ตรงต้นฉบับ 1:1

## 8. (Replica) Data contract + สถานะ
- contract: `ใบแจ้งบรรจุสินค้า_data-contract.md` (+ ภาคผนวกด้านล่าง)
- parity JS ↔ Python: IDENTICAL 5/5
- สถานะ: ร่าง (3 แถว เติมว่างถึง 37) · อนุมัติแล้ว (6 แถว) · ไม่อนุมัติ (ผู้ตรวจสอบไม่ผ่านการตรวจสอบ) · ยาว 40 แถว (24+16) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
```json
{
  "doc_type": "PKR",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-011",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "paper_note": "ต้นฉบับ xlsx เป็น A4 แนวนอน 1 หน้า (37 แถวรายการ) · ระบบล็อก A4 แนวตั้ง → ออกแบบ 2 หน้าตาม thai-doc R10 (หน้า 1 = หัว MEMORANDUM + รายการ ≤24 แถว · หน้า 2 = ใบต่อ รายการ ≤24 แถว + ขอแสดงความนับถือ + ลงชื่อ)",
  "pages": 2,
  "page_split": { "page1_max_rows": 24, "next_max_rows": 24, "signs_on": "last_page", "more_rows": "เพิ่มหน้าใบต่อทีละ 24 แถว (page_total ตามจริง)" },
  "min_rows": 37,
  "dense_when_rows_over": 37,
  "header_source": "organization_snapshot_at_numbering",
  "sign_boxes": [
    { "box": "requester", "label": "ผู้จัดทำ", "show_date": true },
    { "box": "doa_step:*", "label": "from_doa_step", "show_decision": true, "show_date": true }
  ],
  "decision_words": {
    "default": { "approve": "อนุมัติ", "reject": "ไม่อนุมัติ" },
    "by_role": { "role-line-manager": { "approve": "ตรวจสอบแล้ว", "reject": "ไม่ผ่านการตรวจสอบ" } }
  },
  "config_reads": {},
  "footer_left": "เลขที่ {doc.no} · (ร่าง) · เอกสารนี้จัดทำโดยระบบ CUBE NATIVE",
  "footer_right": "Doc. No. : {form_code} · {revision} · หน้า {page_no}/{page_total}",
  "sign_layout": {
    "source": "approval_chain snapshot (ผู้จัดทำ + จำนวนขั้นตามที่ตั้งใน DOA)",
    "max_per_row": 4,
    "split": "even",
    "dense_when_steps_over": 4,
    "keep_together": true
  }
}
```


## ภาคผนวก — Data Contract (ฉบับเต็ม)

> backend ↔ `form.tpl.html` · prototype (tpl_render.js) = server (render_doc.py) · ค่าแสดงเป็น string จัดรูปแล้ว · boolean ใช้เป็นเงื่อนไขเท่านั้น · ว่าง = ""
> ตรวจ: `parity_check.py form.tpl.html *.data.json` → IDENTICAL 5/5

| key | Source (entity.field / engine) | ตัวอย่าง | หมายเหตุ |
|---|---|---|---|
| `company.name` · `company.logo` | Organization → header_snapshot (ตอนออกเลข) | `บริษัท ตัวอย่าง จำกัด` · data URI | ไม่ดึงสดหลังออกเลข |
| `doc.title` | ค่าคงที่ | `ใบแจ้งบรรจุสินค้า` | หัวกระดาษ |
| `doc.no` | ENG-DOC-NUM.next('PKR') ตอนบันทึกครั้งแรก | `PKR-2569-0001` | |
| `doc.is_draft` | status = draft | `true` | เงื่อนไข footer "· ร่าง" |
| `doc.form_code` · `doc.revision` | F-DOCCFG print_config | `FM-PRO-011` · `Rev.00 : 01/07/2569` | |
| `requirement_year` | ปี พ.ศ. ของ req_month_1 | `2569` | "Product Requirement ……" |
| `period_label` | req_month_1 – req_month_3 (MM/YYYY) | `11/2569 - 01/2570` | คำนวณ |
| `doc_date` | pkr.doc_date | `2 ต.ค. 2569` | วัน เดือนย่อ พ.ศ. |
| `to_person` | Employee.full_name + " (" + Position.name + ")" (F-EMP-001) | `ประเสริฐ ตัวอย่างผลิต (ผู้จัดการโรงงาน)` | PDPA · ช่อง "เรียน" |
| `from_person` | ผู้จัดทำ (current user) + ตำแหน่ง | `นภา ตัวอย่างดี (เจ้าหน้าที่ผลิตภัณฑ์)` | PDPA · ช่อง "จาก" |
| `subject` | แม่แบบ `Product Requirement as of  "{p1} - {p3}"    REV.{rev:00}` | `Product Requirement as of  "11/2569 - 01/2570"    REV.00` | rev = ครั้งที่แก้ไขของใบ |
| `product_group` | ItemCategory.name | `กลุ่มผลิตภัณฑ์สินค้าน้ำตาล` | แถบเหนือหัวตาราง |
| `stock_as_of` | pkr.stock_as_of | `01/10/69` | dd/mm/yy |
| `req_month_1..3` | pkr.req_month_1 (+1, +2) | `11/69` `12/69` `01/70` | MM/YY |
| `pages[]` | แบ่งใน backend ตาม print_config.page_split | | `page_no` `page_total` (string) · `is_first` `is_last` `has_lines` (bool) · `lines[]` |
| `…lines[].status` | pkr_line.status (Regular/New-Item/Repackaged/Supply Clearance) | `Regular` | แถวว่าง = "" (เติมถึง min_rows 37) |
| `…item_code` · `…item_name` · `…pack_size` | Product.product_code / name / pack_size (F-PRODUCT-MASTER-001) | `SG-W-1001` · `น้ำตาลทรายขาว 1 กก.` · `1 kg. x 25` | |
| `…stock_qty` | Inventory.on_hand ณ stock_as_of (ยังไม่มี → ผู้ใช้กรอก) | `1,200` | #,##0 |
| `…qty_m1..3` | pkr_line.qty_m1..3 | `800` | #,##0 |
| `…qty_total` | qty_m1+qty_m2+qty_m3 | `2,650` | คำนวณ backend |
| `…rev` · `…remarks` | pkr_line.rev / remarks | `1` · `เริ่มส่ง 1/11` | |
| `sign_rows[].signs[]` | requester + approval_chain (DOA snapshot) → sign_rows.py | | role · name · position · date · decision{approve_box, approve_word, reject_box, reject_word} |
| `layout.dense` · `layout.sign_dense` | rows > 37 · DOA steps > 4 | `false` | |
