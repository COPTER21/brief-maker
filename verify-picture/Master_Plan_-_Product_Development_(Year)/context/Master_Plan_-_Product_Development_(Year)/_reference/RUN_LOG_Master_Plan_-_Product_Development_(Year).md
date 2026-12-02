# RUN_LOG — F-TMP-001 FM-PRO-01 Master Plan - Product Development (Year) (REQ-TMP-001)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → pypdfium2 (3 หน้า A4 แนวนอน) = หน้ากระดาษจริงจาก Excel print area · แต่ฟอนต์ไทยในเครื่องเรนเดอร์ไม่ได้ (เห็นเป็นกล่อง) → ถ้อยคำยึด content.html/openpyxl · ตำแหน่ง/แถบสียึดภาพ
- หัวฟอร์มเป็นอังกฤษล้วน "MASTER PLAN - PRODUCT DEVELOPMENT 2026" (2026 = ปีแผน) → form.title = "Master Plan - Product Development (Year)" ตาม footer ชื่อเอกสาร
- ไม่มี PREBRIEF จาก CMS → สร้าง PREBRIEF v2 จาก FORM_SPEC · module = marketing (ไม่มีใน FEATURE_REGISTRY → เสนอ feature ใหม่)
- ชื่อผู้ลงนาม 2 คนบนกระดาษ = ข้อมูลส่วนบุคคล → ไม่บันทึกใน FORM_SPEC/ตัวอย่าง
- _trash/ = ไฟล์ IMPACT_SUMMARY รันแรกที่ยังไม่มี --req (ลบไม่ได้ในโหมดนี้)
- 2026-10-11 08:58 · ขั้น 1 → done

## ขั้น 2 หมายเหตุ (AI-DEFAULT ตาม unattended-policy)
- G1 ไม่เปลี่ยนค่า/ไม่ส่งต่อ — แผนแม่บทเป็นเอกสารวางแผน รหัสงบ/รหัสบัญชีกรอกเป็นเลขอ้างอิง
- G2 dynamic 1 ขั้น role-ceo (กระดาษ: กรรมการผู้จัดการ — ไม่มีชื่อตรงใน DOA contract → map role-ceo รอยืนยัน) · ไม่มีวงเงิน
- G3 สัปดาห์คำนวณจาก timeline_start (+7) จำนวนสัปดาห์จาก config · กฎตรวจจากข้อมูลตัวอย่างที่ขัดกัน 6 ข้อ
- G4 ไม่จำกัด · G5 1:1 · G6 แถวล่างต่อขั้น · G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin · G9 MPD ออกตอนบันทึกแรก · G10 แนบ✓ CSV✓ ทำซ้ำ✗ ประกาศ✗
- 2026-10-11 08:58 · ขั้น 2 → done

## ขั้น 3
- doa: MPD.doa.yaml 1 ขั้น role-ceo (กรรมการผู้จัดการ) dynamic · on_reject back_to_draft (แก้ decisions จาก draft → back_to_draft แล้ว lock ใหม่) · validate PASS
- ntf: mpd_cancelled + mpd_responsible_assigned · ตัด mpd_over_limit_approved (ไม่มีเกณฑ์วงเงิน) · PASS
- 2026-10-11 08:59 · ขั้น 3 → done

## ขั้น 4
- R10: ต้นฉบับ A4 แนวนอน 3 หน้า (57 คอลัมน์สัปดาห์) · engine ล็อก A4 แนวตั้ง → ออกแบบ 2 หน้า: หน้า 1 Gantt รายเดือน (■) · หน้า 2 งบประมาณ + Back up Plan + ลงชื่อ · ฟอนต์ 8pt · ไม่ใช้ inline style (ใช้ตาราง 30 คอลัมน์ + colspan)
- parity_check: IDENTICAL 5/5 · render_doc + build_html ทุกสถานะ ไม่มี {{}} หลง · ไม่มี missing key
- [NO-BROWSER] ข้าม render_pdf.py (ใน render_states.py) → ไม่มี PDF / จำนวนหน้า / _states_sheet.png · ทำ HTML ต่อสถานะใน print/out แทน
- [NO-BROWSER] ข้าม compare_original.py (ต้องมี PDF ของเรา) — คาด WARN เพราะแนวนอน→แนวตั้ง ต้องให้คนดูภาพวางคู่
- doccfg MPD PASS (registry) · mdoc WARN (taxonomy ว่าง · doa pending · function_code F01 รอยืนยัน) · doa validate --print-config PASS
- body ชั่วคราวที่ลบไม่ได้ย้ายไป _trash/
- 2026-10-11 09:04 · ขั้น 4 → done · [NO-BROWSER] ไม่ได้ render PDF/compare — parity 5/5 IDENTICAL · ออกแบบ 2 หน้า R10

## ขั้น 5
- feature.html = Q-form ต่อยอดจาก references/form-archetype (_SOURCE) + be-datepicker (#114) · โดเมน MPD เขียนใหม่ (_build/app1–6.js + page.css → build.py)
- audit.sh FAIL 0 (WARN 3 = ของ base-kit เดิม) · self_audit PASS · prune_css ตัด 69 rule แล้วรัน audit/self_audit ซ้ำ ผ่าน
- [NO-BROWSER] ข้าม e2e_standard.py · ทดแทนด้วย node smoke (render ทุก record × 4 แท็บ · canSee/canAct 4 persona · validate · docPrintData → parity IDENTICAL กับ render_doc.py)
- U1 ✓ ไม่มีการ์ดตัวเลข · U2 ✓ · U3 ✓ · U4 ✓ · U5 ✓ kebab ⋮ · U6 ✓ pager+25/หน้า · U7 ✓ CSV ที่ ph · U8 ✓ 920/1290 · U9 ✓ เหตุผลบังคับ · U10 ✓ · U11 ✓ · U12 ✓ · U13 ✓ · U14 ✓ wizard 1290 · U15 ✓ · U16 – (ไม่มีลบ · ยกเลิกแทน) · U17 ✓ คน=วงกลมไอคอน · U18 ✓ · U19 ✓ sub ปี+จำนวน · U20 – ชุดเดียวไม่มี tabs · U21 ✓ · U22 ✓ · U23 ✓ empty ทุกตาราง · U24 ✓ search-select · U25 ✓ onmousedown · U26–U28 – ไม่มีหน้า config
- 2026-10-11 09:18 · ขั้น 5 → done · audit FAIL 0 · [NO-BROWSER] ข้าม e2e_standard.py (node smoke แทน)
- 2026-10-11 09:18 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## แก้มติหลังเริ่ม (กติกา 8)
- FORM_SPEC min_rows: products 12→1 · process_steps 6→1 (ต้นฉบับเป็นแผนกรอกแล้ว ไม่มีบรรทัดว่าง) → relock → DEC-06/07 เปลี่ยน · กระทบแบบพิมพ์: ไม่เติมแถวว่าง (เดิมก็ไม่เติม) · DEC-05 สัปดาห์ = คอลัมน์ แบบพิมพ์รวมเป็นเดือน (OQ ให้ลูกค้ายืนยัน)

## ขั้น 7
- BRD_F-TMP-001 (md+docx) APPROVED (Prebrief Mode · C01–C23/PE ผ่าน · C22 → OQ-01)
- FRD_F-TMP-001_Pack 00–07 + INDEX · frd_lint BLOCK 0 WARN 0 PASS 13
- declaration --final: DOCCFG PASS (registry MPD ไม่ชน) · NTF PASS · DOA PASS (print_config) · MDOC WARN (taxonomy ว่าง · doa pending)
- 2026-10-11 09:22 · ขั้น 7 → done

## ขั้น 8
- UI_BRIEF_F-TMP-001 · brief_check PASS (FAIL 0 WARN 0)
- testcases-F-TMP-001.md 40 เคส 90 step · tc_lint ERROR 0
- [NO-BROWSER] ข้าม verify_anchors.py (anchor = ข้อความตัวหนาจากจอจริง ตรวจด้วย node smoke ระดับ render)
- cases.json Lite 35 เคส · drop 5 · lite_audit หายเงียบ 0 (--stamp) · testcase-F-TMP-001.html build ได้
- [NO-BROWSER] ข้าม capture.py — เอกสารคนไม่มีภาพหน้าจอ (regionKey ว่าง)
- 2026-10-11 09:27 · ขั้น 8 → done · [NO-BROWSER] ข้าม verify_anchors.py · capture.py

## ขั้น 9
- manifest_scan 41 artifact · ซ้ำ 0 (orig/content.html → content_extract.htm · _trash/_build → .trash/.build ไม่เข้าแพ็ก)
- consistency_check READY · BLOCK 0 · WARN 1 (K9 ไม่มี e2e report — [NO-BROWSER])
