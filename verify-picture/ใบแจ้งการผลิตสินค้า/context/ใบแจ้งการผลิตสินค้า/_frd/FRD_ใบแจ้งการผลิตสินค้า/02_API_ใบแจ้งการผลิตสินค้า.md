# 02_API — F-TMP-004
> base `/api/v1/production-notices` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/production-notices?q&status&start_month&dept&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/production-notices/{id}` | รายละเอียด + items + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/production-notices` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/production-notices/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/production-notices/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/production-notices/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/production-notices/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/production-notices/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/production-notices/{id}/pdf` | PDF FM-PRO-12 | FN-07 |
| API-10 | GET `/production-notices/export.csv` | CSV (1 แถว/สินค้า) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/production-notices/{id}/attachments` | ไฟล์ (Document Center) | — |
| API-12 | GET `/production-notices/product-stats?product_id&start_month` | ข้อมูลบรรจุ + ยอดขายจริงเฉลี่ยตามช่วงใน config (ป้ายอ่านอย่างเดียวในฟอร์ม) | FN-10 |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ addressee_id, req_start_month:"YYYY-MM", avg_period_from, avg_period_to, stock_as_of:"YYYY-MM-DD", items:[{ product_id, req_m1, req_m2, req_m3, stock_qty?, remarks? }], attachment_ids[] }` → 422 ตาม VR-01..03 (`NEGATIVE_QTY` · `DUP_PRODUCT` · `PERIOD_RANGE`) · response มี `warnings[]` = DUP_RANGE (+ revision_no) / STOCK_EMPTY (ไม่บล็อก) · subject · revision_no · avg_* · req_total · order_qty คำนวณฝั่ง server (ไม่รับจาก client)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled)
- API-02 ของใบที่ไม่มีสิทธิ์ (รวมร่างของคนอื่น · ผู้รับก่อนอนุมัติ) → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)

## §2.3 Common
Idempotency-Key ทุก POST · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | pdr_cancelled | {ref: pdr_id, doc_no, actor, reason} | ✓ |
| ENG-NOTIFY | pdr_issued_to_addressee | {ref: pdr_id, doc_no, subject, order_total, item_count, addressee_id} | ✓ |
| ENG-DOC-STORE | store(pdf,'PDR',id,'approved_final') | | ✓ |
| ระบบวางแผนผลิต / จัดซื้อ | `pdr.approved` {pdr_id, req_start_month, revision_no, items[]} | | ประกาศ ไม่ยิง (DEC-02) |
