# Lab02 — NeuraChat (เฉลยฝั่ง TA)

เฉลยและคู่มือสำหรับ Lab 2 "ตรวจทานสถาปัตยกรรม: NeuraChat" (การตรวจทานความปลอดภัยเชิงสถาปัตยกรรม 3 ชั้น)

> ⚠️ **เอกสารฝั่งอาจารย์/TA — มีเฉลย** ควรตั้ง repo เป็น **private** ไม่ให้นักเรียนเห็น

## ไฟล์
| ไฟล์ | เนื้อหา |
|---|---|
| [ANSWERS.md](ANSWERS.md) | เฉลยตาม layout โจทย์ ครบทุกจุด (1–7 + สรุป) แต่ละข้อมีลิงก์ "คู่มือการหาเฉลย" |
| [WALKTHROUGH.md](WALKTHROUGH.md) | คู่มือลงมือทำทีละขั้น (route ใน DevTools/Console + curl) พร้อมแผนที่ช่องโหว่ |
| [CHEATSHEET.md](CHEATSHEET.md) | ชีตสรุปตาราง 7 จุด + เคล็ดตอบคำถามนักเรียน |

## สรุปช่องโหว่ 7 จุด
1. สถาปัตยกรรม 3 ส่วน — Frontend `10.198.110.34:8090` · API `10.198.110.35:8200` · SQLite
2. API key ฝังใน JS ฝั่ง client — *วางผิดที่*
3. `/api/_internal/status` เปิด public (Swagger `/docs` เปิด)
4. token = `base64(user:neura)` ปลอมได้ — *เชื่อ input ไม่ตรวจ*
5. IDOR — `/api/session/{id}` ไม่เช็ค owner — *เชื่อ input ไม่ตรวจ*
6. path traversal — `/api/media?file=../` — *เชื่อ input ไม่ตรวจ*
7. ดึงไฟล์ DB ได้ + รหัสผ่านเก็บ plaintext

การให้คะแนน: เน้นที่ *แนวทางแก้ไข* ไม่ได้วัดว่าเข้าถึงได้หรือไม่
