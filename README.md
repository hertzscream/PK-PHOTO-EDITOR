# PK PHOTO EDITOR

Official Android APK and website. รุ่น0.8.0/versionCode17 สำหรับ Android14ขึ้นไป ลงนามด้วยdebug certificateเดิมสำหรับทดสอบ อัปเดตทับได้โดยไม่ถอนแอป

- Website: https://hertzscream.github.io/PK-PHOTO-EDITOR/
- Latest APK: https://github.com/hertzscream/PK-PHOTO-EDITOR/releases/latest/download/PK-PHOTO-EDITOR.apk
- ผู้พัฒนา prasert sungthonglang

รุ่นนี้เน้นแอปเบาและแต่งภาพด้วยมือ ถอดเครื่องมือAuto Pro/AI รวมโมเดลและONNX Runtimeออก คงโปรเจกต์ โทน ถังขยะ และความเข้ากันได้กับสูตรเก่า ภาพสาธิตเป็นเพียงไฟล์ภาพ ไม่ใช้โมเดลสร้างภาพขณะทำงาน

แชร์ภาพเดียวหรือหลายภาพจากแกลเลอรีมาที่แอปเพื่อสร้างโปรเจกต์ชื่อวันที่–เวลาอัตโนมัติ เลือกบันทึกสำเนาหรือบันทึกทับไฟล์ต้นทางได้ มีการยืนยันและขอสิทธิ์Androidก่อนแทนที่ [วิธีใช้และขอบเขตคุณภาพ](SAVE_AND_SHARE.md)

บันทึกทับเฉพาะภาพนิ่งJPEG/PNG/WebPที่มีสิทธิ์เขียน ขนาดเดิม JPEG100 PNG/WebPไม่สูญเสียจากการบีบอัด เก็บEXIF/XMPและGPSที่ระบบอ่านให้ได้ ไม่รองรับการแก้RAW/HDR/Wide gamut/PNG16-bitโดยคงคุณภาพเดิม จึงให้บันทึกสำเนาแทน JPEGที่แต่งยังต้องเข้ารหัสใหม่ ไม่มีการรับประกันเหมือนต้นฉบับทุกบิต

อัปเดตจากหน้าโปรเจกต์ → อัปเดต → ตรวจสอบเวอร์ชันใหม่ → ดาวน์โหลด → ยืนยันผ่านAndroid หากแหล่งเดิมถูกเปลี่ยน ให้คืนค่าแหล่งอัปเดตทางการในเมนูขั้นสูง

Repositoryนี้เก็บเว็บไซต์และเอกสาร Android sourceส่งมอบให้เจ้าของแยก ไม่รวมรูปส่วนตัว SDK หรือ signing keys

การเผยแพร่: เพิ่มversionCode ใช้คีย์เดิม ทดสอบก่อนเผยแพร่ tagvX.Y.Z และแนบ PK-PHOTO-EDITOR.apk, update.json, SHA256SUMS.txt เป็นlatest releaseปกติ จึงตรวจพบผ่านแอปรุ่นเดิมได้ QRบนเว็บชี้latest APKอัตโนมัติ
