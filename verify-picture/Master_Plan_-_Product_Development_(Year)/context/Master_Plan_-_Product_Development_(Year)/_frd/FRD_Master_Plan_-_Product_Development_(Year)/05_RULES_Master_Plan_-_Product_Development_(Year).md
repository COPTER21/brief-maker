# 05_RULES — F-TMP-001

## §5.1 Business Rules
| BR | กฎ | อ้าง |
|---|---|---|
| BR-01 | ออกเลข MPD ตอนบันทึกครั้งแรกผ่าน ENG-DOC-NUM · doc_type ปิดใช้ = สร้างไม่ได้ | DEC-13 · FN-02 |
| BR-02 | จำนวนสัปดาห์ของตาราง = PlanConfig.timeline_weeks (config · snapshot ลงแผน) · week_start[n] = timeline_start + 7×(n−1) | DEC-04 |
| BR-03 | timeline_start / week_from / week_to ปัดเป็นวันจันทร์ของสัปดาห์ | FORM_SPEC (WK) |
| BR-04 | สาย DOA resolve ตอนส่งแล้ว freeze (BR-DOA-02) · ผู้จัดทำอยู่ในสายตัวเองไม่ได้ (BR-DOA-04) | DEC-03 |
| BR-05 | ไม่อนุมัติ = กลับร่างเลขเดิม (BR-DOA-03 ตามปกติ — ไม่ใช่ข้อยกเว้น) · เหตุผลบังคับ | DEC-11 |
| BR-06 | Back up Plan บังคับทุกผลิตภัณฑ์ก่อนส่ง (ร่างไม่บังคับ) | DEC-17 |
| BR-07 | อนุมัติครบ → แจ้ง mpd_responsible_assigned ถึงผู้รับผิดชอบหลัก · ยกเลิกระหว่างรอ → mpd_cancelled | NTF_BRIEF |
| BR-08 | ไม่เปลี่ยนค่าในระบบและไม่ส่งต่อระบบอื่น (รหัสงบ = ข้อความอ้างอิง) | DEC-01/02 |

## §5.2 State Machine
| จาก | action | ไป | ใคร |
|---|---|---|---|
| — | บันทึก | draft | Maker |
| draft | ส่งอนุมัติ | pending | owner |
| pending | อนุมัติ (ขั้นสุดท้าย) | approved | assignee ขั้นปัจจุบัน |
| pending | อนุมัติ (ยังไม่ครบ) | pending (ขั้นถัดไป) | assignee ขั้นปัจจุบัน |
| pending | ไม่อนุมัติ | draft | assignee ขั้นปัจจุบัน |
| draft/pending | ยกเลิก | cancelled | owner · admin_role |
approved / cancelled = ปลายทาง (ล็อกแก้ไข)

## §5.3 Permission
| action | owner | approver (ในสาย) | admin_role | อื่น |
|---|---|---|---|---|
| ดู | ✓ | หลังส่ง | ✓ | ✗ (404) |
| แก้ร่าง | ✓ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ขั้นปัจจุบัน | ✗ | ✗ |
| ยกเลิก | ✓ (draft/pending) | ✗ | ✓ | ✗ |

## §5.4 Validation
| VR | เงื่อนไข | ข้อความ | DEC |
|---|---|---|---|
| VR-01 | plan_year 4 หลัก · timeline_start บังคับ · ผลิตภัณฑ์ ≥ 1 | ใส่ปีเป็นตัวเลข 4 หลัก / เลือกสัปดาห์แรก / เพิ่มผลิตภัณฑ์อย่างน้อย 1 รายการ | DEC-06 |
| VR-02 | brand · category · product_name_en · product_type · channel บังคับ | กรอก Brand · Category · Product Name · Type · Channel ให้ครบ | DEC-09 |
| VR-03 | process จากรายการมาตรฐาน · week_to ≥ week_from (บล็อก) | สัปดาห์สิ้นสุดต้องไม่ก่อนสัปดาห์เริ่ม | DEC-19 · DEC-20 |
| VR-04 | บรรทัดงบ: item · account_code · budget_code บังคับ · amount > 0 | บรรทัดงบประมาณต้องมีรายการ รหัสบัญชี รหัสงบ และจำนวนเงินมากกว่า 0 | DEC-15 · DEC-18 |
| VR-05 | target_year ≥ plan_year | ปีเป้าหมายต้องไม่ก่อนปีของแผน | DEC-19 |
| VR-06 | product_name_en ซ้ำในแผน = เตือน | ชื่อซ้ำกับผลิตภัณฑ์อื่นในแผนนี้ — ตรวจอีกครั้ง | DEC-17 |
seq ระบบรันเอง ไม่รับจาก client (DEC-16) · แก้คำสะกดผิดชัดเจนเท่านั้น (DEC-21)

## §5.5 Edge Cases
| EC | กรณี | ผล |
|---|---|---|
| EC-01 | ลำดับซ้ำ (ต้นฉบับ 11 ซ้ำ) | seq ระบบรัน · DEC-16 |
| EC-02 | งบปนในคอลัมน์ Type/Channel/Main Responsible | ตาราง master_plan_budget · DEC-15 |
| EC-03 | แถบเวลาเกินช่วงตาราง | Gantt แสดง → ที่สัปดาห์สุดท้าย · PDF ■ ถึงเดือนสุดท้าย · DEC-19 |
| EC-04 | ชื่อ Process ไม่ตรงมาตรฐาน | ต้องเลือกจากรายการ · DEC-20 |
| EC-05 | ผู้จัดทำถือ role-ceo | slot ว่าง ต้องเลือกคนอื่น (422 ASSIGNEE_IS_OWNER) |
| EC-06 | doc_type MPD ปิดใช้ | 409 DOC_TYPE_INACTIVE · ปุ่มสร้าง disabled |
| EC-07 | ขั้นตอนรวม > print_config.dense_when_rows_over | PDF dense · เกินหน้าเพิ่มหน้า (หัวตารางซ้ำ) · DEC-05..07 |
| EC-08 | แก้ชนกัน | 409 STALE |
