# UI BRIEF — F-TMP-001 Master Plan - Product Development (Year) (AS-BUILT)

> สกัดจาก feature.html (html-generator-v9.4 · Q-form) — ทุก anchor มีจริงในไฟล์ · ห้ามแต่งเพิ่ม

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| Feature | F-TMP-001 แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี (Master Plan - Product Development (Year)) |
| HTML | feature.html · archetype Q-form · `window.__QA__` มี |
| คู่กับ | FRD_F-TMP-001_Pack (01_UI · 06_TESTS) · BRD_F-TMP-001 · print/form.tpl.html |
| Version | 1.0 · 2026-10-11 |

## §1 Design Tokens AS-BUILT
CI CUBE Warm Light จาก BASE-KIT (ห้ามแก้) — CSS variables ทั้งหมดในไฟล์:
| token | ค่า |
|---|---|
| `--c-navy` | #111111 |
| `--c-navy-2` | #111111 |
| `--c-primary` | #FF3B30 |
| `--c-primary-hover` | #E62E24 |
| `--c-teal` | #FF9A1F |
| `--c-teal-light` | #FFB763 |
| `--c-ink` | #111111 |
| `--c-mute` | #54565C |
| `--c-mute-2` | #73757B |
| `--c-mute-3` | #9A9CA2 |
| `--c-placeholder` | rgb(180,182,188) |
| `--z-content` | 1 |
| `--z-sticky` | 10 |
| `--z-shell` | 10 |
| `--z-dropdown` | 30 |
| `--z-backdrop` | 50 |
| `--z-drawer` | 51 |
| `--z-modal` | 60 |
| `--z-popover` | 70 |
| `--z-toast` | 80 |
| `--c-line` | #DEDAD4 |
| `--c-line-2` | #E9E5E0 |
| `--c-line-3` | #F1EEEA |
| `--c-bg-off` | #FAF8F5 |
| `--c-success` | #1F9D55 |
| `--c-warning` | #E8870F |
| `--c-danger` | #E62E24 |
| `--sidebar-w` | 232px |
| `--shell-h` | 52px |
| `--fs-h1` | 22px |
| `--fs-h2` | 17px |
| `--fs-h3` | 15px |
| `--fs-body` | 14px |
| `--fs-sub` | 13px |
| `--fs-meta` | 12px |
| `--fs-cap` | 11px |
| `--fs-kpi` | 28px |
| `--sp-xs` | 4px |
| `--sp-sm` | 8px |
| `--sp-md` | 12px |
| `--sp-lg` | 20px |
| `--sp-xl` | 28px |
| `--r-xs` | 4px |
| `--r-sm` | 6px |
| `--r-md` | 8px |
| `--r-lg` | 12px |
| `--r-full` | 999px |

## §2 Route Map
| route | หน้า | fn |
|---|---|---|
| `#/master-plan` | P-01 รายการ | `renderPage()` |
| `#/master-plan/create` | P-02 wizard สร้าง | `startWizard()` |
| `#/master-plan/edit/:id` | P-02 wizard แก้ร่าง | `startWizard()` |
| `#/master-plan/view/:id` | P-03 drawer ดู | `openView()` |
route ผูกด้วย `applyRoute()` + `go()` (refresh-safe · hashchange)

## §3 Layout Shell
sidebar (Marketing › แผนพัฒนาผลิตภัณฑ์ + badge รอฉันพิจารณา) · shell-bar (breadcrumb Core › Marketing › แผนพัฒนาผลิตภัณฑ์ · user chip วงกลมไอคอน · สลับผู้ใช้เดโม `switchPersona()`) · `#page-content` · `#drawer` · `#modalBackdrop` · `#toast` · `#overlay-root`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
`.ph` ชื่อ + `.ph-count` (จำนวน · รออนุมัติ · รอฉันพิจารณา — ไม่มีการ์ดตัวเลข U1) · ปุ่ม ส่งออก CSV `exportCSV()` · สร้างแผน `#btnCreate` → `startWizard()` · `.filter-bar` (ค้นหา `#fq` `onQ()` · สถานะ `searchSelectHTML('fst')` · ปีแผน `fyr` · ล้างตัวกรอง `resetFilters()`) · `.table` คอลัมน์ เลขที่ · วันที่จัดทำ · ปีแผน · ผู้จัดทำ · ผลิตภัณฑ์ · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · งบประมาณ (บาท) · ⋮ `openRowMenu()` · `pager()` 25/หน้า
### P-02 Wizard (`renderWizard()` · `.drawer-panel.wide` 1290)
stepper `stepper()` 3 ขั้น (`STEPS`) · ขั้น 1 `wizMain()` = `.wz-split` ซ้าย การ์ด ① แผนปีไหน (ปี · `bedateHTML('tlStart')`) ② ผลิตภัณฑ์ `prodCard()` (การ์ดพับ `.pc` · `openProd()` · `addProd()` · `removeProd()`) ภายใน: grid ช่องหลัก · ตารางขั้นตอน `stepRows()` (Process `selHTML()` · สัปดาห์เริ่ม/สิ้นสุด bedate · ป้าย) + Gantt ย่อ `ganttHTML()` · ตารางงบ `budRows()` · Back up Plan + หมายเหตุ · ขวา `sumCard()` (ผู้จัดทำ · ผู้อนุมัติค่าเริ่ม · ปี · จำนวน · งบรวม `#sumTotal`) · ขั้น 2 `wizAttach()` `.upload-zone` · ขั้น 3 `wizReview()`
### P-03 View (`renderViewDrawer()` · 920)
header lean (เลขที่ · สถานะ · "แผนปี · N ผลิตภัณฑ์") · แท็บ `tabBtn()` รายละเอียด `renderDetailTab()` › PDF Preview `renderPdfTab()` (iframe `.pdf-frame` srcdoc · `fitPdf()` · `genPdf()`) › ลายเซ็น / อนุมัติ `renderSignTab()` › ประวัติ `renderHistoryTab()`

## §5 Component Inventory
Gantt `.gt` (`.gt-proc` sticky · `.gt-mon` · `.gt-wk` · `.gt-c.is-on` · `.gt-over` · `.gt-tag`) · การ์ดผลิตภัณฑ์ `.pc` `.pc-h` `.pc-body` `.pc-grid` · ตารางแก้ไข `.tbl-edit` · Back up `.bk-item` · คน `.emp-chip` + `.emp-av` (U17) · bedate `.bedate` `.bd-pop` · search select `.ss-list` · pill สถานะ

## §6 Overlay Registry
| overlay | z | เปิด/ปิด |
|---|---|---|
| drawer (`#drawer` + `#drawerBackdrop`) | var(--z-drawer) / var(--z-backdrop) | `showDrawer()` / `closeDrawer()` · backdrop `drawerBackdropDown()` (onmousedown U25) · ร่างค้าง → modal ทิ้งข้อมูล |
| modal (`#modalBackdrop`) | var(--z-modal) | `openModalCfg()` / `closeModal()` · `modalBackdropDown()` (มีเหตุผลค้างไม่ปิด) |
| row-menu ⋮ | var(--z-popover) | `openRowMenu()` / `closeRowMenu()` |
| toast (`#toast`) | var(--z-toast) | `showToast()` |
| user-menu | var(--z-dropdown) | `toggleUserMenu()` |
| ss-list (search select) | var(--z-popover) | `initSearchSelect()` |
| bd-pop (ปฏิทิน พ.ศ.) | var(--z-portal) | `bdToggle()` · Esc ปิดแค่ปฏิทิน |
ค่า z-index ทั้งหมดในไฟล์: 1 · 2 · 3 · var(--z-backdrop) · var(--z-drawer) · var(--z-dropdown) · var(--z-modal) · var(--z-popover) · var(--z-portal) · var(--z-shell) · var(--z-sticky) · var(--z-toast)

## §7 Interaction Spec
- คลิกแถว → `rowClick()` → view · ⋮ ไม่เปิดแถว · ค้นหาพิมพ์สด
- สัปดาห์ที่เลือกปัดเป็นวันจันทร์ `weekOf()` · เลือกสัปดาห์เริ่มแล้วสิ้นสุดเติมเองถ้าว่าง (`setStep()`)
- พิมพ์ชื่อ/งบ = อัปเดตแบบ soft (ไม่ rebuild) · งบรวมสดที่ `#sumTotal`
- ถัดไป `wizNext()` → `validateMain()` · บันทึกร่าง `saveDraft()` · บันทึกและส่ง `saveAndSubmit()` → `openSubmit()`
- ส่ง `confirmSubmit()` (slot ต่อขั้น DOA `resolveDoa()`) · อนุมัติ `confirmApprove()` · ไม่อนุมัติ/ยกเลิก `confirmReason()` (เหตุผลบังคับ · preset `presetChips()`)

## §8 State-Driven UI Matrix
| สถานะ | owner | approver ขั้นปัจจุบัน | admin |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ | ไม่เห็น | ยกเลิกเอกสาร |
| pending | ยกเลิกเอกสาร | ไม่อนุมัติ · อนุมัติ | ยกเลิกเอกสาร |
| approved | — (ล็อกแก้ไข) | — | — |
| cancelled | — | — | — |
`canSee()` · `canAct()` · `canCancel()` · `isOwner()` · `isAdmin()`

## §9 Microcopy (verbatim)
### toast
- "กรุณากรอกข้อมูลให้ครบถ้วน"
- "บันทึกร่างแล้ว ·"
- "สลับเป็น"
- "ส่งอนุมัติแล้ว ·"
- "ส่งออก"
- "อนุมัติแล้ว ·"
- "แก้ไขได้เฉพาะร่างของตัวเอง"
- "แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง"
- "แบบเอกสารนี้ยังไม่เปิดใช้งาน"
- "ไม่มีการแจ้งเตือนใหม่"
### ข้อความบนจอ
- showToast('ไม่มีการแจ้งเตือนใหม่','info')
- · รออนุมัติ
- · อนุมัติแล้ว ล็อกแก้ไข
- · เอกสารจะกลับเป็นร่างเลขเดิมให้ผู้จัดทำแก้
- · แจ้งผู้รับผิดชอบหลัก
- ก.ค.
- ก.พ.
- ก.ย.
- กมลชนก ออกแบบงาม
- กรกฎาคม
- กรรมการผู้จัดการ
- กรอก Brand · Category · Product Name · Type · Channel ให้ครบ
- กรุณากรอกข้อมูลให้ครบถ้วน
- กันยายน
- กำลังเปิดหน้าต่างพิมพ์ ·
- กุมภาพันธ์
- ขอรายละเอียด Back up Plan เพิ่ม
- ขั้นตอน
- ขั้นตอนทั้งหมด
- ขั้นทดสอบ
- ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่
- ข้อมูลระบบ
- ข้อมูลหลักแผน
- ข้อมูลเอกสาร
- ข้าม
- คลิกเพื่อแนบไฟล์ (เลือกได้หลายไฟล์)
- คุณไม่มีสิทธิ์ทำรายการนี้
- ค่าบล็อคพิมพ์
- ค่าออกแบบถุงบรรจุภัณฑ์
- ค่าออกแบบบรรจุภัณฑ์
- ค่าเดินทางตรวจการผลิตครั้งแรก
- ค่าเริ่มต้นจากสายอนุมัติ (DOA) — จำนวนขั้นตั้งที่ DOA กลาง
- ค้นหา...
- ค้นหาเลขที่ / ปี / ผู้จัดทำ / ผลิตภัณฑ์
- งบประมาณ
- งบประมาณรวม
- งบประมาณไม่ครบหรือรหัสงบไม่ถูกต้อง
- ชนิดไฟล์ไม่รองรับ
- ชื่อซ้ำกับผลิตภัณฑ์อื่นในแผนนี้ — ตรวจอีกครั้ง
- ชื่อผลิตภัณฑ์ (อังกฤษ) เช่น Refined Sugar 1kg.
- ชื่อผลิตภัณฑ์ภาษาไทย
- ชื่อฟังก์ชัน
- ช่วงตาราง
- ช่วงเวลาไม่สอดคล้องกับแผนการผลิต
- ดาวน์โหลด PDF
- ต.ค.
- ตรวจสอบและยืนยัน
- ตัดสระบน-วรรณยุกต์-สระล่าง
- ตุลาคม
- ต้อง
- ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง
- ทิชชู่ตัวอย่าง C
- ทุกปีแผน
- ทุกสถานะ
- ธ.ค.
- ธนากร พัฒนาสินค้า
- ธันวาคม
- น้ำตาลตัวอย่าง A 1 กก.
- น้ำเชื่อมตัวอย่าง B 800 มล.
- บริษัทตัวอย่าง จำกัด
- บริหาร
- บันทึกซ้ำ
- บันทึกซ้ำ — ใช้ MPD-2569-0004 แทน
- บันทึกผิด
- บันทึกร่างแล้ว ·
- ประวัติ
- ประวัติ (append-only)
- ประเสริฐ มั่นคงดี
- ปวีณา ดูแลระบบ
- ปีของแผน
- ปีเป้าหมายต้องไม่ก่อนปีของแผน
- ปีแผน
- ผงปรุงรสตัวอย่าง D
- ผลิตภัณฑ์
- ผลิตภัณฑ์ใหม่
- ผู้จัดการฝ่ายขาย
- ผู้จัดทำ
- ผู้จัดทำแผน
- ผู้ช่วยผู้จัดการฝ่ายผลิตภัณฑ์ & ส่งเสริมการค้า
- ผู้ส่ง
- ฝ่ายขาย
- ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า
- พ.ค.
- พ.ย.
- พฤศจิกายน
- พฤษภาคม
- พิมพ์
- ม.ค.
- มกราคม
- มิ.ย.
- มิถุนายน
- มี.ค.
- มีนาคม
- ยกเลิก
- ยกเลิกเอกสาร
- ยกเลิกเอกสารแล้ว ·
- ยกเลิกแผนปีนี้
- ยังเป็นร่าง — ส่งอนุมัติเมื่อข้อมูลครบ
- ยังไม่มีขั้นตอนในแผน
- ยังไม่มีข้อมูล
- ยังไม่มีผลิตภัณฑ์ในแผน
- ยังไม่มีแผนแม่บทพัฒนาผลิตภัณฑ์
- ยังไม่ระบุ
- ยังไม่ส่ง
- ย้อนกลับ
- รหัสงบ
- รอขั้นก่อนหน้า
- รอฉันพิจารณา
- รอผล
- รอผลการประเมินความคุ้มค่าก่อนตัดสินใจไปต่อ
- รอพิจารณา
- รออนุมัติ
- รายการ
- รายละเอียด
- ร่าง
- ลบไฟล์
- ลองปรับคำค้นหรือล้างตัวกรอง
- ลายเซ็น / อนุมัติ
- ลำดับการอนุมัติ
- ล้างตัวกรอง
- วันที่ ........./........./.........
- วันที่จัดทำ
- วิภาดา วางแผนดี
- ศุภชัย ขายเก่ง
- ส.ค.
- สถานะ
- สรุปผลสำรวจตลาด 2026.pdf
- สร้าง PDF
- สร้างเอกสาร
- สร้างเอกสารใหม่
- สร้างแผน
- สร้างแผนประจำปีเพื่อเสนอกรรมการผู้จัดการอนุมัติ
- สร้างแผนแม่บทพัฒนาผลิตภัณฑ์
- สลับเป็น
- สัปดาห์
- สัปดาห์สิ้นสุด
- สัปดาห์สิ้นสุดต้องไม่ก่อนสัปดาห์เริ่ม
- สัปดาห์เริ่ม
- สิงหาคม
- ส่งอนุมัติ
- ส่งอนุมัติแล้ว ·
- ส่งออก
- ส่งในระบบ
- อนุมัติ
- อนุมัติ (ขั้น
- อนุมัติแผน — แจ้งผู้รับผิดชอบหลักแต่ละผลิตภัณฑ์
- อนุมัติแล้ว
- อนุมัติแล้ว ·
- เจ้าหน้าที่ธุรการฝ่ายผลิตภัณฑ์ (admin)
- เจ้าหน้าที่บรรจุภัณฑ์
- เจ้าหน้าที่พัฒนาผลิตภัณฑ์
- เช่น 2027
- เช่น MT
- เช่น ค่าออกแบบบรรจุภัณฑ์
- เดือนถัดไป
- เด้งกลับบน
- เพิ่มผลิตภัณฑ์อย่างน้อย 1 รายการ
- เพิ่มเติม
- เม.ย.
- เมษายน
- เลขที่
- เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ ·
- เลือก Brand
- เลือก Category
- เลือก Channel
- เลือก Process ให้ครบทุกขั้นตอน
- เลือก Type
- เลือกขั้นตอน
- เลือกประเทศ
- เลือกผู้พิจารณา
- เลือกผู้พิจารณาตอนส่ง
- เลือกผู้รับผิดชอบหลัก
- เลือกวันจันทร์แรก
- เลือกวันที่
- เหตุผลที่ยกเลิก
- เอกสารแนบ
- แก้ไขร่าง
- แก้ไขเอกสาร
- แก้ไขแผน
- แก้ไขได้เฉพาะร่างของตัวเอง
- แจ้งผู้จัดทำว่าต้องแก้อะไร
- แนบไฟล์เพิ่ม
- แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง
- แบบเอกสารนี้ยังไม่เปิดใช้งาน
- แผนงานรายสัปดาห์
- แผนนี้ไม่มีรายการงบประมาณ
- แผนปี
- แผนแม่บทพัฒนาผลิตภัณฑ์ประจำปี
- ใส่ Back up Plan ก่อนส่งอนุมัติ
- ไม่พบรายการ
- ไม่พบรายการที่ค้นหา
- ไม่มีข้อมูล
- ไม่ยกเลิก
- ไม่อนุมัติ
- ไม่อนุมัติ — กลับเป็นร่าง
- ไม่อนุมัติ — ส่งกลับเป็นร่าง ·

## §10 Data Binding & BACKEND anchors
- record: `RECS` → API-01/02 · `persist()` → API-03/04 (`issueNumber` ENG-DOC-NUM) · `confirmSubmit()` → API-06 · `confirmApprove()`/`confirmReason()` → API-07/08 · `genPdf()` → API-09 · `exportCSV()` → API-10
- DOA: `MOCK_DOA_RESOLVED` + `resolveDoa()` = DOA-ENGINE-HOOK · PDF: `docPrintData()` + `tplRender()` + `tplSignRows()` (= tpl_render.js) + `MPD_TPL` (= print/form.tpl.html)
- config: `PLAN_CFG` (PlanConfig.timeline_weeks) · `OPT` (ตัวเลือก) · `DOC.active` (F-DOCCFG)
- จำลอง API ล้ม: `commitRejected()` (S.sim) · QA hook `window.__QA__`

## §11 Traceability + Drift Log
| จอ | FRD | หมายเหตุ |
|---|---|---|
| P-01 | 01_UI §1.2 · API-01/10 | — |
| P-02 | 01_UI §1.3 · API-03/04 · VR-01..06 | Gantt ย่อในการ์ด = ช่วยดู ไม่ใช่ช่องใหม่ |
| P-03 | 01_UI §1.4 · API-02/05..09 | — |
Drift: ไม่มี (สร้างพร้อม FRD)

## §12 Diff จากเวอร์ชันก่อน
เวอร์ชันแรก

## §13 💡 ข้อเสนอ (ไม่ใช่ AS-BUILT)
- ลาก (drag) แถบเวลาบน Gantt แทนการเลือกวัน · นำเข้าแผนจาก Excel FM-PRO-01 เดิม · ผูกรหัสงบกับ Budget Preparation (OQ-04)
