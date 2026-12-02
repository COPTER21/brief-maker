# UI BRIEF — F-TMP-010 Stock FG & Supply (AS-BUILT)

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| HTML | `feature.html` (html-generator-v9.4 · archetype **Q-form** · `<meta name="cube-archetype">` · `window.__QA__`) |
| FRD | FRD_F-TMP-010_Pack v1.0 (01_UI P-01..P-03 · 02_API API-01..12 · 05_RULES) |
| มติ | DECISIONS.lock 20 ข้อ (AI-DEFAULT 12 · VALID 8) |
| ด่าน HTML | audit.sh FAIL 0 · self_audit PASS · e2e_standard 21/21 |
| สถานะ drift | ไม่มี business drift — prototype-only ลง §11 Drift Log |
| วันที่ | 2026-10-11 |

## §1 Design Tokens AS-BUILT
CI CUBE Warm Light (BASE-KIT v6.4 · ห้ามแก้) · font Satoshi + Noto Sans Thai · ไอคอน Lucide (multi-CDN loader `loadLucide()`)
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
| `.menu-fixed` | var(--z-popover) |
| `.ss-list.menu-fixed` | var(--z-popover) |
| `.row-menu` | var(--z-popover) |
| `.bd-pop` | var(--z-popover) |
| `.modal-backdrop` | var(--z-modal) |
| `.drawer` | var(--z-drawer) |
| `#drawer` | var(--z-drawer) |
| `.ss-list` | var(--z-backdrop) |
| `.drawer-backdrop` | var(--z-backdrop) |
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
| `#/sfg` | P-01 รายการ | `applyRoute()` → ปิด drawer |
| `#/sfg/create` | P-02 สร้าง | `startWizard()` |
| `#/sfg/edit/:id` | P-02 แก้ร่าง (เฉพาะร่างของตัวเอง) | `startWizard(id)` |
| `#/sfg/view` · `#/sfg/view/:id` | P-03 ดู (ไม่มีสิทธิ์ = ไม่เปิด drawer) | `showDrawer()` · `canSee()` |
refresh-safe: `window.addEventListener('hashchange', …)` → `applyRoute()` · เปิดจาก code ใช้ `go()` → `navigate()`

## §3 Layout Shell
- `.sidebar` 232px (`--sidebar-w`) ดำ · โมดูล PRO › "Stock FG & Supply" active + `#sbBadge` = จำนวนรอฉันพิจารณา
- `.shell-bar` 52px (`--shell-h`) · breadcrumb Core › PRO › Stock FG & Supply · กระดิ่ง `#notifBtn` · user chip (`#ucName` `#ucRole` + `#ucAv`) → `#userMenu` สลับผู้ใช้ (prototype-only)
- เนื้อหา `#page-content` · overlay host `#overlay-root` · `#drawer` + `#drawerBackdrop` · `#modalBackdrop` > `#modal` · `#toast`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
- `.ph` → `.ph-title` + `.ph-en` · `.ph-sub` + `.ph-badge` (N รายงาน · เปิดอยู่ n) · `.ph-actions`: `exportCSV()` · `#btnCreate` → `startWizard()`
- `.list-card` → `.filter-bar`: `#fq` (`onQ()`) · `searchSelectHTML('fst')` `flow` (`initSelects()`) · รีเซ็ต `resetFilters()`
- ตาราง `.table` คอลัมน์ เลขที่ (`.code-strong`) · Update · เดือน Requirement · ผู้จัดทำ (`personInline()`) · รายการสินค้า · น้ำตาลกระสอบ · Cover ต่ำกว่าเกณฑ์ (จำนวน · `lowCount()`) · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · ⋮ (`openRowMenu()` → `.row-menu`) · sort `sortTh()` / `sortBy()` · แถวคลิก `rowClick()` → `openView()`
- `pager()` → `.pg-size` (select `setSize()`) · `.pg-info` · `.pagination` (`goPage()`)
### P-02 สร้าง/แก้ (`renderWizard()` · drawer `.wide`)
- หัว: eyebrow สร้างเอกสารใหม่/แก้ไขเอกสาร · `stepper()` 3 ขั้น (`STEPH`) · ขั้นที่ผ่านคลิกย้อน `goStep()`
- ขั้น 1 `wizMain()` → `.wz-split`: ซ้าย `.wz-card` ① REV · Update: REV (อ่านอย่างเดียว `.input.is-readonly`) · Update `bedateHTML('updatedOn')` (`#fUpd` · `bdUpd()`) · เดือน Requirement (อ่านอย่างเดียว) · จาก (ผู้จัดทำ อ่านอย่างเดียว) · ② รายการสินค้า/วัสดุ `.cl-tbl` (`lineRows()`) แถว `.cl-row` คลิก `toggleLine()` → แถวแก้ไข `.cl-edit` > `.cl-form` (`lineEditor()`: combobox สินค้า · ป้ายอ่านอย่างเดียว `.pd-ro` CTR/Sub-CTR/Type/Pack Size · `numInput()` Requirement 3 เดือน · Stock WH 01 · WPP / RP · QTY · ปุ่มขยาย AVG.Sale/Status/วันส่งมอบ `toggleMore()` · `bdDelv()` · `presetChips()`) · เพิ่ม `addLine()` · ลบ `removeLine()` · ③ วัตถุดิบน้ำตาล `sugarRows()` แถวคลิก `toggleSugar()` → `sugarEditor()` (combobox น้ำตาล · Stock · จำนวนรอเรียกเข้า · แผนผลิต 1-6 / 8-13) · เพิ่ม `addSugar()` · ลบ `removeSugar()` · ขวา `sumCard()` → `.wz-sum` (จำนวนรายการ `#sumN` · Cover ต่ำกว่าเกณฑ์ `#sumLow` · สายอนุมัติ `.wz-chain`)
- ขั้น 2 `wizAttach()` → `.upload-zone` + `#sfgFile` (`pickFiles()` · `gateFiles()`) · `removeFile()`
- ขั้น 3 `wizReview()` → `.review-card` × 3 (ข้อมูลเอกสาร · `linesTable()` + ตารางแผนน้ำตาล · เอกสารแนบ)
- footer `.dw-footer`: ย้อนกลับ `wizBack()` · ยกเลิก `closeDrawer()` · ถัดไป `#btnNext` (`wizNext()`) / บันทึกแบบร่าง `#btnDraft` (`saveDraft()`) · บันทึกและส่งอนุมัติ `#btnSaveSubmit` (`saveAndSubmit()`)
### P-03 ดู (`renderViewDrawer()` · drawer 920)
- หัว `.doc-ident` · eyebrow · `.dw-title` เลขที่ + `docPill()` · `.dw-sub` Update · จำนวนรายการ · `.dw-actions` ตามสถานะ + พิมพ์/ดาวน์โหลด `genPdf()` + ปิด
- `.drawer-tabs` (`tabBtn()` · `setTab()`): รายละเอียด `renderDetailTab()` (`linesTable()` + ปุ่มสลับคอลัมน์ซ่อน `toggleExtra()` + ตัวอธิบาย Cover `legend()` + ตารางแผนน้ำตาล) · PDF Preview `renderPdfTab()` (`.pdf-frame` srcdoc · `fitPdf()`) · ลายเซ็น / อนุมัติ `renderSignTab()` · ประวัติ `renderHistoryTab()`
- footer `.dw-footer` แก้ไขล่าสุด + ปิด

## §5 Component Inventory
| Component | anchor | states |
|---|---|---|
| combobox | `searchSelectHTML()` / `initSearchSelect()` → `.ss-list` (portal `.menu-fixed`) | default · open · filtered · empty · selected (ปุ่มล้าง) · invalid (`.is-invalid`) |
| ตัวเลือกวัน | `bedateHTML()` → `.bedate` · `.bd-pop` (`bdRender()` `bdPick()` `bdClose()`) | placeholder · เลือกแล้ว · วันนี้ · Esc ปิดเฉพาะปฏิทิน |
| แถวรายการ | `.cl-row` | ปกติ · `.is-open` · `.is-bad` (แถบแดงซ้าย) · `.is-low-row` (Cover ต่ำกว่าเกณฑ์ไฮไลต์ในตาราง) |
| ป้ายอ่านอย่างเดียว | `.pd-ro` | ว่าง = — · มีค่า (จาก master) |
| ช่องตัวเลข | `numInput()` → `input.num.r type=number min=0` | ว่าง (≠ 0) · มีค่า · `.is-bad` (ติดลบ) |
| สัญลักษณ์ Cover | `coverIcon()` → `.cv-ic.is-low` `.cv-ic.is-mid` `.cv-ic.is-ok` ใน `.cv-cell` · ตัวอธิบาย `.dif-legend` + `.cv-lv` | ต่ำกว่าเกณฑ์ (แดง) · ใกล้เกณฑ์ (ส้ม) · เพียงพอ (เขียว) ตาม config · มีตัวเลขและคำ Repeat Order กำกับเสมอ |
| คน | `.emp-chip` / `.person-inline` / `.emp-av` | วงกลมพื้นดำ + icon user |
| pill สถานะ | `docPill()` → `.pill` | ร่าง `pill-muted` · รออนุมัติ `pill-warning` · อนุมัติแล้ว `pill-success` · ยกเลิก `pill-muted` |
| ลายเซ็น n/N | `renderSignProgress()` → `.sign-prog` `.sp-bar` `.sp-fill` | ร่าง = — |
| ปุ่ม submit | `busyLabel()` | ปกติ · กำลังบันทึก… (disabled) |
| แผงว่าง | `emptyStateHTML()` · `.sub-empty` | ไม่มีรายการ · ค้นไม่เจอ · ตารางย่อยว่าง |

## §6 Overlay Registry
| Overlay | ขนาด | เปิด | ปิด | z |
|---|---|---|---|---|
| drawer ดู | 920 | `openView()` / route | ปุ่ม X · ปิด · Esc · mousedown ที่ `#drawerBackdrop` | `--z-drawer` |
| drawer สร้าง/แก้ `.wide` | กว้าง | `startWizard()` | เหมือนกัน · กรอกค้าง (`S.dw.dirty`) → modal ทิ้งข้อมูล | `--z-drawer` |
| modal ส่งอนุมัติ `.modal.is-lg` | ใหญ่ | `openSubmit()` | ยกเลิก · Esc · mousedown backdrop (`modalBackdropClick()`) | `--z-modal` |
| modal ตัดสิน / ไม่ผ่าน / ยกเลิก / ทิ้งข้อมูล | กลาง | `openApprove()` `openReject()` `openCancel()` | เหมือนกัน | `--z-modal` |
| row menu `.row-menu` | เล็ก | `openRowMenu()` | คลิกที่อื่น · scroll | `--z-popover` |
| combobox `.ss-list` · ปฏิทิน `.bd-pop` | — | focus/คลิก | เลือก · คลิกที่อื่น · Esc | `--z-popover` |
| toast `#toast` | — | `showToast()` | หายเอง | `--z-toast` |
| user menu `.user-menu` | — | `toggleUserMenu()` | คลิกที่อื่น | `--z-dropdown` |

## §7 Interaction Spec
- Esc chain: ปฏิทิน (`bdClose()` capture) → combobox (`ssOnKey()`) → modal (`closeModal()`) → drawer (`closeDrawer()`)
- backdrop: ปิดด้วย `onmousedown` เท่านั้น — ลากจากในออกนอกไม่ปิด
- แก้ตัวเลขในแถว: `setLine()` แบบ soft (ไม่ rebuild · focus ไม่หลุด) · Total Req. · Stock Total · Cover · Repeat Order อัปเดตทันที (`lineCalc()` · `coverCalc()` · `sugarCalc()`)
- เลือก combobox/วันที่ → render ใหม่ (`preserveRenderState()` / `restoreRenderState()` คืน scroll/focus)
- validate: `validateMain()` → แถวแรกที่ไม่ครบกางเอง + toast · บล็อก: ช่องบังคับ · ติดลบ · Item Code + Pack Size ซ้ำ · น้ำตาลซ้ำ · เตือน (Cover ต่ำกว่าเกณฑ์/น้ำตาลคงเหลือติดลบ) ไม่บล็อก
- พิมพ์/ดาวน์โหลด: `genPdf()` → iframe ซ่อน `.pdf-gen` → หน้าต่างพิมพ์ (title = เลขที่)

## §8 State-Driven UI Matrix
| สถานะ | ปุ่มหัว drawer (ใคร) | ⋮ | ลายเซ็น |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ (เจ้าของ) · ยกเลิกเอกสาร (admin) | ดูรายละเอียด · แก้ไข (เจ้าของ) · พิมพ์ · ยกเลิกเอกสาร | — |
| pending | คำปฏิเสธ · คำอนุมัติของขั้น (ผู้พิจารณาขั้นปัจจุบัน `canAct()`) · ยกเลิกเอกสาร (เจ้าของ/admin `canCancel()`) | ดูรายละเอียด · พิมพ์ · ยกเลิกเอกสาร | n/N ส้ม |
| approved | — (ล็อก) | ดูรายละเอียด · พิมพ์ | N/N เขียว |
| cancelled | — | ดูรายละเอียด · พิมพ์ | ค้างที่ขั้นเดิม |
คำตัดสินต่อ role (`wordsOf()`): role-line-manager = ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ · default = อนุมัติ / ไม่อนุมัติ

## §9 Microcopy (verbatim)
### ปุ่ม
กลับไปกรอกต่อ · ดาวน์โหลด PDF · ถัดไป · ทิ้งข้อมูล · บันทึกแบบร่าง · ปิด · พิมพ์ · ยกเลิก · ยกเลิกเอกสาร · ย้อนกลับ · รีเซ็ต · วันนี้ · สร้างรายงาน · ส่งอนุมัติ · ส่งออก CSV · เพิ่มน้ำตาลกระสอบ · เพิ่มรายการ · เสร็จ · แก้ไข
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
- ค้นหาเลขที่ / ผู้จัดทำ / รหัสสินค้า
- เช่น เตรียมเปิด PO
- ไม่บังคับ
### ข้อความหน้าจอ (สกัดจาก HTML)
(กระสอบ) · (ขั้น · 1 กก. X 20 ถุง · 400 กรัม x 18 ถุง · 5 กรัม x 100 ซอง x 20 กล่อง · 500 กรัม x 18 ถุง · Cover (เดือน) · Requirement ไม่เป็นปัจจุบัน · Stock WH 01 (กระสอบ) · [Lucide] All CDNs failed. Icons จะไม่แสดง but UI ยังใช้งานได้ · ]); if (canCancel(r)) items.push(['x-circle', 'ยกเลิกเอกสาร', · ], ['printer', 'พิมพ์', · ]]; if (isOwner(r) && r.status === 'draft') items.splice(1, 0, ['pencil', 'แก้ไข', · showToast('ไม่มีการแจ้งเตือนใหม่','info') · · ตรวจสอบแล้ว ล็อกแก้ไข · · เปิดอยู่ · ก.ค. · ก.พ. · ก.ย. · กก. · กก./กระสอบ · กรกฎาคม · กรอกช่องที่มี * ให้ครบ · กรุณากรอกข้อมูลให้ครบถ้วน · กล่องน้ำตาลซอง ตัวอย่าง 5 กรัม · กันยายน · กำลังเปิดหน้าต่างพิมพ์ · · กิตติ ลองใช้ · กุมภาพันธ์ · ขั้นทดสอบ · ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ · ข้อมูลรายงาน · ข้าม · คงเหลือหลังแผน · คลิกเพื่อแนบไฟล์ (เลือกได้หลายไฟล์) · คุณไม่มีสิทธิ์ทำรายการนี้ · ค่าเริ่มต้นจากสายอนุมัติ (DOA กลาง) และผังองค์กร · ค้นหา... · ค้นหารหัสหรือชื่อสินค้า · ค้นหาเลขที่ / ผู้จัดทำ / รหัสสินค้า · จาก · จาก (ผู้จัดทำ) · จำนวนต้องไม่ติดลบ · ชนิดไฟล์ไม่รองรับ · ชื่อฟังก์ชัน · ซ่อน · ซ้ำในรายงานเดียวกัน · ดาวน์โหลด PDF · ต.ค. · ตรวจสอบรายงานแล้ว — ล็อกแก้ไข · ตรวจสอบและยืนยัน · ตรวจสอบแล้ว · ตรวจสอบแล้ว · · ตัดสระบน-วรรณยุกต์-สระล่าง · ตาราง · ตุลาคม · ต้อง · ถึง · ถุงน้ำตาลทรายแดง ตัวอย่าง · ถุงน้ำตาลทรายแดง ตัวอย่าง 1 กก. X 20 ถุง · ถุงน้ำตาลออร์แกนิค ตัวอย่าง · ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · ทุกรายงาน (ต้องสั่ง/ไม่ต้องสั่ง) · ทุกสถานะ · ธ.ค. · ธันวาคม · นภา ตัวอย่างดี · น้ำตาล · น้ำตาลกรวด ตัวอย่าง · น้ำตาลกรวด ตัวอย่าง 50 กก. · น้ำตาลกระสอบ · น้ำตาลคาราเมล ตัวอย่าง · น้ำตาลซอง ตัวอย่าง 5 กรัม · น้ำตาลทรายแดง ตัวอย่าง · น้ำตาลทรายแดง ตัวอย่าง 1 กก. X 20 ถุง · น้ำตาลทรายแดง ตัวอย่าง 40 กก. · น้ำตาลนี้มีในรายงานแล้ว · น้ำตาลรวม (กระสอบ) · น้ำตาลออร์แกนิค ตัวอย่าง · น้ำตาลออร์แกนิค ตัวอย่าง 50 กก. · บริษัทตัวอย่าง · บันทึกผิด · บันทึกร่างแล้ว · · ปกรณ์ ทดลอง · ประวัติ · ประวัติ (append-only) · ประเสริฐ บริหารงาน · ปิด · ผู้จัดการทั่วไป · ผู้จัดการฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · ผู้จัดการวางแผนการผลิต · ผู้จัดทำ · ผู้ตรวจสอบ · ผู้ส่ง · ฝ่ายผลิตภัณฑ์ และส่งเสริมการค้า · ฝ่ายวางแผนการผลิต · พ.ค. · พ.ย. · พฤ · พฤศจิกายน · พฤษภาคม · พิมพ์ · ม.ค. · มกราคม · มิ.ย. · มิถุนายน · มี.ค. · มีนาคม · มีรายการต้องสั่ง · ยกเลิก · ยกเลิกรอบรายงานนี้ · ยกเลิกเอกสาร · ยกเลิกเอกสาร? · ยกเลิกเอกสารแล้ว · · ยอด Stock WPP / RP ไม่ตรงกับรายงานคลัง — ตรวจสอบก่อนส่งใหม่ · ยอดยกมา · ยอดสต็อกไม่ตรงกับรายงานคลัง · ยังไม่มีข้อมูล · ยังไม่มีรายการสินค้า · ยังไม่มีรายงาน Stock FG & Supply · ยังไม่ส่ง · ยืนยันรายงานนี้ · ย้อนกลับ · รอขั้นก่อนหน้า · รอผล · รอพิจารณา · รออนุมัติ · รายการ · รายการ จาก · รายการสินค้า/วัสดุไม่ครบ · รายงานสต็อกคลัง WH 01.xlsx · รายละเอียด · ร่าง · ลบรายการ · ลบไฟล์ · ลองปรับคำค้นหรือล้างตัวกรอง · ลายเซ็น / อนุมัติ · ลำดับการอนุมัติ · ล้างตัวกรอง · วรรณา สมมุติ · วันที่ ........./........./......... · ศิริ ดูแลระบบ · ส.ค. · สถานะเอกสาร · สมชาย ทดสอบงาน · สมศักดิ์ ผู้รับตัวอย่าง · สร้าง PDF · สร้างรายงาน · สร้างรายงานสต็อกเทียบความต้องการ แล้วส่งตรวจสอบ · สร้างเอกสาร · สร้างเอกสารใหม่ · สร้างโดย · สลับเป็น · สั่งซื้อ · สั่งผลิต · สำนักผู้จัดการ · สิงหาคม · สินค้า · สินค้า/วัสดุ · สินค้านี้มีในรายงานแล้ว · ส่งกลับแก้ไขแล้ว · · ส่งต่อขั้นถัดไป · ส่งต่อขั้นถัดไปแล้ว · · ส่งอนุมัติ · ส่งอนุมัติแล้ว · · ส่งออก · ส่งแล้วแก้ไขไม่ได้ — ถ้าผู้พิจารณาส่งกลับ เอกสารจะกลับเป็นร่างเลขเดิม · ส่งในระบบ · หน่วยงาน · หัวหน้าแผนกผลิตภัณฑ์ · หีบน้ำตาลคาราเมล ตัวอย่าง · หีบน้ำตาลซอง ตัวอย่าง 5 กรัม · หีบน้ำตาลทรายแดง ตัวอย่าง · หีบน้ำตาลทรายแดง ตัวอย่าง 1 กก. X 20 ถุง · อนุมัติ · อนุมัติแล้ว · ออกรายงานฉบับใหม่แทนแล้ว · ออกรายงานฉบับใหม่แทนแล้ว — ใช้ SFG-2569-0005 · อา · เจ้าหน้าที่ควบคุมเอกสาร · เจ้าหน้าที่วางแผนการผลิต · เจ้าหน้าที่วางแผนผลิตภัณฑ์ · เจ้าหน้าที่ส่งเสริมการค้า · เช่น รายงานสต็อกคลัง WH 01 หรือรายงาน WPP / RP ที่ใช้ประกอบ · เช่น เตรียมเปิด PO · เดือน Requirement · เดือนถัดไป · เด้งกลับบน · เพิ่มเติม · เม.ย. · เมษายน · เลขที่ · เลขที่เอกสาร · เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ · · เลือกน้ำตาลกระสอบ · เลือกประเทศ · เลือกผู้พิจารณา · เลือกวันที่ · เหตุผลที่ยกเลิก · เอกสาร · เอกสารแนบ · แก้ไขร่าง · แก้ไขล่าสุด · แก้ไขเอกสาร · แก้ไขได้เฉพาะร่างของตัวเอง · แจ้งผู้จัดทำว่าต้องแก้อะไร · แนบเอกสารประกอบ (ถ้ามี) · แนบไฟล์เพิ่ม · แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · แบบเอกสารนี้ยังไม่เปิดใช้งาน · แผนผลิต · แสดง · ไม่ผ่านการตรวจสอบ · ไม่พบรายการ · ไม่พบรายการที่ค้นหา · ไม่มีรายการต้องสั่ง · ไม่ยกเลิก · ไม่อนุมัติ · — คุณเป็นผู้พิจารณาเอกสารนี้

## §10 Data Binding & BACKEND anchors
| mock / hook ใน HTML | ระบบจริง | FRD |
|---|---|---|
| `RECS` · `mkRec()` · `persist()` | API-01..04 | 03 FN-01/02/09 |
| `MOCK_DOA_RESOLVED` · `resolveDoa()` (DOA-ENGINE-HOOK) | API-05/06 `GET /doa/resolve` | FN-03 |
| `confirmSubmit()` · `confirmApprove()` · `confirmReason()` | API-06/07/08 | FN-03..06 |
| `docPrintData()` · `tplRender()` · `tplSignRows()` | API-09 server render | FN-07 |
| ENG-DOC-NUM (comment ใน `persist()`) · ENG-NOTIFY (sfg_cancelled ใน `confirmReason()`) | engine | FN-02 · FN-08 |
| `EMP` · `PRODUCTS` · `SACKS` · `CFG` | Employee · Product · StockSupplyConfig (API-12) | 04 snapshot · FN-10 |
| `lineCalc()` · `coverCalc()` · `sugarCalc()` | คำนวณฝั่ง server | FN-01 |
| `exportCSV()` | API-10 | FN-09 |

## §11 Traceability + Drift Log
| Brief | FRD | HTML anchor |
|---|---|---|
| §4 P-01 | 01_UI P-01 · API-01/10/12 | `renderPage()` |
| §4 P-02 | 01_UI P-02 · API-03/04/11/12 | `renderWizard()` |
| §4 P-03 | 01_UI P-03 · API-02/05..09 | `renderViewDrawer()` |
| §6 modal | M-01..05 | `renderModal()` |
| §8 | 05 §5.2/§5.3 | `canSee()` `canAct()` `canCancel()` |
### ⚠️ Drift Log
| รายการ | ชนิด | หมายเหตุ |
|---|---|---|
| `window.__QA__` · `switchPersona()` · `commitRejected()` | HTML-only (prototype) | ลบได้ในระบบจริง |
| สถานะ `rejected` | ไม่มีทั้งสองฝั่ง | ไม่ผ่านการตรวจสอบ = draft (DEC-09) |
| ไม่มี business drift | — | — |

## §12 Diff จากเวอร์ชันก่อน
— ไม่มีใน HTML นี้ (เวอร์ชันแรก)

## §13 💡 ข้อเสนอ (ไม่ใช่ AS-BUILT)
- นำเข้าสต็อก/ความต้องการ/AVG.Sale จาก Excel/CSV หรือ Inventory (OQ-05) · เสนอ Requirement แถววัสดุจาก BOM · ออกใบสั่งผลิต/ใบขอซื้อจากรายการ "สั่งผลิต/สั่งซื้อ"
- ถ้าลูกค้าต้องการพิมพ์แนวนอนตามต้นฉบับ (OQ-08) แก้ที่ print_config + FN-07
