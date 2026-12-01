# MDOC_BRIEF — PKR ใบแจ้งบรรจุสินค้า

> ใบประกาศแบบเอกสารเข้าทะเบียน F185 · ระบบ register ตอน deploy · F185 เก็บแบบ ไม่เก็บฉบับ (LD-DM-01)
> Verdict: **WARN** · source: `declaration` · สร้างโดย mdoc-declaration

## แบบเอกสาร
| หัวข้อ | ค่า |
|---|---|
| รหัส (จาก F-DOCCFG) | `PKR` |
| ชื่อ | ใบแจ้งบรรจุสินค้า · Product Packing Requirement Memo |
| หมวด / หน้าที่ | INT เอกสารภายใน · F01 |
| Taxonomy definition | — (รออนุมัติ definition ใหม่) |
| Module · Feature | SAL · F-TMP-003 |
| หน้าเอกสาร | `#/pkr` |
| เจ้าของแบบ | ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · role-mgr-sales |
| เวอร์ชัน | v1 — เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-011 Rev.00) |
| แบบพิมพ์ | ใบแจ้งบรรจุสินค้า (FM-PRO-011) |
| การอนุมัติ (DOA) | รอเชื่อม |
| ประกาศ (ค่าเริ่ม) | ไม่ตั้ง (ลูกค้าตั้งเองที่ F185) |


## ผลตรวจ
| กฎ | ระดับ | รายละเอียด |
|---|---|---|
| G04 | WARN | ยังไม่มี taxonomy_def_id — จะเข้าคิว definition ใหม่รออนุมัติ |
| G09 | WARN | doa = pending — ต้องมี DOA_BRIEF และตามปิดก่อนลูกค้าเปิดใช้ |

## Events หลัง register
| Event | ผล |
|---|---|
| `doctype.registered / doctype.version_ready` | F185: แบบใหม่ = `ready` (รอเปิดใช้งาน) · เวอร์ชันใหม่ของแบบเดิม = `update` (มีเวอร์ชันใหม่) |

## Payload
```yaml
doc_type: PKR
name_th: ใบแจ้งบรรจุสินค้า
name_en: Product Packing Requirement Memo
class_code: INT
function_code: F01
taxonomy_def_id: null
module: SAL
feature_id: F-TMP-003
route_path: '#/pkr'
owner:
  unit: ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า
  role: role-mgr-sales
version: v1
change_note: เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-011 Rev.00)
prints:
- ใบแจ้งบรรจุสินค้า (FM-PRO-011)
doa: pending
request_no: null
announcement_default: {}
source: declaration
```

## Dev wiring note
- register ผ่าน F185 register API ตอน deploy (pipeline) — feature ห้ามเขียนตาราง `doc_type` / `doc_type_version` เอง
- เลขที่เอกสารของฉบับ = `ENG-DOC-NUM.next('PKR', ctx)` (doccfg) · สายอนุมัติ = DOA engine (doa) · แจ้งเตือน = ENG-NOTIFY (ntf) — ไม่อยู่ในใบนี้
- เปลี่ยนแบบพิมพ์/หน้าเอกสาร = ประกาศเวอร์ชันใหม่ (v+1) พร้อม change_note — ห้ามแก้เวอร์ชันที่ register แล้ว
