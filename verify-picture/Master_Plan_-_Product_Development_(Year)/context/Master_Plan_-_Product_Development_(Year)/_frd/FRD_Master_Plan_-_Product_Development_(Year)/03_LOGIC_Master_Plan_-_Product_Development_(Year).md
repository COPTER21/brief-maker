# 03_LOGIC — F-TMP-001
> ไม่มีตัวเลขค่าคงที่ใน logic — จำนวนสัปดาห์อ่าน PlanConfig.timeline_weeks (config · DEC-04)

## §3.1 Functions (Scope-Local)
### F-TMP-001-FN-01: validatePlan
- Input `{plan_year, timeline_start, products[]}` + flag forSubmit → errors VR-01..06 (05 §5.4) · forSubmit = บังคับ backup_plan ทุกผลิตภัณฑ์ (BR-06) · ชื่อซ้ำ = warning ไม่บล็อก
### F-TMP-001-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-13): ตรวจ F-DOCCFG status ของ doc_type MPD (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('MPD', company_ctx)` → snapshot ผู้จัดทำ/ตำแหน่ง/ฝ่าย + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-001-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-001` → steps (ไม่มีวงเงิน · ค่าเริ่ม role-ceo) · ผู้ resolve ได้ = ผู้จัดทำ → ว่าง (เลือกเอง · BR-DOA-04) · validate assignees ครบ + ≠ ผู้จัดทำ → snapshot `approval_chain` (freeze BR-DOA-02) พร้อม approver_role ต่อขั้น · status draft→pending ขั้น 1 · ล้าง returned_*
### F-TMP-001-FN-04: approveStep
- เฉพาะ assignee ขั้นปัจจุบัน · ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) + approved_by → FN-07 render + `ENG-DOC-STORE.store(pdf,'MPD',id,'approved_final')` → FN-08 mpd_responsible_assigned
### F-TMP-001-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "ไม่อนุมัติ — กลับเป็นร่าง" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-11 · BR-DOA-03)
### F-TMP-001-FN-06: cancelPlan
- owner หรือ admin_role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 mpd_cancelled (ถ้าเดิม pending)
### F-TMP-001-FN-07: docPrintData + renderPdf
- data contract ตรงคีย์ `print/form.tpl.html` (MPD_data-contract.md): company · doc · plan.year · timeline.years/months (จาก timeline_start + PlanConfig.timeline_weeks รวมเป็นเดือน) · products[] {rows, first, rest[] {process, milestone, cells[] ■}} · budget_lines[] (ว่าง = แถวว่าง 1) · backups[] · sign_rows[] (ผู้จัดทำ + 1 ช่องต่อขั้นใน approval_chain — จำนวนตาม DOA ไม่ fix · แถวละ ≤ print_config.sign_layout.max_per_row · คำตัดสินจาก decision_words.by_role/default) · layout.dense เมื่อขั้นตอนรวม > print_config.dense_when_rows_over → render logic-less (parity กับ tpl_render.js)
### F-TMP-001-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **mpd_cancelled** (pending→cancelled → ผู้อนุมัติขั้นปัจจุบัน) · **mpd_responsible_assigned** (→approved → main_responsible ต่อผลิตภัณฑ์ · ไม่ซ้ำคน) · doa_pending/doa_result เป็นของ DOA engine ห้ามยิงซ้ำ
### F-TMP-001-FN-09: listVisible
- canSee = admin_role ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบที่มองไม่เห็น → 404 · CSV ใช้เงื่อนไขเดียวกัน

## §3.2 Engines (EXISTING — เรียกใช้)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่

## §3.3 API ↔ Logic Trace
| API | FN |
|---|---|
| 01, 02, 10 | FN-09 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05, 06 | FN-03 (+FN-01) |
| 07 | FN-04 (+FN-07, FN-08) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
ทุก FN มี API ผูก ✓
