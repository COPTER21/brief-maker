# 02_API — F-TMP-008
> base `/api/v1/factory-readiness-assessments` · tenant จาก token (RLS) · ทุก write ต้องมี `If-Match: version` (optimistic) + `Idempotency-Key`

## §2.1 API Overview
| ID | Method · Path | ใช้ทำ | Logic |
|---|---|---|---|
| API-01 | GET `/factory-readiness-assessments?q&status&result&product&supplier&mine_to_act&page&size&sort` | รายการตามสิทธิ์ | FN-09 |
| API-02 | GET `/factory-readiness-assessments/{id}` | รายละเอียด + scores + chain + audit (+ warnings) | FN-09 |
| API-03 | POST `/factory-readiness-assessments` | สร้างร่าง + ออกเลข | FN-01, FN-02, FN-10 |
| API-04 | PUT `/factory-readiness-assessments/{id}` | แก้ร่าง (เจ้าของ · draft) | FN-01, FN-10 |
| API-05 | GET `/factory-readiness-assessments/{id}/doa-preview` | resolve สายค่าเริ่ม (slot) | FN-03 |
| API-06 | POST `/factory-readiness-assessments/{id}/submit` `{assignees[]}` | ส่ง · snapshot chain | FN-03 |
| API-07 | POST `/factory-readiness-assessments/{id}/decide` `{decision: approve\|reject, note}` | ตัดสินขั้นปัจจุบัน | FN-04, FN-05 |
| API-08 | POST `/factory-readiness-assessments/{id}/cancel` `{reason}` | ยกเลิก | FN-06 |
| API-09 | GET `/factory-readiness-assessments/{id}/pdf` | PDF FM-PRO-05 | FN-07 |
| API-10 | GET `/factory-readiness-assessments/export.csv` | CSV (1 แถว/รายการตรวจ) ตามตัวกรอง | FN-09 |
| API-11 | POST/DELETE `/factory-readiness-assessments/{id}/attachments` | ไฟล์ (Document Center) | — |
| API-12 | GET `/factory-readiness-template` | แม่แบบรายการตรวจ (หมวด/ข้อ/คะแนนเต็ม/grade_bands) สำหรับ FE | FN-01 |

## §2.2 Contract สำคัญ
- API-03/04 body: `{ product_id, supplier_id, inspection_location, inspection_date:"YYYY-MM-DD", scores:[{ item_no, score, remark? }], attachment_ids[] }` → 422 ตาม VR-01..05 · server เติม inspector snapshot · total_score · result · max_score/item_text (จากแม่แบบ) — ไม่รับจาก client · response มี `warnings[]` = LOW_SCORE_NO_REMARK (ไม่บล็อก)
- API-06: 409 `NOT_DRAFT` · 422 `ASSIGNEE_REQUIRED` · 422 `SELF_APPROVAL` (BR-DOA-04) · 422 `SCORES_INCOMPLETE`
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
| ENG-NOTIFY | fra_cancelled | {ref: fra_id, doc_no, actor, reason} | ✓ |
| ENG-NOTIFY | fra_result_attention | {ref: fra_id, doc_no, product_name, result, total_score, owner} | ✓ (เมื่อ result ≠ pass) |
| ENG-DOC-STORE | store(pdf,'FRA',id,'approved_final') | | ✓ |
| ติดตามแก้ไข/อนุญาตผลิต | `fra.approved` {fra_id, product_id, supplier_id, result, total_score, scores[]} | | ประกาศ ไม่ยิง (DEC-02) |
