# UI BRIEF — F-TMP-004 ใบแจ้งการผลิตสินค้า (AS-BUILT)

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| HTML | `feature.html` (html-generator-v9.4 · archetype **Q-form** · `<meta name="cube-archetype">` · `window.__QA__`) |
| FRD | FRD_F-TMP-004_Pack v1.0 (01_UI P-01..P-03 · 02_API API-01..12 · 05_RULES) |
| มติ | DECISIONS.lock 17 ข้อ (AI-DEFAULT 11 · VALID 6) |
| ด่าน HTML | audit.sh FAIL 0 · self_audit PASS · e2e_standard 21/21 |
| สถานะ drift | ไม่มี business drift — prototype-only ลง §11 Drift Log |
| วันที่ | 2026-10-11 |

## §1 Design Tokens AS-BUILT
CI CUBE Warm Light (BASE-KIT v6.4 · ห้ามแก้) · font Satoshi + Noto Sans Thai · ไอคอน Lucide 0.469.0 (multi-CDN loader `loadLucide()`)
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

### z-index map (สูง → ต่ำ)
| selector | z |
|---|---|
| `.toast` | var(--z-toast) |
| `#toast` | var(--z-toast) |
| `* เมนูที่ portal ออกจาก scroll container (ใช้คู่ portalMenu util) */ .menu-fixed` | var(--z-popover) |
| `verlay-root ตอนเปิด (หลุด overflow ของ modal/drawer body) */ .ss-list.menu-fixed` | var(--z-popover) |
| `.row-menu` | var(--z-popover) |
| `.bd-pop` | var(--z-popover) |
| `.modal-backdrop` | var(--z-modal) |
| `.drawer` | var(--z-drawer) |
| `#drawer` | var(--z-drawer) |
| `.ss-list` | var(--z-backdrop) |
| `.drawer-backdrop` | var(--z-backdrop) |
| `รมีปุ่ม action หลัก */  .modal-backdrop` | var(--z-backdrop) |
| `#drawerBackdrop` | var(--z-backdrop) |
| `.user-menu` | var(--z-dropdown) |
| `.info-tip::after` | var(--z-dropdown) |
| `.sidebar` | var(--z-shell) |
| `.shell-bar` | var(--z-sticky) |
| `.table-wrap thead th` | var(--z-sticky) |
| `.wizard-footer` | var(--z-sticky) |
| `.table-scroll.is-sticky thead th` | 3 |
| `.stepper-circle` | 2 |
| `.stepper-item:not(:last-child)::after` | 1 |

## §2 Route Map
| Route | หน้า | handler |
|---|---|---|
| `#/pdr` | P-01 รายการ | `applyRoute()` → ปิด drawer |
| `#/pdr/create` | P-02 สร้าง | `startWizard()` |
| `#/pdr/edit/:id` | P-02 แก้ร่าง (เฉพาะร่างของตัวเอง) | `startWizard(id)` |
| `#/pdr/view` · `#/pdr/view/:id` | P-03 ดู (ไม่มีสิทธิ์ = ไม่เปิด drawer) | `showDrawer()` · `canSee()` |
refresh-safe: `window.addEventListener('hashchange', …)` → `applyRoute()` · เปิดจาก code ใช้ `go()` → `navigate()`

## §3 Layout Shell
- `.sidebar` 232px (`--sidebar-w`) ดำ · โมดูล Sales › "ใบแจ้งการผลิตสินค้า" active + `#sbBadge` = จำนวนรอฉันพิจารณา
- `.shell-bar` 52px (`--shell-h`) · breadcrumb Core › Sales › ใบแจ้งการผลิตสินค้า · กระดิ่ง `#notifBtn` · user chip (`#ucName` `#ucRole` + `#ucAv` วงกลมรูปคน) → `#userMenu` สลับผู้ใช้ (prototype-only)
- เนื้อหา `#page-content` · overlay host `#overlay-root` · `#drawer` + `#drawerBackdrop` · `#modalBackdrop` > `#modal` · `#toast`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
- `.ph` → `.ph-title` + `.ph-en` · `.ph-sub` + `.ph-badge` (N รายการ · เปิดอยู่ n) + `.ph-badge.is-hot` (รอฉันพิจารณา — ซ่อนเมื่อ 0) · `.ph-actions`: `exportCSV()` · `#btnCreate` → `startWizard()`
- `.list-card` → `.filter-bar`: `#fq` (`onQ()`) · `searchSelectHTML('fst')` `fmonth` `fdept` (`initSelects()`) · รีเซ็ต `resetFilters()`
- ตาราง `.table` คอลัมน์ เลขที่ (`.code-strong`) · ช่วงความต้องการ (`rangeEn()` + REV.) · เรียน (`personInline()`) · ผู้จัดทำ (`personInline()`) · รายการ · ยอดสั่งซื้อรวม (`orderSum()`) · วันที่จัดทำ · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · ⋮ (`openRowMenu()` → `.row-menu`) · sort `sortTh()` / `sortBy()` · แถวคลิก `rowClick()` → `openView()`
- `pager()` → `.pg-size` (select 10/25/50 `setSize()`) · `.pg-info` · `.pagination` (`goPage()`)
### P-02 สร้าง/แก้ (`renderWizard()` · drawer `.wide`)
- หัว: eyebrow สร้างเอกสารใหม่/แก้ไขเอกสาร · `stepper()` 3 ขั้น (`STEPS`) · ขั้นที่ผ่านคลิกย้อน `goStep()`
- ขั้น 1 `wizMain()` → `.wz-split`: ซ้าย `.wz-card` ① เรียน·เรื่อง: เรียน `searchSelectHTML('faddr')` · จาก (อ่านอย่างเดียว `.input.is-readonly`) · เดือนเริ่ม select `name="startMonth"` → `setStart()` (ตั้ง Period/STOCK as of ค่าเริ่ม) · เรื่อง `#subjPrev` (`subjectOf()`) · Period `name="avgFrom"`/`name="avgTo"` → `setAvgFrom()`/`setAvgTo()` · STOCK as of `bedateHTML('stockAsOf')` → `bdStock()` · แถบเตือนช่วงซ้ำ `dupRange()` + `nextRev()` · ② รายการสินค้า `.cl-tbl` (`lineRows()`) แถว `.cl-row` คลิก `toggleLine()` → แถวแก้ไข `.cl-edit` > `.cl-form` (`lineEditor()`: combobox `lp-{i}` · ป้ายอ่านอย่างเดียว `.pd-ro` Pack Size/Pack/P12M..P3M · `numInput()` เดือน 1–3 + STOCK · Remarks · ป้ายคำนวณ `#lt-{i}` Total `#lo-{i}` ยอดสั่งซื้อ) · เพิ่ม `addLine()` · ลบ `removeLine()` · ขวา `sumCard()` → `.wz-sum` (จาก · หน่วยงาน · ช่วง+REV. `#sumRange` · จำนวนรายการ `#sumN` · ยอดสั่งซื้อรวม `#sumOrder` · สายอนุมัติ `.wz-chain`)
- ขั้น 2 `wizAttach()` → `.upload-zone` + `#pdrFile` (`pickFiles()` · `gateFiles()`) · `removeFile()`
- ขั้น 3 `wizReview()` → `.review-card` × 3 (ข้อมูลเอกสาร · `linesTable()` 15 คอลัมน์ + แถวรวม · เอกสารแนบ)
- footer `.dw-footer`: ย้อนกลับ `wizBack()` · ยกเลิก `closeDrawer()` · ถัดไป `#btnNext` (`wizNext()`) / บันทึกแบบร่าง `#btnDraft` (`saveDraft()`) · บันทึกและส่งอนุมัติ `#btnSaveSubmit` (`saveAndSubmit()`)
### P-03 ดู (`renderViewDrawer()` · drawer 920)
- หัว `.doc-ident` · eyebrow · `.dw-title` เลขที่ + `docPill()` · `.dw-sub` ช่วง + REV. · n รายการ · `.dw-actions` ตามสถานะ + พิมพ์/ดาวน์โหลด `genPdf()` + ปิด
- `.drawer-tabs` (`tabBtn()` · `setTab()`): รายละเอียด `renderDetailTab()` · PDF Preview `renderPdfTab()` (`.pdf-frame` srcdoc · `fitPdf()`) · ลายเซ็น / อนุมัติ `renderSignTab()` · ประวัติ `renderHistoryTab()`
- footer `.dw-footer` แก้ไขล่าสุด + ปิด

## §5 Component Inventory
| Component | anchor | states |
|---|---|---|
| combobox | `searchSelectHTML()` / `initSearchSelect()` → `.ss-list` (portal `.menu-fixed`) | default · open · filtered · empty · selected (ปุ่มล้าง) · invalid (`.field.is-invalid`) |
| ตัวเลือกวัน พ.ศ. | `bedateHTML()` → `.bedate` · `.bd-pop` (`bdRender()` `bdPick()` `bdClose()`) | placeholder (`.bd-text.is-ph`) · เลือกแล้ว · วันนี้ (`.bd-day.is-today`) · disabled ก่อน min · Esc ปิดเฉพาะปฏิทิน |
| แถวรายการ | `.cl-row` | ปกติ · `.is-open` · `.is-bad` (แถบแดงซ้าย) · ไอคอนเตือน STOCK ว่าง `.warn-ic` |
| ป้ายอ่านอย่างเดียว | `.pd-ro-row` > `.pd-ro` (`.pd-ro-k` `.pd-ro-v`) | ว่าง = — · มีค่า (จาก master/คำนวณ) |
| ช่องตัวเลข | `numInput()` → `input.num.r type=number min=0` | ว่าง · มีค่า · `.is-bad` (ว่าง/ติดลบ) |
| คน | `.emp-chip` / `.person-inline` / `.emp-av` | วงกลมพื้นดำ + icon user (ไม่มี initials) |
| pill สถานะ | `docPill()` → `.pill` | ร่าง `pill-muted` · รออนุมัติ `pill-warning` · อนุมัติแล้ว `pill-success` · ยกเลิก `pill-muted` |
| ลายเซ็น n/N | `renderSignProgress()` → `.sign-prog` `.sp-bar` `.sp-fill` | ร่าง = — |
| ปุ่ม submit | `busyLabel()` | ปกติ · กำลังบันทึก… (disabled) |
| แผงว่าง | `emptyStateHTML()` · `.sub-empty` | ไม่มีรายการ · ค้นไม่เจอ · ตารางย่อยว่าง |

## §6 Overlay Registry
| Overlay | ขนาด | เปิด | ปิด | z |
|---|---|---|---|---|
| drawer ดู | 920 | `openView()` / route | ปุ่ม X · ปิด · Esc · mousedown ที่ `#drawerBackdrop` | `--z-drawer` |
| drawer สร้าง/แก้ `.wide` | 1290 | `startWizard()` | เหมือนกัน · กรอกค้าง (`S.dw.dirty`) → modal ทิ้งข้อมูล | `--z-drawer` |
| modal ส่งอนุมัติ `.modal.is-lg` | 780 | `openSubmit()` | ยกเลิก · Esc · mousedown backdrop (`modalBackdropClick()` — ไม่ปิดถ้าพิมพ์เหตุผล/ความเห็นค้าง) | `--z-modal` |
| modal ตัดสิน / ไม่ผ่าน / ยกเลิก / ทิ้งข้อมูล | 520 | `openApprove()` `openReject()` `openCancel()` | เหมือนกัน | `--z-modal` |
| row menu `.row-menu` | 180 | `openRowMenu()` | คลิกที่อื่น · scroll | `--z-popover` |
| combobox `.ss-list` · ปฏิทิน `.bd-pop` | — | focus/คลิก | เลือก · คลิกที่อื่น · Esc | `--z-popover` |
| toast `#toast` | — | `showToast()` | หายเอง | `--z-toast` |
| user menu `.user-menu` | — | `toggleUserMenu()` | คลิกที่อื่น | `--z-dropdown` |

## §7 Interaction Spec
- Esc chain: ปฏิทิน (`bdClose()` capture) → combobox (`ssOnKey()`) → modal (`closeModal()`) → drawer (`closeDrawer()`) — e2e S10 ผ่าน
- backdrop: ปิดด้วย `onmousedown` เท่านั้น (#122) — ลากจากในออกนอกไม่ปิด
- แก้ตัวเลข/ข้อความในแถว: `setLine()` แบบ soft (ไม่ rebuild · focus ไม่หลุด · อัปเดต `[data-cls]` · `#lt-{i}` · `#lo-{i}` · `#sumOrder` ทันที)
- เลือก combobox/วันที่ → render ใหม่ (`preserveRenderState()` / `restoreRenderState()` คืน scroll/focus)
- validate: `validateMain()` → แถวแรกที่ไม่ครบกางเอง + toast · บล็อก: ช่องบังคับ · ติดลบ · สินค้าซ้ำ (`err.dupMsg`) · Period จาก > ถึง · เตือน (ช่วงซ้ำ/STOCK ว่าง) ไม่บล็อก
- พิมพ์/ดาวน์โหลด: `genPdf()` → iframe ซ่อน `.pdf-gen` → หน้าต่างพิมพ์ (title = เลขที่)

## §8 State-Driven UI Matrix
| สถานะ | ปุ่มหัว drawer (ใคร) | ⋮ | ลายเซ็น |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ (เจ้าของ) · ยกเลิกเอกสาร (admin) | ดูรายละเอียด · แก้ไข (เจ้าของ) · พิมพ์ · ยกเลิกเอกสาร | — |
| pending | คำปฏิเสธ · คำอนุมัติของขั้น (ผู้พิจารณาขั้นปัจจุบัน `canAct()`) · ยกเลิกเอกสาร (เจ้าของ/admin `canCancel()`) | ดูรายละเอียด · พิมพ์ · ยกเลิกเอกสาร | n/N ส้ม |
| approved | — (ล็อก) · ผู้รับ (เรียน) เห็นแบบอ่านอย่างเดียว | ดูรายละเอียด · พิมพ์ | N/N เขียว |
| cancelled | — | ดูรายละเอียด · พิมพ์ | ค้างที่ขั้นเดิม |
คำตัดสินต่อ role (`DECISION_WORDS` · `wordsOf()`): role-line-manager = ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ · default = อนุมัติ / ไม่อนุมัติ

## §9 Microcopy (verbatim)
### ปุ่ม
สร้างใบแจ้งการผลิต · ส่งออก CSV · รีเซ็ต · เพิ่มรายการ · เสร็จ · ถัดไป · ย้อนกลับ · ยกเลิก · บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ส่งอนุมัติ · แก้ไข · ยกเลิกเอกสาร · ตรวจสอบแล้ว · ไม่ผ่านการตรวจสอบ · อนุมัติ · ไม่อนุมัติ · ดาวน์โหลด PDF · พิมพ์ · ปิด · ทิ้งข้อมูล · กลับไปกรอกต่อ · วันนี้
### toast (ทุก `showToast`)
- ไม่มีการแจ้งเตือนใหม่
- แบบเอกสารนี้ยังไม่เปิดใช้งาน
- แก้ไขได้เฉพาะร่างของตัวเอง
- กรุณากรอกข้อมูลให้ครบถ้วน
- บันทึกร่างแล้ว ·
- ส่งอนุมัติแล้ว ·
- ส่งออก
- สลับเป็น
- แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง
### placeholder
- 0
- ค้นหาเลขที่ / ผู้จัดทำ / ผู้รับ / สินค้า
- ไม่บังคับ
### ข้อความหน้าจอ (สกัดจาก HTML)
Item Code / รายการสินค้า · · อนุมัติแล้ว ล็อกแก้ไข · · เปิดอยู่ · ก.ค. · ก.พ. · ก.ย. · กรกฎาคม · กรอกช่องที่มี * ให้ครบ · กระดาษชำระม้วนเล็ก ตัวอย่าง 3 ชั้น 19 ม. · กระดาษชำระม้วนใหญ่ ตัวอย่าง 1 ชั้น 550 ม. รอยปรุ · กระดาษชำระม้วนใหญ่ ตัวอย่าง 1 ชั้น 600 ม. · กระดาษชำระม้วนใหญ่ ตัวอย่าง 2 ชั้น 275 ม. · กระดาษชำระม้วนใหญ่ ตัวอย่าง 2 ชั้น 300 ม. · กระดาษอเนกประสงค์ ตัวอย่าง · กระดาษอเนกประสงค์ ตัวอย่าง 2 ชั้น · กระดาษเช็ดมือ ตัวอย่าง 250's · กระดาษเช็ดมือ ตัวอย่าง 250's 2 ชั้น · กระดาษเช็ดหน้า ตัวอย่าง 130's · กระดาษเช็ดหน้า ตัวอย่าง 2 ชั้น 1 กก. · กรุณากรอกข้อมูลให้ครบถ้วน · กันยายน · กำลังเปิดหน้าต่างพิมพ์ · · กิตติ ลองใช้ · กุมภาพันธ์ · ขั้นทดสอบ · ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ · ข้อมูลหลักใบแจ้งผลิต · ข้าม · คุณไม่มีสิทธิ์ทำรายการนี้ · ค้นหา... · ค้นหาผู้รับใบแจ้ง · ค้นหารหัสหรือชื่อสินค้า · ค้นหาเลขที่ / ผู้จัดทำ / ผู้รับ / สินค้า · จาก · จำนวนต้องไม่ติดลบ · ชนิดไฟล์ไม่รองรับ · ชื่อฟังก์ชัน · ช่วงความต้องการ · ดาวน์โหลด PDF · ต.ค. · ตรวจสอบและยืนยัน · ตรวจสอบแล้ว · ตัดสระบน-วรรณยุกต์-สระล่าง · ตุลาคม · ต้อง · ถึง · ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · ทุกสถานะ · ทุกหน่วยงาน · ทุกเดือนเริ่ม · ธ.ค. · ธันวาคม · นภา ตัวอย่างดี · บริษัทตัวอย่าง · บันทึกผิด · บันทึกร่างแล้ว · · ปกรณ์ ทดลอง · ประวัติ · ประเสริฐ บริหารงาน · ปิด · ผู้จัดการคลังสินค้า · ผู้จัดการทั่วไป · ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · ผู้จัดการวางแผนการผลิต · ผู้จัดทำ · ผู้ตรวจสอบ · ผู้ส่ง · ผู้อนุมัติ · ฝ่ายคลังสินค้า · ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · ฝ่ายวางแผนการผลิต · พ.ค. · พ.ย. · พฤ · พฤศจิกายน · พฤษภาคม · พิมพ์ · ม.ค. · มกราคม · มิ.ย. · มิถุนายน · มี.ค. · มีนาคม · ยกเลิก · ยกเลิกเอกสาร · ยกเลิกเอกสาร? · ยกเลิกเอกสารแล้ว · · ยกเลิกแผนการผลิตช่วงนี้ · ยอด STOCK ไม่เป็นปัจจุบัน · ยอด STOCK ไม่เป็นปัจจุบัน — อัปเดตยอด ณ 01/11 ก่อนส่งใหม่ · ยอดความต้องการไม่สอดคล้องกับยอดขาย · ยอดสั่งซื้อจาก · ยังไม่มีข้อมูล · ยังไม่มีใบแจ้งการผลิตสินค้า · ยังไม่ส่ง · ย้อนกลับ · รอขั้นก่อนหน้า · รอผล · รอพิจารณา · รออนุมัติ · ระบบ · รายการ · รายการ จาก · รายการสินค้า · รายการสินค้าไม่ครบ · รายละเอียด · ร่าง · ลบไฟล์ · ลองปรับคำค้นหรือล้างตัวกรอง · ลายเซ็น / อนุมัติ · ลำดับการอนุมัติ · ล้างตัวกรอง · วรรณา สมมุติ · วันที่ ........./........./......... · วันที่จัดทำ · ศิริ ดูแลระบบ · ส.ค. · สถานะเอกสาร · สมชาย ทดสอบงาน · สมศักดิ์ ผู้รับตัวอย่าง · สร้าง PDF · สร้างเอกสาร · สร้างเอกสารใหม่ · สร้างโดย · สร้างใบแจ้งการผลิต · สร้างใบแจ้งความต้องการผลิต 3 เดือน แล้วส่งตรวจสอบและอนุมัติ · สลับเป็น · สำนักผู้จัดการ · สิงหาคม · สินค้า · สินค้านี้มีในใบแล้ว · สุดา สาธิต · ส่งกลับแก้ไขแล้ว · · ส่งต่อขั้นถัดไป · ส่งต่อขั้นถัดไปแล้ว · · ส่งอนุมัติ · ส่งอนุมัติแล้ว · · ส่งออก · ส่งแล้วแก้ไขไม่ได้ — ถ้าผู้พิจารณาส่งกลับ เอกสารจะกลับเป็นร่างเลขเดิม · ส่งในระบบ · หัวหน้าแผนกผลิตภัณฑ์ · อนุมัติ · อนุมัติแล้ว · อนุมัติแล้ว แจ้ง · อนุมัติใบแจ้งการผลิตนี้ · อา · เจ้าหน้าที่ควบคุมเอกสาร · เจ้าหน้าที่วางแผนการผลิต · เจ้าหน้าที่วางแผนผลิตภัณฑ์ · เจ้าหน้าที่ส่งเสริมการค้า · เดือน · เดือน 1 · เดือนถัดไป · เดือนที่ 1 · เดือนที่ 2 · เดือนที่ 3 · เดือนเริ่มต้องไม่หลังเดือนสิ้นสุด · เด้งกลับบน · เพิ่มเติม · เม.ย. · เมษายน · เรียน · เรื่อง · เลขที่ · เลขที่เอกสาร · เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ · · เลือกประเทศ · เลือกผู้พิจารณา · เลือกผู้รับ ช่วงความต้องการ 3 เดือน แล้วใส่สินค้าทีละรายการ — ยอดเฉลี่ย Total และยอดสั่งซื้อระบบคำนวณให้ · เลือกวันที่ · เลือกเดือนเริ่มของ Period · เหตุผลที่ยกเลิก · เอกสาร · เอกสารแนบ · แก้ไขร่าง · แก้ไขล่าสุด · แก้ไขเอกสาร · แก้ไขได้เฉพาะร่างของตัวเอง · แจ้งผู้จัดทำว่าต้องแก้อะไร · แนบไฟล์เพิ่ม · แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · แบบเอกสารนี้ยังไม่เปิดใช้งาน · และ · ใบแจ้งการผลิตสินค้า · ไม่ผ่านการตรวจสอบ · ไม่พบรายการ · ไม่พบรายการที่ค้นหา · ไม่ยกเลิก · ไม่อนุมัติ · — คุณเป็นผู้พิจารณาเอกสารนี้

## §10 Data Binding & BACKEND anchors
| mock / hook ใน HTML | ระบบจริง | FRD |
|---|---|---|
| `RECS` · `mkRec()` · `persist()` | API-01..04 | 03 FN-01/02/09 |
| `MOCK_DOA_RESOLVED` · `resolveDoa()` (DOA-ENGINE-HOOK) | API-05/06 `GET /doa/resolve` | FN-03 |
| `confirmSubmit()` · `confirmApprove()` · `confirmReason()` | API-06/07/08 | FN-03..06 |
| `docPrintData()` · `tplRender()` · `tplSignRows()` · `DOC_TPL` | API-09 server render | FN-07 |
| `DOC.active` | F-DOCCFG status | FN-02 |
| ENG-DOC-NUM (comment ใน `persist()`) · ENG-NOTIFY (pdr_cancelled · pdr_issued_to_addressee ใน `confirmApprove()`) | engine | FN-02 · FN-08 |
| `EMP` · `PRODUCTS` (avg = mock ยอดขายจริงเฉลี่ย) · `CFG` | Employee · Product + Sales history (API-12) · ProductionNoticeConfig (อ่าน) | 04 snapshot · FN-10 |
| `lineTotal()` · `lineOrder()` · `subjectOf()` · `nextRev()` | คำนวณฝั่ง server | FN-01 |
| `exportCSV()` | API-10 | FN-09 |

## §11 Traceability + Drift Log
| Brief | FRD | HTML anchor |
|---|---|---|
| §4 P-01 | 01_UI P-01 · API-01/10 | `renderPage()` |
| §4 P-02 | 01_UI P-02 · API-03/04/11/12 | `renderWizard()` |
| §4 P-03 | 01_UI P-03 · API-02/05..09 | `renderViewDrawer()` |
| §6 modal | M-01..05 | `renderModal()` |
| §8 | 05 §5.2/§5.3 | `canSee()` `canAct()` `canCancel()` |
### ⚠️ Drift Log
| รายการ | ชนิด | หมายเหตุ |
|---|---|---|
| `window.__QA__` · `switchPersona()` · `S.sim` · `commitRejected()` | HTML-only (prototype) | ลบได้ในระบบจริง |
| สถานะ `rejected` | FRD-only? ไม่ใช่ | ไม่มีทั้งสองฝั่ง — ไม่อนุมัติ = draft (LD-02) |
| ไม่มี business drift | — | — |

## §12 Diff จากเวอร์ชันก่อน
— ไม่มีใน HTML นี้ (เวอร์ชันแรก)

## §13 💡 ข้อเสนอ (ไม่ใช่ AS-BUILT)
- นำเข้าความต้องการจาก Excel (Phase 2) · ดึง STOCK จาก Inventory 4.0 (OQ-05)
- ถ้าลูกค้าเลือกคิดยอดสั่งซื้อจาก Total (OQ-08) แก้เฉพาะ `lineOrder()` + FN-01
