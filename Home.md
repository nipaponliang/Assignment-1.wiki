Welcome to the Assignment-1 wiki!

![5.1.1](image_jenkins/5.1.1.png)

# 5. ศึกษาวิธีการติดตั้ง Jenkins และการตั้งค่า (Configuration) ในการที่จะทำให้ 

## (1) Jenkins สามารถ Pull code จาก GitHub ได้

### ดาวน์โหลด Jenkins version 2.263.4 สำหรับ window

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.1.png?raw=true)

### ติดตั้งลงในเครื่องคอมพิวเตอร์

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.2.png?raw=true)

### ตั้งค่า path ที่จะใช้เก็บ Jenkins

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.3.png?raw=true)

### เลือก Run service as LocalSystem

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.4.png?raw=true)

### คลิก ทดสอบพอร์ต

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.5.png?raw=true)

### เมื่อคลิกแล้วก็จะได้ตามรูป

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.6.png?raw=true)


![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.7.png?raw=true)

### คลิกเลือก Java jdk 11 (ในรูปเป็น Java jdk 14 ซึ่งไม่สามารถเปิดรันบนพอร์ต 8080 ของ Jenkins ได้)
### กดเลือก Next 

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.8.png?raw=true)


![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.9.png?raw=true)

### Install ลงเครื่อง 

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.10.png?raw=true)

### เลือก Finish
### เมื่อกดเลือก Finish ก็จะเปิดหน้า Jenkins ให้ใส่ key ขึ้นมาอัติโนมัติ coppy key จากในไฟล์ตาม path แล้ววางตรงช่องใส่ key

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.11.png?raw=true)

### จากนั้นก็จะขึ้นมาหน้าให้สมัคร Username password เมื่อสมัครแล้วก็จะมาที่หน้า Dashboard

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.12.png?raw=true)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.13.png?raw=true)

### click new item เพื่อสร้าง item

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.14.png?raw=true)

### กรอกชื่อโปรเจคให้สอดคล้องกับสิ่งที่จะทำ ในที่นี้คือ Pull code จากนั้นกดเลือก freestyle project

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.15.png?raw=true)

### กรอกที่อยู่ git ที่เราจะทำการ pull แล้วกด ok

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.16.png?raw=true)

### จากนั้น click build item เพื่อทำการ pull เมื่อทำการ pull สำเร็จจะขึ้นเป็นวงกลมสีฟ้า

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.17.png?raw=true)

### เพื่อตรวจสอบว่า pull สำเร็จจริง คลิกไปที่ Console Output จะเห็นว่าขึ้นว่า Success

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.1.18.png?raw=true)

## (2) Jenkins สามารถ Compile code ที่เขียนด้วยภาษาต่างๆ เช่น ภาษา Python ได้โดยอัตโนมัติ

### อันดับแรกสร้างโปรเจคในการ compile code ตั้งชื่อโปรเจคแล้วเลือก pipeline

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.2.1.png?raw=true)

### ทดสอบการ compile โดยการใส่ Code ลงไป ในกรณีของ Python ก็ให้ใช้ภาษา python เช่น print(‘Hello’)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.2.2.png?raw=true)

### จะเห็นว่าเมื่อ Build item ก็จะมีปุ่มวงกลมสีฟ้าขึ้นแปลว่า สำเร็จ

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.2.3.png?raw=true)

### กดดูผลลัพธ์ที่ Console Output จะเห็นว่าขึ้นว่า Success

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.2.4.png?raw=true)

### ถ้าอยากจะให้ run แบบอัติโนมัติก็ใส่ในช่องนี้เลือกตามที่ต้องการ ซึ่งในตัวอย่างจะใส่ * ไปห้าตัว หมายความว่าให้ run เองทุกๆ 5 วินาที

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.2.5.png?raw=true)


## (3) Jenkins สามารถทำงานร่วมกับ Robotframework เพื่อทำการทดสอบระดับ UAT บน Web application ได้

### อันดับแรกตั้งชื่อ item ก่อน แล้วเลือก freestyle project

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.1.png?raw=true)

### จากนั้นใส่ URL git ที่อยู่ของ .robot ที่เราเก็บไว้ลงไป

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.2.png?raw=true)

### ให้ robot ทดสอบอัติโนมัติทุกๆ  1 นาที

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.3.png?raw=true)

### ไปที่ Manage Jenkinns แล้วเลือก Manage Plugin เพื่อเลือก robot framework plugin จากนั้นกดติดตั้ง

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.4.png?raw=true)


![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.5.png?raw=true)


![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.6.png?raw=true)


![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.7.png?raw=true)

### เพราะว่า run บน window เลยเลือก Execute Window จากนั้น ใช้คำสั่ง robot * เพื่อรันไฟล์ทุกไฟล์ แล้วกรอก Post-build Actions ตามรูปด้านล่างเพื่อให้แสดงผลลัพธ์ จากนั้นกด Build now จะเห็นผลลัพธ์ของ robot result

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.8.png?raw=true)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.9.png?raw=true)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.10.png?raw=true)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.3.11.png?raw=true)


## (4) การติดตั้งและตั้งต่า Robot framework plugin ให้สามารถดูผลลัพธ์การทดสอบของ Robot framework ได้

### เมื่อติดตั้ง robot framework plugin เรียบร้อยแล้วก็ทำตามข้อ 3 ข้างต้น จากนั้นกดดู Console Output ก็จะเจอผลลัพธ์ของไฟล์ที่เรารัน

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.4.1.png?raw=true)

![alt text](https://github.com/nipaponliang/Assignment-1/blob/main/image_jenkins/5.4.2.png?raw=true)

