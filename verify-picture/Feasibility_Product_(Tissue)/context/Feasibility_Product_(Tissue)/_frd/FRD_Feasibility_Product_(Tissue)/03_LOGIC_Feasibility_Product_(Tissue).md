# 03_LOGIC — F-TMP-005
> ค่าคงที่บนกระดาษ (อัตรา VAT · GP เป้าหมาย · อัตราสูญเสียพัสดุ · ค่าขนส่งออนไลน์ · รายการช่องทาง · ขั้นราคา GT) อ่านจาก config เท่านั้น (TaxConfig · FeasibilityConfig · Cost Freight ของสินค้า) — ห้าม hardcode (DEC-04) · ระดับเตือน/บล็อกอ่านจาก Admin Panel
> % ทุกช่องเก็บเป็นสัดส่วน · สูตรชุดเดียวกับ `print/fpt_calc.py` (อ้างอิง implementation) และ `calcP/calcC` ใน feature.html

## §3.1 Functions (Scope-Local · ค่าคงที่อ่านจาก config)
### F-TMP-005-FN-01: validateAndCompute
- Input `{price_year, tp_current_effective, tp_new_effective, license_calc_*, products[] (channels[])}` → errors VR-001..004 (05 §5.4): required · `EFFECTIVE_ORDER` (ใหม่ < ปัจจุบัน) · `NEGATIVE_VALUE` · `PCT_RANGE` (สัดส่วน ≥ หนึ่งเต็ม) · `UNIT_ZERO` (units_per_ctn/pack_per_carton/units_per_carton/pack_size/pack_sale ≤ 0) · `SPEC_SHAPE` (ไม่มี length_m และไม่มี sheet_l_cm+sheets) · `DUP_PRODUCT` (product_id ซ้ำใน price_table เดียวกัน) · `DUP_CHANNEL` (channel+unit_of_sale ซ้ำในสินค้า) · `NO_CHANNEL` (สินค้า online ไม่มีช่องทาง)
- อ่าน config ณ วันที่บันทึก: `vat_rate` (TaxConfig) · `target_gp_pct` · `parcel_loss_pct` · `online_channels` · `gt_price_steps` (FeasibilityConfig) → เก็บ `config_snapshot`
- ต่อสินค้า (BR-001..007): net_weight_kg = gsm × ply × sheet_w_cm/100 × (length_m ถ้า > 0 ไม่งั้น sheet_l_cm/100 × sheets) × units_per_ctn ÷ 1000 · yield_ctn_per_ton = floor(1000 × (1 − loss_pct) ÷ net_weight_kg) · cost_paper = parent_roll_cost ÷ yield · total_cost = cost_paper + Σ cost_core..cost_freight · total_cost_gp = total_cost ÷ (1 − config.target_gp_pct) · tp_*_per_unit = tp ÷ units_per_ctn · margin_new = tp_new − total_cost (+ %)
- MT (price_table = mt_gt · คิดเฉพาะกลุ่มที่มี RSP > 0): net_exvat_ctn = rsp × (1 − gp) ÷ (1 + config.vat_rate) × pack_per_carton · trade_term_amt · dc_amt = net_exvat × % · net_ctn = net_exvat − trade_term − dc − freight_dc · license_amt = net_ctn × % · net_receive = net_ctn − license · margin = net_receive − tp_new · In-store ค่าว่างใช้ค่า Normal · Mail: comp_pack = is_rsp − mail_rsp · comp_ctn = × pack_per_carton · net_receive = is_net_receive − comp_ctn
- GT (คิดเฉพาะขั้นที่มีราคา > 0): net_step1/net_step2 = ราคา − gt_freight_wh − gt_freight_cust · net_truck = gt_truck − gt_freight_wh · margin = net − tp_new · gt_pickup แสดงอย่างเดียว (DEC-20)
- ออนไลน์ต่อช่องทาง: price_online_pack = price_online_pc × pack_sale = rsp_invat · after_gp = rsp × (1 − gp_pct) · after_mkt = after_gp × (1 − mkt_pct) = total_price · price_exvat = total_price ÷ (1 + config.vat_rate) ÷ pack_sale × pack_size · freight_wh_amt = product.cost_freight ÷ units_per_carton · freight_wh_pct = freight ÷ price_exvat (ตัวหารศูนย์ → 0) · parcel_loss = parcel_pack_cost × config.parcel_loss_pct · net_receive = price_exvat − freight − parcel_pack_cost − parcel_loss − private_freight − platform_fee · tp_per_sale_unit = tp_new ÷ units_per_carton · margin = net_receive − tp_per_sale_unit
- Margin % ทุกจุด = margin ÷ net_receive (net_receive ≤ 0 → 0) · ปัดแสดงผลทศนิยม 2 ตอน render เท่านั้น (เก็บความละเอียดเต็ม)
- warnings (ไม่บล็อก): NEGATIVE_MARGIN ต่อช่องทาง (+ ชื่อช่องทาง) · NO_PRICE (ช่องทางออนไลน์ price_online_pc = 0)
### F-TMP-005-FN-02: issueNumber
- เรียกตอนบันทึกครั้งแรก (DEC-11): ตรวจ F-DOCCFG status ของ doc_type FPT (ปิด → 409 DOC_TYPE_INACTIVE) → `ENG-DOC-NUM.next('FPT', company_ctx)` → snapshot ผู้นำเสนอ/ตำแหน่ง/หน่วยงาน + `header_snapshot` (Organization: ชื่อบริษัท โลโก้) · snapshot product (code · brand · name · category) · ห้าม format/+1 เอง
### F-TMP-005-FN-03: resolveAndSubmit
- `GET /doa/resolve?feature_id=F-TMP-005` → steps (ไม่มีวงเงิน) · role-line-manager = ผู้บังคับบัญชาตามผัง · role-mgr-sales = ผู้ถือ role ตาม DOA · ผู้ resolve ได้ = ผู้นำเสนอ → ว่าง (เลือกเอง) · validate assignees ครบ + ≠ ผู้นำเสนอ → snapshot `approval_chain` (freeze BR-DOA-02) · status draft→pending ขั้นแรก · ล้าง returned_*
### F-TMP-005-FN-04: decideStep
- เฉพาะ assignee ขั้นปัจจุบัน · approve: ขั้นนั้น approved → ขั้นถัดไป pending หรือ status=approved (ครบ) → FN-07 render + `ENG-DOC-STORE.store(pdf,'FPT',id,'approved_final')` · คำตัดสินที่แสดง/บันทึก = print_config.decision_words.by_role[role_id] หรือ default · ไม่เปลี่ยนค่าในระบบอื่น (DEC-01)
### F-TMP-005-FN-05: returnToDraft
- reject (เหตุผลบังคับ) → audit "{คำปฏิเสธของขั้น} (ขั้น n)" + returned_by/at/reason · status=draft เลขเดิม · approval_chain เดิมย้ายลง audit แล้วล้าง (resolve ใหม่ตอนส่ง — DEC-09)
### F-TMP-005-FN-06: cancelFeasibility
- owner หรือ admin role · status ∈ {draft, pending} · เหตุผลบังคับ → cancelled · ขั้น pending = skipped → FN-08 fpt_cancelled (ถ้าเดิม pending)
### F-TMP-005-FN-07: docPrintData + renderPdf
- สร้าง data contract ตรงคีย์ `print/form.tpl.html` (company · doc{title,no,is_draft,form_code,revision} · hdr{year, eff_new ("d เดือนเต็ม ปี พ.ศ. 2 หลัก"), lic_year, lic_date, loss_pct (จาก config)} · pages[] แบ่งตาม print_config.page_split: หน้าตาราง A ทีละ ≤ mt_rows_per_page สินค้า (เติมแถวว่างถึง min_rows.products_mt) · หน้าตาราง B ทีละ ≤ channel_rows_per_page ช่องทาง (เติมถึง min_rows.channels · แถบสินค้าออนไลน์เฉพาะหน้า B แรก) · แต่ละหน้า {page_no, page_total, is_first, is_last, has_mt, mt_rows[], has_olp, ol_products[], has_olc, ol_rows[]} · ค่าทุกช่องเป็น string จัดรูป (เงินทศนิยม 2 · ศูนย์ = "-" · ติดลบ = วงเล็บ · % ทศนิยม 2) · **ไม่ส่งคีย์ต้นทุน** (print_config.hidden_on_print) · ช่องทางที่ไม่มีราคา = "-" · sign_rows[] = ผู้นำเสนอ + 1 ช่องต่อขั้นใน approval_chain snapshot — **จำนวนตามที่ตั้งใน DOA ไม่ fix** แบ่งแถวละ ≤ print_config.sign_layout.max_per_row เฉลี่ยเท่ากัน · คำตัดสินต่อช่องจาก decision_words.by_role · layout.sign_dense เมื่อขั้น DOA > sign_layout.dense_when_steps_over) → render logic-less (parity กับ tpl_render.js)
### F-TMP-005-FN-08: emitEvents
- `ENG-NOTIFY.emit`: **fpt_cancelled** (pending→cancelled → ผู้พิจารณาขั้นปัจจุบัน) · doa_pending/doa_result/doa_escalate เป็นของ DOA engine ห้ามยิงซ้ำ · `fpt.approved` ประกาศไว้ ไม่ยิงรอบนี้ (DEC-02)
### F-TMP-005-FN-09: listVisible
- canSee = admin ∨ owner ∨ (status≠draft ∧ อยู่ใน chain) · mine_to_act = pending ∧ assignee ขั้นปัจจุบัน = ฉัน · ใบไม่มีสิทธิ์ → 404 · list คืน product_count · channel_count · negative_margin_count · CSV = 1 แถวต่อช่องทาง (MT Normal/In-store/Mail · GT ขั้นราคา · ออนไลน์) ไม่มีคอลัมน์ต้นทุน
### F-TMP-005-FN-10: calcPreview
- เรียก FN-01 ส่วนคำนวณของสินค้า 1 รายการ (ไม่บันทึก · ไม่ออกเลข) + ค่าเริ่มสเปกจาก Product (wpp_code · pulp · gsm · ply · ขนาด · length · sheets · units_per_ctn) เมื่อเลือกสินค้า

## §3.2 Engines (EXISTING — เรียกใช้ · ไม่มี config ใหม่ใน engine)
ENG-DOC-NUM · ENG-DOC-STORE · ENG-NOTIFY · DOA resolve (F-DLG-001) — ไม่มี engine ใหม่ · FeasibilityConfig = ตั้งค่าใหม่ของ feature (OQ-04)

## §3.3 API ↔ Logic Trace (ไม่มี config)
| API | FN |
|---|---|
| 01,02,10 | FN-09 |
| 03 | FN-01, FN-02 |
| 04 | FN-01 |
| 05,06 | FN-03 |
| 07 | FN-04 (+FN-07) / FN-05 |
| 08 | FN-06 (+FN-08) |
| 09 | FN-07 |
| 12 | FN-10 |
ทุก FN มี API ผูก ✓
