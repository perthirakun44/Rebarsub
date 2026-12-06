# แปลงเหล็กทดแทน (Android)

แอปคำนวณการเปลี่ยนขนาด/ชั้นคุณภาพเหล็กเสริม เสา คาน พื้น (Flat slab, Post-tension, พื้นรูปทรงอิสระ)
และออกใบขออนุมัติพร้อมรูปหน้าตัดก่อน/หลังเปลี่ยน — ห่อด้วย Capacitor เป็นไฟล์ APK

- App ID: `com.perthirakun.rebarsub` (แก้ได้ใน `capacitor.config.json` ก่อนสร้างครั้งแรก)
- ตัวแอปทั้งหมดอยู่ใน `www/index.html` ไฟล์เดียว ทำงานออฟไลน์ได้ (ถ้าไม่มีเน็ต ฟอนต์จะใช้ฟอนต์ไทยของเครื่องแทน)
- ข้อมูลที่กรอกและรายการขออนุมัติเก็บไว้ในเครื่อง

## วิธีที่ 1 — ให้ GitHub สร้าง APK ให้ (ไม่ต้องลง Android Studio)

1. สร้าง repository ใหม่บน GitHub แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวมโฟลเดอร์ `.github`)
2. เปิดแท็บ **Actions** → workflow **Build APK** จะรันเองเมื่อ push เข้า `main` (หรือกด **Run workflow**)
3. รันเสร็จ (~5–8 นาที) เปิดงานที่รัน → ส่วน **Artifacts** → ดาวน์โหลด `rebar-substitution-apk`
4. แตก zip ได้ `app-debug.apk` → ส่งเข้ามือถือ/แท็บเล็ต → อนุญาต “ติดตั้งแอปจากแหล่งที่ไม่รู้จัก” → ติดตั้ง

## วิธีที่ 2 — สร้างเองบนคอมพิวเตอร์

ต้องมี Node.js 22+, JDK 21 และ Android Studio (Android SDK)

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
npx cap open android      # Android Studio → Build → Build APK(s)
# หรือสั่งตรง:  cd android && ./gradlew assembleDebug
```

ไฟล์ที่ได้: `android/app/build/outputs/apk/debug/app-debug.apk`

## อัปเดตแอป

แก้/แทนที่ `www/index.html` แล้ว push ใหม่ (วิธีที่ 1) หรือรัน `npm run apk` (วิธีที่ 2)
ถ้าจะติดตั้งทับของเดิม ให้เพิ่ม `versionCode` ใน `android/app/build.gradle` เมื่อสร้างเอง

## ใบขออนุมัติในแอป

กด **ส่ง/แชร์ใบขออนุมัติ** → เลือก Chrome เพื่อเปิด แล้วกด “พิมพ์ / บันทึกเป็น PDF”
หรือแชร์ไฟล์ไป LINE / Google Drive / อีเมลได้โดยตรง

## หมายเหตุ

- APK แบบ debug ใช้ติดตั้งในทีมได้ทันที ถ้าจะลง Google Play ต้องสร้าง release APK/AAB พร้อม keystore
- ผลคำนวณเป็นเครื่องมือช่วยงานหน้างาน การเปลี่ยนเหล็กต้องได้รับความเห็นชอบจากวิศวกรผู้ออกแบบ
