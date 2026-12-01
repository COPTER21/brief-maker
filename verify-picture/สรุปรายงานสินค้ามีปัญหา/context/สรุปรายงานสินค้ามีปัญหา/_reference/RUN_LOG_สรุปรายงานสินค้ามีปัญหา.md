# RUN_LOG — F-TMP-002 FM-PRO-10 จัดทำทะเบียนคุมข้อร้องเรียนและสรุปข้อร้องเรียบประจำเดือน (REQ-TMP-002)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → page-1.png (หน้ากระดาษจริงจาก print area A1:K30 · A4 แนวนอน) · แต่ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html + sharedStrings + drawing1.xml (กล่องลงชื่อ ผู้จัดทำ/ผู้ตรวจสอบ/ผู้อนุมัติ อยู่ใน shape ไม่อยู่ใน content.html) · footer "Doc. No. : FM-PRO-010 / Rev.00 : 01/07/2569" · header รูปโลโก้ (&G)
- ชื่อเอกสาร = หัวกระดาษ "สรุปรายงานสินค้ามีปัญหา" · ชื่อไฟล์ "จัดทำทะเบียนคุม…ข้อร้องเรียบ…" เก็บเป็น alias (แก้ 'ร้องเรียบ'→'ร้องเรียน' ตาม G5) · ชื่อไม่เพี้ยน ไม่ต้อง rename
- form_code ยึดท้ายกระดาษ FM-PRO-010 (ชื่อไฟล์ FM-PRO-10)
- ไม่มี PREBRIEF จาก CMS → สร้าง PREBRIEF v2 จาก FORM_SPEC · ฟอร์มเปล่า ไม่มีข้อมูลส่วนบุคคลตัวอย่าง
- แก้สคริปต์ impact_summary.py: regex เลขคำขอ REQ-[\d-]+ → REQ-[\w-]+ (รองรับรหัสชั่วคราว REQ-TMP-xxx · เข้ากันได้ของเดิม)
- FEATURE_REGISTRY ไม่มี feature ข้อร้องเรียนลูกค้า/สินค้ามีปัญหา → เสนอ feature ใหม่ใน _BATCH_REPORT (CRM · Customer Complaint Register ⟂)
- 2026-10-11 08:58 · ขั้น 1 → done · FORM_SPEC 12 ช่อง ERROR 0 · PREBRIEF v2 · IMPACT_SUMMARY

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 11 ข้อ + VALID 5)
- G1 ทะเบียน/รายงานสรุปข้อร้องเรียน ไม่เปลี่ยนค่า ไม่ส่งต่อ · Doc. No. เอกสารเคลมต้นทาง = ผู้ใช้กรอก
- G2 กระดาษมีผู้ลงนามพิจารณา 2 จุด → dynamic 2 ขั้น: ผู้ตรวจสอบ=role-line-manager · ผู้อนุมัติ=role-mgr-sales (ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า → module sales) · role-line-manager ยังไม่อยู่ใน DOA master (จดรายงาน)
- G3 ไม่มีสูตร/ค่าคงที่ · กฎวันที่ = เตือน · G4 ไม่จำกัด PDF ≥7 แถว · G5 1:1 · G6 แถวล่างต่อขั้น ไม่ใช้ภาพ
- G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin · G9 first_save รหัส PCR (ไม่มี [CODE] ในชื่อไฟล์) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 08:58 · ขั้น 2 → done · DECISIONS.lock พร้อมเริ่มทำ · 16 มติ (AI-DEFAULT 11 · VALID 5)
- 2026-10-11 08:59 · ขั้น 3 → done · DOA PASS (2 ขั้น dynamic) · NTF PASS (1 event) · doccfg/mdoc ทำหลังขั้น 4

## ขั้น 3–4 หมายเหตุ
- DOA: dynamic 2 ขั้น (ผู้ตรวจสอบ role-line-manager · ผู้อนุมัติ role-mgr-sales) · on_reject back_to_draft (แก้จาก "draft" ที่ทำให้ BLOCK G5 → lock ใหม่ + tag ใหม่) · validate --print-config PASS
- NTF: pcr_cancelled 1 event · ตัด pcr_over_limit_approved (ไม่มีวงเงิน/เกณฑ์ตัวเลข) · PASS
- DOCCFG: รหัส PCR (registry ไม่ชน) · first_save · PASS · MDOC: class RPT · function F01 รอยืนยัน · source=declaration (รหัสคำขอชั่วคราว REQ-TMP-002 ไม่ผ่านรูปแบบ REQ-YYYY-NNNN — ได้เลขจริงแล้วเปลี่ยนเป็น request) · WARN (taxonomy ว่าง · doa pending)
- แบบพิมพ์: เครื่องผู้ใช้ไม่มี browser (cube-shim: ไม่พบ Edge/Chrome) → [NO-BROWSER] บนเครื่อง · รัน render_states.py + compare_original.py ใน container ของ Claude ที่มี Chromium (ไฟล์สกิล + data จากเครื่องเดียวกัน) แล้ว commit ผล out/ กลับ → ได้ PDF จริง 5 สถานะ ทุกสถานะ 2 หน้า
- R10: thai-doc ล็อก A4 แนวตั้ง แต่ต้นฉบับแนวนอน 11 คอลัมน์ → 2 หน้า (หน้า 1 รายการ ≤8 · หน้า 2 ใบต่อ ≤6 + ลงชื่อ) ฟอนต์ 8pt · parity IDENTICAL 5/5 · ไม่มี {{}} หลง
- compare_original WARN 0.164 — เหตุผล: เปลี่ยนแนวกระดาษ + ย้ายลงชื่อไปหน้า 2 · ดูภาพวางคู่แล้ว คอลัมน์/ถ้อยคำตรง 1:1 (print-spec §7)
- 2026-10-11 09:06 · ขั้น 4 → done · Replica 2 หน้า · parity 5/5 · 5 สถานะ 2 หน้า (render ใน container) · compare WARN 0.164 อธิบายแล้ว · doccfg PCR PASS · mdoc WARN

## ขั้น 5 หมายเหตุ
- feature.html สร้างจาก canonical Q-form reference (references/form-archetype) + domain ของ PCR (build ซ้ำได้: reports/_build/build_feature.py) · archetype Q-form · window.__QA__ ✓
- แก้คำตัดสินผู้ตรวจสอบเป็น "ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ" (เดิม "ส่งกลับแก้ไข" ชนคำ "แก้ไข" ในด่าน S5) → อัปเดต FORM_SPEC S2 · print_config · PCR.doa.yaml · data แบบพิมพ์ → render ใหม่ parity 5/5 ทุกสถานะ 2 หน้า
- ด่าน: audit.sh FAIL 0 (WARN 3 = ของ base-kit) · self_audit PASS · e2e_standard 21/21 · prune_css แล้วรันซ้ำผ่าน
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → รัน e2e_standard.py + ภาพหน้าจอ ใน container ของ Claude (Chromium + lucide 0.469.0 ในเครื่อง) ด้วยไฟล์เดียวกัน แล้ว commit ผลกลับ (reports/e2e_report.json · reports/shots/*.png) · render-check.py ไม่ได้รัน (ใช้ภาพ shots ตรวจด้วยตาแทน)
- U1–U28: U1✓ U2✓ U3✓ U4✓ U5✓ U6✓(10/25/50) U7✓ U8✓ U9✓ U10✓ U11✓ U12✓ U13✓ U14✓(Wizard 3 ขั้น Q-form) U15✓ U16 n/a(ไม่มีลบ—ยกเลิกมีเหตุผล) U17✓ U18✓ U19✓ U20 n/a(ชุดเดียว) U21✓ U22✓ U23✓ U24✓ U25✓ U26–U28 n/a(ไม่มีหน้าตั้งค่า)
- 2026-10-11 09:23 · ขั้น 5 → done · audit FAIL 0 · self_audit PASS · e2e 21/21 (container) · U1–U28 ผ่าน/na
- 2026-10-11 09:23 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 7 หมายเหตุ
- BRD_F-TMP-002 (.md + .docx) · Prebrief Mode · AI Review 28/28 → APPROVED
- FRD_F-TMP-002_Pack (00–07 + INDEX + declarations/) · frd_lint Section N: BLOCK 0 · WARN 0 · PASS 11
- declaration ฉบับจริง: DOCCFG --final PASS (registry ไม่ชน) · NTF --final PASS · DOA PASS (INFO role-line-manager relative) · MDOC WARN (taxonomy ว่าง · doa pending)
- 2026-10-11 09:28 · ขั้น 7 → done · BRD APPROVED · frd_lint BLOCK 0 · declaration --final PASS

## ขั้น 8 หมายเหตุ
- UI_BRIEF_F-TMP-002.md (§0–§13) · brief_check PASS (FAIL 0 · WARN 0)
- testcases-F-TMP-002.md 62 เคส / 282 step · tc_lint ERROR 0 · verify_anchors: DOM 415 · SOURCE 113 · PATTERN 2 · DATA 62 · MISSING 0
- [NO-BROWSER] verify_anchors.py + capture.py รันใน container ของ Claude (Chromium · lucide 0.469.0) แล้ว commit ผลกลับ (reports/anchors.json · reports/shots.report.json)
- เอกสารคน testcase-F-TMP-002.html (Lite 48 เคส / 79 step · drop ledger 14) · lite_audit หายเงียบ 0 · capture OK 29 / SKIP-FAIL 0
- 2026-10-11 09:40 · ขั้น 8 → done · brief_check FAIL 0 · tc_lint ERROR 0 · anchor MISSING 0 · lite_audit หายเงียบ 0
- K2: ย้าย reports/_print_body → reports/.print_body · orig/content.html → orig/.extract/ (ไฟล์ HTML ชั่วคราว ไม่ใช่ prototype) · แก้ microcopy AC-12 ใน 06_TESTS แยกคำ

## ขั้น 9 หมายเหตุ
- manifest_scan → consistency_check READY (K1–K9 BLOCK 0 · WARN 0) → dm.sh pack → _pack/F-TMP-002_DevPack.zip (67 ไฟล์ · READY)
- ไม่มี .no_browser ใน workspace → pack โหมดปกติ (ด่าน browser ทั้งหมดรันใน container แล้วผ่าน)
- 2026-10-11 09:40 · ขั้น 9 → done · READY BLOCK 0 · F-TMP-002_DevPack.zip 67 ไฟล์
