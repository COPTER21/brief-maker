# MDOC_BRIEF — MPD Master Plan - Product Development (Year)

> ใบประกาศแบบเอกสารเข้าทะเบียน F185 · ระบบ register ตอน deploy · F185 เก็บแบบ ไม่เก็บฉบับ (LD-DM-01)
> Verdict: **WARN** · source: `declaration` · สร้างโดย mdoc-declaration

## แบบเอกสาร
| หัวข้อ | ค่า |
|---|---|
| รหัส (จาก F-DOCCFG) | `MPD` |
| ชื่อ | Master Plan - Product Development (Year) · Master Plan - Product Development |
| หมวด / หน้าที่ | PLN แผนงาน · F01 |
| Taxonomy definition | — (รออนุมัติ definition ใหม่) |
| Module · Feature | Marketing · F-TMP-001 |
| หน้าเอกสาร | `#/product-dev-master-plan` |
| เจ้าของแบบ | ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · role-ceo |
| เวอร์ชัน | v1 — เวอร์ชันแรก |
| แบบพิมพ์ | FM-PRO-01 Master Plan - Product Development (Year) |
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
doc_type: MPD
name_th: Master Plan - Product Development (Year)
name_en: Master Plan - Product Development
class_code: PLN
function_code: F01
taxonomy_def_id: null
module: Marketing
feature_id: F-TMP-001
route_path: '#/product-dev-master-plan'
owner:
  unit: ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า
  role: role-ceo
version: v1
change_note: เวอร์ชันแรก
prints:
- FM-PRO-01 Master Plan - Product Development (Year)
doa: pending
announcement_default: {}
source: declaration
```

## Dev wiring note
- register ผ่าน F185 register API ตอน deploy (pipeline) — feature ห้ามเขียนตาราง `doc_type` / `doc_type_version` เอง
- เลขที่เอกสารของฉบับ = `ENG-DOC-NUM.next('MPD', ctx)` (doccfg) · สายอนุมัติ = DOA engine (doa) · แจ้งเตือน = ENG-NOTIFY (ntf) — ไม่อยู่ในใบนี้
- เปลี่ยนแบบพิมพ์/หน้าเอกสาร = ประกาศเวอร์ชันใหม่ (v+1) พร้อม change_note — ห้ามแก้เวอร์ชันที่ register แล้ว
