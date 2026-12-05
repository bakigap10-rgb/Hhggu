PANGYA HELPER (Android)  - อ่านหน้าจอ + แตะแทน  (ไม่ยุ่งกับไฟล์/หน่วยความจำเกม)

BUILD
 1. Android Studio -> Open โฟลเดอร์นี้ -> รอ Gradle sync
 2. Build > Build APK(s)  ได้ไฟล์ใน app/build/outputs/apk/debug/app-debug.apk
 3. ติดตั้งลง Xiaomi (อนุญาตติดตั้งจากแหล่งอื่น)

ตั้งค่าครั้งแรก
 - ถ้า Accessibility เปิดไม่ได้ (ขึ้น Restricted setting): ตั้งค่า > แอป > Pangya Helper > ⋮ > อนุญาตการตั้งค่าที่ถูกจำกัด
 - ตั้งค่า > แอป > Pangya Helper > ประหยัดแบตเตอรี่ = ไม่จำกัด  และล็อกแอปใน Recents
 - ตอนอนุญาตจับภาพ ให้เลือก "ทั้งหน้าจอ" (ไม่ใช่แอปเดียว)
 - ถ้าเกมตั้ง FLAG_SECURE ภาพจะเป็นสีดำ บอทจะอ่านไม่ได้

วิธีใช้
 เปิดแอป -> ปุ่ม 1 -> ปุ่ม 2 -> เปิดเกม -> รอถึงตาตี -> แตะปุ่ม BOT ให้เป็น ON
 บอทจะอ่านระยะถึงพิน + ระยะเต็มของไม้ -> คำนวณพลัง% -> แตะ ตี / ตั้งพลัง / impact
 ใช้ไม้ที่เกมเลือกให้ และเล็งตรงพิน (ตามที่เกมตั้ง "เล็ง ตรงพิน")

จูนค่า (Config.kt)
 LATENCY_MS      แตะพลังช้าไป(เลยจุด)->เพิ่ม  เร็วไป->ลด  (เริ่ม 90)
 DISTANCE_SCALE  ลูกสั้น/ไกลเกินสม่ำเสมอ -> ปรับ เช่น 1.03
 HEIGHT_YARD_PER_M  ชดเชยทางลาด (เริ่ม 0 = ปิด) ตีทดสอบแล้วจดค่า
 REST_X/MAX_X/HIT_X/HIT_Y  ถ้าแตะผิดตำแหน่ง: กดปุ่ม BOT ค้างเพื่อเซฟ frame.png
   (/Android/data/com.example.pangyahelper/files/) แล้วเทียบสัดส่วนใหม่

ข้อจำกัด v1: ยังไม่คิดลม/มุมเล็ง/สปิน/ความลาดของพื้น, ไม่เลือกไม้ให้

BUILD ผ่านเว็บ (GitHub Actions ฟรี)
 1. สมัคร/ล็อกอิน github.com -> New repository (ตั้งเป็น Private ก็ได้)
 2. แตกไฟล์ zip แล้วลากไฟล์และโฟลเดอร์ "ข้างใน" PangyaHelper ทั้งหมดไปวางในหน้า Upload files -> Commit
    (ต้องให้ app/ , settings.gradle.kts อยู่ที่รากของ repo)
 3. ถ้าโฟลเดอร์ .github ไม่ขึ้น: Add file > Create new file พิมพ์ชื่อ  .github/workflows/build.yml
    แล้ววางเนื้อหาจากไฟล์ build-apk.yml
 4. แท็บ Actions -> Build APK -> รอ 3-6 นาที -> ล่าง ๆ หัวข้อ Artifacts กด app-debug
 5. แตก zip ได้ app-debug.apk ส่งเข้ามือถือแล้วติดตั้ง
