# แผน Full Logic Review — ใบแจ้งพบสินค้ามีปัญหา

Feature: `F-TMP-011` / Product Problem Notice (PPN)  
ฐานอ้างอิงหลัก: FRD v1.0 ใน `context/ใบแจ้งพบสินค้ามีปัญหา/_frd/FRD_ใบแจ้งพบสินค้ามีปัญหา/`  
วัตถุประสงค์: ตรวจ logic, สิทธิ์, state transition, integration และความถูกต้องเชิงธุรกิจของระบบจริงหลังขึ้น production  
สถานะเอกสารนี้: แผนตรวจ ไม่ใช่ผลรับรองผ่าน/ไม่ผ่าน

## 1. ข้อสรุปก่อนเริ่ม

ให้ยึด FRD เป็น acceptance contract หลักตามที่ PM/BA ระบุ โดยอ่านตามลำดับนี้:

1. `05_RULES` — กฎ, state, permission, validation, edge case
2. `03_LOGIC` — ผลที่ระบบต้องทำจริงและ side effect
3. `06_TESTS` — acceptance criteria และ deny cases
4. `02_API` / `04_DB` — ใช้ตรวจเมื่อ UI ดูเหมือนถูกแต่สงสัยว่าฝั่ง server หรือข้อมูลผิด
5. `07_LOCKED_DECISIONS` — ใช้ตัดสินกรณีที่คนตีความไม่ตรงกัน

อย่าใช้ผล `e2e 21/21` ใน context เป็นหลักฐาน production เพราะ RUN_LOG ระบุว่าเป็นการทดสอบ HTML prototype ด้วย mock (`window.__QA__`, `MOCK_DOA_RESOLVED`) ไม่ได้พิสูจน์ API, DB, RLS, DOA, Notification หรือ Document Store ของระบบจริง

เอกสารเดิมมี 11 มติที่ติด `AI-DEFAULT` และเคยระบุว่าต้องให้ลูกค้ายืนยันก่อน UAT จึงควรขอ PM/BA ยืนยันเพียงว่า FRD v1.0 คือ baseline ที่อนุมัติจริงแล้ว ไม่ต้องเปิด scope ใหม่ระหว่างรันทดสอบ หาก production ต่างจาก FRD ให้บันทึกเป็น “spec mismatch / ต้องขอคำตัดสิน” ก่อนเรียกเป็น bug

## 2. ขอบเขตที่ต้องพิสูจน์

การ review รอบนี้ต้องตอบให้ได้ 7 เรื่อง:

1. ข้อมูลและเลขเอกสารถูกต้อง ไม่ซ้ำ ไม่เปลี่ยนโดยไม่ตั้งใจ
2. สถานะเดินได้เฉพาะทางที่ FRD อนุญาต
3. คนแต่ละ role เห็นและทำได้เท่าที่ควร ทั้งผ่านปุ่มและยิง URL/API ตรง
4. สายอนุมัติใช้ DOA จริงและถูก freeze ตอนส่ง
5. ฝ่ายผลิตทำข้อ 5 ได้ถูกเวลา ถูกคน และไม่เปลี่ยนผลอนุมัติ
6. PDF, notification, CSV, attachment และ audit เกิดครบและเกิดครั้งเดียว
7. กรณีผิดพลาด/กดซ้ำ/ทำพร้อมกันไม่สร้างข้อมูลซ้ำหรือสถานะครึ่งกลาง

UI layout ไม่ใช่เป้าหมายหลัก แต่ถ้าพบ UI ทำให้ตัดสินใจผิด, ซ่อนสถานะผิด, หรือแสดงผลไม่ตรงข้อมูลจริง ให้ถือเป็น functional defect ไม่ใช่เรื่องความสวยงาม

## 3. การเตรียมก่อนทดสอบ

### 3.1 สภาพแวดล้อม

- แนะนำให้ทำรายการทำลายข้อมูล/เปลี่ยน config ใน UAT ที่ build เดียวกับ production
- ถ้าจำเป็นต้องทำบน production ต้องได้รับอนุญาตให้สร้างเอกสารทดสอบและส่ง notification จริง
- ใช้ชื่อผู้แจ้งขึ้นต้น `[TEST-REVIEW]` และรายละเอียดที่ไม่ใช่ PII จริง
- ห้ามปิด doc type, เปลี่ยน DOA กลาง, แก้ Product Master หรือทดสอบข้าม tenant บน production โดยไม่มี change window
- จด environment, build/version, tenant, เวลาเริ่ม และบัญชีที่ใช้

### 3.2 บัญชีทดสอบขั้นต่ำ

| Persona | ใช้พิสูจน์ |
|---|---|
| Owner A | สร้าง/แก้/ส่ง/ยกเลิก/เห็นใบตัวเอง |
| Owner B | พิสูจน์ว่าไม่เห็นร่างของ Owner A |
| Approver Step 1 | ตัดสินขั้นปัจจุบัน |
| Approver Step 2 | พิสูจน์ multi-step และห้ามตัดสินข้ามขั้น |
| Production User | เห็นเฉพาะ approved และทำข้อ 5 |
| Admin | เห็นทุกใบและยกเลิก draft/pending แต่ห้าม approve/analyze |
| Outsider | ไม่มีความเกี่ยวข้องกับเอกสาร |

ถ้ามีแค่ DOA 1 ขั้นใน production ให้ทดสอบ 2 ขั้นใน UAT หรือขอหลักฐานจาก configuration/API; อย่าเปลี่ยนสายอนุมัติ production เพื่อการทดสอบ

### 3.3 ชุดข้อมูล

- สินค้าปกติ 1 รายการที่มีชื่อ รหัส และการบรรจุ
- ไฟล์ PDF, รูป JPG/PNG และไฟล์ชนิดที่อนุญาต ขนาดเล็ก
- รูป 5 รูป เพื่อพิสูจน์ว่า PDF พิมพ์ไม่เกิน 4 แต่ไฟล์ที่ 5 ยังอยู่ใน Document Center
- ข้อความสั้น, ยาวใกล้ขีดจำกัด และเกินขีดจำกัด
- วันที่ปกติ, วันที่พบหลังวันที่เอกสาร, วันหมดอายุก่อนวันผลิต
- วันครบกำหนดภายใน SLA, เกิน SLA และก่อนวันที่เอกสาร

## 4. ลำดับการรันที่แนะนำ

### Pass A — Critical smoke ก่อน (ประมาณ 45–60 นาที)

รัน `P0-01` ถึง `P0-10` ด้านล่างก่อน หากพบสถานะผิด, ข้ามสิทธิ์, เลขซ้ำ, ข้อมูลสูญหาย หรือ PDF/notification หลักไม่เกิด ให้หยุดและรายงาน ไม่ควรสร้างข้อมูลต่อจำนวนมาก

### Pass B — Full FRD regression (ประมาณ 2–4 ชั่วโมง)

รันทุก P0, P1 และ permission matrix ด้วยทุก persona เก็บเลขเอกสารและ evidence ให้ trace กลับได้

### Pass C — Business exploratory (ประมาณ 1–2 ชั่วโมง)

รันหัวข้อ 7 เพื่อหาช่องว่างที่ test case ตามสคริปต์มักไม่เจอ โดยแยก “ผิด FRD” ออกจาก “FRD ไม่ได้ตัดสิน”

## 5. P0 — Flow ที่ต้องผ่านก่อนรับรอง logic

| ID | วิธีทดสอบ | Expected ที่ต้องเห็น | FRD |
|---|---|---|---|
| P0-01 | Owner A สร้างใบ กรอก required ครบ กดบันทึกร่าง 1 ครั้ง | ได้เลข `PPN-YYYY-NNNN` ตอนบันทึกครั้งแรก, status=draft, ผู้รับแจ้ง/ตำแหน่ง/แผนกระบบใส่, refresh แล้วยังอยู่ | AC-01, FN-01/02, BR-08 |
| P0-02 | กดบันทึกซ้ำ/ดับเบิลคลิก/refresh หลัง response ช้า | ไม่สร้างเอกสารหรือเลขซ้ำ; ผลสำเร็จเพียงหนึ่งรายการ | API §2.3 Idempotency |
| P0-03 | ส่งอนุมัติจาก draft โดยเว้น assignee แล้วลองเลือกตัวเอง | เว้นไม่ได้; owner ไม่อยู่ในรายชื่อ; server ต้องปฏิเสธแม้ฝืน request | AC-06, VR-04, SELF_APPROVAL |
| P0-04 | ส่งสำเร็จ แล้วให้ Approver 1 อนุมัติ | draft→pending→approved หรือ pending ขั้นถัดไป; คนอื่นห้ามตัดสิน; audit มี actor/time | FN-03/04, state machine |
| P0-05 | สร้างอีกใบ ส่ง แล้วไม่อนุมัติโดยไม่ใส่เหตุผล จากนั้นใส่เหตุผล | ไม่ใส่เหตุผลถูกบล็อก; ใส่แล้วกลับ draft; เลขเดิม; owner เห็นเหตุผล; chain รอบเก่าอยู่ใน audit | AC-08, FN-05, BR-DOA-03 |
| P0-06 | แก้ใบที่ถูกส่งกลับและส่งใหม่ | ใช้เลขเดิม, resolve DOA ใหม่, returned flags ถูกล้างจากสถานะปัจจุบันแต่ประวัติเดิมไม่หาย | FN-03/05, EC-07 |
| P0-07 | Owner ยกเลิก draft/pending โดยลองไม่ใส่เหตุผลก่อน | ต้องมีเหตุผล; status=cancelled; pending approver ได้ notification; approved/cancelled ยกเลิกซ้ำไม่ได้ | AC-13, FN-06/09 |
| P0-08 | Production User เปิดใบ approved และบันทึกข้อ 5 | เห็นเฉพาะใบ approved; cause/action/due required; analyst name/position/date มาจากระบบ; status ยัง approved; analysis_status=วิเคราะห์แล้ว | AC-09, FN-07, BR-12 |
| P0-09 | Owner/Approver/Admin/Outsider ลองบันทึกข้อ 5 และเปิด URL ตรง | ไม่มีปุ่มและ server ปฏิเสธ; ใบไม่มีสิทธิ์ตอบแบบ 404 ไม่เปิดเผยว่ามีข้อมูล | TC-D01..08, §5.3 |
| P0-10 | เปิด/ดาวน์โหลด PDF ก่อนและหลังวิเคราะห์ | 2 หน้า; ลงชื่อหน้า 1; ข้อ 5 หน้า 2; ข้อมูลตรงหน้าจอ; ไม่มีหน้าว่าง/ข้อความล้น; approved_final ถูกเก็บตอนอนุมัติ | AC-11/12, FN-08 |
| P0-11 | ตรวจ notification จาก inbox ของผู้รับจริง | อนุมัติครบ→ฝ่ายผลิต 1 ครั้ง; บันทึกข้อ 5 ครั้งแรก→owner 1 ครั้ง; แก้ข้อ 5ซ้ำไม่แจ้งซ้ำ; ยกเลิก pending→current approver 1 ครั้ง | FN-09, XT-01..03 |
| P0-12 | ให้สองคนเปิด version เดียวกัน คนแรก action สำเร็จ คนที่สอง action ต่อ | คนที่สองได้ 409 STALE; status/data ไม่ย้อนและไม่เกิด side effect ซ้ำ | EC-08, API §2.3 |

## 6. P1 — ตรวจ FRD ให้ครบ

### 6.1 Validation และ warning

- [ ] Required: วันที่พบ, ผู้แจ้ง, สินค้า, รายละเอียดปัญหา และเอกสารประกอบอย่างน้อย 1 ค่า
- [ ] เลือก “ไม่มีเอกสารประกอบ” แล้วตัวอย่างสินค้า/ภาพถ่ายถูกล้าง
- [ ] เลือกตัวอย่างหรือภาพถ่ายภายหลังแล้ว “ไม่มี” ถูกล้าง
- [ ] วันที่พบหลังวันที่เอกสาร: เตือนแต่บันทึกได้
- [ ] วันหมดอายุก่อนวันผลิต: เตือนแต่บันทึกได้
- [ ] due date เกิน SLA หรือก่อน doc date: เตือนแต่บันทึกได้
- [ ] problem detail, cause และ corrective action เกินค่าจาก print config ไม่ถูกบันทึก
- [ ] error จาก API ไม่ทำให้หน้าจอแสดงว่าสำเร็จหรือเปลี่ยนสถานะหลอก

### 6.2 Product snapshot และเลขเอกสาร

- [ ] เลือกสินค้าแล้วชื่อ/รหัส/การบรรจุเติมจาก master
- [ ] การบรรจุแก้ได้และค่าที่แก้ถูกบันทึกตาม FRD
- [ ] หลังบันทึก หาก master เปลี่ยน ชื่อและรหัสในเอกสารเดิมไม่เปลี่ยน
- [ ] header/company/logo และข้อมูล owner เป็น snapshot ไม่ไหลตาม master ภายหลัง
- [ ] เลขเอกสารไม่ซ้ำภายใน tenant และกลับร่าง/ส่งใหม่ใช้เลขเดิม
- [ ] doc type inactive สร้างไม่ได้ทั้ง UI และ API (ทดสอบใน UAT/config window เท่านั้น)

### 6.3 DOA dynamic

- [ ] จำนวนช่อง assignee เท่าจำนวนขั้น DOA จริง
- [ ] 1, 2 และ 6 ขั้นให้ผลถูกต้อง; PDF มีผู้รับแจ้ง + จำนวน approver
- [ ] แก้ DOA หลัง submit แล้วเอกสารที่ pending ใช้ chain snapshot เดิม
- [ ] reject แล้วส่งใหม่จึง resolve DOA เวอร์ชันใหม่
- [ ] ผู้อนุมัติขั้นถัดไปเห็นใบได้แต่ตัดสินก่อนถึงขั้นไม่ได้
- [ ] approver เดิมกดซ้ำหลัง action สำเร็จไม่ได้
- [ ] owner ห้ามเป็น assignee ทุกขั้น ไม่ใช่เฉพาะขั้นแรก

### 6.4 Permission matrix

| Action | Owner | Current approver | Other in chain | Production | Admin | Outsider |
|---|---:|---:|---:|---:|---:|---:|
| ดู draft ของ Owner A | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |
| ดู pending/cancelled | ✓ | ✓ | ✓ | ✗ | ✓ | ✗ |
| ดู approved | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ |
| แก้ draft | ✓ เฉพาะเจ้าของ | ✗ | ✗ | ✗ | ✗ | ✗ |
| ตัดสินขั้นปัจจุบัน | ✗ | ✓ | ✗ | ✗ | ✗ | ✗ |
| บันทึก/แก้ข้อ 5 | ✗ | ✗ | ✗ | ✓ | ✗ | ✗ |
| ยกเลิก draft/pending | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ |

ทุกช่อง ✗ ต้องลองทั้ง “ไม่มีปุ่ม” และ “เปิด URL/ส่ง request ตรง” เพราะการซ่อนปุ่มอย่างเดียวไม่ใช่ security test

### 6.5 List, filter และ CSV

- [ ] ค้นด้วยเลขที่และชื่อผู้แจ้งได้
- [ ] filter สถานะ/ผลวิเคราะห์/สินค้า และ reset ให้ผลถูกต้อง
- [ ] pagination 10/25/50 ไม่ซ้ำ ไม่ข้าม เมื่อเปลี่ยนหน้า
- [ ] badge จำนวนรวม, รอฉันพิจารณา, รอวิเคราะห์ ตรงกับรายการจริง
- [ ] `mine_to_act` แสดงเฉพาะ pending ที่ฉันเป็น current approver หรือ approved ที่ฉันเป็นฝ่ายผลิตและยังไม่วิเคราะห์
- [ ] CSV ใช้ filter เดียวกับหน้าจอและ 1 แถวต่อ 1 ใบ
- [ ] CSV ของ non-admin mask PII ผู้แจ้งตาม FRD; admin เห็นตาม policy
- [ ] CSV ไม่ formula-injection เมื่อข้อมูลผู้แจ้งเริ่มด้วย `=`, `+`, `-`, `@`

### 6.6 Attachment และ PDF

- [ ] แนบ/ลบไฟล์ได้ตามชนิดและขนาดที่ประกาศ
- [ ] คนไม่มีสิทธิ์เปิดเอกสารไม่สามารถดาวน์โหลด attachment ผ่าน URL ตรง
- [ ] 5 รูปยังเก็บครบใน Document Center แต่ PDF ใช้ไม่เกิน 4 รูป
- [ ] ชื่อไฟล์ไทย/ยาว/อักขระพิเศษไม่ทำให้ดาวน์โหลดผิดไฟล์
- [ ] PDF draft, pending, approved, cancelled/returned แสดงสถานะถูกต้อง
- [ ] PDF DOA หลายขั้นไม่ตัดช่องลงชื่อข้ามหน้า
- [ ] ข้อมูลยาวไม่ล้นและยังอ่านสาระครบ

### 6.7 Audit และ data integrity

- [ ] ทุก write มี actor และเวลา: create, edit, submit, approve/reject, cancel, analysis create/edit
- [ ] ประวัติ append-only; action ใหม่ไม่ทับรายการเดิม
- [ ] reject เก็บ chain เดิมใน audit ก่อนล้าง chain ปัจจุบัน
- [ ] analyst identity/date มาจาก token/server ไม่เชื่อค่าที่ client ส่ง
- [ ] tenant อื่นค้นหา, เปิด ID ตรง, export และ download attachment ไม่ได้
- [ ] refresh/logout/login ใหม่แล้วยังเห็น state เดียวกับ backend

## 7. Exploratory review ด้วย business sense

หัวข้อนี้สำคัญเพราะ FRD เดิมยังมีจุดที่ระบบอาจ “ทำตามสเปก” แต่สร้างปัญหาในการใช้งานจริง

### 7.1 PDF ที่อนุมัติแล้วเทียบกับข้อ 5 ที่กรอกภายหลัง

FRD บอกให้เก็บ `approved_final` ตอนอนุมัติ ซึ่งเวลานั้นข้อ 5 ยังว่าง แต่หลังฝ่ายผลิตกรอกข้อ 5 หน้าจอและ PDF ต้องแสดงข้อ 5 ควรตรวจให้ชัดว่า:

- ปุ่มดาวน์โหลดหลังวิเคราะห์ได้ PDF เวอร์ชันใด
- `approved_final` เดิมถูกเก็บเป็นหลักฐาน immutable หรือถูกแทนที่
- ผู้ใช้สามารถเข้าถึงทั้งฉบับตอนอนุมัติและฉบับหลังวิเคราะห์หรือไม่
- ถ้าแก้ข้อ 5 หลายครั้ง PDF และ audit อธิบายเวอร์ชันได้หรือไม่

FRD ไม่ได้ตัดสินเรื่อง versioning นี้ครบ หากพฤติกรรมไม่ชัดให้บันทึกเป็น OQ/ความเสี่ยง ไม่ฟันธง bug เอง

### 7.2 SLA “วันทำการ”

ตรวจวันศุกร์, เสาร์-อาทิตย์, วันหยุดบริษัท, เวลาอนุมัติใกล้เที่ยงคืน และ timezone Asia/Bangkok ว่า due/เกินกำหนดตรงกันใน list, detail, notification และ CSV คำว่า “วันทำการ” ต้องผูก calendar จริง ไม่ใช่บวกวันปฏิทิน

### 7.3 ฝ่ายผลิตหลายคน

Notification ส่งถึงทั้ง department แต่ใครก็ได้ในฝ่ายผลิตอาจแก้ข้อ 5 ได้ ควรลองสองคนเปิดใบเดียวกันพร้อมกัน ตรวจ optimistic lock, ผู้รับผิดชอบ, audit และการแจ้งซ้ำ หากธุรกิจต้องมี owner ของงานวิเคราะห์แต่ FRD ไม่มี ให้เป็น gap ไม่ใช่ bug

### 7.4 Attachment หลังเปลี่ยนสถานะ

FRD แยก attachment API แต่ไม่ได้ระบุชัดว่าเพิ่ม/ลบได้ถึงสถานะใด ลอง draft, pending, approved, cancelled และทุก role หาก approved ยังลบหลักฐานได้ ถือเป็นความเสี่ยงสูงและต้องถาม BA แม้ UI จะซ่อนปุ่ม

### 7.5 ข้อมูลซ้ำและเหตุร้องเรียนเดิม

FRD ไม่มี duplicate detection ลองสร้างผู้แจ้ง/สินค้า/วันที่/รายละเอียดเดียวกัน ระบบอาจยอมรับตามสเปก แต่ควรถาม business ว่าต้องเตือนใบซ้ำหรือไม่ โดยเฉพาะเพราะ downstream report จะนับเป็นสองเหตุการณ์

### 7.6 DOA ผิดปกติ

ลองกรณี resolve ได้ 0 ขั้น, approver inactive, คนเดียวถูกตั้งหลายขั้น, role มีหลายคน, ผู้อนุมัติลาออกระหว่าง pending และ DOA ถูกแก้ระหว่างรอ FRD ระบุ freeze chain แต่ไม่ได้อธิบาย reassign/escalation ครบ

### 7.7 Notification exactly-once

ลอง double-click, retry หลัง timeout และ refresh ระหว่าง action ยืนยันว่าเอกสารเปลี่ยนครั้งเดียวและ notification ไม่ซ้ำ โดยเฉพาะ `ppn_awaiting_production` และ `ppn_analysis_completed`

### 7.8 PII และการเก็บข้อมูล

FRD ยังเคยเปิด OQ เรื่อง retention ของชื่อ/ที่อยู่/โทรศัพท์ผู้แจ้ง ตรวจอย่างน้อยการ mask ใน CSV, สิทธิ์เปิด attachment, log ที่ไม่พ่น PII และถามเจ้าของ policy ว่าระยะเก็บ/ลบ/anonimize คืออะไร

## 8. จุดที่ต้องถาม PM/BA ก่อนสรุปผล ไม่จำเป็นต้องหยุดการทดสอบทั้งหมด

1. FRD v1.0 และ 11 `AI-DEFAULT` ถือว่าอนุมัติเป็น production baseline แล้วหรือไม่
2. PDF หลังบันทึก/แก้ข้อ 5 ต้องแทน `approved_final` หรือเป็น revision ใหม่
3. Attachment ล็อกที่สถานะใด และใครลบได้
4. Working-day calendar ใช้วันหยุดบริษัทใดและ timezone ใด
5. ถ้าฝ่ายผลิตหลายคน ใครเป็นผู้รับผิดชอบข้อ 5 และแก้ของคนอื่นได้หรือไม่
6. Approver inactive/ลาออกระหว่าง pending ต้อง reassign อย่างไร
7. ข้อมูลร้องเรียนซ้ำต้องเตือนหรือยอมให้สร้างโดยไม่เตือน
8. Retention/PDPA ของ reporter name/address/phone คือเท่าใด

คำถามเหล่านี้เป็น gap ของ baseline ไม่ควรให้ผู้ทดสอบตัดสิน business rule เอง

## 9. วิธีเก็บหลักฐาน

ต่อหนึ่ง scenario ให้เก็บ:

- Test ID และ FRD reference
- environment/build/tenant
- actor/role
- doc_no และเวลา
- steps สั้น ๆ ที่ทำซ้ำได้
- expected จาก FRD
- actual ที่เห็นจริง
- screenshot ก่อน/หลัง และ request/response หรือ audit/notification ID ถ้ามี
- ผล: Pass / Fail / Blocked / Spec question

อย่าเขียน “ผ่านทั้ง flow” เป็นบรรทัดเดียว ให้แยกหนึ่งกฎหรือหนึ่ง scenario ต่อหนึ่งผล เช่น create, submit, approve, notification และ PDF เป็นคนละผล แม้เกิดใน journey เดียวกัน

## 10. เกณฑ์จัดระดับปัญหา

| Severity | ตัวอย่างในฟีเจอร์นี้ |
|---|---|
| Critical | ข้ามสิทธิ์/tenant, approver ข้ามขั้น, owner อนุมัติใบตัวเอง, ข้อมูลหาย/แก้ approved ข้อ 1–4 ได้ |
| High | สถานะผิด, เลขซ้ำ, notification/PDF หลักไม่เกิด, ข้อ 5 ผิดใบ/ผิดคน, CSV รั่ว PII |
| Medium | warning/validation ผิดแต่มีทางเลี่ยง, audit ขาด, filter/CSV ไม่ตรง, attachment lifecycle ผิด |
| Low | microcopy/format ที่ไม่ทำให้ตัดสินใจผิด |

ข้อเสนอปรับปรุงที่ระบบยังทำตาม FRD ไม่ใช่ bug ให้แยกเป็น suggestion หรือ spec question

## 11. เกณฑ์สรุป review

- **ไม่ผ่าน**: มี Critical ค้าง หรือ logic fail ตั้งแต่ 3 scenario ขึ้นไป
- **ผ่านแบบมีเงื่อนไข**: มี High ค้าง หรือ logic fail 1–2 scenario; ต้องแก้และ retest เฉพาะจุดพร้อม regression ที่เกี่ยวข้อง
- **ผ่าน**: ไม่มี Critical/High และ scenario ที่อยู่ใน scope มีหลักฐานครบ; Medium/Low ระบุ owner และแผนแก้
- สิ่งที่ไม่ได้ทดสอบต้องเขียนว่า “ไม่ได้ตรวจ” ห้ามนับเป็นผ่านจากผล tester รอบก่อนหรือผล prototype

หลังรันทดสอบจริง ให้นำผลแต่ละ scenario และหลักฐานมาสร้าง Feature Check Report แยก Logic / UI / UX / Bug โดยไม่เดาผลของรายการที่ไม่ได้ทำ
