# UI BRIEF — F-TMP-002 สรุปรายงานสินค้ามีปัญหา (AS-BUILT)

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| HTML | `feature.html` (html-generator-v9.4 · archetype **Q-form** · `<meta name="cube-archetype">` · `window.__QA__`) |
| FRD | FRD_F-TMP-002_Pack v1.0 (01_UI P-01..P-03 · 02_API API-01..11 · 05_RULES) |
| มติ | DECISIONS.lock 16 ข้อ (AI-DEFAULT 11 · VALID 5) |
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
| ค่า | ใช้กับ |
|---|---|
| var(--z-toast) | #toast, .toast |
| var(--z-popover) |  modal/drawer body)  .ss-list.menu-fixed, .bd-pop, .row-menu, er (ใช้คู่ portalMenu util)  .menu-fixed |
| var(--z-modal) | .modal-backdrop |
| var(--z-drawer) | #drawer, .drawer |
| var(--z-backdrop) | #drawerBackdrop, .drawer-backdrop, .ss-list, รมีปุ่ม action หลัก   .modal-backdrop |
| var(--z-dropdown) | .info-tip::after, .user-menu |
| var(--z-sticky) | .shell-bar, .table-wrap thead th, .wizard-footer |
| var(--z-shell) | .sidebar |
| 3 | .table-scroll.is-sticky thead th |
| 2 | .stepper-circle |
| 1 | .stepper-item:not(:last-child)::after |

## §2 Route Map
| Route | หน้า | handler |
|---|---|---|
| `#/pcr` | P-01 รายการ | `applyRoute()` → ปิด drawer |
| `#/pcr/create` | P-02 สร้าง | `startWizard()` |
| `#/pcr/edit/:id` | P-02 แก้ร่าง (เฉพาะร่างของตัวเอง) | `startWizard(id)` |
| `#/pcr/view` · `#/pcr/view/:id` | P-03 ดู (ไม่มีสิทธิ์ = ไม่เปิด drawer) | `showDrawer()` · `canSee()` |
refresh-safe: `window.addEventListener('hashchange', …)` → `applyRoute()` · เปิดจาก code ใช้ `go()` → `navigate()`

## §3 Layout Shell
- `.sidebar` 232px (`--sidebar-w`) ดำ · โมดูล Sales › "สรุปรายงานสินค้ามีปัญหา" active + `#sbBadge` = จำนวนรอฉันพิจารณา
- `.shell-bar` 52px (`--shell-h`) · breadcrumb Core › Sales › สรุปรายงานสินค้ามีปัญหา · กระดิ่ง `#notifBtn` · user chip (`#ucName` `#ucRole` + `#ucAv` วงกลมรูปคน) → `#userMenu` สลับผู้ใช้ (prototype-only)
- เนื้อหา `#page-content` · overlay host `#overlay-root` · `#drawer` + `#drawerBackdrop` · `#modalBackdrop` > `#modal` · `#toast`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
- `.ph` → `.ph-title` + `.ph-en` · `.ph-sub` + `.ph-badge` (N รายการ · เปิดอยู่ n) + `.ph-badge.is-hot` (รอฉันพิจารณา — ซ่อนเมื่อ 0) · `.ph-actions`: `exportCSV()` · `#btnCreate` → `startWizard()`
- `.list-card` → `.filter-bar`: `#fq` (`onQ()`) · `searchSelectHTML('fst')` `fmonth` `fdept` (`initSelects()`) · รีเซ็ต `resetFilters()`
- ตาราง `.table` คอลัมน์ เลขที่ (`.code-strong`) · เดือน · ผู้จัดทำ (`personInline()`) · หน่วยงาน · รายการ · วันที่จัดทำ · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · ⋮ (`openRowMenu()` → `.row-menu`) · sort `sortTh()` / `sortBy()` · แถวคลิก `rowClick()` → `openView()`
- `pager()` → `.pg-size` (select 10/25/50 `setSize()`) · `.pg-info` · `.pagination` (`goPage()`)
### P-02 สร้าง/แก้ (`renderWizard()` · drawer `.wide`)
- หัว: eyebrow สร้างเอกสารใหม่/แก้ไขเอกสาร · `stepper()` 3 ขั้น (`STEPS`) · ขั้นที่ผ่านคลิกย้อน `goStep()`
- ขั้น 1 `wizMain()` → `.wz-split`: ซ้าย `.wz-card` ① เดือน (select `name="month"` → `setMonth()` · แถบเตือนเดือนซ้ำ `dupMonth()`) · ② รายการข้อร้องเรียน `.cl-tbl` (`lineRows()`) แถว `.cl-row` คลิก `toggleLine()` → แถวแก้ไข `.cl-edit` > `.cl-form` > `.cl-grid` (`lineEditor()`) · เพิ่ม `addLine()` · ลบ `removeLine()` · ขวา `sumCard()` → `.wz-sum` (ผู้จัดทำ · หน่วยงาน · เดือน `#sumMonth` · จำนวนรายการ `#sumN` · สายอนุมัติ `.wz-chain`)
- ขั้น 2 `wizAttach()` → `.upload-zone` + `#pcrFile` (`pickFiles()` · `gateFiles()`) · `removeFile()`
- ขั้น 3 `wizReview()` → `.review-card` × 3 (ข้อมูลเอกสาร · `linesTable()` · เอกสารแนบ)
- footer `.dw-footer`: ย้อนกลับ `wizBack()` · ยกเลิก `closeDrawer()` · ถัดไป `#btnNext` (`wizNext()`) / บันทึกแบบร่าง `#btnDraft` (`saveDraft()`) · บันทึกและส่งอนุมัติ `#btnSaveSubmit` (`saveAndSubmit()`)
### P-03 ดู (`renderViewDrawer()` · drawer 920)
- หัว `.doc-ident` · eyebrow · `.dw-title` เลขที่ + `docPill()` · `.dw-sub` เดือน · n รายการ · `.dw-actions` ตามสถานะ + พิมพ์/ดาวน์โหลด `genPdf()` + ปิด
- `.drawer-tabs` (`tabBtn()` · `setTab()`): รายละเอียด `renderDetailTab()` · PDF Preview `renderPdfTab()` (`.pdf-frame` srcdoc · `fitPdf()`) · ลายเซ็น / อนุมัติ `renderSignTab()` · ประวัติ `renderHistoryTab()`
- footer `.dw-footer` แก้ไขล่าสุด + ปิด

## §5 Component Inventory
| Component | anchor | states |
|---|---|---|
| combobox | `searchSelectHTML()` / `initSearchSelect()` → `.ss-list` (portal `.menu-fixed`) | default · open · filtered · empty · selected (ปุ่มล้าง) · invalid (`.field.is-invalid`) |
| ตัวเลือกวัน พ.ศ. | `bedateHTML()` → `.bedate` · `.bd-pop` (`bdRender()` `bdPick()` `bdClose()`) | placeholder (`.bd-text.is-ph`) · เลือกแล้ว · วันนี้ (`.bd-day.is-today`) · disabled ก่อน min · Esc ปิดเฉพาะปฏิทิน |
| แถวรายการ | `.cl-row` | ปกติ · `.is-open` · `.is-bad` (แถบแดงซ้าย) · ไอคอนเตือนวันที่ `.warn-ic` |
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
- แก้ข้อความในแถว: `setLine()` แบบ soft (ไม่ rebuild · focus ไม่หลุด · อัปเดต `[data-cls]` และ `#sumN`)
- เลือก combobox/วันที่ → render ใหม่ (`preserveRenderState()` / `restoreRenderState()` คืน scroll/focus)
- validate: `validateMain()` → แถวแรกที่ไม่ครบกางเอง + toast · เตือน (เดือนซ้ำ/วันที่ย้อน) ไม่บล็อก
- พิมพ์/ดาวน์โหลด: `genPdf()` → iframe ซ่อน `.pdf-gen` → หน้าต่างพิมพ์ (title = เลขที่)

## §8 State-Driven UI Matrix
| สถานะ | ปุ่มหัว drawer (ใคร) | ⋮ | ลายเซ็น |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ (เจ้าของ) · ยกเลิกเอกสาร (admin) | ดูรายละเอียด · แก้ไข (เจ้าของ) · พิมพ์ · ยกเลิกเอกสาร | — |
| pending | คำปฏิเสธ · คำอนุมัติของขั้น (ผู้พิจารณาขั้นปัจจุบัน `canAct()`) · ยกเลิกเอกสาร (เจ้าของ/admin `canCancel()`) | ดูรายละเอียด · พิมพ์ · ยกเลิกเอกสาร | n/N ส้ม |
| approved | — (ล็อก) | ดูรายละเอียด · พิมพ์ | N/N เขียว |
| cancelled | — | ดูรายละเอียด · พิมพ์ | ค้างที่ขั้นเดิม |
คำตัดสินต่อ role (`DECISION_WORDS` · `wordsOf()`): role-line-manager = ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ · default = อนุมัติ / ไม่อนุมัติ

## §9 Microcopy (verbatim)
### ปุ่ม
สร้างสรุปรายงาน · ส่งออก CSV · รีเซ็ต · เพิ่มรายการ · เสร็จ · ถัดไป · ย้อนกลับ · ยกเลิก · บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ส่งอนุมัติ · แก้ไข · ยกเลิกเอกสาร · ตรวจสอบแล้ว · ไม่ผ่านการตรวจสอบ · อนุมัติ · ไม่อนุมัติ · ดาวน์โหลด PDF · พิมพ์ · ปิด · ทิ้งข้อมูล · กลับไปกรอกต่อ · วันนี้
### toast (ทุก `showToast`)
- ไม่มีการแจ้งเตือนใหม่
- แบบเอกสารนี้ยังไม่เปิดใช้งาน
- แก้ไขได้เฉพาะร่างของตัวเอง
- กรุณากรอกข้อมูลให้ครบถ้วน
- กรุณากรอกข้อมูลให้ครบถ้วน
- บันทึกร่างแล้ว ·
- กรุณากรอกข้อมูลให้ครบถ้วน
- ส่งอนุมัติแล้ว ·
- ส่งออก
- สลับเป็น
- แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง
### placeholder
- ค้นหาเลขที่ / ผู้จัดทำ / Doc. No. / สินค้า
- ลูกค้าแจ้งปัญหาอะไร
- เช่น ปิดแล้ว / กำลังดำเนินการ / รอตอบกลับ
- เลขที่เอกสารเคลม/ร้องเรียน
- ไม่บังคับ
### ข้อความหน้าจอ (สกัดจาก HTML)
(ขั้น · · อนุมัติแล้ว ล็อกแก้ไข · · เปิดอยู่ · ก.ค. · ก.พ. · ก.ย. · กรกฎาคม · กรอกช่องที่มี * ให้ครบ · กรุณากรอกข้อมูลให้ครบถ้วน · กล่องบรรจุบุบระหว่างขนส่ง · กันยายน · กำลังดำเนินการ · กำลังเปิดหน้าต่างพิมพ์ · · กิตติ ลองใช้ · กุมภาพันธ์ · ขั้นทดสอบ · ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ · ข้อมูลรายการไม่ครบ · ข้อมูลรายการไม่ครบ — รายการที่ 2 ยังไม่ระบุวันที่รับตอบกลับ · ข้อมูลหลักสรุปรายงาน · ข้าม · คลิกเพื่อแนบไฟล์ (เลือกได้หลายไฟล์) · คุณไม่มีสิทธิ์ทำรายการนี้ · ค่าเริ่มต้นจากสายอนุมัติ (DOA กลาง) และผังองค์กร · ค้นหา... · ค้นหารหัสหรือชื่อสินค้า · ค้นหาลูกค้า · ค้นหาเลขที่ / ผู้จัดทำ / Doc. No. / สินค้า · จัดเรียงบนรถขนส่งไม่ถูกวิธี · ฉลากวันผลิตพิมพ์ไม่ชัด · ชนิดไฟล์ไม่รองรับ · ชื่อ/ที่อยู่ลูกค้า · ชื่อฟังก์ชัน · ซีลถุงไม่สนิทจากเครื่องบรรจุ · ซ้ำกับสรุปเดือนเดียวกัน · ซ้ำกับสรุปเดือนเดียวกัน — ใช้ PCR-2569-0003 · ดาวน์โหลด PDF · ต.ค. · ตรวจสอบและยืนยัน · ตรวจสอบแล้ว · ตัดสระบน-วรรณยุกต์-สระล่าง · ตาชั่งไม่ได้สอบเทียบตามรอบ · ตำแหน่ง · ตุลาคม · ต้อง · ถุงรั่ว สินค้าจับตัวเป็นก้อน · ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · ทุกสถานะ · ทุกหน่วยงาน · ทุกเดือน · ธ.ค. · ธันวาคม · นภา ตัวอย่างดี · น้ำตาลทรายขาว · น้ำตาลทรายขาว 1 กก. · น้ำตาลทรายขาว 2 กก. · น้ำตาลทรายขาว 50 กก. (กระสอบ) · น้ำตาลทรายขาวบริสุทธิ์ · น้ำตาลทรายขาวบริสุทธิ์ 1 กก. · น้ำตาลทรายแดง · น้ำตาลทรายแดง 1 กก. · น้ำตาลทรายแดง 500 ก. · น้ำหนักต่อกระสอบขาด 0.4 กก. · บริษัท ตัวอย่าง ข จำกัด · บริษัทตัวอย่าง · บันทึกผิด · บันทึกร่างแล้ว · · ปกรณ์ ทดลอง · ประวัติ · ประวัติ (append-only) · ประเสริฐ บริหารงาน · ปรับตั้งเครื่องซีล · เปลี่ยนสินค้าให้ลูกค้า · ปิดแล้ว · ผู้จัดการทั่วไป · ผู้จัดการฝ่ายประกันคุณภาพ · ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · ผู้จัดทำ · ผู้ตรวจสอบ · ผู้ส่ง · ผู้อนุมัติ · ฝ่ายขาย · ฝ่ายบริการลูกค้า · ฝ่ายประกันคุณภาพ · ฝ่ายผลิต · ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · พ.ค. · พ.ย. · พบสิ่งแปลกปลอมในถุง · พฤศจิกายน · พฤษภาคม · พิมพ์ · ม.ค. · มกราคม · มาลี ตัวอย่าง · มิ.ย. · มิถุนายน · มี.ค. · มีนาคม · ยกเลิก · ยกเลิกเอกสาร · ยกเลิกเอกสาร? · ยกเลิกเอกสารแล้ว · · ยังไม่มีข้อมูล · ยังไม่มีสรุปรายงานสินค้ามีปัญหา · ยังไม่ส่ง · ย้อนกลับ · รหัส/ชื่อสินค้า · รอขั้นก่อนหน้า · รอตอบกลับ · รอผล · รอผลวิเคราะห์ค่าสี · รอพิจารณา · รออนุมัติ · รายการ · รายการ จาก · รายละเอียด · รายละเอียดการแก้ไขปัญหา · รายละเอียดข้อร้องเรียน · รูปถ่ายสินค้าเสียหาย ก.ค. 2569.pdf · ร่าง · ร้านค้าตัวอย่าง ก · ร้านค้าตัวอย่าง ค · ร้านค้าตัวอย่าง จ · ลบไฟล์ · ลองปรับคำค้นหรือล้างตัวกรอง · ลายเซ็น / อนุมัติ · ลำดับ · ลำดับการอนุมัติ · ล้างตัวกรอง · ล้างหัวพิมพ์ · เพิ่มจุดตรวจฉลากทุกกะ · วรรณา สมมุติ · วันที่ ........./........./......... · วันที่จัดทำ · วันที่รับตอบกลับ · วันที่รับตอบกลับก่อนวันที่ส่งเอกสารการเคลม · วันที่ส่งเอกสารการเคลม · ศิริ ดูแลระบบ · ส.ค. · สถานะ · สถานะเอกสาร · สมชาย ทดสอบงาน · สรุปรายงานสินค้ามีปัญหา · สร้าง PDF · สร้างสรุปข้อร้องเรียนของเดือน แล้วส่งตรวจสอบและอนุมัติ · สร้างสรุปรายงาน · สร้างเอกสาร · สร้างเอกสารใหม่ · สร้างโดย · สลับเป็น · สอบเทียบตาชั่ง · ชดเชยส่วนต่าง · สาเหตุ · สาเหตุหรือการแก้ไขยังไม่ชัดเจน · สำนักผู้จัดการ · สิงหาคม · สีสินค้าเข้มกว่าปกติ · สุดา สาธิต · ส่งกลับแก้ไขแล้ว · · ส่งตัวอย่างเทียบมาตรฐาน · ส่งต่อขั้นถัดไป · ส่งต่อขั้นถัดไปแล้ว · · ส่งอนุมัติ · ส่งอนุมัติแล้ว · · ส่งออก · ส่งในระบบ · หน่วยงาน · หน่วยงานที่รับเรื่อง Complaint · หัวพิมพ์อิงค์เจ็ทอุดตัน · หัวหน้าฝ่ายขาย · หัวหน้าแผนกผลิตภัณฑ์ · ห้างตัวอย่าง ฉ · อ.ศรีราชา ชลบุรี · อ.หาดใหญ่ สงขลา · อ.เมือง ขอนแก่น · อ.เมือง นครราชสีมา · อ.เมือง มหาสารคาม · อนุมัติ · อนุมัติสรุปรายงานนี้ · อนุมัติสรุปรายงานแล้ว · อนุมัติแล้ว · อนุมัติแล้ว · · อบรมพนักงานขนส่ง · เปลี่ยนกล่องให้ลูกค้า · อยู่ระหว่างตรวจสอบสายการผลิต · เก็บตัวอย่างส่ง QC · แจ้งลูกค้ารอผล · เขตบางกะปิ กรุงเทพฯ · เจ้าหน้าที่ขาย · เจ้าหน้าที่ควบคุมเอกสาร · เจ้าหน้าที่ประกันคุณภาพ · เจ้าหน้าที่ส่งเสริมการค้า · เดือน · เดือนถัดไป · เด้งกลับบน · เพิ่มเติม · เม.ย. · เมษายน · เลขที่ · เลขที่เอกสาร · เลขที่เอกสารเคลม/ร้องเรียน · เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ · · เลือกประเทศ · เลือกผู้พิจารณา · เลือกวันที่ · เลือกหน่วยงาน · เหตุผลที่ยกเลิก · เอกสาร · เอกสารแนบ · แก้ไขร่าง · แก้ไขล่าสุด · แก้ไขเอกสาร · แก้ไขได้เฉพาะร่างของตัวเอง · แจ้งผู้จัดทำว่าต้องแก้อะไร · แนบไฟล์เพิ่ม · แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · แบบเอกสารนี้ยังไม่เปิดใช้งาน · โรงงานตัวอย่าง ง · ใส่รายการผิดเดือน · ไม่ผ่านการตรวจสอบ · ไม่พบรายการ · ไม่พบรายการที่ค้นหา · ไม่มีข้อร้องเรียนในเดือนนี้ · ไม่ยกเลิก · ไม่อนุมัติ · — คุณเป็นผู้พิจารณาเอกสารนี้

## §10 Data Binding & BACKEND anchors
| mock / hook ใน HTML | ระบบจริง | FRD |
|---|---|---|
| `RECS` · `mkRec()` · `persist()` | API-01..04 | 03 FN-01/02/09 |
| `MOCK_DOA_RESOLVED` · `resolveDoa()` (DOA-ENGINE-HOOK) | API-05/06 `GET /doa/resolve` | FN-03 |
| `confirmSubmit()` · `confirmApprove()` · `confirmReason()` | API-06/07/08 | FN-03..06 |
| `docPrintData()` · `tplRender()` · `tplSignRows()` · `DOC_TPL` | API-09 server render | FN-07 |
| `DOC.active` | F-DOCCFG status | FN-02 |
| ENG-DOC-NUM (comment ใน `persist()`) · ENG-NOTIFY (pcr_cancelled) | engine | FN-02 · FN-08 |
| `EMP` · `PRODUCTS` · `CUSTOMERS` · `UNITS` | Employee · Product · Customer · OrgUnit (อ่าน) | 04 snapshot |
| `exportCSV()` | API-10 | FN-09 |

## §11 Traceability + Drift Log
| Brief | FRD | HTML anchor |
|---|---|---|
| §4 P-01 | 01_UI P-01 · API-01/10 | `renderPage()` |
| §4 P-02 | 01_UI P-02 · API-03/04/11 | `renderWizard()` |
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
- ชุดค่าสถานะข้อร้องเรียนเป็น enum เมื่อลูกค้ายืนยัน (OQ-05) → เปลี่ยนช่องสถานะเป็น select
- dashboard ข้อร้องเรียนต่อสินค้า/เดือน (Phase 2)
