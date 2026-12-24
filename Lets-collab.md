# 🤝 Let's Collab

การทดลองใช้งาน SSH (Secure Shell) เพื่อเชื่อมต่อเข้าสู่ Linux Server โดยใช้ CentOS 7 ผ่าน Oracle VirtualBox พร้อมทดลองสร้างบัญชีผู้ใช้งาน การเชื่อมต่อจาก SSH Client และตรวจสอบผู้ใช้งานที่กำลังเชื่อมต่ออยู่

---

## 🖥️ ข้อมูลระบบที่ใช้ทดลอง

| รายการ | รายละเอียด |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | CentOS 7 |
| SSH Server | OpenSSH Server |
| Protocol | SSH |
| Server IP Address | `192.168.100.63` |
| Port | `22` |

---

## 1. การสร้างบัญชีผู้ใช้งาน (User)

สร้างบัญชีผู้ใช้งานสำหรับการทดลองทั้งหมด 4 บัญชี

```bash
useradd weerawat
useradd chettha
useradd varunyu
useradd phudit
```

กำหนดรหัสผ่านให้แต่ละบัญชี

```bash
passwd weerawat
passwd chettha
passwd varunyu
passwd phudit
```

ตรวจสอบบัญชีผู้ใช้งานที่สร้างขึ้น

```bash
id weerawat
id chettha
id varunyu
id phudit
```

**ภาพหลักฐานการสร้างบัญชีผู้ใช้งาน**

![SSH Add User 1](image/ssh-adduser1.png)

![SSH Add User 2](image/ssh-adduser2.png)

---

## 2. โปรแกรมที่ใช้เชื่อมต่อ SSH

### 2.1 PuTTY (Windows)

โปรแกรม SSH Client สำหรับ Windows ใช้เชื่อมต่อเข้าสู่ Linux Server โดยสามารถกำหนด IP Address, Port และ Username เพื่อเข้าสู่ระบบได้

- **อุปกรณ์:** Windows PC / Laptop
- **Protocol:** SSH
- **Port:** 22

### 2.2 WebSSH (iPadOS)

แอปพลิเคชันสำหรับเชื่อมต่อ SSH จาก iPad รองรับการจัดการ Server และใช้งาน Terminal รวมถึง SFTP

- **อุปกรณ์:** iPad
- **Protocol:** SSH
- **Port:** 22

### 2.3 Termius (iOS)

แอปพลิเคชัน SSH Client ที่รองรับทั้ง iPhone และ iPad สามารถบันทึกข้อมูล Server และเปิดใช้งานหลาย Session พร้อมกันได้

- **อุปกรณ์:** iPhone / iPad
- **Protocol:** SSH
- **Port:** 22

### 2.4 xTerminal (iPadOS)

แอปพลิเคชัน Terminal สำหรับ iPad ที่รองรับการเชื่อมต่อผ่าน SSH ใช้สำหรับเข้าถึงและจัดการ Server จากระยะไกล

- **อุปกรณ์:** iPad
- **Protocol:** SSH
- **Port:** 22

---

## 3. การเชื่อมต่อผ่าน SSH

สามารถเชื่อมต่อเข้าสู่ CentOS ด้วยคำสั่ง

```bash
ssh username@192.168.100.63
```

ตัวอย่างการเชื่อมต่อด้วยบัญชีผู้ใช้งานแต่ละบัญชี

```bash
ssh weerawat@192.168.100.63
ssh chettha@192.168.100.63
ssh varunyu@192.168.100.63
ssh phudit@192.168.100.63
```

เมื่อเชื่อมต่อสำเร็จ ระบบจะแสดง Terminal ของบัญชีผู้ใช้งานนั้น โดยสามารถเปิดหลาย Session พร้อมกันได้

### ภาพหลักฐานการเชื่อมต่อของสมาชิก

**1. Weerawat Boonwan (PuTTY)**

![SSH Weerawat](image/ssh-weerawat.png)

**2. Chettha Thanawan (WebSSH - iPadOS)**

![SSH Chettha](image/ssh-chettha.png)

**3. Varunyu Kambut (Termius - iOS)**

![SSH Varunyu](image/ssh-varunyu.png)

**4. Phudit Tantijirapraphakul (xTerminal - iPadOS)**

![SSH Phudit](image/ssh-phudit.png)

---

## 4. การตรวจสอบผู้ใช้งานด้วยคำสั่ง who

หลังจากผู้ใช้งานเชื่อมต่อ SSH เข้าสู่ Server แล้ว สามารถตรวจสอบรายชื่อผู้ใช้งานที่กำลัง Login อยู่ได้ด้วยคำสั่ง

```bash
who
```

นอกจากนี้ยังสามารถใช้คำสั่งเพิ่มเติมเพื่อดูรายละเอียดการใช้งานได้

```bash
w
```

**ตัวอย่างผลลัพธ์**

```text
root       tty1
weerawat   pts/0
chettha    pts/1
varunyu    pts/2
phudit     pts/3
```

หมายเหตุ: ผลลัพธ์ข้างต้นเป็นเพียงตัวอย่าง ชื่อผู้ใช้งานจะแสดงเมื่อบัญชีนั้น Login อยู่ในขณะตรวจสอบ และหมายเลข Terminal อาจแตกต่างกันตามการเชื่อมต่อจริง

**ภาพหลักฐานผลลัพธ์คำสั่ง who**

![SSH Who](image/ssh-who.png)

---

## 5. สรุปผลการทดลอง

จากการทดลองสามารถสร้างบัญชีผู้ใช้งานแยกตามสมาชิก และเชื่อมต่อเข้าสู่ระบบผ่าน SSH Client ได้ รวมถึงใช้คำสั่ง `who` เพื่อตรวจสอบผู้ใช้งานที่กำลัง Login อยู่ ทำให้เข้าใจการทำงานของ SSH การเชื่อมต่อระยะไกล และการจัดการบัญชีผู้ใช้งานบน Linux มากยิ่งขึ้น

**หมายเหตุ:** หากเปิดหลาย Session จาก Windows เครื่องเดียว จะเป็นการทดสอบหลายบัญชีจาก Client เครื่องเดียว ไม่ใช่การเชื่อมต่อจากอุปกรณ์ของสมาชิกทั้ง 4 คนจริง

---

## 👥 สมาชิกในกลุ่ม

| No. | Fullname | Student ID | Username |
|---|---|---|---|
| 1 | Weerawat Boonwan | 6730200332 | `weerawat` |
| 2 | Chettha Thanawan | 6730200472 | `chettha` |
| 3 | Varunyu Kambut | 6730200715 | `varunyu` |
| 4 | Phudit Tantijirapraphakul | 6730200669 | `phudit` |

---

## 🌐 GitHub Pages ของสมาชิกในกลุ่ม

| No. | Fullname | GitHub Pages |
|---|---|---|
| 1 | Weerawat Boonwan | [Lets-collab](https://weerawat-b.github.io/Lets-collab) |
| 2 | Chettha Thanawan | [Lets-collab](https://chettha-t.github.io/Lets-collab) |
| 3 | Varunyu Kambut | [Lets-collab](https://varunyuofficial.github.io/Lets-collab ) |
| 4 | Phudit Tantijirapraphakul | [Lets-collab](https://phudit-ta.github.io/Lets-collab) |

---

**Let's Collaborate!** 🤝
