# FRD lint — Section N

| ระดับ | ข้อ | ผล |
|---|---|---|
| PASS | N1 | DEC ครบ 20 ข้อใน 07 |
| PASS | N4 | มีเคส "ผู้อนุมัติไม่เห็นร่างของคนอื่น" |
| PASS | N4 | เคสปฏิเสธสิทธิ์ใน 06_TESTS: 7 จุด |
| PASS | N2 | ทุกช่องในฟอร์มมีคีย์ใน 04/01 |
| PASS | N3 | "< 2.5 (เดือน)" ไม่ถูก hardcode (อ่านจาก StockSupplyConfig.cover_threshold_months) |
| PASS | N3 | "3 (เดือน)" ไม่ถูก hardcode (อ่านจาก StockSupplyConfig.req_window_months) |
| PASS | N3 | "ตัวคูณสูตรสินค้า (BOM): ×20 · ×1 · ×14.4 · ×10.08 · ×1260 · ×24 · ÷10 ฯลฯ" ไม่ถูก hardcode (อ่านจาก ProductBOM.ratio) |
| PASS | N3 | "50 · 40 (กก./กระสอบ)" ไม่ถูก hardcode (อ่านจาก Product.sack_weight_kg) |
| PASS | N3 | "ช่วงเดือน JUN'26–AUG'26 · 1-6 · 8-13" ไม่ถูก hardcode (อ่านจาก StockSupplyConfig.req_months / plan_windows) |
| PASS | N5 | ไม่อ้าง F185 API-23 |
| PASS | N5 | header_snapshot ใน 04_DB |
| PASS | N5 | จุดออกเลขใน 03: ['F-TMP-010-FN-02'] |
| PASS | N6 | approval_chain ใน 04_DB |
| PASS | N6 | doa_ref ใน 04_DB |
| PASS | N7 | event sfg_cancelled ถูกอ้าง |
| PASS | N8 | ไม่อ้างเวอร์ชันที่ไม่ได้ติดตั้ง |
