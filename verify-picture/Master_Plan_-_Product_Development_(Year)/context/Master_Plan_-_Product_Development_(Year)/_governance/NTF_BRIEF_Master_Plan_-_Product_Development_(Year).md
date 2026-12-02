# NTF_BRIEF — F-TMP-001 Master Plan - Product Development (Year)
> **FINAL — ยืนยันกับ FRD** · ntf-declaration v1.2 · Verdict **PASS**
> ยิงผ่าน ENG-NOTIFY เท่านั้น ห้าม hardcode ช่องทาง · DOA events (doa_escalate, doa_pending, doa_result) มาจาก DOA engine อัตโนมัติ — ไม่อยู่ในใบนี้

| Event ID | Trigger | ผู้รับ | ข้อความ template | Channel default | ปิดได้ |
|---|---|---|---|---|---|
| mpd_cancelled | `pending_approval → cancelled` (03_LOGIC F-TMP-001-FN-06, F-TMP-001-FN-08) | current_step_approver | **{doc_no}** ถูกยกเลิกโดย {actor} — {reason} | in-app | ✓ |
| mpd_responsible_assigned | `→ approved · ต่อผลิตภัณฑ์ที่มี Main Responsible` (03_LOGIC F-TMP-001-FN-04, F-TMP-001-FN-08) | products[].main_responsible | แผน **{doc_no}** ปี {plan_year} อนุมัติแล้ว — คุณเป็นผู้รับผิดชอบหลักของ {product_name} | in-app | ✓ |

## เพิ่มเข้า Event Catalog (F-NOTIFY EVENT_GROUPS)
กลุ่ม "Master Plan - Product Development (Year)" — mpd_cancelled, mpd_responsible_assigned

## Dev wiring note
`ENG-NOTIFY.emit(event_id, {ref: <doc_id>, vars})` ที่ transition ตามตาราง — ห้ามเช็ค preference/ช่องทางเอง

## Quality Gate
| ระดับ | ข้อ | รายละเอียด |
|---|---|---|
| PASS | N1–N7 | ผ่านทุกข้อ |
