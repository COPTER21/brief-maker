# 02_API — F-TMP-005
> base `/api/v1/feasibilities` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/feasibilities?q&status&price_year&dept&mine_to_act&page&size&sort` | รายการตามสิทธิ์ (+ จำนวนสินค้า/ช่องทาง/Margin ติดลบ) | FN-09 |
| API-02 | GET `/feasibilities/{id}` | รายละเอียด + products + channels + ค่าคำนวณ + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/feasibilities` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/feasibilities/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/feasibilities/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/feasibilities/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/feasibilities/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/feasibilities/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/feasibilities/{id}/pdf` | PDF FM-PRO-02 (ไม่มีต้นทุน) | FN-07 |
| API-10 | GET `/feasibilities/export.csv` | CSV (1 แถว/ช่องทาง · ไม่มีต้นทุน) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/feasibilities/{id}/attachments` | ไฟล์ (Document Center) | — |
| API-12 | POST `/feasibilities/calc-preview` `{price_table, product, channels[]}` | ค่าคำนวณสดของสินค้า 1 รายการ (ป้ายอ่านอย่างเดียวในฟอร์ม · ไม่บันทึก) + ค่าเริ่มสเปกจาก Product | FN-10 |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ price_year, tp_current_effective, tp_new_effective, license_calc_year?, license_calc_date?, products:[{ price_table, product_id, wpp_code?, pulp, parent_roll_grade?, parent_roll_cost, gsm, ply, sheet_w_cm, sheet_l_cm?, length_m?, sheets?, units_per_ctn, loss_pct, cost_core.., cost_freight, tp_prev?, tp_current, tp_new, pack_per_carton, mt_*?, is_*?, mail_rsp?, gt_*?, channels:[{ channel, unit_of_sale, units_per_carton, pack_size, pack_sale, price_instore?, price_mail?, price_online_pc, gp_pct, mkt_pct?, price_exvat_pct?, parcel_pack_cost?, private_freight?, platform_fee? }] }], attachment_ids[] }` → 422 ตาม VR-001..004 (`NEGATIVE_VALUE` · `PCT_RANGE` · `UNIT_ZERO` · `SPEC_SHAPE` · `DUP_PRODUCT` · `DUP_CHANNEL` · `NO_CHANNEL` · `EFFECTIVE_ORDER`) · response มี `warnings[]` = NEGATIVE_MARGIN (ต่อช่องทาง) / NO_PRICE (ช่องทางออนไลน์ราคา 0) (ไม่บล็อก) · ค่าคำนวณทั้งหมดคิดฝั่ง server (ไม่รับจาก client)
- % ใน API เป็นสัดส่วน 0–<1 (UI กรอกเป็นเปอร์เซ็นต์)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled) · ใบ pending → ENG-NOTIFY fpt_cancelled
- API-02 ของใบที่ไม่มีสิทธิ์ (รวมร่างของคนอื่น) → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)
- API-09/10 ไม่มีคอลัมน์ต้นทุน (DEC-26)

## §2.3 Common
Idempotency-Key ทุก POST · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | fpt_cancelled | {ref: fpt_id, doc_no, actor, reason} | ✓ |
| ENG-DOC-STORE | store(pdf,'FPT',id,'approved_final') | | ✓ |
| Price List / ตั้งราคาช่องทาง | `fpt.approved` {fpt_id, price_year, products[], channels[] (ไม่มีต้นทุน)} | | ประกาศ ไม่ยิง (DEC-02) |
