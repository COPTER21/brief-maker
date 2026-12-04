# PREBRIEF — Feasibility Product (Tissue) (REQ-TMP-005)

> PREBRIEF v2 — สร้างจาก FORM_SPEC (อ่านแบบฟอร์มลูกค้าระดับช่อง) · ไม่มี PREBRIEF จาก CMS · prebrief-to-devpack v2

## 0. สรุป
- **เอกสารนี้คืออะไร:** Feasibility Product (Tissue) — แบบฟอร์มของลูกค้า ขึ้นเป็นเอกสารในระบบ
- **หมวด / Module:** FRM · sales
- **ประเภทงานพัฒนา: แบบ 2 · ดึงข้อมูลเดิม** — มีช่องที่อ่านจาก feature เดิม (อ่านอย่างเดียว)
- **ช่องข้อมูล 126 ช่อง:** ดึงจากระบบ 4 · ผู้ใช้กรอก 66 · คำนวณ 55 · ระบบใส่ให้ 1 · รายการซ้ำ 2 กลุ่ม · ตัวเลือก 1 · ลายเซ็น 3
- **รูปแบบ:** เอกสารเดี่ยว · แบบพิมพ์ 1: FM-PRO-02 Feasibility Product (Tissue) (Rev.00 : 01/07/2569) · โหมดแบบพิมพ์ Replica (thai-doc-pdf-generator v2) · เลขที่เดียว

## 1. คำขอ
- ลูกค้า: — · ผู้ขอ — · — · ความเร่ง — · ต้องการใช้ —
- ไฟล์ตัวอย่าง: 2. FM-PRO-02 Feasibility Product (Tissue).xlsx · sha256 acf7837597086bab

## 3. ช่องข้อมูลทั้งหมด (จาก FORM_SPEC — ตามกระดาษ)
| # | ช่อง | ชนิด (เอกสาร) | ในระบบ | ใช้เป็น | entity.field | feature เจ้าของ | AI มั่นใจ | ยืนยันโดยคน | ตัวอย่าง | PDPA |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Transfer Price 2026 | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `price_year` | — | อ่านจากฟอร์ม | — | 2026 |  |
| 2 | Transfer Price 2025 | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `price_prev_year` | — | อ่านจากฟอร์ม | — | 2025 |  |
| 3 | มีผล 1 มีนา 69 | วันที่ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `tp_current_effective` | — | อ่านจากฟอร์ม | — | 2026-03-01 |  |
| 4 | มีผล 1 กรกฎาคม 69 | วันที่ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `tp_new_effective` | — | อ่านจากฟอร์ม | — | 2026-07-01 |  |
| 5 | คำนวน ลิขสิทธิ์ | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `license_calc_year` | — | อ่านจากฟอร์ม | — | 2026 |  |
| 6 | คำนวน ลิขสิทธิ์ (วันที่) | วันที่ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `license_calc_date` | — | อ่านจากฟอร์ม | — | 2025-03-01 |  |
| 7 | No. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ระบบใส่ให้ | ระบบใส่ให้ | ENG-DOC-NUM | — | อ่านจากฟอร์ม | — | 1 |  |
| 8 | Code (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | lookup | มีในระบบ · ตรง | ดึงจากระบบ | Product.product_code | F-PRODUCT-MASTER-001 | อ่านจากฟอร์ม | — | TS-N-W-40088 |  |
| 9 | Brand (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | มีในระบบ · ตรง | ดึงจากระบบ | Product.brand | F-PRODUCT-MASTER-001 | อ่านจากฟอร์ม | — | Festa Savvy |  |
| 10 | Description (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | มีในระบบ · ตรง | ดึงจากระบบ | Product.product_name | F-PRODUCT-MASTER-001 | อ่านจากฟอร์ม | — | Festa Savvy 200'sx60 |  |
| 11 | Category (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | มีในระบบ · ตรง | ดึงจากระบบ | Product.category | F-PRODUCT-MASTER-001 | อ่านจากฟอร์ม | — | Pop up 1 ply |  |
| 12 | WPP Code (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].wpp_code` | — | อ่านจากฟอร์ม | — | SWN010 |  |
| 13 | Pulp (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].pulp` | — | อ่านจากฟอร์ม | — | Recycle |  |
| 14 | Parent roll Base sheet (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ข้อความ | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].parent_roll_grade` | — | อ่านจากฟอร์ม | — | 3011 |  |
| 15 | Parent roll Cost (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].parent_roll_cost` | — | อ่านจากฟอร์ม | — | 26150.69 |  |
| 16 | GSM (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gsm` | — | อ่านจากฟอร์ม | — | 17 |  |
| 17 | PLY (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].ply` | — | อ่านจากฟอร์ม | — | 1 |  |
| 18 | Sheet Size (cm.) W (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].sheet_w_cm` | — | อ่านจากฟอร์ม | — | 10 |  |
| 19 | Sheet Size (cm.) L (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].sheet_l_cm` | — | อ่านจากฟอร์ม | — | 20 |  |
| 20 | Length m. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].length_m` | — | อ่านจากฟอร์ม | — | 0 |  |
| 21 | Sheets (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].sheets` | — | อ่านจากฟอร์ม | — | 200 |  |
| 22 | units/ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].units_per_ctn` | — | อ่านจากฟอร์ม | — | 60 |  |
| 23 | Net Weight kg/ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].net_weight_kg` | — | อ่านจากฟอร์ม | — | 4.08 |  |
| 24 | %Loss (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].loss_pct` | — | อ่านจากฟอร์ม | — | 7 |  |
| 25 | Yeild (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].yield_ctn_per_ton` | — | อ่านจากฟอร์ม | — | 227 |  |
| 26 | Cost Paper (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].cost_paper` | — | อ่านจากฟอร์ม | — | 115.20 |  |
| 27 | Cost Core (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_core` | — | อ่านจากฟอร์ม | — | 0 |  |
| 28 | Cost Elec (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_elec` | — | อ่านจากฟอร์ม | — | 7.93 |  |
| 29 | Cost Labour (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_labour` | — | อ่านจากฟอร์ม | — | 12.17 |  |
| 30 | Cost Packaging (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_packaging` | — | อ่านจากฟอร์ม | — | 44.75 |  |
| 31 | Cost Conฯ (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_conversion` | — | อ่านจากฟอร์ม | — | 1.77 |  |
| 32 | Cost Dep. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_depreciation` | — | อ่านจากฟอร์ม | — | 15.67 |  |
| 33 | Cost Freight (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].cost_freight` | — | อ่านจากฟอร์ม | — | 0 |  |
| 34 | Total Cost (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].total_cost` | — | อ่านจากฟอร์ม | — | 197.50 |  |
| 35 | Total Cost +GP10% (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].total_cost_gp` | — | อ่านจากฟอร์ม | — | 219.45 |  |
| 36 | Transfer Price 2025 (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].tp_prev` | — | อ่านจากฟอร์ม | — | 223 |  |
| 37 | Transfer Price 2026 (มีผล 1 มีนา 69) (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].tp_current` | — | อ่านจากฟอร์ม | — | 205 |  |
| 38 | THB/unit (มีผล 1 มีนา 69) (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].tp_current_per_unit` | — | อ่านจากฟอร์ม | — | 3.42 |  |
| 39 | Margin_2026 THB (มีผล 1 มีนา 69) (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].margin_current` | — | อ่านจากฟอร์ม | — | 7.50 |  |
| 40 | Margin_2026 % (มีผล 1 มีนา 69) (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].margin_current_pct` | — | อ่านจากฟอร์ม | — | 3.66% |  |
| 41 | Transfer Price 2026 (มีผล 1 กรกฎาคม 69) (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].tp_new` | — | อ่านจากฟอร์ม | — | 210 |  |
| 42 | THB/unit (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].tp_new_per_unit` | — | อ่านจากฟอร์ม | — | 3.50 |  |
| 43 | Margin_2026 THB (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].margin_new` | — | อ่านจากฟอร์ม | — | 12.50 |  |
| 44 | Margin_2026 % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].margin_new_pct` | — | อ่านจากฟอร์ม | — | 5.95% |  |
| 45 | Packing size Pack Per Carton (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].pack_per_carton` | — | อ่านจากฟอร์ม | — | 60 |  |
| 46 | Modern Trade Normal LTP (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_ltp` | — | อ่านจากฟอร์ม | — | 1300 |  |
| 47 | Normal RSP In-vat / pack (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_rsp` | — | อ่านจากฟอร์ม | — | 105 |  |
| 48 | Normal GP % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_gp_pct` | — | อ่านจากฟอร์ม | — | 35% |  |
| 49 | Normal Net Ex-vat/Ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_net_exvat_ctn` | — | อ่านจากฟอร์ม | — | 765.42 |  |
| 50 | คำนวน ลิขสิทธิ์ 2026 (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_license_calc_a` | — | อ่านจากฟอร์ม | — |  |  |
| 51 | คำนวน ลิขสิทธิ์ 1-Mar-25 (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_license_calc_b` | — | อ่านจากฟอร์ม | — |  |  |
| 52 | Normal Trade term % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_trade_term_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 53 | Normal Trade term Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_trade_term_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 54 | Normal DC % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_dc_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 55 | Normal DC Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_dc_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 56 | Normal ขนส่ง WPP-DC (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_freight_dc` | — | อ่านจากฟอร์ม | — | 20 |  |
| 57 | Normal Net /Ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_net_ctn` | — | อ่านจากฟอร์ม | — | 745.42 |  |
| 58 | Normal Licensing Fee % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mt_license_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 59 | Normal Licensing Fee Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_license_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 60 | Normal Net receive (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_net_receive` | — | อ่านจากฟอร์ม | — | 745.42 |  |
| 61 | Normal Margin (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_margin` | — | อ่านจากฟอร์ม | — | 220.42 |  |
| 62 | Normal Margin (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mt_margin_pct` | — | อ่านจากฟอร์ม | — | 29.57% |  |
| 63 | In-store RSP In-vat / pack (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_rsp` | — | อ่านจากฟอร์ม | — | 95 |  |
| 64 | In-store GP % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_gp_pct` | — | อ่านจากฟอร์ม | — | 35% |  |
| 65 | In-store Net Ex-vat/Ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_net_exvat_ctn` | — | อ่านจากฟอร์ม | — | 692.52 |  |
| 66 | In-store Trade term % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_trade_term_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 67 | In-store Trade term Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_trade_term_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 68 | In-store DC % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_dc_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 69 | In-store DC Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_dc_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 70 | In-store ขนส่ง WPP-DC (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_freight_dc` | — | อ่านจากฟอร์ม | — | 20 |  |
| 71 | In-store Net /Ctn (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_net_ctn` | — | อ่านจากฟอร์ม | — | 672.52 |  |
| 72 | In-store Licensing Fee % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].is_license_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 73 | In-store Licensing Fee Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_license_amt` | — | อ่านจากฟอร์ม | — | 0 |  |
| 74 | In-store Net receive (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_net_receive` | — | อ่านจากฟอร์ม | — | 672.52 |  |
| 75 | In-store Margin (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_margin` | — | อ่านจากฟอร์ม | — | 147.52 |  |
| 76 | In-store Margin (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].is_margin_pct` | — | อ่านจากฟอร์ม | — | 21.94% |  |
| 77 | Mail (Compensate) RSP In-vat / pack (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].mail_rsp` | — | อ่านจากฟอร์ม | — | 89 |  |
| 78 | Compensate per pack (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mail_comp_pack` | — | อ่านจากฟอร์ม | — | 6.00 |  |
| 79 | Compensate per Carton (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mail_comp_ctn` | — | อ่านจากฟอร์ม | — | 72.00 |  |
| 80 | Mail Net recive (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mail_net_receive` | — | อ่านจากฟอร์ม | — | 600.52 |  |
| 81 | Mail Magin (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mail_margin` | — | อ่านจากฟอร์ม | — | 75.52 |  |
| 82 | Mail Magin (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].mail_margin_pct` | — | อ่านจากฟอร์ม | — | 12.58% |  |
| 83 | General Trade LTP (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_ltp` | — | อ่านจากฟอร์ม | — | 420 |  |
| 84 | GT Price List Step 1 1-4 Ctn. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_step1` | — | อ่านจากฟอร์ม | — | 300 |  |
| 85 | GT Price List Step 2 5 Ctn. Up (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_step2` | — | อ่านจากฟอร์ม | — | 275 |  |
| 86 | GT Price List คันรถใหญ่ (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_truck` | — | อ่านจากฟอร์ม | — | 235 |  |
| 87 | GT Price List คันรถกระบะ (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_pickup` | — | อ่านจากฟอร์ม | — | 250 |  |
| 88 | ค่าขนส่ง WPP-WH (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_freight_wh` | — | อ่านจากฟอร์ม | — | 20 |  |
| 89 | ค่าขนส่ง WH-Cust. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `products[].gt_freight_cust` | — | อ่านจากฟอร์ม | — | 50 |  |
| 90 | Net receive Step 1 1-4 Ctn. (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_net_step1` | — | อ่านจากฟอร์ม | — | 230 |  |
| 91 | Net receive Step 2 5 Ctn. Up (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_net_step2` | — | อ่านจากฟอร์ม | — | 205 |  |
| 92 | Net receive คันรถ (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_net_truck` | — | อ่านจากฟอร์ม | — | 215 |  |
| 93 | GT Margin Step 1 1-4 Ctn. (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_step1` | — | อ่านจากฟอร์ม | — |  |  |
| 94 | GT Margin Step 1 1-4 Ctn. (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_step1_pct` | — | อ่านจากฟอร์ม | — |  |  |
| 95 | GT Margin Step 2 5 Ctn. Up (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_step2` | — | อ่านจากฟอร์ม | — |  |  |
| 96 | GT Margin Step 2 5 Ctn. Up (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_step2_pct` | — | อ่านจากฟอร์ม | — |  |  |
| 97 | GT Margin คันรถ (2026) Baht (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_truck` | — | อ่านจากฟอร์ม | — |  |  |
| 98 | GT Margin คันรถ (2026) % (รายการซ้ำ: รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `products[].gt_margin_truck_pct` | — | อ่านจากฟอร์ม | — |  |  |
| 99 | สินค้า (No.) (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | lookup | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].product_no` | — | อ่านจากฟอร์ม | — | 1 |  |
| 100 | Pack Per Carton (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].units_per_carton` | — | อ่านจากฟอร์ม | — | 4 |  |
| 101 | Channel (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | select | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].channel` | — | อ่านจากฟอร์ม | — | Shopee |  |
| 102 | Unit of Sale (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | select | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].unit_of_sale` | — | อ่านจากฟอร์ม | — | PC. |  |
| 103 | Pack size (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].pack_size` | — | อ่านจากฟอร์ม | — | 1 |  |
| 104 | Pack Sale (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | ตัวเลข | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].pack_sale` | — | อ่านจากฟอร์ม | — | 1 |  |
| 105 | PRICE LIST In-store (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].price_instore` | — | อ่านจากฟอร์ม | — | 165 |  |
| 106 | PRICE LIST Mail (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].price_mail` | — | อ่านจากฟอร์ม | — | 160 |  |
| 107 | Online Per 1 Pc. (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].price_online_pc` | — | อ่านจากฟอร์ม | — | 165 |  |
| 108 | Online (Pack) (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].price_online_pack` | — | อ่านจากฟอร์ม | — | 165 |  |
| 109 | (RSP) (IN-VAT) Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].rsp_invat` | — | อ่านจากฟอร์ม | — | 165 |  |
| 110 | GP % (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].gp_pct` | — | อ่านจากฟอร์ม | — | 25% |  |
| 111 | GP Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].after_gp` | — | อ่านจากฟอร์ม | — | 123.75 |  |
| 112 | MARKETING COST % (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].mkt_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 113 | MARKETING COST Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].after_mkt` | — | อ่านจากฟอร์ม | — | 123.75 |  |
| 114 | Total Price Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].total_price` | — | อ่านจากฟอร์ม | — | 123.75 |  |
| 115 | Price (EX-VAT) PER PACK SALE Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].price_exvat` | — | อ่านจากฟอร์ม | — | 115.65 |  |
| 116 | Price (EX-VAT) % (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | percent | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].price_exvat_pct` | — | อ่านจากฟอร์ม | — | 0 |  |
| 117 | ขนส่ง WPP-WH (Ctn.) Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].freight_wh_amt` | — | อ่านจากฟอร์ม | — | 8.00 |  |
| 118 | ขนส่ง WPP-WH % (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].freight_wh_pct` | — | อ่านจากฟอร์ม | — | 7% |  |
| 119 | ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ (Pack.) (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].parcel_pack_cost` | — | อ่านจากฟอร์ม | — | 4.77 |  |
| 120 | สูญเสีย 3% (Pack.) (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].parcel_loss` | — | อ่านจากฟอร์ม | — | 0.14 |  |
| 121 | ค่าขนส่งเอกชน (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].private_freight` | — | อ่านจากฟอร์ม | — | 0 |  |
| 122 | ค่าโครงสร้างพื้นฐานแพลตฟอร์ม (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | ให้ผู้ใช้กรอก | `channels[].platform_fee` | — | อ่านจากฟอร์ม | — | 1.07 |  |
| 123 | Net receive (CTN.) Baht (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].net_receive` | — | อ่านจากฟอร์ม | — | 101.67 |  |
| 124 | Transfer Price ต่อหน่วยขาย (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].tp_per_sale_unit` | — | อ่านจากฟอร์ม | — | 80.00 |  |
| 125 | Margin Bath (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | จำนวนเงิน | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].margin` | — | อ่านจากฟอร์ม | — | 21.67 |  |
| 126 | Margin % (รายการซ้ำ: ช่องทางขายออนไลน์ของสินค้า (ตาราง B)) | percent | ไม่มี · เก็บในเอกสารนี้ | คำนวณ | `channels[].margin_pct` | — | อ่านจากฟอร์ม | — | 21.31% |  |

### 3.1 รายการซ้ำ
- **รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT)** — บนกระดาษ 3 แถว (min_rows) · ช่องในแถว: No., Code, Brand, Description, Category, WPP Code, Pulp, Parent roll Base sheet, Parent roll Cost, GSM, PLY, Sheet Size (cm.) W, Sheet Size (cm.) L, Length m., Sheets, units/ctn, Net Weight kg/ctn, %Loss, Yeild, Cost Paper, Cost Core, Cost Elec, Cost Labour, Cost Packaging, Cost Conฯ, Cost Dep., Cost Freight, Total Cost, Total Cost +GP10%, Transfer Price 2025, Transfer Price 2026 (มีผล 1 มีนา 69), THB/unit (มีผล 1 มีนา 69), Margin_2026 THB (มีผล 1 มีนา 69), Margin_2026 % (มีผล 1 มีนา 69), Transfer Price 2026 (มีผล 1 กรกฎาคม 69), THB/unit, Margin_2026 THB, Margin_2026 %, Packing size Pack Per Carton, Modern Trade Normal LTP, Normal RSP In-vat / pack, Normal GP %, Normal Net Ex-vat/Ctn, คำนวน ลิขสิทธิ์ 2026, คำนวน ลิขสิทธิ์ 1-Mar-25, Normal Trade term %, Normal Trade term Baht, Normal DC %, Normal DC Baht, Normal ขนส่ง WPP-DC, Normal Net /Ctn, Normal Licensing Fee %, Normal Licensing Fee Baht, Normal Net receive, Normal Margin (2026) Baht, Normal Margin (2026) %, In-store RSP In-vat / pack, In-store GP %, In-store Net Ex-vat/Ctn, In-store Trade term %, In-store Trade term Baht, In-store DC %, In-store DC Baht, In-store ขนส่ง WPP-DC, In-store Net /Ctn, In-store Licensing Fee %, In-store Licensing Fee Baht, In-store Net receive, In-store Margin (2026) Baht, In-store Margin (2026) %, Mail (Compensate) RSP In-vat / pack, Compensate per pack, Compensate per Carton, Mail Net recive, Mail Magin (2026) Baht, Mail Magin (2026) %, General Trade LTP, GT Price List Step 1 1-4 Ctn., GT Price List Step 2 5 Ctn. Up, GT Price List คันรถใหญ่, GT Price List คันรถกระบะ, ค่าขนส่ง WPP-WH, ค่าขนส่ง WH-Cust., Net receive Step 1 1-4 Ctn., Net receive Step 2 5 Ctn. Up, Net receive คันรถ, GT Margin Step 1 1-4 Ctn. (2026) Baht, GT Margin Step 1 1-4 Ctn. (2026) %, GT Margin Step 2 5 Ctn. Up (2026) Baht, GT Margin Step 2 5 Ctn. Up (2026) %, GT Margin คันรถ (2026) Baht, GT Margin คันรถ (2026) %
- **ช่องทางขายออนไลน์ของสินค้า (ตาราง B)** — บนกระดาษ 10 แถว (min_rows) · ช่องในแถว: สินค้า (No.), Pack Per Carton, Channel, Unit of Sale, Pack size, Pack Sale, PRICE LIST In-store, PRICE LIST Mail, Online Per 1 Pc., Online (Pack), (RSP) (IN-VAT) Baht, GP %, GP Baht, MARKETING COST %, MARKETING COST Baht, Total Price Baht, Price (EX-VAT) PER PACK SALE Baht, Price (EX-VAT) %, ขนส่ง WPP-WH (Ctn.) Baht, ขนส่ง WPP-WH %, ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ (Pack.), สูญเสีย 3% (Pack.), ค่าขนส่งเอกชน, ค่าโครงสร้างพื้นฐานแพลตฟอร์ม, Net receive (CTN.) Baht, Transfer Price ต่อหน่วยขาย, Margin Bath, Margin %

### 3.2 ตัวเลือก
- **ตารางราคาของสินค้า** (เลือกได้ข้อเดียว): Modern Trade / General Trade (ตาราง A) → ใช้ช่อง Modern Trade Normal LTP, Normal RSP In-vat / pack, Normal GP %, Normal Net Ex-vat/Ctn, คำนวน ลิขสิทธิ์ 2026, คำนวน ลิขสิทธิ์ 1-Mar-25, Normal Trade term %, Normal Trade term Baht, Normal DC %, Normal DC Baht, Normal ขนส่ง WPP-DC, Normal Net /Ctn, Normal Licensing Fee %, Normal Licensing Fee Baht, Normal Net receive, Normal Margin (2026) Baht, Normal Margin (2026) %, In-store RSP In-vat / pack, In-store GP %, In-store Net Ex-vat/Ctn, In-store Trade term %, In-store Trade term Baht, In-store DC %, In-store DC Baht, In-store ขนส่ง WPP-DC, In-store Net /Ctn, In-store Licensing Fee %, In-store Licensing Fee Baht, In-store Net receive, In-store Margin (2026) Baht, In-store Margin (2026) %, Mail (Compensate) RSP In-vat / pack, Compensate per pack, Compensate per Carton, Mail Net recive, Mail Magin (2026) Baht, Mail Magin (2026) %, General Trade LTP, GT Price List Step 1 1-4 Ctn., GT Price List Step 2 5 Ctn. Up, GT Price List คันรถใหญ่, GT Price List คันรถกระบะ, ค่าขนส่ง WPP-WH, ค่าขนส่ง WH-Cust., Net receive Step 1 1-4 Ctn., Net receive Step 2 5 Ctn. Up, Net receive คันรถ, GT Margin Step 1 1-4 Ctn. (2026) Baht, GT Margin Step 1 1-4 Ctn. (2026) %, GT Margin Step 2 5 Ctn. Up (2026) Baht, GT Margin Step 2 5 Ctn. Up (2026) %, GT Margin คันรถ (2026) Baht, GT Margin คันรถ (2026) % · ช่องทางออนไลน์ (ตาราง B) → ใช้ช่อง สินค้า (No.)

### 3.3 สูตร + ค่าคงที่บนกระดาษ
- สูตร: Transfer Price 2025 = `price_year − 1` 
- สูตร: Net Weight kg/ctn = `GSM × PLY × (W ÷ 100) × [Length (ม้วน) หรือ (L ÷ 100) × Sheets (แผ่น)] × units/ctn ÷ 1000` ตาราง B =J*K*(L/100)*N*P/1000 · ตาราง A พิมพ์ค่าตรง (4.08 = 17×1×0.10×0.20×200×60÷1000)
- สูตร: Yeild = `ROUNDDOWN(1000 × (1 − %Loss) ÷ Net Weight, 0)` =ROUNDDOWN((1000*(1-R%)/Q),0)
- สูตร: Cost Paper = `Parent roll Cost ÷ Yeild` =I/S
- สูตร: Total Cost = `SUM(Paper … Freight)` =SUM(T:AA)
- สูตร: Total Cost +GP10% = `Total Cost ÷ (1 − GP เป้าหมาย 10%)` =AB/(1-10%) · 10% อ่านจาก config
- สูตร: THB/unit (มีผล 1 มีนา 69) = `Transfer Price ปัจจุบัน ÷ units/ctn` =AF/P
- สูตร: Margin_2026 THB (มีผล 1 มีนา 69) = `Transfer Price ปัจจุบัน − Total Cost` =AF-AB
- สูตร: Margin_2026 % (มีผล 1 มีนา 69) = `Margin ÷ Transfer Price ปัจจุบัน` =AH/AF
- สูตร: THB/unit = `Transfer Price ใหม่ ÷ units/ctn` ต้นฉบับ =AK/AP (หาร Pack Per Carton) → แก้เป็น ÷ units/ctn ให้ตรงหัว THB/unit และตาราง B · ดู anomalies
- สูตร: Margin_2026 THB = `Transfer Price ใหม่ − Total Cost` =AK-AB
- สูตร: Margin_2026 % = `Margin ÷ Transfer Price ใหม่` =AM/AK
- สูตร: Normal Net Ex-vat/Ctn = `(RSP × (1 − GP) ÷ 1.07) × Pack Per Carton` =(((AR*(1-AS))/1.07)*AP) · 1.07 = 1 + VAT อ่านจาก config
- สูตร: Normal Trade term Baht = `Net Ex-vat/Ctn × Trade term %` =AT*AW
- สูตร: Normal DC Baht = `Net Ex-vat/Ctn × DC %` =AT*AY
- สูตร: Normal Net /Ctn = `Net Ex-vat/Ctn − Trade term − DC − ขนส่ง WPP-DC` =(AT-AX-AZ-BA)
- สูตร: Normal Licensing Fee Baht = `Net /Ctn × Licensing Fee %` =BB*BC
- สูตร: Normal Net receive = `Net /Ctn − Licensing Fee` =BB-BD
- สูตร: Normal Margin (2026) Baht = `Net receive − Transfer Price ใหม่` ต้นฉบับ =BE-AF (ราคาปัจจุบัน) และบางแถวพิมพ์ 0 ทับสูตร → ใช้ Transfer Price ใหม่ (AK) ทุกช่องทาง · ดู anomalies
- สูตร: Normal Margin (2026) % = `Margin ÷ Net receive (Net receive = 0 → 0)` =IFERROR(BF/BE,0)
- สูตร: In-store Net Ex-vat/Ctn = `(RSP In-store × (1 − GP) ÷ 1.07) × Pack Per Carton` =(((BH*(1-BI))/1.07)*AP)
- สูตร: In-store Trade term Baht = `Net Ex-vat/Ctn × Trade term %` =BJ*BK
- สูตร: In-store DC Baht = `Net Ex-vat/Ctn × DC %` =BJ*BM
- สูตร: In-store Net /Ctn = `Net Ex-vat/Ctn − Trade term − DC − ขนส่ง` =(BJ-BL-BN-BO)
- สูตร: In-store Licensing Fee Baht = `Net /Ctn × Licensing Fee %` =BQ*BP
- สูตร: In-store Net receive = `Net /Ctn − Licensing Fee` =BP-BR
- สูตร: In-store Margin (2026) Baht = `Net receive − Transfer Price ใหม่` ต้นฉบับ =BS-AF
- สูตร: In-store Margin (2026) % = `Margin ÷ Net receive` =IFERROR(BT/BS,0)
- สูตร: Compensate per pack = `RSP In-store − RSP Mail` =BH-BV
- สูตร: Compensate per Carton = `Compensate per pack × Pack Per Carton` =BW*AP
- สูตร: Mail Net recive = `Net receive In-store − Compensate per Carton` =BS-BX
- สูตร: Mail Magin (2026) Baht = `Net recive − Transfer Price ใหม่` ต้นฉบับ =BY-AF
- สูตร: Mail Magin (2026) % = `Margin ÷ Net recive` =IFERROR(BZ/BY,0)
- สูตร: Net receive Step 1 1-4 Ctn. = `Step 1 − ค่าขนส่ง WPP-WH − WH-Cust.` =CC-CG-CH
- สูตร: Net receive Step 2 5 Ctn. Up = `Step 2 − ค่าขนส่ง WPP-WH − WH-Cust.` =CD-CG-CH
- สูตร: Net receive คันรถ = `คันรถใหญ่ − ค่าขนส่ง WPP-WH` =CE-CG
- สูตร: GT Margin Step 1 1-4 Ctn. (2026) Baht = `Net receive − Transfer Price ใหม่` =CI-$AK
- สูตร: GT Margin Step 1 1-4 Ctn. (2026) % = `Margin ÷ Net receive (Net receive = 0 → 0)` แถว 8 ต้นฉบับสูตรเพี้ยน (=CL8/CK8 · =CN8/CM8 · =CP8/CO8) → สูตรเดียวกันทุกแถว
- สูตร: GT Margin Step 2 5 Ctn. Up (2026) Baht = `Net receive − Transfer Price ใหม่` =CJ-$AK
- สูตร: GT Margin Step 2 5 Ctn. Up (2026) % = `Margin ÷ Net receive (Net receive = 0 → 0)` แถว 8 ต้นฉบับสูตรเพี้ยน (=CL8/CK8 · =CN8/CM8 · =CP8/CO8) → สูตรเดียวกันทุกแถว
- สูตร: GT Margin คันรถ (2026) Baht = `Net receive − Transfer Price ใหม่` =CK-$AK
- สูตร: GT Margin คันรถ (2026) % = `Margin ÷ Net receive (Net receive = 0 → 0)` แถว 8 ต้นฉบับสูตรเพี้ยน (=CL8/CK8 · =CN8/CM8 · =CP8/CO8) → สูตรเดียวกันทุกแถว
- สูตร: Online (Pack) = `Online Per 1 Pc. × Pack Sale` =AW*AT
- สูตร: (RSP) (IN-VAT) Baht = `= Online (Pack)` =AX
- สูตร: GP Baht = `RSP − (RSP × GP %)` =AY-(AY*AZ)
- สูตร: MARKETING COST Baht = `GP Baht − (GP Baht × MARKETING COST %)` =BA-(BA*BB)
- สูตร: Total Price Baht = `= MARKETING COST Baht` =BC
- สูตร: Price (EX-VAT) PER PACK SALE Baht = `(Total Price ÷ 1.07 ÷ Pack Sale) × Pack size` =((BD/1.07)/AT)*AS
- สูตร: ขนส่ง WPP-WH (Ctn.) Baht = `Cost Freight ของสินค้า ÷ Pack Per Carton` ต้นฉบับ =IFERROR(32/AP,0) — 32 พิมพ์ตายตัว (= AA16) → อ่าน Cost Freight ของสินค้า
- สูตร: ขนส่ง WPP-WH % = `ขนส่ง WPP-WH Baht ÷ Price (EX-VAT)` =BH/BE (Price = 0 → 0 แทน #DIV/0!)
- สูตร: สูญเสีย 3% (Pack.) = `ค่าบรรจุภัณฑ์พัสดุ × 3%` =BI*3% · 3% อ่านจาก config
- สูตร: Net receive (CTN.) Baht = `Price (EX-VAT) − ขนส่ง WPP-WH − บรรจุภัณฑ์ − สูญเสีย − ค่าขนส่งเอกชน − ค่าแพลตฟอร์ม` =BE-BH-BI-BJ-BK-BL
- สูตร: Transfer Price ต่อหน่วยขาย = `Transfer Price ใหม่ของสินค้า ÷ Pack Per Carton` ต้นฉบับอ้าง $AF$7 (สินค้าตาราง A) และ Margin =BM-AJ (AJ ว่าง)
- สูตร: Margin Bath = `Net receive − Transfer Price ต่อหน่วยขาย` ต้นฉบับ =BM-AJ (AJ ว่าง → Margin = 100% ทุกแถว) → แก้ตาม G3
- สูตร: Margin % = `Margin ÷ Net receive (Net receive = 0 → 0)` =BN/BM
- ค่าคงที่ "1.07 (÷1.07 ใน Net Ex-vat · Price EX-VAT)" = 1 + อัตรา VAT 7% → ควรอ่านจาก `TaxConfig.vat_rate` (ห้าม hardcode)
- ค่าคงที่ "GP10% (Total Cost +GP10%)" = GP เป้าหมายที่ใช้หาราคาขั้นต่ำ → ควรอ่านจาก `FeasibilityConfig.target_gp_pct` (ห้าม hardcode)
- ค่าคงที่ "สูญเสีย 3%" = อัตราสูญเสียบรรจุภัณฑ์พัสดุออนไลน์ → ควรอ่านจาก `FeasibilityConfig.parcel_loss_pct` (ห้าม hardcode)
- ค่าคงที่ "32 (=IFERROR(32/AP,0))" = ค่าขนส่ง WPP-WH ต่อลังพิมพ์ตายตัวในสูตร → ควรอ่านจาก `products[].cost_freight (Cost Freight ของสินค้า)` (ห้าม hardcode)
- ค่าคงที่ "Shopee · Lazada · Tiktok · Makro pro · Platfrom (+ CTN.)" = รายการช่องทางออนไลน์ → ควรอ่านจาก `FeasibilityConfig.online_channels` (ห้าม hardcode)
- ค่าคงที่ "Step 1 1-4 Ctn. · Step 2 5 Ctn. Up · คันรถ" = ขั้นราคา GT ตามจำนวนลัง → ควรอ่านจาก `FeasibilityConfig.gt_price_steps` (ห้าม hardcode)

### 3.4 ลายเซ็น + control
- S1 ผู้นำเสนอ (ผู้ขอ)
- S2 ผู้ตรวจสอบ (ผู้อนุมัติ) · ตัวเลือก: ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ
- S3 ผู้อนุมัติ (ผู้อนุมัติ) · ตัวเลือก: อนุมัติ / ไม่อนุมัติ
- Doc No. บนกระดาษ FM-PRO-02 · Rev.00 : 01/07/2569 · เลขรันบนกระดาษ: ไม่มี (ระบบออกเลขเอง)

### 3.5 ข้อมูลตัวอย่างที่ขัดกัน → กฎตรวจที่ควรมี
- MT คิด Margin จาก Transfer Price ปัจจุบัน (AF มีผล 1 มี.ค.) แต่ GT คิดจาก Transfer Price ใหม่ (AK มีผล 1 ก.ค.) · แถว 7, 9 พิมพ์ 0 ทับสูตร Margin MT → **ทุกช่องทางคิด Margin จาก Transfer Price ใหม่ (tp_new) · ไม่ให้พิมพ์ค่าทับสูตร**
- =AK/AP หาร Pack Per Carton แต่ AG และตาราง B หาร units/ctn — แถว 8 ต่างกัน (AP 12 · P 144 → 43.75 vs 3.65) → **THB/unit = Transfer Price ÷ units/ctn ทุกตาราง**
- =BM-AJ แต่ AJ ว่าง → Margin = Net receive (100%) ทุกแถว → **Margin = Net receive − (Transfer Price ใหม่ ÷ Pack Per Carton ของแถว)**
- อ้าง $AF$7 (สินค้าแถวแรกตาราง A = 205) แทนสินค้าของตัวเอง (320) → **แถวช่องทางใช้ Transfer Price ของสินค้าที่ผูก (product_no)**
- =IFERROR(32/AP,0) — 32 พิมพ์ตายตัว → **อ่าน Cost Freight ของสินค้า ÷ Pack Per Carton**
- Price (EX-VAT) = 0 → #DIV/0! → **ตัวหาร 0 → แสดง 0 และเตือน "ยังไม่มีราคาขาย"**
- สูตรอ้างช่องผิด (=CL8/CK8 · =CN8/CM8 · =CP8/CO8) → **สูตรเดียวกันทุกแถว Margin ÷ Net receive**
- มีราคาแต่ไม่มี Net receive/Margin ของคันรถกระบะ (Net คันรถใช้ คันรถใหญ่) → **คง 1:1 เป็นราคาแสดงอย่างเดียว · รอลูกค้ายืนยันว่าต้องคิด Margin คันรถกระบะไหม**
- คอลัมน์ AK ตาราง B หัว "มีผล 1 มีนา 69" แต่ตาราง A "มีผล 1 กรกฎาคม 69" → **ใบเดียวใช้วันมีผลชุดเดียว (tp_current_effective · tp_new_effective) ทั้ง 2 ตาราง**
- คำนวน ลิขสิทธิ์ (AU/AV) ว่างทุกแถว · Price (EX-VAT) % (BF) = 0 ทุกแถว · ไม่มีสูตรใช้ → **คง 1:1 เป็นช่องไม่บังคับ ไม่เข้าสูตร**
- ช่องหัว "GP Baht" เก็บราคาหลังหัก GP (123.75) ไม่ใช่ยอด GP (41.25) → **คงความหมายตามต้นฉบับ (ราคาหลังหัก) · ป้ายในระบบเติม "หลังหัก"**
- Yeild · Net recive · Magin · Bath · Platfrom · คำนวน → **แก้คำสะกดผิดชัดเจน (G5): Yield · Net receive · Margin · Baht · Platform · คำนวณ**
- Makro pro / Platform PC. ราคา 0 → Net receive ติดลบ (12.91) · GT Step 2 Margin ติดลบ (5.00) → **Margin ติดลบ = เตือน (แสดงสีแดง) ไม่บล็อก · ราคา/ต้นทุน/% ติดลบ = บล็อก · % ≥ 100 = บล็อก**
- คอลัมน์ต้นทุน (F,H,I,Q–AI) ซ่อนตอนพิมพ์ — ข้อมูลลับทางการค้า → **ไม่พิมพ์ลงแบบพิมพ์ · ในระบบเห็นเฉพาะเจ้าของ ผู้พิจารณา และ admin role**

## 4. ผลกระทบ feature เดิม
### 4.1 ต้องเพิ่มฟิลด์ (แบบ 3)
- ไม่ต้องเพิ่มฟิลด์ใน feature เดิม (ยืนยันใน gate ถ้ามีช่องไม่ตรง)

### 4.2 อ่านข้อมูลจาก feature เดิม (แบบ 2 · อ่านอย่างเดียว)
- Code ← `Product.product_code` (F-PRODUCT-MASTER-001)
- Brand ← `Product.brand` (F-PRODUCT-MASTER-001)
- Description ← `Product.product_name` (F-PRODUCT-MASTER-001)
- Category ← `Product.category` (F-PRODUCT-MASTER-001)

### 4.3 มีในระบบแต่ไม่ตรง — คำถามค้าง (ต้องตัดสินก่อน FRD)
- ไม่มี

## 5. Scenario (ร่าง — ยืนยันตอนทำ HTML)
| # | ประเภท | Scenario |
|---|---|---|
| S1 | ปกติ | สร้างFeasibility Product (Tissue) — ระบบดึง Code, Brand, Description, Category ให้ → กรอก Transfer Price 2026, มีผล 1 มีนา 69, มีผล 1 กรกฎาคม 69, คำนวน ลิขสิทธิ์, คำนวน ลิขสิทธิ์ (วันที่), WPP Code, Pulp, Parent roll Base sheet, Parent roll Cost, GSM, PLY, Sheet Size (cm.) W, Sheet Size (cm.) L, Length m., Sheets, units/ctn, %Loss, Cost Core, Cost Elec, Cost Labour, Cost Packaging, Cost Conฯ, Cost Dep., Cost Freight, Transfer Price 2025, Transfer Price 2026 (มีผล 1 มีนา 69), Transfer Price 2026 (มีผล 1 กรกฎาคม 69), Packing size Pack Per Carton, Modern Trade Normal LTP, Normal RSP In-vat / pack, Normal GP %, คำนวน ลิขสิทธิ์ 2026, คำนวน ลิขสิทธิ์ 1-Mar-25, Normal Trade term %, Normal DC %, Normal ขนส่ง WPP-DC, Normal Licensing Fee %, In-store RSP In-vat / pack, In-store GP %, In-store Trade term %, In-store DC %, In-store ขนส่ง WPP-DC, In-store Licensing Fee %, Mail (Compensate) RSP In-vat / pack, General Trade LTP, GT Price List Step 1 1-4 Ctn., GT Price List Step 2 5 Ctn. Up, GT Price List คันรถใหญ่, GT Price List คันรถกระบะ, ค่าขนส่ง WPP-WH, ค่าขนส่ง WH-Cust., สินค้า (No.), Pack Per Carton, Channel, Unit of Sale, Pack size, Pack Sale, PRICE LIST In-store, PRICE LIST Mail, Online Per 1 Pc., GP %, MARKETING COST %, Price (EX-VAT) %, ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ (Pack.), ค่าขนส่งเอกชน, ค่าโครงสร้างพื้นฐานแพลตฟอร์ม → บันทึก → ได้เลขที่ |
| S2 | ทางเลือก | ตารางราคาของสินค้า = Modern Trade / General Trade (ตาราง A) → กรอก Modern Trade Normal LTP, Normal RSP In-vat / pack, Normal GP %, Normal Net Ex-vat/Ctn, คำนวน ลิขสิทธิ์ 2026, คำนวน ลิขสิทธิ์ 1-Mar-25, Normal Trade term %, Normal Trade term Baht, Normal DC %, Normal DC Baht, Normal ขนส่ง WPP-DC, Normal Net /Ctn, Normal Licensing Fee %, Normal Licensing Fee Baht, Normal Net receive, Normal Margin (2026) Baht, Normal Margin (2026) %, In-store RSP In-vat / pack, In-store GP %, In-store Net Ex-vat/Ctn, In-store Trade term %, In-store Trade term Baht, In-store DC %, In-store DC Baht, In-store ขนส่ง WPP-DC, In-store Net /Ctn, In-store Licensing Fee %, In-store Licensing Fee Baht, In-store Net receive, In-store Margin (2026) Baht, In-store Margin (2026) %, Mail (Compensate) RSP In-vat / pack, Compensate per pack, Compensate per Carton, Mail Net recive, Mail Magin (2026) Baht, Mail Magin (2026) %, General Trade LTP, GT Price List Step 1 1-4 Ctn., GT Price List Step 2 5 Ctn. Up, GT Price List คันรถใหญ่, GT Price List คันรถกระบะ, ค่าขนส่ง WPP-WH, ค่าขนส่ง WH-Cust., Net receive Step 1 1-4 Ctn., Net receive Step 2 5 Ctn. Up, Net receive คันรถ, GT Margin Step 1 1-4 Ctn. (2026) Baht, GT Margin Step 1 1-4 Ctn. (2026) %, GT Margin Step 2 5 Ctn. Up (2026) Baht, GT Margin Step 2 5 Ctn. Up (2026) %, GT Margin คันรถ (2026) Baht, GT Margin คันรถ (2026) % (คำนวณยอดเอง) |
| S3 | ทางเลือก | ตารางราคาของสินค้า = ช่องทางออนไลน์ (ตาราง B) → กรอก สินค้า (No.) (คำนวณยอดเอง) |
| S4 | ขอบ | รายการสินค้า (สเปก · ต้นทุน · Transfer Price · ราคาช่องทาง MT/GT) มากกว่า 3 แถว (เกินจำนวนบนกระดาษ) |
| S5 | ขอบ | ช่องทางขายออนไลน์ของสินค้า (ตาราง B) มากกว่า 10 แถว (เกินจำนวนบนกระดาษ) |
| S6 | ปกติ | ส่งอนุมัติตาม DOA → ตรวจสอบแล้ว / ไม่ผ่านการตรวจสอบ |
| S7 | ปกติ | พิมพ์ / ออก PDF รูปแบบ FM-PRO-02 (Replica) ทุกสถานะ |
| S8 | ผิดปกติ | MT คิด Margin จาก Transfer Price ปัจจุบัน (AF มีผล 1 มี.ค.) แต่ GT คิดจาก Transfer Price ใหม่ (AK มีผล 1 ก.ค.) · แถว 7, 9 พิมพ์ 0 ทับสูตร Margin MT → ทุกช่องทางคิด Margin จาก Transfer Price ใหม่ (tp_new) · ไม่ให้พิมพ์ค่าทับสูตร |
| S9 | ผิดปกติ | =AK/AP หาร Pack Per Carton แต่ AG และตาราง B หาร units/ctn — แถว 8 ต่างกัน (AP 12 · P 144 → 43.75 vs 3.65) → THB/unit = Transfer Price ÷ units/ctn ทุกตาราง |
| S10 | ผิดปกติ | =BM-AJ แต่ AJ ว่าง → Margin = Net receive (100%) ทุกแถว → Margin = Net receive − (Transfer Price ใหม่ ÷ Pack Per Carton ของแถว) |
| S11 | ผิดปกติ | อ้าง $AF$7 (สินค้าแถวแรกตาราง A = 205) แทนสินค้าของตัวเอง (320) → แถวช่องทางใช้ Transfer Price ของสินค้าที่ผูก (product_no) |
| S12 | ผิดปกติ | =IFERROR(32/AP,0) — 32 พิมพ์ตายตัว → อ่าน Cost Freight ของสินค้า ÷ Pack Per Carton |
| S13 | ผิดปกติ | Price (EX-VAT) = 0 → #DIV/0! → ตัวหาร 0 → แสดง 0 และเตือน "ยังไม่มีราคาขาย" |
| S14 | ผิดปกติ | สูตรอ้างช่องผิด (=CL8/CK8 · =CN8/CM8 · =CP8/CO8) → สูตรเดียวกันทุกแถว Margin ÷ Net receive |
| S15 | ผิดปกติ | มีราคาแต่ไม่มี Net receive/Margin ของคันรถกระบะ (Net คันรถใช้ คันรถใหญ่) → คง 1:1 เป็นราคาแสดงอย่างเดียว · รอลูกค้ายืนยันว่าต้องคิด Margin คันรถกระบะไหม |
| S16 | ผิดปกติ | คอลัมน์ AK ตาราง B หัว "มีผล 1 มีนา 69" แต่ตาราง A "มีผล 1 กรกฎาคม 69" → ใบเดียวใช้วันมีผลชุดเดียว (tp_current_effective · tp_new_effective) ทั้ง 2 ตาราง |
| S17 | ผิดปกติ | คำนวน ลิขสิทธิ์ (AU/AV) ว่างทุกแถว · Price (EX-VAT) % (BF) = 0 ทุกแถว · ไม่มีสูตรใช้ → คง 1:1 เป็นช่องไม่บังคับ ไม่เข้าสูตร |
| S18 | ผิดปกติ | ช่องหัว "GP Baht" เก็บราคาหลังหัก GP (123.75) ไม่ใช่ยอด GP (41.25) → คงความหมายตามต้นฉบับ (ราคาหลังหัก) · ป้ายในระบบเติม "หลังหัก" |
| S19 | ผิดปกติ | Yeild · Net recive · Magin · Bath · Platfrom · คำนวน → แก้คำสะกดผิดชัดเจน (G5): Yield · Net receive · Margin · Baht · Platform · คำนวณ |
| S20 | ผิดปกติ | Makro pro / Platform PC. ราคา 0 → Net receive ติดลบ (12.91) · GT Step 2 Margin ติดลบ (5.00) → Margin ติดลบ = เตือน (แสดงสีแดง) ไม่บล็อก · ราคา/ต้นทุน/% ติดลบ = บล็อก · % ≥ 100 = บล็อก |
| S21 | ผิดปกติ | คอลัมน์ต้นทุน (F,H,I,Q–AI) ซ่อนตอนพิมพ์ — ข้อมูลลับทางการค้า → ไม่พิมพ์ลงแบบพิมพ์ · ในระบบเห็นเฉพาะเจ้าของ ผู้พิจารณา และ admin role |

## 6. Function checklist (ร่าง)
- [ ] FN-01 รายการเอกสาร + ค้นหา/กรอง
- [ ] FN-02 สร้าง/แก้ไขเอกสาร (ช่องตามกระดาษ 1:1)
- [ ] FN-03 เลขที่จาก ENG-DOC-NUM · เช็คสถานะเปิดใช้ที่ F-DOCCFG (F003) ก่อนออกเลข
- [ ] FN-04 คำนวณ Transfer Price 2025, Net Weight kg/ctn, Yeild, Cost Paper, Total Cost, Total Cost +GP10%, THB/unit (มีผล 1 มีนา 69), Margin_2026 THB (มีผล 1 มีนา 69), Margin_2026 % (มีผล 1 มีนา 69), THB/unit, Margin_2026 THB, Margin_2026 %, Normal Net Ex-vat/Ctn, Normal Trade term Baht, Normal DC Baht, Normal Net /Ctn, Normal Licensing Fee Baht, Normal Net receive, Normal Margin (2026) Baht, Normal Margin (2026) %, In-store Net Ex-vat/Ctn, In-store Trade term Baht, In-store DC Baht, In-store Net /Ctn, In-store Licensing Fee Baht, In-store Net receive, In-store Margin (2026) Baht, In-store Margin (2026) %, Compensate per pack, Compensate per Carton, Mail Net recive, Mail Magin (2026) Baht, Mail Magin (2026) %, Net receive Step 1 1-4 Ctn., Net receive Step 2 5 Ctn. Up, Net receive คันรถ, GT Margin Step 1 1-4 Ctn. (2026) Baht, GT Margin Step 1 1-4 Ctn. (2026) %, GT Margin Step 2 5 Ctn. Up (2026) Baht, GT Margin Step 2 5 Ctn. Up (2026) %, GT Margin คันรถ (2026) Baht, GT Margin คันรถ (2026) %, Online (Pack), (RSP) (IN-VAT) Baht, GP Baht, MARKETING COST Baht, Total Price Baht, Price (EX-VAT) PER PACK SALE Baht, ขนส่ง WPP-WH (Ctn.) Baht, ขนส่ง WPP-WH %, สูญเสีย 3% (Pack.), Net receive (CTN.) Baht, Transfer Price ต่อหน่วยขาย, Margin Bath, Margin % (ค่าคงที่จาก config)
- [ ] FN-05 ส่งอนุมัติ (DOA engine · dynamic N ขั้น) · ช่องลายเซ็นต่อขั้น
- [ ] FN-06 พิมพ์ / PDF แบบ Replica (template + data contract)
- [ ] FN-07 ยกเลิก + ประวัติ

## 7. หน้าจอ (ร่าง)
- P-01 รายการFeasibility Product (Tissue)
- P-02 สร้าง/แก้ไขFeasibility Product (Tissue)
- P-03 รายละเอียด (PDF · ลายเซ็น/อนุมัติ · ประวัติ)

## 8. กติกา / declaration
- DOA: ถาม (มีช่องลงชื่อผู้อนุมัติ 2 จุด) — gate G2
- DOCCFG: ประกาศ doc_type + print_config (form_code/revision/min_rows/sign_boxes) — ร่างก่อน HTML
- MDOC: ลงทะเบียนแบบเอกสาร (F-DOCCFG / F003) · source=request
- NTF: event ของ feature เอง (เช่น ยกเลิกระหว่างรอ) — DOA ส่งแจ้งรออนุมัติ/ผลเอง
