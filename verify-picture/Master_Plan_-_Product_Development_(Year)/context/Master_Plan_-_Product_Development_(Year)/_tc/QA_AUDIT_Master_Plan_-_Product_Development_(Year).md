# QA_AUDIT — F-TMP-001 (เอกสารคน Lite)

- ต้นทาง MD: **40 เคส** · 90 step (testcases-F-TMP-001.md)
- เก็บ (Lite): **35 เคส**
- ตัด (drop ledger): 5 เคส

## Drop ledger
| TC | เหตุผล |
|---|---|
| TC-D03 | ต้อง simulate DOA 6 ขั้นผ่าน console — ทดสอบโดยระบบ/AI (AC-13) |
| TC-E01 | ต้องปิด doc_type ผ่าน console — ทดสอบระดับ API (EC-06) |
| TC-E03 | จำลอง API ล้มผ่าน console — ทดสอบระดับ API (EC-08) |
| TC-L06 | ตรวจโครงหน้าจอ (U1) — ตรวจโดย audit อัตโนมัติแล้ว |
| TC-K03 | ตรวจการไม่มีปุ่ม (DEC-14) — ตรวจโดย audit อัตโนมัติแล้ว |

## Merge note
ไม่มีการยุบเคส · step แปลเป็นภาษาคน (R1/R2) · ค่าจำนวนจาก seed เขียนเชิงโครงสร้าง (R16)

## ภาพหน้าจอ
[NO-BROWSER] ข้าม capture.py — ทุก step regionKey = "" (ไม่มีปุ่มดูจอ) · รันรอบเต็มบนเครื่องที่มี browser
