# Production Logging & OEE Dashboard

> ⚠️ **ข้อมูลทั้งหมดในโปรเจกต์นี้เป็นข้อมูลจำลอง (simulated data)** สร้างจากสคริปต์แบบกำหนด seed ไม่ใช่ข้อมูลจริงจากโรงงานใด ชื่อรุ่นสินค้าเป็นชื่อสมมติ

ระบบบันทึกงานผลิตและ Dashboard OEE สำหรับสายการประกอบ (โปรเจกต์ portfolio)

**ปัญหาที่แก้:** พนักงานหน้าไลน์มักจดยอดผลิต ของเสีย และเวลาเครื่องหยุดลงกระดาษ หัวหน้างานจึงเห็นข้อมูลช้าและวิเคราะห์ยาก ระบบนี้ให้พนักงานบันทึกผ่านแท็บเล็ต/มือถือ แล้วหัวหน้าดู Dashboard และหน้า Andon ได้ทันที

## สถานะ

| ขั้น | งาน | สถานะ |
|---|---|---|
| 1 | ออกแบบ: requirement, ER diagram, โครงโฟลเดอร์ → [`docs/design.md`](docs/design.md) | ✅ |
| – | Demo หน้าเดียว (HTML + JS ล้วน) → [`demo/index.html`](demo/index.html) | ✅ |
| 2 | ฐานข้อมูล Supabase + seed data | ⏳ |
| 3 | ฟังก์ชันคำนวณ OEE + unit test (Vitest) | ⏳ |
| 4–6 | หน้า Operator, Dashboard, Login + RLS (React + TypeScript + Vite) | ⏳ |
| 7 | README ฉบับเต็ม | ⏳ |

## Demo

หน้า demo เป็นไฟล์ HTML ไฟล์เดียว สร้างข้อมูลจำลองในเบราว์เซอร์ (ยังไม่ต่อฐานข้อมูล รีเฟรชแล้วข้อมูลที่บันทึกจะหาย)

- **หัวหน้างาน:** เกจ OEE / Availability / Performance / Quality, ยอดผลิตและเวลาเครื่องจักรแยกกะ, แนวโน้ม OEE, p-chart (control chart) % ของเสีย, Pareto, 5 รอบที่ OEE ต่ำสุด + แก้ไขย้อนหลังพร้อม audit log, Export CSV และรายงาน PDF
- **Andon:** สถานะกะปัจจุบันของทุกไลน์ อัปเดตอัตโนมัติ
- **พนักงาน:** เลือกไลน์/กะ/รุ่น, บันทึกยอดผลิต ของเสีย เครื่องหยุด (มีตัวจับเวลา) พร้อม validation

รันในเครื่อง: เปิด `demo/index.html` ในเบราว์เซอร์ได้เลย

## สูตร OEE

```
OEE = Availability × Performance × Quality
Availability = Run time / Planned time
Performance  = (Ideal cycle time × Total count) / Run time   (สูงสุด 100%)
Quality      = Good count / Total count
```

รายละเอียดและกรณีขอบอยู่ใน [`docs/design.md`](docs/design.md)

## เครื่องมือ

React + TypeScript + Vite, Supabase (PostgreSQL, Auth, RLS, Realtime), Recharts, Vitest (แผน) · Demo ปัจจุบัน: HTML/CSS/JavaScript, html2canvas + jsPDF

## หมายเหตุ

พัฒนาโดยใช้ AI (Claude) ช่วยออกแบบและเขียนโค้ด ผู้พัฒนาทบทวนและทำความเข้าใจทุกส่วน
