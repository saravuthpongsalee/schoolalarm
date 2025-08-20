1. ต้องมี python version มากกว่า 7 นะครับ
2. ต้องสร้าง folder แบบผมก่อนนะครับ ถ้าเก่งแล้วถึงเปลี่ยนไปตามที่ต้องการได้ C:\schoolalarm_fixed
3. ใน folder นะมี folder   audio และ webui
4. C:\schoolalarm_fixed
│  settings.json
│  schedule_default.json
│  holidays.json
│
├─audio
│     pre_chime.wav         (หรือ .mp3)
│     start_bell.wav
│     end_bell.wav
│     lunch.wav
│     anthem_8am.wav
│     emergency_alarm.wav
│     (ไฟล์เสียงอื่น ๆ วางเพิ่มได้เลย)
│
└─webui
   │  app.py
   └─templates
         index.html

pip install pytz
pip install --upgrade apscheduler
pip install flask requests
pip install flask requests apscheduler pydub simpleaudio

เปิดเบราว์เซอร์ไปที่ http://localhost:8080
