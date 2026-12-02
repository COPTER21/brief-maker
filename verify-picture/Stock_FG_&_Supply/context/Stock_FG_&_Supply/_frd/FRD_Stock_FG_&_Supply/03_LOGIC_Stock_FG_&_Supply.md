# 03_LOGIC — F-TMP-010
> ค่าคงที่บนกระดาษ (เกณฑ์ Cover · จำนวนเดือน Requirement · เดือนที่แสดง · ช่วงแผนน้ำตาล · อัตรา BOM · กก.ต่อกระสอบ) อ่านจาก StockSupplyConfig / ProductBOM / Product เท่านั้น — ห้าม hardcode (DEC-04) · ระดับเตือน/บล็อกอ่านจาก Admin Panel

## §3.1 Functions (Scope-Local · ค่าคงที่อ่านจาก config)
### F-TMP-010-FN-01: validateComputeAndSnapshot
- Input `{updated_on, lines[], sugar[]}` → errors VR-01..03 (05 §5.4): required · `NEGATIVE_QTY` (ตัวเลขใด < 0) · `NOT_A_NUMBER` (ข้อความ · DEC-15) · `DUP_PRODUCT` (product_id + pack_size ซ้ำในตารางสินค้า · item_code ซ้ำในตารางน้ำตาล)
- อ่าน config: `cover_threshold_months` · `req_window_months` · `req_months` · `plan_windows` · `sack_weight_kg` ณ วันที่บันทึก → เก็บ `config_snapshot`
- ต่อแถวสินค้า/วัสดุ: snapshot category · pack_type · item_type · item_code · item_name · pack_size จาก Product (BR-10) · ค่าว่าง = null (ไม่แปลงเป็น 0 · DEC-15)
- `req_total` = Σ req_m1..req_mN (N = config.req_window_months) · `stock_total` = stock_wh01 + stock_wpp_rp (null นับเป็น 0 ในผลรวม · BR-01)
- `cover_months` = stock_total ÷ (req_total ÷ config.req_window_months) — เป็น 0 เมื่อ req_total ว่าง/0 (BR-02) · แสดงตามค่าคำนวณ ไม่ตัดค่าผิดปกติ (DEC-19)
- `repeat_order` = cover_months < config.cover_threshold_months → "สั่งผลิต" เมื่อ repeat_kind = main (สินค้าหลัก) · "สั่งซื้อ" เมื่อ repeat_kind = material (ถุง/หีบ/ฟิล์ม/กล่อง/วัสดุ) · ไม่งั้น "-" (repeat_kind เป็นชนิดแถวจาก Product ไม่ใช่คอลัมน์ Type) (BR-03 · DEC-16) · ระดับสัญลักษณ์ 3 ระดับตาม config (BR-04)
- Requirement แถววัสดุ: ผู้ใช้กรอกได้ทุกแถว · ProductBOM.ratio ใช้เสนอค่าตั้งต้น (BR-05 · OQ-05)
- ต่อแถวน้ำตาล: `req_sack_total` = Σ (req_total ของแถวสินค้าที่ item_code ตรงรหัสน้ำตาลนั้น) ÷ sack_weight_kg ของ Product · แยกรายเดือนตาม req_m1..mN · stock_total/cover_months/repeat_order ตามสูตรเดียวกับตารางบน (คำ "สั่งซื้อ") · `total_sack` = stock_total + pending_in · `remain_1` = total_sack − plan_1_6 · `carry_over` = remain_1 · `remain_2` = carry_over − plan_8_13 · `buy_qty` = MAX(plan_8_13 − carry_over, 0) (BR-06) · ชื่อช่วงแผนมาจาก config.plan_windows
- warnings (ไม่บล็อก): LOW_COVER ต่อแถว (repeat_order ≠ "-") · NEGATIVE_REMAIN ต่อแถวน้ำตาล (remain_2 < 0 · EC-10)
- ระบบหา Stock ตาม item_code ของแถวตัวเอง (DEC-18) · ไม่พบ = null ไม่ใช่ #N/A (DEC-15)
### F-TMP-010-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-11): ตรวจ F-DOCCFG status ของ doc_type SFG (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('SFG', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-010-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-010` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้นแรก · ล้าง returned_*
- TODO: DOA engine — ฟิลด์ approver_role · approved_by · approval_chain · doa_ref เขียนโดย DOA engine กลางเมื่อ wire (wire_status: pending)
### F-TMP-010-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'SFG',id,'approved_final')` · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-010-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-09)
### F-TMP-010-FN-06: cancelReport
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 sfg_cancelled (ถ้าเดิม pending)
### F-TMP-010-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · rev · updated_on (dd/MM/yy) · month_1..month_N (จาก config.req_months) · pages[] — แบ่งแถวตาม print_config.page_split: หน้าแรก ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · เมื่อหน้าสุดท้ายมีแถวมากกว่าเกณฑ์ ตารางน้ำตาล + ลงชื่อขึ้นหน้าใหม่ · แต่ละหน้า {page_no, page_total, is_first, is_last, has_lines, lines[]} · lines[] = item_code · item_name · pack_size · req_m{n} · req_total · stock_wh01 · stock_wpp_rp · stock_total · cover · repeat_order · order_qty (string จัดรูป #,##0 แล้ว · ว่าง = "") · sugar[] ตามคอลัมน์ตารางแผน · sign_rows[] = ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.dense เมื่อรายการ > dense_when_rows_over · layout.sign_dense เมื่อขั้น DOA > sign_layout.dense_when_steps_over) → render logic-less (parity กับ tpl_render.js) · คอลัมน์ CTR/Sub-CTR/Type/AVG.Sale/Status/วันส่งมอบ ไม่พิมพ์ (ตามต้นฉบับ)
### F-TMP-010-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **sfg_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `sfg.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-010-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · has_reorder = มีแถวที่ repeat_order ≠ "-" · ไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 สินค้า/วัสดุ (Requirement + Stock + Cover + Repeat Order + QTY)
### F-TMP-010-FN-10: readConfig
- อ่าน StockSupplyConfig (cover_threshold_months · req_window_months · req_months · plan_windows) + ProductBOM.ratio + Product.sack_weight_kg ให้ FE และ FN-01/07 — แหล่งเดียวของค่าคงที่ทั้งหมด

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
