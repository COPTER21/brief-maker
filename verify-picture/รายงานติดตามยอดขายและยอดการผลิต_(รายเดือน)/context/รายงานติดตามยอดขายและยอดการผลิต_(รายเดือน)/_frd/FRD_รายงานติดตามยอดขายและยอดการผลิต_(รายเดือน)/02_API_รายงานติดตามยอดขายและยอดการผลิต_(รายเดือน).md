# 02_API — F-TMP-009
> base `/api/v1/sales-production-reports` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/sales-production-reports?q&status&area&plan_year&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/sales-production-reports/{id}` | รายละเอียด + lines + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/sales-production-reports` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/sales-production-reports/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/sales-production-reports/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/sales-production-reports/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/sales-production-reports/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/sales-production-reports/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/sales-production-reports/{id}/pdf` | PDF FM-PRO-07 | FN-07 |
| API-10 | GET `/sales-production-reports/export.csv` | CSV (1 แถว/สินค้า) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/sales-production-reports/{id}/attachments` | ไฟล์ (Document Center) | — |
| API-12 | GET `/sales-production-reports/config` | อ่าน SalesProductionReportConfig (avg_windows · dif_thresholds · print_months · areas) | FN-10 |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ plan_year, area_code, period_from:"YYYY-MM", period_to, updated_on:"YYYY-MM-DD", show_from_month, cutoff_month, lines:[{ product_id, req_m1..req_m12?, produced_m1..produced_m12?, actual_m1..actual_m12?, actual_prev_m1..actual_prev_m12? }], attachment_ids[] }` (ตัวเลขว่าง = null ไม่ใช่ 0) → 422 ตาม VR-01..03 (`NEGATIVE_QTY` · `NOT_A_NUMBER` · `DUP_PRODUCT` · `PERIOD_RANGE`) · response มี `warnings[]` = DUP_REPORT (+ เลขที่ใบเดิม) / ACTUAL_NO_REQ ต่อแถว (ไม่บล็อก) · `pct_dif` · `avg_*` · `total_*` คำนวณฝั่ง server (ไม่รับจาก client)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled)
- API-02 ของรายงานที่ไม่มีสิทธิ์ (รวมร่างของคนอื่น) → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)
- API-12: ค่า config ใช้ทั้ง FE และ server — FE ห้าม hardcode ช่วง Avg./เกณฑ์สี/จำนวนเดือนพิมพ์/รายการพื้นที่

## §2.3 Common
Idempotency-Key ทุก POST · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | spm_cancelled | {ref: report_id, doc_no, actor, reason} | ✓ |
| ENG-DOC-STORE | store(pdf,'SPM',id,'approved_final') | | ✓ |
| ระบบอื่น (วางแผนผลิต) | `spm.approved` {report_id, plan_year, area_code, show_from_month, lines[]} | | ประกาศ ไม่ยิง (DEC-02) |
