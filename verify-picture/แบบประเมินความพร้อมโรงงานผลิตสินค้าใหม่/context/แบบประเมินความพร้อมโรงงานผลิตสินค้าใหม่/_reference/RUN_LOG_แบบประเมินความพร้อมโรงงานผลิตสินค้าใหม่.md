# RUN_LOG — F-TMP-008 FM-PRO-05 แบบประเมินความพร้อมโรงงานก่อนผลิตสินค้าใหม่ (REQ-TMP-008)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)

- 2026-10-11 14:32 · ขั้น 1 → done

## หมายเหตุ (AI)
- ขั้น 1: ไม่มี PREBRIEF CMS → สร้าง v2 จาก FORM_SPEC · title ตามหัวกระดาษ 'แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่' (ชื่อไฟล์มีคำว่า 'ก่อน' → alias) · ภาพ to_image ไม่ใช่หน้ากระดาษจริง (ฟอนต์ไทยไม่ขึ้นในภาพ ถ้อยคำยึด content.html)
- ขั้น 2: unattended AI-DEFAULT 11 มติ (เหตุผล: G1 ไม่เปลี่ยนค่า · G2 ผู้อนุมัติ 1 ขั้น role-line-manager (role ผู้อนุมัติเฉพาะฝ่ายผลิตภัณฑ์/QA ไม่มีใน contract) · G3 over_limit=block เพราะคะแนนเกินคะแนนเต็มไม่มีความหมาย · G4 ล็อก 28 แถว · G9 รหัส FRA)
- 2026-10-11 14:33 · ขั้น 2 → done
- 2026-10-11 14:33 · ขั้น 3 → done
- 2026-10-11 14:37 · ขั้น 4 → done
- step5: feature.html v9.4 Q-form · audit FAIL=0 · e2e 21/21 · prune_css · U1-U28 ✓ (ตามสูตร J003) · DOA role เปลี่ยน line-manager→role-mgr-sales · compare_original WARN 0.31 = tofu ใน original (ดู print-spec §7)
- 2026-10-11 14:46 · ขั้น 5 → done
- 2026-10-11 14:46 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 3–7 หมายเหตุ (เพิ่ม)
- แก้ข้อผิดพลาดตอนต้น: รายการตรวจจริง = 26 ข้อ (1.1–6.5 รวม 100 คะแนน) ไม่ใช่ 28 → แก้ FORM_SPEC/decisions/PREBRIEF/HTML/print_config เป็น 26 แล้ว lock + tag ใหม่ (18 มติ · AI-DEFAULT 11)
- DOA: ผู้อนุมัติเปลี่ยนจาก role-line-manager (ไม่อยู่ใน contract) เป็น role-mgr-sales ก่อนทำ HTML/แบบพิมพ์ · ใช้ role-mgr-sales เท่านั้น (อยู่ใน contract)
- compare_original WARN 0.31: ต้นฉบับ render ฟอนต์ไทยเป็นกล่อง (tofu) ไม่ใช่ความต่างของ layout (print-spec §7)
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → render_states/compare_original/e2e_standard/prune_css ทำใน container ของ Claude แล้ว commit กลับ
- ขั้น 7: BRD_F-TMP-008 (.md + .docx) AI Review 28/28 APPROVED · FRD_F-TMP-008_Pack (00–07 + INDEX + declarations/) · frd_lint BLOCK 0 · WARN 0 · PASS 14 · DOCCFG/NTF --final PASS · DOA PASS (--print-config --html) · MDOC brief
- 2026-10-11 14:54 · ขั้น 7 → done

## ขั้น 8 หมายเหตุ
- แก้ช่องว่าง feature.html: `openSubmit()` ปล่อยร่างที่ให้คะแนนไม่ครบส่งได้ → ตอนนี้ไม่เปิด modal + toast "ให้คะแนนไม่ครบ — แก้ไขร่างให้ครบทุกข้อก่อนส่งอนุมัติ" (TC-V06) · ตรวจซ้ำ audit FAIL=0 · e2e 21/21 · เพิ่มหมายเหตุใน UI Brief (brief_check PASS · FAIL 0)
- UI Brief: UI_BRIEF_F-TMP-008.md (extract_anchors → fill_brief → brief_check PASS)
- test case AI: testcases-F-TMP-008.md 60 เคส / 270 step · tc_lint ERROR 0 · verify_anchors DOM 493 · SOURCE 105 · PATTERN 1 · DATA 102 · MISSING 0
- [NO-BROWSER] verify_anchors ในเครื่องผู้ใช้ไม่มี browser (โหมด source อย่างเดียวจะมี MISSING 9 จากข้อความที่ JS วาดเอง) → รันโหมด DOM ใน container แล้ว commit reports/anchors.json กลับ
- UAT (Lite): cases.json 42 เคส / 81 step · drop ledger 18 (QA_AUDIT_F-TMP-008.md) · lite_audit หายเงียบ 0 · capture OK 51 / SKIP+FAIL 0 (ถ่ายใน container) · testcase-F-TMP-008.html
- สคริปต์สร้าง: reports/_build/make_tc.py · reports/_build/make_cases.py
- 2026-10-11 15:24 · ขั้น 8 → done
