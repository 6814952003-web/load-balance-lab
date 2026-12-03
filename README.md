# Lab 1: Load Balancer with Docker

ระบบ Load Balancer ด้วย HAProxy (Round Robin) กระจายคำขอไปยัง Flask 2 เซิร์ฟเวอร์

## วิธีรัน
```
docker compose up --build -d
```
ทดสอบที่ http://localhost:8080

## ผลลัพธ์

### 1. Container ทั้ง 3 ทำงานปกติ
![compose ps](images/result1-compose-ps.png)

### 2. Round Robin สลับ Server 1 / Server 2
![round robin](images/result2-roundrobin.png)
