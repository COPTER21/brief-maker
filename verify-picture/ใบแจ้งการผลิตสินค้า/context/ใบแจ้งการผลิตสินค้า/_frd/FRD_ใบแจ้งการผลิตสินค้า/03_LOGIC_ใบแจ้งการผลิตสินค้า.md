# 03_LOGIC — F-TMP-004
> ค่าคงที่บนกระดาษ (ช่วงเฉลี่ย · ระยะความต้องการ · ผู้ผลิต) อ่านจาก ProductionNoticeConfig (config) เท่านั้น — ห้าม hardcode (DEC-04) · ระดับเตือน/บล็อกอ่านจาก Admin Panel

## §3.1 Functions (Scope-Local · ค่าคงที่อ่านจาก config)
### F-TMP-004-FN-01: validateComputeAndSnapshot
- Input `{addressee_id, req_start_month, avg_period_from, avg_period_to, stock_as_of, items[]}` → errors VR-01..03 (จำนวนเดือนตาม config · 05 §5.4): required · `PERIOD_RANGE` (from > to) · `NEGATIVE_QTY` (req_m1..req_m3/stock_qty < 0 · DEC-17) · `DUP_PRODUCT` (product_id ซ้ำในใบ)
- อ่าน config: `avg_windows` · `horizon_months` · `default_producer` (ProductionNoticeConfig ณ วันที่บันทึก)
- ต่อรายการ: snapshot product_code · product_name · pack_size · pack_qty จาก Product (BR-08) · `avg_pNm` = ยอดขายจริงรวม N เดือนก่อน req_start_month ÷ N สำหรับทุก N ใน config.avg_windows (FN-10 · snapshot · BR-03) · `req_total = req_m1 + req_m2 + req_m3` (BR-01) · `order_qty = max(req_m1 − coalesce(stock_qty,0), 0)` (BR-02 · DEC-13)
- หัว: `revision_no` = จำนวนใบ req_start_month เดียวกันที่ status ≠ cancelled (ไม่นับตัวเอง · BR-06) · `subject` = "Product Requirement as of \"{MMM'YYYY ของเดือนเริ่ม} - {MMM'YYYY ของเดือนสุดท้ายตาม config.horizon_months}\" REV.{revision_no 2 หลัก}" (BR-07)
- warnings (ไม่บล็อก): DUP_RANGE (มีใบช่วงเดียวกันที่ไม่ยกเลิก + เลขที่ใบเดิม) · STOCK_EMPTY ต่อแถว (DEC-15)
### F-TMP-004-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type PDR (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('PDR', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/หน่วยงาน + ผู้รับ + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-004-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-004` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้นแรก · ล้าง returned_*
### F-TMP-004-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'PDR',id,'approved_final')` + FN-08 pdr_issued_to_addressee · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-004-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-004-FN-06: cancelNotice
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 pdr_cancelled (ถ้าเดิม pending) · ใบที่ยกเลิกไม่นับใน revision_no ของช่วง
### F-TMP-004-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · avg_period (MMM'YYYY - MMM'YYYY) · addressee ("คุณ"+ชื่อ) · requester · subject · month_1..month_n (MMM จากเดือนเริ่ม ตาม config.horizon_months) · stock_as_of (dd/MM) · producer_code (config.default_producer) · pages[] — แบ่งแถวตาม print_config.page_split: หน้าแรก ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · เติมแถวว่างถึง min_rows · ลงชื่ออยู่หน้าสุดท้ายเสมอ (มีอย่างน้อย 2 หน้า · R10) · แต่ละหน้า {page_no, page_total, is_first, is_last, has_lines, lines[]} · lines[] = item_code · item_name · pack_size · pack_qty · avg_p12m · avg_p9m · avg_p6m · avg_p3m · req_m1 · req_m2 · req_m3 · req_total · stock_qty · order_qty · remarks (string จัดรูป #,##0 แล้ว) · sign_rows[] = ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.dense เมื่อรายการ > min_rows · layout.sign_dense เมื่อขั้น DOA > sign_layout.dense_when_steps_over) → render logic-less (parity กับ tpl_render.js)
### F-TMP-004-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **pdr_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · **pdr_issued_to_addressee** (→ approved → ผู้รับในช่อง "เรียน" · payload doc_no/subject/order_total/item_count) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `pdr.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-004-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) ∨ (status=approved ∧ addressee = ฉัน) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 สินค้า
### F-TMP-004-FN-10: productStats
- อ่าน Product (pack_size · pack_qty) + Sales history ยอดขายจริงรายเดือนของสินค้า → ค่าเฉลี่ยต่อเดือนสำหรับทุกช่วงใน config.avg_windows นับย้อนจากเดือนก่อน req_start_month · ไม่มียอด = 0 (สินค้าใหม่ · ไม่เตือน DEC-17)

## §3.2 Engines (EXISTING — เรียกใช้ · ไม่มี config ใหม่)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace (ไม่มี config)
| API | FN |
|---|---|
| 01,02,10 | FN-09 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-07 +FN-08) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
| 12 | FN-10 |
ทุก FN มี API ผูก ✓
