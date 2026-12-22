# เงินเข้า เงินออก (Family Money)

เว็บแอปรายรับ-รายจ่ายสำหรับคนในครอบครัว (เวอร์ชัน 76) โฮสต์ฟรีถาวรบน GitHub Pages และใช้ฐานข้อมูล Supabase เดิม

- ลิงก์ใช้งาน: https://warodom0171.github.io/family-money/

## การตั้งค่า Supabase (ทำครั้งเดียว)
ไปที่ **Authentication → URL Configuration** ของโปรเจกต์ Supabase:
1. **Site URL**: `https://warodom0171.github.io/family-money/`
2. **Redirect URLs**: เพิ่ม `https://warodom0171.github.io/family-money/**`
3. กด **Save**

> หมายเหตุ: เพิ่ม `redirectTo` / `emailRedirectTo` ให้ชี้กลับมาที่ `location.origin + location.pathname` อัตโนมัติแล้ว เพื่อให้ลิงก์ยืนยันอีเมลและตั้งรหัสผ่านใหม่กลับมาที่โดเมนนี้เสมอ
