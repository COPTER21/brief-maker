# NTF_BRIEF — F-TMP-003 ใบแจ้งบรรจุสินค้า
> **FINAL — ยืนยันกับ FRD** · ntf-declaration v1.2 · Verdict **PASS**
> ยิงผ่าน ENG-NOTIFY เท่านั้น ห้าม hardcode ช่องทาง · DOA events (doa_escalate, doa_pending, doa_result) มาจาก DOA engine อัตโนมัติ — ไม่อยู่ในใบนี้

| Event ID | Trigger | ผู้รับ | ข้อความ template | Channel default | ปิดได้ |
|---|---|---|---|---|---|
| pkr_cancelled | `pending_approval → cancelled` (03_LOGIC F-TMP-003-FN-06, F-TMP-003-FN-08) | current_step_approver | **{doc_no}** ถูกยกเลิกโดย {actor} — {reason} | in-app | ✓ |
| pkr_issued | `pending_approval → approved (อนุมัติขั้นสุดท้าย)` (03_LOGIC F-TMP-003-FN-04, F-TMP-003-FN-08) | doc_addressee | **{doc_no}** แจ้งความต้องการบรรจุสินค้า {period} ({line_count} รายการ) — กรุณาจัดแผนการผลิต | in-app+email | ✗ บังคับ |

## เพิ่มเข้า Event Catalog (F-NOTIFY EVENT_GROUPS)
กลุ่ม "ใบแจ้งบรรจุสินค้า" — pkr_cancelled, pkr_issued

## Dev wiring note
`ENG-NOTIFY.emit(event_id, {ref: <doc_id>, vars})` ที่ transition ตามตาราง — ห้ามเช็ค preference/ช่องทางเอง

## Quality Gate
| ระดับ | ข้อ | รายละเอียด |
|---|---|---|
| PASS | N1–N7 | ผ่านทุกข้อ |
