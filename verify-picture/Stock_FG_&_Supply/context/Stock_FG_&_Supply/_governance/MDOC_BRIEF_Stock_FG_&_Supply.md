# MDOC_BRIEF — SFG Stock FG & Supply

> ใบประกาศแบบเอกสารเข้าทะเบียน F185 · ระบบ register ตอน deploy · F185 เก็บแบบ ไม่เก็บฉบับ (LD-DM-01)
> Verdict: **WARN** · source: `declaration` · สร้างโดย mdoc-declaration

## แบบเอกสาร
| หัวข้อ | ค่า |
|---|---|
| รหัส (จาก F-DOCCFG) | `SFG` |
| ชื่อ | Stock FG & Supply · Stock FG & Supply Report |
| หมวด / หน้าที่ | RPT รายงานและการประเมิน · F01 |
| Taxonomy definition | — (รออนุมัติ definition ใหม่) |
| Module · Feature | PRO · F-TMP-010 |
| หน้าเอกสาร | `#/sfg` |
| เจ้าของแบบ | ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · role-mgr-sales |
| เวอร์ชัน | v1 — เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-08) |
| แบบพิมพ์ | Stock FG & Supply (FM-PRO-08) |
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
doc_type: SFG
name_th: Stock FG & Supply
name_en: Stock FG & Supply Report
class_code: RPT
function_code: F01
taxonomy_def_id: null
module: PRO
feature_id: F-TMP-010
route_path: '#/sfg'
owner:
  unit: ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า
  role: role-mgr-sales
version: v1
change_note: เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-08)
prints:
- Stock FG & Supply (FM-PRO-08)
doa: pending
request_no: null
announcement_default: {}
source: declaration
```

## Dev wiring note
- register ผ่าน F185 register API ตอน deploy (pipeline) — feature ห้ามเขียนตาราง `doc_type` / `doc_type_version` เอง
- เลขที่เอกสารของฉบับ = `ENG-DOC-NUM.next('SFG', ctx)` (doccfg) · สายอนุมัติ = DOA engine (doa) · แจ้งเตือน = ENG-NOTIFY (ntf) — ไม่อยู่ในใบนี้
- เปลี่ยนแบบพิมพ์/หน้าเอกสาร = ประกาศเวอร์ชันใหม่ (v+1) พร้อม change_note — ห้ามแก้เวอร์ชันที่ register แล้ว
