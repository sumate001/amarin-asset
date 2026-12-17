# Amarin Employee & IT Asset Database

ระบบบริหารข้อมูลพนักงานและทรัพย์สิน IT สำหรับกลุ่มบริษัทอมรินทร์

> **Version 1.4.1** · Python Flask + SQLite + Vanilla JS

---

## Features

### 👥 รายชื่อพนักงาน
- CRUD พนักงาน พร้อม BU / แผนก / ตำแหน่ง / email / โทรศัพท์
- ค้นหาและกรองตาม BU, แผนก, สถานะ, หรือผู้มีทรัพย์สิน IT
- Import / Export Excel
- **Sync จาก Amarin Intranet** — เปรียบเทียบ diff ก่อน apply (preview → confirm)

### 💻 IT Assets
- แสดงเครื่องทั้งหมดจาก **eDevice** + สัญญาเช่าจาก **Google Sheets**
- Summary cards 7 ใบ: เครื่องทั้งหมด · ค่าเช่า/เดือน · 🔴 หมดสัญญาเช่า · ⚠️ eDevice Expire · 🟠 หมดใน 90 วัน · 🟡 หมดใน 180 วัน · 🟢 อยู่ในระยะสัญญา
- กรองตามประเภท, สัญญา (เช่า/ซื้อ), BU, สถานะ, eDevice status, Return, ยังไม่บันทึกใน eDevice
- **Sync eDevice** — background fetch ใน subprocess แยก (ใช้เวลา ~3-5 นาที) พร้อม progress bar แสดง live — ไม่ถูก Gunicorn worker timeout kill
- Export Excel
- โอนทรัพย์สินระหว่างพนักงาน / คืน Stock เมื่อพนักงานออก
- ตรวจจับเครื่อง **"ส่วนกลาง"** จาก eDevice — แสดง badge สีฟ้าแทนชื่อพนักงาน

### 📊 Dashboard (3 แท็บ)

| แท็บ | รายละเอียด |
|---|---|
| **พนักงาน** | สถิติพนักงาน แยก BU + Top 10 แผนก |
| **บริหารสัญญาเช่า** | Summary cards 7 ใบ, Timeline สัญญาหมดรายเดือน, สัญญาวิกฤต |
| **บริหารเครื่อง** | ความผิดปกติ: ไม่ระบุ BU, ไม่บันทึกใน eDevice, ยังไม่ระบุประเภทสัญญา |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.10+ · Flask |
| Database | SQLite (`employees.db`) |
| Frontend | Vanilla JS · HTML5 · CSS3 (ไม่มี framework) |
| Production | Gunicorn + systemd user service (Linux) |
| AI | MCP server (repo แยก `~/mcp-servers`) |
| Data Sources | eDevice (Intranet), Google Sheets CSV, Amarin Intranet |

---

## Project Structure

```
amarin-asset/
├── app.py                      # Flask app — routes + business logic ทั้งหมด (~1960 บรรทัด)
├── employees.db                # SQLite database (ไม่อยู่ใน git — .gitignore)
├── edevice_assets.json         # Cache ข้อมูล eDevice (สร้างอัตโนมัติ — ไม่อยู่ใน git)
├── edevice_fetch_status.json   # สถานะ background fetch (สร้างอัตโนมัติ)
├── employees_extracted.json    # Seed data พนักงานเริ่มต้น (ใช้ตอน init_db เท่านั้น)
├── requirements.txt
├── setup.sh                    # One-line installer + updater (Linux)
├── start.sh                    # Dev server
├── start-prod.sh               # Production server (Gunicorn)
├── deploy.sh                   # Deploy คำสั่งเดียว (restart service + deps + health check + เช็ก MCP)
├── install.py                  # Universal installer (macOS/Linux/Windows)
├── templates/
│   └── index.html              # Single-page HTML
├── static/
│   ├── css/style.css
│   └── js/app.js               # Frontend JS ทั้งหมด (~2000 บรรทัด)
└── deploy/
    ├── amarin-employee.service # systemd unit file
    └── nginx-amarin-employee.conf
```

---

## Quick Start

### ⚡ One-line Install (Linux)

```bash
# ติดตั้งครั้งแรก (สร้าง DB ใหม่ seed จาก employees_extracted.json)
curl -sSL https://raw.githubusercontent.com/sumate001/amarin-asset/main/setup.sh | sudo bash

# ติดตั้งพร้อม database ที่มีอยู่
curl -sSL https://raw.githubusercontent.com/sumate001/amarin-asset/main/setup.sh | sudo bash -s -- --db /path/to/employees.db

# อัพเดทโค้ดโดยไม่แตะ database
curl -sSL https://raw.githubusercontent.com/sumate001/amarin-asset/main/setup.sh | sudo bash -s -- --update
```

Script ทำทุกอย่างอัตโนมัติ: clone → venv → pip install → init DB → systemd → nginx → print URL

### 🖥 Local Development

```bash
git clone https://github.com/sumate001/amarin-asset.git
cd amarin-asset
pip install -r requirements.txt
python app.py
# เปิด http://localhost:5050
```

> ถ้าไม่มี `employees.db` จะสร้างและ seed จาก `employees_extracted.json` อัตโนมัติ

---

## Deployment (Production)

ระบบรันบนเครื่อง `it-dashboard` (10.7.255.227) เป็น **systemd user service** ของผู้ใช้ `sumate`
(เปิด linger ไว้ จึง start เองตอน boot โดยไม่ต้อง login)

| Service | Port | รายละเอียด |
|---|---|---|
| `amarin-asset` | 5100 | Gunicorn 2 workers · timeout 300s · `--preload` · unit: `~/.config/systemd/user/amarin-asset.service` |
| `mcp-amarin-asset` | 5201 | MCP server ให้ AI ภายในเชื่อมต่อ (อ่านอย่างเดียว) · repo แยก `~/mcp-servers` — ดู [AI Integration (MCP)](#ai-integration-mcp) |

### 🚀 Deploy คำสั่งเดียว

```bash
./deploy.sh           # deploy โค้ดใน working tree (ติดตั้ง deps + restart service + health check)
./deploy.sh --pull    # git pull origin main ก่อน แล้วค่อย deploy
```

หลัง deploy สคริปต์จะเช็กด้วยว่า MCP server ยังตอบปกติ (ไม่ทำให้ deploy fail)
**ถ้าแก้ / เพิ่ม / เปลี่ยนรูปแบบ JSON ของ API ที่ AI ใช้** ต้องอัปเดต `~/mcp-servers/amarin-asset/server.py`
แล้วรัน `~/mcp-servers/deploy.sh` ด้วย

ปรับ PORT / WORKERS / TIMEOUT: แก้ใน service file แล้ว `systemctl --user daemon-reload && ./deploy.sh`

### Commands

```bash
systemctl --user status amarin-asset          # สถานะ
journalctl --user -u amarin-asset -f          # log ของ service
tail -f gunicorn-error.log gunicorn-access.log
systemctl --user restart amarin-asset         # restart อย่างเดียว (ไม่ติดตั้ง deps)
```

### Configuration (`.env`)

ค่าลับทั้งหมดอยู่ใน `.env` (ไม่อยู่ใน git) — copy จาก `.env.example`:
`EDEVICE_USER`, `EDEVICE_PASS`, `EDEVICE_INIT_PATH`, `SHEETS_ID`, `SHEETS_SCRIPT_URL`

### Backup Database

ก่อนแก้ข้อมูลจำนวนมาก (migration, ลบ/รวม software ฯลฯ) ให้ snapshot ไว้ใน `backups/`:

```bash
cp employees.db backups/employees_$(date +%Y%m%d_%H%M%S)_before_<งาน>.db

# Restore
cp backups/<ไฟล์>.db employees.db && systemctl --user restart amarin-asset
```

> `setup.sh` / `deploy/` (Nginx + `/opt/amarin-employee` + system service) เป็นรูปแบบติดตั้งเดิม
> สำหรับเครื่องใหม่ — เครื่อง production ปัจจุบันไม่ได้ใช้

### ⚠️ Security note

Gunicorn bind `0.0.0.0:5100` และ **API ไม่มี authentication** — เครื่องใดใน LAN ก็เรียก `/api/*` ได้ตรง
(ข้ามการตรวจ token ของ MCP) ควรจำกัดด้วย firewall ให้เฉพาะเครือข่ายที่ใช้งาน หรือเปลี่ยนเป็น bind
`127.0.0.1` หลัง reverse proxy ที่มี auth

---

## AI Integration (MCP)

AI ภายในองค์กรเชื่อมต่อผ่าน **MCP server** ที่ repo แยก `~/mcp-servers` (1 service = 1 MCP server)
MCP server เรียก REST API ของแอปนี้เท่านั้น ไม่แตะ `employees.db` / Google Sheets โดยตรง

```
Local AI (เครื่องอื่นใน LAN) ──Bearer token──▶ mcp-amarin-asset :5201/mcp ──HTTP──▶ amarin-asset :5100/api/*
```

| | |
|---|---|
| Endpoint | `http://10.7.255.227:5201/mcp` (Streamable HTTP) |
| Auth | `Authorization: Bearer <MCP_TOKEN>` — ค่าอยู่ใน `~/mcp-servers/amarin-asset/.env` |
| สิทธิ์ | ระยะที่ 1: อ่านอย่างเดียว (12 tools) |
| Audit log | `~/mcp-servers/amarin-asset/logs/amarin-asset-audit.log` — ทุก tool call |
| Deploy | `~/mcp-servers/deploy.sh` |

รายละเอียด tools, การตั้งค่า client (Open WebUI / LM Studio) และการเพิ่ม service ใหม่: `~/mcp-servers/README.md`

---

## Configuration

ค่าลับ (eDevice, Sheets) อ่านจาก `.env` — ดู [Configuration (.env)](#configuration-env) ส่วนค่าคงที่อื่นอยู่ต้นไฟล์ `app.py`:

```python
DB        = 'employees.db'    # path ของ SQLite
CACHE_TTL = 1800              # cache assets (วินาที, default 30 นาที)

# Google Sheets (สัญญาเช่า)
SHEETS_ID  = os.environ.get('SHEETS_ID', '')  # จาก .env
SHEETS_URL = f'https://docs.google.com/spreadsheets/d/{SHEETS_ID}/export?format=csv'

# eDevice Intranet
EDEVICE_LOGIN_URL = 'http://amarin.intra/webappl/acorporate/index.aspx?s=out'
EDEVICE_LIST_URL  = 'http://www.amarin.intra/webappl/eDevice_ATV/Computer1.asp'
```

> **ข้อจำกัด:** Sync eDevice และ Sync Intranet ต้องรันบนเครื่องที่เชื่อมต่อ **Intranet อมรินทร์** เท่านั้น

---

## Database Schema

### `employees`

| คอลัมน์ | ชนิด | คำอธิบาย |
|---|---|---|
| id | INTEGER PK | รหัสในระบบ |
| emp_code | TEXT | รหัสพนักงาน (จาก eDevice) |
| name | TEXT NOT NULL | ชื่อ-นามสกุล |
| nickname | TEXT | ชื่อเล่น |
| bu / bu_code | TEXT | Business Unit |
| department | TEXT | แผนก |
| position | TEXT | ตำแหน่ง |
| email / phone | TEXT | ช่องทางติดต่อ |
| start_date | TEXT | วันเริ่มงาน (YYYY-MM-DD) |
| status | TEXT | `active` / `inactive` |

### `asset_assignments`
เก็บว่า asset_no ไหนกับพนักงาน id ไหน — **override** ข้อมูลจาก eDevice

### `asset_notes`
สถานะดำเนินการของ asset: `pending` / `returned` / `renewed` / `bought`

### `asset_transfer_log`
ประวัติการโอน asset ระหว่างพนักงาน (from_id, to_id, transfer_type)

---

## API Reference

### Employees

| Method | Endpoint | คำอธิบาย |
|---|---|---|
| GET | `/api/employees` | รายชื่อ (pagination + filter: q, bu, dept, status) |
| GET | `/api/employees/<id>` | พนักงานรายคน |
| POST | `/api/employees` | เพิ่มพนักงาน |
| PUT | `/api/employees/<id>` | แก้ไขพนักงาน |
| DELETE | `/api/employees/<id>` | ลบพนักงาน |
| GET | `/api/employees/<id>/assets` | ทรัพย์สิน IT ของพนักงาน |
| GET | `/api/filters` | BU list + department list |
| GET | `/api/stats` | สถิติ (total, by_bu, by_dept) |
| GET | `/api/export/excel` | Export Excel |
| POST | `/api/import/excel` | Import Excel |

### IT Assets

| Method | Endpoint | คำอธิบาย |
|---|---|---|
| GET | `/api/assets` | รายการ asset (cache 30 นาที) |
| GET | `/api/assets/meta` | ประเภทและ BU list สำหรับ filter |
| GET | `/api/assets/employee-map` | map employee_id → count |
| GET | `/api/assets/export` | Export Excel |
| PUT | `/api/assets/<asset_no>/resolution` | อัพเดทสถานะดำเนินการ |
| POST | `/api/assets/transfer-bulk` | โอน asset หลายรายการ |

**Query params `/api/assets`:**

| Param | ค่า | คำอธิบาย |
|---|---|---|
| `q` | text | ค้นหา S/N, รหัสเครื่อง, ชื่อพนักงาน |
| `status` | `expired/critical/warning/ok/unknown` | สถานะสัญญา |
| `ownership` | `เช่า` / `ซื้อ` | ประเภทสัญญา |
| `type` | text | ประเภทเครื่อง |
| `bu` | bu_code | Business Unit |

### Accessories (คลังอุปกรณ์เสริม)

| Method | Endpoint | |
|---|---|---|
| GET / POST | `/api/accessories/types` | ประเภท · PUT/DELETE `/api/accessories/types/<id>` |
| GET / POST | `/api/accessories/items` | รายการ + `stock` / `issued` / `low` · POST ใส่ `qty` = รับเข้าครั้งแรก |
| POST | `/api/accessories/items/<id>/receive` | รับเข้า `{qty, po_no, unit_price, note}` |
| POST | `/api/accessories/items/<id>/adjust` | ปรับยอดเป็น `{count, note}` (note บังคับ) |
| GET | `/api/accessories/items/<id>/moves` | ประวัติ |
| GET | `/api/employees/<id>/accessories` | ที่ถืออยู่ + ประวัติ |
| POST | `/api/employees/<id>/accessories/issue` · `/return` | เบิก `{item_id, qty, note}` / คืน (+`damaged`) |

ยอดคงเหลือ = รับเข้า + คืน − เบิก ± ปรับยอด (จาก `accessory_moves`) — ห้ามแก้ยอดตรง ให้บันทึกเป็นการเคลื่อนไหว

### Software Lots (ล็อตการซื้อ)

| Method | Endpoint | |
|---|---|---|
| GET | `/api/software/lots?software_id=&bu=&all=1` | ล็อต (all=1 รวมที่ต่ออายุแล้ว/ยกเลิก) |
| POST | `/api/software/lots` | เพิ่มล็อต `{software_id, bu_code, seats, start_date, end_date, po_no, ...}` |
| PUT / DELETE | `/api/software/lots/<id>` | แก้ / ลบ (ยกเลิก = PUT `{status:'cancelled'}`) |
| POST | `/api/software/lots/<id>/renew` | ต่ออายุ → ล็อตใหม่ (ต้องมี `end_date`) + ปิดล็อตเดิม |
| GET | `/api/software/renewals?days=90&bu=` | ล็อตที่ต้องต่ออายุ / ยังไม่กรอกวันหมด |

`software_bu_seats` และ `software_catalog.seats/renew_date/unit_price` เป็นค่าที่คำนวณจากล็อต — อย่าเขียนตรง

### Sync

| Method | Endpoint | คำอธิบาย |
|---|---|---|
| GET | `/api/sync/preview` | Preview diff จาก Intranet (พนักงาน) |
| POST | `/api/sync/apply` | Apply sync พนักงาน |
| POST | `/api/sync/edevice/fetch-start` | เริ่ม background fetch จาก eDevice |
| GET | `/api/sync/edevice/fetch-status` | สถานะ background fetch (running/done/count/total) |
| GET | `/api/sync/edevice/preview` | Preview match eDevice ↔ พนักงาน (ใช้ cache) |
| POST | `/api/sync/edevice/apply` | Apply sync eDevice → asset_assignments |

### Dashboard

| Method | Endpoint | คำอธิบาย |
|---|---|---|
| GET | `/api/dashboard/rental` | ข้อมูลแท็บบริหารสัญญา + timeline รายเดือน |

---

## Contract Status

| สถานะ | เงื่อนไข |
|---|---|
| 🔴 หมดสัญญาเช่า | end_date < วันนี้ และ eDevice ≠ Expire |
| ⚠️ eDevice Expire | eDevice status = Expire (ทุกเครื่อง ทั้งซื้อและเช่า) |
| 🟠 `critical` | เหลือ ≤ 90 วัน |
| 🟡 `warning` | เหลือ ≤ 180 วัน |
| 🟢 `ok` | เหลือ > 180 วัน |
| ⚪ `unknown` | ไม่มี end_date (eDevice-only) |
| 🗑 ตัดจำหน่าย | เครื่องซื้อ + eDevice = Expire |
| 🏢 ส่วนกลาง | eDevice ระบุ "ทรัพย์สินของ: ส่วนกลาง" |

---

## BU Codes

| Code | บริษัท |
|---|---|
| APUB | Amarin Publishing |
| APRINT | Amarin Printing & Packaging |
| ACS | Amarin Corporate Support |
| ABOOK | Amarin Book Center |
| AMTV | Amarin Television |
| AOMNI | Amarin Omniverse |
| AME | Amarin Media & Event / AME Imaginative |

---

## Notes

- `edevice_assets.json` — cache ข้อมูลเครื่องจาก eDevice สร้างอัตโนมัติ ไม่ต้อง commit
- `edevice_fetch_status.json` — state ของ background fetch สร้างอัตโนมัติ ไม่ต้อง commit
- `employees.db` — ห้าม commit เด็ดขาด (อยู่ใน `.gitignore`)
- Cache assets หมดอายุทุก 30 นาที หรือหลัง sync eDevice apply ทันที
- `app.js` ใช้ cache-bust ด้วย md5 hash ใน URL (`?v=xxxxxxxx`) — browser จะโหลดใหม่ทุกครั้งที่ไฟล์เปลี่ยน
