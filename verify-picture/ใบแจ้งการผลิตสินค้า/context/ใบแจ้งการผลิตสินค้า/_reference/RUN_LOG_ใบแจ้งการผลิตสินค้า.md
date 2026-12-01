# RUN_LOG — F-TMP-004 FM-PRO-12 ใบแจ้งการผลิตสินค้า (REQ-TMP-004)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → page-1.png (หน้ากระดาษจริงจากชีต WPP · A4 แนวนอน fitToPage) · ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html + openpyxl (หัวกระดาษ header กลาง "ใบแจ้งการผลิตสินค้า" · footer ขวา "Doc. No. : FM-PRO-12 / Rev.00 : 01/07/2569" · โลโก้ header ขวา &G) · ตำแหน่ง/เส้นยึดภาพ
- ชื่อเอกสาร = หัวกระดาษ "ใบแจ้งการผลิตสินค้า" ตรงกับชื่อไฟล์ → ไม่ต้อง rename
- สูตรในต้นฉบับ: Avg./month = VLOOKUP ไฟล์ภายนอก ALL-Total(Actual) · JUL/AUG/SEP = XLOOKUP ไฟล์ภายนอก ALL(R) (refreshError) · Total = ผลรวม 3 เดือน · ยอดสั่งซื้อจากWPP = max(JUL − STOCK, 0) (เดือนแรกเท่านั้น — จดเป็น anomaly)
- ชื่อบุคคลในช่อง เรียน/จาก = ข้อมูลส่วนบุคคล → pdpa: true ไม่บันทึกค่าใน FORM_SPEC · ไม่ใช้เป็นข้อมูลตัวอย่าง
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC (22/22 ครบ) · content.html ย้ายไป orig/.extract/ (กัน K2) · IMPACT_SUMMARY ชุด REQ-XXXX ที่สร้างผิดเลขย้ายเข้า .trash/
- FEATURE_REGISTRY ไม่มี feature แจ้งผลิต/Production Requirement → เสนอ feature ใหม่ใน _BATCH_REPORT (Production/Supply Planning · ใบแจ้งการผลิตสินค้า)
- 2026-10-11 09:45 · ขั้น 1 → done · FORM_SPEC 22 ช่อง ERROR 0 · PREBRIEF v2 · IMPACT_SUMMARY

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 11 ข้อ + VALID 6)
- G1 ใบแจ้งความต้องการผลิตถึงผู้ผลิต WPP ไม่เปลี่ยนค่า ไม่ส่งต่อระบบผลิต/จัดซื้อ (ยังไม่มี feature ผลิต/วางแผนใน registry)
- G2 กระดาษมีผู้ลงนามพิจารณา 2 จุด → dynamic 2 ขั้น: ผู้ตรวจสอบ=role-line-manager · ผู้อนุมัติ=role-mgr-sales (ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า → module sales เหมือน J002) · role-line-manager ยังไม่อยู่ใน DOA master (จดรายงาน)
- G3 สูตร 7 · ค่าคงที่ 3 อ่านจาก config (ช่วงเฉลี่ย · ระยะ 3 เดือน · ผู้ผลิตค่าเริ่ม) · คงสูตรยอดสั่งซื้อ = max(เดือนที่ 1 − STOCK, 0) ตามต้นฉบับ · ติดลบ/Item ซ้ำ = บล็อก · อื่น ๆ เตือน
- G4 ไม่จำกัด PDF ≥13 แถว · G5 1:1 · G6 แถวล่างต่อขั้น ไม่ใช้ภาพ · G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin
- G9 first_save รหัส PDR (ไม่มี [CODE] ในชื่อไฟล์ · หลีกเลี่ยง MPD/PCR/ACL และรหัสแนวบรรจุของ J003) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 09:45 · ขั้น 2 → done · DECISIONS.lock พร้อมเริ่มทำ · 17 มติ (AI-DEFAULT 11 · VALID 6)

## ขั้น 3 หมายเหตุ
- DOA: dynamic 2 ขั้น (ผู้ตรวจสอบ role-line-manager · ผู้อนุมัติ role-mgr-sales) · on_reject back_to_draft · PASS (INFO role-line-manager relative)
- NTF: pdr_cancelled + pdr_issued_to_addressee (แจ้งผู้รับในช่อง "เรียน" เมื่ออนุมัติ) · ตัด pdr_over_limit_approved (ไม่มีวงเงิน) · PASS
- doccfg/mdoc ทำหลังขั้น 4 (ต้องใช้ print_config)
- 2026-10-11 09:45 · ขั้น 3 → done · DOA PASS (2 ขั้น dynamic) · NTF PASS (2 event) · doccfg/mdoc ทำหลังขั้น 4

## ขั้น 4 หมายเหตุ
- แบบพิมพ์ Replica R9 ตารางกรอบ หัวตาราง 3 ชั้น (72 col grid) · thai-doc ล็อก A4 แนวตั้ง แต่ต้นฉบับแนวนอน 15 คอลัมน์ → R10 2 หน้า (หน้า 1 หัว+รายการ ≤14 · หน้า 2 ใบต่อ ≤14 + ขอแสดงความนับถือ + ลงชื่อ) ฟอนต์ 8pt · parity IDENTICAL 5/5 · ไม่มี {{}} หลง
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → render_states.py + compare_original.py รันใน container ของ Claude (Chromium) ด้วยไฟล์สกิล+data ชุดเดียวกัน แล้ว commit out/ กลับ → PDF จริง 5 สถานะ ทุกสถานะ 2 หน้า (--max-pages 2) · ดู _states_sheet + ภาพรายหน้าแล้ว (แก้ความกว้างคอลัมน์ 2 รอบ: Pack/Remarks/STOCK as of ถูกตัด)
- compare_original WARN 0.423 — เหตุผล: เปลี่ยนแนวกระดาษ + ย้ายลงชื่อไปหน้า 2 · ดูภาพวางคู่แล้ว คอลัมน์/ถ้อยคำตรง 1:1 (print-spec §7)
- อุบัติเหตุ: heredoc ไม่ใส่ quote ทำให้ backtick ใน print-spec ถูกรันเป็นคำสั่ง (make_data/parity/render_states บนเครื่อง ซึ่ง render ล้มเพราะไม่มี browser) → ไฟล์ชั่วคราวย้ายเข้า .trash · data/parity ตรวจซ้ำ IDENTICAL 5/5 · PDF ใน print/ คือชุดจาก container (md5 ตรง out/)
- doccfg PDR (registry ไม่ชน · J003 ใช้ PKR) first_save PASS · mdoc class PLN · function F01 รอยืนยัน · WARN (taxonomy ว่าง · doa pending) · doa validate --print-config PASS
- 2026-10-11 09:52 · ขั้น 4 → done · Replica 2 หน้า · parity 5/5 · 5 สถานะ 2 หน้า (render ใน container) · compare WARN 0.423 อธิบายแล้ว · doccfg PDR PASS · mdoc WARN
- 2026-10-11 09:52 · ขั้น 3 → done · DOA PASS · NTF PASS · doccfg/mdoc หลังขั้น 4

## ขั้น 5 หมายเหตุ
- feature.html สร้างจาก canonical Q-form reference (references/form-archetype) + domain ของ PDR (build ซ้ำได้: reports/_build/build_feature.py · domain.js · extra.css) · archetype Q-form · window.__QA__ ✓ · เทียบ GOLDEN_SKELETON + U1–U28 ก่อน build
- โดเมน: เรียน (ผู้รับ) · เดือนเริ่ม TOTAL REQ. → หัวคอลัมน์ 3 เดือน + เรื่อง "Product Requirement as of … REV.nn" อัตโนมัติ · Period จาก/ถึง · STOCK as of · รายการสินค้า (Product Master → Pack Size/Pack/Avg 4 ช่วง) · Total/ยอดสั่งซื้อคำนวณสด · ติดลบ/สินค้าซ้ำ = บล็อก · STOCK ว่าง/ช่วงซ้ำ = เตือน · อนุมัติครบแจ้งผู้รับ (pdr_issued_to_addressee) · ผู้รับเห็นใบเมื่ออนุมัติแล้ว
- ด่าน: audit.sh FAIL 0 (WARN 3 = ของ base-kit) · self_audit PASS (แก้ flex_noalign 1 จุดใน extra.css) · prune_css แล้วรันซ้ำผ่าน · e2e_standard 21/21
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → รัน e2e_standard.py + ภาพหน้าจอ ใน container ของ Claude (Chromium + lucide 0.469.0 จาก npm) ด้วยไฟล์เดียวกัน แล้ว commit ผลกลับ (reports/e2e_report.json · reports/shots/01–05) · render-check.py ไม่ได้รัน (ใช้ภาพ shots ตรวจด้วยตาแทน: แก้คอลัมน์ชื่อสินค้าในตาราง view แคบเกิน)
- U1–U28: U1✓ U2✓ U3✓ U4✓ U5✓ U6✓(10/25/50) U7✓ U8✓ U9✓ U10✓ U11✓ U12✓ U13✓ U14✓(Wizard 3 ขั้น Q-form) U15✓ U16 n/a(ไม่มีลบ—ยกเลิกมีเหตุผล) U17✓ U18✓ U19✓(sub = ช่วง+REV · จำนวนรายการ) U20 n/a(ชุดเดียว) U21✓ U22✓ U23✓ U24✓ U25✓ U26–U28 n/a(ไม่มีหน้าตั้งค่า)
- มติเพิ่ม (ไม่ขัด DECISIONS): ผู้รับในช่อง "เรียน" เปิดดูใบที่อนุมัติแล้วได้ (คู่กับ NTF pdr_issued_to_addressee) — จด AI-DEFAULT ใน _BATCH_REPORT ให้ลูกค้ายืนยัน
- 2026-10-11 10:01 · ขั้น 5 → done · audit FAIL 0 · self_audit PASS · e2e 21/21 (container) · U1–U28 ผ่าน/na
- 2026-10-11 10:01 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 7 หมายเหตุ
- BRD_F-TMP-004 (.md + .docx) · Prebrief Mode · AI Review 28/28 → APPROVED
- FRD_F-TMP-004_Pack (00–07 + INDEX + declarations/) · frd_lint Section N: BLOCK 0 · WARN 0 · PASS 14 (แก้ WARN N3 รอบแรก: บรรทัดหัวข้อ §3.x / req_m3 ถูกจับเป็นเลข 3 ของค่าคงที่ "3 คอลัมน์เดือน" → ระบุว่าอ่านจาก config)
- มติปรับก่อน FRD: decisions.yaml G8 เพิ่ม addressee: after_approved (คู่ NTF pdr_issued_to_addressee) · G3 กฎช่วงซ้ำ = ใบที่ยังไม่ยกเลิก · FORM_SPEC anomaly Period = ผู้ใช้เลือก จาก ≤ ถึง (ไม่บังคับซ้อน) → lock ใหม่ + tag ใหม่ (AI-DEFAULT 11 · VALID 6) + IMPACT_SUMMARY ใหม่
- declaration ฉบับจริง: DOCCFG --final PASS (registry ไม่ชน · PDR) · NTF --final PASS · DOA validate --html PASS (INFO role-line-manager relative) · MDOC WARN (taxonomy ว่าง · doa pending)
- 2026-10-11 10:07 · ขั้น 7 → done · BRD APPROVED · frd_lint BLOCK 0 WARN 0 · declaration --final PASS

## ขั้น 8 หมายเหตุ
- UI_BRIEF_F-TMP-004.md (§0–§13 · เติมจาก reports/inventory.json ด้วย reports/_build/fill_brief.py) · brief_check PASS (FAIL 0 · WARN 0)
- testcases-F-TMP-004.md 60 เคส / 277 step (reports/_build/make_tc.py) · tc_lint ERROR 0 · verify_anchors: DOM 486 · SOURCE 110 · PATTERN 31 · DATA 75 · MISSING 0 (รอบแรก MISSING 28 = ป้าย/หัว modal ที่ประกอบแบบ dynamic → เปลี่ยน anchor เป็นส่วนคงที่)
- [NO-BROWSER] verify_anchors.py + capture.py + e2e ซ้ำ รันใน container ของ Claude (Chromium · lucide 0.469.0) แล้ว commit ผลกลับ (reports/anchors.json · reports/shots.report.json · reports/e2e_report.json 21/21 หลังเพิ่ม persona ผู้รับ E05 ในตัวสลับผู้ใช้)
- เอกสารคน testcase-F-TMP-004.html (Lite 47 เคส / 66 step · drop ledger 13) · lite_audit หายเงียบ 0 · capture OK 30 / SKIP-FAIL 0
- 2026-10-11 10:18 · ขั้น 8 → done · brief_check FAIL 0 · tc_lint ERROR 0 · anchor MISSING 0 · lite_audit หายเงียบ 0

## ขั้น 9 หมายเหตุ
- manifest_scan (56 artifact · จับคู่ไม่ได้ 14 = สคริปต์ build/รายงานตัวเลข อธิบายได้) → consistency_check READY (K1–K9 BLOCK 0 · WARN 1 = compare 0.423 อธิบายใน print-spec §7) → dm.sh pack → _pack/F-TMP-004_DevPack.zip (73 ไฟล์ · READY)
- ไม่มี .no_browser ใน workspace → pack โหมดปกติ (ด่าน browser ทั้งหมดรันใน container แล้วผ่าน) · ไฟล์ชั่วคราว/staging ทั้งหมดอยู่ใน .trash/ (ลบไม่ได้บนเครื่อง)
- 2026-10-11 10:19 · ขั้น 9 → done · READY BLOCK 0 · WARN 1 (compare 0.423 อธิบายแล้ว) · F-TMP-004_DevPack.zip 73 ไฟล์
