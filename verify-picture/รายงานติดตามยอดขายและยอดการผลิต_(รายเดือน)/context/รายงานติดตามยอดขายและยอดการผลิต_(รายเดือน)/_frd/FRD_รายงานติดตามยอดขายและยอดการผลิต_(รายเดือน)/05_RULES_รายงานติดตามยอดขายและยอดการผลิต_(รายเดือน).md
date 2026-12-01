# 05_RULES — F-TMP-009

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | %Dif = Actual ÷ Requirement · ว่างเมื่อ Actual ว่าง หรือ Requirement ว่าง/0 (คำนวณฝั่ง server) | FIXED | DEC-04 · DEC-17 (VALID) |
| BR-02 | สี %Dif ตาม \|%Dif − 100%\| เทียบ config.dif_thresholds 4 ระดับ เฉพาะเมื่อมี Actual · ตัวพิมพ์ขาวดำ ตัวหนาเมื่อเกินเกณฑ์สูงสุด | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-17 (VALID) |
| BR-03 | Avg./month = Σ ของ N เดือนล่าสุดนับถึง cutoff_month ÷ N ทุก N ใน config.avg_windows · ช่องว่างนับ 0 · snapshot ตอนบันทึก | CONFIGURABLE | DEC-04 · DEC-13 · DEC-16 (VALID) |
| BR-04 | TOTAL ปีก่อน = Σ Actual ปีก่อน · TOTAL ปีแผน = Σ Requirement · Σ Actual · %Dif รวม | FIXED | DEC-04 |
| BR-05 | Requirement · ยอดผลิต · Actual · Actual ปีก่อน เป็นตัวเลข ≥ 0 — ติดลบ/ข้อความ = บล็อก · ว่าง ≠ 0 | FIXED [AI-DEFAULT] | DEC-04 · DEC-14 · DEC-16 (VALID) |
| BR-06 | Item Code ซ้ำในรายงานเดียวกัน = บล็อก | FIXED [AI-DEFAULT] | DEC-04 |
| BR-07 | Period จาก ≤ ถึง (บล็อก) · ไม่ผูกกับเดือนที่แสดง | FIXED [AI-DEFAULT] | DEC-12 (VALID) |
| BR-08 | รายงานซ้ำ (พื้นที่ + ปีแผน + เดือนที่แสดง) ที่ไม่ยกเลิก = เตือน (ไม่บล็อก) | CONFIGURABLE [AI-DEFAULT] | DEC-04 |
| BR-09 | จำนวนเดือนที่แสดง · รายการพื้นที่ · ช่วง Avg. อ่านจาก config | CONFIGURABLE | DEC-04 |
| BR-10 | สินค้า/CTR/Status/Pack Size อ่านจาก master + snapshot ตอนบันทึก (ค่าตัวสะกดเป็นของ master · DEC-18) | FIXED | DEC-18 (VALID) · FORM_SPEC |
| BR-11 | แผนความต้องการเก็บเป็นข้อมูลของรายงาน (กรอก/นำเข้า) · ไม่พบแผน = ว่าง ไม่ใช่ 0 | FIXED [AI-DEFAULT] | DEC-15 (VALID) |
| BR-12 | ไม่นำเลขช่วยคำนวณ (22 · 25 · 28 · Jan=13) ไปแสดงในรายงาน · cutoff_month เป็นช่องที่ผู้ใช้เลือก | FIXED | DEC-13 (VALID) |
| BR-13 | ออกเลขตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-10 |
| BR-14 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤ sign_layout.max_per_row · คำตัดสินตาม role · บล็อกลงชื่อหน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-07 · DEC-19 (VALID) |
| BR-15 | PDF: หน้าแรก ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · หัวตารางซ้ำ · page_total ตามจริง | CONFIGURABLE | DEC-05 |
| BR-16 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · form_code FM-PRO-07 | FIXED [AI-DEFAULT] | DEC-06 |
| BR-17 | approved ล็อกแก้ไขและยกเลิกไม่ได้ · ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-11 |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | ไม่ผ่านการตรวจสอบ → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-08 — ไม่มีข้อยกเว้น) | FIXED | DEC-08 |
| BR-DOA-04 | ผู้จัดทำพิจารณารายงานตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(ขั้นแรก) | owner · assignees ครบ |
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
| VR-01 | plan_year · area · period_from/to · updated_on · show_from · cutoff_month | required | เลือกพื้นที่ / เลือกเดือนเริ่มของ Period / เลือกเดือนสิ้นสุดของ Period / เลือกวันที่ปรับปรุงข้อมูล / เลือกเดือนที่แสดง |
| VR-02 | period | from ≤ to (DEC-12) | เดือนเริ่มต้องไม่หลังเดือนสิ้นสุด |
| VR-03 | lines | ≥1 แถว · Item Code required · ตัวเลข ≥0 และเป็นตัวเลข (DEC-16) · Item Code ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในรายงานแล้ว |
| VR-04 | assignees | ครบทุกขั้น · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | report | รายงานซ้ำ (เตือน) | มีรายงานของพื้นที่/ปี/เดือนนี้แล้ว ({เลขที่} · {สถานะ}) |
| VW-02 | line | มี Actual แต่ Requirement ว่าง/0 (เตือน · DEC-17) | ไม่มีแผนความต้องการ — ไม่แสดง %Dif |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | Requirement ว่าง/0 แต่มี Actual | %Dif ว่าง · เตือนในแถว | DEC-17 |
| EC-02 | %Dif สูงมาก (เช่น 2,355%) | แสดงตามจริง · สีระดับสูงสุด | DEC-17 |
| EC-03 | รายการเกินหน้าแรก | PDF เพิ่มหน้าใบต่อ · ลงชื่อหน้าสุดท้าย | DEC-05 |
| EC-04 | ผู้จัดทำ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-05 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-06 | ตัดสินชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-07 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-10 |
| EC-08 | master สินค้าถูกแก้ภายหลัง | ใช้ snapshot | BR-10 |
| EC-09 | Period ไม่ตรงเดือนที่แสดง | ยอมรับ ไม่บล็อก | DEC-12 |
| EC-10 | cutoff ก่อนเดือนที่มี Actual | Avg. นับช่องว่างเป็น 0 | DEC-13 · DEC-16 |
| EC-11 | เดือนที่แสดงเกินสิ้นปีแผน | เลือกเดือนเริ่มได้เฉพาะที่ครบตาม config | DEC-04 |
| EC-12 | ค่าเดิมเป็นข้อความ เช่น "0" | บล็อก NOT_A_NUMBER | DEC-16 |
| EC-13 | รายงานเดิมของช่วงเดียวกันถูกยกเลิก | ไม่นับเป็นรายงานซ้ำ | BR-08 |
| EC-14 | ยอดผลิตเดือนอื่นนอกเดือนแรกของกลุ่ม | เก็บได้ ตัวพิมพ์แสดงเฉพาะเดือนแรก | DEC-14 |
| EC-15 | ชื่อสินค้าสะกดผิดใน master | ไม่แก้ในรายงาน (แก้ที่ master) | DEC-18 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · NEGATIVE_QTY 422 · NOT_A_NUMBER 422 · DUP_PRODUCT 422 · PERIOD_RANGE 422 · VALIDATION 422

## §5.7 Security
D7 PII: ชื่อผู้จัดทำ snapshot · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
spm_cancelled — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
