# Chapter 6 Homework: Pose Detection with MoveNet

**ชื่อ-นามสกุล:**  นันทวัฒน์ ประชุมชน
**รหัสนักศึกษา:** 6714952006

## โมเดล AI ที่ใช้
MoveNet (SinglePose Lightning) ผ่านไลบรารี @tensorflow-models/pose-detection
https://github.com/tensorflow/tfjs-models/tree/master/pose-detection

## รายละเอียดการทำงาน
เว็บแอปเปิดกล้องเว็บแคมของผู้ใช้ แล้วใช้โมเดล MoveNet ที่รันในเบราว์เซอร์
ตรวจจับจุดข้อต่อ 17 จุดของร่างกาย วาดเป็นโครงกระดูกทับบนภาพวิดีโอแบบเรียลไทม์
และมีฟีเจอร์เพิ่มเติมคือตรวจว่าผู้ใช้ยกมือซ้าย มือขวา หรือทั้งสองข้างหรือไม่
(เทียบตำแหน่งข้อมือกับไหล่)


ขั้นตอน: โหลดโมเดล -> เปิดกล้อง -> estimatePoses() ทุกเฟรม -> วาดโครงกระดูก -> เช็กการยกมือ

## วิธีติดตั้งและรัน
1. สร้างและเปิดใช้ venv (ถ้ามี): python -m venv .venv
2. ติดตั้ง requirements: pip install -r requirements.txt
3. รันเซิร์ฟเวอร์: python -m http.server 8001
4. เปิดเบราว์เซอร์ไปที่ http://localhost:8001/ แล้วกด Start Camera และอนุญาตการใช้กล้อง

## ภาพผลการทำงาน

<img width="1919" height="1079" alt="Screenshot 2026-12-18 124500" src="https://github.com/user-attachments/assets/d8c0247c-2d8d-437f-b3c6-599bd320b33b" />


## ข้อจำกัด
โมเดลรุ่น Lightning เน้นความเร็ว ตรวจจับได้ครั้งละ 1 คน และความแม่นยำลดลงเมื่อแสงน้อย
หรือบางส่วนของร่างกายอยู่นอกเฟรม
