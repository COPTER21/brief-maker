# RUN_LOG — F-TMP-005 FM-PRO-02 Feasibility Product (Tissue) (REQ-TMP-005)
> บันทึกอัตโนมัติจาก `doc_master.py mark` + หมายเหตุที่ต้องจำ (มติที่เปลี่ยน · ข้อยกเว้น · เหตุผลของ WARN)


## ขั้น 1 หมายเหตุ
- ภาพฟอร์ม: to_image.py → LibreOffice → PDF → page-1..3.png (ชีต FM-PRO-02 A4 แนวนอน ตัดหน้าแนวตั้งที่คอลัมน์ AO/CA → 3 หน้า · คอลัมน์ต้นทุน F,H,I,Q–AI ซ่อนตอนพิมพ์) · ฟอนต์ไทยในเครื่อง render เป็นกล่อง → ถ้อยคำยึด content.html + openpyxl (header กลาง "Feasibility Product (Tissue)" · footer "Feasibility Product(Tissue)" + "Doc. No. : FM-PRO-02 / Rev.00 : 01/07/2569" · โลโก้ header ขวา &G) · content.html ย้ายไป orig/.extract/ (กัน K2)
- ชื่อเอกสาร = หัวกระดาษ "Feasibility Product (Tissue)" (ไม่มีชื่อไทยบนฟอร์ม · ชื่อไฟล์ไม่เพี้ยน) → ไม่ต้อง rename
- โครงฟอร์ม: 2 ตาราง — A สินค้า × Modern Trade (Normal/In-store/Mail) + General Trade · B สินค้า × ช่องทางออนไลน์ (Shopee/Lazada/Tiktok/Makro pro/Platform × PC./Carton) · ช่องร่วม = สเปกสินค้า + ต้นทุน 8 รายการ + Transfer Price 2 วันมีผล → FORM_SPEC 126 ช่อง (ระบบ 4 · กรอก 66 · คำนวณ 55 · auto 1) · รายการซ้ำ 2 กลุ่ม (products ≥3 · channels ≥10) · ตัวเลือก price_table (A/B) · สูตร 55 · ค่าคงที่ 6 (1.07 VAT · GP10% · สูญเสีย 3% · 32 ค่าขนส่ง · รายการช่องทาง · ขั้นราคา GT) · ลงชื่อ 3 (ผู้นำเสนอ/ผู้ตรวจสอบ/ผู้อนุมัติ)
- ข้อมูลขัดกัน 14 (anomalies): Margin MT ใช้ราคาปัจจุบันแต่ GT ใช้ราคาใหม่ · THB/unit หาร Pack Per Carton · ตาราง B Margin =BM-AJ (AJ ว่าง → 100%) · Transfer Price แถวช่องทางอ้าง $AF$7 · 32 ตายตัว · #DIV/0! · สูตรแถว 8 เพี้ยน · คันรถกระบะไม่เข้าสูตร · วันมีผลหัวตาราง B ไม่ตรง · คอลัมน์ว่าง · GP Baht = ราคาหลังหัก · คำสะกด · ค่าติดลบ · ต้นทุนเป็นข้อมูลลับ
- ไม่มีข้อมูลส่วนบุคคลในไฟล์ (ไม่มีชื่อคนในช่องลงชื่อ) · ชื่อสินค้า/แบรนด์เป็นข้อมูลธุรกิจลูกค้า → prototype ใช้สินค้าสมมติ
- ไม่มี PREBRIEF จาก CMS → PREBRIEF v2 จาก FORM_SPEC (126/126 ครบ) · IMPACT_SUMMARY ฉบับร่าง
- FEATURE_REGISTRY: มี Product Master (F-PRODUCT-MASTER-001) · Price List (—) ยังไม่มี feature → เสนอ feature ใหม่ใน _BATCH_REPORT (Product Feasibility / Pricing Feasibility · module sales)
- build ซ้ำได้: reports/_build/make_form_spec.py
- 2026-10-11 10:30 · ขั้น 1 → done · FORM_SPEC 126 ช่อง ERROR 0 · PREBRIEF v2 · IMPACT_SUMMARY

## ขั้น 2 เหตุผลรายหมวด (unattended · AI-DEFAULT 12 ข้อ + VALID 14)
- G1 ใบวิเคราะห์ต้นทุน/ราคา/Margin ต่อช่องทาง ไม่อัปเดต Price List/Transfer Price/Product Master ไม่ส่งต่อระบบอื่น (registry ยังไม่มี feature Price List)
- G2 กระดาษมีผู้ลงนามพิจารณา 2 จุด → dynamic 2 ขั้น: ผู้ตรวจสอบ=role-line-manager · ผู้อนุมัติ=role-mgr-sales (ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า → module sales เหมือน J002/J004) · ไม่มีวงเงิน
- G3 สูตร 55 · ค่าคงที่ 6 อ่านจาก config · แก้สูตรผิดในต้นฉบับ (Margin ทุกช่องทางใช้ Transfer Price ใหม่ · THB/unit ÷ units/ctn · ออนไลน์ Margin/ค่าขนส่งอ่านจากสินค้า) · Margin ติดลบ = เตือน · ค่าติดลบ/%≥100/ซ้ำ = บล็อก
- G4 ไม่จำกัด PDF ≥ สินค้า 3 · ช่องทาง 10 · G5 1:1 แก้คำสะกด · G6 แถวล่างต่อขั้น ไม่ใช้ภาพ · G7 กลับร่าง · G8 เจ้าของ/ผู้อนุมัติหลังส่ง/admin + ต้นทุนเห็นเฉพาะกลุ่มนี้ ไม่พิมพ์
- G9 first_save รหัส FPT (Feasibility Product Tissue · J006 ใช้รหัสแนว Import) · G10 แนบ ✓ CSV ✓ ทำซ้ำ ✗ ประกาศ ✗
- 2026-10-11 10:31 · ขั้น 2 → done · DECISIONS.lock พร้อมเริ่มทำ · 26 มติ (AI-DEFAULT 12 · VALID 14)

## ขั้น 3 หมายเหตุ
- DOA: dynamic 2 ขั้น (ผู้ตรวจสอบ role-line-manager · ผู้อนุมัติ role-mgr-sales) · on_reject back_to_draft · ไม่มีวงเงิน · PASS (INFO role-line-manager relative)
- NTF: fpt_cancelled (ยกเลิกระหว่างรออนุมัติ → ผู้อนุมัติขั้นปัจจุบัน) · ตัด fpt_over_limit_approved (ไม่มีวงเงิน · Margin ติดลบเตือนบนหน้าจอก่อนส่ง/ก่อนตัดสิน) · ไม่มีช่อง "เรียน" → ไม่มี event ส่งต่อ · PASS
- doccfg/mdoc ทำหลังขั้น 4 (ต้องใช้ print_config)
- 2026-10-11 10:31 · ขั้น 3 → done · DOA PASS (2 ขั้น dynamic) · NTF PASS (1 event) · doccfg/mdoc หลังขั้น 4

## ขั้น 4 หมายเหตุ
- แบบพิมพ์ Replica R9 ตารางกรอบ · ต้นฉบับ A4 แนวนอน 3 หน้า (~70 คอลัมน์ที่พิมพ์) → thai-doc ล็อก A4 แนวตั้ง → R10 2 หน้า โดยวางกลุ่มคอลัมน์เป็น "แถบ" ซ้อนกัน (60-col grid · แต่ละแถบมี No.) — หน้า 1 = ตาราง A 5 แถบ (สเปก/Transfer Price · MT Normal · MT In-store · MT Mail · General Trade) ≤3 สินค้า · หน้า 2 = ตาราง B (สเปก · ช่องทางออนไลน์ 2 แถบ ≤12 แถว) + ขอแสดงความนับถือ + ลงชื่อ · ฟอนต์ 8pt · คอลัมน์ต้นทุนที่ต้นฉบับซ่อนไม่พิมพ์
- สูตรคำนวณใน print/fpt_calc.py (ตรวจกับตัวเลขตัวอย่างลูกค้าตรง: Net receive 745.42/672.52/600.52 · GT 230/205/215 · ออนไลน์ 101.67/372.96/99.24/360.01/94.66/341.42/(12.91)/423.04/439.45) · data สมมติ (แบรนด์/รหัส/ชื่อสินค้าสมมติ)
- parity IDENTICAL 5/5 · ไม่มี {{}} หลง
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → render_states.py + compare_original.py + build_html.py รันใน container ของ Claude (Chromium) ด้วยไฟล์สกิล (md5 ตรงกับเครื่อง) + data ชุดเดียวกัน แล้ว commit print/ + out/ กลับ → PDF จริง 5 สถานะ ทุกสถานะ 2 หน้า (--max-pages 2) · ดู _states_sheet + ภาพรายหน้าแล้ว (ปรับ 3 รอบ: ความกว้าง Pulp/Code/Packing size/Channel ถูกตัด · สินค้าต่อหน้า 5→4→3 เพราะสถานะยาวล้นเป็น 3–4 หน้า · Margin % เมื่อ Net receive ≤ 0 = 0)
- compare_original WARN 0.44 — เหตุผล: เปลี่ยนแนวกระดาษ + นำแถบ MT/GT จากหน้า 2–3 ต้นฉบับมาซ้อนหน้า 1 · ดูภาพวางคู่แล้ว ถ้อยคำ/ลำดับคอลัมน์แถบสเปกตรง 1:1 (print-spec §7)
- doccfg FPT (registry ไม่ชน · J006 ใช้รหัสแนว Import) first_save PASS · mdoc class RPT · function F01 รอยืนยัน · WARN (taxonomy ว่าง · doa pending) · doa validate --print-config PASS
- 2026-10-11 10:42 · ขั้น 4 → done · Replica 2 หน้า (แถบคอลัมน์) · parity 5/5 · 5 สถานะ 2 หน้า (render ใน container) · compare WARN 0.44 อธิบายแล้ว · doccfg FPT PASS · mdoc WARN
- (ขั้น 4 ซ้ำ) fpt_calc In-store เว้นว่าง = ค่าของ Normal (สูตรต้นฉบับ =AS =AW =AY =BA =BC) → make_data/render/parity/compare รันซ้ำใน container: parity 5/5 · 5 สถานะ 2 หน้า · compare WARN 0.44 · commit กลับ (PDF ใน print/ md5 ตรง out/) · doccfg init/brief ซ้ำ PASS

## ขั้น 5 หมายเหตุ
- feature.html สร้างจาก canonical Q-form reference (references/form-archetype) + domain ของ FPT (build ซ้ำได้: reports/_build/build_feature.py · domain.js · extra.css · shots.py) · archetype Q-form · window.__QA__ ✓ · เทียบ GOLDEN_SKELETON + U1–U28 ก่อน build (โครงจาก J004 ที่ผ่าน v9.4 แล้ว)
- โดเมน: หัวใบ = ปีราคา · วันมีผล Transfer Price ปัจจุบัน/ใหม่ · คำนวณลิขสิทธิ์ (ไม่บังคับ) · สินค้า (เลือกตาราง A MT/GT หรือ B ออนไลน์) แก้ในแถวกางพร้อมแท็บย่อย segmented: สเปกและต้นทุน · Transfer Price · Modern Trade (Normal/In-store/Mail) · General Trade | ช่องทางออนไลน์ (แถวช่องทางกางแก้ได้) · ค่าคำนวณสด (calcP/calcC = fpt_calc.py ตรวจ Shopee 101.67/21.67 ตรงต้นฉบับ) · Margin ติดลบ/ไม่มีราคา = เตือน · ติดลบ/%≥100/หน่วย≤0/ซ้ำ/ไม่มี Length หรือ L+Sheets/สินค้าออนไลน์ไม่มีช่องทาง = บล็อก · ต้นทุนแสดงเป็นหมวด "ข้อมูลลับ ไม่พิมพ์" · CSV 1 แถวต่อช่องทาง ไม่รวมต้นทุน
- ด่าน: audit.sh FAIL 0 (WARN 3 = ของ base-kit) · self_audit PASS (แก้ 2 รอบ: stopPropagation/hint ยาว/note ยาว/select ในโซน search → datalist · spacing 14 · flex align) · prune_css แล้วรันซ้ำผ่าน · e2e_standard 21/21
- [NO-BROWSER] เครื่องผู้ใช้ไม่มี browser → รัน e2e_standard.py + ภาพหน้าจอ (reports/_build/shots.py) ใน container ของ Claude (Chromium + lucide 0.469.0 จาก npm) ด้วยไฟล์เดียวกัน แล้ว commit ผลกลับ (reports/e2e_report.json · reports/shots/01–05) · render-check.py ไม่ได้รัน (ใช้ภาพ shots ตรวจด้วยตาแทน: แก้ grid 4 คอลัมน์ล้นการ์ด · ตัดคอลัมน์ list ที่ล้น 1440 · ย่อหัวตารางแถวสินค้า/ช่องทาง)
- U1–U28: U1✓ U2✓ U3✓ U4✓ U5✓ U6✓(10/25/50) U7✓ U8✓(view 920 · wizard 1290) U9✓ U10✓ U11✓ U12✓ U13✓ U14✓(Wizard 3 ขั้น Q-form) U15✓ U16 n/a(ไม่มีลบ—ยกเลิกมีเหตุผล) U17✓ U18✓ U19✓(sub = ปีราคา · จำนวนสินค้า) U20 n/a(ชุดเดียว) U21✓ U22✓ U23✓ U24✓ U25✓ U26–U28 n/a(ไม่มีหน้าตั้งค่า)
- มติเพิ่ม (ไม่ขัด DECISIONS): สินค้าระบุแบบม้วน (Length) หรือแผ่น (L+Sheets) อย่างน้อยหนึ่งแบบ · ช่องทางออนไลน์ซ้ำ = ช่องทาง+หน่วยขายเดียวกันในสินค้าเดียวกัน · ช่องทาง MT/GT ที่ยังไม่มีราคาไม่คิด Margin (แสดง "-") — จด AI-DEFAULT ใน _BATCH_REPORT
- 2026-10-11 10:58 · ขั้น 5 → done · audit FAIL 0 · self_audit PASS · e2e 21/21 (container) · U1–U28 ผ่าน/na
- 2026-10-11 10:58 · ขั้น 6 → skip · unattended — ให้คนดูจาก _BATCH_REPORT

## ขั้น 7 หมายเหตุ
- มติปรับก่อน FRD: decisions.yaml G3 เพิ่ม — In-store เว้นว่าง = ค่าของ Normal · ช่องทาง MT/GT ที่ยังไม่มีราคาไม่คิด Margin · สินค้าต้องมี Length หรือ L+Sheets · วันมีผลใหม่ ≥ ปัจจุบัน · Margin % เมื่อ Net receive ≤ 0 = 0 → lock ใหม่ + tag ใหม่ (AI-DEFAULT 12 · VALID 14) + IMPACT_SUMMARY ใหม่
- BRD_F-TMP-005 (.md + .docx) · Prebrief Mode · AI Review 28/28 → APPROVED · generate ซ้ำได้ reports/_build/gen_docs.py (ตารางช่อง/มติดึงจาก FORM_SPEC + DECISIONS.lock — ไม่หล่น)
- FRD_F-TMP-005_Pack (00–07 + INDEX + declarations/) · frd_lint Section N: BLOCK 0 · WARN 0 · PASS 16 (แก้ WARN N3 รอบแรก: หัวข้อ §3.3 มีเลข 3 ถูกจับเป็นค่าคงที่ "สูญเสีย 3%" → ระบุ "(ไม่มี config)" · 03/05 ใช้รหัสกฎ 3 หลัก)
- declaration ฉบับจริง: DOCCFG --final PASS (registry ไม่ชน · FPT · frd_ref FN-02/FN-04) · NTF --final PASS (fpt_cancelled → FN-06/FN-08) · DOA validate --html PASS (INFO role-line-manager relative) · MDOC WARN (taxonomy ว่าง · doa pending)
- 2026-10-11 11:06 · ขั้น 7 → done · BRD APPROVED · frd_lint BLOCK 0 WARN 0 · declaration --final PASS

## ขั้น 8 หมายเหตุ
- UI_BRIEF_F-TMP-005.md (§0–§13 · เติมจาก reports/inventory.json ด้วย reports/_build/fill_brief.py + UI_BRIEF.tpl.md) · brief_check PASS (FAIL 0 · WARN 0)
- testcases-F-TMP-005.md 53 เคส / 245 step (reports/_build/make_tc.py) · tc_lint ERROR 0 · verify_anchors: DOM 331 · SOURCE 93 · PATTERN 2 · DATA 38 · MISSING 0
- [NO-BROWSER] verify_anchors.py + capture.py + build.py รันใน container ของ Claude (Chromium · lucide 0.469.0) แล้ว commit ผลกลับ (reports/anchors.json · reports/shots.report.json · testcase-F-TMP-005.html)
- เอกสารคน testcase-F-TMP-005.html (Lite 43 เคส / 63 step · drop ledger 10 · reports/_build/make_cases.py) · lite_audit หายเงียบ 0 · capture OK 32 / SKIP-FAIL 0
- 2026-10-11 12:51 · ขั้น 8 → done · brief_check FAIL 0 · tc_lint ERROR 0 · anchor MISSING 0 · lite_audit หายเงียบ 0
