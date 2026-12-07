# eBay Listing Scout

เว็บค้นหารายละเอียด eBay Listing ด้วย URL หรือ Item ID พัฒนาด้วย Node.js และ eBay Browse API

## Deploy บน Render

1. อัปโหลดไฟล์ในโฟลเดอร์นี้ขึ้น GitHub repository ของเพื่อน รวม render.yaml และ .env.example แต่ห้ามอัปโหลด .env
2. ใน Render เลือก New แล้วเลือก Blueprint จาก repository นี้
3. กรอก EBAY_CLIENT_ID และ EBAY_CLIENT_SECRET จาก Production keyset ของเพื่อนเมื่อระบบถาม
4. Deploy แล้วเปิด URL ที่ Render สร้างให้

ใช้ Production keyset ที่เปิดใช้งานแล้ว คีย์ลับต้องเก็บใน Environment Variables ของ Render เท่านั้น

## รันในเครื่อง

ใช้ Node.js 22 ขึ้นไป คัดลอก .env.example เป็น .env ใส่ Production App ID และ Cert ID แล้วเปิด PowerShell ในโฟลเดอร์นี้เพื่อรัน node --env-file=.env server.mjs จากนั้นเข้า http://127.0.0.1:3000
