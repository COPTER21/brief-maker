# 03_LOGIC — F-TMP-008
> ค่าคงที่บนกระดาษ (คะแนนเต็มต่อข้อ · เลขหมวด · ช่วงผลการประเมิน) อ่านจาก config แม่แบบ FactoryReadinessTemplate (DEC-04) · ทุกค่าคำนวณทำฝั่ง server (client แสดงผลเท่านั้น)

## §3.1 Functions (Scope-Local)
### F-TMP-008-FN-01: validateAndSnapshot
- Input `{product_id, supplier_id, inspection_location, inspection_date, scores[]}` → errors VR-01..05 (05 §5.4) · อ่านแม่แบบ (API-12) แล้ว snapshot `section_no/name/max` · `item_no` · `item_text` · `max_score` ต่อแถว · score ต้องเป็นจำนวนเต็ม 0..max_score ของข้อ (BR-03 บล็อก) · ครบทุกข้อของแม่แบบก่อนส่ง (BR-04) · snapshot `product_name/product_code` จาก Product · `supplier_name` จาก Vendor · inspector จาก Employee ผู้ใช้ปัจจุบัน ณ บันทึก · warnings: LOW_SCORE_NO_REMARK ต่อข้อ (BR-05) — ไม่บล็อก
### F-TMP-008-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-10): ตรวจ F-DOCCFG status ของ doc_type FRA (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('FRA', company_ctx)` → snapshot ผู้ตรวจ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · ห้าม format/+1 เอง
### F-TMP-008-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-008` → steps (ไม่มีวงเงิน) · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้ประเมิน → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้ประเมิน + คะแนนครบ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้น 1 · ล้าง returned_*
### F-TMP-008-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'FRA',id,'approved_final')` + FN-08 (fra_result_attention ถ้า result ≠ pass) · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default ("อนุมัติ" / "ไม่อนุมัติ")
### F-TMP-008-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "ไม่อนุมัติ (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · revision_no += 1 · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-08)
### F-TMP-008-FN-06: cancelAssessment
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 fra_cancelled (ถ้าเดิม pending)
### F-TMP-008-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · product_name · product_code · supplier_name · inspection_location · inspection_date (dd/mm/yyyy พ.ศ.) · inspector_name · groups[] — หมวดละ {section_label, items[]} · items[] = item_no · item_text · max_score · score · remark (string) · total_score · total_max · result checkbox (pass/conditional/fail เป็น ☑/☐) · pages[] — แบ่งตาม print_config.page_split: หน้า 1 = หมวด 1–4 (page1_max_rows 16 ข้อ) · หน้า 2 = หมวด 5–6 (next_max_rows 10 ข้อ) + คะแนนรวม + ผลการประเมิน + ลงชื่อ (signs_on last_page · R10) · ข้อความยาวตัดบรรทัดไม่ย่อฟอนต์ต่ำกว่า 8pt (DEC-17) · sign_rows[] = ผู้ประเมิน + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row (4) · ร่าง/ว่าง: คะแนนรวม 0 และช่องผลเป็น ☐ ทั้งหมด) → render PDF A4 portrait · HTML preview ใช้ template เดียวกัน (parity)
### F-TMP-008-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **fra_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · **fra_result_attention** (pending→approved ขั้นสุดท้าย และ result ∈ {conditional, fail} → เจ้าของเอกสาร; in-app+email) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `fra.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-008-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบไม่มีสิทธิ์ → 404 · CSV = 1 แถวต่อ 1 รายการตรวจ (เลขที่ · สินค้า · รหัสสินค้า · Supplier/OEM · สถานที่ตรวจ · วันที่ตรวจ · ผู้ตรวจ · สถานะ · คะแนนรวม · ผลการประเมิน · หมวด · ข้อ · รายการตรวจ · คะแนนเต็ม · คะแนน · หมายเหตุ)
### F-TMP-008-FN-10: computeDerived
- total_score = Σ score ทุกข้อ (ว่างไม่นับ แต่ส่งไม่ได้จนกว่าครบ) · result = ช่วงแรกใน `grade_bands` (เรียงจากสูง) ที่ total_score ≥ ขอบล่าง — คำนวณเฉพาะเมื่อให้คะแนนครบ ไม่ครบ = null · ค่าขอบเขตมาจาก config แม่แบบ ไม่ hardcode · คำนวณใหม่ทุกครั้งที่บันทึก/คืนค่า ไม่รับค่าจาก client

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
| 12 | FN-01 |
ทุก FN มี API ผูก ✓
