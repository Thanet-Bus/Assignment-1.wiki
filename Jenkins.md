# การติดตั้ง Jenkins
ทำการดาวน์โหลดไฟล์ของ Jenkins มาติดตั้งตามระบบ จากตัวอย่างใช้ของ window (สามารถลงด้วย docker ได้) โดยอาจจะโหลดจากเว็บไซต์ https://www.jenkins.io/download/ หรือ jenkins/jenkins (docker.com)

เมื่อทำการดาวโหลดเสร็จ ก็ทำการติดตั้งโปรแกรม

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/setup.jpg)

ถ้าต้องการที่จะติดตั้งผ่าน Docker 

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/jankins.jpg)

ซึ่งจะมีอยู่ 2 เวอร์ชันให้เลือกติดตั้ง แนะนำให้เลือกเวอร์ชัน LTS

เมื่อเราทำการติดตั้งจนเสร็จจะเข้ามาหน้าหนึ่งของ Jenkins 

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/pass.jpg)

 ในกรณีของ Docker จะมีรหัสในส่วนนี้อยู่ ให้นำมาใส่ แต่ถ้าติดตั้งผ่านโปรแกรม ให้หาไฟล์ตามที่อยู่นั้นจะมีรหัสให้ และติดตั้ง
จนเสร็จ
![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/install.jpg) 

# เชื่อมต่อ Git

เมื่อเราทำการติดตั้ง Jenkins เสร็จแล้ว เราจะอยู่ที่หน้าหลัก ให้กดสร้าง New Item และเลือก Freestyle Project (ตั้งชื่อให้เรียบร้อยด้วย)

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/build.jpg)

จากนั้นก็เข้าไปยังโปรเจค (ถ้ายังไม่เข้า) แล้วทำการกดที่ configure เลื่อนลงมาที่ Source Code Management แล้วใส่ repository งานของเราลงไป

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/git.jpg)

# การรันโค้ดบน Jenkins
ในหน้า configure ของโปรเจคจะให้เราสามารถใส่คำสั่งในการรันโค้ดได้

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/code.jpg)

# การติดตั้ง Robot Framework และใช้งาน

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/robot1.jpg)

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/robot2.jpg)

![](https://github.com/Thanet-Bus/Assignment-1/blob/main/image_jenkins/code.jpg)

สำหรับลงคำสั่งรัน robotframwork