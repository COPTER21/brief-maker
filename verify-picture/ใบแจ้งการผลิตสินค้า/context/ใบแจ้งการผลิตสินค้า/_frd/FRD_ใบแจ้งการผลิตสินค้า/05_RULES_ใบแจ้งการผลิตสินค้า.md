# 05_RULES — F-TMP-004

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | Total = ผลรวมความต้องการทุกเดือนในช่วง (req_m1..req_m3 · จำนวนเดือนตาม config) เสมอ (คำนวณฝั่ง server) | FIXED | DEC-04 · DEC-13 (VALID) |
| BR-02 | ยอดสั่งซื้อ = max(req_m1 − STOCK, 0) · STOCK ว่าง = 0 + เตือน | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-13 · DEC-15 (VALID) |
| BR-03 | Avg./month = ยอดขายจริงเฉลี่ยต่อเดือนย้อนหลังตาม config.avg_windows · snapshot ตอนบันทึก · ไม่ใช้ไฟล์ภายนอก | CONFIGURABLE | DEC-04 · DEC-14 (VALID) |
| BR-04 | ความต้องการ/STOCK ติดลบ = บล็อก · Avg = 0 แต่มีความต้องการ = ไม่เตือน | FIXED [AI-DEFAULT] | DEC-04 · DEC-17 (VALID) |
| BR-05 | สินค้าซ้ำในใบเดียวกัน = บล็อก | FIXED [AI-DEFAULT] | DEC-04 |
| BR-06 | ช่วงความต้องการซ้ำกับใบอื่นที่ไม่ยกเลิก = เตือน · revision_no = จำนวนใบช่วงเดียวกันที่ไม่ยกเลิก | CONFIGURABLE [AI-DEFAULT] | DEC-04 |
| BR-07 | เรื่อง + หัวคอลัมน์เดือนสร้างจากเดือนเริ่ม + config.horizon_months · ผู้ผลิตในหัวคอลัมน์ = config.default_producer | CONFIGURABLE | DEC-04 |
| BR-08 | สินค้า/ขนาดบรรจุ/Pack อ่านจาก master + snapshot ตอนบันทึก | FIXED | FORM_SPEC (system) |
| BR-09 | Period จาก ≤ ถึง · ไม่ผูกกับช่วงความต้องการ | FIXED | DEC-12 (VALID) |
| BR-10 | ไม่จำกัดแถว · PDF ≥ min_rows ของ print_config · แบ่งหน้าตาม print_config.page_split | CONFIGURABLE | DEC-05 |
| BR-11 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · "ขอแสดงความนับถือ" คงไว้ · form_code FM-PRO-12 | FIXED [AI-DEFAULT] | DEC-06 · DEC-16 (VALID) |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้จัดทำพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-12 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-13 | approved ล็อกแก้ไขและยกเลิกไม่ได้ (แก้ = ออกใบใหม่ REV. ถัดไป) | FIXED | DEC-08 |
| BR-14 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤ sign_layout.max_per_row · คำตัดสินตาม role · บล็อกลงชื่อหน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 |
| BR-15 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(ขั้นแรก) | owner · assignees ครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n · approved → pdr_issued_to_addressee |
| pending(n) | reject | draft | assignee ขั้น n · เหตุผล |
| draft/pending | cancel | cancelled | owner/admin · เหตุผล |

## §5.3 Permission Matrix
| Action | owner | ผู้พิจารณาขั้นปัจจุบัน | อยู่ในสาย (ไม่ใช่ขั้นปัจจุบัน) | ผู้รับ (เรียน) | admin role | อื่น |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| ดู draft | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/cancelled | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| ดู approved | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| ยกเลิก | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |

## §5.4 Validation
| VR | ช่อง | กฎ | ข้อความ |
|---|---|---|---|
| VR-01 | addressee · req_start_month · avg_period · stock_as_of | required | เลือกผู้รับใบแจ้ง / เลือกเดือนเริ่ม / เลือกเดือนเริ่มของ Period / เลือกวันที่ยอด STOCK |
| VR-02 | avg_period | from ≤ to (DEC-12) | เดือนเริ่มต้องไม่หลังเดือนสิ้นสุด |
| VR-03 | items | ≥1 · product/req_m1..req_m3 required (จำนวนเดือนตาม config) · ≥0 · product ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในใบแล้ว |
| VR-04 | assignees | ครบทุกขั้น · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | req_start_month | ช่วงซ้ำ (เตือน) | ช่วงนี้มีใบแจ้งแล้ว ({เลขที่} · {สถานะ}) — ใบนี้จะเป็น REV.nn |
| VW-02 | stock_qty | ว่าง (เตือน · DEC-15) | ยังไม่ระบุ STOCK — ระบบคิดยอดสั่งซื้อจาก STOCK = 0 |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | สินค้าใหม่ไม่มียอดขาย | Avg = 0 ไม่เตือน | DEC-17 |
| EC-02 | ช่วงซ้ำ | เตือน + เลขที่ใบเดิม · REV.+1 | BR-06 |
| EC-03 | รายการเกิน 2 หน้า | PDF เพิ่มหน้าใบต่อ · ลงชื่อหน้าสุดท้าย | DEC-05 |
| EC-04 | ผู้จัดทำ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-05 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-06 | อนุมัติชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-07 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-08 | master/ยอดขายถูกแก้ภายหลัง | ใช้ snapshot | BR-08 |
| EC-09 | STOCK ≥ ความต้องการเดือนแรก | ยอดสั่งซื้อ = 0 | DEC-13 |
| EC-10 | STOCK ว่าง | เตือน VW-02 · คิดเป็น 0 | DEC-15 |
| EC-11 | ช่วงเดิมถูกยกเลิก | ไม่นับใน REV. | BR-06 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · NEGATIVE_QTY 422 · DUP_PRODUCT 422 · PERIOD_RANGE 422 · VALIDATION 422

## §5.7 Security
D7 PII: ชื่อผู้จัดทำ/ผู้รับ snapshot · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
pdr_cancelled · pdr_issued_to_addressee — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
