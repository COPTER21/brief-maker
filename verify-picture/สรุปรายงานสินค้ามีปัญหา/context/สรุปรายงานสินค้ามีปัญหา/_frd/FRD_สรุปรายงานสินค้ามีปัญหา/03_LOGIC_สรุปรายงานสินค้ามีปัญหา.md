# 03_LOGIC — F-TMP-002
> ไม่มีค่าคงที่ธุรกิจบนกระดาษ · ระดับเตือน/บล็อกอ่านจาก config (DEC-04)

## §3.1 Functions (Scope-Local)
### F-TMP-002-FN-01: validateAndSnapshot
- Input `{report_month, lines[]}` → errors VR-01..02 (05 §5.4) · seq รันใหม่ 1..N · snapshot `product_code_name` · `customer_name_address` · `received_by_unit_name` จาก master ณ บันทึก (BR-04) · warnings: DUP_MONTH (มีใบเดือนเดียวกันของหน่วยงานเดียวกันที่ไม่ยกเลิก — BR-01 · DEC-15) · REPLY_BEFORE_CLAIM ต่อแถว (BR-02 · DEC-16) — ไม่บล็อก
### F-TMP-002-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type PCR (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('PCR', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-002-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-002` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้น 1 · ล้าง returned_*
### F-TMP-002-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'PCR',id,'approved_final')` · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default
### F-TMP-002-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-002-FN-06: cancelSummary
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 pcr_cancelled (ถ้าเดิม pending)
### F-TMP-002-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · report_month (เดือนเต็มไทย พ.ศ.) · pages[] — แบ่งแถวตาม print_config.page_split: หน้า 1 ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · เติมแถวว่างถึง min_rows · ลงชื่ออยู่หน้าสุดท้ายเสมอ (มีอย่างน้อย 2 หน้า · R10) · แต่ละหน้า {page_no, page_total, is_first, is_last, has_lines, lines[]} · lines[] = seq · ref_doc_no · product · complaint_detail · customer · received_by_unit · claim_sent_date · cause · corrective_action · reply_received_date · status (string จัดรูปแล้ว) · sign_rows[] = ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row (4) เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.dense เมื่อรายการ > min_rows · layout.sign_dense เมื่อขั้น DOA > 4) → render logic-less (parity กับ tpl_render.js)
### F-TMP-002-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **pcr_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `pcr.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-002-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 ข้อร้องเรียน (mask ที่อยู่ลูกค้าตามสิทธิ์)

## §3.2 Engines (EXISTING — เรียกใช้)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace
| API | FN |
|---|---|
| 01,02,10 | FN-09 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-07) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
ทุก FN มี API ผูก ✓
