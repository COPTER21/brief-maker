# PRINT SPEC — Master Plan - Product Development (Year) (MPD)

> เอกสารประกอบสำหรับ Dev — คู่กับ FRD/Brief ของ F-TMP-001 · **โหมด Replica** (แบบฟอร์มลูกค้า FM-PRO-01)
> ไฟล์คู่: `MPD_template.html` (master, fonts ฝัง) · `form.tpl.html` · `*.data.json` 5 สถานะ · `out/<state>.html`
> **[NO-BROWSER]** เครื่องที่ทำไม่มี browser → ยังไม่ได้ render PDF / `_states_sheet.png` / compare_original — ต้องรันรอบเต็มบนเครื่องที่มี browser

## 1. สรุป
- **ประเภทเอกสาร:** Master Plan - Product Development (Year) — แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี (Gantt)
- **ขนาด:** A4 แนวตั้ง (210×297mm) ขอบ 14mm · **ออกแบบ 2 หน้า (R10)** — ต้นฉบับ Excel A4 แนวนอน fit-to-width 3 หน้า
- **ฟอนต์:** Sarabun 8pt (ขั้นต่ำ R10 — ห้ามต่ำกว่านี้) · หมึกเดียวตาม profile

## 2. Field Mapping
| ช่องในเอกสาร | Source (entity.field) | Format | บังคับ | หมายเหตุ |
|---|---|---|---|---|
| หัวเรื่อง + ปี | `plan.year` | YYYY (ค.ศ. ตามต้นฉบับ) | ✓ | "MASTER PLAN - PRODUCT DEVELOPMENT 2026" |
| หัวคอลัมน์ปี/เดือน | computed จาก `plan.timeline_start` + `PlanConfig.timeline_weeks` (57) | Jan…Dec | ✓ | ต้นฉบับเป็นสัปดาห์ (WK 1-Dec-25 +7) → แบบพิมพ์รวมเป็นเดือน |
| ลำดับ | `products[].seq` | 1..N | ✓ | ระบบรันให้ |
| Brand / Category | `products[].brand` / `category` | ข้อความ | ✓ | |
| Product Name (EN + ไทย) | `products[].product_name_en` / `product_name_th` | ข้อความ 2 บรรทัด | ✓ / – | |
| Type / ปีเป้าหมาย / Channel | `products[].product_type` / `target_year` / `channel` | ข้อความ | ✓ | |
| Main Responsible | `products[].main_responsible` → Employee.full_name | ข้อความ | – | PDPA — ชื่อพนักงานในระบบ |
| Process (+[ป้าย]) | `products[].steps[].process` / `milestone_label` | ข้อความ | ✓ | |
| ช่องเดือน ■ | computed จาก `steps[].week_from..week_to` | ■ / ว่าง | – | เดือนที่มีสัปดาห์ในช่วง |
| ตารางงบประมาณ | `products[].budget[]` item · account_code · budget_code · amount | `#,##0.00` | ✓ | หน้า 2 |
| Back up Plan / หมายเหตุ | `products[].backup_plan` (แยกบรรทัด) · `timeline_note` | ข้อความ | ✓ ก่อนส่ง | หน้า 2 |
| ช่องลงชื่อ | `sign_rows[].signs[]` (ผู้จัดทำแผน + 1 ช่อง/ขั้น DOA) | — | ✓ | ค่าเริ่ม: กรรมการผู้จัดการ (role-ceo) |

## 3. กติกาคำนวณ
- `week_start[n] = timeline_start + 7×(n−1)` · n = 1..PlanConfig.timeline_weeks
- `month_mark[m] = "■"` ถ้ามีสัปดาห์ใดของขั้นตอนตกในเดือน m
- จำนวนเงิน `#,##0.00` (ไม่มียอดรวมบนกระดาษ → ไม่เพิ่ม · G5)

## 4. กติกาการพิมพ์ (R10)
- หน้า 1 = หัว + ตาราง Gantt (หัวตารางซ้ำ · แถวไม่ตัดกลาง · "มีต่อหน้าถัดไป") · หน้า 2 = งบประมาณ + Back up Plan + "ขอแสดงความนับถือ" + บล็อกลงชื่อทั้งก้อน
- `.page-break` ตั้งใจก่อนหน้า 2 · footer ทุกหน้า: ชื่อเอกสาร · เลขที่ · (ร่าง) · Doc. No. · Rev. · "หน้า n/2"
- dense เมื่อแถว Process > 36 · ขั้น DOA > 4 = ช่องลงชื่อ dense
- แผนจริงที่มี > ~45 แถว Process จะต่อหน้าเองด้วยหัวตารางซ้ำ (G4 ไม่จำกัดแถว) → จำนวนหน้ามากกว่า 2 ได้ — ทุกสถานะทดสอบออกแบบ 2 หน้า

## 5. วิธี build ใหม่
```bash
python3 $TD/scripts/parity_check.py form.tpl.html *.data.json
python3 $TD/scripts/render_states.py form.tpl.html *.data.json -o out --mode replica --profile profile.json --title "Master Plan - Product Development (Year)" --max-pages 2
python3 $TD/scripts/compare_original.py ../orig/SAMPLE.pdf out/approved.pdf -o compare --region 0:0.9
```

## 6. Checklist ก่อนส่งมอบ
- [x] parity JS ↔ Python IDENTICAL 5/5
- [x] ไม่มี {{…}} หลง (render_doc ทุกสถานะ)
- [ ] จำนวนหน้า = 2 ทุกสถานะ — **[NO-BROWSER] ยังไม่ได้วัด**
- [ ] compare_original — **[NO-BROWSER] ยังไม่ได้รัน**

## 7. (Replica) ต้นฉบับ + ความต่างที่ตั้งใจ
- ต้นฉบับ: `1. FM-PRO-01 Master Plan - Product Development (Year).xlsx` · Doc No. FM-PRO-01 · Rev.00 : 01/07/2569
- Profile token ที่ต่าง: form_fs 8pt · form_lh 1.3 · title 12pt · โลโก้ซ้าย 9mm · grid row 4.8/4.4mm · pad 2px
- ความต่าง (ตั้งใจ):
  1. A4 แนวนอน 3 หน้า → A4 แนวตั้ง 2 หน้า (engine ล็อก portrait · R10)
  2. Timeline รายสัปดาห์ 57 คอลัมน์ → รายเดือน 13 คอลัมน์ (■) — สัปดาห์ละเอียดอยู่ในหน้าจอ (Gantt) · ป้าย MT/GT/วันที่ ย้ายมาต่อท้ายชื่อ Process เป็น [ป้าย]
  3. แถวงบประมาณที่ต้นฉบับใส่ปนในคอลัมน์ Type/Channel/Main Responsible → ตารางงบประมาณแยกหน้า 2
  4. Back up Plan ที่ต้นฉบับ merge คร่อมแถบเวลา → ตาราง Back up Plan หน้า 2
  5. ลายเซ็น 2 จุด → แถวล่างตาม DOA (ผู้จัดทำแผน + ขั้น DOA) ข้อความ "ส่งในระบบ/พิจารณาในระบบ"
- compare_original: **[NO-BROWSER] ข้าม** (ต้องมี PDF ของเรา) — คาดว่า WARN (โครงแนวนอน→แนวตั้ง) ต้องให้คนดูภาพวางคู่

## 8. (Replica) Data contract + สถานะ
- contract: `MPD_data-contract.md`
- parity: IDENTICAL 5/5
- สถานะ: ร่าง (2 ผลิตภัณฑ์ 18 แถว) · อนุมัติแล้ว (4 ผลิตภัณฑ์ 33 แถว) · ไม่อนุมัติ (3 ผลิตภัณฑ์) · ยาว (5 ผลิตภัณฑ์ 38 แถว + งบ 12 บรรทัด · dense) · DOA 6 ขั้น (7 ช่อง 4+3) → ออกแบบ 2 หน้า

## 9. (Replica) print_config
```json
{
  "doc_type": "MPD",
  "mode": "replica",
  "template_ref": "form.tpl.html",
  "template_version": "v1",
  "profile_ref": "profile.json",
  "form_code": "FM-PRO-01",
  "revision": "Rev.00 : 01/07/2569",
  "paper": "A4-portrait",
  "pages": 2,
  "page_break": "ก่อนตารางงบประมาณ (หน้า 2 = งบประมาณ + Back up Plan + บล็อกลงชื่อทั้งก้อน)",
  "original_paper": "A4-landscape · Excel fit-to-width 3 หน้า · หัวตารางแถว 1–3 ซ้ำทุกหน้า",
  "min_rows": 0,
  "dense_when_rows_over": 36,
  "timeline": { "granularity_print": "month", "granularity_screen": "week", "weeks_from_config": "PlanConfig.timeline_weeks", "default_weeks": 57 },
  "header_source": "organization_snapshot_at_numbering",
  "sign_boxes": [
    { "box": "requester", "label": "ผู้จัดทำแผน", "show_date": true },
    { "box": "doa_step:*", "label": "from_doa_role", "show_decision": true, "show_date": true }
  ],
  "decision_words": {
    "default": { "approve": "อนุมัติ", "reject": "ไม่อนุมัติ" },
    "by_role": {}
  },
  "config_reads": { "timeline.weeks": "PlanConfig.timeline_weeks" },
  "footer_left": "Master Plan - Product Development (Year) · เลขที่ {doc.no} · (ร่าง) · เอกสารนี้จัดทำโดยระบบ CUBE NATIVE",
  "footer_right": "Doc. No. : {form_code} · {revision} · หน้า n/2",
  "sign_layout": {
    "source": "approval_chain snapshot (ผู้ขอ + จำนวนขั้นตามที่ตั้งใน DOA)",
    "max_per_row": 4,
    "split": "even",
    "dense_when_steps_over": 4,
    "keep_together": true
  }
}
```
