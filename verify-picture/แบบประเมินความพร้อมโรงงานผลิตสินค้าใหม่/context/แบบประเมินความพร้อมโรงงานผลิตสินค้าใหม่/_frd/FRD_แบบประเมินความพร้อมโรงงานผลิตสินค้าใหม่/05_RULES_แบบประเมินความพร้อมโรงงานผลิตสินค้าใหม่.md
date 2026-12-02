# 05_RULES — F-TMP-008

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | total_score = Σ score ทุกข้อ · server คำนวณ แก้ไม่ได้ | FIXED | DEC-04 · DEC-15 (VALID) |
| BR-02 | result คำนวณจาก total_score ตาม grade_bands ของแม่แบบ · ผู้ใช้เลือกเองไม่ได้ · มีผลเมื่อให้คะแนนครบเท่านั้น | FIXED | DEC-04 · DEC-14 (VALID) |
| BR-03 | score เป็นจำนวนเต็ม 0..max_score ของข้อ · ผิด = บล็อก (ไม่มีช่องว่างระหว่างช่วงผล) | FIXED | DEC-13 · DEC-15 (VALID) |
| BR-04 | ให้คะแนนครบทุกข้อก่อนส่ง · total_score ≤ ผลรวม max_score (100) | FIXED | DEC-15 (VALID) |
| BR-05 | score < max_score และ remark ว่าง = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 |
| BR-06 | สินค้า/Supplier/ผู้ตรวจ อ่านจาก master + snapshot ตอนบันทึก · รหัสสินค้าตามสินค้า | FIXED | FORM_SPEC (system) |
| BR-07 | รายการตรวจ · คะแนนเต็ม · grade_bands อ่านจาก config แม่แบบ แล้ว snapshot ลงใบ | FIXED | DEC-04 · DEC-05 |
| BR-08 | รายการตรวจคงที่ตามแม่แบบ ไม่เพิ่ม/ลบแถวในใบ · PDF ≥ จำนวนข้อของแม่แบบ · แบ่งหน้าตาม print_config.page_split | CONFIGURABLE | DEC-05 |
| BR-09 | ไม่อนุมัติ → draft เลขเดิม · revision_no +1 | FIXED | DEC-08 |
| BR-10 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · คง layout (เลขข้อในคอลัมน์ "หมวด" · แถวหมวดสีส้มอ่อน) · ข้อความคงที่ (รวมที่อ้างชื่อบริษัท) ไม่แก้ | FIXED [AI-DEFAULT] | DEC-06 · DEC-16 · DEC-18 (VALID) |
| BR-11 | form_code = FM-PRO-05 Rev.00 : 01/07/2569 · ชื่อเอกสาร = หัวกระดาษ "แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่" (ชื่อในไฟล์ = alias) | FIXED | DEC-12 (VALID) |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้ประเมินพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-12 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-13 | approved ล็อกแก้ไขและยกเลิกไม่ได้ | FIXED | DEC-08 |
| BR-14 | ช่องลงชื่อใน PDF = ผู้ประเมิน + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤4 · คำตัดสินตาม role · บล็อกลงชื่ออยู่หน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-15 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งข้อมูลต่อระบบอื่น · แจ้งเจ้าของ fra_result_attention เมื่ออนุมัติครบและผลไม่ใช่ pass · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |
| BR-16 | PDF ตัดบรรทัดข้อความยาว (ข้อ 4.2 · 5.4) ให้เห็นครบ · ฟอนต์ ≥ 8pt · ไม่ตัดข้อความ | FIXED | DEC-17 (VALID) |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(1) | owner · assignees ครบ · คะแนนครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n |
| pending(n) | reject | draft (revision_no+1) | assignee ขั้น n · เหตุผล |
| draft/pending | cancel | cancelled | owner/admin · เหตุผล |

## §5.3 Permission Matrix
| Action | owner | ผู้พิจารณาขั้นปัจจุบัน | อยู่ในสาย (ไม่ใช่ขั้นปัจจุบัน) | admin role | อื่น |
|---|:-:|:-:|:-:|:-:|:-:|
| ดู draft | ✓ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/approved/cancelled | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ | ✗ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ✓ | ✗ | ✗ | ✗ |
| ยกเลิก | ✓ | ✗ | ✗ | ✓ | ✗ |

## §5.4 Validation
| VR | ช่อง | กฎ | ข้อความ |
|---|---|---|---|
| VR-01 | product_id | required | เลือกสินค้าใหม่ |
| VR-02 | supplier_id | required | เลือก Supplier/OEM |
| VR-03 | inspection_location | required | ระบุสถานที่ตรวจ |
| VR-04 | inspection_date | required | เลือกวันที่ตรวจ |
| VR-05 | scores[].score | ครบทุกข้อ · จำนวนเต็ม 0..max_score | ให้คะแนนไม่ครบหรือไม่ถูกต้อง {n} ข้อ |
| VR-06 | assignees | ครบทุกขั้น · ≠ ผู้ประเมิน | กรุณาเลือกผู้พิจารณา |
| VR-07 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | score/remark | score < max_score ไม่มี remark (เตือน) | {n} ข้อได้คะแนนต่ำกว่าคะแนนเต็มแต่ยังไม่มีหมายเหตุ — ตรวจอีกครั้ง (บันทึกได้) |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | แม่แบบเพิ่มข้อ/หมวด | ใบใหม่ใช้แม่แบบใหม่ · ใบเก่า snapshot · PDF แบ่งหน้าตาม page_split | BR-07/08 |
| EC-02 | คะแนนต่ำไม่มีหมายเหตุ | เตือน VW-01 | DEC-04 |
| EC-03 | คะแนนเกินเต็ม/ติดลบ/ทศนิยม | บล็อก VR-05 | DEC-13 · DEC-15 |
| EC-04 | คะแนนรวมขอบเกณฑ์ 95 / 85 | ≥ขอบล่าง → ช่วงบน (95 = ผ่าน · 85 = ผ่านแบบมีเงื่อนไข) | DEC-14 |
| EC-05 | ให้คะแนนยังไม่ครบ | result = null · ส่งไม่ได้ 422 SCORES_INCOMPLETE | DEC-15 |
| EC-06 | ผู้ประเมิน = ผู้ถือ role ผู้อนุมัติ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-07 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-08 | อนุมัติชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-09 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-10 | master ถูกแก้ภายหลัง | ใช้ snapshot | BR-06 |
| EC-11 | ข้อความรายการตรวจยาว (4.2 · 5.4) | PDF ตัดบรรทัด ไม่ย่อฟอนต์ต่ำกว่า 8pt | BR-16 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · VALIDATION 422 · SCORES_INCOMPLETE 422 · SCORE_OUT_OF_RANGE 422

## §5.7 Security
D7 PII: ชื่อผู้ตรวจ snapshot · SoD · D9 Audit append-only · ไม่มีภาพลายเซ็น

## §5.8 Notifications (NTF_BRIEF)
fra_cancelled · fra_result_attention — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
