# AI Test Cases — F-TMP-005 Feasibility Product (Tissue)

ชุดทดสอบสำหรับ AI agent (browser-use/vision) รันบน prototype `feature.html` — anchor = ข้อความที่เห็นบนจอ (ตัวหนา) · ข้อมูลตัวอย่างทั้งหมดเป็นข้อมูลสมมติ · เคสที่ติด `[AI-DEFAULT]` = เกณฑ์มาจากมติที่ AI ตัดสินแทน (รอลูกค้าเซ็นยืนยัน OQ-02) ถ้า fail อาจแปลว่ามติผิด ไม่ใช่โค้ดผิด · html-generator ที่ติดตั้ง = v9.4

## Meta
| Field | Value |
|---|---|
| Feature ID | F-TMP-005 |
| ชื่อ | Feasibility Product (Tissue) (FM-PRO-02) |
| เวอร์ชัน | v1.0 (2026-10-11) |
| App entry | feature.html |
| Routes | `#/fpt` · `#/fpt/create` · `#/fpt/edit/:id` · `#/fpt/view/:id` |
| ที่มา | FRD_F-TMP-005_Pack (FULL) · BRD-TMP-005-001 · HTML · DECISIONS.lock |
| จำนวนเคส | 53 |
| ตัวสลับผู้ใช้ | มุมขวาบน: ปรียา ตัวอย่างดี (ผู้นำเสนอ · E01) · สมชาย ทดสอบงาน (ผู้ตรวจสอบ · E02) · วรรณา สมมุติ (ผู้อนุมัติ · E03) · มานพ ช่องทางขาย (คนนอกสาย · E05) · ศิริ ดูแลระบบ (admin · E08) · หรือ `__QA__.setMe(id)` |

## Coverage
| group | เคส | สูง/กลาง/ต่ำ |
|---|---|---|
| รายการ | 8 | 1/4/3 |
| สร้าง | 8 | 4/1/3 |
| ตรวจข้อมูล | 8 | 3/5/0 |
| ส่งอนุมัติ | 4 | 1/2/1 |
| อนุมัติ | 5 | 3/1/1 |
| ไม่อนุมัติ | 2 | 2/0/0 |
| ยกเลิก | 3 | 0/3/0 |
| สิทธิ์ | 4 | 3/1/0 |
| PDF | 5 | 1/2/2 |
| ขอบ | 2 | 0/0/2 |
| ล็อกมติ | 2 | 0/0/2 |
| ข้ามโมดูล | 2 | 0/0/2 |

## Coverage Ledger
### AC (06_TESTS)
| item | cases |
|---|---|
| AC-01 | TC-C01 |
| AC-02 | TC-V01 |
| AC-03 | TC-C01 |
| AC-04 | TC-C01 |
| AC-05 | TC-C02 |
| AC-06 | TC-C03 |
| AC-07 | TC-C04 |
| AC-08 | TC-L07, TC-C03, TC-A03 |
| AC-09 | TC-V02, TC-V03, TC-V04, TC-V05, TC-V06 |
| AC-10 | TC-S01 |
| AC-11 | TC-A01, TC-A02 |
| AC-12 | TC-C05, TC-R01 |
| AC-13 | TC-D01, TC-D04 |
| AC-14 | TC-X01, TC-X02 |
| AC-15 | TC-L01, TC-L08, TC-P04, TC-E01 |
| AC-16 | TC-D02, TC-D05 |
### Business Rules (05_RULES)
| rule | cases |
|---|---|
| BR-001 | TC-C01 |
| BR-002 | TC-C01 |
| BR-003 | TC-C02, TC-C04, TC-D03 |
| BR-004 | TC-C04 |
| BR-005 | TC-C02, TC-C07 |
| BR-006 | TC-C03 |
| BR-008 | TC-V02 |
| BR-009 | TC-V04 |
| BR-011 | TC-V06 |
| BR-013 | TC-C05, TC-D01 |
| BR-014 | TC-D01 |
| BR-015 | TC-L01, TC-P01 |
| BR-016 | TC-P02, TC-D01 |
| BR-018 | TC-X03 |
| BR-019 | TC-D02, TC-D05 |
| BR-020 | TC-K01 |
| BR-DOA-01 | TC-S01 |
| BR-DOA-02 | TC-S01 |
| BR-DOA-03 | TC-R01 |
| BR-DOA-04 | TC-S02 |
| BR-007 ไม่มีราคา = "-" | TC-C02 (Mail/GT ว่าง) · TC-D01 |
| BR-012 snapshot master | TC-C01 (ค่าเริ่มสเปก) |
| BR-017 ออกเลขครั้งแรก | TC-C01 |
| BR-DOA-05 | — ข้าม (ไม่มีวงเงิน DEC-03) |
### Validation
| VR | cases |
|---|---|
| VR-001 | TC-V01, TC-V06 |
| VR-002 | TC-V01, TC-V02, TC-V03 |
| VR-003 | TC-V04 |
| VR-004 | TC-V05, TC-V08 |
| VR-005 | TC-S03 |
| VR-006 | TC-R02 |
| VW-001 | TC-L07, TC-C03, TC-A03 |
| VW-002 | TC-V07 |
### Edge Cases
| EC | cases / สถานะ |
|---|---|
| EC-001 ไม่มีราคาบางช่องทาง | TC-C02 · TC-D01 |
| EC-002 ราคาออนไลน์ 0 | TC-V07 |
| EC-003 Price = 0 | TC-V07 (ขนส่ง % = 0) |
| EC-004 Net receive ≤ 0 | TC-V07 |
| EC-005 เกินหน้า | — PDF ยาว ดูแบบพิมพ์ long-17rows |
| EC-006 ผู้นำเสนอ = ผู้ตรวจสอบ | TC-S02 |
| EC-007 DOA แก้ระหว่างรอ | — ข้าม (ทดสอบระดับ API) |
| EC-008 stale/ล้ม | TC-S04 |
| EC-009 doc_type ปิด | TC-E01 |
| EC-011 master เปลี่ยนภายหลัง | — ข้าม (ทดสอบระดับ API) |
| EC-012 เปลี่ยนตาราง A→B | TC-C04 |
| EC-013 In-store เว้นว่าง | TC-C07 |
| EC-014 ไม่ลอกสูตรผิด | TC-C02, TC-C04 |
### Error Codes
| error | cases |
|---|---|
| NOT_FOUND | TC-P01, TC-P02 |
| NOT_CURRENT_APPROVER | TC-A04 |
| NOT_OWNER / NOT_DRAFT | TC-P03 (UI ไม่มีปุ่ม — 403/409 ทดสอบระดับ API) |
| NOT_CANCELLABLE | TC-X03 |
| STALE | TC-S04 |
| DOC_TYPE_INACTIVE | TC-E01 |
| ASSIGNEE_REQUIRED | TC-S03 |
| SELF_APPROVAL | TC-S02 |
| REASON_REQUIRED | TC-R02 |
| NEGATIVE_VALUE / PCT_RANGE / UNIT_ZERO | TC-V02 |
| SPEC_SHAPE | TC-V03 |
| DUP_PRODUCT | TC-V04 |
| DUP_CHANNEL | TC-V05 |
| NO_CHANNEL | TC-V08 |
| EFFECTIVE_ORDER | TC-V06 |
| VALIDATION | TC-V01 |
### Permission Matrix (role × action)
| cell | cases |
|---|---|
| ผู้พิจารณา ดูร่างคนอื่น = deny | TC-P01 |
| คนนอกสาย ดูใบ = deny | TC-P02 |
| admin ดูทั้งหมด + ต้นทุน = allow | TC-P04 |
| ไม่ใช่ขั้นปัจจุบัน ตัดสิน = deny | TC-A04 |
| ไม่ใช่เจ้าของ แก้ = deny | TC-P03 |
| เจ้าของ ยกเลิก = allow | TC-X01 |
| admin ยกเลิก = allow | TC-X02 |
| ผู้นำเสนอ เลือกตัวเอง = deny | TC-S02 |
### Cross-Module (XT — 06_TESTS §6.9)
| XT | Downstream | Case |
|---|---|---|
| XT-01 | ENG-NOTIFY fpt_cancelled | TC-X02 |
| XT-02 | ENG-DOC-STORE | TC-XT01 |
| XT-03 | ไม่ยิง fpt.approved | TC-XT02, TC-K01 |
### Scope Lock (DEC — 07 §7.0)
| DEC | ข้อยืนยัน (ย่อ) | Case verify |
|---|---|---|
| DEC-01 | ไม่เปลี่ยนค่า | TC-A02, TC-K01 |
| DEC-02 | ไม่ส่งต่อ | TC-K01, TC-XT02 |
| DEC-03 | DOA 2 ขั้น dynamic | TC-S01, TC-D02 |
| DEC-04 | สูตร/config/บล็อก-เตือน | TC-C01, TC-C02, TC-C04, TC-V02 |
| DEC-05 | สินค้าไม่จำกัด PDF≥3 | TC-D01 |
| DEC-06 | ช่องทางไม่จำกัด PDF≥10 | TC-D01 |
| DEC-07 | 1:1 | TC-D01, TC-K02 |
| DEC-08 | ลายเซ็นแถวล่าง | TC-A01, TC-D02 |
| DEC-09 | ไม่อนุมัติ=ร่าง · ยกเลิก | TC-C05, TC-R01, TC-X01 |
| DEC-10 | การมองเห็น | TC-P01 |
| DEC-11 | ออกเลขครั้งแรก FPT | TC-C01 |
| DEC-12 | แนบ/CSV | TC-L08, TC-C08 |
| DEC-13 | Margin เทียบ TP ใหม่ | TC-C02, TC-D03 |
| DEC-14 | THB/unit ÷ units/ctn | TC-D03 |
| DEC-15 | Margin ออนไลน์ | TC-C04 |
| DEC-16 | TP ของสินค้าที่ผูก | TC-C04 |
| DEC-17 | ค่าขนส่งจาก Freight | TC-C04 |
| DEC-18 | ตัวหาร 0 | TC-V07 |
| DEC-19 | สูตรเดียวทุกแถว | TC-C03 |
| DEC-20 | คันรถกระบะแสดงอย่างเดียว | TC-C03 |
| DEC-21 | วันมีผลชุดเดียว | TC-V06 |
| DEC-22 | ช่องไม่บังคับ | TC-K02 |
| DEC-23 | GP Baht หลังหัก | TC-K02 |
| DEC-24 | คำสะกด | TC-K02 |
| DEC-25 | ติดลบ/เตือน | TC-C03 |
| DEC-26 | ต้นทุนไม่พิมพ์ | TC-P02 |
### Coverage Manifest (FRD §0.12)
| แถว | cases |
|---|---|
| ช่องหัว F001–F006 | TC-C01, TC-V06 |
| ช่องสินค้า F007–F097 | TC-C01, TC-C02, TC-C03 |
| ช่องช่องทาง F098–F126 | TC-C04, TC-K02 |
| สูตร · ค่าคงที่ | TC-C01..C04 |
| ข้อมูลขัดกัน (VALID) | TC-C02, TC-C04, TC-V07 |
| ลงนาม S1–S3 | TC-D02 |
| BRD S-01..S-11 | ครอบใน AC ข้างบน |
| BR/VR/EC | ข้างบน |
| DEC-01..26 | ข้างบน |
| declaration | TC-S01 (DOA) · TC-X02 (NTF) · TC-C01 (DOCCFG เลข FPT) |
| หน้าจอ P-01..03 · M-01..05 | TC-L*, TC-C*, TC-S01, TC-A01, TC-R01, TC-X01, TC-C06 |

## Data Sets
| ชุด | ฟิลด์ | ค่า |
|---|---|---|
| A (ถูก · ตาราง A) | ปีราคา / วันมีผล / สินค้า / %Loss / Parent roll Cost / Elec · Labour · Packaging · Conฯ · Dep. / Transfer Price ปัจจุบัน · ใหม่ / Pack Per Carton | 2027 / 1 ม.ค. 2570 → 1 มี.ค. 2570 / TS-DEMO-1002 Beta Care 200'sx12x12 / 7 / 26150.69 / 19.11 · 29.33 · 141.58 · 4.27 · 15.67 / 525 · 525 / 12 → Total Cost 488.16 · Margin 36.84 |
| A + MT | RSP Normal · GP · ขนส่ง WPP-DC / RSP In-store / RSP Mail | 105 · 35 · 20 / 95 / 89 → Net receive 745.42 · 672.52 · 600.52 |
| GT | สินค้า TS-DEMO-1001 · ต้นทุน Elec 7.93 · Labour 12.17 · Packaging 44.75 · Conฯ 1.77 · Dep. 15.67 · Parent roll Cost 26150.69 · %Loss 7 · TP ใหม่ 210 · Pack 60 / Step 1 · Step 2 · คันรถใหญ่ · WPP-WH · WH-Cust. | 300 · 275 · 235 · 20 · 50 |
| B (ออนไลน์) | สินค้า TS-DEMO-3001 · Parent roll Cost 25169.45 · %Loss 12 · Core 14.97 · Elec 9.80 · Labour 9.57 · Packaging 19.32 · Conฯ 0.78 · Dep. 12.91 · Freight 32 · TP ใหม่ 320 · Pack 4 / Shopee PC. | 4 · 165 · 25 · 4.77 · 1.07 |
| D (ว่าง) | | ไม่กรอกอะไร |
| E (เหตุผล) | | ต้นทุนไม่เป็นปัจจุบัน · บันทึกผิด · ทำ Feasibility ใหม่แทนแล้ว |
### ไฟล์ทดสอบ (Files)
| ไฟล์ | ใช้ |
|---|---|
| photo.pdf | ไฟล์ประกอบ |
| bad-file.exe | ชนิดไม่รองรับ |

## Test Cases

### กลุ่ม: รายการ

#### TC-L01 — รายการแสดงตามสิทธิ์ของผู้นำเสนอ
- group: รายการ · ความสำคัญ: สูง · trace: AC-15 / FN-09 / BR-015 (auto: e2e S2)
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=10 ใบ (ข้อมูลสมมติ) · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เห็นเฉพาะใบของตัวเอง ไม่เห็นร่างของคนอื่น

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY หัวตาราง | — | มีคอลัมน์ **เลขที่** **ปีราคา** **ผู้นำเสนอ** **สินค้า** **ช่องทางออนไลน์** **Margin ติดลบ** **วันที่จัดทำ** **สถานะเอกสาร** **ลายเซ็น** | ☐ |
| 3 | VERIFY ไม่มีแถว FPT-2569-0009 | — | ไม่พบร่างของ กิตติ ลองใช้ | ☐ |

#### TC-L02 — ค้นหาด้วยเลขที่
- group: รายการ · ความสำคัญ: กลาง · trace: FN-09 / API-01
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เหลือแถวเดียวตรงคำค้น

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | TYPE → ช่องค้นหา **ค้นหาเลขที่ / ผู้นำเสนอ / สินค้า / ช่องทาง** | FPT-2569-0003 | เหลือ 1 แถว **FPT-2569-0003** | ☐ |

#### TC-L03 — ค้นหาด้วยชื่อช่องทาง
- group: รายการ · ความสำคัญ: ต่ำ · trace: FN-09
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เจอใบที่มีช่องทางนั้น

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | TYPE → ช่องค้นหา | Makro pro | เหลือเฉพาะใบที่มีช่องทาง Makro pro | ☐ |

#### TC-L04 — กรองสถานะ = อนุมัติแล้ว
- group: รายการ · ความสำคัญ: กลาง · trace: FN-09
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เหลือเฉพาะใบอนุมัติแล้ว

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | SELECT ตัวกรอง **ทุกสถานะ** → **อนุมัติแล้ว** | — | ทุกแถวมี pill **อนุมัติแล้ว** | ☐ |

#### TC-L05 — กรองปีราคา แล้วรีเซ็ต
- group: รายการ · ความสำคัญ: กลาง · trace: FN-09
- actor (role): admin
- Setup: role=admin (ศิริ ดูแลระบบ · `__QA__.setMe('E08')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: กรองได้และรีเซ็ตกลับครบ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **ศิริ ดูแลระบบ** | — | ชื่อมุมขวาบนเป็น **ศิริ ดูแลระบบ** | ☐ |
| 3 | SELECT ตัวกรอง **ทุกปีราคา** → **ปีราคา 2026** | — | ทุกแถวคอลัมน์ปีราคาเป็น 2026 | ☐ |
| 4 | CLICK **รีเซ็ต** | — | รายการกลับมาครบ | ☐ |

#### TC-L06 — แบ่งหน้า 10/25/50
- group: รายการ · ความสำคัญ: ต่ำ · trace: U6
- actor (role): admin
- Setup: role=admin (ศิริ ดูแลระบบ · `__QA__.setMe('E08')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เปลี่ยนจำนวนต่อหน้าได้

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **ศิริ ดูแลระบบ** | — | ชื่อมุมขวาบนเป็น **ศิริ ดูแลระบบ** | ☐ |
| 3 | SELECT **แสดงต่อหน้า** | 10 | ตารางแสดงไม่เกิน 10 แถว · มีปุ่มเลขหน้า | ☐ |

#### TC-L07 — ป้าย Margin ติดลบในรายการ
- group: รายการ · ความสำคัญ: กลาง · trace: AC-08 / VW-001
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ใบที่มี Margin ติดลบแสดงตัวเลขแดง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY คอลัมน์ **Margin ติดลบ** ของแถว FPT-2569-0001 | — | ป้ายตัวเลขแดงมากกว่า 0 | ☐ |

#### TC-L08 — ส่งออก CSV
- group: รายการ · ความสำคัญ: ต่ำ · trace: AC-15 / FN-09 / DEC-12
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ได้ไฟล์ CSV ไม่มีคอลัมน์ต้นทุน

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **ส่งออก CSV** | — | ดาวน์โหลด feasibility-product-tissue.csv · toast ส่งออก n แถว | ☐ |

### กลุ่ม: สร้าง

#### TC-C01 — สร้างสินค้าตาราง A และคำนวณต้นทุน
- group: สร้าง · ความสำคัญ: สูง · trace: AC-01 / AC-03 / AC-04 / FN-01 / FN-02 / BR-001 / BR-002 / DEC-11
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A
- ผ่านเมื่อ: บันทึกได้เลข FPT และตัวเลขคำนวณตรง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | CLICK **ถัดไป** | — | stepper **เอกสารแนบ** | ☐ |
| 10 | CLICK **ถัดไป** | — | stepper **ตรวจสอบและยืนยัน** | ☐ |
| 11 | CLICK **บันทึกแบบร่าง** | — | toast **บันทึกร่างแล้ว** · มีแถวใหม่ pill **ร่าง** | ☐ |

#### TC-C02 — ราคา Modern Trade คำนวณ Net receive / Margin
- group: สร้าง · ความสำคัญ: สูง · trace: AC-05 / BR-003 / BR-005 / DEC-13
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A + MT
- ผ่านเมื่อ: ตัวเลข MT ตรงสูตร

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | CLICK แท็บย่อย **Modern Trade** → TYPE **RSP In-vat / pack** · **GP** · **ขนส่ง WPP-DC** (Normal) | 105 · 35 · 20 | ป้าย **Net Ex-vat/Ctn** 765.42 · **Net receive** 745.42 · **Margin** 220.42 · 29.57% | ☐ |
| 10 | TYPE → In-store **RSP In-vat / pack** (เว้น GP) | 95 | In-store Net receive 672.52 · Margin 147.52 (ใช้ GP ของ Normal) | ☐ |
| 11 | TYPE → Mail **RSP In-vat / pack** | 89 | ป้าย **Compensate per pack** 6.00 · **Compensate per Carton** 72.00 · Net receive 600.52 · Margin 75.52 | ☐ |

#### TC-C03 — ราคา General Trade และ Margin ติดลบ [AI-DEFAULT]
- group: สร้าง · ความสำคัญ: สูง · trace: AC-06 / AC-08 / BR-006 / VW-001 / DEC-25
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด GT
- ผ่านเมื่อ: Margin Step 2 ติดลบแดง แต่บันทึกได้

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Alpha Soft 200'sx60 | สเปกขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ต้นทุน + Transfer Price ใหม่ 210 · Pack Per Carton 60 | ตามชุดข้อมูล | Total Cost 197.50 · Margin 12.50 | ☐ |
| 8 | CLICK แท็บย่อย **General Trade** → TYPE Step 1 · Step 2 · คันรถใหญ่ · **ค่าขนส่ง WPP-WH** · **ค่าขนส่ง WH-Cust.** | 300 · 275 · 235 · 20 · 50 | Net 230.00 / 205.00 / 215.00 · Margin 20.00 · (5.00) แดง · 5.00 | ☐ |
| 9 | VERIFY แถบเตือนในแถว | — | แถบ **Margin ติดลบ** GT Step 2 — บันทึกได้ | ☐ |

#### TC-C04 — สร้างสินค้าออนไลน์และช่องทาง [AI-DEFAULT]
- group: สร้าง · ความสำคัญ: สูง · trace: AC-07 / BR-003 / BR-004 / DEC-15 / DEC-16 / DEC-17
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด B
- ผ่านเมื่อ: Net receive / Margin ช่องทางตรงสูตร

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | CLICK **ช่องทางออนไลน์ (ตาราง B)** | — | แท็บย่อยมี **ช่องทางออนไลน์** | ☐ |
| 7 | SELECT ช่อง **Code / Description** | IR 2 ply Delta 275 m.x3x4 | สเปกขึ้นค่าเริ่ม Length 275 | ☐ |
| 8 | TYPE → ต้นทุนตามชุด B · Freight 32 · Transfer Price ใหม่ 320 · Pack Per Carton 4 | ตามชุดข้อมูล | Total Cost 316.33 · Margin 3.67 · 1.15% | ☐ |
| 9 | CLICK แท็บย่อย **ช่องทางออนไลน์** → กางแถวช่องทาง → SELECT **Channel** · TYPE Pack Per Carton · Online Per 1 Pc. · GP · ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ · ค่าโครงสร้างพื้นฐานแพลตฟอร์ม | Shopee · 4 · 165 · 25 · 4.77 · 1.07 | ป้าย **Price (EX-VAT)** 115.65 · ขนส่ง 8.00 · 6.92% · **Net receive** 101.67 · **Margin** 21.67 · 21.31% | ☐ |
| 10 | CLICK **เพิ่มช่องทาง** | — | แถวช่องทางที่ 2 กางรอกรอก | ☐ |

#### TC-C05 — ตัวกรอกต่อจากร่างที่ถูกส่งกลับ
- group: สร้าง · ความสำคัญ: กลาง · trace: AC-12 / DEC-09 / BR-013
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: แก้แล้วบันทึกได้ เลขเดิม

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | VERIFY แถบ | — | แถบ **ถูกส่งกลับแก้ไข** + เหตุผล | ☐ |
| 4 | CLICK **แก้ไข** | — | drawer หัวข้อ **FPT-2569-0008** | ☐ |
| 5 | CLICK **ถัดไป** ×2 → CLICK **บันทึกแบบร่าง** | — | toast **บันทึกร่างแล้ว** · เลขที่เดิม | ☐ |

#### TC-C06 — ทิ้งข้อมูลที่กรอกค้าง
- group: สร้าง · ความสำคัญ: ต่ำ · trace: U9
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ถามยืนยันก่อนปิด

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | CLICK ปุ่มปิด (X) | — | modal **ทิ้งข้อมูลที่กรอกไว้?** | ☐ |
| 5 | CLICK **ทิ้งข้อมูล** | — | drawer ปิด | ☐ |

#### TC-C07 — In-store เว้นว่างใช้ค่า Normal
- group: สร้าง · ความสำคัญ: ต่ำ · trace: BR-005 / EC-013
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A + MT
- ผ่านเมื่อ: placeholder "= Normal …"

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | CLICK แท็บย่อย **Modern Trade** → TYPE Normal GP | 35 | ช่อง GP ของ In-store แสดง placeholder **= Normal 35** | ☐ |

#### TC-C08 — แนบไฟล์
- group: สร้าง · ความสำคัญ: ต่ำ · trace: DEC-12
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=photo.pdf
- Start: OPEN `#/fpt`
- ชุดข้อมูล: photo.pdf
- ผ่านเมื่อ: แนบได้ · ไฟล์ผิดชนิดถูกปฏิเสธ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | CLICK **ถัดไป** | — | stepper **เอกสารแนบ** | ☐ |
| 10 | UPLOAD ไฟล์ | photo.pdf | แสดงแถวไฟล์ photo.pdf | ☐ |
| 11 | UPLOAD ไฟล์ | bad-file.exe | toast ชนิดไฟล์ไม่รองรับ | ☐ |

### กลุ่ม: ตรวจข้อมูล

#### TC-V01 — กดถัดไปตอนว่าง
- group: ตรวจข้อมูล · ความสำคัญ: สูง · trace: AC-02 / VR-001 / VR-002 / VALIDATION
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด D
- ผ่านเมื่อ: บล็อกพร้อมช่องแดง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | CLICK **ถัดไป** | — | toast **กรุณากรอกข้อมูลให้ครบถ้วน** · ช่องวันมีผลแดง · แถวสินค้าแรกกางพร้อม **กรอกช่องที่มี * ให้ครบ** | ☐ |

#### TC-V02 — ค่าติดลบ / % เกิน / หน่วยเป็นศูนย์ [AI-DEFAULT]
- group: ตรวจข้อมูล · ความสำคัญ: สูง · trace: AC-09 / BR-008 / VR-002 / NEGATIVE_VALUE / PCT_RANGE / UNIT_ZERO
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | TYPE → ช่อง **%Loss** | 120 | — | ☐ |
| 10 | CLICK **ถัดไป** | — | ข้อความ **ค่าติดลบ / % ต้องน้อยกว่า 100 / หน่วยต้องมากกว่า 0** | ☐ |

#### TC-V03 — ไม่มี Length และไม่มี L+Sheets [AI-DEFAULT]
- group: ตรวจข้อมูล · ความสำคัญ: กลาง · trace: AC-09 / VR-002 / SPEC_SHAPE
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | TYPE → ช่อง **Sheets (แผ่น)** | 0 | — | ☐ |
| 10 | CLICK **ถัดไป** | — | ข้อความ **ระบุ Length (สินค้าม้วน) หรือ L + Sheets (สินค้าแผ่น)** | ☐ |

#### TC-V04 — สินค้าซ้ำในตารางเดียวกัน [AI-DEFAULT]
- group: ตรวจข้อมูล · ความสำคัญ: สูง · trace: AC-09 / BR-009 / VR-003 / DUP_PRODUCT
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด A ×2
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | SELECT ช่อง **Code / Description** | Beta Care 200'sx12x12 | ป้าย **Brand** Brand Beta · **Category** Pop up 1 ply · GSM 17 · PLY 1 · W 10 · L 20 · Sheets 200 · units/ctn 144 ขึ้นค่าเริ่ม | ☐ |
| 7 | TYPE → ช่อง **%Loss** · **Parent roll Cost (บาท/ตัน)** · Elec · Labour · Packaging · Conฯ · Dep. | 7 · 26150.69 · 19.11 · 29.33 · 141.58 · 4.27 · 15.67 | ป้าย **Total Cost** 488.16 · Net Weight 9.792 · Yield 94 | ☐ |
| 8 | CLICK แท็บย่อย **Transfer Price** → TYPE ช่อง Transfer Price ปัจจุบัน / ใหม่ / **Pack Per Carton** | 525 · 525 · 12 | ป้าย **THB/unit** 3.65 · Margin 36.84 · 7.02% | ☐ |
| 9 | CLICK **เพิ่มสินค้า MT / GT** → เลือกสินค้าเดียวกัน + กรอกครบ | Beta Care 200'sx12x12 | — | ☐ |
| 10 | CLICK **ถัดไป** | — | ข้อความ **ซ้ำในตาราง** | ☐ |

#### TC-V05 — ช่องทาง+หน่วยขายซ้ำ [AI-DEFAULT]
- group: ตรวจข้อมูล · ความสำคัญ: กลาง · trace: AC-09 / VR-004 / DUP_CHANNEL
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด B
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | TYPE สร้างสินค้าออนไลน์ 2 ช่องทาง Shopee PC. ซ้ำกัน | Shopee · PC. ×2 | — | ☐ |
| 7 | CLICK **ถัดไป** | — | ข้อความ **ซ้ำในสินค้านี้** | ☐ |

#### TC-V06 — วันมีผลใหม่ก่อนปัจจุบัน
- group: ตรวจข้อมูล · ความสำคัญ: กลาง · trace: AC-09 / VR-001 / BR-011 / EFFECTIVE_ORDER / DEC-21
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 มี.ค. 2570 | — | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 ม.ค. 2570 | — | ☐ |
| 5 | CLICK **ถัดไป** | — | ข้อความ **วันมีผลราคาใหม่ต้องไม่ก่อนราคาปัจจุบัน** | ☐ |

#### TC-V07 — ช่องทางออนไลน์ราคา 0
- group: ตรวจข้อมูล · ความสำคัญ: กลาง · trace: VW-002 / DEC-18 / EC-002
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด B
- ผ่านเมื่อ: เตือนแต่บันทึกได้

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | TYPE สร้างช่องทาง Makro pro PC. Online Per 1 Pc. = 0 | 0 | แถบ **ยังไม่มีราคาขาย** · Net receive ติดลบ | ☐ |

#### TC-V08 — สินค้าออนไลน์ต้องมีช่องทาง
- group: ตรวจข้อมูล · ความสำคัญ: กลาง · trace: VR-004 / NO_CHANNEL
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด B
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | TYPE → ช่อง **ปีราคา (Transfer Price 2027)** | 2027 | ช่องแสดง 2027 | ☐ |
| 4 | SELECT ช่อง **มีผล Transfer Price ปัจจุบัน** | 1 ม.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 5 | SELECT ช่อง **มีผล Transfer Price ใหม่ (ใช้คิด Margin)** | 1 มี.ค. 2570 | ช่องแสดงวันที่ที่เลือก | ☐ |
| 6 | TYPE สร้างสินค้าออนไลน์ แล้วเว้นช่องทางทุกช่อง | — | — | ☐ |
| 7 | CLICK **ถัดไป** | — | ข้อความ **กรอกช่องที่มี * ของช่องทางให้ครบ** | ☐ |

### กลุ่ม: ส่งอนุมัติ

#### TC-S01 — ส่งอนุมัติ — slot ตามขั้น DOA
- group: ส่งอนุมัติ · ความสำคัญ: สูง · trace: AC-10 / FN-03 / BR-DOA-01 / BR-DOA-02 / DEC-03
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ส่งได้ สถานะรออนุมัติ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ส่งอนุมัติ** | — | modal **ส่งอนุมัติ?** มีแถว ผู้ตรวจสอบ · ผู้อนุมัติ | ☐ |
| 4 | CLICK **ส่งอนุมัติ** ใน modal | — | toast **ส่งอนุมัติแล้ว** · pill **รออนุมัติ** | ☐ |

#### TC-S02 — เลือกตัวเองเป็นผู้พิจารณาไม่ได้
- group: ส่งอนุมัติ · ความสำคัญ: กลาง · trace: BR-DOA-04 / SELF_APPROVAL / EC-006 / TC-D06
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่มีชื่อตัวเองในรายชื่อ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ส่งอนุมัติ** → CLICK ช่องผู้พิจารณาขั้น 1 | — | รายชื่อไม่มี ปรียา ตัวอย่างดี | ☐ |

#### TC-S03 — ไม่เลือกผู้พิจารณา
- group: ส่งอนุมัติ · ความสำคัญ: กลาง · trace: VR-005 / ASSIGNEE_REQUIRED
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ส่งอนุมัติ** → ล้างช่องผู้พิจารณาขั้น 1 → CLICK **ส่งอนุมัติ** ใน modal | — | ข้อความ **กรุณาเลือกผู้พิจารณา** | ☐ |

#### TC-S04 — ส่งไม่สำเร็จ (จำลอง API ล้ม)
- group: ส่งอนุมัติ · ความสำคัญ: ต่ำ · trace: EC-008 / STALE (auto: e2e S9)
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: (ต้อง simulate)
- ผ่านเมื่อ: สถานะไม่เปลี่ยน

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ส่งอนุมัติ** (หลัง `__QA__.sim('error')`) | — | toast **ทำรายการไม่สำเร็จ กรุณาลองใหม่อีกครั้ง** · ยังเป็นร่าง | ☐ |

### กลุ่ม: อนุมัติ

#### TC-A01 — ผู้ตรวจสอบตรวจสอบแล้ว
- group: อนุมัติ · ความสำคัญ: สูง · trace: AC-11 / FN-04 / DEC-08
- actor (role): ผู้ตรวจสอบ
- Setup: role=checker (สมชาย ทดสอบงาน · `__QA__.setMe('E02')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไปขั้น 2

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **สมชาย ทดสอบงาน** | — | ชื่อมุมขวาบนเป็น **สมชาย ทดสอบงาน** | ☐ |
| 3 | CLICK แถว **FPT-2569-0006** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0006** | ☐ |
| 4 | CLICK **ตรวจสอบแล้ว** | — | modal ยืนยัน | ☐ |
| 5 | CLICK **ตรวจสอบแล้ว** ใน modal | — | toast **ส่งต่อขั้นถัดไปแล้ว** · ยัง **รออนุมัติ** | ☐ |

#### TC-A02 — ผู้อนุมัติอนุมัติ
- group: อนุมัติ · ความสำคัญ: สูง · trace: AC-11 / FN-04 / DEC-01
- actor (role): ผู้อนุมัติ
- Setup: role=approver (วรรณา สมมุติ · `__QA__.setMe('E03')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: อนุมัติแล้ว

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **วรรณา สมมุติ** | — | ชื่อมุมขวาบนเป็น **วรรณา สมมุติ** | ☐ |
| 3 | CLICK แถว **FPT-2569-0005** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0005** | ☐ |
| 4 | CLICK **อนุมัติ** → ยืนยัน | — | toast **อนุมัติ Feasibility แล้ว** · pill **อนุมัติแล้ว** | ☐ |

#### TC-A03 — เห็นคำเตือน Margin ติดลบก่อนตัดสิน
- group: อนุมัติ · ความสำคัญ: กลาง · trace: AC-08 / VW-001
- actor (role): ผู้อนุมัติ
- Setup: role=approver (วรรณา สมมุติ · `__QA__.setMe('E03')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เห็นคำเตือน

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **วรรณา สมมุติ** | — | ชื่อมุมขวาบนเป็น **วรรณา สมมุติ** | ☐ |
| 3 | CLICK แถว **FPT-2569-0005** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0005** | ☐ |
| 4 | CLICK **อนุมัติ** | — | modal มีแถบ **Margin ติดลบ** | ☐ |

#### TC-A04 — ไม่ใช่ขั้นปัจจุบันไม่มีปุ่มตัดสิน
- group: อนุมัติ · ความสำคัญ: สูง · trace: TC-D03 / NOT_CURRENT_APPROVER / 05 §5.3
- actor (role): ผู้ตรวจสอบ
- Setup: role=checker (สมชาย ทดสอบงาน · `__QA__.setMe('E02')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่มีปุ่ม

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **สมชาย ทดสอบงาน** | — | ชื่อมุมขวาบนเป็น **สมชาย ทดสอบงาน** | ☐ |
| 3 | CLICK แถว **FPT-2569-0005** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0005** | ☐ |
| 4 | VERIFY หัว drawer | — | ไม่มีปุ่ม **ตรวจสอบแล้ว** และ **อนุมัติ** | ☐ |

#### TC-A05 — แท็บลายเซ็นแสดงลำดับ
- group: อนุมัติ · ความสำคัญ: ต่ำ · trace: U13
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เห็น timeline

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0006** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0006** | ☐ |
| 3 | CLICK แท็บ **ลายเซ็น / อนุมัติ** | — | **ลำดับการอนุมัติ** มี **ส่งอนุมัติ (ผู้นำเสนอ)** และขั้นที่รอ | ☐ |

### กลุ่ม: ไม่อนุมัติ

#### TC-R01 — ไม่ผ่านการตรวจสอบ → กลับร่าง
- group: ไม่อนุมัติ · ความสำคัญ: สูง · trace: AC-12 / FN-05 / BR-DOA-03 / DEC-09
- actor (role): ผู้ตรวจสอบ
- Setup: role=checker (สมชาย ทดสอบงาน · `__QA__.setMe('E02')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด E
- ผ่านเมื่อ: กลับเป็นร่างเลขเดิม

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **สมชาย ทดสอบงาน** | — | ชื่อมุมขวาบนเป็น **สมชาย ทดสอบงาน** | ☐ |
| 3 | CLICK แถว **FPT-2569-0006** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0006** | ☐ |
| 4 | CLICK **ไม่ผ่านการตรวจสอบ** → TYPE เหตุผล | ต้นทุนไม่เป็นปัจจุบัน | — | ☐ |
| 5 | CLICK **ไม่ผ่านการตรวจสอบ** ใน modal | — | toast **ส่งกลับแก้ไขแล้ว** | ☐ |

#### TC-R02 — เหตุผลบังคับ
- group: ไม่อนุมัติ · ความสำคัญ: สูง · trace: VR-006 / REASON_REQUIRED
- actor (role): ผู้ตรวจสอบ
- Setup: role=checker (สมชาย ทดสอบงาน · `__QA__.setMe('E02')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: บล็อก

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **สมชาย ทดสอบงาน** | — | ชื่อมุมขวาบนเป็น **สมชาย ทดสอบงาน** | ☐ |
| 3 | CLICK แถว **FPT-2569-0006** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0006** | ☐ |
| 4 | CLICK **ไม่ผ่านการตรวจสอบ** → CLICK ปุ่มยืนยันโดยไม่พิมพ์ | — | ข้อความ **กรุณาระบุเหตุผล** | ☐ |

### กลุ่ม: ยกเลิก

#### TC-X01 — เจ้าของยกเลิกร่าง
- group: ยกเลิก · ความสำคัญ: กลาง · trace: AC-14 / FN-06 / DEC-09
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด E
- ผ่านเมื่อ: ยกเลิกแล้ว

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ยกเลิก** → TYPE เหตุผล → CLICK **ยกเลิกเอกสาร** | บันทึกผิด | toast **ยกเลิกเอกสารแล้ว** · pill **ยกเลิก** | ☐ |

#### TC-X02 — admin ยกเลิกใบรออนุมัติ แจ้งผู้พิจารณา
- group: ยกเลิก · ความสำคัญ: กลาง · trace: AC-14 / FN-06 / FN-08 / fpt_cancelled
- actor (role): admin
- Setup: role=admin (ศิริ ดูแลระบบ · `__QA__.setMe('E08')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: ชุด E
- ผ่านเมื่อ: ยกเลิก + แจ้ง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **ศิริ ดูแลระบบ** | — | ชื่อมุมขวาบนเป็น **ศิริ ดูแลระบบ** | ☐ |
| 3 | CLICK แถว **FPT-2569-0006** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0006** | ☐ |
| 4 | CLICK **ยกเลิกเอกสาร** → TYPE เหตุผล → ยืนยัน | ทำ Feasibility ใหม่แทนแล้ว | pill **ยกเลิก** | ☐ |
| 5 | CLICK แท็บ **ประวัติ** | — | มีรายการ **แจ้งผู้พิจารณา — fpt_cancelled** | ☐ |

#### TC-X03 — ใบอนุมัติแล้วยกเลิกไม่ได้
- group: ยกเลิก · ความสำคัญ: กลาง · trace: BR-018 / NOT_CANCELLABLE
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่มีปุ่ม

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 3 | VERIFY หัว drawer | — | ไม่มีปุ่ม **ยกเลิกเอกสาร** · footer **อนุมัติแล้ว ล็อกแก้ไข** | ☐ |

### กลุ่ม: สิทธิ์

#### TC-P01 — ผู้พิจารณาไม่เห็นร่างของคนอื่น
- group: สิทธิ์ · ความสำคัญ: สูง · trace: TC-D01 / NOT_FOUND / BR-015 / DEC-10 (auto: e2e S3/S6)
- actor (role): ผู้ตรวจสอบ
- Setup: role=checker (สมชาย ทดสอบงาน · `__QA__.setMe('E02')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่เห็นร่าง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **สมชาย ทดสอบงาน** | — | ชื่อมุมขวาบนเป็น **สมชาย ทดสอบงาน** | ☐ |
| 3 | VERIFY รายการ | — | ไม่มีแถว FPT-2569-0008 และ FPT-2569-0009 | ☐ |

#### TC-P02 — คนนอกสายไม่เห็นใบ (ต้นทุนลับ)
- group: สิทธิ์ · ความสำคัญ: สูง · trace: TC-D07 / BR-016 / DEC-26
- actor (role): คนนอกสาย
- Setup: role=outsider (มานพ ช่องทางขาย · `__QA__.setMe('E05')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่เห็นใบ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **มานพ ช่องทางขาย** | — | ชื่อมุมขวาบนเป็น **มานพ ช่องทางขาย** | ☐ |
| 3 | VERIFY รายการ | — | ไม่พบใบ (ตารางว่าง) | ☐ |

#### TC-P03 — แก้ใบที่ไม่ใช่ร่างของตนไม่ได้
- group: สิทธิ์ · ความสำคัญ: กลาง · trace: TC-D05 / NOT_OWNER / NOT_DRAFT
- actor (role): admin
- Setup: role=admin (ศิริ ดูแลระบบ · `__QA__.setMe('E08')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่มีปุ่มแก้ไข

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **ศิริ ดูแลระบบ** | — | ชื่อมุมขวาบนเป็น **ศิริ ดูแลระบบ** | ☐ |
| 3 | CLICK แถว **FPT-2569-0009** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0009** | ☐ |
| 4 | VERIFY หัว drawer | — | ไม่มีปุ่ม **แก้ไข** · มี **ยกเลิกเอกสาร** | ☐ |

#### TC-P04 — admin เห็นทั้งหมด + ต้นทุน
- group: สิทธิ์ · ความสำคัญ: สูง · trace: AC-15 / 05 §5.3
- actor (role): admin
- Setup: role=admin (ศิริ ดูแลระบบ · `__QA__.setMe('E08')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: เห็นทุกใบ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK ชื่อผู้ใช้มุมขวาบน → CLICK **ศิริ ดูแลระบบ** | — | ชื่อมุมขวาบนเป็น **ศิริ ดูแลระบบ** | ☐ |
| 3 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 4 | VERIFY แท็บ **รายละเอียด** | — | มีหมวด **ต้นทุนต่อลัง (ข้อมูลลับ — ไม่พิมพ์ลงแบบพิมพ์)** | ☐ |

### กลุ่ม: PDF

#### TC-D01 — PDF อนุมัติแล้ว 2 หน้า ไม่มีต้นทุน
- group: PDF · ความสำคัญ: สูง · trace: AC-13 / FN-07 / BR-013 / BR-014 / BR-016 / DEC-05 / DEC-06 / DEC-07
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: 2 หน้า · แถบคอลัมน์ · ไม่มีต้นทุน

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 3 | CLICK แท็บ **PDF Preview** | — | แบบพิมพ์ **Feasibility Product (Tissue)** หน้า 1 มี **Modern Trade · Normal** **General Trade** · หน้า 2 มี **PRICE LIST** **ขอแสดงความนับถือ** · ไม่มีคอลัมน์ Total Cost | ☐ |

#### TC-D02 — ช่องลงชื่อตามสาย DOA
- group: PDF · ความสำคัญ: กลาง · trace: AC-16 / BR-019 / DEC-03 / DEC-08
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ผู้นำเสนอ + 1 ช่องต่อขั้น

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 3 | CLICK แท็บ **PDF Preview** | — | ช่องลงชื่อ **ผู้นำเสนอ** **ผู้ตรวจสอบ** **ผู้อนุมัติ** · คำ **ตรวจสอบแล้ว** ที่ช่องผู้ตรวจสอบ | ☐ |

#### TC-D03 — ตัวเลขในแบบพิมพ์ตรงหน้าจอ
- group: PDF · ความสำคัญ: กลาง · trace: BR-003 / DEC-13 / DEC-14
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ตัวเลขตรงกัน

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 3 | TYPE เทียบแท็บ **รายละเอียด** กับ **PDF Preview** | — | Margin ทุกช่องทางเท่ากันทั้งสองแท็บ | ☐ |

#### TC-D04 — ร่างมีป้ายร่างใน footer
- group: PDF · ความสำคัญ: ต่ำ · trace: AC-13 / FN-07
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: footer มี ร่าง

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK แท็บ **PDF Preview** | — | footer **เลขที่ FPT-2569-0008 · ร่าง** | ☐ |

#### TC-D05 — DOA 6 ขั้น → 7 ช่องลงชื่อ
- group: PDF · ความสำคัญ: ต่ำ · trace: AC-16 / BR-019 (ต้อง simulate)
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: (ต้อง simulate)
- ผ่านเมื่อ: 2 แถวลงชื่อ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY หลัง `__QA__.doa.push()` ×4 แล้วส่งร่าง | — | PDF มี 7 ช่องลงชื่อ 2 แถว | ☐ |

### กลุ่ม: ขอบ

#### TC-E01 — แบบเอกสารปิดใช้
- group: ขอบ · ความสำคัญ: ต่ำ · trace: AC-15 / EC-009 / DOC_TYPE_INACTIVE (ต้อง simulate)
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: (ต้อง simulate)
- ผ่านเมื่อ: สร้างไม่ได้

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY หลัง `__QA__.setDocActive(false)` | — | ปุ่ม **สร้าง Feasibility** disabled + แถบ **แบบเอกสารนี้ยังไม่เปิดใช้งาน — สร้าง Feasibility ใหม่ไม่ได้** | ☐ |

#### TC-E02 — Esc ปิด modal ก่อน drawer
- group: ขอบ · ความสำคัญ: ต่ำ · trace: U9 (auto: e2e S10)
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ปิดทีละชั้น

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0008** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0008** | ☐ |
| 3 | CLICK **ส่งอนุมัติ** → PRESS Esc | — | modal ปิด drawer ยังเปิด | ☐ |

### กลุ่ม: ล็อกมติ

#### TC-K01 — ไม่เปลี่ยนค่าในระบบหลังอนุมัติ [AI-DEFAULT]
- group: ล็อกมติ · ความสำคัญ: ต่ำ · trace: DEC-01 / DEC-02 / BR-020
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ไม่มีการเปลี่ยน Price List

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK แถว **FPT-2569-0001** ในตาราง | — | drawer เปิด หัวข้อ **FPT-2569-0001** | ☐ |
| 3 | CLICK แท็บ **ลายเซ็น / อนุมัติ** | — | ผลลัพธ์ **อนุมัติ Feasibility แล้ว (ไม่เปลี่ยนค่าในระบบ)** | ☐ |

#### TC-K02 — ป้ายตรงกระดาษ (แก้คำสะกด) [AI-DEFAULT]
- group: ล็อกมติ · ความสำคัญ: ต่ำ · trace: DEC-07 / DEC-24 / DEC-22 / DEC-23
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ป้ายตรงกระดาษ

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | CLICK **สร้าง Feasibility** | — | drawer เปิด stepper **ข้อมูลหลัก Feasibility** | ☐ |
| 3 | CLICK **เพิ่มสินค้าออนไลน์** → แท็บย่อย **ช่องทางออนไลน์** → กางแถว | — | ป้าย **GP Baht (หลังหัก)** **Price (EX-VAT) %** **ค่าโครงสร้างพื้นฐานแพลตฟอร์ม** | ☐ |

### กลุ่ม: ข้ามโมดูล

#### TC-XT01 — เก็บ PDF approved_final
- group: ข้ามโมดูล · ความสำคัญ: ต่ำ · trace: XT-02 / ENG-DOC-STORE
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ระดับ API

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY ระดับ API | — | ENG-DOC-STORE เก็บ PDF เมื่ออนุมัติครบ | ☐ |

#### TC-XT02 — ไม่ยิง fpt.approved
- group: ข้ามโมดูล · ความสำคัญ: ต่ำ · trace: XT-03 / DEC-02
- actor (role): ผู้นำเสนอ
- Setup: role=owner (ปรียา ตัวอย่างดี · `__QA__.setMe('E01')`) · seed=มาตรฐาน · files=—
- Start: OPEN `#/fpt`
- ชุดข้อมูล: —
- ผ่านเมื่อ: ระดับ API

| # | Action | Input | Expected | Result |
|---|---|---|---|---|
| 1 | OPEN `#/fpt` | — | หัวหน้า **Feasibility Product (Tissue)** | ☐ |
| 2 | VERIFY ระดับ API | — | ไม่มี event fpt.approved | ☐ |

## วิธีที่ agent รัน (Run protocol)
1. เปิดไฟล์ prototype ใหม่ทุกเคส (seed กลับค่าเริ่ม) · เริ่มที่ Start
2. สลับผู้ใช้ที่มุมขวาบนตาม actor (หรือ console `__QA__.setMe(id)`)
3. เคส `(ต้อง simulate)` ใช้ console: `__QA__.sim('error'|'stale')` / `__QA__.setDocActive(false)` / `__QA__.doa.push()` · ระบบจริงทดสอบระดับ API
4. ทำทีละ step เทียบ Expected ด้วยข้อความตัวหนา · บันทึกผลตาม schema ด้านล่าง

## Coverage Audit
| หมวด | covered / total |
|---|---|
| AC (06_TESTS) | 16 / 16 |
| Business rules | 23 / 24 (BR-DOA-05 ข้าม) |
| Validation | 8 / 8 |
| Edge cases | 11 / 13 |
| Error codes | 16 / 16 (NOT_OWNER/NOT_DRAFT ระดับ UI) |
| Permission cells | 8 / 8 |

- Cross-Module (XT): 3/3
- Scope Lock (DEC): 26/26
- **Manifest cross-check (FRD §0.12): ✅ 11/11**

### ข้าม (พร้อมเหตุผล)
- BR-DOA-05 — ไม่มีวงเงิน (DEC-03)
- EC-007 — ต้องแก้ DOA กลาง ทดสอบระดับ API
- EC-011 — ต้องแก้ master ทดสอบระดับ API

## Result Report (schema)
```json
{ "feature_id": "F-TMP-005", "run_at": "<iso>", "results": [ { "id": "TC-C01", "status": "pass|fail|blocked", "failed_step": null, "evidence": "", "note": "" } ], "summary": { "total": 53, "pass": 0, "fail": 0, "blocked": 0 } }
```
