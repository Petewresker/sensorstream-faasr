# sensorstream-faasr

ที่รัน GitHub Actions ของ [FaaSr](https://github.com/FaaSr) สำหรับ Sensorstream มีแค่ไฟล์ workflow

- `sensorstream-bear-report` ถูกสั่งด้วย `workflow_dispatch` จาก Lambda ทุก 5 นาที
- ไม่มีโค้ดหรือ key ใน repo นี้ key อยู่ใน GitHub Secrets และคำสั่งรันไม่มี key ติดมา
- ต้นฉบับอยู่ที่ `sensorstream/actions/` ของ repo VirtualLabtest
