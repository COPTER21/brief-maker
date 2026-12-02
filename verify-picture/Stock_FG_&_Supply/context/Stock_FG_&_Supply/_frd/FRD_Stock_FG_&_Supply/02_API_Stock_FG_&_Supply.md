# 02_API — F-TMP-010
> base `/api/v1/stock-fg-supply-reports` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/api/v1/stock-fg-supply-reports?q&status&has_reorder&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/api/v1/stock-fg-supply-reports/{id}` | รายละเอียด + lines + sugar + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/api/v1/stock-fg-supply-reports` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/api/v1/stock-fg-supply-reports/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/api/v1/stock-fg-supply-reports/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/api/v1/stock-fg-supply-reports/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/api/v1/stock-fg-supply-reports/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/api/v1/stock-fg-supply-reports/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/api/v1/stock-fg-supply-reports/{id}/pdf` | PDF FM-PRO-08 | FN-07 |
| API-10 | GET `/api/v1/stock-fg-supply-reports/export.csv` | CSV (1 แถว/สินค้าหรือวัสดุ) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/api/v1/stock-fg-supply-reports/{id}/attachments` | ไฟล์ (Document Center) | — |
| API-12 | GET `/api/v1/stock-fg-supply-reports/config` | อ่าน StockSupplyConfig (cover_threshold_months · req_window_months · req_months · plan_windows) + ProductBOM.ratio + sack_weight_kg | FN-10 |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ updated_on:"YYYY-MM-DD", lines:[{ product_id, req_m1..req_mN?, stock_wh01?, stock_wpp_rp?, order_qty?, avg_sale?, po_status?, delivery_date? }], sugar:[{ product_id, stock_wh01?, stock_wpp_rp?, pending_in?, plan_1_6?, plan_8_13? }], attachment_ids[] }` (ตัวเลขว่าง = null ไม่ใช่ 0) → 422 ตาม VR-01..03 (`NEGATIVE_QTY` · `NOT_A_NUMBER` · `DUP_PRODUCT`) · response มี `warnings[]` = LOW_COVER ต่อแถว (Cover ต่ำกว่าเกณฑ์) / NEGATIVE_REMAIN ต่อแถวน้ำตาล (ไม่บล็อก) · `req_total` · `stock_total` · `cover_months` · `repeat_order` · ค่าคำนวณของตารางน้ำตาล คำนวณฝั่ง server (ไม่รับจาก client)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled)
- API-02 ของรายงานที่ไม่มีสิทธิ์ (รวมร่างของคนอื่น) → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)
- API-12: ค่า config ใช้ทั้ง FE และ server — FE ห้าม hardcode เกณฑ์ Cover/จำนวนเดือน/เดือนที่แสดง/ช่วงแผนน้ำตาล/กก.ต่อกระสอบ

## §2.3 Common
Idempotency-Key ทุก POST · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | sfg_cancelled | {ref: report_id, doc_no, actor, reason} | ✓ |
| ENG-DOC-STORE | store(pdf,'SFG',id,'approved_final') | | ✓ |
| ระบบอื่น (วางแผนผลิต/จัดซื้อ) | `sfg.approved` {report_id, updated_on, lines[], sugar[]} | | ประกาศ ไม่ยิง (DEC-02) |
