## User Flow
- ขั้นตอนที่ 1. ไปหน้าเลือกประเภทการลา
- ขั้นตอนที่ 2. กรอกฟอร์มการลาป่วย
- ขั้นตอนที่ 3. ส่งฟอร์มการลา
- ขั้นตอนที่ 4. แสดงการส่งใบลาสำเร็จ
- ขั้นตอนที่ 5. หลังจากการส่งใบลาแล้วจะกลับสู่หน้าสถานะการลา
***
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/workflow/Flow%20-%20%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A5%E0%B8%B2%E0%B8%9B%E0%B9%88%E0%B8%A7%E0%B8%A2.png)
### Pros / Cons for use MySQL
#### Pros
- MySQL เป็น relational database ทำให้สามารถใช้ operation ในการ join ตารางของข้อมูลได้
- MySQL สามารถใช้ foreign key ในการเรียกข้อมูลได้
- MySQL สามารถจัดการข้อมูลได้ง่ายเพราะข้อมูลมีการจัดเป็นโครงสร้างเรียบร้อยแล้ว
#### Cons
- MySQL เป็น relational database ซึ่งมีการจัดการข้อมูลแบบเป็นโครงสร้างทำให้ยากต่อการขยายสเกลงานในอนาคต
- ถ้ามีการใช้ stored procedure เป็นจำนวนมากก็จะกินทรัพยากรเพิ่มขึ้นตามไปด้วยอาจทำให้การดึงข้อมูลล่าช้า
## Detailed Actions
- **Action:** กำลังไปหน้าเข้าสู่ระบบ
  - **Descriptive View**
    - `Input`: -
    - `Output`: ฟอร์มกรอกข้อมูลสำหรับการเข้าสู่ระบบการใช้งาน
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
|Post login authorize|`POST /api/auth/login`|Auth Service|-|-|
|Get User Information|`GET /api/user/:userid`|User Service|user id|ข้อมูลผู้ใช้งาน|
***
- **Action:** กำลังไปหน้าแบบฟอร์มการลาป่วย
  - **Descriptive View**
    - `Input`: ผู้ใช้ต้องทำการเข้าสู่ระบบแล้ว
    - `Output`: ฟอร์มกรอกข้อมูลสำหรับการลาป่วย
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Get Leave|`GET /leave`|-|-|-|
|Get User Information|`GET /api/user/:userid`|User Service|user id|ข้อมูลผู้ใช้งาน|
|Get Subjects Information|`GET /api/subject/user/:userid`|Subjects Service|user id|ข้อมูลรายวิชา|
***
- **Action:** ส่งข้อมูล
  - **Descriptive View**
    - `Input`: ข้อมูลส่วนตัว, รายละเอียดการลา, จำนวนวันที่ลา, ลาตั้งแต่วันไหนถึงวันไหน
    - `Output`: หน้าแสดงสถานะการลา
  - **Technical View**

| Event | Endpoint URL | Service | Request | Response |
|---|---|---|---|---|
|Post Sending|`POST /api/leave/sick/send`|Leave Service|user id|Success/Fail Message|
|Get Leave Status|`GET /leave/user/:userid/status`|Leave Service|user id|ข้อมูลสถานะการลา|
***
## Prototypes
#### 1.หน้าแรก
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%81%E0%B8%A3%E0%B8%81.jpg)
#### 2.เข้าสู่ระบบ
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%80%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%AA%E0%B8%B9%E0%B9%88%E0%B8%A3%E0%B8%B0%E0%B8%9A%E0%B8%9A.jpg)
#### 3.หน้าเลือกประเภทการลา
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B9%80%E0%B8%A5%E0%B8%B7%E0%B8%AD%E0%B8%81%E0%B8%9B%E0%B8%A3%E0%B8%B0%E0%B9%80%E0%B8%A0%E0%B8%97%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A5%E0%B8%B2.jpg)
#### 4.หน้ากรอกรายละเอียดการลา
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%A3%E0%B8%B2%E0%B8%A2%E0%B8%A5%E0%B8%B0%E0%B9%80%E0%B8%AD%E0%B8%B5%E0%B8%A2%E0%B8%94%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A5%E0%B8%B2.jpg)
#### 5.หน้าสถานะการลา
![](https://github.com/chinnatan/SOA2019_Group3/blob/master/markdown-here/screen/%E0%B8%AB%E0%B8%99%E0%B9%89%E0%B8%B2%E0%B8%AA%E0%B8%96%E0%B8%B2%E0%B8%99%E0%B8%B0%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A5%E0%B8%B2.jpg)
