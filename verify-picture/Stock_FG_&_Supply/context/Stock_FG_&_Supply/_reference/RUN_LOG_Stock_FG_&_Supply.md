# RUN_LOG — F-TMP-010 FM-PRO-08 Stock FG & Supply (REQ-TMP-010)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)

- 2026-10-11 15:29 · ขั้น 1 → done

## ขั้น 1 หมายเหตุ
- ไฟล์ต้นฉบับ 11 MB / 21 ชีต (20 ชีตซ่อน = ข้อมูล/พิวอตของลูกค้า · openpyxl ถูก OOM kill) → ตัดเฉพาะชีตที่มองเห็น "FM-PD-10 Stock ." เป็น orig/FORM.xlsx (ไม่แก้ต้นฉบับ) แล้ว to_image.py (LibreOffice → PDF → page-1..3.png) · content.html ย้ายไป orig/.extract/ (กัน K2)
- ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html + XML ชีต · ตำแหน่ง/เส้นยึดภาพ · โลโก้หัวกระดาษไม่อยู่ในภาพ
- ชื่อเอกสาร = ส่วนหัวกระดาษ "Stock FG & Supply" (ไม่มีชื่อไทยบนฟอร์ม) · รหัส FM-PRO-08 Rev.00 : 01/07/2569 (ท้ายกระดาษ) · ชีต 3 หน้า A4 แนวนอน scale 35% · print area A1:Z131 · คอลัมน์ A–C, N, R–S ซ่อน
- 2 ตาราง: ตารางสินค้า/วัสดุ 111 แถว (5–115) + ตารางย่อยวัตถุดิบน้ำตาลกระสอบ 9 แถว (117–124) · ไม่มีช่องลงนามบนกระดาษ · ไม่มีข้อมูลส่วนบุคคล (ข้อมูลเป็นรหัสสินค้า/ยอดสต็อก)
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC (29 ช่อง) · IMPACT_SUMMARY เลขผิด REQ-XXXX ย้ายเข้า .trash/
- FEATURE_REGISTRY: ตรวจในขั้น 2 ท้าย
- FEATURE_REGISTRY: ไม่พบ feature รายงาน Stock FG & Supply (มีเพียง Inventory/Stock หมวด Warehouse "(—)" ยังไม่ทำ) → เสนอ feature ใหม่ใน _BATCH_REPORT (Stock FG & Supply Monitoring · รหัส SFG · module PRO)

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 12 + VALID 8)
- G1 รายงานสต็อก/ความต้องการ อ่านอย่างเดียว ไม่เปลี่ยนค่า ไม่ส่งต่อ · G2 กระดาษไม่มีช่องลงชื่อ → ค่ามาตรฐาน dynamic 1 ขั้น role-line-manager (ให้ลูกค้ายืนยันหรือตัดออก)
- G3 สูตร 12 · ค่าคงที่ 5 (เกณฑ์ Cover 2.5 · 3 เดือน · BOM ratio · กก./กระสอบ · ช่วงเดือน/แผน) อ่านจาก config · เกิน = เตือน · G4 ไม่จำกัด (111+9 แถว) · G5 1:1 (Descprition → Description) · G6 แถวล่าง · G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติ/admin
- G9 first_save รหัส SFG (ไม่ชน ACL MPD PCR PKR PDR FPT FPS FRA SPM) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 15:30 · ขั้น 2 → done
- 2026-10-11 15:30 · ขั้น 3 → done

## ขั้น 3 หมายเหตุ
- DOA: dynamic 1 ขั้น role-line-manager (กระดาษไม่มีช่องลงชื่อ → AI-DEFAULT) · on_reject back_to_draft · PASS (INFO role-line-manager relative role ไม่อยู่ใน DOA master — จดรายงาน)
- NTF: sfg_cancelled 1 event · ตัด sfg_over_limit_approved (Cover ต่ำกว่าเกณฑ์ = แสดงในรายงาน ไม่ใช่ข้อยกเว้นที่ต้องแจ้ง) · PASS
- doccfg SFG (registry ไม่ชน) first_save PASS · mdoc class RPT function F01 WARN (taxonomy ว่าง · doa pending) · doa validate --print-config PASS

## ขั้น 4 หมายเหตุ
- แบบพิมพ์ Replica R9 ตารางกรอบ 2 ตาราง: ตารางหลัก 13 คอลัมน์ (364 หน่วย · 0.5mm/หน่วย) + ตารางแผนผลิตน้ำตาล 10 คอลัมน์ · A4 แนวตั้ง 8pt · หน้า 1 ≤20 แถว · ใบต่อ ≤24 · ตารางแผนผลิต+ลงชื่อหน้าสุดท้าย · parity IDENTICAL 5/5 · ทุกสถานะ 2 หน้า (render_states --max-pages 2)
- ข้อจำกัดที่ยอมรับ: ต้นฉบับแนวนอน 3 หน้า scale 35% (<8pt) · ตารางน้ำตาล 21 คอลัมน์ แยกเป็นแถวท้ายตารางหลัก + ตารางแผนผลิต (print-spec §7) · ไอคอน Cover = หน้าจอ · compare_original WARN 0.391 (อธิบายใน print-spec §7 · ดูภาพวางคู่แล้ว)
- [CONTAINER] render_states.py + compare_original.py + build_html.py รันใน container Chromium แล้ว commit กลับ (tar) · ไฟล์ output ชื่อ Stock_FG_&_Supply_* (ใช้ _ แทนช่องว่าง)
- เครื่องผู้ใช้ tar ทับไฟล์เดิมไม่ได้ → แตกลงโฟลเดอร์ชั่วคราว _system/.xfer/x แล้ว cp ทับ
- 2026-10-11 15:35 · ขั้น 4 → done
- 2026-10-11 15:35 · ขั้น 3 → done

## ขั้น 5 หมายเหตุ
- html-generator v9.4 Q-form (Pattern Q2) · ใช้โครง reference เดียวกับ J009 + domain.js ใหม่ (reports/_build: n_*.js ประกอบด้วย mk_domain.py → build_feature.py) · ไม่แก้ shared script
- ตารางสินค้า 18 รายการ master (คีย์ = Item Code + Pack Size) · Cover/Repeat Order/แผนน้ำตาล คำนวณตาม FORM_SPEC · DOC_TPL/tplRender ตัวเดียวกับแบบพิมพ์ขั้น 4
- ผลด่าน: audit.sh FAIL 0 (WARN 3 = ของ kit) · e2e_standard 21/21 · prune_css (-7.7 KB) แล้วรันซ้ำผ่าน · self_audit PASS · cube-archetype meta + window.__QA__ มี
- U1-U28: ✓ ทุกข้อ (no-scorecard · kebab ⋮ · segmented tabs · คน = วงกลมรูปคน · drawer header lean · backdrop onmousedown · bedate พ.ศ. ใช้กับ Update และวันส่งมอบ)
- [CONTAINER] audit/e2e/prune/self_audit/ภาพ shots รันใน container Chromium (reports/shots/*.png) · ไอคอน lucide โหลดจาก CDN ไม่ได้ในกล่องทราย (ไม่กระทบด่าน)
- DEC G3 ปรับกฎ Item Code ซ้ำ → "Item Code + Pack Size ซ้ำ = บล็อก" (ต้นฉบับมี Item Code เดียวกันหลายขนาดบรรจุ) · decisions_lock ใหม่ + dm.sh tag → 11 มติ AI-DEFAULT
- 2026-10-11 15:47 · ขั้น 5 → done
- 2026-10-11 15:47 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT
- (แก้) re-lock ครั้งแรกใช้ --spec FORM_SPEC.json ทำให้ DEC-05 เป็น "None แถว" และตก DEC VALID · re-lock ใหม่ด้วย --spec FORM_SPEC.check.json → ครบ AI-DEFAULT + VALID

## ขั้น 7 (BRD · FRD · declaration --final)
- BRD_F-TMP-010.md/.docx (APPROVED Prebrief Mode · AI review 28/28) · FRD pack FULL (00–07 + INDEX + _SECTION_N + declarations/) · frd_lint BLOCK 0 · WARN 0 · PASS 16
- doccfg brief --final --registry: PASS (SFG ไม่ชน) · ntf brief --final: PASS · doa validate: PASS (INFO role-line-manager relative role) · mdoc validate: WARN G04 (taxonomy_def_id) G09 (doa pending) — คาดไว้
- DEC ทั้งหมด 20 ข้อ (AI-DEFAULT 12 + VALID 8) · [CONTAINER] เขียน BRD/FRD ใน container แล้ว commit กลับ (heredoc ใหญ่ E2BIG)
- 2026-10-11 15:54 · ขั้น 7 → done

## ขั้น 8 (UI Brief · test case AI · UAT)
- sync จาก container: feature.html (lineCalc fix: แถวว่าง Repeat Order = "-" · bdDelv ใช้ bedateHTML แทน type=date) + reports/_build/* · BRD/FRD ที่แก้ repeat_kind (สั่งผลิต=สินค้าหลัก · สั่งซื้อ=ถุง/หีบ/วัสดุ ไม่ผูกคอลัมน์ Type) · frd_lint BLOCK 0 · WARN 0
- UI_BRIEF_F-TMP-010.md: brief_check PASS (FAIL 0 · WARN 0) · testcases-F-TMP-010.md 67 เคส/267 step: tc_lint ERROR 0 · verify_anchors MISSING ไม่ติดธง 0 (1 รายการติดธง = TC-K02 ตรวจว่าไม่มีช่องหมายเหตุ)
- [CONTAINER] verify_anchors.py + capture.py รันใน container Chromium (OK 30 / SKIP-FAIL 0) แล้ว commit กลับ · testcase-F-TMP-010.html (Lite 48 เคส / drop ledger 19 · lite_audit หายเงียบ 0)
- [NO-BROWSER] verify_anchors / capture ไม่รันบนเครื่อง (ไม่มี Chromium) — ผลอยู่ใน reports/anchors.json · reports/shots.report.json
- 2026-10-11 16:09 · ขั้น 8 → done
