# 04_DB — F-TMP-001

## §4.1 Table Overview
| Table | ใช้ |
|---|---|
| `master_plan` | header (1 แผน = 1 ปี) |
| `master_plan_product` | ผลิตภัณฑ์ในแผน |
| `master_plan_step` | ขั้นตอน + แถบเวลา |
| `master_plan_budget` | งบประมาณต่อผลิตภัณฑ์ |
| `master_plan_audit` | ประวัติ append-only |
| (Document Center) `attachment` | ไฟล์แนบ (ref_type='MPD') |

## §4.2 Per-Table
### master_plan
| column | type | null | ช่องบนกระดาษ / หมายเหตุ | Class |
|---|---|---|---|---|
| id | uuid PK | N | | Internal |
| tenant_id | uuid | N | RLS | Internal |
| doc_no | varchar(30) unique/tenant | N | เลขที่ (ENG-DOC-NUM · MPD) | Internal |
| doc_date | date | N | วันที่จัดทำ | Internal |
| status | enum(draft,pending,approved,cancelled) | N | | Internal |
| plan_year | smallint | N | ปีแผน (หัวเรื่อง "MASTER PLAN - PRODUCT DEVELOPMENT 2026") | Internal |
| timeline_start | date | N | คอลัมน์สัปดาห์แรก (วันจันทร์) | Internal |
| timeline_weeks | smallint | N | snapshot จาก PlanConfig.timeline_weeks ตอนสร้าง | Internal |
| employee_id | uuid | N | ผู้จัดทำ (soft-ref F-EMP-001) | Internal |
| employee_name_snapshot / position_snapshot / dept_snapshot | varchar(200) | N/Y/Y | ผู้ลงชื่อ "ขอแสดงความนับถือ" (PII) | Confidential·PII |
| header_snapshot | jsonb | N | Organization (ชื่อ · โลโก้) ณ ออกเลข | Internal |
| approval_chain | jsonb | Y | [{step, approver_role, label, assignee, status, at, note}] freeze ตอนส่ง | Internal |
| doa_ref | varchar(40) | Y | doa_entry_ref (DOA-MPD-01) | Internal |
| approved_by | uuid | Y | ผู้อนุมัติขั้นสุดท้าย | Internal |
| returned_by / returned_at / returned_reason | uuid/timestamptz/text | Y | ไม่อนุมัติ→ร่าง (DEC-11) | Internal |
| submitted_at · created_by/at · updated_by/at · row_version | | | optimistic lock (409 STALE) | Internal |

### master_plan_product
| column | type | null | ช่องบนกระดาษ | 
|---|---|---|---|
| id · plan_id FK · seq (ระบบรัน · DEC-16) | uuid · uuid · smallint | N | ลำดับ |
| brand | varchar(40) | N | Brand (config list) |
| category | varchar(40) | N | Category |
| product_name_en | varchar(200) | N | Product Name |
| product_name_th | varchar(200) | Y | ชื่อไทย (บรรทัด 2) |
| product_type | varchar(40) | N | Type |
| target_year | smallint | Y | ปีเป้าหมาย (บรรทัด 2 ใต้ Type · DEC-19) |
| channel | varchar(40) | N | Channel |
| main_responsible_id | uuid | Y | Main Responsible (F-EMP-001 · PII) |
| backup_plan | text | Y* | Back up Plan (*บังคับก่อนส่ง) |
| timeline_note | varchar(500) | Y | หมายเหตุบนแถบเวลา |

### master_plan_step
| column | type | null | ช่องบนกระดาษ |
|---|---|---|---|
| id · product_id FK · seq | | N | |
| process | varchar(60) | N | Process (รายการมาตรฐาน · DEC-20) |
| week_from / week_to | date | Y | ช่องระบายสีในตาราง WK (วันจันทร์) · week_to ≥ week_from |
| milestone_label | varchar(40) | Y | ป้ายในแถบ (MT · GT/Online · 1-Feb-27) |

### master_plan_budget
| column | type | null | ช่องบนกระดาษ |
|---|---|---|---|
| id · product_id FK · seq | | N | |
| item | varchar(200) | N | งบประมาณ (รายการ) |
| account_code | varchar(30) | N | รหัสบัญชี (คอลัมน์ Type) |
| budget_code | varchar(30) | N | รหัสงบ (คอลัมน์ Channel · OQ-04) |
| amount | numeric(14,2) > 0 | N | จำนวนเงิน (คอลัมน์ Main Responsible) |

### master_plan_audit
id · plan_id · act · by · at · note · tone — append-only

## §4.3 Config (feature-owned)
PlanConfig.timeline_weeks (default 57) · options brand/category/product_type/channel/process (ค่าเริ่มจาก FM-PRO-01)
