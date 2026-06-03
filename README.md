# AAAAA Room Tracker

เว็บแอปสำหรับเก็บความคืบหน้าว่าแต่ละคนในห้องเล่นเกมคะแนนสูงจาก Metacritic ช่วงปี 2016-2026 ไปกี่เกมแล้ว

## ความสามารถ

- เพิ่ม user ในห้องและสลับดูข้อมูลรายคน
- ติ๊กเกมเป็น `Played` หรือ `Backlog`
- Dashboard เทียบจำนวนเกมที่เล่นแล้วของทุกคน
- กรองตามชื่อเกม หมวดหมู่ คะแนน และสถานะ
- Copy/import room code เพื่อแชร์ข้อมูลความคืบหน้ากัน
- รายชื่อเกมอ้างอิงจากหน้า [Metacritic Best Games 2016-2026](https://www.metacritic.com/browse/game/?releaseYearMin=2016&releaseYearMax=2026) หน้า 1-15 และใส่ภาพปกเกมในรายการ

## ใช้งาน

เปิด `index.html` ในเบราว์เซอร์ หรือรัน local server:

```bash
python3 -m http.server 4173
```

จากนั้นเปิด:

```text
http://127.0.0.1:4173
```
