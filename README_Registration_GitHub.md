# Flowly Dorm Registration — Google Apps Script + GitHub Pages

`registration.html` เวอร์ชันนี้ใช้ไฟล์เดียวกันได้ทั้ง Google Apps Script และ GitHub Pages

## Google Apps Script

วาง `registration.html` ไว้ในโปรเจกต์เดียวกับ `code.gs` แล้ว Deploy Web App ตามปกติ หน้าโดยตรงคือ:

`WEB_APP_URL?app=registration`

## GitHub Pages

อัปโหลด `registration.html` ไว้ข้าง `index.html` ของ Repository แล้วเปิด:

`https://USERNAME.github.io/REPOSITORY/registration.html`

หน้า GitHub จะค้นหา Google Apps Script Web App URL จาก `index.html` อัตโนมัติ หากหาไม่พบจะแสดงช่องให้ใส่ URL ที่ลงท้ายด้วย `/exec` เพียงครั้งแรกและบันทึกไว้ใน Browser

สามารถระบุ Web App URL ผ่านลิงก์ได้โดยตรง:

`registration.html?webapp=https%3A%2F%2Fscript.google.com%2Fmacros%2Fs%2FDEPLOYMENT_ID%2Fexec`

## ไฟล์ที่ต้องอัปเดต

- Google Apps Script: `registration.html` และ `javascript.html`
- GitHub Pages: `registration.html`

`code.gs` เดิมต้องมี `doGet()` สำหรับ `?app=registration` และ `.setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)` ซึ่ง Flowly Dorm รุ่นนี้มีอยู่แล้ว

## ยานพาหนะหลายคันและค่าจอดรถยนต์

หน้า `registration.html` รองรับการเลือก **ไม่มี / มี** รถจักรยานยนต์และรถยนต์ โดยค่าเริ่มต้นเป็น **ไม่มี** ทั้งสองประเภท

เมื่อเลือก **มี** ระบบจะแสดงจำนวนคันและสร้างช่องทะเบียนตามจำนวนรถที่เลือกโดยอัตโนมัติ

- รถจักรยานยนต์: ระบุจำนวนคันและทะเบียนทุกคัน
- รถยนต์: ระบุจำนวนคันและทะเบียนทุกคัน
- รถยนต์คิดค่าจอด **400 บาท/คัน/เดือน**
- ระบบคำนวณค่าจอดรถยนต์รวมอัตโนมัติ
- เมื่อเจ้าของหออนุมัติรถของผู้เช่าหรือผู้พักร่วม ระบบปรับค่าจอดรถของห้องตามจำนวนรถยนต์ที่อนุมัติ
- ข้อมูลเดิมที่มีรถเพียง 1 คันยังรองรับได้

ชีต `TenantRegistrations` เพิ่มคอลัมน์ `MotorcycleCount`, `CarCount`, `CarParkingRate` และ `CarParkingFee` โดยระบบสามารถเพิ่มคอลัมน์ที่ขาดให้ชีตเดิมอัตโนมัติเมื่อมีการใช้งานหน้า Registration
