# 05_RULES — F-TMP-011

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | เลือก "ไม่มีเอกสารประกอบ" ล้างตัวเลือกอื่น และกลับกัน · ต้องเลือก ≥ 1 | FIXED [AI-DEFAULT] | DEC-04 · DEC-13 (VALID) |
| BR-02 | วันที่พบปัญหา/รับแจ้งหลังวันที่เอกสาร = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-14 (VALID) |
| BR-03 | วันหมดอายุก่อนวันผลิต = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-15 (VALID) |
| BR-04 | SLA ฝ่ายผลิต = ProblemNoticePolicy.sla_working_days (วันทำการ) นับจาก approved_at · กำหนดแก้ไข/ป้องกันแล้วเสร็จเกิน SLA = เตือน ไม่บล็อก · ใบที่ยังไม่วิเคราะห์เกิน SLA แสดง "เกินกำหนด" | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-16 (VALID) |
| BR-05 | สินค้าอ่านจาก master + snapshot ตอนบันทึก | FIXED | FORM_SPEC (system) |
| BR-06 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) · ยึด content.html สำหรับถ้อยคำ | FIXED [AI-DEFAULT] | DEC-06 · DEC-18 (VALID) |
| BR-07 | PDF 2 หน้าคงที่ · ข้อความยาวตัดบรรทัดตาม print_config · ภาพพิมพ์ ≤ max_print | CONFIGURABLE | DEC-05 · DEC-12 |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้รับแจ้งพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-08 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-09 | approved ล็อกข้อ 1–4 และยกเลิกไม่ได้ · ข้อ 5 ฝ่ายผลิตแก้ได้ (เก็บประวัติ) | FIXED | DEC-08 · DEC-17 |
| BR-10 | ช่องลงชื่อใน PDF = ผู้รับแจ้ง + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤ 4 · คำตัดสินตาม role · ตำแหน่งผู้อนุมัติอยู่ใต้ช่องเสมอ · ไม่ตัดหน้าตรงลงชื่อ | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 · DEC-12 (VALID) |
| BR-11 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |
| BR-12 | ข้อ 5 กรอกหลังใบอนุมัติ โดยผู้ใช้ฝ่ายผลิต · ผู้วิเคราะห์/ตำแหน่ง/วันที่ ระบบใส่จากผู้กรอก · ไม่เพิ่มขั้นอนุมัติ | FIXED [AI-DEFAULT] | DEC-17 (VALID) |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(1) | owner · assignees ครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n |
| pending(n) | reject | draft | assignee ขั้น n · เหตุผล |
| draft/pending | cancel | cancelled | owner/admin · เหตุผล |
| approved | record_analysis | approved (analysis_status = วิเคราะห์แล้ว) | ผู้ใช้ฝ่ายผลิต · FN-07 |

## §5.3 Permission Matrix
| Action | owner | ผู้พิจารณาขั้นปัจจุบัน | อยู่ในสาย (ไม่ใช่ขั้นปัจจุบัน) | ฝ่ายผลิต | admin role | อื่น |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| ดู draft | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/cancelled | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| ดู approved | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| บันทึกผลวิเคราะห์ (approved เท่านั้น) | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| ยกเลิก | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |

## §5.4 Validation
| VR | ช่อง | กฎ | ข้อความ |
|---|---|---|---|
| VR-01 | found_date · reporter_name · product · problem_detail | required | กรุณากรอกข้อมูล |
| VR-02 | attachments_kind | ≥ 1 ค่า · none เดี่ยว | เลือกสิ่งที่แนบมา |
| VR-03 | problem_detail / cause / corrective_action | ความยาวไม่เกิน print_config.text_areas | ข้อความยาวเกินพื้นที่พิมพ์ |
| VR-04 | assignees | ครบทุกขั้น · ≠ ผู้รับแจ้ง | กรุณาเลือกผู้พิจารณา |
| VR-05 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VR-06 | ข้อ 5 | cause · corrective_action · due_date required | กรุณากรอกข้อมูล |
| VW-01 | found_date | หลัง doc_date (เตือน) | วันที่พบปัญหาอยู่หลังวันที่เอกสาร — ตรวจอีกครั้ง |
| VW-02 | exp_date | ก่อน mfg_date (เตือน) | วันหมดอายุอยู่ก่อนวันผลิต — ตรวจอีกครั้ง |
| VW-03 | due_date | เกิน SLA จาก approved_at หรือก่อน doc_date (เตือน) | กำหนดแล้วเสร็จเกินกำหนด/อยู่ก่อนวันที่เอกสาร — ตรวจอีกครั้ง |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | เลือก "ไม่มี" หลังเลือกอื่น | ล้างอื่น (และกลับกัน) | BR-01 |
| EC-02 | วันที่พบหลังวันที่เอกสาร | เตือน VW-01 | BR-02 |
| EC-03 | หมดอายุก่อนผลิต | เตือน VW-02 | BR-03 |
| EC-04 | ข้อความยาวเกิน | จำกัดตอนกรอก · PDF ไม่ล้นหน้า | BR-07 |
| EC-05 | ภาพประกอบเกิน max_print | พิมพ์ตามจำนวนสูงสุด · ที่เหลืออยู่ Document Center | BR-07 |
| EC-06 | ผู้รับแจ้ง = ผู้อนุมัติ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-07 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-08 | อนุมัติ/บันทึกข้อ 5 ชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-09 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-10 | ฝ่ายผลิตไม่วิเคราะห์ตามกำหนด | แสดง "เกินกำหนด" เตือนเท่านั้น | BR-04 |
| EC-11 | master ถูกแก้ภายหลัง | ใช้ snapshot | BR-05 |
| EC-12 | ข้อมูลผู้แจ้งเป็น PII | mask ใน CSV · ตัวอย่างเป็นข้อมูลสมมติ | D7 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_PRODUCTION_USER 403 · NOT_DRAFT 409 · NOT_APPROVED 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · VALIDATION 422

## §5.7 Security
D7 PII: ข้อมูลผู้แจ้ง + ชื่อ snapshot + mask ใน CSV · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
ppn_cancelled · ppn_awaiting_production · ppn_analysis_completed — ดู 03 FN-09 · DOA engine ยิง doa_pending/doa_result เอง
