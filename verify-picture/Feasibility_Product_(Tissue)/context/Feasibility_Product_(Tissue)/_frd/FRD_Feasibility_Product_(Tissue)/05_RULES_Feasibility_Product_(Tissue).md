# 05_RULES — F-TMP-005
> รหัสกฎในไฟล์นี้ใช้ 3 หลัก (BR-001 = BRD BR-01) · ค่าคงที่บนกระดาษอ่านจาก config ทุกจุด

## §5.1 Business Rules
| ID | Rule | Tag | ที่มา |
|---|---|---|---|
| BR-001 | ต้นทุนต่อลัง: Net Weight (สูตรม้วน/แผ่น) → Yield ปัดลง → Cost Paper → Total Cost = Paper + ค่าแปรรูป · Total Cost + GP เป้าหมาย (config.target_gp_pct) — คำนวณฝั่ง server | FIXED | DEC-04 |
| BR-002 | THB/unit = Transfer Price ÷ units/ctn ทุกตาราง | FIXED | DEC-14 (VALID) |
| BR-003 | Margin ทุกช่องทางเทียบ Transfer Price ใหม่ของสินค้าแถวนั้น · ออนไลน์ ÷ Pack Per Carton ของแถว · Margin % ÷ Net receive (Net receive ≤ 0 → 0) | FIXED [AI-DEFAULT] | DEC-04 · DEC-13 · DEC-15 · DEC-16 (VALID) |
| BR-004 | VAT (TaxConfig) · GP เป้าหมาย · อัตราสูญเสียพัสดุ · รายการช่องทาง · ขั้นราคา GT (FeasibilityConfig) อ่านจาก config · ค่าขนส่ง WPP-WH ออนไลน์ = Cost Freight ของสินค้า ÷ Pack Per Carton | CONFIGURABLE | DEC-04 · DEC-17 (VALID) |
| BR-005 | สูตร MT Normal/In-store/Mail ตาม 03 FN-01 · In-store เว้นว่าง = ค่าของ Normal · Mail ต่อจาก In-store | FIXED | DEC-04 |
| BR-006 | สูตร GT ตาม 03 FN-01 · คันรถกระบะแสดงอย่างเดียว ไม่คิด Margin | FIXED [AI-DEFAULT] | DEC-20 (VALID) |
| BR-007 | ช่องทางที่ยังไม่มีราคาไม่คิด Margin (แสดง "-") · ตัวหารศูนย์ → 0 ไม่ error | FIXED | DEC-04 · DEC-18 (VALID) |
| BR-008 | ค่าติดลบ / % ≥ หนึ่งเต็ม / หน่วยนับ ≤ 0 = บล็อก · Margin ติดลบ = เตือน (สีแดง) ไม่บล็อก | FIXED [AI-DEFAULT] | DEC-04 · DEC-25 (VALID) |
| BR-009 | สินค้าซ้ำในตารางเดียวกัน · ช่องทาง+หน่วยขายซ้ำในสินค้า = บล็อก · สินค้าตาราง B ต้องมีช่องทางอย่างน้อยหนึ่งแถว | FIXED [AI-DEFAULT] | DEC-04 |
| BR-011 | ใบเดียวใช้วันมีผลชุดเดียวทั้ง 2 ตาราง · วันมีผลใหม่ไม่ก่อนวันมีผลปัจจุบัน | FIXED | DEC-21 (VALID) · DEC-04 |
| BR-012 | สินค้า/แบรนด์/ชื่อ/Category อ่านจาก master + snapshot ตอนบันทึก · สเปกค่าเริ่มจาก master แก้ได้ | FIXED | FORM_SPEC (system) |
| BR-013 | ไม่จำกัดแถว · PDF เติมแถวว่างถึง print_config.min_rows · แบ่งหน้าตาม print_config.page_split | CONFIGURABLE | DEC-05 · DEC-06 |
| BR-014 | ช่องและถ้อยคำตามกระดาษ 1:1 · ไม่เพิ่มช่อง · แก้คำสะกดผิดชัดเจน · "ขอแสดงความนับถือ" คงไว้ · form_code FM-PRO-02 | FIXED [AI-DEFAULT] | DEC-07 · DEC-24 (VALID) |
| BR-015 | GP Baht / MARKETING COST Baht ตาราง B = ราคาหลังหัก · คำนวณลิขสิทธิ์ / Price (EX-VAT) % ไม่บังคับ ไม่เข้าสูตร | FIXED | DEC-22 · DEC-23 (VALID) |
| BR-016 | ต้นทุน (คอลัมน์ที่ต้นฉบับซ่อนตอนพิมพ์) ไม่พิมพ์ · ไม่อยู่ใน CSV · เห็นเฉพาะผู้มีสิทธิ์เห็นใบ | FIXED | DEC-10 · DEC-26 (VALID) |
| BR-DOA-01 | ส่งอนุมัติได้เฉพาะ draft | FIXED | DOA |
| BR-DOA-02 | resolve สายตอนส่งแล้ว freeze | FIXED | DOA |
| BR-DOA-03 | reject → กลับ draft แก้ได้ · ประวัติ append-only (ตรงกับ DEC-09 — ไม่มีข้อยกเว้น) | FIXED | DEC-09 |
| BR-DOA-04 | ผู้นำเสนอพิจารณาใบตัวเองไม่ได้ | FIXED | DOA |
| BR-DOA-05 | ไม่ใช้ (ไม่มีวงเงิน DEC-03) | — | |
| BR-017 | เลขออกตอนบันทึกครั้งแรก · กลับร่างใช้เลขเดิม | FIXED | DEC-11 |
| BR-018 | approved ล็อกแก้ไขและยกเลิกไม่ได้ (แก้ = ทำใบใหม่) | FIXED | DEC-09 |
| BR-019 | ช่องลงชื่อใน PDF = ผู้นำเสนอ + 1 ช่องต่อขั้นที่ตั้งใน DOA (dynamic · ห้าม fix) · แถวละ ≤ sign_layout.max_per_row · คำตัดสินตาม role · บล็อกลงชื่อหน้าสุดท้ายไม่ถูกตัด | FIXED (จำนวน = DOA) | DEC-03 · DEC-08 |
| BR-020 | ไม่เปลี่ยนค่าในระบบ · ไม่ส่งต่อระบบอื่น · แนบไฟล์ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗ | FIXED [AI-DEFAULT] | DEC-01 · DEC-02 · DEC-12 |

## §5.2 State Machine
| จาก | event | ไป | guard |
|---|---|---|---|
| — | save | draft | FN-02 ออกเลข |
| draft | submit | pending(ขั้นแรก) | owner · assignees ครบ |
| pending(n) | approve | pending(n+1) / approved | assignee ขั้น n |
| pending(n) | reject | draft | assignee ขั้น n · เหตุผล |
| draft/pending | cancel | cancelled | owner/admin · เหตุผล · pending → fpt_cancelled |

## §5.3 Permission Matrix
| Action | owner | ผู้พิจารณาขั้นปัจจุบัน | อยู่ในสาย (ไม่ใช่ขั้นปัจจุบัน) | admin role | อื่น |
|---|:-:|:-:|:-:|:-:|:-:|
| ดู draft | ✓ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/approved/cancelled (รวมต้นทุน) | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ | ✗ | ✗ | ✗ | ✗ |
| ตัดสิน | ✗ | ✓ | ✗ | ✗ | ✗ |
| ยกเลิก | ✓ | ✗ | ✗ | ✓ | ✗ |

## §5.4 Validation
| VR | ช่อง | กฎ | ข้อความ |
|---|---|---|---|
| VR-001 | price_year · tp_current_effective · tp_new_effective | required · ปีสี่หลัก · ใหม่ ≥ ปัจจุบัน (DEC-21) | ระบุปี ค.ศ. 4 หลัก / เลือกวันมีผล / วันมีผลราคาใหม่ต้องไม่ก่อนราคาปัจจุบัน |
| VR-002 | products | อย่างน้อยหนึ่ง · ช่อง * ครบ · ≥ 0 · สัดส่วน % น้อยกว่าหนึ่งเต็ม · หน่วยนับ > 0 · Length หรือ L+Sheets (DEC-25) | กรอกช่องที่มี * ให้ครบ / ค่าติดลบ / % ต้องน้อยกว่า 100 / หน่วยต้องมากกว่า 0 / ระบุ Length (สินค้าม้วน) หรือ L + Sheets (สินค้าแผ่น) |
| VR-003 | products (ซ้ำ) | product ไม่ซ้ำใน price_table เดียวกัน | สินค้า {code} ซ้ำในตาราง {MT / GT · ออนไลน์} |
| VR-004 | channels | อย่างน้อยหนึ่งต่อสินค้า online · ช่อง * ครบ · channel+unit ไม่ซ้ำ | สินค้าออนไลน์ต้องมีช่องทางอย่างน้อย 1 แถว / ช่องทาง … ซ้ำในสินค้านี้ / กรอกช่องที่มี * ของช่องทางให้ครบ |
| VR-005 | assignees | ครบทุกขั้น · ≠ ผู้นำเสนอ | กรุณาเลือกผู้พิจารณา |
| VR-006 | reason (reject/cancel) | required | กรุณาระบุเหตุผล |
| VW-001 | margin (ทุกช่องทาง) | ติดลบ (เตือน · DEC-25) | Margin ติดลบ n จุด — … (บันทึก/ส่งได้ ผู้พิจารณาเห็นคำเตือนนี้) |
| VW-002 | price_online_pc | ศูนย์ (เตือน · DEC-18) | ยังไม่มีราคาขาย (Online Per 1 Pc. = 0) |

## §5.5 Edge Cases
| EC | กรณี | ผล | อ้าง |
|---|---|---|---|
| EC-001 | สินค้าตาราง A ไม่มีราคาบางช่องทาง | ช่องทางนั้น "-" ไม่คิด Margin | BR-007 |
| EC-002 | ช่องทางออนไลน์ราคาศูนย์ | Net receive ติดลบ · VW-002 · บันทึกได้ | DEC-18 |
| EC-003 | Price (EX-VAT) = ศูนย์ | ขนส่ง % = 0 ไม่ #DIV/0! | DEC-18 |
| EC-004 | Net receive ≤ 0 | Margin % = 0 · Margin ติดลบในวงเล็บ | BR-003 |
| EC-005 | สินค้า MT/GT หรือช่องทางเกินหน้า | PDF เพิ่มหน้าตาราง A/B · ลงชื่อหน้าสุดท้าย | DEC-05 · DEC-06 |
| EC-006 | ผู้นำเสนอ = ผู้ตรวจสอบ | slot ว่าง ต้องเลือกคนอื่น | BR-DOA-04 |
| EC-007 | DOA แก้ระหว่างรอ | ใช้ snapshot | BR-DOA-02 |
| EC-008 | อนุมัติชนกัน | 409 STALE สถานะไม่เปลี่ยน | |
| EC-009 | doc_type ปิดใช้ | สร้างไม่ได้ 409 DOC_TYPE_INACTIVE | DEC-11 |
| EC-011 | master/config ถูกแก้ภายหลัง | ใช้ snapshot | BR-012 |
| EC-012 | เปลี่ยนตาราง A → B | ราคา MT/GT ไม่เข้าสูตร/ไม่พิมพ์ · เพิ่มช่องทางว่าง | BR-009 |
| EC-013 | In-store เว้นว่าง | ใช้ค่าของ Normal | BR-005 |
| EC-014 | ต้นฉบับอ้าง Transfer Price สินค้าอื่น / Margin = Net receive / THB/unit หาร Pack | ระบบใช้สูตร BR-002/003 (ไม่ลอกความผิดพลาด) | DEC-14 · DEC-15 · DEC-16 · DEC-19 |

## §5.6 Error Catalog
NOT_FOUND 404 · NOT_OWNER 403 · NOT_CURRENT_APPROVER 403 · NOT_DRAFT 409 · NOT_CANCELLABLE 409 · STALE 409 · DOC_TYPE_INACTIVE 409 · ASSIGNEE_REQUIRED 422 · SELF_APPROVAL 422 · REASON_REQUIRED 422 · NEGATIVE_VALUE 422 · PCT_RANGE 422 · UNIT_ZERO 422 · SPEC_SHAPE 422 · DUP_PRODUCT 422 · DUP_CHANNEL 422 · NO_CHANNEL 422 · EFFECTIVE_ORDER 422 · VALIDATION 422

## §5.7 Security
D7 PII: ชื่อผู้นำเสนอ snapshot · Confidential: ต้นทุน (BR-016) · SoD · D9 Audit append-only

## §5.8 Notifications (NTF_BRIEF)
fpt_cancelled — ดู 03 FN-08 · DOA engine ยิง doa_pending/doa_result เอง
