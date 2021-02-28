# ขั้นตอนการติดตั้ง Jenkins
# ทดสอบการ Pull Code จาก Github
# ทดสอบการรัน Python
# ทดสอบการทำ Automate Test (Robotframework)

***

# ขั้นตอนการติดตั้ง Jenkins
1. ไปที่เว็บไซต์ https://www.jenkins.io/download/ และทำการ download
2. ทำการติดตั้ง กด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%871.PNG?raw=true)

3. กด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%872.PNG?raw=true)

4. เลือก Run service as LocalSystem แล้ว กด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%873.PNG?raw=true)

5. กด Test Port และกด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%874.PNG?raw=true)

6. เลือก java Version 11 แล้วกด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%875.PNG?raw=true)

7. กด Next

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%876.PNG?raw=true)

8. กด Install

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%877.PNG?raw=true)

9. รอ jenkins ติดตั้งและกด finish

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%878.PNG?raw=true)
![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/%E0%B8%95%E0%B8%B4%E0%B8%94%E0%B8%95%E0%B8%B1%E0%B9%89%E0%B8%879.PNG?raw=true)

10. เข้าสู่หน้าเว็บ jenkins

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/Jenkins.PNG?raw=true)

# ทดสอบการ Pull Code จาก Github
1. ทำการ download plugin "Github pull request builder"

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/pull1.PNG?raw=true)

2. ทำการตั้งชื่อ project แล้วเลือก Freestyle Project

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/pull_dl.PNG?raw=true)

3. ตั้งค่า Job ใน Jenkins โดยใน General ให้เลือก Github project และใส่ link repository ของตนเอง
4. ใน Source Code Management เลือก Git แล้วกรอก url Github

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/pull_set.png?raw=true)

5. Build trigger ให้เลือก Github pull request builder
6. จากนั้นจะสามารถ pull code จาก Github ได้โดยการ build และได้ผลลัพธ์ ดังรูป

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/pull_output.png?raw=true)

# ทดสอบการรัน Python
1. สร้าง new item และเลือก Pipeline กด OK 
2. ทำการเลือก Pipeline แล้วทำการเขียน code เพื่อแสดงตัวอย่างการรัน

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/python_set.png?raw=true)

3. ทำการ Build Now แล้วดูผลลัพธ์

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/python_output.png?raw=true)

# ทดสอบการทำ Automate Test (Robotframework)
1. ทำการdownload plugin "Robotframework"

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/robot1.PNG?raw=true)

2. ทำการ new item แล้วตั้งชื่อ และเลือก Freestyle Project แล้วกด OK
3. ไปที่ Source Code Management แล้วกรอก url github
4. เลือกเมนู Build -> Add build step -> Execute Windows batch command แล้วพิมพ์คำสั่ง $ cd robotframework และ $ robot test.robot จากนั้นกด save

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/robot_set.png?raw=true)

5. ทำการกด Build และดูผลลัพธ์

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/robot_Output.PNG?raw=true)

6. ใน Workspace จะเห็นได้ว่ามีไฟล์ต่าง ๆ จาก Github และไฟล์ผลลัพธ์จากการรัน test.robot

![](https://github.com/Kornkanok2000/Assignment-1/blob/main/image_jenkins/robot_Doc.PNG?raw=true)















