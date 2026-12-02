# UI BRIEF — F-TMP-008 แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่ (AS-BUILT)

## §0 Document Control + Pairing
| Field | Value |
|---|---|
| HTML | `feature.html` (html-generator-v9.4 · archetype **Q-form** · `<meta name="cube-archetype">` · `window.__QA__`) |
| FRD | FRD_F-TMP-008_Pack v1.0 (01_UI P-01..P-03 · 02_API API-01..12 · 05_RULES) |
| มติ | DECISIONS.lock 18 ข้อ (AI-DEFAULT 11 · VALID 7) |
| ด่าน HTML | audit.sh FAIL 0 · e2e_standard 21/21 (หลัง prune_css) |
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
| var(--z-toast) | .toast, #toast |
| var(--z-popover) | * เมนูที่ portal ออกจาก scroll container (ใช้คู่ portalMenu util) */ .menu-fixed, verlay-root ตอนเปิด (หลุด overflow ของ modal/drawer body) */ .ss-list.menu-fixed, .row-menu, .bd-pop |
| var(--z-modal) | .modal-backdrop |
| var(--z-drawer) | .drawer, #drawer |
| var(--z-backdrop) | .ss-list, .drawer-backdrop, รมีปุ่ม action หลัก */  .modal-backdrop, #drawerBackdrop |
| var(--z-dropdown) | .user-menu, .info-tip::after |
| var(--z-shell) | .sidebar |
| var(--z-sticky) | .shell-bar, .table-wrap thead th, .wizard-footer |
| 3 | .table-scroll.is-sticky thead th |
| 2 | .stepper-circle |
| 1 | .stepper-item:not(:last-child)::after |

## §2 Route Map
| Route | หน้า | handler |
|---|---|---|
| `#/fra` | P-01 รายการ | `applyRoute()` → ปิด drawer |
| `#/fra/create` | P-02 สร้าง | `startWizard()` |
| `#/fra/edit/:id` | P-02 แก้ร่าง (เฉพาะร่างของตัวเอง) | `startWizard(id)` |
| `#/fra/view` · `#/fra/view/:id` | P-03 ดู (ไม่มีสิทธิ์ = ไม่เปิด drawer) | `showDrawer()` · `canSee()` |
refresh-safe: `window.addEventListener('hashchange', …)` → `applyRoute()` · เปิดจาก code ใช้ `go()` → `navigate()`

## §3 Layout Shell
- `.sidebar` 232px (`--sidebar-w`) ดำ · โมดูล Sales › "แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่" active + `#sbBadge` = จำนวนรอฉันพิจารณา
- `.shell-bar` 52px (`--shell-h`) · breadcrumb Core › Sales › แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่ · กระดิ่ง `#notifBtn` · user chip (`#ucName` `#ucRole` + `#ucAv` วงกลมรูปคน) → `#userMenu` สลับผู้ใช้ (prototype-only)
- เนื้อหา `#page-content` · overlay host `#overlay-root` · `#drawer` + `#drawerBackdrop` · `#modalBackdrop` > `#modal` · `#toast`

## §4 Page Anatomy
### P-01 รายการ (`renderPage()`)
- `.ph` → `.ph-title` + `.ph-en` · `.ph-sub` + `.ph-badge` (N รายการ · เปิดอยู่ n) + `.ph-badge.is-hot` (รอฉันพิจารณา — ซ่อนเมื่อ 0) · `.ph-actions`: `exportCSV()` · `#btnCreate` → `startWizard()`
- `.list-card` → `.filter-bar`: `#fq` (`onQ()`) · `searchSelectHTML('fst')` สถานะ · `fres` ผลการประเมิน · `fprod` สินค้า · `fsup` Supplier (`initSelects()`) · รีเซ็ต `resetFilters()`
- ตาราง `.table` คอลัมน์ เลขที่ (`.code-strong`) · สินค้า · ผู้ตรวจ (`personInline()`) · วันที่ตรวจ · คะแนนรวม (`recTotal()`) · ผลการประเมิน (`resPill()`) · สถานะเอกสาร (`docPill()`) · ลายเซ็น (`renderSignProgress()`) · ⋮ (`openRowMenu()` → `.row-menu`) · sort `sortTh()` / `sortBy()` · แถวคลิก `rowClick()` → `openView()`
- `pager()` → `.pg-size` (select 10/25/50 `setSize()`) · `.pg-info` · `.pagination` (`goPage()`)
### P-02 สร้าง/แก้ (`renderWizard()` · drawer `.wide`)
- หัว: eyebrow สร้างเอกสารใหม่/แก้ไขเอกสาร · `stepper()` 3 ขั้น (`STEPS`) · ขั้นที่ผ่านคลิกย้อน `goStep()`
- ขั้น 1 `wizMain()` → `.wz-split`: ซ้าย `.wz-card` ① `.wz-grid` ชื่อสินค้า (`searchSelectHTML('fprod')` → `setHead('product')`) · รหัสสินค้า (แสดงตามสินค้า) · Supplier/OEM (`searchSelectHTML('fsup')`) · สถานที่ตรวจ `#fLocation` (`setHeadSoft()`) · วันที่ตรวจ (`bedateHTML()` `#fDate`) · ผู้ตรวจ (แสดง) · ② ให้คะแนนรายการตรวจ `critEditor()` → `.crit-tbl` แถวหัวหมวด + แถวข้อ: ช่องคะแนน `input[name^="sc-"]` (`setScore()`) · หมายเหตุ (`setRemark()`) · `warnNote()` · แถวต่ำกว่าเต็มไม่มีหมายเหตุ `.is-warn-row` · แถวคะแนนรวม `.tot-row` · ขวา `sumCard()` → `.wz-sum` (ผู้ตรวจ · สินค้า · ให้คะแนนแล้ว `#sumN` · คะแนนรวม + ผล (`updateLive()`) · สายอนุมัติ `.wz-chain`)
- ขั้น 2 `wizAttach()` → `.upload-zone` + `#fraFile` (`pickFiles()` · `gateFiles()`) · `removeFile()`
- ขั้น 3 `wizReview()` → `warnNote()` + `.review-card` × 3 (ข้อมูลหลัก · `critTable()` · เอกสารแนบ)
- footer `.dw-footer`: ย้อนกลับ `wizBack()` · ยกเลิก `closeDrawer()` · ถัดไป `#btnNext` (`wizNext()`) / บันทึกแบบร่าง `#btnDraft` (`saveDraft()`) · บันทึกและส่งอนุมัติ `#btnSaveSubmit` (`saveAndSubmit()`)
### P-03 ดู (`renderViewDrawer()` · drawer 920)
- หัว `.doc-ident` · eyebrow · `.dw-title` เลขที่ + `docPill()` · `.dw-sub` สินค้า · Supplier · `.dw-actions` ตามสถานะ + พิมพ์/ดาวน์โหลด `genPdf()` + ปิด
- `.drawer-tabs` (`tabBtn()` · `setTab()`): รายละเอียด `renderDetailTab()` (`viewBanner()` · `kv()` · `critTable()` · `fileRow()`) · PDF Preview `renderPdfTab()` (`.pdf-frame` srcdoc · `fitPdf()`) · ลายเซ็น / อนุมัติ `renderSignTab()` · ประวัติ `renderHistoryTab()`
- footer `.dw-footer` แก้ไขล่าสุด + ปิด

## §5 Component Inventory
| Component | anchor | states |
|---|---|---|
| combobox | `searchSelectHTML()` / `initSearchSelect()` → `.ss-list` (portal `.menu-fixed`) | default · open · filtered · empty · selected (ปุ่มล้าง) · invalid (`.field.is-invalid`) |
| ตัวเลือกวัน พ.ศ. | `bedateHTML()` → `.bedate` · `.bd-pop` (`bdRender()` `bdPick()` `bdClose()`) | placeholder (`.bd-text.is-ph`) · เลือกแล้ว · วันนี้ (`.bd-day.is-today`) · Esc ปิดเฉพาะปฏิทิน |
| ตารางให้คะแนน | `.crit-tbl` | แถวหมวด (สีส้มอ่อน) · แถวข้อ · `.is-warn-row` (ต่ำกว่าเต็มไม่มีหมายเหตุ) · `.tot-row` คะแนนรวม |
| ช่องคะแนน | `input.num[type=number]` (`name="sc-<เลขข้อ>"` min 0 max คะแนนเต็ม step 1) | ว่าง · มีค่า · `.is-bad` (เกินเต็ม/ติดลบ/ทศนิยม/ว่างตอนตรวจ) |
| ผลการประเมิน | `resPill()` → `.pill` | ผ่าน `pill-success` · ผ่านแบบมีเงื่อนไข `pill-warning` · ไม่ผ่าน `pill-danger` · ยังไม่ครบ = — |
| คน | `.emp-chip` / `.person-inline` / `.emp-av` | วงกลมพื้นดำ + icon user (ไม่มี initials) |
| pill สถานะ | `docPill()` → `.pill` | ร่าง `pill-muted` · รออนุมัติ `pill-warning` · อนุมัติแล้ว `pill-success` · ยกเลิก `pill-muted` |
| ลายเซ็น n/N | `renderSignProgress()` → `.sign-prog` `.sp-bar` `.sp-fill` | ร่าง = — |
| ปุ่ม submit | `busyLabel()` | ปกติ · กำลังบันทึก… (disabled) |
| แผงว่าง | `emptyStateHTML()` · `.sub-empty` | ไม่มีรายการ · ค้นไม่เจอ |

## §6 Overlay Registry
| Overlay | ขนาด | เปิด | ปิด | z |
|---|---|---|---|---|
| drawer ดู | 920 | `openView()` / route | ปุ่ม X · ปิด · Esc · mousedown ที่ `#drawerBackdrop` | `--z-drawer` |
| drawer สร้าง/แก้ `.wide` | 1290 | `startWizard()` | เหมือนกัน · กรอกค้าง (`dirty()`) → modal ทิ้งข้อมูล | `--z-drawer` |
| modal ส่งอนุมัติ `.modal.is-lg` | 780 | `openSubmit()` (ร่างที่ให้คะแนนไม่ครบ = ไม่เปิด modal · toast เตือนให้แก้ให้ครบก่อน) | ยกเลิก · Esc · mousedown backdrop (`modalBackdropClick()` — ไม่ปิดถ้าพิมพ์เหตุผล/ความเห็นค้าง) | `--z-modal` |
| modal ตัดสิน / ไม่อนุมัติ / ยกเลิก / ทิ้งข้อมูล | 520 | `openApprove()` `openReject()` `openCancel()` | เหมือนกัน | `--z-modal` |
| row menu `.row-menu` | 180 | `openRowMenu()` | คลิกที่อื่น · scroll | `--z-popover` |
| combobox `.ss-list` · ปฏิทิน `.bd-pop` | — | focus/คลิก | เลือก · คลิกที่อื่น · Esc | `--z-popover` |
| toast `#toast` | — | `showToast()` | หายเอง | `--z-toast` |
| user menu `.user-menu` | — | `toggleUserMenu()` | คลิกที่อื่น | `--z-dropdown` |

## §7 Interaction Spec
- Esc chain: ปฏิทิน (`bdClose()` capture) → combobox (`ssOnKey()`) → modal (`closeModal()`) → drawer (`closeDrawer()`) — e2e S10 ผ่าน
- backdrop: ปิดด้วย `onmousedown` เท่านั้น (#122) — ลากจากในออกนอกไม่ปิด
- ใส่คะแนน/หมายเหตุ: `setScore()` / `setRemark()` แบบ soft (ไม่ rebuild · focus ไม่หลุด) → `updateLive()` อัปเดตคะแนนรวม · ผล · `#sumN` ในการ์ดสรุป
- เลือก combobox/วันที่ → render ใหม่ (`preserveRenderState()` / `restoreRenderState()` คืน scroll/focus)
- validate: `validateMain()` → ช่องแดง + toast · คะแนนไม่ครบ/เกินเต็ม/ติดลบ/ทศนิยม = บล็อก · เตือน (ต่ำกว่าเต็มไม่มีหมายเหตุ) ไม่บล็อก
- พิมพ์/ดาวน์โหลด: `genPdf()` → iframe ซ่อน `.pdf-gen` → หน้าต่างพิมพ์ (title = เลขที่)

## §8 State-Driven UI Matrix
| สถานะ | ปุ่มหัว drawer (ใคร) | ⋮ | ลายเซ็น |
|---|---|---|---|
| draft | ยกเลิก · แก้ไข · ส่งอนุมัติ (เจ้าของ) · ยกเลิกเอกสาร (admin) | ดูรายละเอียด · แก้ไข (เจ้าของ) · พิมพ์ · ยกเลิกเอกสาร | — |
| pending | ไม่อนุมัติ · อนุมัติ (ผู้พิจารณาขั้นปัจจุบัน `canAct()`) · ยกเลิกเอกสาร (เจ้าของ/admin `canCancel()`) | ดูรายละเอียด · พิมพ์ · ยกเลิกเอกสาร | n/N ส้ม |
| approved | — (ล็อก) | ดูรายละเอียด · พิมพ์ | N/N เขียว |
| cancelled | — | ดูรายละเอียด · พิมพ์ | ค้างที่ขั้นเดิม |
คำตัดสินต่อ role (`DECISION_WORDS` · `wordsOf()`): default = อนุมัติ / ไม่อนุมัติ (ยังไม่มี by_role) · ผลการประเมิน (`gradeOf()` · `GRADE`): ≥95 ผ่าน · ≥85 ผ่านแบบมีเงื่อนไข · อื่น ไม่ผ่าน

## §9 Microcopy (verbatim)
### ปุ่ม
สร้างแบบประเมิน · ส่งออก CSV · รีเซ็ต · ถัดไป · ย้อนกลับ · ยกเลิก · บันทึกแบบร่าง · บันทึกและส่งอนุมัติ · ส่งอนุมัติ · แก้ไข · ยกเลิกเอกสาร · อนุมัติ · ไม่อนุมัติ · ดาวน์โหลด PDF · พิมพ์ · ปิด · ทิ้งข้อมูล · กลับไปกรอกต่อ · วันนี้
### toast (ทุก `showToast`)
- ไม่มีการแจ้งเตือนใหม่
- แบบเอกสารนี้ยังไม่เปิดใช้งาน
- แก้ไขได้เฉพาะร่างของตัวเอง
- กรุณากรอกข้อมูลให้ครบถ้วน
- กรุณากรอกข้อมูลให้ครบถ้วน
- บันทึกร่างแล้ว ·
- กรุณากรอกข้อมูลให้ครบถ้วน
- ให้คะแนนไม่ครบ — แก้ไขร่างให้ครบทุกข้อก่อนส่งอนุมัติ
- ส่งอนุมัติแล้ว ·
- ส่งออก
- สลับเป็น
- แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง
### placeholder
- 0
- ค้นหาเลขที่ / สินค้า / Supplier / ผู้ตรวจ
- หมายเหตุ (ถ้ามี)
- เช่น ชื่อโรงงาน / สายการผลิต
- ไม่บังคับ
### ข้อความหน้าจอ (สกัดจาก HTML)
% Loss สูงกว่าเกณฑ์ · (ขั้น · Artwork Rev.02 ยังไม่ใช่ล่าสุด · COA ขาดรุ่นที่ 2 · OEM · กระดาษทิชชู · OEM · บรรจุถุงน้ำตาล · Packaging ยังไม่ครบจำนวน · Shelf Life เหลือ 11 เดือน · Supplier · น้ำตาลพิเศษ · [Lucide] All CDNs failed. Icons จะไม่แสดง but UI ยังใช้งานได้ · ]); if (canCancel(r)) items.push(['x-circle', 'ยกเลิกเอกสาร', · ], ['printer', 'พิมพ์', · ]]; if (isOwner(r) && r.status === 'draft') items.splice(1, 0, ['pencil', 'แก้ไข', · showToast('ไม่มีการแจ้งเตือนใหม่','info') · · อนุมัติแล้ว ล็อกแก้ไข · · เปิดอยู่ · · แจ้งผลถึงผู้ตรวจแล้ว (fra_result_attention) · ก.ค. · ก.พ. · ก.ย. · กรกฎาคม · กระดาษชำระม้วนใหญ่ 3 ชั้น (รุ่นใหม่) · กระดาษเช็ดหน้า 180 แผ่น (รุ่นใหม่) · กรุณากรอกข้อมูลให้ครบถ้วน · กันยายน · กำลังผลิตต่ำกว่าแผน · กำลังเปิดหน้าต่างพิมพ์ · · กิตติ ลองใช้ · กุมภาพันธ์ · ขั้นทดสอบ · ข้อ · ข้อมูลถูกแก้โดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ · ข้อมูลสินค้า/Supplier ไม่ตรงกับเอกสารขอ · ข้อมูลหลักการประเมิน · ข้าม · คลิกเพื่อแนบไฟล์ (เลือกได้หลายไฟล์) · คะแนน · คะแนนต่ำกว่าคะแนนเต็ม ยังไม่มีหมายเหตุ · คะแนนรวม · คะแนนเต็ม · คะแนนไม่สอดคล้องกับหมายเหตุ · คุณไม่มีสิทธิ์ทำรายการนี้ · ค่าเริ่มต้นจากสายอนุมัติ (DOA กลาง) และผังองค์กร · ค้นหา... · ค้นหาสินค้าใหม่ · ค้นหาเลขที่ / สินค้า / Supplier / ผู้ตรวจ · ชนิดไฟล์ไม่รองรับ · ชื่อฟังก์ชัน · ชื่อสินค้า · ซ้ำกับใบประเมินสินค้าเดียวกัน · ซ้ำกับใบประเมินสินค้าเดียวกัน — ใช้ FRA-2569-0002 · ดาวน์โหลด PDF · ต.ค. · ตรวจสอบและยืนยัน · ตัดสระบน-วรรณยุกต์-สระล่าง · ตำแหน่งพิมพ์ล็อตเลื่อน · ตุลาคม · ต้อง · ต้องตรวจซ้ำข้อที่ได้คะแนนต่ำ · ถึง · ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · ที่เก็บชื้น · ทุกผลการประเมิน · ทุกสถานะ · ธ.ค. · ธันวาคม · นภา ตัวอย่างดี · น้ำตาลซองมินิ 5 ก. · น้ำตาลทรายขาว 1 กก. สูตรใหม่ (ถุงซิป) · น้ำตาลทรายแดงออร์แกนิก 500 ก. · น้ำหนักสุทธิต่ำกว่าเกณฑ์ · บริษัท เปเปอร์ ตัวอย่าง จำกัด · บริษัท โอเอ็ม ตัวอย่าง จำกัด · บริษัทตัวอย่าง · บันทึกผิด · บันทึกร่างแล้ว · · ปกรณ์ บริหารงาน · ประวัติ · ประวัติ (append-only) · ประเมินความพร้อมโรงงานก่อนผลิตสินค้าใหม่ ให้คะแนน 26 ข้อ แล้วส่งอนุมัติ · ปิด · ผลการประเมิน · ผู้จัดการทั่วไป · ผู้จัดการฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · ผู้จัดทำ · ผู้ตรวจ · ผู้ประเมิน · ผู้ส่ง · ผู้อนุมัติ · ผ่าน · ผ่าน (95-100) · ผ่านแบบมีเงื่อนไข · ผ่านแบบมีเงื่อนไข (85-94) · ฝ่ายผลิตภัณฑ์และส่งเสริมการค้า · พ.ค. · พ.ย. · พฤ · พฤศจิกายน · พฤษภาคม · พิมพ์ · ม.ค. · มกราคม · มิ.ย. · มิถุนายน · มี.ค. · มีนาคม · ยกเลิก · ยกเลิกเอกสาร · ยกเลิกเอกสาร? · ยกเลิกเอกสารแล้ว · · ยกเลิกแผนผลิตสินค้าใหม่นี้ · ยังไม่มีข้อมูล · ยังไม่มีแบบประเมินความพร้อมโรงงาน · ยังไม่ส่ง · ย้อนกลับ · รหัสสินค้า · รอ อย./เอกสารฮาลาล · รอขั้นก่อนหน้า · รอปรับ Sampling Plan · รอผล · รอพิจารณา · รอยซีลไม่สมบูรณ์บางถุง · รออนุมัติ · รายการ · รายการตรวจ · รายงานผลตรวจล็อตแรก ก.ค. 2569.pdf · รายละเอียด · ร่าง · ลบไฟล์ · ลองปรับคำค้นหรือล้างตัวกรอง · ลักษณะปรากฏไม่สม่ำเสมอ · ลายเซ็น / อนุมัติ · ลำดับการอนุมัติ · ล้างตัวกรอง · วรรณา สมมุติ · วันที่ ........./........./......... · วันที่ตรวจ · ศิริ ดูแลระบบ · ส.ค. · สถานที่ตรวจ · สถานะเอกสาร · สมชาย ทดสอบงาน · สร้าง PDF · สร้างเอกสาร · สร้างเอกสารใหม่ · สร้างแบบประเมิน · สร้างโดย · สลับเป็น · สายการผลิตยังไม่พร้อม · สำนักผู้จัดการ · สิงหาคม · สินค้า · ส่งกลับแก้ไขแล้ว · · ส่งต่อขั้นถัดไป · ส่งต่อขั้นถัดไปแล้ว · · ส่งอนุมัติ · ส่งอนุมัติแล้ว · · ส่งออก · ส่งแล้วแก้ไขไม่ได้ — ถ้าผู้พิจารณาส่งกลับ เอกสารจะกลับเป็นร่างเลขเดิม · ส่งในระบบ · หมวด · หมวด รายการตรวจ คะแนนเต็ม คะแนน หมายเหตุ · หมายเหตุ · หมายเหตุ (ถ้ามี) · หัวหน้าแผนกผลิตภัณฑ์ · ห้างหุ้นส่วนจำกัด ศรีสาธิตโปรดักส์ · อนุมัติ · อนุมัติแบบประเมินนี้ · อนุมัติแบบประเมินแล้ว · อนุมัติแล้ว · อนุมัติแล้ว · · อา · เครื่องชั่งยังไม่สอบเทียบ · เครื่องซีลขัดข้อง · เจ้าหน้าที่ควบคุมเอกสาร · เจ้าหน้าที่ประกันคุณภาพ · เจ้าหน้าที่ผลิตภัณฑ์ · เช่น ชื่อโรงงาน / สายการผลิต · เดือนถัดไป · เด้งกลับบน · เพิ่มเติม · เม.ย. · เมษายน · เรียน · เลขที่ · เลขที่เอกสาร · เลือก "บันทึกเป็น PDF" ในหน้าต่างพิมพ์ · · เลือก Supplier/OEM · เลือกประเทศ · เลือกผู้พิจารณา · เลือกวันที่ · เหตุผลที่ยกเลิก · เอกสาร · เอกสารแนบ · แก้ไขร่าง · แก้ไขล่าสุด · แก้ไขเอกสาร · แก้ไขได้เฉพาะร่างของตัวเอง · แจ้งผู้จัดทำว่าต้องแก้อะไร · แถว จาก · แนบไฟล์เพิ่ม · แนบไฟล์ไม่สำเร็จ กรุณาลองใหม่อีกครั้ง · แบบประเมินความพร้อมโรงงาน · แบบประเมินความพร้อมโรงงานผลิตสินค้าใหม่ · แบบเอกสารนี้ยังไม่เปิดใช้งาน · โรงงานตัวอย่าง สายการผลิตที่ 1 · โรงงานตัวอย่าง สายการผลิตที่ 2 · โรงงานศรีสาธิต อาคาร A · โรงงานศรีสาธิต อาคาร B · โรงงานเปเปอร์ตัวอย่าง สายที่ 1 · โรงงานเปเปอร์ตัวอย่าง สายที่ 2 · ให้คะแนนข้อ 5.1 ไม่สอดคล้องกับหมายเหตุ — ตรวจซ้ำน้ำหนักสุทธิ · ให้คะแนนไม่ครบ — แก้ไขร่างให้ครบทุกข้อก่อนส่งอนุมัติ · ไม่ตรง Spec ต้องแก้ไขก่อนผลิต · ไม่ผ่าน · ไม่พบรายการ · ไม่พบรายการที่ค้นหา · ไม่ยกเลิก · ไม่อนุมัติ · — คุณเป็นผู้พิจารณาเอกสารนี้

## §10 Data Binding & BACKEND anchors
| mock / hook ใน HTML | ระบบจริง | FRD |
|---|---|---|
| `RECS` · `mkRec()` · `persist()` | API-01..04 | 03 FN-01/02/09 |
| `MOCK_DOA_RESOLVED` · `resolveDoa()` (DOA-ENGINE-HOOK) | API-05/06 `GET /doa/resolve` | FN-03 |
| `confirmSubmit()` · `confirmApprove()` · `confirmReason()` | API-06/07/08 | FN-03..06 |
| `docPrintData()` · `DOC_TPL` | API-09 server render | FN-07 |
| `DOC.active` | F-DOCCFG status | FN-02 |
| ENG-DOC-NUM (comment ใน `persist()`) · ENG-NOTIFY (fra_cancelled · fra_result_attention ใน `confirmApprove()`) | engine | FN-02 · FN-08 |
| `EMP` · `SUPPLIERS` · `PRODUCTS` | Employee · Vendor · Product (อ่าน) | 04 snapshot |
| `CHECKLIST` · `ITEMS` · `GRADE` | FactoryReadinessTemplate (config) API-12 | FN-01 |
| `totalOf()` · `gradeOf()` · `recResult()` | server คำนวณ | FN-10 |
| `exportCSV()` | API-10 | FN-09 |

## §11 Traceability + Drift Log
| Brief | FRD | HTML anchor |
|---|---|---|
| §4 P-01 | 01_UI P-01 · API-01/10 | `renderPage()` |
| §4 P-02 | 01_UI P-02 · API-03/04/12 | `renderWizard()` |
| §4 P-03 | 01_UI P-03 · API-02/05..09 | `renderViewDrawer()` |
| §6 modal | M-01..05 | `renderModal()` |
| §8 | 05 §5.2/§5.3 | `canSee()` `canAct()` `canCancel()` |
### ⚠️ Drift Log
| รายการ | ชนิด | หมายเหตุ |
|---|---|---|
| `window.__QA__` · `switchPersona()` · `S.sim` · `commitRejected()` | HTML-only (prototype) | ลบได้ในระบบจริง |
| สถานะ `rejected` | ไม่มีทั้งสองฝั่ง | ไม่อนุมัติ = draft (LD-01) |
| ไม่มี business drift | — | — |

## §12 Diff จากเวอร์ชันก่อน
— ไม่มีใน HTML นี้ (เวอร์ชันแรก)

## §13 💡 ข้อเสนอ (ไม่ใช่ AS-BUILT)
- หน้าตั้งค่าแม่แบบรายการตรวจ/เกณฑ์ผล (OQ-05 · Phase 2)
- ขั้นตอนติดตามแก้ไขข้อที่ได้คะแนนต่ำหลังผลไม่ผ่าน/มีเงื่อนไข (OQ-06)
