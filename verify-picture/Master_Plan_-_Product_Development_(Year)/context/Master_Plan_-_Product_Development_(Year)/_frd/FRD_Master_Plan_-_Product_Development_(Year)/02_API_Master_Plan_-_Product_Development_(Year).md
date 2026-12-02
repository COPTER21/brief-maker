# 02_API — F-TMP-001 (prefix /api/mpd)

| API | Method · Path | ใช้ | FN | Error |
|---|---|---|---|---|
| API-01 | GET /plans?q&status&year&page | รายการที่มองเห็น | FN-09 | — |
| API-02 | GET /plans/{id} | ดูแผน | FN-09 | 404 NOT_FOUND |
| API-03 | POST /plans | บันทึกครั้งแรก (ร่าง) + ออกเลข | FN-01, FN-02 | 422 VALIDATION · 409 DOC_TYPE_INACTIVE |
| API-04 | PUT /plans/{id} | แก้ร่าง | FN-01 | 403 NOT_OWNER · 409 NOT_DRAFT · 409 STALE |
| API-05 | GET /plans/{id}/doa-preview | resolve สาย DOA ให้ modal | FN-03 | — |
| API-06 | POST /plans/{id}/submit {assignees[]} | ส่งอนุมัติ | FN-01(forSubmit), FN-03 | 422 BACKUP_PLAN_REQUIRED · 422 ASSIGNEE_IS_OWNER |
| API-07 | POST /plans/{id}/decide {approve\|reject, note} | อนุมัติ / ไม่อนุมัติ→ร่าง | FN-04 / FN-05 (+FN-08) | 403 NOT_CURRENT_APPROVER · 422 REASON_REQUIRED |
| API-08 | POST /plans/{id}/cancel {reason} | ยกเลิก | FN-06 (+FN-08) | 403 · 409 · 422 REASON_REQUIRED |
| API-09 | GET /plans/{id}/pdf | PDF FM-PRO-01 | FN-07 | — |
| API-10 | GET /plans/export.csv | CSV ตามตัวกรอง | FN-09 | — |

events (ENG-NOTIFY): **mpd_cancelled** (API-08) · **mpd_responsible_assigned** (API-07 อนุมัติครบ) · doa_pending/doa_result = DOA engine
