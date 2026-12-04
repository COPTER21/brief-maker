# FRD lint — Section N

| ระดับ | ข้อ | ผล |
|---|---|---|
| PASS | N1 | DEC ครบ 26 ข้อใน 07 |
| PASS | N4 | มีเคส "ผู้อนุมัติไม่เห็นร่างของคนอื่น" |
| PASS | N4 | เคสปฏิเสธสิทธิ์ใน 06_TESTS: 11 จุด |
| PASS | N2 | ทุกช่องในฟอร์มมีคีย์ใน 04/01 |
| PASS | N3 | "1.07 (÷1.07 ใน Net Ex-vat · Price EX-VAT)" ไม่ถูก hardcode (อ่านจาก TaxConfig.vat_rate) |
| PASS | N3 | "GP10% (Total Cost +GP10%)" ไม่ถูก hardcode (อ่านจาก FeasibilityConfig.target_gp_pct) |
| PASS | N3 | "สูญเสีย 3%" ไม่ถูก hardcode (อ่านจาก FeasibilityConfig.parcel_loss_pct) |
| PASS | N3 | "32 (=IFERROR(32/AP,0))" ไม่ถูก hardcode (อ่านจาก products[].cost_freight (Cost Freight ของสินค้า)) |
| PASS | N3 | "Step 1 1-4 Ctn. · Step 2 5 Ctn. Up · คันรถ" ไม่ถูก hardcode (อ่านจาก FeasibilityConfig.gt_price_steps) |
| PASS | N5 | ไม่อ้าง F185 API-23 |
| PASS | N5 | header_snapshot ใน 04_DB |
| PASS | N5 | จุดออกเลขใน 03: ['F-TMP-005-FN-02'] |
| PASS | N6 | approval_chain ใน 04_DB |
| PASS | N6 | doa_ref ใน 04_DB |
| PASS | N7 | event fpt_cancelled ถูกอ้าง |
| PASS | N8 | ไม่อ้างเวอร์ชันที่ไม่ได้ติดตั้ง |
