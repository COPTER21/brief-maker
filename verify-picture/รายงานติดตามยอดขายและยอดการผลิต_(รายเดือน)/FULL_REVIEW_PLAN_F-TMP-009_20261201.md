# Full Logic & Functional Review Plan — F-TMP-009

ฟีเจอร์: รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) / FM-PRO-07  
วันที่จัดทำแผน: 1 ธันวาคม 2026  
วัตถุประสงค์: ตรวจเก็บตกหลังขึ้น Production โดยเน้นความถูกต้องทางธุรกิจ, สูตร, สถานะ, สิทธิ์, เอกสาร และการเชื่อมระบบ ไม่ใช่ตรวจ layout ซ้ำ

> เอกสารนี้เป็น **แผนและ checklist สำหรับตรวจจริง** ยังไม่ใช่ผล Pass/Fail ห้ามติ๊กผ่านจากเอกสารเดิมหรือคำบอกว่า tester ผ่าน ต้องได้ผลจากระบบ Production/UAT ที่กำลัง review พร้อมหลักฐานของรอบนี้

## 1. คำตอบสั้น ๆ ว่าควรอิงอะไร

ให้อิง FRD เป็นเกณฑ์ตัดสินหลักตามคำสั่ง PM/BA โดยใช้ลำดับนี้:

1. `05_RULES` — กฎธุรกิจ, state, permission, validation, edge case
2. `03_LOGIC` — สูตรและพฤติกรรมจริงที่ server ต้องทำ
3. `06_TESTS` — acceptance criteria และ deny cases ขั้นต่ำ
4. `02_API` + `04_DB` — ตรวจสิ่งที่ UI อย่างเดียวพิสูจน์ไม่ได้ เช่น idempotency, optimistic lock, RLS, snapshot, audit
5. `07_LOCKED_DECISIONS` — ใช้ยืนยันสิ่งที่ล็อกไว้ แต่จุดที่เป็น `[AI-DEFAULT]` ต้องระวังว่าอาจยังไม่ใช่มติธุรกิจที่ลูกค้ายืนยัน
6. BRD/ต้นฉบับ Excel/PDF — ใช้ประกอบและตรวจความสมเหตุสมผล ไม่ใช้ล้ม FRD เองโดยพลการ

ถ้าระบบทำไม่ตรง FRD = defect candidate. ถ้าระบบตรง FRDแต่ไม่สมเหตุสมผลทางธุรกิจ = requirement concern / change request ไม่ควรเปิดเป็น bug จน PM/BA ตัดสิน

## 2. สิ่งที่ไม่ควรเสียเวลาตรวจซ้ำเป็นหลัก

- ความสวยงาม, spacing, สีทั่วไป และ layout ที่ PM/BA ยืนยันว่าปรับแล้ว
- การไล่ทุก test case เดิมแบบ blind rerun โดยไม่ตรวจข้อมูลหลังบ้าน
- การกด happy path เพียงใบเดียวแล้วสรุปว่าฟีเจอร์ถูก

ยังต้องมอง UI เฉพาะเมื่อ UI ทำให้ logic ผิด เช่น ปุ่มที่ไม่ควรเห็น, ค่าเตือนหาย, ตัวเลขปัดผิด, ช่อง disabled ผิดสถานะ, PDF/CSV แสดงข้อมูลไม่ตรงระบบ

## 3. ข้อที่ต้องให้ PM/BA ยืนยันก่อนใช้ตัดสิน Bug

| ID | ประเด็น | สิ่งที่เอกสารบอก | ความเสี่ยง | คำตอบที่ต้องได้ |
|---|---|---|---|---|
| Q-01 | ความหมาย `%Dif` | FRD กำหนด `Actual ÷ Requirement`; 300 กับ 174 = 58% | ผู้ใช้อาจเข้าใจว่าเป็น `(Actual-Requirement)÷Requirement` = -42% | ยืนยันว่า label `%Dif` ตั้งใจให้ 100% = เท่ากับแผนจริงหรือไม่ |
| Q-02 | ยอดผลิตติดลบ | DEC-14 เขียนว่า “ไม่บังคับ ≥ 0” แต่ BR-05, DEC-16, DB constraint และ validation บอกว่าต้อง ≥ 0 | Expected result ขัดกันโดยตรง | ยอดผลิตติดลบต้อง block หรือยอมรับ |
| Q-03 | มติ AI-DEFAULT | FRD 07 ระบุ DEC หลายข้อเป็น AI-DEFAULT และ OQ-02 รอลูกค้ายืนยัน | ระบบอาจตรง FRD แต่ไม่ตรงธุรกิจจริง | ลูกค้า/BA sign-off มติ DEC-01..19 แล้วหรือยัง |
| Q-04 | รหัสและ role จริง | Overview เดิมมี OQ เรื่อง feature code, admin role, role-line-manager, SPM | สิทธิ์/เลขเอกสาร production อาจผูกผิด master | รหัสจริงและ role mapping ที่ production ใช้คืออะไร |
| Q-05 | แหล่ง Actual/Requirement | FRD ระบุกรอกเองและไม่ดึง Sales history อัตโนมัติ; import เป็น out of scope | ผู้ใช้อาจคาดว่าตัวเลขมาจากระบบขาย/ผลิต | ยืนยันเจ้าของข้อมูลและขั้นตอน reconcile กับ source จริง |
| Q-06 | ยอดรวมเมื่อ Requirement ว่างทั้งหมด | ช่องรายเดือน null ≠ 0 แต่ `total_req` ใน DB เป็น non-null | ผลรวมอาจกลายเป็น 0 แล้วทำให้ความหมาย “ยังไม่มีแผน” หาย | TOTAL ควรว่างหรือ 0 เมื่อทุกเดือนว่าง |
| Q-07 | config เปลี่ยนระหว่าง Draft | FRD บอก snapshot ตอนบันทึก แต่ไม่ชัดว่า edit/save ใหม่ refresh snapshot หรือคงค่าแรก | ใบเดียวอาจคำนวณด้วยคนละ config | กำหนด snapshot ณ save ครั้งแรก, save ล่าสุด หรือ submit |

ถ้ายังไม่ได้คำตอบ ให้ทดสอบและบันทึก Actual ได้ แต่ผลของเคสนั้นเป็น `BLOCKED – requirement conflict` ไม่ใช่ Fail

## 4. Business sense — เรื่องที่ต้องเข้าใจให้ตรงก่อนเทส

- รายงานนี้เป็น “เอกสาร snapshot” ไม่ใช่ dashboard สด: ชื่อสินค้า, pack size, config, ผู้จัดทำ และสายอนุมัติต้องคงค่าตามจังหวะที่ FRD กำหนด ไม่ควรเปลี่ยนตาม master ย้อนหลัง
- `Period`, `เดือนที่แสดง`, และ `cutoff` เป็นคนละความหมาย จึงตั้งไม่ตรงกันได้ตาม FRD จุดนี้ดูแปลกแต่ไม่ใช่ bug เว้นแต่ PM/BA เปลี่ยนกฎ
- Requirement ว่างไม่เท่ากับ 0: ว่าง = ยังไม่มีแผน; 0 = มีแผนเป็นศูนย์ ทั้งสองกรณีไม่แสดง %Dif แต่ความหมายทางธุรกิจไม่เหมือนกัน
- ค่า %Dif ใน FRD เป็น achievement ratio: 100% = ตามแผน, 58% = ทำได้ 58% ของแผน, 2,355% = สูงกว่าแผนมาก ไม่ใช่ variance แบบบวก/ลบ
- Average หารด้วยจำนวนเดือน N เต็ม แม้บางเดือนว่าง เพราะ FRD กำหนดให้ช่องว่างนับเป็น 0
- รายงานซ้ำเป็น warning ไม่ใช่ blocking rule จึงต้องตรวจว่าผู้ใช้ยังบันทึกต่อได้และเห็นเลขใบเดิม
- Approved เป็น immutable: ห้ามแก้, ห้ามยกเลิก, ไม่เปลี่ยนตาม master/config และต้องมี approved PDF ที่เก็บไว้จริง

## 5. เตรียมก่อนทดสอบ

### 5.1 Environment และความปลอดภัย

- ใช้บัญชี/tenant ทดสอบใน Production ที่ได้รับอนุญาต หรือ UAT build เดียวกับ Production
- ห้ามยกเลิก/อนุมัติเอกสารธุรกิจจริง ใช้เอกสารที่สร้างเพื่อ review และตั้ง prefix/หมายเหตุอ้างอิงรอบทดสอบถ้าระบบรองรับ
- เตรียมผู้ใช้ 5 แบบ: owner A, owner B, approver step 1, approver step 2, admin และ outsider ต่าง tenant ถ้าทำได้
- เตรียมสิทธิ์ดู API response, audit log, notification log และ document store กับ Dev/DBA อย่างน้อยช่วงเวลาทดสอบ
- จด environment, build/commit, tenant, config version, DOA version, doc type version และเวลาทดสอบ

### 5.2 ชุดข้อมูลเลขที่คำนวณด้วยมือได้

| Dataset | Requirement | Actual | Expected |
|---|---:|---:|---|
| F1 on-plan | 100 | 100 | %Dif 100% |
| F2 under | 300 | 174 | %Dif 58% |
| F3 over | 4 | 94.2 | %Dif 2,355% |
| F4 zero plan | 0 | 50 | %Dif ว่าง + warning |
| F5 missing plan | ว่าง | 50 | %Dif ว่าง + warning และต้องยังแยกจาก 0 ได้ |
| F6 missing actual | 100 | ว่าง | %Dif ว่าง ไม่มีสี |
| F7 decimal | 3 | 1 | ตรวจค่าจริง 33.333…% และกติกาปัดบน UI/PDF/CSV |

ชุด Average: Actual ปีก่อนเดือนละ 100 ทั้ง 12 เดือน, Actual ปีแผน Jan–Mar เดือนละ 150, cutoff Mar. Expected: P3M=150, P6M=125, P9M≈116.67, P12M=112.5, total ปีก่อน=1,200

### 5.3 หลักฐานขั้นต่ำต่อเคส

- ภาพก่อนทำ + หลังทำที่เห็นเลขเอกสาร, actor, status และค่าที่เกี่ยวข้อง
- request/response หรือ network trace สำหรับเคสสูตร, permission, stale, idempotency และ validation
- PDF/CSV ที่ดาวน์โหลดจริง ไม่ใช่ preview อย่างเดียว
- audit/notification/document-store evidence สำหรับ cross-module
- เวลาและ user ที่ใช้ เพื่อค้น log ซ้ำได้

## 6. ลำดับการทดสอบที่แนะนำ

ทำเป็น 6 session เพื่อไม่ให้ข้อมูลปนกัน:

1. สูตรและ validation — owner A, ใบร่างใหม่
2. snapshot และ duplicate — owner A/B, master/config ควบคุมได้
3. approval/state/audit — owner + approver 1/2 + admin
4. permission/security — ทุก persona และ direct URL/API
5. PDF/CSV/attachment/notification — ใช้ใบ approved/cancelled ที่สร้างในรอบนี้
6. resilience/concurrency — duplicate click, stale version, retry, service failure

## 7. Checklist รายละเอียด

สถานะที่ใช้: `PASS` = เห็นผลตรง FRD พร้อมหลักฐาน, `FAIL` = ผลตรงข้ามชัดเจน, `BLOCKED` = ทำไม่ได้/requirement ขัดกัน, `N/A` = อยู่นอก scope พร้อมเหตุผล

### A. สูตรและความถูกต้องของข้อมูล — P0/P1

| ID | วิธีทดสอบ | Expected ตาม FRD | Result/Evidence |
|---|---|---|---|
| A01 | Requirement 300, Actual 174 | %Dif = 58% ทั้งบนจอ หลัง save เปิดใหม่ API และ PDF | ☐ |
| A02 | Requirement 100, Actual 100 | %Dif = 100%; สี/ระดับตาม config | ☐ |
| A03 | Requirement 4, Actual 94.2 | แสดงประมาณ 2,355%; ไม่ overflow/ตัดเป็น 100 | ☐ |
| A04 | Requirement ว่าง, Actual 50 | %Dif ว่าง, warning ACTUAL_NO_REQ, save ได้ | ☐ |
| A05 | Requirement 0, Actual 50 | %Dif ว่าง, warning, ไม่มี divide-by-zero/Infinity/NaN | ☐ |
| A06 | Requirement 100, Actual ว่าง | %Dif ว่างและไม่มีสี | ☐ |
| A07 | กรอกค่าทศนิยม 1/3 | ค่า server เป็นแหล่งจริง; UI/PDF/CSV ปัดสอดคล้องกัน | ☐ |
| A08 | ใส่ actual ปีก่อน=100 ×12, ปีแผน Jan–Mar=150, cutoff Mar | P3/P6/P9/P12 และ total ตรงค่าชุด Average | ☐ |
| A09 | cutoff Jan โดยเดือน Feb–Mar มี Actual | Avg. ไม่นับข้อมูลหลัง cutoff | ☐ |
| A10 | cutoff Jan และข้อมูลย้อนหลังข้ามปี | window ต่อจาก Jan ย้อนเข้า Dec ปีก่อนถูกต้อง | ☐ |
| A11 | มีเดือนว่างใน window | ช่องว่างนับ 0 แต่ยังหารด้วย N เต็ม | ☐ |
| A12 | Requirement/Actual หลายเดือนรวมกัน | total_req, total_actual, total_pct ตรงผลรวม server | ☐ |
| A13 | ทุก Requirement ว่าง | บันทึก actual result และรอ Q-06; ต้องไม่แอบเปลี่ยนช่องรายเดือนเป็น 0 | ☐ |
| A14 | Requirement 0 บางเดือน + มีค่าเดือนอื่น | total_pct ใช้ยอดรวมถูก ไม่หารรายเดือนผิด | ☐ |
| A15 | กรอกยอดผลิตทุกเดือน | ระบบเก็บได้ทุกเดือน; PDF แสดงเฉพาะเดือนแรกของกลุ่ม | ☐ |
| A16 | เปลี่ยน show_from_month | month labels, data column mapping, total และ PDF ไม่เลื่อนเดือนผิด | ☐ |
| A17 | ตั้ง show_from เดือนปลายปีที่จำนวน print_months ล้นปี | ตัวเลือกถูกจำกัดหรือ server block | ☐ |
| A18 | ตรวจ threshold ที่ต่ำกว่า/เท่ากับ/สูงกว่าขอบทุกระดับ | boundary `>30, ≥21, ≥11, ≥6` ทำงานตาม config ไม่ off-by-one | ☐ |

### B. Validation และ warning

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| B01 | ไม่กรอก header required ทีละช่อง | block และชี้ช่อง plan year, area, period from/to, updated_on, show_from, cutoff | ☐ |
| B02 | ไม่มี line / line ไม่มี Item Code | block; ต้องมีอย่างน้อย 1 line | ☐ |
| B03 | Period from > to | 422 PERIOD_RANGE; UI แสดงข้อความถูก | ☐ |
| B04 | Period ไม่ตรงเดือนที่แสดง | save ได้ตาม DEC-12 | ☐ |
| B05 | Item Code ซ้ำ 2 แถว | block DUP_PRODUCT ทั้ง UI และ server | ☐ |
| B06 | ค่าติดลบใน Requirement/Actual/Actual ปีก่อน | block NEGATIVE_QTY | ☐ |
| B07 | ค่าติดลบในยอดผลิต | ใช้ผล Q-02 ตัดสิน; จนกว่าจะยืนยันให้ BLOCKED | ☐ |
| B08 | ตัวอักษร, space, `1,000`, scientific notation, ค่ามากเกิน precision | ผลตรง input contract; ห้าม parse เงียบจนเลขผิด | ☐ |
| B09 | area_code ที่ไม่อยู่ config ผ่าน direct API | 422 VALIDATION; ห้ามเชื่อเฉพาะ dropdown | ☐ |
| B10 | รายงานซ้ำ area+plan year+show month | warning บอกเลขใบเดิม แต่ save ได้ | ☐ |
| B11 | รายงานซ้ำแต่ Period ต่างกัน | ยัง warning เพราะ key ซ้ำไม่รวม Period | ☐ |
| B12 | ยกเลิกใบเดิมแล้วสร้าง key เดิม | ไม่เตือนจากใบ cancelled | ☐ |
| B13 | สร้างซ้ำพร้อมกันสอง browser | ไม่เกิด crash/เลขซ้ำ; warning semantics ยังอธิบายได้ | ☐ |

### C. Master, config และ snapshot

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| C01 | เลือกสินค้า | CTR, Status, Item Code, Description, Pack Size มาจาก Product Master และ read-only | ☐ |
| C02 | บันทึกร่างแล้วแก้ชื่อ/pack ใน master | ใบเดิมยังแสดง snapshot เดิม; ใบใหม่ได้ค่าใหม่ | ☐ |
| C03 | Product ถูก inactive หลังบันทึกร่าง | ใบเดิมยังเปิดได้และข้อมูลไม่หาย; พฤติกรรม edit ต้องบันทึก actual | ☐ |
| C04 | เปลี่ยน avg_windows/dif_thresholds แล้วเปิดใบเดิม | ผลเดิมไม่เปลี่ยนย้อนหลังตาม config_snapshot | ☐ |
| C05 | เปลี่ยน config แล้ว edit/save ร่างเดิม | บันทึก actual เทียบ Q-07; ห้ามสรุป bug จน BA ตัดสิน snapshot timing | ☐ |
| C06 | Organization name/logo เปลี่ยนหลังออกเลข | header_snapshot ของใบเดิมไม่เปลี่ยน; ใบใหม่ใช้ค่าใหม่ | ☐ |
| C07 | ผู้จัดทำเปลี่ยนชื่อ/ตำแหน่ง/แผนก | ใบเดิมเก็บ employee snapshot; audit actor ยัง trace ได้ | ☐ |

### D. เลขเอกสาร, Save และความทนทาน

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| D01 | Save ครั้งแรก | ออกเลขผ่าน ENG-DOC-NUM รูปแบบ SPM ตาม config | ☐ |
| D02 | กด Save ซ้ำ/ดับเบิลคลิกด้วย Idempotency-Key เดิม | ได้เอกสารเดียว เลขเดียว ไม่มีแถวซ้ำ | ☐ |
| D03 | retry หลัง client timeout | ไม่สร้างเอกสารหรือเลขซ้ำ | ☐ |
| D04 | edit/save หลายครั้ง | ใช้เลขเดิม; version เพิ่มตามจริง | ☐ |
| D05 | reject กลับร่างแล้ว save/submit ใหม่ | ใช้เลขเดิม | ☐ |
| D06 | ปิด doc_type SPM แล้วสร้างผ่าน UI/API | ปุ่ม disabled/แถบแจ้ง และ API 409 DOC_TYPE_INACTIVE | ☐ |
| D07 | สอง browser แก้ draft version เดียวกัน | คนหลังได้ 409 STALE; ข้อมูลคนแรกไม่ถูกทับ | ☐ |
| D08 | ส่ง POST เดิมด้วย Idempotency-Key เดิมแต่ body ต่าง | ระบบไม่สร้างผลลัพธ์ขัดแย้ง; เก็บหลักฐาน behavior | ☐ |

### E. State machine และ DOA

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| E01 | draft → submit | ได้ pending step 1 เฉพาะเมื่อ assignee ครบ | ☐ |
| E02 | submit ใบที่ไม่ใช่ draft ผ่าน API | 409 NOT_DRAFT | ☐ |
| E03 | เลือก owner เป็น approver | ไม่มีใน list และ API 422 SELF_APPROVAL | ☐ |
| E04 | ไม่เลือก approver | block 422 ASSIGNEE_REQUIRED | ☐ |
| E05 | DOA 2 ขั้น approve step 1 | ยัง pending, step 2 กลายเป็น current, ยังไม่ approved | ☐ |
| E06 | คน step 2 พยายามอนุมัติก่อน step 1 | ไม่มีปุ่มและ API 403 NOT_CURRENT_APPROVER | ☐ |
| E07 | approve ขั้นสุดท้าย | status approved, approved_at/by ถูก, สร้าง approved_final | ☐ |
| E08 | reject โดยไม่ใส่เหตุผล | block REASON_REQUIRED | ☐ |
| E09 | reject พร้อมเหตุผล | กลับ draft, เลขเดิม, เห็น returned reason/banner | ☐ |
| E10 | submit ใหม่หลัง reject | resolve DOA ใหม่; chain เดิมย้าย audit และไม่หาย | ☐ |
| E11 | เปลี่ยน DOA กลางหลัง submit | pending ใบเดิมใช้ chain snapshot เดิม | ☐ |
| E12 | approve พร้อมกันสองหน้าต่าง | หนึ่งครั้งสำเร็จ อีกครั้ง 409 STALE; ไม่มี approve ซ้ำ | ☐ |
| E13 | owner ยกเลิก draft พร้อมเหตุผล | cancelled | ☐ |
| E14 | owner/admin ยกเลิก pending | cancelled, pending step เป็น skipped, แจ้ง current approver | ☐ |
| E15 | ยกเลิกโดยไม่มีเหตุผล | block REASON_REQUIRED | ☐ |
| E16 | ยกเลิก approved | ไม่มีปุ่มและ API 409 NOT_CANCELLABLE | ☐ |
| E17 | แก้ approved | ไม่มีปุ่มและ API ปฏิเสธ; ค่า/PDF ไม่เปลี่ยน | ☐ |
| E18 | กด action ซ้ำหลัง cancelled | status ไม่เปลี่ยนและ audit ไม่ซ้ำผิดธรรมชาติ | ☐ |

### F. Permission, tenant isolation และข้อมูลรั่ว

| ID | Actor/วิธี | Expected | Result/Evidence |
|---|---|---|---|
| F01 | owner A เปิด draft owner B จาก direct URL | 404 NOT_FOUND ไม่เปิดเผยว่ามีเอกสาร | ☐ |
| F02 | approver เปิด draft ก่อน submit | 404 NOT_FOUND | ☐ |
| F03 | approver ใน chain เปิด pending/approved | ดูได้ | ☐ |
| F04 | approver ที่ไม่ใช่ current กด decide ผ่าน API | 403 NOT_CURRENT_APPROVER | ☐ |
| F05 | outsider นอก chain เปิด pending/approved | 404 NOT_FOUND | ☐ |
| F06 | admin list/detail | เห็นทุกใบใน tenant ตาม role | ☐ |
| F07 | admin edit draft ของ owner | ห้ามแก้ตาม permission matrix | ☐ |
| F08 | admin cancel draft/pending | ทำได้เมื่อมีเหตุผล | ☐ |
| F09 | owner พยายามตัดสินเอกสารตัวเอง | ห้าม | ☐ |
| F10 | user tenant B เดา UUID/เลขเอกสาร tenant A | ไม่เห็น list/detail/PDF/attachment/CSV; ต้อง 404/deny | ☐ |
| F11 | เปลี่ยน query filter/page/size/sort ผิดรูปแบบ | ไม่ bypass visibility และไม่คืนข้อมูลเกินสิทธิ์ | ☐ |
| F12 | เปิด PDF/attachment URL ตรงหลัง session หมดอายุ | ต้อง auth และตรวจสิทธิ์ใหม่ | ☐ |

### G. List, Search, Filter และ CSV

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| G01 | ค้นเลขที่, ผู้จัดทำ, พื้นที่, สินค้า | ผลตรงคำค้นและยังถูก permission filter | ☐ |
| G02 | filter status/area/year/mine_to_act ร่วมกัน | AND semantics ถูก; reset กลับค่าเดิม | ☐ |
| G03 | pagination + sort ขณะข้อมูลมีการเพิ่ม | ไม่ซ้ำ/ไม่หายอย่างผิดปกติ; count สอดคล้อง | ☐ |
| G04 | export CSV หลังตั้ง filter | export เฉพาะผลตาม filter และสิทธิ์ | ☐ |
| G05 | ใบหนึ่งมี 3 สินค้า | CSV มี 3 แถว ไม่ใช่ 1 แถวต่อเอกสาร | ☐ |
| G06 | ตรวจ column CSV | มีเดือนที่แสดง, TOTAL, Avg. และ encoding ภาษาไทยถูก | ☐ |
| G07 | ช่อง null เทียบ 0 ใน CSV | ไม่ทำให้ความหมายว่างกับศูนย์สูญหาย | ☐ |
| G08 | ตัวเลข/วันที่ใน CSV เปิดด้วย Excel | ไม่กลายเป็น scientific/date ผิด และไม่มี CSV injection จากข้อความ master | ☐ |

### H. PDF และเอกสารเก็บถาวร

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| H01 | PDF draft/pending/approved/cancelled | status/watermark/ข้อมูลตรง state และข้อมูลในระบบ | ☐ |
| H02 | 1, page1_max_rows, +1, และ 103+ lines | แบ่งหน้าถูก, ไม่ตกแถว, ไม่ซ้ำ, header ทุกหน้า | ☐ |
| H03 | ตรวจ page n/N | เลขหน้าตรงจำนวนหน้าจริง | ☐ |
| H04 | ตรวจ signature block | อยู่หน้าสุดท้าย ไม่ถูกตัดกลางหน้า | ☐ |
| H05 | DOA 1/2/6 ขั้น | ช่องลงชื่อ = maker + จำนวนขั้น; 6 ขั้นจัดสองแถวตาม config | ☐ |
| H06 | ตรวจคำตัดสินแต่ละ role | ใช้ decision_words ของ role/default ถูก | ☐ |
| H07 | ตรวจข้อมูลหน้าแรก | Period, Area, Update, plan year, form code FM-PRO-07 ถูก | ☐ |
| H08 | ตรวจเดือนและยอดผลิต | แสดง print_months จาก show_from; produced เฉพาะเดือนแรก | ☐ |
| H09 | ตรวจ null/0/จำนวนมาก/ทศนิยม | format ถูก ไม่มี `null`, `NaN`, `Infinity`, #### | ☐ |
| H10 | ตรวจเลขช่วยคำนวณ | ไม่เห็น 22/25/28/Jan=13 หรือ helper number ใด | ☐ |
| H11 | approve แล้วเปลี่ยน master/config | approved_final เดิมต้อง byte/content ไม่เปลี่ยน | ☐ |
| H12 | เทียบ preview กับ server PDF | ค่าหลักและจำนวนแถวตรงกัน | ☐ |

### I. Attachment, notification, storage และ audit

| ID | วิธีทดสอบ | Expected | Result/Evidence |
|---|---|---|---|
| I01 | แนบไฟล์ชนิด/ขนาดที่อนุญาต | upload/download ได้และผูก ref SPM ถูกใบ | ☐ |
| I02 | ไฟล์ชนิดไม่รองรับ/เกินขนาด | block ตาม Document Center; เอกสารหลักไม่เสีย | ☐ |
| I03 | upload fail/timeout แล้ว retry | ไม่เกิด attachment ซ้ำ/ค้างแบบมองไม่เห็น | ☐ |
| I04 | user ไม่มีสิทธิ์เดา attachment ID | download ไม่ได้ | ☐ |
| I05 | cancel pending | event `spm_cancelled` ถึง current approver เพียงกลุ่มที่กำหนด | ☐ |
| I06 | DOA notification | `doa_pending/doa_result/doa_escalate` ยิงจาก DOA engine ไม่ซ้ำจาก feature | ☐ |
| I07 | approve ขั้นสุดท้าย | Document Store มี `approved_final` ของ report/doc no ถูกใบ | ☐ |
| I08 | approve | ไม่ยิง `spm.approved` ไประบบวางแผนผลิตตาม DEC-02 | ☐ |
| I09 | ทุก write | audit มี action, actor, time, note/version ที่ trace ได้ | ☐ |
| I10 | พยายามแก้/ลบ audit ผ่าน UI/API/DB role ปกติ | ทำไม่ได้; audit append-only | ☐ |
| I11 | reject แล้ว submit ใหม่ | ประวัติ chain เก่า, เหตุผล reject, chain ใหม่อยู่ครบตามลำดับ | ☐ |
| I12 | cancel reason/PII | แสดงเฉพาะผู้มีสิทธิ์และไม่รั่วผ่าน list/CSV/log ที่ไม่ควรเห็น | ☐ |

### J. Failure recovery และความเสี่ยง Production

| ID | สถานการณ์ | Expected | Result/Evidence |
|---|---|---|---|
| J01 | Product/DOA/Doc Number service timeout ตอน save/submit | transaction ไม่ค้างครึ่งเดียว; retry ได้อย่างปลอดภัย | ☐ |
| J02 | PDF render/store fail ตอน final approve | ไม่ควรได้ approved ที่ไม่มี approved_final โดยไร้ recovery/alert | ☐ |
| J03 | Notification fail ตอน cancel | cancel state ไม่ย้อนผิด; มี retry/monitoring ตาม platform | ☐ |
| J04 | network หลุดหลัง user กด action | refresh แล้วเห็น state จริง; กดซ้ำไม่สร้างผลซ้ำ | ☐ |
| J05 | line จำนวนมาก 103+ | save/open/edit/PDF/CSV จบในเวลารับได้และข้อมูลครบ | ☐ |
| J06 | สอง tenant ใช้เลข sequence เวลาเดียวกัน | unique ต่อ tenant ตาม config; ไม่ชนและไม่รั่ว | ☐ |
| J07 | ปี พ.ศ./ค.ศ. และ timezone | plan year/doc no/date display ตรงกติกาเดียวกันทุกหน้า/PDF/CSV/audit | ☐ |

## 8. Smoke flow ที่ควรเล่นอย่างน้อย 5 เส้น

### Flow 1 — สูตรครบและอนุมัติสำเร็จ

Owner สร้างใบ 3 สินค้าด้วย F1/F2/F4 → ตรวจสูตร/total/avg → save → submit DOA 2 ขั้น → approve 1 → approve 2 → ตรวจ approved_final, audit, PDF, lock และ CSV

### Flow 2 — Reject แล้วแก้ส่งใหม่

Owner สร้าง → submit → approver reject พร้อมเหตุผล → owner เห็น banner/เลขเดิม → แก้ตัวเลข → submit ใหม่หลัง DOA master เปลี่ยน → ตรวจ chain เก่าใน audit และ chain ใหม่ถูก resolve

### Flow 3 — Duplicate และ Cancel

สร้างใบ A → สร้างใบ B key ซ้ำให้เกิด warningแต่บันทึกได้ → cancel B ระหว่าง pending → ตรวจ notification → สร้างใบ C key เดิมและตรวจว่าระบบไม่นับ B ที่ยกเลิก แต่ยังเตือนจาก A

### Flow 4 — Permission attack

ใช้ owner B/outsider/tenant B เปิด URL, PDF, CSV, attachment และยิง decide/cancel ของใบ owner A โดยตรง → ต้อง deny ตาม matrix โดยไม่รั่วข้อมูล

### Flow 5 — Concurrency และ retry

เปิด draft เดียวกัน 2 browser → save browser A → save B ด้วย version เก่า → ต้อง STALE → ทดสอบ double-submit/double-approve ด้วย idempotency key และตรวจ DB/audit ว่ามีผลครั้งเดียว

## 9. เกณฑ์จัดระดับสิ่งที่พบ

| Severity | ใช้เมื่อ |
|---|---|
| Critical | ข้าม tenant/สิทธิ์, ข้อมูลหาย/ทับ, audit ถูกแก้, อนุมัติข้ามขั้น, เอกสารจริงเสียหายกว้าง |
| High | สูตร/total/avg/%Dif ผิด, เลขซ้ำ, approved แก้ได้, PDF approved ไม่ตรงข้อมูล, duplicate side effect, chain ผิด |
| Medium | validation/warning/search/filter/CSV/notification ผิดแต่มีทางเลี่ยงและไม่ทำให้ตัวเลขหลักผิด |
| Low | ข้อความ, format, layout เล็กน้อยที่ไม่ทำให้เข้าใจ logic ผิด |
| Requirement concern | ระบบตรง FRD แต่กฎไม่สมเหตุสมผลหรือ FRD ขัดกัน เช่น Q-01/Q-02 |

## 10. รูปแบบบันทึก defect

ทุก defect ต้องมี:

- ID, severity, FRD reference, environment/build, actor/tenant
- precondition และ test data ที่เป็นตัวเลขจริง
- steps สั้นและทำซ้ำได้
- expected ตามข้อความ FRD พร้อมเลข section/rule
- actual ที่เห็นจริง
- screenshot + request/response + doc no + timestamp
- ผลกระทบธุรกิจ เช่น “ยอดเฉลี่ยต่ำเกินจริง ทำให้วางแผนผลิตขาด” ไม่ใช่แค่ “ตัวเลขผิด”
- reproducibility และข้อมูล cleanup

ตัวอย่าง Expected ที่ดี: “BR-03 กำหนด P6M = ผลรวม 6 เดือนถึง cutoff ÷ 6; ชุดข้อมูลนี้ควรได้ 125.00”  
ตัวอย่าง Actual ที่ดี: “ระบบแสดง 150.00 เพราะหารเฉพาะ 3 เดือนที่มีค่า”

## 11. เกณฑ์ปิด Review

ห้ามสรุปว่า “ผ่านทั้งหมด” จนกว่า:

- P0/P1 ทุกข้อมีผลและหลักฐาน หรือมี PM/BA accept risk เป็นลายลักษณ์อักษร
- AC-01..14 และ deny TC-D01..D07 ถูกตรวจบน build ปัจจุบัน
- Q-01..Q-07 ได้คำตอบหรือระบุ BLOCKED ชัดเจน
- สูตรมี independent calculation ไม่ใช่เทียบ UI กับ PDF ที่อาจใช้ logic ผิดชุดเดียวกัน
- permission ถูกยิง direct API/URL ไม่ใช่ดูแค่ปุ่มซ่อน
- approved_final, audit, notification และ snapshot มีหลักฐานหลังบ้าน
- ระบุสิ่งที่ไม่ได้ตรวจ เช่น multi-tenant, config change, load 103 rows หากไม่มีสิทธิ์/เครื่องมือ

## 12. สรุปคำแนะนำเชิงปฏิบัติ

ถ้ามีเวลาจำกัด ให้ทำตามลำดับนี้:

1. Q-01/Q-02 + สูตร A01–A18
2. approval/state E01–E18
3. permission F01–F12
4. numbering/concurrency D01–D08
5. snapshot C01–C07
6. PDF/CSV H/G
7. notification/storage/audit I
8. resilience J

รอบนี้ควรถือว่าหน้าที่ของ reviewer คือพิสูจน์ว่า “ตัวเลขและสถานะเชื่อถือได้เมื่อเจอสถานการณ์จริง” ไม่ใช่พิสูจน์เพียงว่าหน้าจอกดได้ครบ
