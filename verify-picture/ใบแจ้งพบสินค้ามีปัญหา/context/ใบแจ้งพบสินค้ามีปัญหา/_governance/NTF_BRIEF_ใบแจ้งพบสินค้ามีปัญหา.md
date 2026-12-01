# NTF_BRIEF — F-TMP-011 ใบแจ้งพบสินค้ามีปัญหา
> **FINAL — ยืนยันกับ FRD** · ntf-declaration v1.2 · Verdict **PASS**
> ยิงผ่าน ENG-NOTIFY เท่านั้น ห้าม hardcode ช่องทาง · DOA events (doa_escalate, doa_pending, doa_result) มาจาก DOA engine อัตโนมัติ — ไม่อยู่ในใบนี้

| Event ID | Trigger | ผู้รับ | ข้อความ template | Channel default | ปิดได้ |
|---|---|---|---|---|---|
| ppn_cancelled | `pending_approval → cancelled` (03_LOGIC F-TMP-011-FN-06, F-TMP-011-FN-09) | current_step_approver | **{doc_no}** ถูกยกเลิกโดย {actor} — {reason} | in-app | ✓ |
| ppn_awaiting_production | `pending_approval → approved (รอฝ่ายผลิตวิเคราะห์)` (03_LOGIC F-TMP-011-FN-04, F-TMP-011-FN-09) | department:production | **{doc_no}** อนุมัติแล้ว — รอฝ่ายผลิตระบุสาเหตุและวิธีแก้ไข (ข้อ 5) ภายใน {sla_days} วันทำการ | in-app | ✗ บังคับ |
| ppn_analysis_completed | `awaiting_production → analyzed` (03_LOGIC F-TMP-011-FN-07, F-TMP-011-FN-09) | document_owner | **{doc_no}** ฝ่ายผลิตวิเคราะห์ปัญหาแล้ว — กำหนดแก้ไข/ป้องกันแล้วเสร็จ {due_date} | in-app | ✓ |

## เพิ่มเข้า Event Catalog (F-NOTIFY EVENT_GROUPS)
กลุ่ม "ใบแจ้งพบสินค้ามีปัญหา" — ppn_cancelled, ppn_awaiting_production, ppn_analysis_completed

## Dev wiring note
`ENG-NOTIFY.emit(event_id, {ref: <doc_id>, vars})` ที่ transition ตามตาราง — ห้ามเช็ค preference/ช่องทางเอง

## Quality Gate
| ระดับ | ข้อ | รายละเอียด |
|---|---|---|
| PASS | N1–N7 | ผ่านทุกข้อ |
