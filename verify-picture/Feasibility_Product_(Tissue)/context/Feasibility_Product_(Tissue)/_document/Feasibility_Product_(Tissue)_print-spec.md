# PRINT SPEC — Feasibility Product (Tissue) (FPT · FM-PRO-02)

> เอกสารประกอบสำหรับ Dev — แนบคู่กับ FRD/UI Brief ของ F-TMP-005
> ไฟล์คู่: `Feasibility_Product_Tissue_template.html` (master, fonts ฝัง) + `Feasibility_Product_Tissue_<สถานะ>.pdf` (A4 · 5 สถานะ)
> **โหมด:** Replica (แบบฟอร์มลูกค้า FM-PRO-02) · thai-doc-pdf-generator v2.2

## 1. สรุป
- **ประเภทเอกสาร:** Feasibility Product (Tissue) — ใบวิเคราะห์ต้นทุน/Transfer Price/Margin ต่อช่องทางขาย
- **ขนาด:** A4 แนวตั้ง (210×297mm) ขอบ 14mm · **2 หน้า** ตาม R10 (ต้นฉบับ A4 แนวนอน 3 หน้า · ตาราง A ~70 คอลัมน์ที่พิมพ์)
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำ — ไม่บีบต่ำกว่า) ฝังใน HTML
- **หมึก:** ตาม profile ลูกค้า (หัวตารางฟ้าอ่อน #D9F5F5 ตามกลุ่ม Products/Modern Trade ต้นฉบับ)
- **Renderer:** Playwright/Chromium (render ใน container ของ Claude เพราะเครื่องผู้ใช้ไม่มี browser)

## 2. Field Mapping (UI/DB → ช่องในเอกสาร)
| ช่องในเอกสาร | Source | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| เลขที่เอกสาร (footer) | ENG-DOC-NUM รหัส FPT | `FPT-พ.ศ.-running` | ✓ | ออกตอนบันทึกครั้งแรก (DEC G9) |
| หัวคอลัมน์ Transfer Price 2026 · Margin_2026 · Margin (2026) | price_year (F001) | yyyy | ✓ | |
| หัวคอลัมน์ มีผล … | tp_new_effective (F004) | `d เดือนเต็ม yy(พ.ศ. 2 หลัก)` | ✓ | ตาราง A และ B ใช้ค่าเดียว |
| หัวคอลัมน์ คำนวณ ลิขสิทธิ์ | license_calc_year · license_calc_date | `2026` · `1-Mar-25` | | ไม่บังคับ |
| ตาราง A แถบ 1: No.–Margin_2026 (THB/%) | products[] price_table = mt_gt · Product Master + ผู้ใช้กรอก + computed | เงิน `#,##0.00` · GSM/W/L `0.0` · Length `0.00` | ✓ | 1 แถว = 1 สินค้า |
| ตาราง A แถบ 2–4: Modern Trade Normal · In-store · Mail (Compensate) | products[].mt_* · is_* · mail_* | `#,##0.00` · `0.00%` | | ช่องทางที่ไม่มี RSP = "-" |
| ตาราง A แถบ 5: General Trade | products[].gt_* | `#,##0.00` · `0.00%` | | |
| ตาราง B แถบ 1: Products/Specification/Transfer Price | products[] price_table = online | เหมือนตาราง A แถบ 1 | ✓ | |
| ตาราง B แถบ 2–3: Channel … Margin | channels[] (ผูก product_no) | `#,##0.00` · `0.00%` | ✓ | ≥ 10 แถวบนกระดาษ |
| ผู้นำเสนอ / ผู้ตรวจสอบ / ผู้อนุมัติ + ตำแหน่ง + วันที่ | requester + approval_chain (DOA dynamic) | — | ✓ | 1 ช่องต่อขั้น DOA |
| **ไม่พิมพ์** (ต้นฉบับซ่อนคอลัมน์) | WPP Code · Parent roll · Net Weight · %Loss · Yield · Cost 8 รายการ · Total Cost · +GP10% · Transfer Price 2025 · Transfer Price ปัจจุบัน + THB/unit + Margin | — | | ข้อมูลต้นทุน (DEC G8) |

## 3. กติกาคำนวณ (ใน backend/data — template ไม่มี logic) — ตรงกับ `fpt_calc.py` และ `calcProduct()/calcChannel()` ใน prototype
- Net Weight = GSM × PLY × W/100 × (Length ถ้าเป็นม้วน หรือ L/100 × Sheets) × units/ctn ÷ 1000 · Yield = ROUNDDOWN(1000 × (1 − %Loss) ÷ Net Weight)
- Cost Paper = Parent roll Cost ÷ Yield · Total Cost = Σ Cost 8 รายการ · Total Cost +GP = Total Cost ÷ (1 − target_gp_pct)
- THB/unit = Transfer Price ใหม่ ÷ units/ctn · Margin_2026 = Transfer Price ใหม่ − Total Cost · % = ÷ Transfer Price ใหม่
- MT: Net Ex-vat/Ctn = RSP × (1 − GP) ÷ (1 + vat) × Pack Per Carton · Trade term/DC = Net Ex-vat × % · Net /Ctn = Net Ex-vat − Trade term − DC − ขนส่ง · Licensing = Net/Ctn × % · Net receive = Net/Ctn − Licensing · Margin = Net receive − Transfer Price ใหม่
- Mail: Compensate/pack = RSP In-store − RSP Mail · /Carton = × Pack Per Carton · Net receive = Net receive In-store − Compensate/Carton
- GT: Net Step 1/2 = ราคา − ค่าขนส่ง WPP-WH − WH-Cust. · Net คันรถ = คันรถใหญ่ − ค่าขนส่ง WPP-WH · Margin = Net − Transfer Price ใหม่
- ออนไลน์: Online (Pack) = Per 1 Pc. × Pack Sale = RSP · GP Baht (หลังหัก) = RSP × (1 − GP) · MARKETING Baht = GP Baht × (1 − %) = Total Price · Price (EX-VAT) = Total ÷ (1 + vat) ÷ Pack Sale × Pack size · ขนส่ง WPP-WH = Cost Freight ของสินค้า ÷ Pack Per Carton · สูญเสีย = บรรจุภัณฑ์ × parcel_loss_pct · Net receive = Price − ขนส่ง − บรรจุภัณฑ์ − สูญเสีย − ขนส่งเอกชน − แพลตฟอร์ม · Margin = Net receive − Transfer Price ใหม่ ÷ Pack Per Carton
- Margin % = Margin ÷ Net receive (Net receive ≤ 0 → 0) · ตัวหาร 0 → 0 · เงินจัดรูป `#,##0.00` (0 = "-" · ติดลบ = `(x.xx)`) · % `0.00%`

## 4. กติกาการพิมพ์
- A4 แนวตั้ง · ตารางแบ่งเป็น "แถบ" ตามกลุ่มหัวตารางเดิม (แต่ละแถบขึ้นต้นด้วย No. ให้จับคู่แถวได้ เหมือนต้นฉบับที่ตัดหน้าแนวตั้ง) · แถบไม่ถูกตัดกลาง (`.keep-together`) · หัวตารางซ้ำ · แถวไม่ถูกตัดกลาง
- หน้า 1 = โลโก้ + ชื่อเอกสาร + ตาราง A 5 แถบ (สินค้า ≤ 3 ต่อหน้า · เติมแถวว่างถึง 3) + "มีต่อหน้าถัดไป"
- หน้า 2 = ชื่อเอกสาร (ต่อ) + ตาราง B (แถบสินค้า ≥ 1 แถว · แถบช่องทาง 2 แถบ ≤ 12 แถว เติมแถวว่างถึง 10) + "ขอแสดงความนับถือ" + ลงชื่อ
- สินค้า MT/GT เกิน 3 / ช่องทางเกิน 12 → เพิ่มหน้าตาราง A / B ตาม `page_split` (page_total ตามจริง)
- footer ทุกหน้า: เลขที่ · (ร่าง) · Doc. No. : FM-PRO-02 · Rev.00 : 01/07/2569 · หน้า X/N

## 5. วิธี build ใหม่
```bash
TD=<thai-doc-pdf-generator> python3 make_data.py
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "Feasibility Product (Tissue)" --max-pages 2
python3 $TD/scripts/compare_original.py ../orig/SAMPLE.pdf out/approved.pdf -o out/compare
python3 $TD/scripts/build_html.py form.tpl.html --title "Feasibility Product (Tissue)" --mode replica --profile profile.json -o Feasibility_Product_Tissue_template.html
```

## 6. Checklist ก่อนส่งมอบ
- [x] A4 ทุกสถานะ 2 หน้าเท่ากัน (render_states --max-pages 2 ✅ 5/5)
- [x] ตัวเลขชิดขวา `#,##0.00` / `0.00%` · ไม่มี placeholder หลง
- [x] ลายเซ็นครบสาย + วันที่ · DOA 6 ขั้น = 7 ช่อง 2 แถว (4+3)
- [x] ฟอนต์ ≥ 8pt · ค่าคำนวณจากสูตรตรงตัวอย่างลูกค้า (เช่น Net receive 745.42 / 672.52 / 600.52 · Margin GT 20.00 / (5.00) / 5.00 · ออนไลน์ Net receive 101.67 / 372.96)

## 7. (Replica) ต้นฉบับลูกค้า + ความต่างที่ตั้งใจ
- ต้นฉบับ: `2. FM-PRO-02 Feasibility Product (Tissue).xlsx` ชีต FM-PRO-02 · Doc. No. FM-PRO-02 · Rev.00 : 01/07/2569
- Profile: `profile.json` — token ที่ต่าง: form_fs 8pt · form_lh 1.25 · form_grid_head_bg #D9F5F5 · form_grid_pad 1px · form_grid_row_h 4.4mm · form_logo_h 9mm
- ความต่างจากกระดาษ (ตั้งใจ + เหตุผล):
  1. A4 แนวนอน 3 หน้า (ตัดหน้าแนวตั้งที่คอลัมน์ AO/CA) → A4 แนวตั้ง 2 หน้า โดยวางกลุ่มคอลัมน์เป็นแถบซ้อนกัน (thai-doc ล็อกแนวตั้ง · R10) — แต่ละแถบมีคอลัมน์ No. ให้จับคู่แถว
  2. ตาราง A และ B แยกหน้า (A = หน้า 1 · B = หน้า 2) · ต้นฉบับ B อยู่ใต้ A ในหน้าเดียวกัน
  3. ลงชื่อย้ายเป็นแถวล่างหน้า 2 แบบตารางกรอบ 1 ช่องต่อขั้น DOA (กระดาษ: 3 จุดเส้นใต้ ผู้นำเสนอ/ผู้ตรวจสอบ/ผู้อนุมัติ)
  4. หัวตารางสีเดียว (ต้นฉบับหลายสี: ฟ้า/ส้ม/เขียว/ชมพู/เหลือง และสีช่องชื่อช่องทาง) — profile รองรับสีหัวตารางเดียว
  5. แก้คำสะกด (G5): Magin → Margin · Net recive → Net receive · คำนวน → คำนวณ · Platfrom → Platform · Bath → Baht
  6. ค่าตามสูตรที่แก้ (DEC G3): Margin MT ใช้ Transfer Price ใหม่ · THB/unit ÷ units/ctn (แถว 2 = 3.65 ไม่ใช่ 43.75) · Margin ออนไลน์ไม่ใช่ 100% · ขนส่ง WPP-WH ไม่ #DIV/0!
  7. แถวช่องทางออนไลน์แสดงเลข No. ของสินค้าที่ผูก (ต้นฉบับมีเลขที่แถวแรกของกลุ่มเท่านั้น) · คอลัมน์ Transfer Price ในแถวช่องทาง (ต้นฉบับอ้างผิดเป็น 205) ไม่พิมพ์
- ผล compare_original: score 0.44 (WARN) · region 0:1 · ภาพ `compare_side.png` — ดูภาพวางคู่แล้ว: ถ้อยคำ/ลำดับคอลัมน์แถบ Products–Margin_2026 ตรง 1:1 (หัว 3 ชั้น · W/L · มีผล …) · คะแนนต่ำจากเปลี่ยนแนวกระดาษ (แนวนอน→แนวตั้ง) และนำแถบ MT/GT จากหน้า 2–3 ของต้นฉบับมาซ้อนในหน้า 1 (col profile 0.07)

## 8. (Replica) Data contract + สถานะที่ทดสอบ
- ตาราง contract: `Feasibility_Product_Tissue_data-contract.md`
- parity JS ↔ Python: IDENTICAL 5/5
- สถานะที่ render: ร่าง (สินค้า 2 · ช่องทาง 6 — เติมแถวว่าง 3/10) · อนุมัติแล้ว (สินค้า 3 · ออนไลน์ 1 · ช่องทาง 10 ตามตัวอย่างลูกค้า) · ไม่อนุมัติ (ผู้ตรวจสอบไม่ผ่าน) · ยาว 17 แถว (สินค้า 3 + ออนไลน์ 2 + ช่องทาง 12) · DOA 6 ขั้น (7 ช่อง 4+3) → ทุกสถานะ 2 หน้า

## 9. (Replica) print_config
```json
{
  "doc_type": "FPT",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-02",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "paper_note": "ต้นฉบับ xlsx เป็น A4 แนวนอน 3 หน้า (ตาราง A กว้าง ~70 คอลัมน์ที่พิมพ์ · ตัดหน้าแนวตั้งที่ AO/CA) · ระบบล็อก A4 แนวตั้ง → ออกแบบ 2 หน้าตาม thai-doc R10 โดยแบ่งคอลัมน์เป็นแถบซ้อนกันตามกลุ่มหัวตารางเดิม: หน้า 1 = ตาราง A (Products/Specification/Transfer Price · MT Normal · MT In-store · MT Mail · General Trade) · หน้า 2 = ตาราง B (Products/Specification/Transfer Price · ช่องทางออนไลน์ 2 แถบ) + ขอแสดงความนับถือ + ลงชื่อ · คอลัมน์ต้นทุนที่ต้นฉบับซ่อนตอนพิมพ์ไม่พิมพ์",
  "pages": 2,
  "page_split": { "mt_rows_per_page": 3, "channel_rows_per_page": 12, "signs_on": "last_page", "more_rows": "สินค้า MT/GT เกิน 3 → เพิ่มหน้าตาราง A ทีละ 3 สินค้า (หน้าละ 5 แถบคอลัมน์) · ช่องทางออนไลน์เกิน 12 → เพิ่มหน้าตาราง B ทีละ 12 แถว (page_total ตามจริง)" },
  "min_rows": { "products_mt": 3, "products_online": 1, "channels": 10 },
  "dense_when_rows_over": 0,
  "header_source": "organization_snapshot_at_numbering",
  "hidden_on_print": ["wpp_code", "parent_roll_grade", "parent_roll_cost", "net_weight_kg", "loss_pct", "yield_ctn_per_ton", "cost_*", "total_cost", "total_cost_gp", "tp_prev", "tp_current", "tp_current_per_unit", "margin_current", "margin_current_pct", "tp_per_sale_unit"],
  "sign_boxes": [
    { "box": "requester", "label": "ผู้นำเสนอ", "show_date": true },
    { "box": "doa_step:*", "label": "from_doa_step", "show_decision": true, "show_date": true }
  ],
  "decision_words": {
    "default": { "approve": "อนุมัติ", "reject": "ไม่อนุมัติ" },
    "by_role": { "role-line-manager": { "approve": "ตรวจสอบแล้ว", "reject": "ไม่ผ่านการตรวจสอบ" } }
  },
  "config_reads": {
    "vat_rate": "TaxConfig.vat_rate (ค่าเริ่ม 0.07 → ÷1.07)",
    "target_gp_pct": "FeasibilityConfig.target_gp_pct (ค่าเริ่ม 0.10 → Total Cost +GP10% · ไม่พิมพ์)",
    "parcel_loss_pct": "FeasibilityConfig.parcel_loss_pct (ค่าเริ่ม 0.03 → หัวคอลัมน์ สูญเสีย 3%)",
    "online_channels": "FeasibilityConfig.online_channels (Shopee · Lazada · Tiktok · Makro pro · Platform)",
    "gt_price_steps": "FeasibilityConfig.gt_price_steps (Step 1 1-4 Ctn. · Step 2 5 Ctn. Up · คันรถ)"
  },
  "number_format": { "money": "#,##0.00 · 0 = \"-\" · ติดลบ = (x.xx)", "percent": "0.00% · ติดลบ -x.xx%", "spec": "GSM/W/L ทศนิยม 1 · Length ทศนิยม 2 · 0 = \"-\"" },
  "footer_left": "เลขที่ {doc.no} · (ร่าง) · เอกสารนี้จัดทำโดยระบบ CUBE NATIVE",
  "footer_right": "Doc. No. : {form_code} · {revision} · หน้า {page_no}/{page_total}",
  "sign_layout": {
    "source": "approval_chain snapshot (ผู้นำเสนอ + จำนวนขั้นตามที่ตั้งใน DOA)",
    "max_per_row": 4,
    "split": "even",
    "dense_when_steps_over": 4,
    "keep_together": true
  }
}

```
