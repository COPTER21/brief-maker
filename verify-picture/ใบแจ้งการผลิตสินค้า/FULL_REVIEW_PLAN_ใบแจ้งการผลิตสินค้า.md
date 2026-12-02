# Full Review Plan — ใบแจ้งการผลิตสินค้า (F-TMP-004)

> เป้าหมาย: ตรวจ logic และการทำงานของระบบจริงหลังขึ้น production โดยอิง FRD เป็นหลัก
> วันที่จัดทำแผน: 2026-12-01
> สถานะเอกสารนี้: แผนทดสอบ ยังไม่ใช่ผลรับรอง และยังไม่มีข้อใดถือว่า PASS จนกว่าจะมีหลักฐานจากระบบจริง

## 1. คำตัดสินเชิง review

ควรอิง FRD เป็นหลักตามที่ PM/BA กำหนด แต่ไม่ควรอ่านเฉพาะ `06_TESTS` หรือทำซ้ำ UAT เดิมอย่างเดียว ให้ใช้ลำดับความคาดหวังดังนี้:

1. `07_LOCKED_DECISIONS` — มติที่ห้ามตีความสวน
2. `05_RULES` — สูตร, state machine, permission, validation และ edge case
3. `03_LOGIC` — ผลข้างเคียง เช่น snapshot, notification, PDF archive
4. `02_API` — security, idempotency, optimistic lock และ error contract
5. `06_TESTS` — acceptance criteria ขั้นต่ำ

UI layout ไม่ใช่เป้าหมายหลักรอบนี้ ตรวจเฉพาะ UI ที่มีผลต่อ logic เช่น ปุ่มผิดสิทธิ์, ค่าคำนวณ, สถานะ, warning/error และข้อมูลที่แสดงไม่ตรงหลังบันทึกหรือ refresh

## 2. สิ่งที่หลักฐานเดิมยังไม่รับรอง

ชุดเดิมมี 60 test cases แต่ส่วนใหญ่ผูกกับ HTML prototype และมีหลายเคสใช้ simulation. UAT ฉบับคนเหลือ 47 เคส และตัดเคสหลังบ้าน 13 เคสออก จึงยังต้องตรวจระบบจริงอย่างน้อยเรื่องต่อไปนี้:

- DOA เปลี่ยนระหว่างเอกสารกำลังรอ แต่เอกสารเดิมต้องใช้ approval-chain snapshot เดิม
- Product Master หรือ Sales History เปลี่ยนภายหลัง แต่เอกสารเดิมต้องคง snapshot เดิม
- ช่วงเดือนเดิมของใบที่ยกเลิกแล้วต้องไม่นับ REV.
- API deny จริง: direct URL, แก้ใบคนอื่น, ตัดสินแทนคนอื่น, แก้ใบที่ไม่ใช่ draft
- กดซ้ำ/ส่ง request ซ้ำต้องไม่สร้างเอกสาร เลขที่ การอนุมัติ หรือ notification ซ้ำ
- ผู้ใช้สองคนแก้หรือตัดสินพร้อมกัน ต้องเกิด `409 STALE` และไม่ทับข้อมูล
- notification จริงและผู้รับจริง ไม่ใช่เพียง toast บนหน้า
- PDF ฉบับอนุมัติถูกเก็บเป็น `approved_final` และไม่เปลี่ยนตาม master/config ภายหลัง
- tenant isolation, attachment authorization และเนื้อหา CSV จริง
- `doc_type=PDR` ปิดใช้งานแล้วต้องสร้างไม่ได้
- `pdr.approved` ต้องไม่ถูกส่งต่อระบบวางแผนผลิต/จัดซื้อในรอบนี้

## 3. เงื่อนไขก่อนเริ่ม

อย่าทดสอบ mutation บน production จริงโดยไม่มี test tenant/บริษัทและข้อมูลที่ PM อนุญาต เพราะ flow นี้ออกเลขเอกสาร ส่งแจ้งเตือน และสร้าง audit จริง

เตรียมอย่างน้อย:

| รหัส | Persona / ข้อมูล | ใช้ตรวจ |
|---|---|---|
| U1 | Owner A | สร้าง แก้ ส่ง ยกเลิก |
| U2 | Owner B | ตรวจไม่เห็น/แก้เอกสารของ U1 |
| U3 | Approver ขั้น 1 | ตรวจสอบ/ส่งกลับ |
| U4 | Approver ขั้น 2 | อนุมัติ/ส่งกลับ |
| U5 | คนในสายแต่ยังไม่ถึงขั้น | deny การตัดสิน |
| U6 | Addressee (เรียน) | visibility ก่อน/หลังอนุมัติ |
| U7 | Admin role | เห็นทั้งหมดและยกเลิกได้ แต่แก้ draft ไม่ได้ตาม matrix |
| U8 | Outsider | ไม่เกี่ยวข้องกับเอกสาร |
| T1 | สินค้ามียอดขายย้อนหลังครบ | ตรวจค่าเฉลี่ย P12M/P9M/P6M/P3M |
| T2 | สินค้าใหม่ยอดขายเป็นศูนย์ | Avg=0 โดยไม่เตือน |
| T3 | สินค้าที่รู้ pack size/pack qty แน่นอน | ตรวจ snapshot จาก master |

บันทึก build/version, tenant/company, เวลาเริ่ม, config `avg_windows`, `horizon_months`, `default_producer`, DOA ปัจจุบัน และสถานะ doc type PDR ก่อนรัน

## 4. Golden flow — ต้องรันก่อน

ใช้ตัวเลขที่คำนวณด้วยมือได้:

- req_m1 = 1,195
- req_m2 = 1,150
- req_m3 = 1,050
- STOCK = 300
- Expected Total = 3,395
- Expected order_qty = `max(1,195 - 300, 0)` = 895

ลำดับ:

1. U1 สร้างใบ เลือก U6 เป็นผู้รับ เลือกเดือนเริ่ม Period และ STOCK as of
2. เพิ่ม T1 และกรอกตัวเลขด้านบน ตรวจค่าคำนวณสด
3. บันทึกร่าง ตรวจว่าได้เลข `PDR-...` ตอนบันทึกครั้งแรก และสถานะ draft
4. Refresh/ออกเข้าใหม่ ตรวจ Total, order_qty, avg, pack และ subject จากค่าที่ server ส่งกลับ ไม่ใช่แค่ค่าหน้าจอก่อน save
5. ส่งอนุมัติ ตรวจ preview ของสาย DOA และห้ามเลือก U1 เป็นผู้พิจารณา
6. U3 อนุมัติขั้น 1 ตรวจว่าไป pending ขั้น 2
7. U4 อนุมัติขั้นสุดท้าย ตรวจสถานะ approved
8. U6 ตรวจว่าเห็นเอกสารหลังอนุมัติและได้รับ notification จริง
9. ดาวน์โหลด PDF ตรวจเลขที่ ค่า ตัวเลข ลำดับลายเซ็น และจำนวนหน้า
10. ตรวจ audit timeline ตั้งแต่ create → submit → step 1 → final approve

หาก golden flow ไม่ผ่าน ให้หยุดชุดที่พึ่งพา flow นี้และเปิด defect ก่อน ไม่ควรกลบด้วยการเปลี่ยนข้อมูลทดสอบไปเรื่อย ๆ

## 5. Checklist รายละเอียด

### A. สูตรและข้อมูลจาก master

| ID | วิธีทดสอบ | ผลที่คาดตาม FRD | หลักฐาน |
|---|---|---|---|
| A01 | ใช้ 1195/1150/1050, STOCK 300 | Total=3395, order_qty=895 | ก่อน save + หลัง refresh + API response |
| A02 | STOCK มากกว่า req_m1 | order_qty=0 ไม่ติดลบ | ภาพ/response |
| A03 | ปล่อย STOCK ว่าง | เตือน `STOCK_EMPTY`, คิด STOCK=0 และยังบันทึกได้ | warning + ค่าหลัง save |
| A04 | req เดือนใดเดือนหนึ่งติดลบ | บล็อก `NEGATIVE_QTY` | error code/message |
| A05 | เลือกสินค้าซ้ำในใบเดียว | บล็อก `DUP_PRODUCT` | error code/message |
| A06 | Period from > to | บล็อก `PERIOD_RANGE` | error code/message |
| A07 | T2 ไม่มีประวัติขาย | Avg ทุกช่วง=0 และไม่เตือน | ค่า API + UI |
| A08 | คำนวณยอดขายจริงย้อนหลังของ T1 ด้วยข้อมูลต้นทาง | P12M/P9M/P6M/P3M ตรง และนับย้อนจากเดือนก่อน req_start_month | worksheet เทียบค่าต้นทาง |
| A09 | แก้ค่าที่ client/devtools ก่อน save ถ้าทำได้ | server ต้องคำนวณ Total/order_qty/avg เอง ไม่รับค่าปลอม | request/response |
| A10 | ตรวจ Product Master ของ T3 | code/name/pack size/pack qty ตรงตอนบันทึก | master vs เอกสาร |

จุด business sense ที่ต้องระวัง: สูตรยอดสั่งซื้อใช้เฉพาะเดือนที่ 1 ลบ STOCK ไม่ใช่ Total 3 เดือน นี่ดูแปลกในเชิงธุรกิจแต่เป็นมติล็อก DEC-13/LD-05 จึงต้องถือว่า “895” ถูกตาม FRD; ถ้าธุรกิจไม่ต้องการแบบนี้ให้เปิด change request ไม่ใช่ bug

### B. เลขเอกสาร ช่วงซ้ำ และ Revision

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| B01 | เปิด wizard แล้วปิดโดยไม่ save | ยังไม่ควรออกเลข เพราะเลขออกตอนบันทึกครั้งแรก |
| B02 | save draft แล้วแก้/save หลายครั้ง | ใช้เลขเดิม ไม่ออกเลขใหม่ |
| B03 | สร้างใบช่วงเดียวกันขณะที่ใบเดิมไม่ cancelled | warning มีเลขใบเดิม, บันทึกได้, REV เพิ่ม |
| B04 | ส่งกลับเป็น draft แล้วส่งใหม่ | เลขและ REV เดิม |
| B05 | ยกเลิกใบช่วงเดียวกัน แล้วสร้างใบใหม่ | ใบ cancelled ไม่นับในการคำนวณ REV |
| B06 | ผู้ใช้สองคนสร้างช่วงเดียวกันพร้อมกัน | REV ต้องไม่ซ้ำ/ผิดลำดับจาก race; แต่ไม่ควรบล็อกการสร้างเพราะ FRD กำหนดเป็น warning |
| B07 | ปิด doc type PDR แล้วลองบันทึกครั้งแรก | 409 `DOC_TYPE_INACTIVE`, ไม่มีเอกสารใช้งานค้างครึ่งชุด |

FRD ไม่รับรองว่าเลขเอกสารต้อง “ไม่มีช่องว่าง” จึงไม่ควรแจ้ง bug เพียงเพราะเลขกระโดด เว้นแต่กฎกลางของระบบระบุเพิ่มเติม

### C. State machine และ approval

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| C01 | submit draft พร้อม assignee ครบ | draft → pending ขั้นแรก; approval chain ถูก freeze |
| C02 | submit โดย slot ว่าง | 422 `ASSIGNEE_REQUIRED` |
| C03 | เลือก owner เป็น approver | 422 `SELF_APPROVAL` |
| C04 | U3 approve | step 1 approved, step 2 pending, document ยัง pending |
| C05 | U5/คนผิดขั้นพยายาม decide | 403 `NOT_CURRENT_APPROVER`, state ไม่เปลี่ยน |
| C06 | reject โดยไม่ใส่เหตุผล | 422 `REASON_REQUIRED` |
| C07 | U3 reject พร้อมเหตุผล | กลับ draft, เลขเดิม, เหตุผลและผู้ส่งกลับอยู่ใน audit, chain เดิมถูกย้ายลง audit |
| C08 | หลัง reject แก้แล้วส่งใหม่ | resolve DOA ใหม่ ณ เวลาส่งใหม่ และล้าง returned_* ที่ active view แต่ประวัติเดิมยังอยู่ |
| C09 | U4 reject ที่ขั้นสุดท้าย | กลับ draft เช่นเดียวกัน ไม่มี status rejected |
| C10 | owner ยกเลิก draft | cancelled พร้อมเหตุผล |
| C11 | owner/admin ยกเลิก pending | cancelled, current pending step เป็น skipped, แจ้ง current approver |
| C12 | ยกเลิกโดยไม่ใส่เหตุผล | บล็อก `REASON_REQUIRED` |
| C13 | พยายามยกเลิก approved/cancelled | 409 `NOT_CANCELLABLE` |
| C14 | พยายามแก้หรือ submit ใบที่ไม่ใช่ draft | 409 `NOT_DRAFT` และข้อมูลไม่เปลี่ยน |
| C15 | อนุมัติขั้นสุดท้าย | approved, render/store approved PDF, แจ้ง addressee เพียงครั้งเดียว |

### D. Permission และข้อมูลรั่ว

ทดสอบทั้ง “ไม่มีปุ่ม” และ “ยิง direct URL/API” เพราะซ่อนปุ่มอย่างเดียวไม่ใช่ security

| ID | Actor / กรณี | ผลที่คาด |
|---|---|---|
| D01 | U2/Outsider เปิด draft ของ U1 ด้วย URL ตรง | 404 `NOT_FOUND`, ไม่เปิดเผยว่ามีเอกสาร |
| D02 | Approver เปิด draft ก่อน submit | 404 `NOT_FOUND` |
| D03 | Addressee เปิด draft/pending | 404 `NOT_FOUND` |
| D04 | คนใน approval chain เปิด pending | เห็นได้ แต่คนไม่ใช่ current step ตัดสินไม่ได้ |
| D05 | Addressee เปิด approved | เห็นได้แบบอ่านอย่างเดียว |
| D06 | U2 แก้ draft ของ U1 | 403 `NOT_OWNER` หรือ contract ที่ไม่เปิดเผยเทียบเท่า; ข้อมูลไม่เปลี่ยน |
| D07 | Admin | เห็นทุกใบและยกเลิก draft/pending ได้ แต่ permission matrix ไม่ให้แก้ draft |
| D08 | สลับ tenant/company แล้วเรียก id เดิม | ต้องไม่พบข้อมูล ไม่เห็น PDF/attachment/audit ข้าม tenant |
| D09 | ค้นหา/CSV | ต้องมีเฉพาะเอกสารที่ actor มีสิทธิ์เห็น |

### E. Concurrency, retry และความทนทาน

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| E01 | เปิด draft เดียวกัน 2 tab; tab A save แล้ว tab B save | tab B ได้ 409 `STALE`, ไม่ทับค่าของ A |
| E02 | U3 เปิด decide สอง tab แล้วกด approve ใกล้กัน | สำเร็จครั้งเดียว; อีกครั้ง STALE/ไม่ใช่ current approver; audit ไม่ซ้ำ |
| E03 | double-click บันทึกครั้งแรก/submit/approve | Idempotency-Key ทำให้ผลธุรกิจเกิดครั้งเดียว |
| E04 | retry request เดิมด้วย Idempotency-Key เดิม | response/result เดิม ไม่ออกเลขหรือ event ซ้ำ |
| E05 | จำลอง network หลุดหลัง server สำเร็จแล้ว user กดซ้ำ | มีเอกสาร/การตัดสิน/notification ชุดเดียว |
| E06 | API ล้มกลาง submit/approve | ไม่เกิด half-state เช่น status เปลี่ยนแต่ไม่มี chain หรือ approved แต่ไม่มี final PDF |

### F. Snapshot และ config drift

ชุดนี้คือจุดเก็บตกที่สำคัญที่สุด เพราะ UAT เดิมตัดออก:

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| F01 | สร้าง/ส่งเอกสาร แล้วเปลี่ยนชื่อ/pack ของสินค้า | เอกสารเดิมและ PDF ใช้ snapshot เดิม |
| F02 | เปลี่ยน Sales History หลังบันทึก | Avg ในเอกสารเดิมไม่เปลี่ยน |
| F03 | เปลี่ยนชื่อบริษัท/โลโก้/ชื่อผู้จัดทำ/หน่วยงานหลังบันทึก | header/requester snapshot เดิมไม่เปลี่ยน |
| F04 | ส่งเอกสารแล้วเปลี่ยน DOA กลาง | เอกสารที่กำลังรอใช้ chain เดิม |
| F05 | reject กลับ draft แล้วส่งใหม่หลัง DOA เปลี่ยน | resolve และ snapshot chain ใหม่ |
| F06 | เปลี่ยน avg_windows/horizon/default_producer | เอกสารเดิมไม่เปลี่ยน; เอกสารใหม่ใช้ config ใหม่ |
| F07 | หลัง approved เปลี่ยน master/config | approved_final PDF เดิมต้อง byte/content คงเดิมหรืออย่างน้อยค่าธุรกิจเหมือนเดิม |

### G. PDF, CSV และ attachment

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| G01 | PDF draft/pending/cancelled/approved | สถานะและข้อมูลตรงกับเอกสาร; approved ไม่มี watermark draft |
| G02 | 1 รายการ | PDF ยังมีอย่างน้อยจำนวนแถวตาม print config และอย่างน้อย 2 หน้า |
| G03 | มากกว่า page split และมากกว่า 2 หน้า | ไม่มีรายการหาย/ซ้ำ, header ซ้ำ, ลายเซ็นอยู่หน้าสุดท้าย |
| G04 | DOA 1/2/6 ขั้น | ช่องลงชื่อ = ผู้จัดทำ + จำนวนขั้น DOA; จัดแถวตาม config ไม่ถูกตัด |
| G05 | เทียบตัวเลขทุกคอลัมน์ | Total, Avg, STOCK, order_qty, period, subject, REV ตรงข้อมูลที่บันทึก |
| G06 | approved final | ถูกเก็บใน Document Store ด้วยชนิด PDR/ref id ถูกต้อง และเปิดย้อนหลังได้ |
| G07 | CSV หลังใช้ filter | 1 แถวต่อสินค้า ไม่ใช่ 1 แถวต่อเอกสาร; จำนวน/ค่า/encoding ไทยตรง และไม่เกินสิทธิ์ |
| G08 | แนบไฟล์แล้ว save/submit | ไฟล์ยังอยู่ เปิดได้โดยผู้มีสิทธิ์ และ outsider เปิด URL ตรงไม่ได้ |
| G09 | ลบ attachment | ผู้ไม่มีสิทธิ์ลบไม่ได้; audit/ประวัติตามกฎ Document Center |

### H. Notification และ integration boundary

| ID | Event | ผู้รับ/ผลที่คาด |
|---|---|---|
| H01 | submit/approve แต่ละขั้น | DOA engine ส่ง `doa_pending`/`doa_result` เอง ระบบ feature ต้องไม่ยิงซ้ำ |
| H02 | pending → cancelled | `pdr_cancelled` ไป current approver พร้อม doc_no/actor/reason เพียงครั้งเดียว |
| H03 | final approved | `pdr_issued_to_addressee` ไป U6 พร้อม doc_no/subject/order_total/item_count เพียงครั้งเดียว |
| H04 | reject → draft | ไม่มี issued-to-addressee ก่อน final approved |
| H05 | approved | ไม่มี `pdr.approved` ถูกส่งไป production planning/procurement ใน scope รอบนี้ |
| H06 | notification click-through | เปิดเอกสารถูกใบและยังบังคับ permission ฝั่ง server |

### I. List, search และ audit completeness

| ID | วิธีทดสอบ | ผลที่คาด |
|---|---|---|
| I01 | ค้นเลขที่/รหัสสินค้า | เจอเฉพาะรายการที่มีสิทธิ์และค่าตรง |
| I02 | filter status/start month/department/mine-to-act ผสมกัน | ผลเป็น AND ตาม filter, reset แล้วคืนค่าเดิม |
| I03 | sort + pagination + เปลี่ยน page size | ไม่หาย/ซ้ำระหว่างหน้า และ total count ถูก |
| I04 | actor แต่ละ persona เปิด list | ตรง permission matrix และ mine-to-act เฉพาะ current assignee |
| I05 | ตรวจ audit ของ golden flow | append-only, actor/time/action/reason/step/version ครบ ลำดับเวลาไม่ย้อน |
| I06 | ลอง refresh/back หลัง mutation | สถานะและปุ่มอิง server state ล่าสุด ไม่ย้อนเป็นค่าค้างจาก browser |

## 6. ลำดับรันที่คุ้มเวลาที่สุด

ถ้ามีเวลา 1 วัน ให้รันตามนี้:

1. Golden flow + A01–A10
2. C01–C15 และ D01–D09
3. E01–E06
4. F01–F07
5. H01–H06 และ G05–G08
6. B03–B07 โดยเฉพาะ REV และ doc type

ถ้ามีเวลาเพียง 2–3 ชั่วโมง ห้ามตัด 12 จุดนี้: A01, A03, A08, B05, C07, C15, D01, D05, E02, E03, F04 และ H03

## 7. วิธีบันทึกผลต่อเคส

ใช้หนึ่งแถวต่อหนึ่ง scenario ห้ามรวมว่า “flow ผ่านทั้งหมด”:

| Field | ต้องบันทึก |
|---|---|
| Case ID | เช่น E02 |
| Result | PASS / FAIL / BLOCKED / NOT RUN |
| Actor/Tenant | persona และบริษัทที่ใช้ |
| Input | ค่าที่กรอกจริง |
| Expected | อ้าง FRD section/BR/DEC |
| Actual | ข้อความ สถานะ ตัวเลข หรือ response จริง |
| Evidence | screenshot/video/request-id/document-id/notification-id |
| Cleanup | test data ถูกยกเลิก/คงไว้เพื่อ debug |

หลักฐานขั้นต่ำต่อ flow:

- ภาพก่อนและหลัง action สำคัญ
- document number/id และเวลาที่ทำ
- request/response หรือ correlation id สำหรับ error/concurrency
- ภาพ notification ของผู้รับจริง
- PDF/CSV ที่ดาวน์โหลดจริง
- audit timeline หลังจบ flow

## 8. การแยก Bug, Change Request และความเห็น

- **Bug**: ระบบทำไม่ตรง FRD/locked decision เช่น order_qty ไม่ใช่สูตรเดือนแรก, addressee เห็น pending, approve ซ้ำสองครั้ง
- **Change Request / OQ**: FRD ทำงานตามที่เขียนแต่ business ไม่เอา เช่นต้องการให้ order_qty ใช้ Total แทนเดือนแรก
- **Data/Config issue**: ผลผิดเพราะ Product Master, Sales History, DOA หรือ doc type ตั้งไม่ครบ โดยตัว feature จัดการ error ถูก
- **Environment issue**: notification service/document store ล่ม ทำให้ยังตัดสิน feature ไม่ได้ ให้ลง BLOCKED ไม่ใช่ PASS

Severity แนะนำ:

- Critical: ข้ามสิทธิ์/ข้าม tenant, ข้อมูลหาย, approval ผิดคน, approved เปลี่ยนย้อนหลัง
- High: สูตร/REV/สถานะ/PDF final/notification ผู้รับผิด, duplicate document/action
- Medium: audit ขาด, CSV/attachment ผิดแต่มีทางเลี่ยง, error contract ผิด
- Low: ข้อความ/ตำแหน่งที่ไม่กระทบการตัดสินใจ

## 9. Exit criteria สำหรับคำว่า “review ผ่าน”

ควรสรุปว่าผ่านได้เมื่อ:

- Golden flow ผ่านครบและค่าหลัง refresh ตรง server
- ทุก business rule BR-01..15 ที่เกี่ยวข้องมีผล PASS หรือมีเหตุผล N/A ที่อ้าง FRD ได้
- state/permission cell สำคัญผ่านทั้ง UI และ direct request
- concurrency/idempotency ผ่านอย่างน้อย E01–E04
- snapshot ผ่าน F01, F02, F04, F05, F07
- notification จริงและ approved final PDF มีหลักฐาน
- ไม่มี Critical/High ค้าง
- เคส BLOCKED ถูกระบุเป็น “ยังไม่รับรอง” ไม่ถูกนับเป็นผ่าน

เมื่อรันเสร็จ ให้นำผลจริงมาสร้าง Feature Check Report; ห้ามเติม PASS ให้เคสที่ไม่ได้รันหรือมีเพียงหลักฐานจาก prototype เดิม
