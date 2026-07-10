# KSUHOS
ระบบบริหารจัดการโรงพยาบาล สาขาวิชาเทคโนโลยีสารสนเทศทางการแพทย์ มหาวิทยาลัยกาฬสินธุ์

```markdown
# 🚀 คู่มือการติดตั้งและใช้งาน ksuhos ด้วย Docker Compose

คู่มือนี้จะช่วยให้คุณสามารถ Clone ซอร์สโค้ดจาก Git Repository และเริ่มระบบพัฒนาโปรแกรม (Development Environment) ที่ประกอบไปด้วย **PHP 8.2 (Apache)**, **MySQL 8.0**, และ **phpMyAdmin** บนเครื่องคอมพิวเตอร์ของคุณได้อย่างรวดเร็ว โดยเฉพาะการปรับแต่งให้เหมาะสมสำหรับผู้ใช้ **MacBook Apple Silicon (M1/M2/M3/M4/M5)**

---

## 🛠️ สิ่งที่ต้องเตรียมก่อนเริ่มใช้งาน (Prerequisites)

ก่อนเริ่มดำเนินการ กรุณาตรวจสอบและติดตั้งโปรแกรมเหล่านี้ในเครื่องของคุณให้เรียบร้อย:
1. **Git**: สำหรับใช้ Clone ซอร์สโค้ด ([ดาวน์โหลด Git](https://git-scm.com/))
2. **Docker Desktop**: เวอร์ชัน 4.81.0 หรือใหม่กว่า ([ดาวน์โหลด Docker](https://www.docker.com/products/docker-desktop/))
3. **VS Code** (แนะนำ): พร้อมติดตั้ง [Shell Command `code .`](https://code.visualstudio.com/docs/setup/mac) เพื่อความสะดวกในการเปิดโปรเจกต์

---

## 🚀 ขั้นตอนการติดตั้งและเริ่มใช้งาน

### 1. Clone Git Repository
เปิด Terminal บนเครื่อง Mac ของคุณ แล้วรันคำสั่งด้านล่างนี้เพื่อดาวน์โหลดโปรเจกต์ลงมายังเครื่อง:

```bash
# Clone ไปยังโฟลเดอร์ชื่อ ksuhos
git clone [https://github.com/csitksu/ksuhos.git](https://github.com/csitksu/ksuhos.git)

# ย้ายเข้าไปยังโฟลเดอร์โปรเจกต์
cd ksuhos
