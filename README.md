# 🏥 PetClinic - Angular 21 Web UI

เว็บแอปพลิเคชันระบบบริหารจัดการคลินิกสัตว์เลี้ยงครบวงจร พัฒนาด้วย **Angular 21**, **TypeScript**, **SCSS**, **Angular Material**, และ **Bootstrap 5** ออกแบบตามหลัก **Angular Architecture** พร้อมระบบสิทธิ์ผู้ใช้ (Role-based Guards), การจัดการนัดหมาย, เวชระเบียน, ใบเสร็จ และร้านค้าออนไลน์สำหรับสัตว์เลี้ยง

## ✨ ฟีเจอร์หลัก (Key Features)

- **ระบบยืนยันตัวตนและสิทธิ์การใช้งาน (Auth & Role Guards):** รองรับ Login, Register, Profile และการจำกัดสิทธิ์เข้าถึงหน้าต่างๆ ด้วย `auth.guard` และ `role.guard`
- **แดชบอร์ดและการค้นหาด่วน (Dashboard & Quick Search):** ภาพรวมข้อมูลคลินิกพร้อมระบบค้นหาสัตว์เลี้ยงอย่างรวดเร็ว (`PetQuickSearchComponent`)
- **ระบบนัดหมายและปฏิทิน (Appointments & Calendar):** จัดการคิวนัดหมาย ปฏิทินนัดตรวจ และหน้านัดหมายของฉัน (`my-appointments`)
- **เวชระเบียนและการตรวจรักษา (Medical Records & Treatment):** บันทึกประวัติการรักษา ดูประวัติการรักษาของสัตว์เลี้ยง (`my-treatment-history`) และจัดการข้อมูลสัตวแพทย์/เจ้าของ/สัตว์เลี้ยง
- **ระบบรับฝากเลี้ยง (Boarding):** จองห้องฝากเลี้ยงผ่าน Dialog (`BoardingBookingDialog`) และติดตามสถานะ
- **ร้านค้าสัตว์เลี้ยงและใบเสร็จ (Shop, Cart, Checkout & Bills):** ระบบเลือกซื้อสินค้า ตะกร้าสินค้า (`CartService`) ชำระเงิน ประวัติคำสั่งซื้อ ใบเสร็จ และรายงานสรุปผล (`reports`)
- **เชื่อมต่อ RESTful API:** ใช้งาน `HttpClient` และ `RxJS` ใน `ClinicApiService` เพื่อดึงข้อมูลสายพันธุ์สุนัขจาก Public Dog API มาช่วยแนะนำในฟอร์ม

## 🛠️ เทคโนโลยีที่ใช้ (Tech Stack)

- **Framework:** Angular 21 (`@angular/core ^21.2`, Standalone Architecture & Signals)
- **Language:** TypeScript 5.9
- **UI Libraries:** Angular Material 21, Bootstrap 5.3, SCSS
- **Reactive & HTTP:** RxJS 7.8, Angular `HttpClient`

## 📁 โครงสร้างโปรเจกต์ (Project Structure)

```text
src/app/
├── components/shared/    # คอมโพเนนต์ใช้ซ้ำ (ConfirmDialog ฯลฯ)
├── data/                 # ชุดข้อมูลตั้งต้นและ Storage helper
├── guards/               # auth.guard.ts, role.guard.ts
├── models/               # TypeScript Interfaces (Pet, Owner, Vet, Appointment, MedicalRecord ฯลฯ)
├── services/             # AuthService, CartService, ClinicApiService, PetSearchService, ToastService
├── pages/                # 22 หน้าฟังก์ชัน (dashboard, appointments, calendar, boarding, medical-records,
│                         # treatment, pets, owners, vets, shop, cart, checkout, orders, bills, reports ฯลฯ)
├── app.routes.ts         # การกำหนดเส้นทาง (Routing)
└── app.config.ts         # การตั้งค่าแอปพลิเคชัน
```

## 🚀 วิธีติดตั้งและรันโปรเจกต์ (Getting Started)

1. **โคลนโปรเจกต์**
   ```bash
   git clone https://github.com/First2666/Anglar-UI.git
   cd Anglar-UI
   ```
2. **ติดตั้ง Dependencies**
   ```bash
   npm install
   ```
3. **รัน Development Server**
   ```bash
   npm start
   ```
   เปิดเบราว์เซอร์ไปที่ `http://localhost:4200/`

## 👤 ผู้พัฒนา (Author)
- **Supharoek Totanakan** — [GitHub: @First2666](https://github.com/First2666)