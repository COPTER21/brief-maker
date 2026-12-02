# 00_OVERVIEW — F-TMP-010 Stock FG & Supply (Stock FG & Supply Report)

## §0.1 Document Control
| Field | Value |
|---|---|
| FRD | FRD-F-TMP-010 v1.0 · frd-generator-v6.2 · **Input Mode 0** (prebrief-to-devpack v2) |
| Variant | **FULL** (pages=3, states=4, approval=Y) |
| Source | BRD-TMP-010-001 (APPROVED · Prebrief Mode) · PREBRIEF_REQ-TMP-010_v2 · FORM_SPEC FM-PRO-08 · DECISIONS.lock (20 DEC) · feature.html (html-generator-v9.4 · audit FAIL 0 · self_audit PASS · e2e 21/21) |
| Module / Area | PRO / Product Planning (เทียบความต้องการกับสต็อก FG/Supply) · Core Cube · เจ้าของงาน ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า |
| Status | Ready for Dev (หลัง OQ-03/04/06 ปิด) |
| Date | 2026-10-11 |

## §0.2 Revision History
| v | วันที่ | เปลี่ยน |
|---|---|---|
| 1.0 | 2026-10-11 | สร้างจาก doc-master-pipeline ขั้น 7 (โหมดไม่เฝ้า) |

## §0.3 Scope
### In Scope
รายการ (ค้นหา/กรอง/แบ่งหน้า/CSV) · สร้าง/แก้ร่าง (3 ขั้น · รายการสินค้า/วัสดุและวัตถุดิบน้ำตาลไม่จำกัด) · หัวรายงาน REV · Update · เดือน Requirement · คำนวณ Total Req./Stock Total/Cover/Repeat Order · ตารางวัตถุดิบน้ำตาลกระสอบ (ยอดยกมา · สั่งซื้อ) · สัญลักษณ์ Cover · ดู 4 แท็บ · DOA dynamic 1 ขั้น · ไม่ผ่านการตรวจสอบ→กลับร่าง · ยกเลิก · แนบไฟล์ · PDF FM-PRO-08 Replica (หลายหน้าตามแถว) · เลข SFG
### Out of Scope
เปลี่ยนค่า/ส่งต่อระบบอื่น (DEC-01 · DEC-02) · นำเข้า Excel/CSV/Inventory · ออกใบสั่งผลิต/ใบขอซื้ออัตโนมัติ · ทำซ้ำ · ประกาศ (DEC-12)

## §0.4 Roles (COSO)
| Role | COSO | id |
|---|---|---|
| ผู้จัดทำ | Maker | owner |
| ผู้ตรวจสอบ | Checker | role-line-manager |
| เจ้าหน้าที่ควบคุมเอกสาร (หน่วยงานเจ้าของ) | Monitor · admin view | admin_role (ผูกกับ Policy Center — OQ-03) |

## §0.5 Dependencies
### Upstream
Employee (อ่าน — ผู้จัดทำ/ตำแหน่ง/หน่วยงาน) · Product F-PRODUCT-MASTER-001 (อ่าน — CTR · Sub-CTR · Type · รหัส · ชื่อ · Pack Size · น้ำหนักกระสอบ) · StockSupplyConfig (cover_threshold_months · req_window_months · req_months · plan_windows) · ProductBOM.ratio · F-DLG-001 DOA (resolve) · F-DOCCFG/F003 (doc_type SFG · status · print_config) · Organization (header_snapshot/logo)
### Downstream
ENG-NOTIFY (sfg_cancelled) · ENG-DOC-STORE (approved_final) · ระบบอื่น (ประกาศ event `sfg.approved` — **ไม่ยิงรอบนี้** DEC-02)
### External
Document Center (ไฟล์แนบ)

## §0.6 Stack
FE: SPA module `#/sfg` (อ้าง feature.html เป็น source of truth) · BE: REST `/api/v1/stock-fg-supply-reports` · PDF render ฝั่ง server จาก `form.tpl.html` (logic-less) + data contract (03 FN-07)

## §0.7 Multi-Tenant & Security
PostgreSQL RLS ต่อ tenant · สิทธิ์ดูตาม 05 §5.3 · audit append-only
### §0.7.1 Data Classification Summary
Internal: เอกสาร/ความต้องการ/สต็อก · Confidential(PII): ชื่อผู้จัดทำ snapshot

## §0.8 Open Questions
| OQ | เรื่อง | เจ้าของ | Block |
|---|---|---|---|
| OQ-01 | ตัวชี้วัด | ลูกค้า | – |
| OQ-02 | ลูกค้าเซ็นยืนยัน DEC AI-DEFAULT | Strike | ก่อน UAT |
| OQ-03 | role-line-manager ไม่อยู่ใน DOA master · admin_role ของหน่วยงาน · owner role role-mgr-sales ตรวจกับ doa-roles-contract | Strike + พี่เบิร์ด | ก่อน wire |
| OQ-04 | วาง feature ใหม่ใน FEATURE_REGISTRY + รหัส feature จริงแทน F-TMP-010 | พี่เบิร์ด | ก่อน dev |
| OQ-05 | นำเข้าสต็อก/ความต้องการ/AVG.Sale · เสนอ Requirement แถววัสดุจาก BOM | ลูกค้า | – |
| OQ-06 | Product มี CTR · Sub-CTR · Type · Pack Size · น้ำหนักกระสอบ ไหม · Stock WH 01 / WPP-RP อ่านจากไหน | Strike | ก่อน dev |
| OQ-07 | รหัส SFG · taxonomy class/function · เลข REQ จริง | Strike | ก่อน register |
| OQ-08 | แบบพิมพ์ A4 แนวตั้งหลายหน้า หรือแนวนอนตามต้นฉบับ | ลูกค้า | – |

## §0.9 Glossary
Requirement = ความต้องการรายเดือน (CTN.) · Total Req. = ผลรวมความต้องการในช่วงที่แสดง · Stock = สต็อก (CTN.) แยก WH 01 และ WPP / RP · Cover (Months) = จำนวนเดือนที่สต็อกครอบคลุมความต้องการ · Repeat Order = ข้อความ สั่งผลิต/สั่งซื้อ เมื่อ Cover ต่ำกว่าเกณฑ์ · FG = สินค้าสำเร็จรูป · Supply = ถุง/หีบ/ฟิล์ม/กล่อง/วัสดุ · CTN. = ลัง · ยอดยกมา = คงเหลือหลังแผนผลิตช่วงแรก ยกไปช่วงถัดไป

## §0.10 Pack Navigation
00 ภาพรวม · 01 UI · 02 API · 03 LOGIC · 04 DB · 05 RULES · 06 TESTS · 07 LOCKED (DEC) · INDEX · declarations/

## §0.12 Coverage Manifest
| แหล่ง | รายการ | อยู่ที่ |
|---|---|---|
| ช่องหัว F01 (FORM_SPEC) | updated_on | 01 §1.2 P-02 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องรายการสินค้า/วัสดุ F02–F18 | items[].category/pack_type/item_type/item_code/item_name/pack_size · req_m1..m3 · req_total · stock_wh01 · stock_wpp_rp · stock_total · avg_sale · cover_months · repeat_order · order_qty · po_status · delivery_date | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| ช่องวัตถุดิบน้ำตาล F19–F29 | sugar[].item_code · req_sack · stock_cover · pending_in · total_sack · plan_1_6 · remain_1 · carry_over · plan_8_13 · remain_2 · buy_qty | 01 §1.2 · 04 §4.2 · 03 FN-01/FN-07 |
| สูตร 12 | req_total · BOM · stock_total · cover · repeat_order · req_sack · stock_cover · total_sack · remain_1 · carry_over · remain_2 · buy_qty | 03 FN-01 · 05 BR-01..06 |
| ค่าคงที่ 5 | cover_threshold_months · req_window_months · ProductBOM.ratio · sack_weight_kg · req_months/plan_windows | 03 FN-10 (อ่าน config) · 05 BR-03/05/11 |
| ลงนาม | กระดาษไม่มีช่อง → ผู้จัดทำ + 1 ช่องต่อขั้น DOA (DEC-08) | 03 FN-07 sign_rows · 04 approval_chain |
| BRD S-01..S-10 | stories | 06 AC-01..AC-14 |
| BRD BR-01..18 · VR-01..05 · EC-01..13 | rules | 05 §5.1 / §5.4 / §5.5 |
| DEC-01..20 | มติ | 07 §7.0 |
| declaration | DOA · NTF · DOCCFG · MDOC | declarations/ · 03 FN-02/04/05/06/08 |
| หน้าจอ HTML | P-01 · P-02 · P-03 · M-01..04 | 01 §1.1 |
ไม่มี requirement หล่น
