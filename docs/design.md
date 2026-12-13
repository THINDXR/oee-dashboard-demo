# ขั้นที่ 1: เอกสารออกแบบ — Production Logging & OEE Dashboard

> ⚠️ โปรเจกต์นี้ใช้ **ข้อมูลจำลอง (simulated data)** ทั้งหมด ไม่ใช่ข้อมูลจริงจากโรงงานใด

---

## 1. สรุป Requirement

### 1.1 ผู้ใช้และสิ่งที่ทำได้

| Role | ทำได้ | ทำไม่ได้ |
|---|---|---|
| **Operator** (พนักงานหน้าไลน์) | เปิด "รอบการผลิต" (ไลน์ + วันที่ + กะ + รุ่น), บันทึกยอดผลิต, ของเสีย + สาเหตุ, เครื่องหยุด (เริ่ม-จบ + สาเหตุ), ดูรายการที่ตัวเองบันทึกในรอบนั้น | ดู Dashboard, ดูข้อมูลของไลน์/รอบอื่นย้อนหลัง, แก้ข้อมูลหลัก (master data) |
| **Supervisor** (หัวหน้างาน) | ดู Dashboard ทั้งหมด, กรองตามช่วงวันที่/ไลน์/กะ, Export CSV | (ไม่จำเป็นต้องบันทึกงาน แต่ไม่ห้าม) |

### 1.2 Functional requirements

**Operator form**
- F1 เลือก ไลน์ผลิต / กะ (เช้า-บ่าย-ดึก) / รุ่นสินค้า ด้วยปุ่มใหญ่ (ไม่ใช้ dropdown เล็ก ๆ) วันที่ default = วันนี้
- F2 บันทึกยอดผลิต (บันทึกได้หลายครั้งต่อกะ เช่น ทุกชั่วโมง) — ปุ่ม +1 / +10 และพิมพ์ตัวเลขได้
- F3 บันทึกของเสีย: จำนวน + สาเหตุ (รอยขีดข่วน, รั่ว, ประกอบผิด, อื่น ๆ)
- F4 บันทึกเครื่องหยุด: เวลาเริ่ม, เวลาจบ, สาเหตุ (เครื่องเสีย, รอวัตถุดิบ, เปลี่ยนรุ่น, อื่น ๆ)
- F5 Validation: ห้ามติดลบ, ต้องเป็นจำนวนเต็ม, เวลาจบต้องหลังเวลาเริ่ม, เวลาหยุดต้องอยู่ในช่วงกะ

**Supervisor dashboard**
- D1 การ์ด OEE รวม + Availability / Performance / Quality
- D2 OEE แยกตาม ไลน์ / กะ / วัน
- D3 ยอดผลิตจริงเทียบเป้า, % ของเสีย
- D4 Pareto chart สาเหตุของเสีย และสาเหตุเครื่องหยุด (แท่งเรียงมาก→น้อย + เส้นสะสม %)
- D5 กราฟแนวโน้มรายวัน / รายสัปดาห์
- D6 ตัวกรอง: ช่วงวันที่, ไลน์ (และกะ)
- D7 Export CSV (ข้อมูลระดับรอบการผลิต ที่กรองแล้ว) เปิดใน Excel ภาษาไทยไม่เพี้ยน (ใส่ UTF-8 BOM)

### 1.3 Non-functional requirements
- N1 ใช้งานบนแท็บเล็ต/มือถือได้ (responsive, ปุ่มสูง ≥ 48px)
- N2 UI ภาษาไทย (เก็บข้อความไว้ไฟล์เดียว `src/i18n/th.ts`)
- N3 แยกสิทธิ์ที่ **ฐานข้อมูล** ด้วย Supabase RLS ไม่ใช่แค่ซ่อนปุ่มใน UI
- N4 สูตร OEE เป็น pure function มี unit test (Vitest) ครอบคลุมกรณีขอบ
- N5 แสดงป้าย "ข้อมูลจำลอง" ทุกหน้า และใน README

### 1.4 นิยามสูตร OEE (ใช้ทั้งโปรเจกต์)

ต่อ 1 รอบการผลิต (ไลน์ × วัน × กะ):

```
Planned Time   = เวลากะ − เวลาพักตามแผน           (เช่น 480 − 30 = 450 นาที)
Downtime       = ผลรวมเวลาเครื่องหยุด (ตัดส่วนที่เกินช่วงกะออก)
Run Time       = max(0, Planned Time − Downtime)
Total Count    = ยอดผลิตทั้งหมด (รวมของเสีย)
Good Count     = Total Count − Defect Count

Availability   = Run Time / Planned Time
Performance    = (Ideal Cycle Time × Total Count) / Run Time
Quality        = Good Count / Total Count
OEE            = Availability × Performance × Quality
```

ตัวอย่าง: Planned 450 นาที, หยุด 45 นาที → Run 405 นาที → A = 0.90
Ideal cycle 60 วินาที/เครื่อง, ผลิต 360 เครื่อง → ใช้เวลาตามอุดมคติ 360 นาที → P = 360/405 = 0.889
ของเสีย 9 → Q = 351/360 = 0.975 → **OEE = 0.90 × 0.889 × 0.975 ≈ 78.0%**

**การรวมหลายรอบ (เช่น OEE ทั้งสัปดาห์)** — ไม่เอา OEE แต่ละวันมาเฉลี่ย แต่ **รวมตัวตั้ง/ตัวหารก่อนแล้วค่อยหาร** (sum ของ planned, run, ideal time, total, good) เพื่อให้กะที่ผลิตมากมีน้ำหนักมากกว่า

**กรณีขอบ (จะเขียน test ในขั้นที่ 3)**
| กรณี | วิธีจัดการ |
|---|---|
| ไม่มีการผลิตเลย (Total = 0) | Quality = 0 (ไม่หารด้วยศูนย์), Performance = 0 |
| เวลาหยุดเกินเวลากะ | Run Time = 0 → A = 0, P = 0 (ไม่หารศูนย์) |
| ของเสียมากกว่ายอดผลิต | ถือเป็นข้อมูลผิด: Good = max(0, …) → Q = 0 และคืน flag `warnings` |
| Performance > 100% (ผลิตเร็วกว่า ideal) | clamp ที่ 1 และคืน warning (มักแปลว่า ideal cycle time ตั้งผิด) |

---

## 2. ออกแบบฐานข้อมูล

### 2.1 สมมติฐานที่ทำให้ระบบเรียบง่าย
- **1 รอบการผลิต = 1 ไลน์ × 1 วัน × 1 กะ × 1 รุ่น** ถ้าเปลี่ยนรุ่นกลางกะ ให้บันทึกเป็น downtime "เปลี่ยนรุ่น" แล้วรุ่นหลักของกะยังเป็นรุ่นเดิม (เขียนไว้ใน "ข้อจำกัด" ของ README)
- กะดึกข้ามวัน (00:00–08:00) ให้ `work_date` = วันที่กะเริ่ม
- เก็บเวลาเป็น `timestamptz` โซนเวลา Asia/Bangkok

### 2.2 ER Diagram (แบบข้อความ)

```
                    ┌──────────────────┐
 auth.users 1───1   │ profiles         │
                    │ id (PK, FK)      │
                    │ full_name        │
                    │ role  (operator | supervisor)
                    └────────┬─────────┘
                             │ 1
                             │ created_by
                             │ N
┌────────────────┐ 1    N ┌──┴───────────────────────┐ N    1 ┌──────────────────────┐
│ production_lines├───────┤ production_runs          ├────────┤ product_models       │
│ id PK          │        │ id PK                    │        │ id PK                │
│ code  'L1'     │        │ line_id FK               │        │ code  'FTKM-12'      │
│ name           │        │ shift_id FK              │        │ name                 │
│ is_active      │        │ product_model_id FK      │        │ ideal_cycle_time_sec │
└────────────────┘        │ work_date  date          │        └──────────────────────┘
                          │ planned_minutes int      │
┌────────────────┐ 1    N │ target_qty int           │
│ shifts         ├────────┤ created_by FK→profiles   │
│ id PK          │        │ created_at               │
│ code A/B/C     │        │ UNIQUE(line_id,          │
│ name_th เช้า.. │        │   work_date, shift_id)   │
│ start_time     │        └──┬──────────┬─────────┬──┘
│ end_time       │           │1         │1        │1
│ planned_minutes│           │N         │N        │N
└────────────────┘  ┌────────┴───────┐ ┌┴──────────────┐ ┌┴──────────────────┐
                    │output_entries  │ │defect_entries │ │downtime_events    │
                    │ id PK          │ │ id PK         │ │ id PK             │
                    │ run_id FK      │ │ run_id FK     │ │ run_id FK         │
                    │ qty int ≥ 0    │ │ reason_id FK  │ │ reason_id FK      │
                    │ recorded_at    │ │ qty int > 0   │ │ started_at        │
                    │ created_by FK  │ │ recorded_at   │ │ ended_at          │
                    └────────────────┘ │ created_by FK │ │ CHECK(ended_at >  │
                                       └──────┬────────┘ │       started_at) │
                                              │N         │ note              │
                                              │1         │ created_by FK     │
                                    ┌─────────┴──────┐   └─────────┬─────────┘
                                    │ defect_reasons │             │N
                                    │ id, code,      │             │1
                                    │ name_th        │   ┌─────────┴────────┐
                                    └────────────────┘   │ downtime_reasons │
                                                         │ id, code, name_th│
                                                         └──────────────────┘
```

### 2.3 คำอธิบายตาราง

| ตาราง | ประเภท | หน้าที่ |
|---|---|---|
| `profiles` | ผู้ใช้ | ผูกกับ `auth.users` ของ Supabase เก็บ `role` ไว้ใช้ใน RLS |
| `production_lines`, `shifts`, `product_models`, `defect_reasons`, `downtime_reasons` | Master data | ข้อมูลอ้างอิงที่เปลี่ยนไม่บ่อย ทำให้ชื่อสาเหตุสะกดตรงกันทุกครั้ง → ทำ Pareto ได้ถูกต้อง |
| `production_runs` | หัวเอกสาร | 1 แถว = 1 กะของ 1 ไลน์ เก็บ `planned_minutes` และ `target_qty` ณ ตอนนั้น (snapshot) เผื่อ master data เปลี่ยนภายหลัง |
| `output_entries` | รายการ | ยอดผลิตที่บันทึกทีละครั้ง (เก็บแบบ append-only ไม่เขียนทับยอดรวม เพื่อมี audit trail) |
| `defect_entries` | รายการ | ของเสีย + สาเหตุ |
| `downtime_events` | รายการ | เครื่องหยุด เริ่ม-จบ + สาเหตุ |
| `v_run_summary` (view) | สรุป | รวมต่อรอบ: total_qty, defect_qty, downtime_minutes, ideal_cycle_time_sec → Dashboard ดึงจากตรงนี้แล้วคำนวณ OEE ด้วย TypeScript |

### 2.4 ทำไมออกแบบแบบนี้
- **แยกหัว (run) กับรายการ (entries)** — เหมือนใบสั่งซื้อกับรายการสินค้า เลี่ยงการเก็บข้อมูลซ้ำ (normalization) และให้ operator บันทึกหลายครั้งต่อกะได้
- **ใช้ CHECK constraint ใน DB** (`qty >= 0`, `ended_at > started_at`) — validate ซ้ำที่ฐานข้อมูล เพราะ validation ฝั่งหน้าเว็บถูกข้ามได้ (เช่นยิง API ตรง)
- **คำนวณ OEE ใน TypeScript ไม่ใช่ SQL** — ให้ทดสอบด้วย Vitest ได้ง่าย และใช้สูตรเดียวกันทั้ง dashboard และ test ส่วน SQL ทำแค่ "รวมยอด" ซึ่งเป็นงานที่ DB ถนัด
- **ไม่เก็บ OEE ลงตาราง** — เป็นค่าที่คำนวณได้ (derived) เก็บไว้จะเสี่ยงข้อมูลไม่ตรงกันเมื่อมีการแก้ไขรายการ

### 2.5 แผน Row Level Security (ทำจริงในขั้นที่ 2 และ 6)

ฟังก์ชันช่วย: `current_role()` อ่าน role จาก `profiles` ของ `auth.uid()`

| ตาราง | Operator | Supervisor |
|---|---|---|
| master data | SELECT | SELECT |
| `production_runs` | SELECT/INSERT เฉพาะที่ `created_by = auth.uid()` | SELECT ทั้งหมด |
| `*_entries`, `downtime_events` | INSERT (created_by ต้องเป็นตัวเอง), SELECT ของรอบที่ตัวเองเปิด | SELECT ทั้งหมด |
| `v_run_summary` | ❌ (view ตั้งเป็น `security_invoker` และ policy ให้เฉพาะ supervisor) | SELECT |
| `profiles` | SELECT แถวของตัวเอง | SELECT แถวของตัวเอง |

> ไม่มีใครแก้ `role` ของตัวเองได้ (ไม่มี UPDATE policy) — กำหนด role ผ่าน seed / SQL เท่านั้น

---

## 3. ข้อมูลจำลอง (Seed) — แผน

- 3 ไลน์ (L1–L3), 3 กะ, 4 รุ่น, ย้อนหลัง 60 วัน → **540 รอบการผลิต**
- เขียนสคริปต์ TypeScript `scripts/generate-seed.ts` สร้างไฟล์ `supabase/seed.sql`
- ใช้ random แบบกำหนด seed ได้ (เช่น mulberry32) → รันกี่ครั้งก็ได้ข้อมูลเดิม **ตัวเลขใน README/เรซูเม่จึงอ้างอิงซ้ำได้**
- ความสมจริง: กะดึกประสิทธิภาพต่ำกว่าเล็กน้อย, แต่ละไลน์มีจุดอ่อนต่างกัน (เช่น L2 รั่วบ่อย), มี "วันปัญหา" ~5 วันที่เครื่องเสียนาน/ของเสียพุ่ง, OEE เฉลี่ยราว 60–80%
- บัญชีทดสอบ: `operator1@demo.local`, `supervisor1@demo.local`

---

## 4. โครงโฟลเดอร์

```
oee-dashboard/
├── README.md
├── docs/
│   ├── design.md                  ← เอกสารนี้
│   └── screenshots/
├── supabase/
│   ├── config.toml                (Supabase CLI สำหรับรัน local)
│   ├── migrations/
│   │   ├── 0001_schema.sql        ตาราง + constraint + index
│   │   ├── 0002_views.sql         v_run_summary
│   │   └── 0003_rls.sql           policy ทั้งหมด
│   └── seed.sql                   (generate จากสคริปต์ ไม่เขียนมือ)
├── scripts/
│   └── generate-seed.ts
├── src/
│   ├── main.tsx / App.tsx         router + layout
│   ├── lib/
│   │   ├── supabase.ts            สร้าง client ตัวเดียวทั้งแอป
│   │   ├── oee.ts                 ★ pure functions คำนวณ OEE
│   │   ├── oee.test.ts
│   │   ├── validation.ts          ★ pure functions validate ฟอร์ม
│   │   ├── validation.test.ts
│   │   ├── pareto.ts (+ .test.ts) จัดเรียง + % สะสม
│   │   └── csv.ts (+ .test.ts)    แปลงข้อมูลเป็น CSV
│   ├── types/
│   │   └── database.ts            type ที่ generate จาก Supabase
│   ├── i18n/
│   │   └── th.ts                  ข้อความภาษาไทยทั้งหมด
│   ├── components/                ของที่ใช้ร่วม
│   │   ├── BigButton.tsx
│   │   └── SimulatedDataBanner.tsx
│   └── features/                  แยกตามหน้าที่ใช้งาน
│       ├── auth/                  LoginPage, useSession, RequireRole
│       ├── operator/              RunSelector, OutputForm, DefectForm, DowntimeForm
│       └── dashboard/             DashboardPage, Filters, KpiCards,
│                                  OeeTrendChart, ParetoChart, useRunSummary
├── .env.example                   VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY
├── package.json, tsconfig.json, vite.config.ts
```

**เหตุผล:** แยก `lib/` (logic ล้วน ไม่มี React ไม่มี DB → test ง่าย) ออกจาก `features/` (UI จัดกลุ่มตามหน้าที่ใช้งาน ไม่ใช่ตามชนิดไฟล์) เวลาถูกถามว่า "โค้ดคำนวณ OEE อยู่ไหน test ยังไง" ชี้ได้ทันที

## 5. Library ที่จะใช้
React + TypeScript + Vite, `@supabase/supabase-js`, `react-router-dom`, `recharts`, Vitest ตั้งใจไม่ใช้ state-management library หรือ form library เพิ่ม เพื่อให้โค้ดน้อยและอธิบายได้ทุกบรรทัด

---

## 6. Feature เพิ่มเติม (เพิ่ม 13 ธ.ค. 2026 · จะทำเป็นขั้น 6.1–6.3 หลังขั้นที่ 6)

> ทดลองใน demo (`demo/index.html`) แล้ว ส่วนนี้บอกว่าจะทำจริงด้วย React + Supabase อย่างไร

### 6.1 Control chart (p-chart) สำหรับ % ของเสีย
- ต่อวัน: `p_i = ของเสีย_i / ยอดผลิต_i`, `p̄ = Σของเสีย / Σยอดผลิต`
- เส้นควบคุมแปรตามยอดผลิตแต่ละวัน: `UCL_i = p̄ + 3·√(p̄(1−p̄)/n_i)`, `LCL_i = max(0, p̄ − 3·√(p̄(1−p̄)/n_i))`
- จุดที่หลุด UCL/LCL = "special cause" → แสดงเป็นจุดแดง
- โค้ด: `src/lib/spc.ts` (pure function) + `spc.test.ts` — กรณีขอบ: ไม่มียอดผลิตทั้งวัน (ข้ามวันนั้น), ข้อมูลวันเดียว, p̄ = 0

### 6.2 หน้า Andon แบบ realtime
- route `/andon` (สิทธิ์ supervisor) แสดงกะปัจจุบันของทุกไลน์: OEE ถึงตอนนี้, ผลิตเทียบ "เป้าถึงตอนนี้" (เป้ากะ × เวลาที่ผ่านไป / เวลากะ), ของเสีย, เวลาหยุด, หยุดล่าสุด
- สถานะ: เขียว = OEE ≥ 85% และทันเป้า ≥ 95% · แดง = OEE < 60% หรือทันเป้า < 80% · ที่เหลือ = เหลือง
- ใช้ **Supabase Realtime** (`postgres_changes` บน `output_entries`, `defect_entries`, `downtime_events`) แล้ว refetch สรุปของ run ที่เปลี่ยน
- Planned time ของกะที่ยังไม่จบ = เวลาที่ผ่านไปแล้ว (ไม่ใช่ 450 นาทีเต็ม) เพื่อไม่ให้ OEE ต้นกะต่ำเกินจริง

### 6.3 แก้ไขข้อมูลย้อนหลัง + Audit log
ตารางใหม่:
```
audit_log
  id           bigint PK
  table_name   text          ('output_entries' | 'defect_entries' | 'downtime_events' | 'production_runs')
  row_id       uuid
  action       text          ('UPDATE' | 'DELETE')
  old_data     jsonb
  new_data     jsonb
  reason       text NOT NULL CHECK (length(reason) >= 5)
  changed_by   uuid FK → profiles
  changed_at   timestamptz DEFAULT now()
```
- แก้ผ่านฟังก์ชัน `update_entry_with_reason(...)` (Postgres function) ที่ set `app.edit_reason` แล้ว UPDATE → trigger `AFTER UPDATE OR DELETE` เขียน audit_log พร้อม old/new เป็น jsonb
- RLS: UPDATE บนตารางรายการ = supervisor เท่านั้น · audit_log: SELECT = supervisor, ไม่มี policy UPDATE/DELETE (แก้หรือลบประวัติไม่ได้)
- ทำไมใช้ trigger แทนเขียน log จากหน้าเว็บ: ถ้า log อยู่ฝั่ง client ใครยิง API ตรงก็ข้ามได้ — trigger อยู่ใน DB จึงเก็บทุกการแก้ไขแน่นอน
