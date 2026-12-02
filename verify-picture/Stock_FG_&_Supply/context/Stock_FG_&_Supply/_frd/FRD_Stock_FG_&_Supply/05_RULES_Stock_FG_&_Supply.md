# 05_RULES — F-TMP-010

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-01 | Total Req. = Σ Requirement ตามจำนวนเดือนใน config · Stock Total = WH 01 + WPP / RP · ว่าง ≠ 0 (คำนวณฝั่ง server) | FIXED | DEC-04 · DEC-15 (VALID) |
| BR-02 | Cover (เดือน) = Stock Total ÷ (Total Req ÷ req_window_months) · Total Req ว่าง/0 → 0 | FIXED | DEC-04 |
| BR-03 | Repeat Order = Cover < cover_threshold_months → "สั่งผลิต" (สินค้าหลัก) หรือ "สั่งซื้อ" (ถุง/หีบ/วัสดุ) ตามชนิดแถวจาก Product ไม่งั้น "-" · ข้อความเตือน ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-16 (VALID) |
| BR-04 | สัญลักษณ์ Cover 3 ระดับตามเกณฑ์ใน config · ตัวพิมพ์ขาวดำ ตัวหนาเมื่อต่ำกว่าเกณฑ์ · Cover ผิดปกติแสดงตามค่าคำนวณ ไม่บล็อก | CONFIGURABLE [AI-DEFAULT] | DEC-04 · DEC-19 (VALID) |
| BR-05 | Requirement แถววัสดุ = Requirement สินค้าหลัก × ProductBOM.ratio ต่อแถว (ค่าตั้งต้น · ผู้ใช้ปรับได้) | CONFIGURABLE | DEC-04 |
| BR-06 | ตารางน้ำตาล: Requirement (กระสอบ) = Σ ความต้องการของ Item Code เดียวกันในตารางบน ÷ sack_weight_kg · น้ำตาลรวม = Stock Total + จำนวนรอเรียกเข้า · คงเหลือ = รวม − แผนช่วงแรก · ยอดยกมา = คงเหลือ · คงเหลือหลัง = ยอดยกมา − แผนช่วงหลัง · สั่งซื้อ = MAX(แผนช่วงหลัง − ยอดยกมา, 0) · คงเหลือติดลบได้ = เตือน | FIXED | DEC-04 |
| BR-07 | Requirement · Stock · QTY · AVG.Sale · จำนวนรอเรียกเข้า · แผนผลิต เป็นตัวเลข ≥ 0 — ติดลบ/ข้อความ = บล็อก · ว่าง ≠ 0 · ไม่พบ = ว่าง ไม่แสดง #N/A | FIXED [AI-DEFAULT] | DEC-04 · DEC-15 (VALID) |
| BR-08 | Item Code + Pack Size ซ้ำในตารางสินค้า = บล็อก · Item Code ซ้ำในตารางน้ำตาล = บล็อก | FIXED [AI-DEFAULT] | DEC-04 |
| BR-09 | Update ช่องเดียว ค่าเริ่ม = วันที่บันทึก · ไม่นำข้อความวันที่ในเซลล์ A1 ของต้นฉบับมาแสดง | FIXED | DEC-13 (VALID) |
| BR-10 | สินค้า/CTR/Sub-CTR/Type/Pack Size/กก.ต่อกระสอบ อ่านจาก master + snapshot ตอนบันทึก · Stock หาตาม Item Code ของแถวตัวเอง · แสดงเฉพาะแถวที่มี Item Code · ไม่แสดงคอลัมน์ที่ไม่มีป้าย | FIXED | DEC-17 · DEC-18 · DEC-20 (VALID) |
| BR-11 | เกณฑ์ Cover · จำนวนเดือน Requirement · เดือนที่แสดง · ช่วงแผนน้ำตาล อ่านจาก config | CONFIGURABLE | DEC-04 |
| BR-12 | ออกเลขตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-11 |
| BR-13 | ช่องลงชื่อใน PDF = ผู้จัดทำ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤ sign_layout.max_per_row · คำตัดสินตาม role · บล็อกลงชื่อไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-08 |
| BR-14 | PDF: หน้าแรก ≤ page1_max_rows · หน้าถัดไป ≤ next_max_rows · หัวตารางซ้ำ · page_total ตามจริง · ตารางน้ำตาล + ลงชื่อไม่ถูกตัดข้ามหน้า | CONFIGURABLE | DEC-05 · DEC-06 |
| BR-15 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · form_code FM-PRO-08 (ไม่ใช้ชื่อชีต) | FIXED [AI-DEFAULT] | DEC-07 · DEC-14 (VALID) |
| BR-16 | approved ล็อกแก้ไขและยกเลิกไม่ได้ · ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-12 |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | ไม่ผ่านการตรวจสอบ → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-09 — ไม่มีข้อยกเว้น) | FIXED | DEC-09 |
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
| VR-01 | updated_on | required | เลือกวันที่ปรับปรุงข้อมูล |
| VR-02 | lines | ≥1 แถว · Item Code required · ตัวเลข ≥0 และเป็นตัวเลข (DEC-15) · Item Code + Pack Size ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / สินค้านี้มีในรายงานแล้ว |
| VR-03 | sugar | Item Code required · ตัวเลข ≥0 · Item Code ไม่ซ้ำ | กรอกช่องที่มี * ให้ครบ / จำนวนต้องไม่ติดลบ / น้ำตาลนี้มีในรายงานแล้ว |
| VR-04 | assignees | ครบทุกขั้น · ≠ ผู้จัดทำ | กรุณาเลือกผู้พิจารณา |
| VR-05 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-01 | line | Cover ต่ำกว่าเกณฑ์ (เตือน · ขึ้นคำสั่งผลิต/สั่งซื้อ) | รายการต้องสั่งผลิต/สั่งซื้อ |
| VW-02 | sugar | คงเหลือหลังแผนติดลบ (เตือน) | น้ำตาลไม่พอตามแผน ต้องสั่งซื้อเพิ่ม |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-01 | Requirement รวมว่าง/0 | Cover แสดง 0 · ไม่หารศูนย์ | DEC-04 |
| EC-02 | Cover สูงผิดปกติ | แสดงตามค่าคำนวณ ไม่บล็อก | DEC-19 |
| EC-03 | รายการเกินหน้าแรก | PDF เพิ่มหน้าใบต่อ · ตารางน้ำตาล + ลงชื่อหน้าสุดท้าย | DEC-05 · DEC-06 |
| EC-04 | ผู้จัดทำ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-05 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-06 | ตัดสินชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-07 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-11 |
| EC-08 | master สินค้าถูกแก้ภายหลัง | ใช้ snapshot | BR-10 |
| EC-09 | Item Code เดียวกันหลายขนาดบรรจุ | อนุญาต (คีย์ = Item Code + Pack Size) | DEC-04 |
| EC-10 | น้ำตาลคงเหลือหลังแผนติดลบ | แสดงติดลบ + เตือน · สั่งซื้อ = ส่วนที่ขาด | DEC-04 |
| EC-11 | ค่าเดิมเป็น #N/A หรือข้อความ | บล็อก NOT_A_NUMBER · ไม่พบ = ว่าง | DEC-15 |
| EC-12 | น้ำตาลไม่มีความต้องการในตารางบน | Requirement (กระสอบ) = 0 · Cover = 0 | DEC-04 |
| EC-13 | ต้นฉบับมีแถวที่ไม่มี Item Code หรือคอลัมน์ไม่มีป้าย | ไม่แสดง | DEC-17 · DEC-20 |
| EC-14 | วันที่ในเซลล์ A1 ขัดกับ Update มุมขวา | ใช้ Update เดียว | DEC-13 |
| EC-15 | สูตรต้นฉบับอ้างผิดแถว | ระบบหา Stock ตาม Item Code ของแถวตัวเอง | DEC-18 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · NEGATIVE_QTY 422 · NOT_A_NUMBER 422 · DUP_PRODUCT 422 · VALIDATION 422

## §5.7 Security
D7 PII: ชื่อผู้จัดทำ snapshot · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
sfg_cancelled — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
