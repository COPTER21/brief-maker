# 02_API — F-TMP-003
> base `/api/v1/packing-requirements` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/packing-requirements?q&status&month&group&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/packing-requirements/{id}` | รายละเอียด + lines + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/packing-requirements` | สร้างร่าง + ออกเลข | FN-01, FN-02, FN-10 |
| API-04 | PUT `/packing-requirements/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01, FN-10 |
| API-05 | GET `/packing-requirements/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/packing-requirements/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/packing-requirements/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/packing-requirements/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/packing-requirements/{id}/pdf` | PDF FM-PRO-011 | FN-07 |
| API-10 | GET `/packing-requirements/export.csv` | CSV (1 แถว/รายการสินค้า) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/packing-requirements/{id}/attachments` | ไฟล์ (Document Center) | — |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ req_month_1:"YYYY-MM", to_employee_id, item_category_id, stock_as_of?:"YYYY-MM-DD", lines:[{ line_status, product_id, stock_qty?, qty_m1?, qty_m2?, qty_m3?, line_rev?, remarks? }], attachment_ids[] }` → 422 ตาม VR-01..05 · server คำนวณ req_month_2/3 · period_label · requirement_year · subject · qty_total (ไม่รับจาก client) · response มี `warnings[]` = DUP_ITEM / NO_QTY (ไม่บล็อก)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled)
- API-02 ของใบที่ไม่มีสิทธิ์ → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)

## §2.3 Common
Idempotency-Key ทุก POST · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | pkr_cancelled | {ref: pkr_id, doc_no, actor, reason} | ✓ |
| ENG-NOTIFY | pkr_issued | {ref: pkr_id, doc_no, period, line_count, to_employee_id} | ✓ |
| ENG-DOC-STORE | store(pdf,'PKR',id,'approved_final') | | ✓ |
| วางแผนการผลิต | `pkr.approved` {pkr_id, period, item_category_id, lines[]} | | ประกาศ ไม่ยิง (DEC-02) |
