# 02_API — F-TMP-011
> base `/api/v1/product-problem-notices` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/product-problem-notices?q&status&analysis&product&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-10 |
| API-02 | GET `/product-problem-notices/{id}` | รายละเอียด + chain + analysis + audit (+ warnings) | FN-10 |
| API-03 | POST `/product-problem-notices` | สร้างร่าง + ออกเลข | FN-01, FN-02 |
| API-04 | PUT `/product-problem-notices/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01 |
| API-05 | GET `/product-problem-notices/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/product-problem-notices/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/product-problem-notices/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05, FN-09 |
| API-08 | POST `/product-problem-notices/{id}/cancel` `{reason}` | ยกเลิก | FN-06, FN-09 |
| API-09 | PUT `/product-problem-notices/{id}/analysis` `{cause, corrective_action, due_date}` | บันทึก/แก้ผลวิเคราะห์ข้อ 5 (ฝ่ายผลิต) | FN-07, FN-09 |
| API-10 | GET `/product-problem-notices/{id}/pdf` | PDF FM-PRO-09 | FN-08 |
| API-11 | GET `/product-problem-notices/export.csv` | CSV (1 แถว/ใบ) ตามตัวกรอง | FN-10 |
| API-12 | POST/DELETE `/product-problem-notices/{id}/attachments` | ไฟล์/ภาพประกอบ (Document Center) | — |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ found_date, reporter_name, reporter_address?, reporter_phone?, product_id, packing?, mfg_date?, exp_date?, problem_detail, attachments_kind[], attachment_ids[] }` → 422 ตาม VR-01..03 · response มี `warnings[]` = FOUND_AFTER_DOC_DATE / EXP_BEFORE_MFG (ไม่บล็อก)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04)
- API-07: 403 `NOT_CURRENT_APPROVER` · 422 `REASON_REQUIRED` (reject)
- API-08: 403 `NOT_OWNER` (ไม่ใช่เจ้าของ/admin) · 409 `NOT_CANCELLABLE` (approved/cancelled)
- API-09: 403 `NOT_PRODUCTION_USER` · 409 `NOT_APPROVED` (ใบยังไม่อนุมัติ) · 422 `VALIDATION` · response มี `warnings[]` = DUE_AFTER_SLA / DUE_BEFORE_DOC_DATE (ไม่บล็อก)
- API-02 ของใบที่ไม่มีสิทธิ์ → 404 `NOT_FOUND` (ไม่เปิดเผยว่ามี)

## §2.3 Common
Idempotency-Key ทุก POST/PUT · optimistic lock `version` → 409 STALE · audit ทุก write (append-only) · multi-tenant RLS

## §2.4 API → Logic Trace
ดูตาราง §2.1 คอลัมน์ Logic (ครบทุก API)

## §2.X Cross-Module Contract
| ปลายทาง | Event/Call | Payload | รอบนี้ |
|---|---|---|---|
| ENG-NOTIFY | ppn_cancelled | {ref: ppn_id, doc_no, actor, reason} | ✓ |
| ENG-NOTIFY | ppn_awaiting_production | {ref: ppn_id, doc_no, sla_days} → department:production | ✓ |
| ENG-NOTIFY | ppn_analysis_completed | {ref: ppn_id, doc_no, due_date} → document_owner | ✓ |
| ENG-DOC-STORE | store(pdf,'PPN',id,'approved_final') | | ✓ |
| F-TMP-002 / QC | `ppn.approved` {ppn_id, product_id, problem_detail} | | ประกาศ ไม่ยิง (DEC-02) |
