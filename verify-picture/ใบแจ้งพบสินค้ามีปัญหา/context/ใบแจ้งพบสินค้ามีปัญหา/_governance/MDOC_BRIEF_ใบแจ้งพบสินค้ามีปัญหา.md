# MDOC_BRIEF — PPN ใบแจ้งพบสินค้ามีปัญหา

> ใบประกาศแบบเอกสารเข้าทะเบียน F185 · ระบบ register ตอน deploy · F185 เก็บแบบ ไม่เก็บฉบับ (LD-DM-01)
> Verdict: **WARN** · source: `declaration` · สร้างโดย mdoc-declaration

## แบบเอกสาร
| หัวข้อ | ค่า |
|---|---|
| รหัส (จาก F-DOCCFG) | `PPN` |
| ชื่อ | ใบแจ้งพบสินค้ามีปัญหา · Product Problem Notice |
| หมวด / หน้าที่ | FRM แบบฟอร์ม · F01 |
| Taxonomy definition | — (รออนุมัติ definition ใหม่) |
| Module · Feature | SAL · F-TMP-011 |
| หน้าเอกสาร | `#/ppn` |
| เจ้าของแบบ | ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · role-mgr-sales |
| เวอร์ชัน | v1 — เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-09 Rev.00) |
| แบบพิมพ์ | ใบแจ้งพบสินค้ามีปัญหา (FM-PRO-09) |
| การอนุมัติ (DOA) | รอเชื่อม |
| ประกาศ (ค่าเริ่ม) | ไม่ตั้ง (ลูกค้าตั้งเองที่ F185) |


## ผลตรวจ
| กฎ | ระดับ | รายละเอียด |
|---|---|---|
| G01 | INFO | ไม่ได้ให้รายการ F-DOCCFG — ตรวจรูปแบบอย่างเดียว (ต้องเช็คว่ามี code ใน F-DOCCFG ก่อน register) |
| G04 | WARN | ยังไม่มี taxonomy_def_id — จะเข้าคิว definition ใหม่รออนุมัติ |
| G09 | WARN | doa = pending — ต้องมี DOA_BRIEF และตามปิดก่อนลูกค้าเปิดใช้ |

## Events หลัง register
| Event | ผล |
|---|---|
| `doctype.registered / doctype.version_ready` | F185: แบบใหม่ = `ready` (รอเปิดใช้งาน) · เวอร์ชันใหม่ของแบบเดิม = `update` (มีเวอร์ชันใหม่) |

## Payload
```yaml
doc_type: PPN
name_th: ใบแจ้งพบสินค้ามีปัญหา
name_en: Product Problem Notice
class_code: FRM
function_code: F01
taxonomy_def_id: null
module: SAL
feature_id: F-TMP-011
route_path: '#/ppn'
owner:
  unit: ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า
  role: role-mgr-sales
version: v1
change_note: เวอร์ชันแรก (จากแบบฟอร์มลูกค้า FM-PRO-09 Rev.00)
prints:
- ใบแจ้งพบสินค้ามีปัญหา (FM-PRO-09)
doa: pending
request_no: null
announcement_default: {}
source: declaration
```

## Dev wiring note
- register ผ่าน F185 register API ตอน deploy (pipeline) — feature ห้ามเขียนตาราง `doc_type` / `doc_type_version` เอง
- เลขที่เอกสารของฉบับ = `ENG-DOC-NUM.next('PPN', ctx)` (doccfg) · สายอนุมัติ = DOA engine (doa) · แจ้งเตือน = ENG-NOTIFY (ntf) — ไม่อยู่ในใบนี้
- เปลี่ยนแบบพิมพ์/หน้าเอกสาร = ประกาศเวอร์ชันใหม่ (v+1) พร้อม change_note — ห้ามแก้เวอร์ชันที่ register แล้ว
