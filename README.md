# 🏋️ Fitness Management System (MS Access)

![Database Status](https://img.shields.io/badge/Database-MS--Access-blue)
![Role](https://img.shields.io/badge/Developer-Senior--Developer-orange)

ระบบจัดการข้อมูลสมาชิกและคลาสออกกำลังกายที่พัฒนาด้วย **Microsoft Access** ออกแบบมาเพื่อช่วยในการบริหารจัดการฟิตเนสให้เป็นระบบ ครอบคลุมตั้งแต่การลงทะเบียนสมาชิกไปจนถึงการติดตามการเข้าใช้งานจริง

---

## 🌟 Key Features

- **Member Management:** บันทึกและจัดการข้อมูลสมาชิก พร้อมระบบคัดกรองประเภทสมาชิก (VIP, Gold, Silver, etc.)
- **Attendance Tracking:** ระบบ Check-in/Check-out เพื่อบันทึกเวลาการเข้าใช้งานรายวัน
- **Class Scheduling:** จัดการคลาสเรียน (Yoga, Cardio, Spin) พร้อมเชื่อมโยงข้อมูลกับเทรนเนอร์ที่ดูแล
- **Trainer Management:** เก็บฐานข้อมูลเทรนเนอร์แยกตามความเชี่ยวชาญ (Specialty)
- **Automatic Expiry Calculation:** คำนวณวันหมดอายุสมาชิกอัตโนมัติตามระยะเวลาแพ็กเกจ

---

## 🗄️ Database Schema & Logic

โปรเจคนี้ออกแบบมาด้วยหลักการ **Relational Database** เพื่อลดความซ้ำซ้อนของข้อมูล (Data Redundancy):

- **Tbl_Members:** ตารางหลักเก็บข้อมูลลูกค้า
- **Tbl_MembershipType:** กำหนดราคา (Price) และระยะเวลา (Duration In Months) ของแต่ละแพ็กเกจ
- **Tbl_Attendance:** เก็บ Transaction การเข้าใช้งาน (Log)
- **Tbl_Trainers & Tbl_Classes:** ระบบจัดการบุคลากรและตารางสอน
- **Tbl_MemberClasses:** ตาราง Junction สำหรับจัดการความสัมพันธ์แบบ Many-to-Many ระหว่างสมาชิกและคลาส

---

## 🚀 Get Started

### Prerequisites

- Microsoft Access 2016 หรือเวอร์ชันที่ใหม่กว่า
- Windows OS (แนะนำ)

### How to use

1.  `Clone` หรือ `Download` ไฟล์ `FitNess.accdb` ไปยังเครื่องของคุณ
2.  เปิดไฟล์ด้วย Microsoft Access
3.  หากมีแถบแจ้งเตือนด้านบน ให้คลิก **"Enable Content"** เพื่อให้ Macro และ Logic ทำงานได้สมบูรณ์
4.  เริ่มต้นใช้งานผ่าน **Forms** ที่หน้าเมนูหลัก

---

## ✍️ ผู้พัฒนา

- [@Clumsyz1](https://github.com/Clumsyz1)

หากพบปัญหาหรือข้อเสนอแนะ สามารถเปิด Issue หรือ Pull Request ได้เลย 🙌

