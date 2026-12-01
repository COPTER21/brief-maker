# RUN_LOG — F-TMP-011 FM-PRO-09 ใบแจ้งพบสินค้ามีปัญหา (REQ-TMP-011)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → page-1..3.png (ฟอนต์ไทยบนเครื่อง render เป็นกล่อง → ถ้อยคำยึด orig/.extract/content.html · ภาพยึดตำแหน่ง/เส้น) · ต้นฉบับ Word 3 หน้า (หน้า 3 ว่าง · ตำแหน่งผู้อนุมัติล้นหน้า 2) → ระบบทำ 2 หน้า
- ชื่อเอกสาร = หัวกระดาษ "ใบแจ้งพบสินค้ามีปัญหา" · ชื่อไฟล์ตรง ไม่ต้อง rename · form_code FM-PRO-09 · Rev.00 : 01/07/2569 · โลโก้ Credence ครีเดนซ์
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC · ฟอร์มเปล่า ไม่มีข้อมูลส่วนบุคคลตัวอย่าง
- ข้อ 5 "ฝ่ายผลิต" กรอกหลังใบอนุมัติ โดยผู้ใช้ฝ่ายผลิต (สถานะ รอฝ่ายผลิตวิเคราะห์) · ไม่เพิ่มขั้นอนุมัติ
- ความเชื่อมโยง: J002 สรุปรายงานสินค้ามีปัญหา (PCR) = รายงานสรุป/ทะเบียนที่ดึงจากใบนี้ (ใช้ศัพท์ role เดียวกัน)
- FORM_SPEC 22 ช่อง ERROR 0
- 2026-10-11 15:28 · ขั้น 1 → done

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 11 ข้อ + VALID 7)
- G1 ไม่เปลี่ยนค่า ไม่ส่งต่อ · PCR (J002) อ้างเลขที่ใบนี้ภายหลัง
- G2 กระดาษมีช่องอนุมัติ 1 จุด → dynamic 1 ขั้น: Assistant Marketing Product & Trade Manager → role-mgr-sales (ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า → module sales เหมือน J002) · ชื่อตำแหน่งบนกระดาษไม่อยู่ใน DOA master (จดรายงาน)
- G3 ค่าคงที่ 3 วันทำการอ่านจาก config · วันที่ขัดกัน/เกิน SLA = เตือน · G4 ไม่มีแถวซ้ำ · G5 1:1 · G6 แถวล่างต่อขั้น ไม่ใช้ภาพ
- G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin (+ฝ่ายผลิตเห็นใบอนุมัติแล้ว) · G9 first_save รหัส PPN · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- ข้อ 5 ฝ่ายผลิตกรอกหลังอนุมัติ (ไม่ใช่ขั้น DOA)
- 2026-10-11 15:28 · ขั้น 2 → done

## ขั้น 3 หมายเหตุ
- DOA: dynamic 1 ขั้น (Assistant Marketing Product & Trade Manager → role-mgr-sales ตาม module sales เหมือน J002) · on_reject back_to_draft · PASS · role ชื่อตำแหน่งบนกระดาษไม่อยู่ใน DOA master (จดรายงาน)
- NTF: ppn_cancelled · ppn_awaiting_production (ส่งต่อฝ่ายผลิต) · ppn_analysis_completed (แจ้งเจ้าของใบ) · ตัด ppn_over_limit_approved · PASS
- doccfg (รหัส PPN) + mdoc ทำหลังขั้น 4
- 2026-10-11 15:29 · ขั้น 3 → done

## ขั้น 4 หมายเหตุ
- แบบพิมพ์ Replica เส้นประ R4 · 2 หน้า: หน้า 1 = ข้อ 1–4 + ลงชื่อแถวล่าง · หน้า 2 = ข้อ 5 ฝ่ายผลิต + หมายเหตุ(3 วันทำการจาก config) + ภาพประกอบ ≤4 รูป · ช่องข้อความยาวส่งเป็น *_lines[] (ตัดบรรทัดใน data)
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → รัน parity_check · render_states · compare_original · build_html ใน container ของ Claude (Chromium) ด้วยไฟล์เดียวกัน แล้ว commit ผลกลับ print/ → ได้ PDF จริง 6 สถานะ (draft · awaiting-production · approved · rejected · long-text-4images · approved-doa6steps) ทุกสถานะ 2 หน้า · parity IDENTICAL 6/6 · ไม่มี {{}} หลง
- compare_original WARN 0.487 — ภาพต้นฉบับ render ฟอนต์ไทยเป็นกล่อง/ตัดบรรทัดเกินจริง (34 เทียบ 21 บรรทัด) · ดู compare_side.png แล้ว ถ้อยคำ/ลำดับตรง 1:1 (print-spec §7)
- doccfg รหัส PPN (registry ไม่ชน) PASS · mdoc class FRM · function F01 รอยืนยัน · WARN (taxonomy ว่าง · doa pending) · doa validate --print-config PASS
- โลโก้ Credence ใช้ในแบบพิมพ์/ฟีเจอร์ (ดึงจาก word/media/image1.png) · ข้อมูลตัวอย่างทั้งหมดสมมติ (ฟอร์มลูกค้าเป็นฟอร์มเปล่า)
- 2026-10-11 15:34 · ขั้น 4 → done

## ขั้น 5 · HTML Q-form + gate (J011)
- build: reports/_build/build_feature.py (reference form-archetype + domain.js + extra.css + form.tpl.html + tpl_render.js + be-datepicker) — domain.js ปรับจาก J002 เป็นโมเดลใบเดี่ยว PPN (ข้อ 1–4 โดยฝ่ายผลิตภัณฑ์ฯ · ข้อ 5 action "บันทึกผลวิเคราะห์" โดยฝ่ายผลิตหลังอนุมัติ)
- audit.sh FAIL 0 (WARN 4 = kit/ข้อกำหนดเดิม) · e2e_standard 21/21 (รันใน container) · prune_css แล้วรัน audit+e2e ซ้ำ ผ่าน · smoke flow: สร้าง→ส่ง→อนุมัติ→ฝ่ายผลิตบันทึกข้อ 5→PDF Preview ไม่มี {{ }} ไม่มี pageerror
- U1–U28: ✓ U1–U25 (no-scorecard · kebab ⋮ · pagination 25 · segmented tabs · คน=วงกลมรูปคน · header lean · backdrop onmousedown · empty panel · combobox portal) · U26–U28 n/a (ไม่มี config view)
- มี <meta cube-archetype> และ window.__QA__ (personas owner E01 / approver E03 / admin E08 · + openAnalyze)
- DOA: 1 ขั้น role-mgr-sales (MOCK_DOA_RESOLVED) · TODO: DOA engine
- 2026-10-11 15:49 · ขั้น 5 → done
- 2026-10-11 15:50 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 7 · BRD → FRD → declaration ฉบับจริง (J011)
- BRD_F-TMP-011 (.md + .docx) · Prebrief Mode · AI Review 28/28 → APPROVED · DEC-01..18 ครบใน §2.4 · OQ-01..08 (OQ-03 role "Assistant Marketing Product & Trade Manager" ไม่อยู่ใน doa-roles-contract → map role-mgr-sales · OQ-05 ผู้ใช้ฝ่ายผลิต)
- FRD_F-TMP-011_Pack (00–07 + INDEX + _SECTION_N + declarations/) · API 12 · FN 10 · BR 12 · VR 6+3 · EC 12 · AC 14 · deny 8
- frd_lint: BLOCK 0 · WARN 0 · PASS 14
- declaration --final: DOCCFG PASS (registry codes.txt ไม่ชน PPN) · NTF PASS (3 events มี frd_ref) · DOA validate --print-config PASS · MDOC WARN (taxonomy ว่าง · doa pending — รับได้ เหมือนขั้น 4)
- 2026-10-11 15:55 · ขั้น 7 → done

## ขั้น 8 · UI Brief → test case AI → UAT
- UI_BRIEF_F-TMP-011.md: brief_check PASS · FAIL 0 · WARN 0 (B7 microcopy 59/60)
- testcases-F-TMP-011.md: 42 เคส / 191 step · tc_lint ERROR 0 · ledger AC 14/14 · DEC 18/18 · XT 5/5 · ข้าม BR-DOA-05, EC-11 (มีเหตุผล)
- verify_anchors (รันใน container): DOM 232 · SOURCE 110 · MISSING 0
- Lite: cases.json 30 เคส / 49 step · QA_AUDIT drop ledger 12 · lite_audit หายเงียบ 0 · ประทับ meta.source แล้ว
- capture.py 39/39 OK (container) · build.py → testcase-F-TMP-011.html (30 เคส · 38 ภาพ)
- แก้ระหว่างทาง: TC-L05 เดิมอ้างตัวเลือก "เกินกำหนด" ในตัวกรอง (ไม่มีจริง) → แก้เป็นตัวกรอง "รอฝ่ายผลิต" + แยก pill
- 2026-10-11 16:08 · ขั้น 8 → done
