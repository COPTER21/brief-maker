# PRINT SPEC — สรุปรายงานสินค้ามีปัญหา (PCR)

> เอกสารประกอบสำหรับ Dev — แนบคู่ FRD/Brief ของ F-TMP-002 (รหัสชั่วคราว)
> ไฟล์คู่: `สรุปรายงานสินค้ามีปัญหา_template.html` (fonts ฝัง) · `out/approved.pdf` (ตัวอย่าง A4 2 หน้า) · `form.tpl.html` (template logic-less)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-010) · มติทั้งหมด AI-DEFAULT รอลูกค้ายืนยัน (DECISIONS.lock)

## 1. สรุป
- **ประเภทเอกสาร:** สรุปรายงานสินค้ามีปัญหา / Product Complaint Monthly Summary · alias: ทะเบียนคุมข้อร้องเรียนและสรุปข้อร้องเรียนประจำเดือน
- **ขนาด:** A4 แนวตั้ง ขอบ 14mm · **2 หน้า** (R10) — หน้า 1 หัว + รายการ ≤ 8 แถว · หน้า 2 ใบต่อ (รายการ ≤ 6 แถว + "ขอแสดงความนับถือ" + ลงชื่อ) · รายการเกิน 14 แถว = เพิ่มหน้าใบต่อทีละ 6 แถว (page_total ตามจริง)
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำตาม R10 — ไม่บีบต่ำกว่า) · หัวตาราง 8pt ตัวหนา พื้น #C6E0B4 ตามต้นฉบับ
- **Renderer:** Playwright/Chromium (`render_pdf.py`)

## 2. Field Mapping
| ช่องในเอกสาร | Source (entity.field) | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| โลโก้/ชื่อบริษัท | Organization → header_snapshot | data URI | ✓ | snapshot ตอนออกเลข |
| ชื่อเอกสาร | ค่าคงที่ | สรุปรายงานสินค้ามีปัญหา | ✓ | หัวกระดาษ (DEC-13) |
| เดือน (มุมขวาบน) | pcr.report_month | เดือนเต็มไทย + พ.ศ. | ✓ | 1 ใบ = 1 เดือน (DEC-15) |
| ลำดับ | auto 1..N | ตัวเลข | ✓ | |
| Doc. No. | lines[].ref_doc_no | ข้อความ | ✓ | เลขเอกสารเคลม/ร้องเรียนอ้างอิง ผู้ใช้กรอก |
| รหัส/ชื่อสินค้า | Product.code + Product.name (F-PRODUCT-MASTER-001) | "รหัส ชื่อ" | ✓ | |
| รายละเอียดข้อร้องเรียน | lines[].complaint_detail | ข้อความยาว | ✓ | |
| ชื่อ/ที่อยู่ลูกค้า | Customer.name + address (sales-module) | ข้อความ | ✓ | PDPA |
| หน่วยงานที่รับเรื่อง Complaint | OrgUnit.name | ข้อความ | ✓ | |
| วันที่ส่งเอกสารการเคลม | lines[].claim_sent_date | วัน เดือนย่อ พ.ศ. | — | |
| สาเหตุ | lines[].cause | ข้อความยาว | — | |
| รายละเอียดการแก้ไขปัญหา | lines[].corrective_action | ข้อความยาว | — | |
| วันที่รับตอบกลับ | lines[].reply_received_date | วัน เดือนย่อ พ.ศ. | — | ≥ วันที่ส่งเคลม (เตือน DEC-16) |
| สถานะ | lines[].status | ข้อความ | ✓ | ชุดค่ารอยืนยัน |
| ลงชื่อ ผู้จัดทำ / ผู้ตรวจสอบ / ผู้อนุมัติ | requester + approval_chain (DOA snapshot) | sign_rows | ✓ | 1 + จำนวนขั้น DOA (ไม่ fix) |

## 3. กติกาคำนวณ
- ไม่มีสูตรเงิน · ลำดับรันอัตโนมัติ · แบ่งหน้าใน data (`pages[]`) ตาม `print_config.page_split`

## 4. กติกาการพิมพ์
- หัวตารางซ้ำทุกหน้า (`thead`) · แถวไม่ถูกตัดกลาง · บล็อกลงชื่อทั้งก้อนอยู่หน้าสุดท้าย (`.signs-block`) · ท้ายหน้า 1 "มีต่อหน้าถัดไป" · footer ทุกหน้า "หน้า X/N" + เลขที่

## 5. วิธี build ใหม่
```bash
python3 make_data.py <thai-doc-dir>   # สร้าง *.data.json 5 สถานะ (ข้อมูลสมมติ)
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "สรุปรายงานสินค้ามีปัญหา" --max-pages 2
python3 $TD/scripts/build_html.py form.tpl.html --title "สรุปรายงานสินค้ามีปัญหา" --mode replica --profile profile.json -o สรุปรายงานสินค้ามีปัญหา_template.html
```

## 6. Checklist
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน · ไม่มี {{}} หลง · ฟอนต์ ≥ 8pt
- [x] ลายเซ็นครบตามสาย (3 ช่อง · DOA 6 ขั้น = 7 ช่อง 4+3)
- [x] ข้อมูลตัวอย่างสมมติทั้งหมด (ฟอร์มลูกค้าเป็นฟอร์มเปล่า)

## 7. (Replica) ต้นฉบับ + ความต่างที่ตั้งใจ
- ต้นฉบับ: `10. FM-PRO-10 …xlsx` (ชีต Jan2026 · print area A1:K30 · A4 แนวนอน) · Doc No. FM-PRO-010 · Rev.00 : 01/07/2569
- Profile: form_fs 8pt · form_lh 1.45 · title 16pt · logo 12mm · grid head #C6E0B4 · grid pad 2px · row h 12mm/9mm · date_w 30mm
- ความต่าง (ตั้งใจ): (1) **แนวตั้งแทนแนวนอน** — thai-doc ล็อก A4 portrait (base.css) → 11 คอลัมน์ในแนวตั้ง จึงออกแบบ 2 หน้าตาม R10 แทนการบีบฟอนต์ (2) บล็อกลงชื่อ + "ขอแสดงความนับถือ" ย้ายไปหน้า 2 (ตัดหน้าก่อนบล็อกลงชื่อ) (3) ช่องลงชื่อจาก DOA + ข้อความ "ส่งในระบบ/พิจารณาในระบบ" (4) footer เลขที่ + หน้า X/N (5) ความกว้างคอลัมน์ใช้กริด 25 ส่วน (ข้อความ 3 ส่วน · วันที่/หน่วยงาน/สถานะ 2 · ลำดับ 1)
- compare_original: score 0.164 (**WARN**) · region 0:1 · `out/compare/compare_side.png` — เหตุผล: เปลี่ยนแนวกระดาษ + ย้ายบล็อกลงชื่อไปหน้า 2 ทำให้ตำแหน่งเส้น/คอลัมน์ไม่ตรงพิกัด · ตรวจภาพวางคู่แล้ว ลำดับคอลัมน์ 11 ช่อง + ถ้อยคำหัวตาราง + ชื่อเอกสาร + เดือน + Doc No./Rev. ตรงต้นฉบับ 1:1

## 8. (Replica) Data contract + สถานะ
- contract: `สรุปรายงานสินค้ามีปัญหา_data-contract.md`
- parity JS ↔ Python: IDENTICAL 5/5
- สถานะ: ร่าง (2 แถว เติมว่างถึง 7) · อนุมัติแล้ว (5 แถว) · ไม่อนุมัติ (ผู้ตรวจสอบไม่ผ่านการตรวจสอบ) · ยาว 14 แถว (8+6) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
```json
{
  "doc_type": "PCR",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-010",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "paper_note": "ต้นฉบับ xlsx เป็น A4 แนวนอน 1 หน้า · ระบบล็อก A4 แนวตั้ง → ออกแบบ 2 หน้าตาม thai-doc R10 (หน้า 1 = หัว + รายการ ≤8 แถว · หน้า 2 = ใบต่อ รายการ ≤6 แถว + ขอแสดงความนับถือ + ลงชื่อ)",
  "pages": 2,
  "page_split": { "page1_max_rows": 8, "next_max_rows": 6, "signs_on": "last_page", "more_rows": "เพิ่มหน้าใบต่อทีละ 6 แถว (page_total ตามจริง)" },
  "min_rows": 7,
  "dense_when_rows_over": 7,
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
| `doc.title` | ค่าคงที่ | `สรุปรายงานสินค้ามีปัญหา` | |
| `doc.no` | ENG-DOC-NUM.next('PCR') ตอนบันทึกครั้งแรก | `PCR-2569-0001` | |
| `doc.is_draft` | status = draft | `true` | เงื่อนไข footer "· ร่าง" |
| `doc.form_code` · `doc.revision` | F-DOCCFG print_config | `FM-PRO-010` · `Rev.00 : 01/07/2569` | |
| `report_month` | pcr.report_month | `มกราคม 2569` | เดือนเต็มไทย + พ.ศ. |
| `pages[]` | แบ่งใน backend ตาม print_config.page_split | | `page_no` `page_total` (string) · `is_first` `is_last` `has_lines` (bool) · `lines[]` |
| `pages[].lines[].seq` | ลำดับรัน | `1` | แถวว่าง = "" (เติมถึง min_rows 7 ในหน้า 1) |
| `…ref_doc_no` | pcr_line.ref_doc_no | `CLM-6901-001` | |
| `…product` | Product.code + " " + Product.name | `P-1001 น้ำตาลทรายขาว 1 กก.` | |
| `…complaint_detail` | pcr_line.complaint_detail | | |
| `…customer` | Customer.name + " (" + จังหวัด/ที่อยู่ + ")" | `ร้านค้าตัวอย่าง ก (กรุงเทพฯ)` | PDPA — mask ตามสิทธิ์ |
| `…received_by_unit` | OrgUnit.name | `ฝ่ายขาย` | |
| `…claim_sent_date` · `…reply_received_date` | pcr_line.* | `6 ม.ค. 2569` | วันที่ไทยย่อ |
| `…cause` · `…corrective_action` · `…status` | pcr_line.* | | |
| `sign_rows[].signs[]` → `role` `name` `position` `date` `decision{approve_box,reject_box,approve_word,reject_word}` | ผู้จัดทำ + approval_chain (DOA snapshot) · sign_rows.py / tplSignRows | | 1 + จำนวนขั้น · แถวละ ≤ 4 · คำตัดสินตาม role |
| `layout.dense` | rows > 7 | `true` | ระยะแถวกระชับ |
| `layout.sign_dense` | ขั้น DOA > 4 | `true` | ช่องลงชื่อกระชับ |
