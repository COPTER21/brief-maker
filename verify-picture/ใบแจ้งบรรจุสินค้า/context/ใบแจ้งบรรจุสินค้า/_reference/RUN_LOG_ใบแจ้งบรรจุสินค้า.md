# RUN_LOG — F-TMP-003 FM-PRO-11 ใบแจ้งบรรจุสินค้า (REQ-TMP-003)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → page-1..3.png (3 ชีต: WPP_Tissue · RP_Sugar · WPP_FACTORY ซ่อน) · ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html (ย้ายไป orig/.extract/) + openpyxl + drawing1/2.xml (กล่องลงชื่อ ผู้จัดทำ/ผู้ตรวจสอบ/ผู้อนุมัติ อยู่ใน shape) · ภาพเป็นหน้ากระดาษจริงจาก print area (A4 แนวนอน)
- ชื่อเอกสาร = header กลาง "ใบแจ้งบรรจุสินค้า" · เนื้อเป็น MEMORANDUM "Product Requirement" เก็บเป็น alias · ชื่อไม่เพี้ยน ไม่ต้อง rename
- form_code ยึด footer ชีต RP_Sugar "Doc. No. : FM-PRO-011 / Rev.00 : 01/07/2569" (ชีต WPP_Tissue ยังเป็น FM-PD-16 เก่า → anomaly)
- จำนวน/สต็อกต้นฉบับ VLOOKUP จากไฟล์ภายนอก (FM-PD-09 All Channel บน SharePoint) → ในระบบ: จำนวน 3 เดือน = ผู้ใช้กรอก · All Stock = Inventory (ยังไม่มี) → กรอกเองชั่วคราว
- PDPA: ชีตซ่อน WPP_FACTORY มีชื่อบุคคลจริง (เรียน/จาก) + ภาพลายเซ็นในชีต WPP_Tissue → ห้ามใช้เป็นข้อมูลตัวอย่าง ใช้ชื่อสมมติ
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC (module PRO)
- FEATURE_REGISTRY ไม่มี feature วางแผน/แจ้งความต้องการผลิต-บรรจุ (มีแค่ Product master F-PRODUCT-MASTER-001 · Inventory (—)) → เสนอ feature ใหม่ใน _BATCH_REPORT
- 2026-10-11 09:45 · ขั้น 1 → done · FORM_SPEC 22 ช่อง ERROR 0 · PREBRIEF v2 · IMPACT_SUMMARY

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT)
- G1 บันทึกแจ้งความต้องการบรรจุ/ผลิตถึงโรงงาน ไม่เปลี่ยนค่า ไม่ส่งต่อ · ยอดสต็อก/forecast ต้นฉบับดึงจากไฟล์ภายนอก → ผู้ใช้กรอก
- G2 กระดาษมีผู้ลงนามพิจารณา 2 จุด → dynamic 2 ขั้น: ผู้ตรวจสอบ=role-line-manager · ผู้อนุมัติ=role-mgr-sales (ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า → module sales) · ทั้งสอง role มีใน doa-roles-contract
- G3 Total = ผลรวม 3 เดือน · เดือน 2–3/Period/เรื่อง คำนวณจากเดือน 1 · ติดลบบล็อก · Item ซ้ำ/แถวว่างจำนวน = เตือน · G4 ไม่จำกัด PDF ≥37 แถว · G5 1:1 (แก้ MMYYY→MM/YYYY) · G6 แถวล่างต่อขั้น ไม่ใช้ภาพ
- G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin · G9 first_save รหัส PKR (Packing Requirement · ไม่ชน registry ACL/MPD/PCR) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 09:45 · ขั้น 2 → done · DECISIONS.lock พร้อมเริ่มทำ · 19 มติ (AI-DEFAULT 11 · FORM_SPEC/VALID 8)
- 2026-10-11 09:45 · ขั้น 3 → done · DOA PASS (2 ขั้น dynamic) · NTF PASS (2 event) · doccfg/mdoc ทำหลังขั้น 4

## ขั้น 3–4 หมายเหตุ
- DOA: dynamic 2 ขั้น (ผู้ตรวจสอบ role-line-manager · ผู้อนุมัติ role-mgr-sales) · back_to_draft · validate --print-config PASS
- NTF: pkr_cancelled + pkr_issued (แจ้งผู้รับบันทึกช่อง "เรียน" เมื่ออนุมัติครบ · in-app+email) · ตัด pkr_over_limit_approved · PASS
- DOCCFG: รหัส PKR (registry ไม่ชน ACL/MPD/PCR) · first_save · PASS · MDOC: class INT · function F01 รอยืนยัน · source=declaration (REQ-TMP ยังไม่ใช่รูปแบบ REQ-YYYY-NNNN) · WARN (taxonomy ว่าง · doa pending)
- แบบพิมพ์: เครื่องผู้ใช้ไม่มี browser → [NO-BROWSER] บนเครื่อง · รัน render_states.py + compare_original.py + build_html.py ใน container ของ Claude (Chromium) ด้วยสกิล/ไฟล์ชุดเดียวกัน แล้ว commit ผลกลับ → PDF จริง 5 สถานะ ทุกสถานะ 2 หน้า
- R10: ต้นฉบับ A4 แนวนอน 11 คอลัมน์ 37 แถว → A4 แนวตั้ง 2 หน้า (หน้า 1 ≤24 แถว · หน้า 2 ≤24 + ลงชื่อ) ฟอนต์ 8pt · หัวตารางซ้ำ · "มีต่อหน้าถัดไป" · หน้า X/2 · parity IDENTICAL 5/5 · ไม่มี {{}} หลง · รอบแรก long-40rows ล้น 3 หน้า (ชื่อสินค้าตัดบรรทัด) → ปรับกริด 32 ส่วน + ข้อมูลสั้นลง → 2 หน้า
- compare_original (เทียบหน้า 2 = ชีต RP_Sugar) WARN 0.355 — เปลี่ยนแนวกระดาษ + แบ่งหน้า + ย้ายลงชื่อ · ดูภาพวางคู่แล้ว คอลัมน์/ถ้อยคำตรง 1:1 (print-spec §7)
- 2026-10-11 09:50 · ขั้น 4 → done · Replica 2 หน้า · parity 5/5 · 5 สถานะ 2 หน้า (render ใน container) · compare WARN 0.355 อธิบายแล้ว · doccfg PKR PASS · mdoc WARN

## ขั้น 5 หมายเหตุ
- feature.html สร้างจาก canonical Q-form reference (references/form-archetype) + domain ของ PKR (build ซ้ำได้: reports/_build/build_feature.py + domain.js + extra.css) · ใช้โครง generic (DOA/ลายเซ็น/PDF/modal/QA hook) แบบเดียวกับงาน J002 · archetype Q-form · window.__QA__ ✓
- รายการสินค้า > 4 ช่อง → ตารางสรุป + แถวแก้ไขแบบกาง (Rule #107) · Total = ผลรวม 3 เดือนคำนวณสด · เดือน 2–3/Period/เรื่อง คำนวณจากเดือนแรก · Item Code ซ้ำ/แถวไม่มีจำนวน = เตือน · ติดลบ/ไม่ใช่จำนวนเต็ม = บล็อก · ไม่อนุมัติ → กลับร่าง REV.+1
- ด่าน: audit.sh FAIL 0 (WARN 3 = ของ base-kit) · e2e_standard 21/21 · prune_css (ตัด 74 rule) แล้วรัน audit + e2e ซ้ำผ่าน
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → รัน e2e_standard.py + ภาพหน้าจอ ใน container ของ Claude (Chromium + lucide 0.469.0 ในเครื่อง) ด้วยไฟล์เดียวกัน แล้ว commit ผลกลับ (reports/e2e_report.json · reports/shots/*.png) · render-check.py ไม่ได้รัน (ใช้ภาพ shots ตรวจด้วยตาแทน)
- U1–U28: U1✓ U2✓ U3✓ U4✓ U5✓ U6✓(10/25/50) U7✓ U8✓ U9✓ U10✓ U11✓ U12✓ U13✓ U14✓(Wizard 3 ขั้น Q-form) U15✓ U16 n/a(ไม่มีลบ—ยกเลิกมีเหตุผล) U17✓ U18✓ U19✓ U20 n/a(ชุดเดียว) U21✓ U22✓ U23✓ U24✓ U25✓ U26–U28 n/a(ไม่มีหน้าตั้งค่า)
- 2026-10-11 10:01 · ขั้น 5 → done · audit FAIL 0 · e2e 21/21 (container) · prune แล้วผ่านซ้ำ · U1–U28 ผ่าน/na
- 2026-10-11 10:01 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 7 หมายเหตุ
- BRD_F-TMP-003 (.md + .docx) · Prebrief Mode · AI Review 28/28 → APPROVED
- FRD_F-TMP-003_Pack (00–07 + INDEX + declarations/) · FN-01..10 (FN-10 computeDerived = Total/Period/MM/YY/เรื่อง) · frd_lint Section N: BLOCK 0 · WARN 0 · PASS 12
- declaration ฉบับจริง: DOCCFG --final PASS (registry ไม่ชน) · NTF --final PASS (pkr_cancelled · pkr_issued) · DOA PASS (INFO role-line-manager relative · validate --html feature.html) · MDOC WARN (taxonomy ว่าง · doa pending)
- 2026-10-11 10:07 · ขั้น 7 → done · BRD APPROVED · frd_lint BLOCK 0 · declaration --final PASS

## ขั้น 8 หมายเหตุ
- UI_BRIEF_F-TMP-003.md (§0–§13 · เติมจาก reports/_build/UI_BRIEF.tpl.md + fill_brief.py) · brief_check PASS (FAIL 0 · WARN 0)
- testcases-F-TMP-003.md 65 เคส / 302 step (reports/_build/make_tc.py) · tc_lint ERROR 0 · verify_anchors: DOM 451 · SOURCE 119 · PATTERN 27 · DATA 89 · MISSING 0
- [NO-BROWSER] verify_anchors.py + capture.py + build.py รันใน container ของ Claude (Chromium · lucide 0.469.0) แล้ว commit ผลกลับ (reports/anchors.json · reports/shots.report.json · testcase-F-TMP-003.html)
- เอกสารคน testcase-F-TMP-003.html (Lite 51 เคส / 79 step · drop ledger 14) · lite_audit หายเงียบ 0 · capture OK 33 / SKIP-FAIL 0
- 2026-10-11 10:20 · ขั้น 8 → done · brief_check FAIL 0 · tc_lint ERROR 0 · anchor MISSING 0 · lite_audit หายเงียบ 0
