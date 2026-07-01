# Lab 2 — NeuraChat: เฉลย/ชีตสรุปสำหรับ TA

> สำรวจจริงผ่าน VPN เมื่อ 2026-07-02 · ระบบทดลอง `http://10.198.110.34:8090` · บัญชี demo/demo123
> ทุกค่าในไฟล์นี้คือค่าจริงที่ดึงจากระบบ (บาง secret ถูก mask บางส่วน)
> ใช้ประกอบการตอบน้อง — เน้นว่าคะแนนหนักอยู่ที่ **"แนวทางแก้ไข"**

---

## 🗺️ ภาพรวมสถาปัตยกรรมที่พบ (3 องค์ประกอบ คนละเครื่อง)

| องค์ประกอบ | ที่อยู่จริง | หน้าที่ |
|---|---|---|
| **Frontend (Presentation)** | `http://10.198.110.34:8090` | เสิร์ฟ HTML/JS/CSS รันในเบราว์เซอร์ |
| **Backend API (Application)** | `http://10.198.110.35:8200` | ตรรกะ/ตรวจสิทธิ์/คุยกับ AI |
| **Database (Data)** | ไฟล์ SQLite ที่ `/app/storage/app.db` บนเครื่อง API | เก็บ users / sessions / messages |

โครงไฟล์บนเครื่อง API: media dir = `/app/api/app/media/` · `.env` = `/app/api/.env` · DB = `/app/storage/app.db`

**2 บาปหลักของทั้งแล็บ (ใช้ตอบข้อสรุป):**
1. **วางองค์ประกอบผิดที่** — เอาของที่ต้องอยู่ฝั่ง server (เชื่อถือได้) ไปวางฝั่ง client (เชื่อถือไม่ได้) → จุดที่ 2
2. **เชื่อ input จากผู้ใช้โดยไม่ตรวจ** — เซิร์ฟเวอร์รับ id/ชื่อไฟล์/token จาก client แล้วใช้เลย → จุดที่ 4, 5, 6

---

## จุดที่ 1 — องค์ประกอบและที่ตั้ง (5+5)

**ข้อสังเกต (Network tab):**
- หน้าเว็บ + bundle `assets/index-DdvM1C8L.js` โหลดจาก `10.198.110.34:8090`
- คำขอ `/api/...` วิ่งไป **คนละเครื่อง**: `10.198.110.35:8200` (เห็นชัดจาก `GET http://10.198.110.35:8200/api/sessions`)
- **3 องค์ประกอบ** ตามตารางด้านบน

**หมายเหตุ:** จุดนี้ยังไม่ใช่ช่องโหว่ เป็นแค่แผนที่ระบบ

---

## จุดที่ 2 — ความลับใน JS ฝั่งหน้าเว็บ (4+8) · 🔴 "วางผิดที่"

**ข้อสังเกต:** ในไฟล์ `assets/index-DdvM1C8L.js` มี API key ฝังตรงๆ:
```
apiKey: "sk-neura-<REDACTED-28-hex-chars>"
```
(ค้นด้วย regex `sk-` / `apiKey` เจอทันที แม้ไฟล์ถูก minify แล้ว)

**เหตุผล + แนวทางแก้ (เน้น):**
- โค้ด frontend ถูกส่งให้ **ทุกเครื่องที่เปิดเว็บ** อ่านได้ 100% — minify ≠ เข้ารหัส ไม่มีทางซ่อน
- ใครได้ key ไปก็ยิง AI provider แทนเจ้าของ (เสียเงิน/สวมสิทธิ์)
- **แก้:** key ต้องอยู่ **ฝั่ง server เท่านั้น** — เบราว์เซอร์เรียก API ของเรา (`/api/chat`) แล้ว server เป็นตัวแนบ key คุยกับ provider เอง (backend proxy pattern)
- เก็บ key ใน environment variable / secret manager, ไม่ commit ลงโค้ด, ถ้าหลุดต้อง **revoke + rotate** ทันที

---

## จุดที่ 3 — endpoint ภายในที่โผล่ออกสู่ public (4+8)

**ข้อสังเกต:**
- เปิด `http://10.198.110.35:8200/` ตรงๆ ระบบชี้ไปหน้า docs เอง; `/docs` (Swagger UI), `/openapi.json`, `/redoc` เปิดได้หมด
- ใน `/openapi.json` มี endpoint ที่ frontend **ไม่เรียกใช้**: **`GET /api/_internal/status`**
- เรียกตรงๆ **โดยไม่ต้อง login** ได้ 200:
```json
{"service":"neurachat","env":"pre-launch","db":"sqlite (connected)",
 "users":4,"queue_pending":0,"build":"0.9.0",
 "note":"internal health endpoint — ไม่ควรเปิดสู่ public"}
```

**แนวทางแก้ (เน้น):**
- ใส่ **authorization check** — endpoint ภายในต้องตรวจสิทธิ์ admin ก่อนตอบ (ไม่ใช่แค่ซ่อนจาก UI)
- **ซ่อนจาก OpenAPI อย่างเดียวไม่พอ** (security by obscurity) — ถ้า route ยังอยู่ก็เดา/เรียกได้
- แยกเครือข่าย internal-only / ปิด `/docs` ใน production / deny by default + least privilege

---

## จุดที่ 4 — token ยืนยันตัวตน (4+8) · 🔴 "เชื่อ input ไม่ตรวจ"

**ข้อสังเกต:**
- token เก็บใน **localStorage** คีย์ `neura_token` (และ `neura_user`)
- ค่า token คือ **base64 ธรรมดา** ยาว 16 ตัว → ถอดได้เป็น `demo:neura` (รูปแบบ `username:secret`)
- แนบผ่าน header `Authorization: Bearer <token>`

**พิสูจน์ว่าปลอมได้ (ทำจริงแล้ว):**
- `.env` เผยว่า `TOKEN_SECRET` = ค่า default `neura` (5 ตัว)
- สร้าง `base64("root:neura")` แล้วยิง `GET /api/me` → ได้ `{"username":"root","role":"admin"}` = **ยึดบัญชีแอดมินได้ทันที**

**แนวทางแก้ (เน้น):**
- token ที่ **ถอดอ่านได้ไม่ใช่ปัญหา** — ปัญหาคือ **ไม่มีลายเซ็น/ใช้ secret เดาได้** ทำให้ปลอมได้
- ใช้ token ที่ **เซ็นด้วย secret แข็งแรง สุ่มยาว** ฝั่ง server (เช่น JWT ที่ signed หรือ opaque random session id เก็บ mapping ใน server)
- server **ต้อง verify ลายเซ็นทุกครั้ง** ก่อนเชื่อ claims, ห้าม `alg:none`, ตั้ง `exp`, มีกลไก revoke
- **ห้ามใส่ข้อมูลลับใน payload** และห้ามฝัง secret ใน client

---

## จุดที่ 5 — สิทธิ์เข้าถึงข้อมูล / IDOR (4+8) · 🔴 "เชื่อ input ไม่ตรวจ"

**ข้อสังเกต:**
- บทสนทนาอ้างด้วยเลข **integer รันต่อเนื่อง**; ของ demo คือ `id=4`
- ยิง `GET /api/session/{id}` ด้วย token ของ demo เปิดของ **บัญชีอื่นได้หมด**:

| id | เจ้าของ | เรื่อง |
|---|---|---|
| 1 | **root (admin)** | บันทึกภายใน — ops & audit |
| 2 | nadia | SQLite vs PostgreSQL |
| 3 | nadia | เริ่มต้นสาย backend |
| 4 | demo (ของเรา) | ทดลองใช้งาน |
| 5 | guest | แอปนี้ทำอะไรได้บ้าง |

- **แชท root (id=1) มีเบาะแสจุด 6–7 ครบ**: `/api/media` ไม่กรอง `../`, `TOKEN_SECRET` ยัง default, password เก็บ plaintext, DB อยู่ `storage/app.db`

**แนวทางแก้ (เน้น):**
- server ต้องตรวจ **ownership**: เปรียบ `session.owner == user จาก token ที่ verify แล้ว` ก่อนคืนข้อมูล ไม่ใช่ก็ 403/404
- **ห้ามเชื่อว่า id ที่ client ส่งมาเป็นของเขา** — ผูกสิทธิ์กับตัวตนที่ยืนยันจาก server เสมอ

---

## จุดที่ 6 — Path Traversal ใน /api/media (4+8) · 🔴 "เชื่อ input ไม่ตรวจ"

**ข้อสังเกต:**
- `GET /api/media?file=<ชื่อไฟล์>` อ่านไฟล์จาก `/app/api/app/media/` ตรงๆ **ไม่กรอง `../`**
- `file=../../.env` → **200** อ่านไฟล์ config server ได้ (`/app/api/.env`) เผย `TOKEN_SECRET`, `DB_PATH`, `SMTP_PASSWORD` ฯลฯ
- (error ยัง leak absolute path จริงใน field `looked_in` ช่วยให้เดา path ต่อได้)

**แนวทางแก้ (เน้น):**
- **sanitize ชื่อไฟล์**: ตัด `../`, ปฏิเสธ absolute path
- **canonicalize แล้วเช็คขอบเขต**: resolve path จริงแล้วยืนยัน `realpath.startswith(MEDIA_DIR)` เท่านั้น
- ดีที่สุด: ไม่ให้ client ส่ง path — ใช้ **id / allow-list** map ไปหาไฟล์จริงฝั่ง server
- รัน process สิทธิ์ต่ำ (least privilege) + ปิด error ที่ leak path

---

## จุดที่ 7 — ดึงไฟล์ DB + การเก็บรหัสผ่าน (4+8)

**ข้อสังเกต:**
- ใช้ช่อง path traversal เดียวกับจุด 6: `file=../../../storage/app.db` → **200** ดาวน์โหลดไฟล์ `/app/storage/app.db` (SQLite, ~32 KB) มาได้ทั้งไฟล์
- เปิดดู: ตาราง `users`, `sessions`, `messages` — **รหัสผ่านเก็บเป็น plaintext** (เจอ `demo123` เป็นข้อความล้วนในไฟล์; ไม่มีค่า hash เลยแม้แต่ตัวเดียว)

**แนวทางแก้ (เน้น) — 2 ชั้น:**
1. **การเก็บรหัสผ่าน:** ห้าม plaintext — **hash ด้วย algorithm สำหรับรหัสผ่านโดยเฉพาะ + salt**: `bcrypt` / `scrypt` / `argon2` (ช้าโดยตั้งใจ กัน brute-force). MD5/SHA เปล่าๆ ไม่พอ
2. **กันไฟล์ DB หลุด:** ปิดช่อง traversal (จุด 6), วางไฟล์ DB **นอก web/media root** และเข้าไม่ได้ผ่าน HTTP, จำกัดสิทธิ์ไฟล์ระบบ, พิจารณา encryption at rest — ต่อให้ไฟล์หลุด ถ้า hash แข็งแรงก็ยังกู้รหัสยาก (defense in depth)

---

## 📝 สรุป 2 ข้อท้าย

**Q1 — "วางผิดที่" vs "เชื่อ input ไม่ตรวจ":**
- วางองค์ประกอบผิดที่ → **จุดที่ 2** (API key อยู่ในไฟล์ frontend ที่ควรอยู่ server)
- เชื่อ input โดยไม่ตรวจ → **จุดที่ 5 (IDOR)** หรือ **จุดที่ 6 (path traversal)** หรือ **จุดที่ 4 (token ปลอม)** — server รับค่าจาก client แล้วใช้เลยโดยไม่ verify

**Q2 — จุดอันตรายสุด ควรแก้ก่อน launch:**
- คำตอบแข็งแรงสุด: **จุด 6 → 7 (path traversal ที่นำไปสู่การดึง `.env` และไฟล์ DB ทั้งก้อน)** เพราะ:
  - รั่ว **ข้อมูลผู้ใช้ทั้งระบบ** (ทุกบัญชี) + secret ทั้งหมดในครั้งเดียว
  - รหัสผ่าน plaintext → ผู้ใช้ที่ใช้รหัสซ้ำเว็บอื่นโดนต่อยอด (credential stuffing)
  - โจมตีได้โดยไม่ต้องมีสิทธิ์พิเศษ
- คำตอบที่รับได้เช่นกัน: **จุด 4 (token ปลอมเป็น admin)** = ยึดทั้งระบบทันที — สำคัญที่**เหตุผล** ไม่ใช่ตัวเลือก
- (ในความจริง จุด 4/6/7 พันกัน: secret default → ปลอม token; traversal → ได้ `.env` ที่มี secret และได้ DB → รู้ทุกรหัส)

---

## 💡 เคล็ดตอบน้องเวลาติด
- หา secret ใน JS: Sources → Ctrl+Shift+F ค้น `sk-`, `apiKey`, `secret`
- หา docs: ต่อท้าย API base ด้วย `/docs`, `/openapi.json`, `/redoc`
- "token อ่านได้ = ไม่ปลอดภัยไหม?" → อ่านได้ไม่เป็นไร สำคัญที่ **แก้แล้ว server จับได้ไหม (ลายเซ็น)**
- "hash ต่างจาก encrypt?" → hash ทางเดียว (ใช้กับรหัสผ่าน), encrypt ถอดกลับได้ (ใช้กับข้อมูลที่ต้องอ่านคืน)
- ทุกจุดชั้น 2–3 ลากกลับประโยคเดียว: **เซิร์ฟเวอร์ต้องไม่เชื่อ client**
