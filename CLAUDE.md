# CLAUDE.md — Stock OfficeMed (คลังวัสดุสำนักงาน OPD MED1)

Single-file web app: ทุกอย่างอยู่ใน `index.html` (HTML + CSS + JS) — deploy บน GitHub Pages
ไม่มี build step, ไม่มี backend ห้ามแยกไฟล์ JS/CSS ออกไป (spec กำหนดให้เป็นไฟล์เดียว)

## โครงสร้างใน index.html

- `const CATALOG = [...]` — ข้อมูลวัสดุจากแคตตาล็อกหน้า 5–51: `[รหัส, ชื่อ, หมวดหมู่ย่อย, หน่วยนับ, หน้า]`
  (ดึงจาก PDF "แคตตาล็อกสินค้าวัสดุ-5-74.pdf" — PDF หน้า 1 = แคตตาล็อกหน้า 5)
- state `S` เก็บใน localStorage key `opdmed1-stock-v1` และสำรองใน IndexedDB `opdmed1-stock` (store `kv`)
  รูปที่ครอปจาก PDF อยู่ใน IndexedDB store `images` (key = รหัสพัสดุ)
- `QR` — QR encoder pure JS (byte mode, ECC M) ห้ามเปลี่ยนไปใช้ CDN
- `DRAW` + `KIND_RULES` — ภาพ SVG แต่ละประเภท เลือกตาม regex ของชื่อ (ลำดับใน `KIND_RULES` สำคัญ)
- `SYN` — คำพ้องสำหรับ smart search
- ตัวถอด QR: `BarcodeDetector` → `jsQR` (CDN) แบบ multi-scale + ปรับคอนทราสต์
- นำเข้าใบรับเข้า: `parseIssueDoc()` แยกรหัส 10 หลัก/จำนวนจากข้อความ SAP, `commitImport()` เขียนลง `S.imports` + tx 'in', `undoImport()` ย้อนกลับ
- ตรวจนับ: `S.countDraft` (ฉบับร่าง `{code:{qty?,min?}}`) → `saveCount()` เขียน `S.stocktakes` (เก็บ from/to ไว้ undo) — ไม่สร้าง tx เพื่อไม่ให้ปนกับยอดเบิก/รับในแดชบอร์ด
- `EMAIL_ENABLED = false` ปิดแท็บแจ้งเตือน/ตั้งค่าอีเมลและ `lowStockAlert()` ไว้ (โค้ดอีเมลยังอยู่ครบ)
- `IDB.open()` มี timeout 4 วิ — ถ้า IndexedDB ค้าง แอปยังเปิดได้ด้วย localStorage
- สร้างรายการใหม่: `openItem(code, prefill, onSaved)` — `createFromQuery()` (ค้นหา/สแกน) และ `createFromImport()` (แถวใบรับเข้า)

## กฎ

- ยอดคงเหลือเริ่มต้นเป็น 0 (state v2; `normalizeState` ล้างยอดตัวอย่างของ state v1 ที่ยังไม่เคยตรวจนับ) จุดสั่งซื้อเริ่มต้น 5/3 ตามหน่วย
- ถ้าเปลี่ยนโครง state ให้ปรับ `normalizeState()` ให้ข้อมูลเก่าใน localStorage ยังโหลดได้
- escape ข้อความผู้ใช้ด้วย `esc()` ทุกครั้งที่ใส่ใน innerHTML
- ทดสอบ: `python -m http.server 5510` แล้วเปิด http://localhost:5510 (กล้อง/IndexedDB ใช้ไม่ได้บน file://)
