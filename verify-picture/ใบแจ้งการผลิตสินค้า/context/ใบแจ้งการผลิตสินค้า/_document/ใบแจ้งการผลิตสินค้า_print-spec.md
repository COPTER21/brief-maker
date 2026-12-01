# PRINT SPEC — ใบแจ้งการผลิตสินค้า (PDR · FM-PRO-12)

> เอกสารประกอบสำหรับ Dev — แนบคู่กับ FRD/UI Brief ของ F-TMP-004
> ไฟล์คู่: `ใบแจ้งการผลิตสินค้า_template.html` (master, fonts ฝัง) + `ใบแจ้งการผลิตสินค้า_<สถานะ>.pdf` (A4 · 5 สถานะ)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-12) · thai-doc-pdf-generator v2.2

## 1. สรุป
- **ประเภทเอกสาร:** ใบแจ้งการผลิตสินค้า / Production Requirement Notice
- **ขนาด:** A4 แนวตั้ง (210×297mm) ขอบ 14mm · **2 หน้า** ตาม R10 (ต้นฉบับ A4 แนวนอน ตาราง 15 คอลัมน์)
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำ — ไม่บีบต่ำกว่า) ฝังใน HTML
- **หมึก:** ตาม profile ลูกค้า (หัวตารางเหลืองอ่อน #FFE699 ตามกลุ่ม Avg./month ต้นฉบับ)
- **Renderer:** Playwright/Chromium (render ใน container ของ Claude เพราะเครื่องผู้ใช้ไม่มี browser)

## 2. Field Mapping (UI/DB → ช่องในเอกสาร)
| ช่องในเอกสาร | Source | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| เลขที่เอกสาร (footer) | ENG-DOC-NUM รหัส PDR | `PDR-พ.ศ.-running` | ✓ | ออกตอนบันทึกครั้งแรก (DEC G9) |
| Period | avg_period | `MMM'YYYY - MMM'YYYY` | ✓ | |
| เรียน | Employee.full_name | — | ✓ | ผู้รับใบแจ้ง |
| จาก | Employee.full_name (ผู้สร้าง) | — | ✓ | |
| เรื่อง | computed | `Product Requirement as of "M1 - M3" REV.nn` | ✓ | |
| หัวคอลัมน์ JUL/AUG/SEP | req_start_month | MMM | ✓ | เปลี่ยนตามเดือนเริ่ม |
| STOCK as of | stock_as_of | dd/MM | ✓ | |
| รายการ (loop) Item Code/รายการสินค้า/Pack Size/Pack | Product Master F-PRODUCT-MASTER-001 | — | ✓ | 1 แถว = 1 สินค้า |
| Avg./month P12M/P9M/P6M/P3M | computed จากยอดขายจริง | `#,##0` | ✓ | ช่วงจาก config |
| TOTAL REQ. 3 เดือน | ผู้ใช้กรอก | `#,##0` | ✓ | ≥ 0 |
| Total | computed | `#,##0` | ✓ | Σ 3 เดือน |
| STOCK | ผู้ใช้กรอก | `#,##0` | | ว่าง = 0 |
| ยอดสั่งซื้อจาก WPP (REQ-stock01) | computed | `#,##0` | ✓ | max(เดือนที่ 1 − STOCK, 0) |
| Remarks | ผู้ใช้กรอก | — | | |
| ผู้จัดทำ / ผู้ตรวจสอบ / ผู้อนุมัติ + ตำแหน่ง + วันที่ | requester + approval_chain (DOA dynamic) | — | ✓ | 1 ช่องต่อขั้น DOA |

## 3. กติกาคำนวณ (ใน backend/data — template ไม่มี logic)
- `req_total = req_m1 + req_m2 + req_m3`
- `order_qty = max(req_m1 − stock_qty, 0)` (สูตรต้นฉบับ `=IF(N(JUL)>N(STOCK),JUL−STOCK,0)`)
- `avg_pNm = Σ ยอดขายจริง N เดือนก่อนเดือนเริ่ม ÷ N` (N จาก `ProductionNoticeConfig.avg_windows`)
- ตัวเลขทุกช่องจัดรูป `#,##0` เป็น string ก่อนส่ง template

## 4. กติกาการพิมพ์
- A4 แนวตั้ง · หัวตารางซ้ำทุกหน้า · แถวไม่ถูกตัดกลาง · บล็อกลงชื่อ `.signs-block` ไม่ตัดข้ามหน้า
- หน้า 1 = หัวกระดาษ + Period + กรอบ เรียน/จาก/เรื่อง + รายการ ≤14 แถว (เติมแถวว่างถึง 13) + "มีต่อหน้าถัดไป"
- หน้า 2 (ใบต่อ) = ชื่อเอกสาร (ต่อ) + เรื่อง + รายการต่อ ≤14 แถว + "ขอแสดงความนับถือ" + ลงชื่อ
- footer ทุกหน้า: เลขที่ · (ร่าง) · Doc. No. : FM-PRO-12 · Rev.00 : 01/07/2569 · หน้า X/N

## 5. วิธี build ใหม่
```bash
TD=<thai-doc-pdf-generator> python3 make_data.py
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "ใบแจ้งการผลิตสินค้า" --max-pages 2
python3 $TD/scripts/build_html.py form.tpl.html --title "ใบแจ้งการผลิตสินค้า" --mode replica --profile profile.json -o ใบแจ้งการผลิตสินค้า_template.html
```

## 6. Checklist ก่อนส่งมอบ
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน (render_states --max-pages 2 ✅ 5/5)
- [x] ตัวเลขชิดขวา `#,##0` · ไม่มี placeholder หลง
- [x] ลายเซ็นครบสาย + วันที่ · DOA 6 ขั้น = 7 ช่อง 2 แถว (4+3)
- [x] ฟอนต์ ≥ 8pt

## 7. (Replica) ต้นฉบับลูกค้า + ความต่างที่ตั้งใจ
- ต้นฉบับ: `12. FM-PRO-12 ใบแจ้งการผลิตสินค้า.xlsx` ชีต WPP · Doc. No. FM-PRO-12 · Rev.00 : 01/07/2569
- Profile: `profile.json` — token ที่ต่าง: form_fs 8pt · form_lh 1.35 · form_grid_head_bg #FFE699 · form_grid_pad 1px · form_grid_row_h 7mm/6mm
- ความต่างจากกระดาษ (ตั้งใจ + เหตุผล):
  1. A4 แนวนอน 1 หน้า → A4 แนวตั้ง 2 หน้า (thai-doc R1 ล็อกแนวตั้ง · ตาราง 15 คอลัมน์ + ลงชื่อไม่พอ 1 หน้าแนวตั้งที่ 8pt) — R10
  2. ลงชื่อย้ายเป็นแถวล่างหน้า 2 แบบตารางกรอบ 1 ช่องต่อขั้น DOA (กระดาษ: 3 จุดเส้นใต้ ผู้จัดทำ/ผู้ตรวจสอบ/ผู้อนุมัติ)
  3. หัวตารางสีเดียว (ต้นฉบับ: เหลือง Avg./month · ฟ้า JUL-SEP · เหลืองสด ยอดสั่งซื้อ) — profile รองรับสีหัวตารางเดียว
  4. STOCK as of แสดง dd/MM (กระดาษพิมพ์ '01') · หัว "ยอดสั่งซื้อจาก WPP" เว้นวรรคให้ตัดบรรทัดได้ · WPP มาจาก config
  5. ชื่อรายการสินค้าตัดบรรทัด (คอลัมน์แคบลงในแนวตั้ง)
- ผล compare_original: score 0.423 (WARN) · region 0:1 · ภาพ `compare_side.png` — ดูภาพวางคู่แล้ว: ถ้อยคำ/ลำดับคอลัมน์/หัวตาราง 3 ชั้นตรง 1:1 · คะแนนต่ำจากเปลี่ยนแนวกระดาษ (แนวนอน→แนวตั้ง) และย้ายลงชื่อไปหน้า 2 (ลอง --region 0:0.55 ได้ 0.354 — ตำแหน่งบรรทัดต่างเพราะสัดส่วนหน้า)

## 8. (Replica) Data contract + สถานะที่ทดสอบ
- ตาราง contract: `ใบแจ้งการผลิตสินค้า_data-contract.md`
- parity JS ↔ Python: IDENTICAL 5/5
- สถานะที่ render: ร่าง (3 แถว) · อนุมัติแล้ว (13 แถว) · ไม่อนุมัติ (ผู้ตรวจสอบไม่ผ่าน) · ยาว 24 แถว (14+10) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
```json
{
  "doc_type": "PDR",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-12",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "paper_note": "ต้นฉบับ xlsx เป็น A4 แนวนอน 1 หน้า (ตาราง 15 คอลัมน์) · ระบบล็อก A4 แนวตั้ง → ออกแบบ 2 หน้าตาม thai-doc R10 (หน้า 1 = หัว + รายการ ≤14 แถว · หน้า 2 = ใบต่อ รายการ ≤14 แถว + ขอแสดงความนับถือ + ลงชื่อ)",
  "pages": 2,
  "page_split": { "page1_max_rows": 14, "next_max_rows": 14, "signs_on": "last_page", "more_rows": "เพิ่มหน้าใบต่อทีละ 14 แถว (page_total ตามจริง)" },
  "min_rows": 13,
  "dense_when_rows_over": 13,
  "header_source": "organization_snapshot_at_numbering",
  "sign_boxes": [
    { "box": "requester", "label": "ผู้จัดทำ", "show_date": true },
    { "box": "doa_step:*", "label": "from_doa_step", "show_decision": true, "show_date": true }
  ],
  "decision_words": {
    "default": { "approve": "อนุมัติ", "reject": "ไม่อนุมัติ" },
    "by_role": { "role-line-manager": { "approve": "ตรวจสอบแล้ว", "reject": "ไม่ผ่านการตรวจสอบ" } }
  },
  "config_reads": {
    "avg_windows": "ProductionNoticeConfig.avg_windows (ค่าเริ่ม [12,9,6,3] → หัวคอลัมน์ P12M/P9M/P6M/P3M)",
    "horizon_months": "ProductionNoticeConfig.horizon_months (ค่าเริ่ม 3 → 3 คอลัมน์เดือน)",
    "producer_code": "ProductionNoticeConfig.default_producer (ค่าเริ่ม WPP → หัวคอลัมน์ ยอดสั่งซื้อจากWPP)"
  },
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
