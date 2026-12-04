# 04_DB — F-TMP-005

## §4.1 Table Overview
| Table | ใช้ |
|---|---|
| `feasibility` | header (1 ใบ = 1 ชุด Feasibility ของปีราคา) |
| `feasibility_product` | สินค้า (ตาราง A = mt_gt · ตาราง B = online) — สเปก · ต้นทุน · Transfer Price · ราคา MT/GT |
| `feasibility_channel` | ช่องทางออนไลน์ของสินค้า (ตาราง B) |
| `feasibility_audit` | ประวัติ append-only |
| (Document Center) `attachment` | ไฟล์แนบ (ref_type='FPT') |

## §4.2 Per-Table
### feasibility
| column | type | null | หมายเหตุ / ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id | uuid PK | N | | Internal |
| tenant_id | uuid | N | RLS | Internal |
| doc_no | varchar(30) unique/tenant | N | เลขที่ (ENG-DOC-NUM · FPT) | Internal |
| doc_date | date | N | วันที่จัดทำ | Internal |
| status | enum(draft,pending,approved,cancelled) | N | | Internal |
| price_year | smallint | N | Transfer Price 2026 (ปีราคา) | Internal |
| price_prev_year | smallint (generated = price_year − 1) | N | Transfer Price 2025 | Internal |
| tp_current_effective | date | N | มีผล 1 มีนา 69 (วันมีผลราคาปัจจุบัน) | Internal |
| tp_new_effective | date | N | มีผล 1 กรกฎาคม 69 (วันมีผลราคาใหม่) | Internal |
| license_calc_year | smallint | Y | คำนวณ ลิขสิทธิ์ (ปี) | Internal |
| license_calc_date | date | Y | คำนวณ ลิขสิทธิ์ (วันที่) | Internal |
| employee_id · employee_name_snapshot | uuid · varchar(200) | N | ผู้นำเสนอ | Confidential·PII |
| position_snapshot | varchar(200) | Y | ตำแหน่ง | Internal |
| dept_id / dept_snapshot | uuid / varchar(200) | N | หน่วยงานเจ้าของ | Internal |
| config_snapshot | jsonb | N | vat_rate · target_gp_pct · parcel_loss_pct · online_channels · gt_price_steps ณ บันทึก | Internal |
| header_snapshot | jsonb | Y | Organization (ชื่อ · โลโก้) ณ ออกเลข | Internal |
| approval_required | bool | N | จาก DOA | Internal |
| doa_ref | varchar(50) | Y | doa_entry_ref | Internal |
| approval_chain | jsonb | Y | snapshot ตอนส่ง [{step, role_id, label, words, assignee, status, at, note}] | Internal |
| approver_role / approved_by / approved_at | varchar / uuid / timestamptz | Y | | Internal |
| returned_by / returned_at / returned_reason | uuid / timestamptz / text | Y | DEC-09 | Internal |
| cancel_reason | text | Y | | Internal |
| version | int | N | optimistic lock | Internal |
| created_by/at · updated_by/at | | N | | Internal |
### feasibility_product
| column | type | null | ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id · feasibility_id FK | uuid | N | | Internal |
| seq | int | N | No. (ลำดับในตาราง) | Internal |
| price_table | enum(mt_gt, online) | N | ตารางราคาของสินค้า (choice) | Internal |
| product_id | uuid | N | Code (ref Product) | Internal |
| product_code | varchar(200) snapshot | N | Code (Product Master (snapshot)) | Internal |
| brand | varchar(200) snapshot | N | Brand (Product Master (snapshot)) | Internal |
| description | varchar(200) snapshot | N | Description (Product Master (snapshot)) | Internal |
| category | varchar(200) snapshot | N | Category (Product Master (snapshot)) | Internal |
| wpp_code | varchar(200) | Y | WPP Code (ผู้ใช้กรอก) | Confidential |
| pulp | varchar(200) | N | Pulp (ผู้ใช้กรอก) | Internal |
| parent_roll_grade | varchar(200) | Y | Parent roll Base sheet (ผู้ใช้กรอก) | Confidential |
| parent_roll_cost | numeric(14,4) | N | Parent roll Cost (ผู้ใช้กรอก) | Confidential |
| gsm | numeric(14,4) | N | GSM (ผู้ใช้กรอก) | Internal |
| ply | numeric(14,4) | N | PLY (ผู้ใช้กรอก) | Internal |
| sheet_w_cm | numeric(14,4) | N | Sheet Size (cm.) W (ผู้ใช้กรอก) | Internal |
| sheet_l_cm | numeric(14,4) | Y | Sheet Size (cm.) L (ผู้ใช้กรอก) | Internal |
| length_m | numeric(14,4) | Y | Length m. (ผู้ใช้กรอก) | Internal |
| sheets | numeric(14,4) | Y | Sheets (ผู้ใช้กรอก) | Internal |
| units_per_ctn | numeric(14,4) | N | units/ctn (ผู้ใช้กรอก) | Internal |
| net_weight_kg | numeric(14,4) | Y | Net Weight kg/ctn (คำนวณ (server)) | Confidential |
| loss_pct | numeric(7,4) (สัดส่วน) | N | %Loss (ผู้ใช้กรอก) | Confidential |
| yield_ctn_per_ton | numeric(14,4) | Y | Yeild (คำนวณ (server)) | Confidential |
| cost_paper | numeric(14,4) | Y | Cost Paper (คำนวณ (server)) | Confidential |
| cost_core | numeric(14,4) | Y | Cost Core (ผู้ใช้กรอก) | Confidential |
| cost_elec | numeric(14,4) | Y | Cost Elec (ผู้ใช้กรอก) | Confidential |
| cost_labour | numeric(14,4) | Y | Cost Labour (ผู้ใช้กรอก) | Confidential |
| cost_packaging | numeric(14,4) | Y | Cost Packaging (ผู้ใช้กรอก) | Confidential |
| cost_conversion | numeric(14,4) | Y | Cost Conฯ (ผู้ใช้กรอก) | Confidential |
| cost_depreciation | numeric(14,4) | Y | Cost Dep. (ผู้ใช้กรอก) | Confidential |
| cost_freight | numeric(14,4) | Y | Cost Freight (ผู้ใช้กรอก) | Confidential |
| total_cost | numeric(14,4) | Y | Total Cost (คำนวณ (server)) | Confidential |
| total_cost_gp | numeric(14,4) | Y | Total Cost +GP10% (คำนวณ (server)) | Confidential |
| tp_prev | numeric(14,4) | Y | Transfer Price 2025 (ผู้ใช้กรอก) | Confidential |
| tp_current | numeric(14,4) | N | Transfer Price 2026 (มีผล 1 มีนา 69) (ผู้ใช้กรอก) | Confidential |
| tp_current_per_unit | numeric(14,4) | Y | THB/unit (มีผล 1 มีนา 69) (คำนวณ (server)) | Confidential |
| margin_current | numeric(14,4) | Y | Margin_2026 THB (มีผล 1 มีนา 69) (คำนวณ (server)) | Confidential |
| margin_current_pct | numeric(7,4) (สัดส่วน) | Y | Margin_2026 % (มีผล 1 มีนา 69) (คำนวณ (server)) | Confidential |
| tp_new | numeric(14,4) | N | Transfer Price 2026 (มีผล 1 กรกฎาคม 69) (ผู้ใช้กรอก) | Internal |
| tp_new_per_unit | numeric(14,4) | Y | THB/unit (คำนวณ (server)) | Internal |
| margin_new | numeric(14,4) | Y | Margin_2026 THB (คำนวณ (server)) | Internal |
| margin_new_pct | numeric(7,4) (สัดส่วน) | Y | Margin_2026 % (คำนวณ (server)) | Internal |
| pack_per_carton | numeric(14,4) | N | Packing size Pack Per Carton (ผู้ใช้กรอก) | Internal |
| mt_ltp | numeric(14,4) | Y | Modern Trade Normal LTP (ผู้ใช้กรอก) | Internal |
| mt_rsp | numeric(14,4) | Y | Normal RSP In-vat / pack (ผู้ใช้กรอก) | Internal |
| mt_gp_pct | numeric(7,4) (สัดส่วน) | Y | Normal GP % (ผู้ใช้กรอก) | Internal |
| mt_net_exvat_ctn | numeric(14,4) | Y | Normal Net Ex-vat/Ctn (คำนวณ (server)) | Internal |
| mt_license_calc_a | numeric(14,4) | Y | คำนวน ลิขสิทธิ์ 2026 (ผู้ใช้กรอก) | Internal |
| mt_license_calc_b | numeric(14,4) | Y | คำนวน ลิขสิทธิ์ 1-Mar-25 (ผู้ใช้กรอก) | Internal |
| mt_trade_term_pct | numeric(7,4) (สัดส่วน) | Y | Normal Trade term % (ผู้ใช้กรอก) | Internal |
| mt_trade_term_amt | numeric(14,4) | Y | Normal Trade term Baht (คำนวณ (server)) | Internal |
| mt_dc_pct | numeric(7,4) (สัดส่วน) | Y | Normal DC % (ผู้ใช้กรอก) | Internal |
| mt_dc_amt | numeric(14,4) | Y | Normal DC Baht (คำนวณ (server)) | Internal |
| mt_freight_dc | numeric(14,4) | Y | Normal ขนส่ง WPP-DC (ผู้ใช้กรอก) | Internal |
| mt_net_ctn | numeric(14,4) | Y | Normal Net /Ctn (คำนวณ (server)) | Internal |
| mt_license_pct | numeric(7,4) (สัดส่วน) | Y | Normal Licensing Fee % (ผู้ใช้กรอก) | Internal |
| mt_license_amt | numeric(14,4) | Y | Normal Licensing Fee Baht (คำนวณ (server)) | Internal |
| mt_net_receive | numeric(14,4) | Y | Normal Net receive (คำนวณ (server)) | Internal |
| mt_margin | numeric(14,4) | Y | Normal Margin (2026) Baht (คำนวณ (server)) | Internal |
| mt_margin_pct | numeric(7,4) (สัดส่วน) | Y | Normal Margin (2026) % (คำนวณ (server)) | Internal |
| is_rsp | numeric(14,4) | Y | In-store RSP In-vat / pack (ผู้ใช้กรอก) | Internal |
| is_gp_pct | numeric(7,4) (สัดส่วน) | Y | In-store GP % (ผู้ใช้กรอก) | Internal |
| is_net_exvat_ctn | numeric(14,4) | Y | In-store Net Ex-vat/Ctn (คำนวณ (server)) | Internal |
| is_trade_term_pct | numeric(7,4) (สัดส่วน) | Y | In-store Trade term % (ผู้ใช้กรอก) | Internal |
| is_trade_term_amt | numeric(14,4) | Y | In-store Trade term Baht (คำนวณ (server)) | Internal |
| is_dc_pct | numeric(7,4) (สัดส่วน) | Y | In-store DC % (ผู้ใช้กรอก) | Internal |
| is_dc_amt | numeric(14,4) | Y | In-store DC Baht (คำนวณ (server)) | Internal |
| is_freight_dc | numeric(14,4) | Y | In-store ขนส่ง WPP-DC (ผู้ใช้กรอก) | Internal |
| is_net_ctn | numeric(14,4) | Y | In-store Net /Ctn (คำนวณ (server)) | Internal |
| is_license_pct | numeric(7,4) (สัดส่วน) | Y | In-store Licensing Fee % (ผู้ใช้กรอก) | Internal |
| is_license_amt | numeric(14,4) | Y | In-store Licensing Fee Baht (คำนวณ (server)) | Internal |
| is_net_receive | numeric(14,4) | Y | In-store Net receive (คำนวณ (server)) | Internal |
| is_margin | numeric(14,4) | Y | In-store Margin (2026) Baht (คำนวณ (server)) | Internal |
| is_margin_pct | numeric(7,4) (สัดส่วน) | Y | In-store Margin (2026) % (คำนวณ (server)) | Internal |
| mail_rsp | numeric(14,4) | Y | Mail (Compensate) RSP In-vat / pack (ผู้ใช้กรอก) | Internal |
| mail_comp_pack | numeric(14,4) | Y | Compensate per pack (คำนวณ (server)) | Internal |
| mail_comp_ctn | numeric(14,4) | Y | Compensate per Carton (คำนวณ (server)) | Internal |
| mail_net_receive | numeric(14,4) | Y | Mail Net recive (คำนวณ (server)) | Internal |
| mail_margin | numeric(14,4) | Y | Mail Magin (2026) Baht (คำนวณ (server)) | Internal |
| mail_margin_pct | numeric(7,4) (สัดส่วน) | Y | Mail Magin (2026) % (คำนวณ (server)) | Internal |
| gt_ltp | numeric(14,4) | Y | General Trade LTP (ผู้ใช้กรอก) | Internal |
| gt_step1 | numeric(14,4) | Y | GT Price List Step 1 1-4 Ctn. (ผู้ใช้กรอก) | Internal |
| gt_step2 | numeric(14,4) | Y | GT Price List Step 2 5 Ctn. Up (ผู้ใช้กรอก) | Internal |
| gt_truck | numeric(14,4) | Y | GT Price List คันรถใหญ่ (ผู้ใช้กรอก) | Internal |
| gt_pickup | numeric(14,4) | Y | GT Price List คันรถกระบะ (ผู้ใช้กรอก) | Internal |
| gt_freight_wh | numeric(14,4) | Y | ค่าขนส่ง WPP-WH (ผู้ใช้กรอก) | Internal |
| gt_freight_cust | numeric(14,4) | Y | ค่าขนส่ง WH-Cust. (ผู้ใช้กรอก) | Internal |
| gt_net_step1 | numeric(14,4) | Y | Net receive Step 1 1-4 Ctn. (คำนวณ (server)) | Internal |
| gt_net_step2 | numeric(14,4) | Y | Net receive Step 2 5 Ctn. Up (คำนวณ (server)) | Internal |
| gt_net_truck | numeric(14,4) | Y | Net receive คันรถ (คำนวณ (server)) | Internal |
| gt_margin_step1 | numeric(14,4) | Y | GT Margin Step 1 1-4 Ctn. (2026) Baht (คำนวณ (server)) | Internal |
| gt_margin_step1_pct | numeric(7,4) (สัดส่วน) | Y | GT Margin Step 1 1-4 Ctn. (2026) % (คำนวณ (server)) | Internal |
| gt_margin_step2 | numeric(14,4) | Y | GT Margin Step 2 5 Ctn. Up (2026) Baht (คำนวณ (server)) | Internal |
| gt_margin_step2_pct | numeric(7,4) (สัดส่วน) | Y | GT Margin Step 2 5 Ctn. Up (2026) % (คำนวณ (server)) | Internal |
| gt_margin_truck | numeric(14,4) | Y | GT Margin คันรถ (2026) Baht (คำนวณ (server)) | Internal |
| gt_margin_truck_pct | numeric(7,4) (สัดส่วน) | Y | GT Margin คันรถ (2026) % (คำนวณ (server)) | Internal |
| calc_snapshot | jsonb | N | ค่าคำนวณทั้งหมดของแถว ณ บันทึก (ใช้ render/CSV · คีย์ตาม FORM_SPEC) | Confidential |
unique (feasibility_id, price_table, product_id) — DUP_PRODUCT
### feasibility_channel
| column | type | null | ช่องบนกระดาษ | Class |
|---|---|---|---|---|
| id · product_row_id FK (feasibility_product) | uuid | N | product_no (สินค้าที่ผูก) | Internal |
| seq | int | N | ลำดับช่องทาง | Internal |
| product_no | uuid + snapshot | N | สินค้า (No.) (ผู้ใช้กรอก) | Internal |
| units_per_carton | numeric(14,4) | N | Pack Per Carton (ผู้ใช้กรอก) | Internal |
| channel | varchar(50) | N | Channel (ผู้ใช้กรอก) | Internal |
| unit_of_sale | varchar(50) | N | Unit of Sale (ผู้ใช้กรอก) | Internal |
| pack_size | numeric(14,4) | N | Pack size (ผู้ใช้กรอก) | Internal |
| pack_sale | numeric(14,4) | N | Pack Sale (ผู้ใช้กรอก) | Internal |
| price_instore | numeric(14,4) | Y | PRICE LIST In-store (ผู้ใช้กรอก) | Internal |
| price_mail | numeric(14,4) | Y | PRICE LIST Mail (ผู้ใช้กรอก) | Internal |
| price_online_pc | numeric(14,4) | N | Online Per 1 Pc. (ผู้ใช้กรอก) | Internal |
| price_online_pack | numeric(14,4) | Y | Online (Pack) (คำนวณ (server)) | Internal |
| rsp_invat | numeric(14,4) | Y | (RSP) (IN-VAT) Baht (คำนวณ (server)) | Internal |
| gp_pct | numeric(7,4) (สัดส่วน) | N | GP % (ผู้ใช้กรอก) | Internal |
| after_gp | numeric(14,4) | Y | GP Baht (คำนวณ (server)) | Internal |
| mkt_pct | numeric(7,4) (สัดส่วน) | Y | MARKETING COST % (ผู้ใช้กรอก) | Internal |
| after_mkt | numeric(14,4) | Y | MARKETING COST Baht (คำนวณ (server)) | Internal |
| total_price | numeric(14,4) | Y | Total Price Baht (คำนวณ (server)) | Internal |
| price_exvat | numeric(14,4) | Y | Price (EX-VAT) PER PACK SALE Baht (คำนวณ (server)) | Internal |
| price_exvat_pct | numeric(7,4) (สัดส่วน) | Y | Price (EX-VAT) % (ผู้ใช้กรอก) | Internal |
| freight_wh_amt | numeric(14,4) | Y | ขนส่ง WPP-WH (Ctn.) Baht (คำนวณ (server)) | Internal |
| freight_wh_pct | numeric(7,4) (สัดส่วน) | Y | ขนส่ง WPP-WH % (คำนวณ (server)) | Internal |
| parcel_pack_cost | numeric(14,4) | Y | ค่าใช้จ่าย บรรจุภัณฑ์พัสดุ (Pack.) (ผู้ใช้กรอก) | Internal |
| parcel_loss | numeric(14,4) | Y | สูญเสีย 3% (Pack.) (คำนวณ (server)) | Internal |
| private_freight | numeric(14,4) | Y | ค่าขนส่งเอกชน (ผู้ใช้กรอก) | Internal |
| platform_fee | numeric(14,4) | Y | ค่าโครงสร้างพื้นฐานแพลตฟอร์ม (ผู้ใช้กรอก) | Internal |
| net_receive | numeric(14,4) | Y | Net receive (CTN.) Baht (คำนวณ (server)) | Internal |
| tp_per_sale_unit | numeric(14,4) | Y | Transfer Price ต่อหน่วยขาย (คำนวณ (server)) | Confidential |
| margin | numeric(14,4) | Y | Margin Bath (คำนวณ (server)) | Internal |
| margin_pct | numeric(7,4) (สัดส่วน) | Y | Margin % (คำนวณ (server)) | Internal |
unique (product_row_id, channel, unit_of_sale) — DUP_CHANNEL
### feasibility_audit
id · feasibility_id · action · actor_id · note · at (append-only · ไม่มี update/delete)

## §4.3 ER
feasibility 1—N feasibility_product 1—N feasibility_channel · feasibility 1—N feasibility_audit · 1—N attachment(ref)

## §4.5 Field Dictionary (FE)
`price_year` · `price_prev_year` · `tp_current_effective` · `tp_new_effective` · `license_calc_year` · `license_calc_date` · `products[].no` · `products[].product_code` · `products[].brand` · `products[].description` · `products[].category` · `products[].wpp_code` · `products[].pulp` · `products[].parent_roll_grade` · `products[].parent_roll_cost` · `products[].gsm` · `products[].ply` · `products[].sheet_w_cm` · `products[].sheet_l_cm` · `products[].length_m` · `products[].sheets` · `products[].units_per_ctn` · `products[].net_weight_kg` · `products[].loss_pct` · `products[].yield_ctn_per_ton` · `products[].cost_paper` · `products[].cost_core` · `products[].cost_elec` · `products[].cost_labour` · `products[].cost_packaging` · `products[].cost_conversion` · `products[].cost_depreciation` · `products[].cost_freight` · `products[].total_cost` · `products[].total_cost_gp` · `products[].tp_prev` · `products[].tp_current` · `products[].tp_current_per_unit` · `products[].margin_current` · `products[].margin_current_pct` · `products[].tp_new` · `products[].tp_new_per_unit` · `products[].margin_new` · `products[].margin_new_pct` · `products[].pack_per_carton` · `products[].mt_ltp` · `products[].mt_rsp` · `products[].mt_gp_pct` · `products[].mt_net_exvat_ctn` · `products[].mt_license_calc_a` · `products[].mt_license_calc_b` · `products[].mt_trade_term_pct` · `products[].mt_trade_term_amt` · `products[].mt_dc_pct` · `products[].mt_dc_amt` · `products[].mt_freight_dc` · `products[].mt_net_ctn` · `products[].mt_license_pct` · `products[].mt_license_amt` · `products[].mt_net_receive` · `products[].mt_margin` · `products[].mt_margin_pct` · `products[].is_rsp` · `products[].is_gp_pct` · `products[].is_net_exvat_ctn` · `products[].is_trade_term_pct` · `products[].is_trade_term_amt` · `products[].is_dc_pct` · `products[].is_dc_amt` · `products[].is_freight_dc` · `products[].is_net_ctn` · `products[].is_license_pct` · `products[].is_license_amt` · `products[].is_net_receive` · `products[].is_margin` · `products[].is_margin_pct` · `products[].mail_rsp` · `products[].mail_comp_pack` · `products[].mail_comp_ctn` · `products[].mail_net_receive` · `products[].mail_margin` · `products[].mail_margin_pct` · `products[].gt_ltp` · `products[].gt_step1` · `products[].gt_step2` · `products[].gt_truck` · `products[].gt_pickup` · `products[].gt_freight_wh` · `products[].gt_freight_cust` · `products[].gt_net_step1` · `products[].gt_net_step2` · `products[].gt_net_truck` · `products[].gt_margin_step1` · `products[].gt_margin_step1_pct` · `products[].gt_margin_step2` · `products[].gt_margin_step2_pct` · `products[].gt_margin_truck` · `products[].gt_margin_truck_pct` · `channels[].product_no` · `channels[].units_per_carton` · `channels[].channel` · `channels[].unit_of_sale` · `channels[].pack_size` · `channels[].pack_sale` · `channels[].price_instore` · `channels[].price_mail` · `channels[].price_online_pc` · `channels[].price_online_pack` · `channels[].rsp_invat` · `channels[].gp_pct` · `channels[].after_gp` · `channels[].mkt_pct` · `channels[].after_mkt` · `channels[].total_price` · `channels[].price_exvat` · `channels[].price_exvat_pct` · `channels[].freight_wh_amt` · `channels[].freight_wh_pct` · `channels[].parcel_pack_cost` · `channels[].parcel_loss` · `channels[].private_freight` · `channels[].platform_fee` · `channels[].net_receive` · `channels[].tp_per_sale_unit` · `channels[].margin` · `channels[].margin_pct`

## §4.6 Data Classification
Default Internal · **Confidential (ต้นทุน)**: parent_roll_cost · cost_* · total_cost · total_cost_gp · tp_prev · tp_current · tp_current_per_unit · margin_current · calc_snapshot (ไม่พิมพ์ · ไม่อยู่ใน CSV · API คืนเฉพาะผู้มีสิทธิ์เห็นใบ) · PII overlay: employee_name_snapshot · ข้อมูลตัวอย่าง prototype = ข้อมูลสมมติ

## §4.7 Retention
ตามนโยบายเอกสารราคา/ต้นทุน (ยืนยันกับ Policy Center) · ไม่ hard delete
