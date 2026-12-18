# Changelog

---

## [Unreleased] — 2026-11-27

### Added
- **AI Integration (MCP)** — MCP server `mcp-amarin-asset` (repo แยก `~/mcp-servers`, port 5201, Streamable HTTP + Bearer token)
  ให้ local AI ภายในอ่านข้อมูลพนักงาน, asset, software, printer, eDevice sync ผ่าน API (ระยะที่ 1: อ่านอย่างเดียว, มี audit log)
- `deploy.sh` เช็กว่า MCP server ยังตอบหลัง deploy และเตือนให้อัปเดต MCP เมื่อแก้ API

### Added (คลังอุปกรณ์เสริม)
- **คลังอุปกรณ์เสริม** (เมาส์ คีย์บอร์ด หูฟัง ฯลฯ) — ปุ่ม 🖱️ คลังอุปกรณ์ ที่หน้ารายชื่อพนักงาน
  - ประเภทอุปกรณ์เพิ่ม/แก้/ปิดใช้งานได้เอง (ตั้งต้น: เมาส์, คีย์บอร์ด, หูฟัง, เว็บแคม, สายชาร์จ/อะแดปเตอร์)
  - รายการรุ่น/ยี่ห้อ + จำนวนขั้นต่ำ (เตือนใกล้หมด) · รับเข้า (PO/ราคา) · ปรับยอดตามที่นับได้ (ต้องใส่เหตุผล) · ประวัติ
  - ตารางพนักงานมีช่อง **อุปกรณ์** → เบิก (ตัดสต็อก, ต้องมีของพอ, เฉพาะคน Active) / คืน / คืนแบบชำรุด
  - ตาราง `accessory_types`, `accessory_items`, `accessory_moves` — คงเหลือคำนวณจากประวัติทั้งหมด
  - หน้าพนักงาน: ตัวกรอง 🖱️ ถืออุปกรณ์เสริม และเลือกประเภทอุปกรณ์ (เช่น คนที่ถือหูฟัง)
  - แก้: อุปกรณ์ที่คืนครบแล้วยังแสดงในรายการที่ถืออยู่ (0 ชิ้น) — `HAVING qty` ไปอ้างคอลัมน์ดิบแทนยอดรวม
  - API: `/api/accessories/types`, `/api/accessories/items` (+ `/receive`, `/adjust`, `/moves`),
    `/api/accessories/employee-map`, `/api/employees/<id>/accessories` (+ `/issue`, `/return`)

### Added (Software)
- ตาราง "Software ที่ถือครอง แยกตาม BU" มีคอลัมน์ **ในคลัง** (license ที่ซื้อไว้จากล็อต) พร้อม เหลือ / เกิน
  · เลือก BU = ของ BU นั้น · Export Excel เรียงคอลัมน์ตามหน้าจอ (รวม → ในคลัง → เหลือ/เกิน → ⚠)
- **ล็อตการซื้อ Software** (`software_lots`) — ซื้อแต่ละครั้งบันทึกเป็น 1 ล็อต: BU, จำนวน, วันเริ่ม/หมดอายุ, PO,
  ผู้ขาย/ผู้ติดต่อ, ราคา, ต่ออายุอัตโนมัติ, ผู้รับผิดชอบ · ยอดซื้อ/วันหมดอายุราย BU คำนวณจากล็อตที่ยังใช้อยู่
  - คลัง Software: ปุ่ม 📦 ล็อต ในแต่ละรายการ → เพิ่ม / แก้ / 🔁 ต่ออายุ (สร้างรอบใหม่ ปิดรอบเดิม) / ยกเลิก / ดูประวัติ
  - ฟอร์มคลังไม่มีช่องจำนวนซื้อ/วันต่ออายุ/ราคาแล้ว (ย้ายไปอยู่ที่ล็อต)
  - Dashboard บริหาร Software: การ์ด 🔁 ต้องต่ออายุ (เลยกำหนด / ภายใน 30 วัน / ภายใน 90 วัน / รายปีที่ยังไม่กรอกวันหมด + งบโดยประมาณ)
  - API: `GET/POST /api/software/lots`, `PUT/DELETE /api/software/lots/<id>`, `POST /api/software/lots/<id>/renew`,
    `GET /api/software/renewals?days=&bu=`
  - migration อัตโนมัติตอน start: ยอดซื้อราย BU เดิม 1 แถว → 1 ล็อต (วันที่ผิดรูปแบบถูกล้างและจดไว้ในหมายเหตุ)
- Dashboard บริหาร Software → ตาราง "Software ที่ถือครอง แยกตาม BU" มีคอลัมน์ **หมดอายุ**
  (ทุก BU = วันที่ใกล้สุด ชี้ดูราย BU · เลือก BU = ของ BU นั้น · ≤90 วันสีส้ม, หมดแล้วสีแดง, วันที่ผิดรูปแบบขึ้น ⚠)
- ตรวจรูปแบบวันต่ออายุ (YYYY-MM-DD) ตอนบันทึกคลัง Software
- Export Excel ของ Software (ชีทสรุป) ตรงกับตาราง "Software ที่ถือครอง แยกตาม BU": ใช้ช่องค้นหาด้วย (`?q=`),
  เพิ่มคอลัมน์หมดอายุ + ⚠ ถือโดยคนไม่ Active, เลือก BU แล้วแสดงเฉพาะ Software ที่ BU นั้นถืออยู่

### Fixed
- **พนักงานเปลี่ยนชื่อแล้ว sync ไม่เปลี่ยน / ถูกแยกเป็น 2 คน** — Sync Intranet จับคู่ด้วยชื่ออย่างเดียว คนเปลี่ยนชื่อจึงถูก
  inactive + ถอน software แล้วถูกเพิ่มเป็นแถวใหม่ที่ไม่มี emp_code ทำให้ Sync eDevice ผูกเครื่องกลับไปที่แถวเก่า (ชื่อเก่า)
  - Sync Intranet: ถ้าชื่อไม่ตรงให้จับคู่ด้วย email (ไม่สน . _ -) → อัปเดตชื่อในแถวเดิมแทน (preview มี `to_rename`)
  - Sync eDevice: emp_code ชี้แถว inactive แต่ชื่อตรงกับแถว active → ผูกกับแถว active และย้าย emp_code
  - `python app.py --merge-renamed [--apply]` รวมแถวซ้ำที่เกิดไปแล้ว (ย้ายเครื่อง/software/emp_code, คืน software ที่ถูกถอน)

### Changed
- README: เขียนส่วน Deployment ใหม่ให้ตรงกับ production จริง (systemd user service `amarin-asset`, `.env`, backup ใน `backups/`)
  และเพิ่ม Security note — API บน `0.0.0.0:5100` ไม่มี authentication
- DEVGUIDE: อัปเดต architecture diagram / deployment pipeline และเพิ่ม §12 AI Integration — MCP Server

---

## [1.4.1] — 2026-06-25

### Fixed
- **eDevice sync ขึ้น "Worker ถูก kill กลางคัน (WORKER TIMEOUT)"** — เดิม fetch รันใน daemon thread *ในตัว Gunicorn worker* เวลา parse หลายพันหน้า GIL อิ่มตัว worker ตอบ heartbeat ให้ arbiter ไม่ทัน → arbiter `SIGKILL` worker → thread fetch ตายกลางคัน
- **heartbeat false-positive** — เดิมอัพเดท heartbeat ทุก 50 เครื่อง ถ้า network ช้าอาจค้าง >120s แล้วถูกตีว่า timeout ทั้งที่ยังทำงานอยู่

### Changed
- **eDevice fetch รันเป็น subprocess แยกอิสระจาก Gunicorn** — `subprocess.Popen([..., '--edevice-fetch'], start_new_session=True)` แทน background thread → Gunicorn จะ recycle/kill worker ยังไงก็ไม่กระทบ fetch
- เพิ่ม CLI entry point `python app.py --edevice-fetch` (จุดที่ subprocess เรียก)
- heartbeat อัพเดทแบบ **อิงเวลา (~5s)** แทนอิงจำนวนเครื่อง
- ลบฟังก์ชัน `_edevice_fetch_bg()` ที่ไม่ใช้แล้ว

### Added
- **`deploy.sh` — deploy ด้วยคำสั่งเดียว** — restart Gunicorn ด้วยโค้ดล่าสุด + ติดตั้ง deps + health check (`./deploy.sh` ใช้โค้ดใน working tree, `./deploy.sh --pull` git pull ก่อน)

---

## [1.4.0] — 2026-06-22

### Fixed
- **DB ไม่ถูก initialize เมื่อรันด้วย Gunicorn** — `init_db()` ย้ายออกมา module level (ไม่อยู่ใน `if __name__ == '__main__'`) เพราะ Gunicorn import module โดยไม่ผ่าน block นั้น ทำให้ `employees.db` ว่างเปล่าและทุก request ได้ 500 error
- **eDevice sync ค้าง / 504 timeout** — live fetch ดึง 4,757 devices ใช้เวลา 3-5 นาที เกิน Nginx `proxy_read_timeout 120s` และ Gunicorn `--timeout` เดิม
- **edevice_assets.json ว่างเปล่าทำให้ live fetch ทุกครั้ง** — เพิ่ม `if data:` check ก่อน return cache

### Added
- **Background fetch system สำหรับ eDevice** — `POST /api/sync/edevice/fetch-start` เริ่ม thread background, `GET /api/sync/edevice/fetch-status` ให้ frontend poll ทุก 3 วินาที พร้อม progress bar แสดง X/4757 รายการ
- **File-based fetch state** — state เขียน/อ่านผ่าน `edevice_fetch_status.json` ทำให้ทุก Gunicorn worker เห็นสถานะเดียวกัน (global variable ไม่ทำงานกับ multi-process)
- **Cache-busting สำหรับ app.js** — `?v=<md5-hash>` ใน script tag คำนวณจาก content ของไฟล์ browser โหลดใหม่อัตโนมัติทุกครั้งที่ deploy
- **Progress bar ใน Sync eDevice modal** — แสดง count/total และ % ขณะ fetch

### Changed
- Gunicorn `--timeout` เพิ่มจาก 120s → 300s
- `ThreadPoolExecutor max_workers` เพิ่มจาก 15 → 50 (เพื่อเร่ง fetch)
- ปุ่ม "ดึงข้อมูลใหม่จาก eDevice" เปลี่ยนจาก checkbox เป็น button ที่ trigger background fetch

---

## [1.3.2] — 2026-06

### Fixed
- `central_type` มี HTML tag `<font>` ติดมาจาก eDevice ทำให้ `is_central=False` เสมอ

### Changed
- ย้ายปุ่ม "ล้าง Filter" ไปอยู่หลัง checkbox สุดท้าย

---

## [1.3.1] — 2026-06

### Added
- `setup.sh` รองรับ `--db` flag สำหรับระบุ path ของ `employees.db` ที่มีอยู่
- `setup.sh` auto-detect `employees.db` ใน current directory

### Changed
- `setup.sh` กลายเป็น one-line installer ที่รองรับทั้ง install และ update mode

---

## [1.3.0] — 2026-05

### Added
- ปุ่ม "ล้าง Filter ทั้งหมด" และกด × บน tag เพื่อยกเลิกทีละตัว
- Dashboard แท็บ "บริหารเครื่อง" — anomaly panels

### Fixed
- eDevice Expire นับแยกจากสัญญาเช่าหมดอายุ (เครื่องซื้อ + Expire = ตัดจำหน่าย ไม่นับเป็น "หมดสัญญา")
