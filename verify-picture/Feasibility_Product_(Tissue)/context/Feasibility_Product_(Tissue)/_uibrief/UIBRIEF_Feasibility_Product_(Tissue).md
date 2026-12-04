# UI BRIEF — F-TMP-005 Feasibility Product (Tissue) (AS-BUILT)

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| HTML | `feature.html` (html-generator-v9.4 · archetype **Q-form** · `<meta name="cube-archetype">` · `window.__QA__`) |
| FRD | FRD_F-TMP-005_Pack v1.0 (01_UI P-01..P-03 · 02_API API-01..12 · 05_RULES) |
| มติ | DECISIONS.lock 26 ข้อ (AI-DEFAULT 12 · VALID 14) |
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
| `#/fpt` | P-01 รายการ | `applyRoute()` → ปิด drawer |
| `#/fpt/create` | P-02 สร้าง | `startWizard()` |
| `#/fpt/edit/:id` | P-02 แก้ร่าง (เฉพาะร่างของตัวเอง) | `startWizard(id)` |
| `#/fpt/view` · `#/fpt/view/:id` | P-03 ดู (ไม่มีสิทธิ์ = ไม่เปิด drawer) | `showDrawer()` · `canSee()` |
refresh-safe: `window.addEventListener('hashchange', …)` → `applyRoute()` · เปิดจาก code ใช้ `go()` → `navigate()`

## §3 Layout Shell
- `.sidebar` 232px (`--sidebar-w`) ดำ · โมดูล Sales › "Feasibility Product" active + `#sbBadge` = จำนวนรอฉันพิจารณา
- `.shell-bar` 52px (`--shell-h`) · breadcrumb Core › Sales › Feasibility Product (Tissue) · กระดิ่ง `#notifBtn` · user chip (`#ucName` `#ucRole` + `#ucAv` วงกลมรูปคน) → `#userMenu` สลับผู้ใช้ (prototype-only)
- เนื้อหา `#page-content` · overlay host `#overlay-root` · `#drawer` + `#drawerBackdrop` · `#modalBackdrop` > `#modal` · `#toast`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
- `.ph` → `.ph-title` + `.ph-en` · `.ph-sub` + `.ph-badge` (N รายการ · เปิดอยู่ n) + `.ph-badge.is-hot` (รอฉันพิจารณา — ซ่อนเมื่อ 0) · `.ph-actions`: `exportCSV()` · `#btnCreate` → `startWizard()`
- `.list-card` → `.filter-bar`: `#fq` (`onQ()`) · `searchSelectHTML('fst')` `fyear` `fdept` (`initSelects()`) · รีเซ็ต `resetFilters()`
- ตาราง `.table` คอลัมน์ เลขที่ (`.code-strong`) · ปีราคา (+ มีผล) · ผู้นำเสนอ (`personInline()`) · สินค้า · ช่องทางออนไลน์ (`nCh()`) · Margin ติดลบ (`negCount()` → `.neg-badge`) · วันที่จัดทำ · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · ⋮ (`openRowMenu()` → `.row-menu`) · sort `sortTh()` / `sortBy()` · แถวคลิก `rowClick()` → `openView()`
- `pager()` → `.pg-size` (select 10/25/50 `setSize()`) · `.pg-info` · `.pagination` (`goPage()`)
### P-02 สร้าง/แก้ (`renderWizard()` · drawer `.wide`)
- หัว: eyebrow สร้างเอกสารใหม่/แก้ไขเอกสาร · `stepper()` 3 ขั้น (`STEPS`) · ขั้นที่ผ่านคลิกย้อน `goStep()`
- ขั้น 1 `wizMain()` → `.wz-split`: ซ้าย `.wz-card` ① ปีราคา · วันมีผล: ปีราคา `name="priceYear"` (`setHead()`) · ผู้นำเสนอ (อ่านอย่างเดียว `.input.is-readonly`) · วันมีผลปัจจุบัน `bedateHTML('effCur')` → `bdEffCur()` · วันมีผลใหม่ `bedateHTML('effNew')` → `bdEffNew()` · คำนวณลิขสิทธิ์ ปี `name="licYear"` / วันที่ `bedateHTML('licDate')` → `bdLic()`
- ② สินค้า `.cl-tbl` (`lineRows()`) แถว `.cl-row` คลิก `toggleLine()` → แถวแก้ไข `.cl-edit` > `.cl-form` (`prodEditor()`): radio ตารางราคา `.pt-row` (`setTable()`) · แท็บย่อย `.seg-control.pe-seg` > `.seg-item` (`setSec()`) — `secSpec()` (combobox `lp-{i}` · Pulp datalist · ป้าย `.pd-ro` Brand/Category · สเปก · ต้นทุน · ป้ายคำนวณ `#ro-nw-{i}` `#ro-yd-{i}` `#ro-pp-{i}` `#ro-tc-{i}` `#ro-tg-{i}`) · `secTp()` · `secMt()` · `secGt()` · `secOnline()` (ตารางช่องทาง `toggleCh()` → `chEditor()` · เพิ่ม `addCh()` · ลบ `removeCh()`) · ช่องตัวเลข `nIn()` (`.in-unit` + `.iu` %) · เพิ่มสินค้า `addLine()` ("เพิ่มสินค้า MT / GT" · "เพิ่มสินค้าออนไลน์" ใน `.add-row-group`) · ลบ `removeLine()` · ขวา `sumCard()` → `.wz-sum` (ผู้นำเสนอ · หน่วยงาน · ปีราคา `#sumYear` · จำนวนสินค้า `#sumN` · Margin ติดลบ `#sumNeg` · สายอนุมัติ `.wz-chain`)
- ขั้น 2 `wizAttach()` → `.upload-zone` + `#fptFile` (`pickFiles()` · `gateFiles()`) · `removeFile()`
- ขั้น 3 `wizReview()` → `negBanner()` + `.review-card` × 4 (ข้อมูลเอกสาร · `mtTable()` · `olTable()` · เอกสารแนบ)
- footer `.dw-footer`: ย้อนกลับ `wizBack()` · ยกเลิก `closeDrawer()` · ถัดไป `#btnNext` (`wizNext()`) / บันทึกแบบร่าง `#btnDraft` (`saveDraft()`) · บันทึกและส่งอนุมัติ `#btnSaveSubmit` (`saveAndSubmit()`)
### P-03 ดู (`renderViewDrawer()` · drawer 920)
- หัว `.doc-ident` · eyebrow · `.dw-title` เลขที่ + `docPill()` · `.dw-sub` ปีราคา · n สินค้า · `.dw-actions` ตามสถานะ + พิมพ์/ดาวน์โหลด `genPdf()` + ปิด
- `.drawer-tabs` (`tabBtn()` · `setTab()`): รายละเอียด `renderDetailTab()` (`viewBanner()` · `negBanner()` · `mtTable()` · `olTable()` · `costTable()` ข้อมูลลับ) · PDF Preview `renderPdfTab()` (`.pdf-frame` srcdoc · `fitPdf()`) · ลายเซ็น / อนุมัติ `renderSignTab()` · ประวัติ `renderHistoryTab()`
- footer `.dw-footer` แก้ไขล่าสุด + ปิด

## §5 Component Inventory
| Component | anchor | states |
|---|---|---|
| combobox | `searchSelectHTML()` / `initSearchSelect()` → `.ss-list` (portal `.menu-fixed`) | default · open · filtered · empty · selected (ปุ่มล้าง) · invalid (`.field.is-invalid`) |
| ตัวเลือกวัน พ.ศ. | `bedateHTML()` → `.bedate` · `.bd-pop` (`bdRender()` `bdPick()` `bdClose()`) | placeholder (`.bd-text.is-ph`) · เลือกแล้ว · วันนี้ (`.bd-day.is-today`) · Esc ปิดเฉพาะปฏิทิน |
| แถวสินค้า / ช่องทาง | `.cl-row` | ปกติ · `.is-open` · `.is-bad` (แถบแดงซ้าย) · ไอคอน Margin ติดลบ `.warn-ic` |
| แท็บย่อยในแถว | `.seg-control` > `.seg-item` | `.is-active` · มีช่องผิด (ไอคอน `.err-ic`) |
| ป้ายอ่านอย่างเดียว | `.pd-ro-row` > `.pd-ro` (`.pd-ro-k` `.pd-ro-v`) · `.pd-ro.is-key` (ค่าหลัก) | ว่าง = — · มีค่า · Margin ติดลบ `.neg` |
| ช่องตัวเลข | `nIn()` → `input.num.r type=number min=0` (+ `.iu` % สำหรับช่องเปอร์เซ็นต์ · max 99.99) | ว่าง · มีค่า · placeholder "= Normal …" (In-store) · `.is-bad` |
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
- แก้ตัวเลขในแถวสินค้า: `setP()` แบบ soft (ไม่ rebuild · focus ไม่หลุด) → `refreshCalc()` อัปเดต `[data-cls]` · ป้าย `#ro-*` · `#sumNeg` ทันที · ช่องทาง `setC()` แบบ soft (ค่าคำนวณช่องทางอัปเดตเมื่อกด "เสร็จ" หรือเลือก select)
- เลือกสินค้า (combobox) → ค่าเริ่มสเปกจาก Product (`prodOf()`) · เลือกตาราง/แท็บ/วันที่ → render ใหม่ (`preserveRenderState()` / `restoreRenderState()` คืน scroll/focus)
- validate: `validateMain()` → แถวแรกที่ไม่ครบกางเองที่แท็บของช่องที่ผิด (`secOfKey()`) + toast · บล็อก: ช่องบังคับ · ติดลบ · % ≥ 100 · หน่วย ≤ 0 · ไม่มี Length/L+Sheets · สินค้าซ้ำ (`err.dupMsg`) · ช่องทางซ้ำ · สินค้าออนไลน์ไม่มีช่องทาง · วันมีผลใหม่ก่อนปัจจุบัน · เตือน (Margin ติดลบ · ไม่มีราคา) ไม่บล็อก
- พิมพ์/ดาวน์โหลด: `genPdf()` → iframe ซ่อน `.pdf-gen` → หน้าต่างพิมพ์ (title = เลขที่)

## §8 State-Driven UI Matrix
| สถานะ | ปุ่มหัว drawer (ใคร) | ⋮ | ลายเซ็น |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ (เจ้าของ) · ยกเลิกเอกสาร (admin) | ดูรายละเอียด · แก้ไข (เจ้าของ) · พิมพ์ · ยกเลิกเอกสาร | — |
| pending | คำปฏิเสธ · คำอนุมัติของขั้น (ผู้พิจารณาขั้นปัจจุบัน `canAct()`) · ยกเลิกเอกสาร (เจ้าของ/admin `canCancel()`) | ดูรายละเอียด · พิมพ์ · ยกเลิกเอกสาร | n/N ส้ม |
| approved | — (ล็อก) | ดูรายละเอียด · พิมพ์ | N/N เขียว |
| cancelled | — | ดูรายละเอียด · พิมพ์ | ค้างที่ขั้นเดิม |
คำตัดสินต่อ role (`DECISION_WORDS` · `wordsOf()`): role-line-manager = ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ · default = อนุมัติ / ไม่อนุมัติ · ต้นทุน (`costTable()`) แสดงเฉพาะผู้มีสิทธิ์เห็นใบ (`canSeeCost()`)

## §9 Microcopy (verbatim)
### ปุ่ม
สร้าง Feasibility · ส่งออก CSV · รีเซ็ต · เพิ่มสินค้า MT / GT · เพิ่มสินค้าออนไลน์ · เพิ่มช่องทาง · เสร็จ · ถัดไป · ย้อนกลับ · ยกเลิก · บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ส่งอนุมัติ · แก้ไข · ยกเลิกเอกสาร · ตรวจสอบแล้ว · ไม่ผ่านการตรวจสอบ · อนุมัติ · ไม่อนุมัติ · ดาวน์โหลด PDF · พิมพ์ · ปิด · ทิ้งข้อมูล · กลับไปกรอกต่อ · วันนี้
### แท็บย่อย
สเปกและต้นทุน · Transfer Price · Modern Trade · General Trade · ช่องทางออนไลน์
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
- Recycle / Virgin
- ค้นหาเลขที่ / ผู้นำเสนอ / สินค้า / ช่องทาง
- ไม่บังคับ
### ข้อความหน้าจอ (สกัดจาก HTML)
Conฯ · DC ฿ · GT คันรถ · Licensing ฿ · Margin Makro pro ติดลบ — ทบทวนราคา Online ก่อนส่งใหม่ · Margin ช่องทางติดลบ ทบทวนราคาขาย · Trade term ฿ · Transfer Price ไม่ตรงประกาศ · Yield ลัง/ตัน · · อนุมัติแล้ว ล็อกแก้ไข · · เปิดอยู่ · ก.ค. · ก.พ. · ก.ย. · กรกฎาคม · กรอกช่องที่มี * ให้ครบ · กรุณากรอกข้อมูลให้ครบถ้วน · กันยายน · กำลังเปิดหน้าต่างพิมพ์ · · กิตติ ลองใช้ · กุมภาพันธ์ · ขนส่ง WPP-DC · ขนส่ง WPP-WH · ขั้นทดสอบ · ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ · ข้อมูลหลัก Feasibility · ข้อมูลเอกสาร · ข้าม · คำนวณ ลิขสิทธิ์ · คุณไม่มีสิทธิ์ทำรายการนี้ · ค่าขนส่ง WH-Cust. · ค่าขนส่ง WPP-WH · ค่าขนส่งเอกชน · ค่าติดลบ / % ต้องน้อยกว่า 100 / จำนวนต้องมากกว่า 0 · ค่าติดลบ / % ต้องน้อยกว่า 100 / หน่วยต้องมากกว่า 0 · ค่าโครงสร้างพื้นฐานแพลตฟอร์ม · ค้นหา... · ค้นหารหัสหรือชื่อสินค้า · ค้นหาเลขที่ / ผู้นำเสนอ / สินค้า / ช่องทาง · จุด · ชนิดไฟล์ไม่รองรับ · ชื่อฟังก์ชัน · ช่องทาง · ช่องทางออนไลน์ · ดาวน์โหลด PDF · ต.ค. · ตรวจสอบและยืนยัน · ตรวจสอบแล้ว · ตัดสระบน-วรรณยุกต์-สระล่าง · ตาราง · ตุลาคม · ต้นทุนไม่เป็นปัจจุบัน · ต้อง · ถึง · ทำ Feasibility ใหม่แทนแล้ว · ทำ Feasibility ใหม่แทนแล้ว — ใช้ FPT-2569-0005 · ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · ทุกปีราคา · ทุกสถานะ · ทุกหน่วยงาน · ธ.ค. · ธันวาคม · บริษัทตัวอย่าง · บันทึกผิด · บันทึกร่างแล้ว · · ประวัติ · ประเสริฐ บริหารงาน · ปรียา ตัวอย่างดี · ปิด · ปีราคา · ผู้จัดการทั่วไป · ผู้จัดการฝ่ายขายออนไลน์ · ผู้จัดการฝ่ายบัญชีต้นทุน · ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · ผู้ตรวจสอบ · ผู้นำเสนอ · ผู้ส่ง · ผู้อนุมัติ · ฝ่ายขายออนไลน์ · ฝ่ายบัญชี · ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · พ.ค. · พ.ย. · พฤ · พฤศจิกายน · พฤษภาคม · พิมพ์ · ม.ค. · มกราคม · มานพ ช่องทางขาย · มิ.ย. · มิถุนายน · มี.ค. · มีนาคม · มีผล 1 กรกฎาคม 69 · มีผล Transfer Price ปัจจุบัน · มีผล Transfer Price ใหม่ · ยกเลิก · ยกเลิกเอกสาร · ยกเลิกเอกสาร? · ยกเลิกเอกสารแล้ว · · ยกเลิกแผนออกสินค้า · ยังไม่มี Feasibility Product · ยังไม่มีข้อมูล · ยังไม่มีช่องทาง · ยังไม่ส่ง · ย้อนกลับ · รอขั้นก่อนหน้า · รอผล · รอพิจารณา · รออนุมัติ · ระบบ · รายการ · รายละเอียด · ร่าง · ลบไฟล์ · ลองปรับคำค้นหรือล้างตัวกรอง · ลายเซ็น / อนุมัติ · ลำดับการอนุมัติ · ล้างตัวกรอง · วรรณา สมมุติ · วันที่ ........./........./......... · วันที่จัดทำ · วันมีผลราคาใหม่ต้องไม่ก่อนราคาปัจจุบัน · วิเคราะห์ต้นทุนและ Margin ต่อช่องทาง · ศิริ ดูแลระบบ · ส.ค. · สถานะเอกสาร · สมชาย ทดสอบงาน · สร้าง Feasibility · สร้าง PDF · สร้างเอกสาร · สร้างเอกสารใหม่ · สร้างโดย · สร้างใบวิเคราะห์ต้นทุนและ Margin ต่อช่องทาง แล้วส่งตรวจสอบและอนุมัติ · สลับเป็น · สำนักผู้จัดการ · สิงหาคม · สินค้าออนไลน์ต้องมีช่องทางอย่างน้อย 1 แถว · สุดา สาธิต · สูญเสีย · สเปกและต้นทุน · ส่งกลับแก้ไขแล้ว · · ส่งต่อขั้นถัดไป · ส่งต่อขั้นถัดไปแล้ว · · ส่งอนุมัติ · ส่งอนุมัติ? · ส่งอนุมัติแล้ว · · ส่งออก · ส่งแล้วแก้ไขไม่ได้ — ถ้าผู้พิจารณาส่งกลับ เอกสารจะกลับเป็นร่างเลขเดิม · ส่งในระบบ · หัวหน้าแผนกผลิตภัณฑ์ · อนุมัติ · อนุมัติ Feasibility นี้ · อนุมัติ Feasibility แล้ว · · อนุมัติแล้ว · อรุณี ขายดี · ออนไลน์ · อา · เจ้าหน้าที่ควบคุมเอกสาร · เจ้าหน้าที่ช่องทางออนไลน์ · เจ้าหน้าที่พัฒนาผลิตภัณฑ์ · เจ้าหน้าที่ส่งเสริมการค้า · เดือนถัดไป · เด้งกลับบน · เพิ่มเติม · เม.ย. · เมษายน · เลขที่ · เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ · · เลือกประเทศ · เลือกผู้พิจารณา · เลือกวันที่ · เลือกวันมีผล · เหตุผลที่ยกเลิก · เอกสาร · เอกสารแนบ · แก้ไขร่าง · แก้ไขล่าสุด · แก้ไขเอกสาร · แก้ไขได้เฉพาะร่างของตัวเอง · แจ้งผู้นำเสนอว่าต้องแก้อะไร · แจ้งผู้พิจารณา — fpt_cancelled · แถว จาก · แนบไฟล์เพิ่ม · แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · แบบเอกสารนี้ยังไม่เปิดใช้งาน · ไม่บังคับ · ไม่ผ่านการตรวจสอบ · ไม่พบรายการ · ไม่พบรายการที่ค้นหา · ไม่มีสินค้าช่องทาง Modern Trade / General Trade · ไม่ยกเลิก · ไม่อนุมัติ · — คุณเป็นผู้พิจารณาเอกสารนี้

## §10 Data Binding & BACKEND anchors
| mock / hook ใน HTML | ระบบจริง | FRD |
|---|---|---|
| `RECS` · `mkRec()` · `persist()` | API-01..04 | 03 FN-01/02/09 |
| `MOCK_DOA_RESOLVED` · `resolveDoa()` (DOA-ENGINE-HOOK) | API-05/06 `GET /doa/resolve` | FN-03 |
| `confirmSubmit()` · `confirmApprove()` · `confirmReason()` | API-06/07/08 | FN-03..06 |
| `docPrintData()` · `tplRender()` · `tplSignRows()` · `DOC_TPL` | API-09 server render | FN-07 |
| `DOC.active` | F-DOCCFG status | FN-02 |
| ENG-DOC-NUM (comment ใน `persist()`) · ENG-NOTIFY (fpt_cancelled ใน `confirmReason()`) | engine | FN-02 · FN-08 |
| `EMP` · `PRODUCTS` (สเปกค่าเริ่ม) · `CFG` | Employee · Product (API-12) · FeasibilityConfig + TaxConfig (อ่าน) | 04 snapshot · FN-10 |
| `calcP()` · `calcC()` · `marginsOf()` · `negOf()` | คำนวณฝั่ง server (สูตรเดียวกับ print/fpt_calc.py) | FN-01 · API-12 |
| `exportCSV()` | API-10 (1 แถวต่อช่องทาง · ไม่มีต้นทุน) | FN-09 |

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
| % ใน UI = เปอร์เซ็นต์ · API = สัดส่วน | แปลงหน่วย | LD-08 |
| ไม่มี business drift | — | — |

## §12 Diff จากเวอร์ชันก่อน
— ไม่มีใน HTML นี้ (เวอร์ชันแรก)

## §13 💡 ข้อเสนอ (ไม่ใช่ AS-BUILT)
- ดึงต้นทุนม้วนแม่/ค่าแปรรูปจากบัญชีต้นทุน (OQ-05) · ส่ง Margin/ราคาไป Price List (Phase 2)
- ถ้าลูกค้าเลือกคิด Margin คันรถกระบะ (OQ-08) แก้เฉพาะ `calcP()` + FN-01
