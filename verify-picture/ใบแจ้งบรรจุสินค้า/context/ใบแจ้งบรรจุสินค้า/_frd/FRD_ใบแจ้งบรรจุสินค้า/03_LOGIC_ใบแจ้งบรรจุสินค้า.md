# 03_LOGIC — F-TMP-003
> ไม่มีค่าคงที่ธุรกิจบนกระดาษ · ระดับเตือน/บล็อกอ่านจาก config (DEC-04) · ทุกค่าคำนวณทำฝั่ง server (client แสดงผลเท่านั้น)

## §3.1 Functions (Scope-Local)
### F-TMP-003-FN-01: validateAndSnapshot
- Input `{req_month_1, to_employee_id, item_category_id, stock_as_of, lines[]}` → errors VR-01..05 (05 §5.4) · จำนวนต้องเป็นจำนวนเต็ม ≥ 0 (BR-04 บล็อก) · product ต้องอยู่ใน item_category_id ที่เลือก (BR-07) · snapshot `product_code` · `item_name` · `pack_size` จาก Product · `to_name_snapshot`/`to_position_snapshot` จาก Employee ณ บันทึก · warnings: DUP_ITEM (product ซ้ำในใบ — BR-05 · DEC-16) · NO_QTY ต่อแถว (qty_m1+2+3 = 0 — BR-06 · DEC-17) — ไม่บล็อก
### F-TMP-003-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type PKR (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('PKR', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · revision_no = 0 · ห้าม format/+1 เอง
### F-TMP-003-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-003` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้น 1 · ล้าง returned_*
### F-TMP-003-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'PKR',id,'approved_final')` + FN-08 pkr_issued · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-003-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · **revision_no += 1** (เรื่อง REV.nn เปลี่ยนตาม — BR-09) · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-003-FN-06: cancelRequirement
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 pkr_cancelled (ถ้าเดิม pending)
### F-TMP-003-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · requirement_year · period_label · doc_date · to_person · from_person · subject · product_group · stock_as_of (dd/mm/yy พ.ศ.) · req_month_1..3 (MM/YY พ.ศ.) · pages[] — แบ่งแถวตาม print_config.page_split: หน้า 1 ≤ page1_max_rows (24) · หน้าถัดไป ≤ next_max_rows (24) · เติมแถวว่างถึง min_rows (37) · ลงชื่ออยู่หน้าสุดท้ายเสมอ (มีอย่างน้อย 2 หน้า · R10) · แต่ละหน้า {page_no, page_total, is_first, is_last, has_lines, lines[]} · lines[] = status · item_code · item_name · pack_size · stock_qty · qty_m1 · qty_m2 · qty_m3 · qty_total · rev · remarks (string จัดรูป #,##0 แล้ว) · sign_rows[] = ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row (4) เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.dense เมื่อรายการ > min_rows · layout.sign_dense เมื่อขั้น DOA > 4) → render logic-less (parity กับ tpl_render.js)
### F-TMP-003-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **pkr_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · **pkr_issued** (pending→approved ขั้นสุดท้าย → to_employee_id ผู้รับช่อง "เรียน") · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `pkr.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-003-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 รายการสินค้า (เลขที่ · Period · ผู้จัดทำ · เรียน · กลุ่ม · สถานะ · 11 คอลัมน์รายการ)
### F-TMP-003-FN-10: computeDerived
- req_month_2 = req_month_1 + 1 เดือน · req_month_3 = req_month_1 + 2 เดือน (ข้ามปีได้) · requirement_year = ปี พ.ศ. ของ req_month_1 · period_label = "MM/YYYY - MM/YYYY" (พ.ศ.) · subject = `Product Requirement as of "{period_label}"    REV.{revision_no:00}` (DEC-14) · qty_total ต่อแถว = qty_m1 + qty_m2 + qty_m3 (ว่าง = 0 · BR-01) — คำนวณใหม่ทุกครั้งที่บันทึก/คืนค่า ไม่รับค่าจาก client

## §3.2 Engines (EXISTING — เรียกใช้)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace
| API | FN |
|---|---|
| 01,02,10 | FN-09 |
| 03 | FN-01, FN-02, FN-10 |
| 04 | FN-01, FN-10 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-07/FN-08) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
ทุก FN มี API ผูก ✓
