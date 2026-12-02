# 04_DB — F-TMP-010

## §4.1 Table Overview
| Table | ใช้ |
|---|---|
| `sfg_report` | header (1 ใบ = 1 รายงานสต็อก ณ วัน Update) |
| `sfg_report_line` | รายการสินค้า/วัสดุ (1 แถว = 1 Item Code + Pack Size) |
| `sfg_report_sugar` | วัตถุดิบน้ำตาลกระสอบ (1 แถว = 1 Item Code น้ำตาล) |
| `sfg_report_audit` | ประวัติ append-only |
| (Document Center) `attachment` | ไฟล์แนบ (ref_type='SFG') |

## §4.2 Per-Table
### sfg_report
| column | type | null | หมายเหตุ / ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id | uuid PK | N | | Internal |
| tenant_id | uuid | N | RLS | Internal |
| doc_no | varchar(30) unique/tenant | N | เลขที่ (ENG-DOC-NUM · SFG) | Internal |
| status | enum(draft,pending,approved,cancelled) | N | | Internal |
| rev | varchar(10) | N | REV : (00) | Internal |
| updated_on | date | N | Update | Internal |
| employee_id · employee_name_snapshot | uuid · varchar(200) | N | ผู้จัดทำ | Confidential·PII |
| position_snapshot · dept_snapshot | varchar(200) | Y | | Internal |
| config_snapshot | jsonb | N | cover_threshold_months · req_window_months · req_months · plan_windows ณ บันทึก | Internal |
| header_snapshot | jsonb | Y | Organization (ชื่อ · โลโก้) ณ ออกเลข | Internal |
| approval_required | bool | N | จาก DOA | Internal |
| doa_ref | varchar(50) | Y | doa_entry_ref | Internal |
| approval_chain | jsonb | Y | snapshot ตอนส่ง [{step, role_id, label, words, assignee, status, at, note}] | Internal |
| approver_role / approved_by / approved_at | varchar / uuid / timestamptz | Y | TODO: DOA engine | Internal |
| returned_by / returned_at / returned_reason | uuid / timestamptz / text | Y | DEC-09 | Internal |
| cancel_reason | text | Y | | Internal |
| version | int | N | optimistic lock | Internal |
| created_by/at · updated_by/at | | N | | Internal |
### sfg_report_line
| column | type | null | ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id · report_id FK | uuid | N | | Internal |
| seq | int | N | ลำดับแถว | Internal |
| product_id · item_code | uuid · varchar(50) | N | ITEM CODE (snapshot) | Internal |
| item_name | varchar(300) | N | Description (snapshot) | Internal |
| category · pack_type · item_type | varchar(100) | Y | CTR · Sub-CTR · Type FG/Supply (snapshot) | Internal |
| repeat_kind | varchar(10) | N | ชนิดแถวสำหรับคำ Repeat Order: main = สั่งผลิต · material = สั่งซื้อ (snapshot จาก Product · ไม่ผูกกับ Type) | Internal |
| pack_size | varchar(100) | Y | Pack Size (snapshot) | Internal |
| req_m1 … req_mN | numeric(14,2) ≥0 | Y | Requirement เดือน 1..N ตาม config (null ≠ 0) | Internal |
| req_total | numeric(16,2) | N | Total Req. (computed snapshot) | Internal |
| stock_wh01 · stock_wpp_rp | numeric(14,2) ≥0 | Y | Stock WH 01 · WPP / RP | Internal |
| stock_total | numeric(16,2) | N | Stock Total (computed snapshot) | Internal |
| avg_sale | numeric(14,2) ≥0 | Y | AVG.Sale (ไม่พิมพ์) | Internal |
| cover_months | numeric(10,2) | N | Cover (Months) (computed snapshot) | Internal |
| repeat_order | varchar(20) | N | สั่งผลิต / สั่งซื้อ / - (computed snapshot) | Internal |
| order_qty | numeric(14,2) ≥0 | Y | QTY | Internal |
| po_status | varchar(60) | Y | Status (ไม่พิมพ์) | Internal |
| delivery_date | date | Y | วันส่งมอบ (ไม่พิมพ์) | Internal |
unique (report_id, product_id, pack_size) — DUP_PRODUCT
### sfg_report_sugar
| column | type | null | ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id · report_id FK | uuid | N | | Internal |
| seq | int | N | ลำดับแถว | Internal |
| product_id · item_code · item_name | uuid · varchar | N | ITEM CODE / Descprition (snapshot · สะกดแก้ตาม DEC-07) | Internal |
| sack_kg | numeric(8,2) | N | ขนาดกระสอบ (กก.) snapshot จาก Product | Internal |
| req_sack_m1 … req_sack_mN · req_sack_total | numeric(14,2) | N | Requirement (กระสอบ) (computed snapshot) | Internal |
| stock_wh01 · stock_wpp_rp | numeric(14,2) ≥0 | Y | Stock WH 01 · WPP / RP (stock_cover = ชุดนี้ + stock_total · cover_months · repeat_order ของตารางน้ำตาล) | Internal |
| stock_total · cover_months · repeat_order | numeric · numeric · varchar | N | computed snapshot | Internal |
| pending_in | numeric(14,2) ≥0 | Y | จำนวนรอเรียกเข้าภายในสัปดาห์ | Internal |
| total_sack | numeric(16,2) | N | น้ำตาลรวม (computed) | Internal |
| plan_1_6 · plan_8_13 | numeric(14,2) ≥0 | Y | แผนผลิตช่วง 1-6 · 8-13 (ชื่อช่วงจาก config.plan_windows) | Internal |
| remain_1 · carry_over · remain_2 | numeric(16,2) | N | คงเหลือ · ยอดยกมา · คงเหลือหลังแผนช่วงหลัง (ติดลบได้) | Internal |
| buy_qty | numeric(16,2) ≥0 | N | สั่งซื้อ | Internal |
unique (report_id, product_id) — DUP_PRODUCT
### sfg_report_audit
id · report_id · action · actor_id · note · at (append-only · ไม่มี update/delete)

## §4.3 ER
sfg_report 1—N sfg_report_line · 1—N sfg_report_sugar · 1—N sfg_report_audit · 1—N attachment(ref)

## §4.5 Field Dictionary (FE)
`updated_on` · `items[].category` · `items[].pack_type` · `items[].item_type` · `items[].item_code` · `items[].item_name` · `items[].pack_size` · `items[].req_m1..m3` (ตามจำนวน config.req_window_months) · `items[].req_total` · `items[].stock_wh01` · `items[].stock_wpp_rp` · `items[].stock_total` · `items[].avg_sale` · `items[].cover_months` · `items[].repeat_order` · `items[].order_qty` · `items[].po_status` · `items[].delivery_date` · `sugar[].item_code` · `sugar[].req_sack` · `sugar[].stock_cover` · `sugar[].pending_in` · `sugar[].total_sack` · `sugar[].plan_1_6` · `sugar[].remain_1` · `sugar[].carry_over` · `sugar[].plan_8_13` · `sugar[].remain_2` · `sugar[].buy_qty`

## §4.6 Data Classification
Default Internal · PII overlay: employee_name_snapshot · ข้อมูลตัวอย่าง prototype = ข้อมูลสมมติ

## §4.7 Retention
ตามนโยบายเอกสารวางแผน/ติดตามสต็อก (ยืนยันกับ Policy Center) · ไม่ hard delete
