# 05_RULES — F-TMP-002

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | 1 ใบ = 1 เดือน · เดือนซ้ำของหน่วยงานเดียวกัน (ไม่นับยกเลิก) = เตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-15 (VALID) |
| BR-02 | วันที่รับตอบกลับ < วันที่ส่งเอกสารการเคลม = เตือน ไม่บล็อก (VR ระดับเตือน) | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-16 (VALID) |
| BR-03 | ลำดับรันอัตโนมัติ | FIXED | DEC-04 |
| BR-04 | สินค้า/ลูกค้า/หน่วยงาน อ่านจาก master + snapshot ตอนบันทึก | FIXED | FORM_SPEC (system) |
| BR-05 | ไม่จำกัดแถว · PDF ≥ 7 แถว · แบ่งหน้าตาม print_config.page_split | CONFIGURABLE | DEC-05 |
| BR-06 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · "ขอแสดงความนับถือ" คงไว้ | FIXED [AI-DEFAULT] | DEC-06 · DEC-14 (VALID) |
| BR-07 | form_code = FM-PRO-010 · ชื่อเอกสาร = หัวกระดาษ "สรุปรายงานสินค้ามีปัญหา" | FIXED | DEC-12 · DEC-13 (VALID) |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้จัดทำพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-08 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-09 | approved ล็อกแก้ไขและยกเลิกไม่ได้ | FIXED | DEC-08 |
| BR-10 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤4 · คำตัดสินตาม role · บล็อกลงชื่อหน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-11 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(1) | owner · assignees ครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n |
| pending(n) | reject | draft | assignee ขั้น n · เหตุผล |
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
| VR-01 | report_month | required | เลือกเดือนที่สรุป |
| VR-02 | lines | ≥1 · ref_doc_no/product/customer/received_by_unit/complaint_detail/status required | กรอกช่องที่มี * ให้ครบ |
| VR-03 | assignees | ครบทุกขั้น · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-04 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | report_month | เดือนซ้ำของหน่วยงาน (เตือน) | {หน่วยงาน} มีสรุปเดือนนี้แล้ว ({เลขที่}) — ตรวจว่าไม่ซ้ำ |
| VW-02 | reply_received_date | < claim_sent_date (เตือน) | วันที่รับตอบกลับก่อนวันที่ส่งเอกสารการเคลม — ตรวจอีกครั้ง |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | เดือนไม่มีข้อร้องเรียน | ต้อง ≥1 รายการ · OQ-06 | VR-02 |
| EC-02 | เดือนซ้ำ | เตือน + เลขที่ใบเดิม | DEC-15 |
| EC-03 | > 14 รายการ | PDF เพิ่มหน้าใบต่อ · ลงชื่อหน้าสุดท้าย | DEC-05 |
| EC-04 | ผู้จัดทำ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-05 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-06 | อนุมัติชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-07 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-08 | master ถูกแก้ภายหลัง | ใช้ snapshot | BR-04 |
| EC-09 | วันที่รับตอบกลับย้อน | เตือน VW-02 | DEC-16 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · VALIDATION 422

## §5.7 Security
D7 PII: ชื่อ/ที่อยู่ลูกค้า snapshot + mask ใน CSV · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
pcr_cancelled — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
