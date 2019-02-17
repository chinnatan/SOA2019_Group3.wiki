## User Flow
- ขั้นตอนที่ 1. เข้าสู่ระบบ
- ขั้นตอนที่ 2. ไปหน้าเลือกประเภทการลา
- ขั้นตอนที่ 3. ไปหน้าข้อมูลส่วนตัว
***
### รายละเอียดการทำงาน
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/workflow/Flow%20-%20%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5%E0%B8%AA%E0%B9%88%E0%B8%A7%E0%B8%99%E0%B8%95%E0%B8%B1%E0%B8%A7.png)
### ข้อดี / ข้อเสีย สำหรับการใช้ MySQL
#### ข้อดี
- MySQL เป็น relational database ทำให้สามารถใช้ operation ในการ join ตารางของข้อมูลได้
- MySQL สามารถใช้ foreign key ในการเรียกข้อมูลได้
- MySQL สามารถจัดการข้อมูลได้ง่ายเพราะข้อมูลมีการจัดเป็นโครงสร้างเรียบร้อยแล้ว
#### ข้อเสีย
- MySQL เป็น relational database ซึ่งมีการจัดการข้อมูลแบบเป็นโครงสร้างทำให้ยากต่อการขยายสเกลงานในอนาคต
- ถ้ามีการใช้ stored procedure เป็นจำนวนมากก็จะกินทรัพยากรเพิ่มขึ้นตามไปด้วยอาจทำให้การดึงข้อมูลล่าช้า
***
## Detailed Actions
- **Action:** กำลังไปหน้าเข้าสู่ระบบ
  - **Descriptive View**
    - `Input`: -
    - `Output`: ฟอร์มกรอกข้อมูลสำหรับการเข้าสู่ระบบ
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Get login form|`GET /login`|-|-|-|
***
- **Action:** เข้าสู่ระบบ
  - **Descriptive View**
    - `Input`: ชื่อผู้ใช้และรหัสผ่าน
    - `Output`: ไปหน้าเลือกประเภทการลา
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Post login authorize|`POST /auth/login`|User Service|-|-|
|Get User Information|`GET /user/<user-id>`|User Service|user id|ข้อมูลผู้ใช้งาน|
***
- **Action:** ดึงข้อมูลส่วนตัวของผู้ใช้
  - **Descriptive View**
    - `Input`: ชื่อผู้ใช้
    - `Output`: แสดง ข้อมูลส่วนตัวของผู้ใช้
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Post login authorize|`POST /++++auth/++++login`|User Service|-|-|
|Get User Information|`GET /+++user/++++<user-id>`|User Service|user id|ข้อมูลผู้ใช้งาน|
***
- **Action:** ดึงข้อมูลประวัติการลาของผู้ใช้
  - **Descriptive View**
    - `Input`: ชื่อผู้ใช้
    - `Output`: แสดง ประวัติการลาของผู้ใช้
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Post login authorize|`POST /++++auth/++++login`|User Service|-|-|
|Get User Information|`GET /+++++user/+3+++<user-id>`|User Service|user id|ข้อมูลผู้ใช้งาน|
***
### รายละเอียดหน้าจอ
#### 1.หน้าแรก
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%81%E0%B8%A3%E0%B8%81.jpg)
#### 2.เข้าสู่ระบบ
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%80%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%AA%E0%B8%B9%E0%B9%88%E0%B8%A3%E0%B8%B0%E0%B8%9A%E0%B8%9A.jpg)
#### 3.หน้าเลือกประเภทการลา
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%80%E0%B8%A5%E0%B8%B7%E0%B8%AD%E0%B8%81%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B9%80%E0%B8%A0%E0%B8%97%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A5%E0%B8%B2.jpg)
#### 4.หน้าข้อมูลส่วนตัว / จำนวนครั้งการลา
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5%E0%B8%AA%E0%B9%88%E0%B8%A7%E0%B8%99%E0%B8%95%E0%B8%B1%E0%B8%A7.jpg)