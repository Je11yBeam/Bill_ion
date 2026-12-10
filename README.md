<p align="center"><img src="icon.svg" width="120" alt="Bill-ion logo"></p>

# Bill-ion

เกมบันทึกรายรับรายจ่ายในเบราว์เซอร์ ยิ่งจดเงินสม่ำเสมอ ยิ่งเลเวลอัป!

## ฟีเจอร์

- ✍️ **บันทึกรายรับ/รายจ่าย** แยกหมวด พร้อมโน้ตและวันที่ ได้ XP ทุกครั้งที่จด
- 🧾 **อ่านค่าจากสลิปโอนเงิน** (OCR ภาษาไทยในเบราว์เซอร์ด้วย Tesseract.js) กรอกยอดเงิน วันที่ และชื่อผู้รับให้อัตโนมัติ: เลือกรูป ลากมาวาง หรือกด Ctrl+V
- 🥚 **สัตว์เลี้ยงออมเงิน** ที่วิวัฒนาการตามเลเวล จากไข่จนเป็นยูนิคอร์นพันล้าน 🦄
- 🛡️ **โล่งบประมาณ:** ตั้งงบรายเดือน ถ้าจบเดือนโดยไม่ใช้เกินงบได้โบนัสใหญ่
- 🔥 **สตรีค**, 🎯 **ภารกิจรายวัน**, 🏆 **เหรียญตรา 15 แบบ**
- 📊 **สรุปรายเดือน** พร้อมกราฟแยกหมวด
- ☁️ **บัญชีผู้ใช้:** ล็อกอินด้วย Google แล้วข้อมูลซิงก์ทุกเครื่องแบบเรียลไทม์ (Firebase)

ถ้าไม่ล็อกอิน ข้อมูลจะเก็บในเบราว์เซอร์ของคุณ (localStorage) เท่านั้น ถ้าล็อกอิน ข้อมูลจะเก็บใน Firestore ของคุณเอง และแต่ละคนอ่านได้เฉพาะข้อมูลของตัวเอง ส่วนรูปสลิปอ่านในเครื่องเสมอ ไม่ถูกอัปโหลด

## วิธีเล่น

เป็นไฟล์ HTML ไฟล์เดียว ([index.html](index.html)) ไม่ต้องติดตั้งอะไร เปิดผ่านเว็บเซิร์ฟเวอร์ในเครื่อง:

```bash
python -m http.server 5173
```

แล้วเข้า http://localhost:5173

> ครั้งแรกที่อ่านสลิปต้องต่ออินเทอร์เน็ต เพื่อโหลดตัวอ่านภาษาไทย (~2–3 MB)

## ตั้งค่าระบบบัญชี (Firebase)

ถ้า `firebase-config.js` เป็น `null` เกมจะเก็บข้อมูลแบบในเครื่องอย่างเดียว ถ้าจะเปิดระบบล็อกอิน:

1. สร้างโปรเจกต์ที่ https://console.firebase.google.com (ปิด Google Analytics ได้)
2. **Build → Authentication → Get started →** เปิด provider **Google**
3. **Authentication → Settings → Authorized domains →** เพิ่มโดเมนของ GitHub Pages เช่น `je11ybeam.github.io`
4. **Build → Firestore Database → Create database** (เลือก production mode และเลือก location เช่น `asia-southeast1`)
5. **Firestore → Rules →** วางเนื้อหาจากไฟล์ [firestore.rules](firestore.rules) แล้วกด Publish
6. **Project settings → Your apps →** เพิ่มเว็บแอป (`</>`) แล้วคัดลอก `firebaseConfig` มาใส่ใน `firebase-config.js`:

```js
window.FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "....firebaseapp.com",
  projectId: "...",
  appId: "..."
};
```

ค่าใน config เปิดเผยได้ ความปลอดภัยของข้อมูลมาจาก Firestore rules
