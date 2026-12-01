# 03_LOGIC — F-TMP-011
> ค่าคงที่ธุรกิจบนกระดาษ (SLA วันทำการ) อ่านจาก ProblemNoticePolicy · ระดับเตือน/บล็อกอ่านจาก config (DEC-04)

## §3.1 Functions (Scope-Local · อ่านค่าจาก Policy)
### F-TMP-011-FN-01: validateAndSnapshot
- Input `{found_date, reporter_name, reporter_address, reporter_phone, product_id, packing, mfg_date, exp_date, problem_detail, attachments_kind[]}` → errors VR-01..03 (05 §5.4) · attachments_kind: "none" เลือกเดี่ยว (BR-01) · snapshot `product_name` · `product_code` · `packing` จาก master ณ บันทึก (BR-05) · warnings: FOUND_AFTER_DOC_DATE (BR-02 · DEC-14) · EXP_BEFORE_MFG (BR-03 · DEC-15) — ไม่บล็อก
### F-TMP-011-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type PPN (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('PPN', company_ctx)` → snapshot ผู้รับแจ้ง/ตำแหน่ง/แผนก + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-011-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-011` → steps (ไม่มีวงเงิน) · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้รับแจ้ง → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้รับแจ้ง → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้นแรก · ล้าง returned_*
### F-TMP-011-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-08 render + `ENG-DOC-STORE.store(pdf,'PPN',id,'approved_final')` + `approved_at` (จุดเริ่มนับ SLA ของ BR-04) + FN-09 `ppn_awaiting_production` · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-011-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-011-FN-06: cancelNotice
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-09 ppn_cancelled (ถ้าเดิม pending)
### F-TMP-011-FN-07: recordAnalysis
- เฉพาะ status=approved และผู้ใช้อยู่แผนกฝ่ายผลิต (OQ-05) · input `{cause, corrective_action, due_date}` required · ความยาวไม่เกิน print_config.text_areas · ระบบใส่ `analyst_id` + snapshot ชื่อ/ตำแหน่ง + `analyst_date` จากผู้กรอก (ไม่รับจาก client · DEC-17) · warnings: DUE_AFTER_SLA = due_date เกิน (approved_at + ProblemNoticePolicy.sla_working_days วันทำการ) · DUE_BEFORE_DOC_DATE — ไม่บล็อก · บันทึกครั้งแรก audit "บันทึกผลวิเคราะห์ (ข้อ 5)" + FN-09 ppn_analysis_completed · แก้ภายหลัง audit "แก้ไขผลวิเคราะห์ (ข้อ 5)" (ไม่ยิง event ซ้ำ) · ไม่เปลี่ยนสถานะอนุมัติ ไม่เพิ่มขั้น DOA
### F-TMP-011-FN-08: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · doc_date · receiver{name,position,dept} · found_date · reporter{name,address,phone} · product{name,code,packing,mfg_date,exp_date} · problem_lines[] · attach{sample_box,photo_box,none_box} · cause_lines[] · action_lines[] · due_date · analyst{name,position,date} · sla_days (อ่านจาก ProblemNoticePolicy) · images[] (พิมพ์ ≤ print_config.images.max_print) · page_total = 2 · sign_rows[] · layout.sign_dense) · ข้อความยาวตัดบรรทัดฝั่ง backend ตาม print_config.text_areas.wrap แล้วเติมแถวว่างถึง min_lines · ข้อ 5 ว่างจนกว่า FN-07 · sign_rows = ผู้รับแจ้ง + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · ตำแหน่งผู้อนุมัติอยู่ใต้ช่องเสมอ · ลงชื่ออยู่หน้า 1 ไม่ถูกตัดข้ามหน้า (R10) → render logic-less (parity กับ tpl_render.js)
### F-TMP-011-FN-09: emitEvents
- `ENG-NOTIFY.emit`: **ppn_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · **ppn_awaiting_production** (pending→approved → department:production) · **ppn_analysis_completed** (บันทึกข้อ 5 ครั้งแรก → document_owner) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `ppn.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-011-FN-10: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) ∨ (status=approved ∧ ผู้ใช้ฝ่ายผลิต) · analysis_status (derived) = รอฝ่ายผลิต / วิเคราะห์แล้ว / เกินกำหนด (approved_at + ProblemNoticePolicy.sla_working_days วันทำการ เทียบวันนี้) · mine_to_act = (pending ∧ assignee ขั้นปัจจุบัน = ฉัน) ∨ (approved ∧ ยังไม่วิเคราะห์ ∧ ฉันเป็นฝ่ายผลิต) · ใบไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 ใบ (mask ข้อมูลผู้แจ้งตามสิทธิ์)

## §3.2 Engines (EXISTING — เรียกใช้ · config จาก F-DOCCFG)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace (ตาม 02 §2.1 · config Policy)
| API | FN |
|---|---|
| 01,02,11 | FN-10 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-08, FN-09) / FN-05 |
| 08 | FN-06 (+FN-09) |
| 09 | FN-07 (+FN-09) |
| 10 | FN-08 |
ทุก FN มี API ผูก ✓
