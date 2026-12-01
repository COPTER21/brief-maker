# RUN_LOG — F-TMP-009 FM-PRO-07 รายงานติดตามยอดขายและยอดการผลิต (รายเดือน) (REQ-TMP-009)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)

- 2026-10-11 14:36 · ขั้น 1 → done

## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py (LibreOffice → PDF → page-1.png · 1 หน้า) · ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html + openpyxl · ตำแหน่ง/เส้นยึดภาพ · content.html ย้ายไป orig/.extract/ (กัน K2)
- ชื่อเอกสาร = A1 "รายงานติดตามยอดขายและยอดการผลิต (รายเดือน)" ตรงกับชื่อไฟล์ → ไม่ต้อง rename
- ชีตเดียว BKK-Total(Actual) · 103 รายการสินค้า (แถว 10–112) · 6 กลุ่ม CTR · พิมพ์เห็นเฉพาะ A–E + W–AF (คอลัมน์ F–V, AG–BJ ซ่อน = Actual 2025 · TOTAL · Avg P12M–P3M · APR–DEC 2026 · TOTAL 2026) · print area A1:BE116 · A4 แนวตั้ง · ไม่มี header/footer · ไม่มี Doc.No./Rev. บนกระดาษ (FM-PRO-07 มาจากชื่อไฟล์)
- สูตรต้นฉบับ: Requirement = VLOOKUP ไฟล์ภายนอก BKK(R) · %Dif = Actual/Requirement · Avg P12M–P3M = LET/TAKE/HSTACK/FILTER (Excel 365) · เงื่อนไขสี 4 ระดับ (>30% แดง · ≥21% ส้มเข้ม · ≥11% ส้ม · ≥6% ส้มอ่อน)
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC (22 ช่อง) · IMPACT_SUMMARY ชุด REQ-XXXX ที่สร้างผิดเลขย้ายเข้า .trash/
- ข้อมูลในไฟล์เป็นยอดขาย/รหัสสินค้า ไม่มีข้อมูลส่วนบุคคล · ไม่มีชื่อบุคคลบนกระดาษ (ลงชื่อว่าง)
- FEATURE_REGISTRY: ไม่พบ feature รายงานติดตามยอดขาย/ผลิต → เสนอ feature ใหม่ใน _BATCH_REPORT (Sales & Production Monitoring · รายงานติดตามยอดขายและยอดการผลิต)

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 11 ข้อ + VALID 8)
- G1 รายงานติดตาม อ่านอย่างเดียวจาก Product Master · ไม่เปลี่ยนค่า ไม่ส่งต่อ
- G2 กระดาษมีผู้ลงนามพิจารณา 1 จุด (ผู้ตรวจสอบ) → dynamic 1 ขั้น role-line-manager (ไม่อยู่ใน DOA master — จดรายงาน)
- G3 สูตร 7 · ค่าคงที่ 4 อ่านจาก config (ช่วง Avg · เกณฑ์สี %Dif · จำนวนเดือนในตัวพิมพ์ · พื้นที่) · ส่วนต่างเกินเกณฑ์ = ระบายสี (ไม่บล็อก)
- G4 ไม่จำกัดแถว · PDF แบ่งหน้าตามแถวจริง · G5 1:1 (แก้ Descprition → Description) · G6 แถวล่างต่อขั้น · G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin
- G9 first_save รหัส SPM (ไม่ชนกับ ACL MPD PCR PKR PDR FPT FPS) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 · ขั้น 2 → done · DECISIONS.lock พร้อมเริ่มทำ · 19 มติ (AI-DEFAULT 11 · VALID 8)
- 2026-10-11 14:37 · ขั้น 2 → done

## ขั้น 3 หมายเหตุ
- DOA: dynamic 1 ขั้น (ผู้ตรวจสอบ role-line-manager) · on_reject back_to_draft · PASS (INFO role-line-manager relative ไม่อยู่ใน DOA master)
- NTF: spm_cancelled 1 event · ตัด spm_over_limit_approved (เกิน %Dif = ระบายสีในรายงาน ไม่ใช่ข้อยกเว้น) · PASS
- doccfg SPM (registry ไม่ชน) first_save PASS · mdoc class RPT function F01 WARN (taxonomy ว่าง · doa pending) · doa validate --print-config PASS

## ขั้น 4 หมายเหตุ
- แบบพิมพ์ Replica R9 ตารางกรอบ หัว 3 ชั้น 15 คอลัมน์ ตาราง 364 หน่วย (0.5mm/หน่วย วัดความกว้างข้อความจริงด้วย PIL ให้หัวตาราง/ตัวเลขไม่ถูกตัด) · A4 แนวตั้ง (thai-doc ล็อก) ฟอนต์ 8pt · หน้า 1 ≤13 แถว · ใบต่อ ≤14 แถว · ลงชื่อหน้าสุดท้าย · parity IDENTICAL 5/5 · ไม่มี {{}} หลง
- ข้อจำกัดที่ยอมรับ: ต้นฉบับพิมพ์ 103 แถวใน 1 หน้า scale 32% (<8pt) → ที่ 8pt แนวตั้ง รายงานเต็ม ≈ 8 หน้า · ตัวอย่างทุกสถานะ 2 หน้า (4–24 แถว) · พิมพ์ทีละกลุ่ม CTR ได้ · สี %Dif 4 ระดับเป็นหน้าจอ · ตัวพิมพ์ตัวหนา >30%
- [NO-BROWSER] render_states.py + compare_original.py รันใน container ของ Claude (Chromium) แล้ว commit กลับ (tar → device) · ปรับความกว้างคอลัมน์ 5 รอบ (Requirement/Status/Pack/Actual ถูกตัด) · ดู _states_sheet + ภาพรายหน้าแล้ว
- compare_original WARN 0.182 — อธิบายใน print-spec §7 (103 แถว 1 หน้า ตัวจิ๋ว + ฟอนต์ไทยกล่อง) · ดูภาพวางคู่แล้ว ลำดับ/ถ้อยคำคอลัมน์ตรง
- heredoc ใหญ่ (>~12KB) ใน device_bash ล้ม E2BIG → เขียนไฟล์ใหญ่ที่ container แล้ว commit (tar) กลับ
- 2026-10-11 14:46 · ขั้น 4 → done
- 2026-10-11 14:46 · ขั้น 3 → done
- 2026-10-11 14:46 · ขั้น 4 → done
- 2026-10-11 14:46 · ขั้น 3 → done

## ขั้น 5 · HTML Q-form (html-generator v9.4)
- build: reports/_build/build_feature.py (reference form-archetype + domain.js + extra.css + print/form.tpl.html + tpl_render.js) → feature.html (217 KB) · placeholder โลโก้ · ข้อมูลตัวอย่างสมมติทั้งหมด
- archetype Q-form · wizard 3 ขั้น (ข้อมูลหลักรายงาน › เอกสารแนบ › ตรวจสอบและยืนยัน) · view tabs รายละเอียด › PDF Preview › ลายเซ็น/อนุมัติ › ประวัติ · DOA 1 ขั้น role-line-manager (MOCK_DOA_RESOLVED) · ENG-DOC-NUM SPM
- ตารางรายการ: CTR/Status/Item Code/Description/Pack Size + 3 เดือน (Requirement · ยอดผลิตเดือนแรก · Actual · %Dif) · ปุ่มแสดง Avg./month + TOTAL (ซ่อนในตัวพิมพ์) · %Dif สี 4 ระดับจาก config 30/21/11/6 (หน้าจอ) ตัวพิมพ์ขาวดำตัวหนา >30%
- gate: audit.sh FAIL=0 (WARN 3 = base kit) · e2e_standard 21/21 · prune_css (ตัด 77 rule) แล้วรันซ้ำผ่าน · self_audit PASS (ประทับ PREFLIGHT)
- U1–U28: ✓ U1–U25 (no-scorecard · ⋮ · pagination 25 · export ที่ page head · drawer wide 1290 · modal เหตุผลบังคับ · คน=วงกลมรูปคน · cell 1 บรรทัด · header lean 2 fact · chips ≤3 · empty state · combobox search-select · backdrop onmousedown) · U26–U28 n/a (ไม่มีหน้า config) · สี %Dif ใช้ token + #FFF1DD (whitelist) ตามกฎเงื่อนไข CF ต้นฉบับ
- 2026-10-11 14:58 · ขั้น 5 → done
- 2026-10-11 14:58 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT
- 2026-10-11 15:09 · ขั้น 7 → done

## ขั้น 7 (BRD · FRD · declaration --final)
- BRD_F-TMP-009.md/.docx (APPROVED Prebrief Mode · AI review 28/28) · FRD pack FULL (00–07 + INDEX + _SECTION_N + declarations/) · frd_lint BLOCK 0 · WARN 0 · PASS 14
- doccfg brief --final --registry: PASS (SPM ไม่ชน) · ntf brief --final: PASS · doa validate: PASS (INFO role-line-manager relative role) · mdoc validate: WARN G04 (taxonomy_def_id) G09 (doa pending) — คาดไว้
## ขั้น 8 (UI Brief · test case · UAT)
- UI_BRIEF_F-TMP-009.md: brief_check PASS (FAIL 0 · WARN 0) · testcases-F-TMP-009.md 64 เคส/247 step: tc_lint ERROR 0 · verify_anchors MISSING ไม่ติดธง 0 (ผลใน container Chromium)
- [CONTAINER] verify_anchors.py + capture.py รันใน container Chromium (OK 29 / SKIP-FAIL 0) แล้ว commit กลับ · testcase-F-TMP-009.html (Lite 48 เคส / drop ledger 16 · lite_audit หายเงียบ 0)
- 2026-10-11 15:25 · ขั้น 8 → done
