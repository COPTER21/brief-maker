# NTF_BRIEF — F-TMP-004 ใบแจ้งการผลิตสินค้า
> **FINAL — ยืนยันกับ FRD** · ntf-declaration v1.2 · Verdict **PASS**
> ยิงผ่าน ENG-NOTIFY เท่านั้น ห้าม hardcode ช่องทาง · DOA events (doa_escalate, doa_pending, doa_result) มาจาก DOA engine อัตโนมัติ — ไม่อยู่ในใบนี้

| Event ID | Trigger | ผู้รับ | ข้อความ template | Channel default | ปิดได้ |
|---|---|---|---|---|---|
| pdr_cancelled | `pending_approval → cancelled` (03_LOGIC F-TMP-004-FN-06, F-TMP-004-FN-08) | current_step_approver | **{doc_no}** ถูกยกเลิกโดย {actor} — {reason} | in-app | ✓ |
| pdr_issued_to_addressee | `pending_approval → approved` (03_LOGIC F-TMP-004-FN-04, F-TMP-004-FN-08) | addressee | ใบแจ้งการผลิตสินค้า **{doc_no}** ({subject}) อนุมัติแล้ว — ยอดสั่งผลิต {order_total} รายการ {item_count} | in-app | ✗ บังคับ |

## เพิ่มเข้า Event Catalog (F-NOTIFY EVENT_GROUPS)
กลุ่ม "ใบแจ้งการผลิตสินค้า" — pdr_cancelled, pdr_issued_to_addressee

## Dev wiring note
`ENG-NOTIFY.emit(event_id, {ref: <doc_id>, vars})` ที่ transition ตามตาราง — ห้ามเช็ค preference/ช่องทางเอง

## Quality Gate
| ระดับ | ข้อ | รายละเอียด |
|---|---|---|
| PASS | N1–N7 | ผ่านทุกข้อ |
