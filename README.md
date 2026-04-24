# InstaChar v0.1.0 📷

Instagram-style extension สำหรับ SillyTavern ที่ให้ตัวละครโพสต์ลง IG อัตโนมัติตามเนื้อเรื่อง

## ✨ ฟีเจอร์ที่มี (MVP)

- **Auto-post** ตัวละครโพสต์อัตโนมัติหลัง AI ตอบ (ตาม personality)
- **Feed** หน้า IG จริงพร้อม like/comment/double-tap heart
- **Profile** ดู bio ตัวละคร, grid โพสต์, follow/unfollow
- **Discover** grid แสดงโพสต์ทั้งหมด
- **DM** คุยส่วนตัวกับตัวละคร (reply แบบ quiet ไม่กระทบ main chat)
- **โพสต์เอง** user โพสต์ได้ ตัวละครมา react/comment ให้
- **Auto-generated images** ใช้ Pollinations AI (ฟรี ไม่ต้อง API key)
- **Auto-generated comments** NPC ในฉากมาคอมเมนต์จริง
- **Persistent** บันทึกใน extension_settings ของ SillyTavern
- **Thai-first** prompt สั่งให้ AI เขียนไทย

## 📦 วิธีติดตั้ง

### วิธีที่ 1: Extension Manager (แนะนำถ้ามี)
1. Zip โฟลเดอร์ `instachar` → `instachar.zip`
2. ใน SillyTavern → Extensions → Install Extension → เลือกไฟล์ zip

### วิธีที่ 2: Manual
1. Copy โฟลเดอร์ `instachar` ทั้งโฟลเดอร์
2. วางใน `SillyTavern/public/scripts/extensions/third-party/`

   โครงสร้างควรเป็น:
   ```
   SillyTavern/
   └── public/
       └── scripts/
           └── extensions/
               └── third-party/
                   └── instachar/
                       ├── manifest.json
                       ├── index.js
                       └── style.css
   ```
3. รีโหลด SillyTavern (F5)
4. ไปที่ Extensions panel → เช็คว่า InstaChar เปิดอยู่

## 🎮 วิธีใช้

1. เปิด chat กับตัวละครปกติ
2. มุมขวาล่างจะมีไอคอน **📷 IG** ลอยอยู่
3. คุยกับตัวละครต่อ — ตัวละครจะสุ่มโพสต์ตามฉาก
4. กดไอคอน IG เพื่อดูฟีด
5. Badge เลขแดงบอกมีโพสต์ใหม่กี่อัน

## ⚙️ ตั้งค่า

ไปที่แท็บ **Profile (👤)** ในแอป:
- **Auto-post** เปิด/ปิดการโพสต์อัตโนมัติ
- **ความถี่โพสต์** 10-100% (default 35%)
- **ลบข้อมูลทั้งหมด** reset

## 🔧 เทคนิค

**Image generation**: ใช้ Pollinations AI ผ่าน URL (ไม่ต้อง config เพิ่ม):
```
https://image.pollinations.ai/prompt/{prompt}?model=flux
```

**Storage**: ทุกอย่างเก็บใน `extension_settings.instachar`

**LLM calls**: ใช้ `generateQuietPrompt()` — จะเรียก API ของคุณเพิ่ม (กิน token เล็กน้อยต่อโพสต์)

## 🚧 ยังไม่มีใน v0.1 (TODO)

- Stories (24h auto-expire)
- Close Friends mode
- Reels / video
- Suspicious activity (ตัวละครโกหกผ่านโพสต์)
- Multiple NPC with individual IGs
- Notifications panel
- Block / report

## 🐛 Troubleshooting

**ไม่เห็นไอคอน IG**
- เช็คว่า Extension เปิดอยู่ใน Extensions panel
- เช็ค Console (F12) ดู error

**โพสต์ไม่เกิด**
- ความถี่ default = 35% ลองเพิ่มใน Profile tab
- ต้องเป็น AI message เท่านั้น (ไม่ใช่ user message)
- เช็คว่า API ของคุณ response สำเร็จ (บางโมเดลอาจตอบ JSON ไม่สมบูรณ์)

**ภาพไม่ขึ้น**
- Pollinations อาจ rate limit ชั่วคราว รอ 30 วิแล้ว refresh
- บางฉากภาพจะใช้เวลา generate 10-20 วิ

**คอมเมนต์ไม่มี**
- LLM อาจ response format ผิด — ลองใช้โมเดลที่ follow instruction ดี (Claude, GPT-4, Gemini 2.5+)

## 📝 License & Credits

Built with Claude Opus 4.7  
MIT License — ดัดแปลงต่อได้

---

**อยากได้ฟีเจอร์เพิ่ม?** บอกมาได้เลย เช่น:
- Stories ที่หายใน 24 ชม.
- ระบบ notification
- ตัวละครโพสต์แอบตาม user
- Suspicious activity detection
- ฯลฯ
