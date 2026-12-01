# 03_LOGIC — F-TMP-009
> ค่าคงที่บนกระดาษ (ช่วงเฉลี่ยย้อนหลัง · เกณฑ์สี %Dif · จำนวนเดือนในตัวพิมพ์ · รายการพื้นที่) อ่านจาก SalesProductionReportConfig เท่านั้น — ห้าม hardcode (DEC-04) · ระดับเตือน/บล็อกอ่านจาก Admin Panel

## §3.1 Functions (Scope-Local · ค่าคงที่อ่านจาก config)
### F-TMP-009-FN-01: validateComputeAndSnapshot
- Input `{plan_year, area_code, period_from, period_to, updated_on, show_from_month, cutoff_month, lines[]}` → errors VR-01..03 (05 §5.4): required · `PERIOD_RANGE` (from > to · DEC-12) · `NEGATIVE_QTY` (ตัวเลขใด < 0) · `NOT_A_NUMBER` (ข้อความ · DEC-16) · `DUP_PRODUCT` (product_id ซ้ำในรายงาน) · `area_code` ต้องอยู่ใน config.areas · `show_from_month` + (config.print_months − 1) ต้องไม่เกินสิ้นปีแผน
- อ่าน config: `avg_windows` · `dif_thresholds` · `print_months` ณ วันที่บันทึก → เก็บ `config_snapshot`
- ต่อแถว: snapshot category · lifecycle_status · product_code · product_name · pack_size จาก Product (BR-10) · ค่าว่าง = null (ไม่แปลงเป็น 0 · DEC-16)
- `pct_dif_m{n}` = actual_m{n} ÷ req_m{n} — null เมื่อ actual ว่าง หรือ req ว่าง/0 (BR-01 · DEC-17) · ระดับสี = ตัวแรกที่ |pct_dif − 100%| เกิน dif_thresholds (เรียงจากมากไปน้อย · BR-02) เฉพาะเมื่อมี actual
- `avg_p{N}m` สำหรับทุก N ใน config.avg_windows = Σ ของ N เดือนล่าสุดนับถึง cutoff_month บนชุดต่อเนื่อง actual_prev_m1..12 + actual_m1..12 ÷ N · ช่องว่างนับ 0 (BR-03 · DEC-13) · snapshot ลง line
- `total_prev` = Σ actual_prev_m1..12 · `total_req_<ปี>` = Σ req_m1..12 · `total_actual_<ปี>` = Σ actual_m1..12 · `total_pct` = total_actual ÷ total_req (null เมื่อ total_req = 0 หรือว่าง · BR-04)
- warnings (ไม่บล็อก): DUP_REPORT (มีรายงาน area_code + plan_year + show_from_month เดียวกันที่ status ≠ cancelled · บอกเลขที่ใบเดิม · BR-08) · ACTUAL_NO_REQ ต่อแถว (มี actual แต่ req ว่าง/0 · EC-01)
### F-TMP-009-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type SPM (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('SPM', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-009-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-009` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้นแรก · ล้าง returned_*
- TODO: DOA engine — ฟิลด์ approver_role · approved_by · approval_chain · doa_ref เขียนโดย DOA engine กลางเมื่อ wire (wire_status: pending)
### F-TMP-009-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'SPM',id,'approved_final')` · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-009-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-009-FN-06: cancelReport
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 spm_cancelled (ถ้าเดิม pending) · รายงานที่ยกเลิกไม่นับเป็นรายงานซ้ำ (EC-13)
### F-TMP-009-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code} · plan_year · period (MMM YYYY - MMM YYYY) · area · updated_on (dd/MM/yyyy) · month_1..month_n (MMM-yy จาก show_from_month ตาม config.print_months) · pages[] — แบ่งแถวตาม print_config.page_split: หน้าแรก ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · ลงชื่ออยู่หน้าสุดท้ายเสมอ · แต่ละหน้า {page_no, page_total, is_first, is_last, has_lines, lines[]} · lines[] = ctr · status · item_code · item_name · pack_size · m{n}_req · m1_prod (เดือนแรกเท่านั้น · DEC-14) · m{n}_act · m{n}_dif · m{n}_cls (string จัดรูป #,##0 แล้ว · ว่าง = "") · sign_rows[] = ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.dense เมื่อรายการ > dense_when_rows_over · layout.sign_dense เมื่อขั้น DOA > sign_layout.dense_when_steps_over) → render logic-less (parity กับ tpl_render.js) · คอลัมน์ Avg./ปีก่อน/เดือน 4–12 ไม่พิมพ์ (ตามต้นฉบับ) · ไม่พิมพ์เลขช่วยคำนวณ (DEC-13)
### F-TMP-009-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **spm_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `spm.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-009-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 สินค้า (เดือนที่แสดง + TOTAL + Avg.)
### F-TMP-009-FN-10: readConfig
- อ่าน SalesProductionReportConfig (avg_windows · dif_thresholds · print_months · areas) ให้ FE และ FN-01/07 — แหล่งเดียวของค่าคงที่ทั้งหมด

## §3.2 Engines (EXISTING — เรียกใช้ · ไม่มี config ใหม่)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace (ไม่มี config ใหม่)
| API | FN |
|---|---|
| 01,02,10 | FN-09 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-07) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
| 12 | FN-10 |
ทุก FN มี API ผูก ✓ (FN-08 ถูกเรียกจาก FN-06)
