# Integrity Checking in Linux

## ขั้นตอนการทดลอง

### 1. สร้างไฟล์และเขียนข้อความลงในไฟล์

```bash
echo "Hello Linux" > Weerawat.txt
```

### 2. แสดงเนื้อหาภายในไฟล์

```bash
cat Weerawat.txt
```

**ผลลัพธ์**
```text
Hello Linux
```

### 3. ตรวจสอบค่า Hash ก่อนแก้ไขไฟล์

```bash
sha256sum Weerawat.txt
```

**ผลลัพธ์**
```text
e146847ece1962adcf2bf2ef6f68b8e9a8c97195ea7d43f93b5cfe5df4240d58  Weerawat.txt
```

### 4. แก้ไขเนื้อหาภายในไฟล์

```bash
echo Weerawat > Weerawat.txt
```

### 5. แสดงเนื้อหาหลังแก้ไขไฟล์

```bash
cat Weerawat.txt
```

**ผลลัพธ์**
```text
Weerawat
```

### 6. ตรวจสอบค่า Hash หลังแก้ไขไฟล์

```bash
sha256sum Weerawat.txt
```

**ผลลัพธ์**
```text
9428f9355b5c0e6bab10edbbecdf3c57fb44dd0dc28f820342266aacc015db1d  Weerawat.txt
```

![Integrity-Checking](./image/Integrity-Checking.png)
