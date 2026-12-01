# DECISIONS.lock — REQ-TMP-009

> สถานะ: **พร้อมเริ่มทำ** · ใช้แทน Scope Lock ชั่วคราวจนมีใบเซ็นลูกค้า (BRD §3.4 · FRD 07 §7.0) · ห้ามสกิลปลายน้ำตัดสินขัดกับไฟล์นี้
> **โหมดไม่เฝ้า (doc-master-batch)** — AI ตัดสินทุกหมวดตาม ERP standard → ติด AI-DEFAULT ทั้งหมด (รวม G1) · ต้องให้ลูกค้ายืนยันในใบเซ็นก่อน UAT
> `AI-DEFAULT` = ใช้ค่าเสนอเพราะไม่ได้ตอบ — ทุกสกิลต้องติดป้ายนี้ต่อในเอกสารที่อ้าง

| ID | หมวด | มติ | ที่มา | ใช้ที่ |
|---|---|---|---|---|
| DEC-01 | G1 | อนุมัติแล้วไม่เปลี่ยนค่าในระบบ | AI-DEFAULT | html, thai-doc, brd, frd, tests, ntf-declaration |
| DEC-02 | G1 | ไม่ส่งต่อระบบอื่นรอบนี้ (ประกาศ event ไว้ใน FRD แต่ไม่ยิง) | AI-DEFAULT | brd, frd |
| DEC-03 | G2 | สายอนุมัติตั้งที่ DOA กลาง (dynamic) · ค่าเริ่ม 1 ขั้น: role-line-manager · วงเงิน: ไม่มี | AI-DEFAULT | html, doa-declaration, frd, tests |
| DEC-04 | G3 | ค่าคงที่อ่านจาก config: "P12M / P9M / P6M / P3M" → SalesProductionReportConfig.avg_windows, "30% · 21% · 11% · 6%" → SalesProductionReportConfig.dif_thresholds, "3 เดือน (JAN–MAR) ในตัวพิมพ์" → SalesProductionReportConfig.print_months, "BKK" → SalesProductionReportConfig.areas · คำนวณให้อัตโนมัติ ผู้ใช้ปรับได้ · เกินเกณฑ์ = เตือน · %Dif = Actual ÷ Requirement · ว่างเมื่อ Requirement ว่างหรือ 0 · สีพื้นตาม |%Dif − 100%|: >30% แดง · ≥21% ส้มเข้ม · ≥11% ส้ม · ≥6% ส้มอ่อน (เกณฑ์อ่านจาก config) เฉพาะเมื่อมี Actual · Avg./month P12M/P9M/P6M/P3M = ค่าเฉลี่ยยอดจริงรายเดือนย้อนหลัง N เดือน นับถึงเดือนล่าสุดที่เลือก (cutoff) บนชุด Actual ปีก่อนต่อด้วยปีนี้ · ช่องว่างนับเป็น 0 ตามสูตรต้นฉบับ · TOTAL ปีก่อน = ผลรวม Actual 12 เดือน · TOTAL ปีนี้ = ผลรวม Requirement และ Actual 12 เดือน + %Dif รวม · Requirement · ยอดผลิต · Actual ต้องเป็นตัวเลข ≥ 0 (บล็อกค่าติดลบและข้อความ) · Item Code ซ้ำในรายงานเดียวกัน = บล็อก · Period จาก ≤ ถึง (บล็อก) · รายงานซ้ำ พื้นที่+ปีแผน+เดือนที่แสดง ที่ยังไม่ยกเลิก = เตือน | AI-DEFAULT | html, thai-doc, brd, frd, tests |
| DEC-05 | G4 | รายการสินค้า (1 แถว = 1 Item Code): ไม่จำกัดจำนวนแถว · PDF อย่างน้อย 103 แถวตามกระดาษ | AI-DEFAULT | html, thai-doc, frd |
| DEC-06 | G5 | ช่องตรงกระดาษ 1:1 · ไม่เพิ่มช่อง (เช่น หมายเหตุ) | AI-DEFAULT | html, thai-doc, brd, frd |
| DEC-07 | G6 | ลายเซ็นแถวล่าง 1 ช่องต่อขั้น DOA · ไม่ใช้ภาพลายมือชื่อ (ข้อความส่งในระบบ/พิจารณาในระบบ) | AI-DEFAULT | thai-doc, html, doccfg-declaration, frd |
| DEC-08 | G7 | ไม่อนุมัติ = กลับเป็นร่าง แก้แล้วส่งใหม่ · ยกเลิกได้โดย owner, admin_role สถานะ draft, pending · ต้องมีเหตุผล | AI-DEFAULT | html, frd, tests, doa-declaration |
| DEC-09 | G8 | มองเห็น: เจ้าของ · ผู้อนุมัติเห็นหลังส่ง · admin role เห็นทั้งหมด | AI-DEFAULT | html, frd, tests |
| DEC-10 | G9 | ออกเลขเมื่อบันทึกครั้งแรก · รหัส SPM | AI-DEFAULT | doccfg-declaration, html, frd |
| DEC-11 | G10 | ของเสริม (กระดาษไม่มี): แนบไฟล์, ส่งออก CSV | AI-DEFAULT | html, brd, frd, ntf-declaration |
| DEC-12 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Period = ช่วงเดือนอ้างอิงของแผนความต้องการ ผู้ใช้เลือก จาก ≤ ถึง (บล็อก) · ไม่บังคับให้ตรงกับเดือนที่แสดงในตาราง · เดือนที่แสดงเลือกแยกต่างหาก (ค่าเริ่ม 3 เดือน) (พบ: Period : JUN 2026 - AUG 2026 แต่ตารางที่พิมพ์แสดงเดือน JAN–MAR 2026 · วันที่ Update 13/05/2026 — คนละช่วงกัน ไม่มีคำอธิบายบนกระดาษ) | FORM_SPEC | html, frd, tests |
| DEC-13 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ไม่นำเลขช่วยคำนวณไปแสดงในรายงาน · เดือนล่าสุดของข้อมูลจริงเป็นช่อง cutoff_month ที่ผู้ใช้เลือก (ค่าเริ่ม = เดือนล่าสุดที่มี Actual) (พบ: เลข 22 · 25 · 28 เหนือหัวเดือน JAN/FEB/MAR ปรากฏในตัวพิมพ์โดยไม่มีป้าย (ตัวช่วยอ้างอิงคอลัมน์ในสูตร) และ S5 "Jan=13" S6 14) | FORM_SPEC | html, frd, tests |
| DEC-14 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ผู้ใช้กรอก ยอดผลิต ได้ทุกเดือน (ไม่บังคับ ≥ 0) · แบบพิมพ์คงตามกระดาษ: แสดงคอลัมน์ ยอดผลิต เฉพาะเดือนแรกของช่วงที่แสดง (พบ: คอลัมน์ ยอดผลิต มีเฉพาะเดือน JAN และว่างทุกแถว ขณะที่ FEB/MAR/เดือนอื่นไม่มี) | FORM_SPEC | html, frd, tests |
| DEC-15 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ในระบบเก็บแผนความต้องการเป็นข้อมูลของรายงาน (นำเข้า CSV/กรอกเอง) · ไม่พบแผน = ว่าง ไม่ใช่ 0 (พบ: Requirement ดึงด้วย VLOOKUP จากไฟล์ภายนอก BKK(R) (ลิงก์ขาด/แคชเก่า) · ค่าว่างเมื่อไม่พบรหัส) | FORM_SPEC | html, frd, tests |
| DEC-16 | VALID | กฎตรวจจากตัวอย่างลูกค้า: ช่องตัวเลขรับเฉพาะตัวเลข ≥ 0 · ว่าง ≠ 0: ว่าง = ยังไม่มียอด (Avg. นับเป็น 0 ตามสูตรต้นฉบับ แต่ %Dif ไม่แสดง) (พบ: ตัวเลข Actual 2025 และ Actual 2026 บางช่องเป็นข้อความ "0" บางช่องเป็นตัวเลข บางช่องว่าง) | FORM_SPEC | html, frd, tests |
| DEC-17 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Requirement ว่าง/0 → ไม่แสดง %Dif · สีตามค่า |%Dif − 100%| เฉพาะเมื่อมี Actual (พบ: เกินกว่า 100 เท่า เช่น 2355% (Requirement เล็กมาก) และแถวที่ Requirement = 0 แต่มี Actual → หารศูนย์ ถูกซ่อนด้วย IFERROR) | FORM_SPEC | html, frd, tests |
| DEC-18 | VALID | กฎตรวจจากตัวอย่างลูกค้า: Description แก้ตามกติกา G5 (สะกดผิดชัดเจน) · ค่าข้อมูล Fish Sause เป็นของ Product Master ไม่แก้ในรายงาน (พบ: สะกด "Descprition" และ "Fish Sause" ตกหล่น) | FORM_SPEC | html, frd, tests |
| DEC-19 | VALID | กฎตรวจจากตัวอย่างลูกค้า: DOA ค่าเริ่ม 1 ขั้น = ผู้ตรวจสอบ · ช่องลายเซ็น 1 ช่องต่อขั้น (พบ: กระดาษมีผู้จัดทำ + ผู้ตรวจสอบ (ไม่มีผู้อนุมัติ) มีช่อง ตำแหน่ง/วันที่ ทั้งคู่) | FORM_SPEC | html, frd, tests |
