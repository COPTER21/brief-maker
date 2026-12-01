# 02_API — F-TMP-002
> base `/api/v1/product-complaint-summaries` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/product-complaint-summaries?q&status&month&dept&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/product-complaint-summaries/{id}` | รายละเอียด + lines + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/product-complaint-summaries` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/product-complaint-summaries/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/product-complaint-summaries/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/product-complaint-summaries/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/product-complaint-summaries/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/product-complaint-summaries/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/product-complaint-summaries/{id}/pdf` | PDF FM-PRO-010 | FN-07 |
| API-10 | GET `/product-complaint-summaries/export.csv` | CSV (1 แถว/ข้อร้องเรียน) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/product-complaint-summaries/{id}/attachments` | ไฟล์ (Document Center) | — |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ report_month:"YYYY-MM", lines:[{ ref_doc_no, product_id, complaint_detail, customer_id, received_by_unit_id, claim_sent_date?, cause?, corrective_action?, reply_received_date?, status }], attachment_ids[] }` → 422 ตาม VR-01..02 · response มี `warnings[]` = DUP_MONTH / REPLY_BEFORE_CLAIM (ไม่บล็อก)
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
| ENG-NOTIFY | pcr_cancelled | {ref: pcr_id, doc_no, actor, reason} | ✓ |
| ENG-DOC-STORE | store(pdf,'PCR',id,'approved_final') | | ✓ |
| QC / Sales Return | `pcr.approved` {pcr_id, report_month, lines[]} | | ประกาศ ไม่ยิง (DEC-02) |
