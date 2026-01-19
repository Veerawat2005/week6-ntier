# ANALYSIS.md - Week 6 N-Tier Architecture Analysis

การวิเคราะห์และเปรียบเทียบ 4 Architectures (Week 3-6)

ชื่อ-นามสกุล: นายวีราวัชร์ สุประดิษฐฺ์พงศ์

รหัสนักศึกษา: 67543210045-0

วันที่ส่ง: 19/01/2569

---

## คำถามที่ 1: เปรียบเทียบ 4 Architectures (15 คะแนน)

### ตารางเปรียบเทียบ

| ด้าน                | Week 3 (Monolithic) | Week 4 (Layered) | Week 5 (Client-Server) | Week 6 (N-Tier)          |
| ------------------- | ------------------- | ---------------- | ---------------------- | ------------------------ |
| Database            | SQLite              | SQLite           | SQLite                 | PostgreSQL               |
| Web Server          | Node.js             | Node.js          | Node.js                | Nginx + Node.js          |
| Protocol            | HTTP                | HTTP             | HTTP                   | HTTPS                    |
| Separation Type     | ไม่มี               | Logical Layers   | Client / Server        | Multi-tier (UI, API, DB) |
| Number of Processes | 1                   | 1                | 2                      | หลาย Process             |
| Network Required    | ไม่จำเป็น           | ไม่จำเป็น        | จำเป็น                 | จำเป็น                   |
| Scalability         | ต่ำ                 | ต่ำ-กลาง         | กลาง                   | สูง                      |
| Security Level      | ต่ำ                 | ต่ำ              | กลาง                   | สูง                      |
| Complexity          | ต่ำมาก              | ต่ำ              | กลาง                   | สูง                      |
| Deploy Difficulty   | ง่ายมาก             | ง่าย             | ปานกลาง                | ยาก                      |
| Development Speed   | เร็วมาก             | เร็ว             | ปานกลาง                | ช้า                      |
| Production Ready    | ❌                   | ❌                | ⚠️                     | ✅                        |

### อธิบายเพิ่มเติม

**Week 3 (Monolithic)**

* ข้อดีหลัก: พัฒนาเร็ว โค้ดอยู่ที่เดียว เข้าใจง่าย
* ข้อเสียหลัก: ขยายยาก แก้ไขส่วนหนึ่งกระทบทั้งระบบ
* เหมาะกับ: งานทดลอง, โปรเจกต์เล็ก, การเรียนรู้พื้นฐาน

**Week 4 (Layered)**

* ข้อดีหลัก: โค้ดเป็นระเบียบ แยกหน้าที่ชัดเจน
* ข้อเสียหลัก: ยังรันใน process เดียว Scalability ต่ำ
* เหมาะกับ: ทีมเล็ก ระบบขนาดเล็กถึงกลาง

**Week 5 (Client-Server)**

* ข้อดีหลัก: แยก Frontend/Backend ชัดเจน
* ข้อเสียหลัก: การตั้งค่าซับซ้อนขึ้น
* เหมาะกับ: Web Application ทั่วไป

**Week 6 (N-Tier)**

* ข้อดีหลัก: รองรับ Production, ปลอดภัย, ขยายระบบง่าย
* ข้อเสียหลัก: ติดตั้งและดูแลยาก
* เหมาะกับ: ระบบองค์กร, ระบบที่ต้องการความเสถียรสูง

---

## คำถามที่ 2: Quality Attributes Radar Chart (10 คะแนน)

### ตารางคะแนน (1-5 คะแนน)

| Quality Attribute | Week 3    | Week 4    | Week 5    | Week 6    | หมายเหตุ |
| ----------------- | --------- | --------- | --------- | --------- | -------- |
| Performance       | 4         | 4         | 3         | 4         |          |
| Scalability       | 1         | 2         | 3         | 5         |          |
| Security          | 1         | 2         | 3         | 5         |          |
| Maintainability   | 2         | 4         | 4         | 5         |          |
| Testability       | 1         | 3         | 4         | 5         |          |
| Deployability     | 5         | 4         | 3         | 2         |          |
| Availability      | 2         | 2         | 3         | 5         |          |
| Modifiability     | 2         | 4         | 4         | 5         |          |
| **รวม**           | **18/40** | **25/40** | **27/40** | **36/40** |          |

### คำอธิบายการให้คะแนน (ตัวอย่าง)

* Performance: Week 6 ได้ 4 คะแนน เพราะมี Nginx ช่วยจัดการ request
* Scalability: Week 6 ได้ 5 คะแนน เพราะแยก Tier และใช้ PostgreSQL
* Security: Week 6 ได้ 5 คะแนน เพราะใช้ HTTPS และ Reverse Proxy
* Maintainability: Layer และ Tier ชัดเจน
* Testability: สามารถทดสอบ API แยกจาก UI ได้
* Deployability: Monolithic ง่ายที่สุด

---

## คำถามที่ 3: สถานการณ์การใช้งาน (10 คะแนน)

### สถานการณ์ A: Startup MVP

เลือก: ✅ Week 3 (Monolithic)

เหตุผล:

* ทีมเล็ก งบจำกัด ต้องการพัฒนาเร็ว

### สถานการณ์ B: E-commerce Platform

เลือก: ✅ Week 6 (N-Tier)

เหตุผล:

* ต้องรองรับผู้ใช้จำนวนมาก และระบบชำระเงิน

### สถานการณ์ C: Internal Company Tool

เลือก: ✅ Week 5 (Client-Server)

เหตุผล:

* ใช้งานภายใน ไม่ต้องซับซ้อนระดับ N-Tier

### สถานการณ์ D: Banking Application

เลือก: ✅ Week 6 (N-Tier)

เหตุผล:

* ต้องการ Security, Audit, Compliance สูง

---

## คำถามที่ 4: ประสบการณ์จากการทำ Lab (5 คะแนน)

### ก. ปัญหาที่พบ

| # | ปัญหา              | สาเหตุ           | วิธีแก้ไข              |
| - | ------------------ | ---------------- | ---------------------- |
| 1 | HTTPS เข้าไม่ได้   | SSL ไม่ trust    | ใช้ -k และ import cert |
| 2 | API connect ไม่ได้ | Nginx config ผิด | แก้ proxy_pass         |
| 3 | DB error           | ENV ผิด          | แก้ .env               |

### ข. เวลาที่ใช้

| ส่วนงาน    | คาด     | จริง    | หมายเหตุ |
| ---------- | ------- | ------- | -------- |
| PostgreSQL | 30 นาที | 45 นาที |          |
| Nginx      | 30 นาที | 1 ชม.   |          |
| SSL        | 30 นาที | 1 ชม.   |          |
| Testing    | 30 นาที | 30 นาที |          |
| **รวม**    | 2 ชม.   | ~3 ชม.  |          |

### ค. สิ่งที่ได้เรียนรู้

1. การทำ Reverse Proxy ด้วย Nginx
2. การใช้งาน HTTPS
3. การจัดการหลาย service
4. การ deploy แบบ production
5. การทดสอบ API

---

## คำถามที่ 5: Evolution Path (5 คะแนน)

* Monolithic → Layered: โค้ดเริ่มใหญ่ ดูแลยาก
* Layered → Client-Server: ต้องแยก UI/Backend
* Client-Server → N-Tier: ต้องการ Security และ Scalability
* N-Tier → Microservices: ระบบใหญ่มาก ทีมใหญ่

---

## คำถามที่ 6: บทเรียนสำคัญ (5 คะแนน)

### บทเรียนที่ 1

* หัวข้อ: Architecture มีผลต่อคุณภาพระบบ
* รายละเอียด: โครงสร้างที่ดีช่วยให้ดูแลง่าย
* การนำไปใช้: เลือก architecture ให้เหมาะกับงาน

### บทเรียนที่ 2

* หัวข้อ: Security สำคัญในระบบจริง
* รายละเอียด: HTTPS และ Reverse Proxy จำเป็น
* การนำไปใช้: ใช้ HTTPS เสมอใน production

### บทเรียนที่ 3

* หัวข้อ: การ deploy ต่างจากการพัฒนา
* รายละเอียด: Production ต้องคำนึงถึงหลาย service
* การนำไปใช้: วางแผน deployment ตั้งแต่ต้น

### ทักษะที่พัฒนา

| ทักษะ                 | ก่อน | หลัง |   |
| --------------------- | ---- | ---- | - |
| Linux                 | 2    | 4    |   |
| Database              | 2    | 4    |   |
| Nginx                 | 1    | 4    |   |
| Node.js               | 3    | 4    |   |
| Architecture Thinking | 2    | 5    |   |

---

## 📸 Screenshots

1. Services Status
![alt text](image.png)
2. HTTPS in Browser
![alt text](image-1.png)
3. API Response
![alt text](image-2.png)
4. Task Board UI
![alt text](image-3.png)
5. CRUD Operations
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)
---

## 🔗 Links

* GitHub Repository: https://github.com/Veerawat2005/week6-ntier
* VM IP Address: 192.168.56.104
* API Endpoint: [https://taskboard.local/api](https://taskboard.local/api)

---

✅ **Self-Check Before Submit:**

* [x] กรอกครบทุกข้อ
* [x] วิเคราะห์ตามความจริง
* [x] Screenshots ครบ

ENGSE207 - Software Architecture - Week 6
มหาวิทยาลัยเทคโนโลยีราชมงคลล้านนา
