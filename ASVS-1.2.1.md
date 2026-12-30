# ASVS 1.2.1 — Output Encoding

**มาตรฐาน:** OWASP Application Security Verification Standard (ASVS) v5.0.0  
**หมวดหมู่:** V1 Encoding and Sanitization  
**Verification Level:** Level 1 (L1)

[← กลับหน้าหลัก](../README.md) · [ไปยัง ASVS 2.2.1](../ASVS-2.2.1/README.md)

---

## 1. ข้อกำหนดจาก OWASP ASVS

### Original Requirement

> Verify that output encoding for an HTTP response, HTML document, or XML document is relevant for the context required, such as encoding the relevant characters for HTML elements, HTML attributes, HTML comments, CSS, or HTTP header fields, to avoid changing the message or document structure.

### คำแปลภาษาไทย

ตรวจสอบว่าการเข้ารหัสข้อมูลที่ส่งออกใน HTTP Response, HTML Document หรือ XML Document เหมาะสมกับบริบทที่นำข้อมูลไปใช้ เช่น การเข้ารหัสอักขระที่เกี่ยวข้องสำหรับ HTML Elements, HTML Attributes, HTML Comments, CSS หรือ HTTP Header Fields เพื่อป้องกันไม่ให้ข้อมูลเปลี่ยนแปลงโครงสร้างของข้อความหรือเอกสาร

## 2. การวิเคราะห์ข้อกำหนด

ข้อกำหนดนี้เน้นการจัดการข้อมูลก่อนส่งไปแสดงผล หากระบบนำข้อความจากผู้ใช้ไปแทรกในหน้าเว็บโดยตรง เบราว์เซอร์อาจตีความอักขระพิเศษเป็นส่วนหนึ่งของ HTML หรือ Script ทำให้เกิด Cross-Site Scripting (XSS) ได้

หัวใจสำคัญคือเลือก Output Encoding ให้เหมาะกับบริบท ไม่ควรใช้วิธีเดียวกับทุกตำแหน่ง เช่น

- **HTML Element:** เข้ารหัสอักขระพิเศษก่อนแสดงเป็นข้อความ
- **HTML Attribute:** เข้ารหัสให้เหมาะกับบริบท Attribute และใส่ค่าใน Attribute ที่มีเครื่องหมาย quote
- **CSS / JavaScript:** หลีกเลี่ยงการนำข้อมูลที่ไม่น่าเชื่อถือไปต่อเป็นโค้ดโดยตรง
- **HTTP Header:** ตรวจสอบและจัดการอักขระที่อาจเปลี่ยนแปลงโครงสร้าง Header

### AI ตัวที่ 1: Gemini

ให้นำ Requirement ต้นฉบับไปถาม Gemini แล้วบันทึกคำตอบจริงในส่วนนี้ โดยพิจารณาประเด็นต่อไปนี้:

1. ความหมายของ Context-Aware Output Encoding
2. ความเสี่ยงหากไม่เข้ารหัสข้อมูลก่อนแสดงผล
3. วิธีป้องกัน XSS ที่เหมาะสมกับบริบท

**ผลวิเคราะห์จาก Gemini:** [เพิ่มผลลัพธ์ที่ได้จากการทดลองใช้งานจริง]

### AI ตัวที่ 2: ChatGPT

จากการวิเคราะห์ ข้อกำหนดนี้ต้องการให้ระบบแสดงข้อมูลที่มาจากผู้ใช้หรือแหล่งข้อมูลภายนอกอย่างปลอดภัย โดยไม่ทำให้เบราว์เซอร์ตีความข้อมูลเหล่านั้นเป็นโค้ดหรือเปลี่ยนโครงสร้างเอกสาร การ Encode ต้องเลือกให้เหมาะกับตำแหน่งที่นำข้อมูลไปแสดง เช่น HTML Text หรือ Attribute

### ภัยคุกคามที่เกี่ยวข้อง

- **Cross-Site Scripting (XSS):** ผู้โจมตีส่งข้อมูลที่มี HTML/JavaScript แฝงอยู่ และทำให้เบราว์เซอร์ของผู้ใช้รันคำสั่งนั้น
- **HTML Injection:** ข้อมูลที่แสดงผลถูกตีความเป็น Tag ทำให้โครงสร้างหน้าเว็บเปลี่ยนไป
- **Attribute Injection:** ข้อมูลที่นำไปใส่ใน HTML Attribute อาจปิด Attribute เดิมและแทรก Attribute อันตราย

### แนวทางป้องกัน

- ใช้ Template Engine หรือ Framework ที่ Escape ข้อความธรรมดาให้อัตโนมัติ
- เลือก Encoder ให้ตรงกับ Context ที่นำข้อมูลไปแสดง
- หลีกเลี่ยงการใช้ `innerHTML` กับข้อมูลที่ไม่น่าเชื่อถือ หากต้องแสดงข้อความให้ใช้ `textContent`
- หากจำเป็นต้องอนุญาต HTML บางรูปแบบ ให้ใช้ HTML Sanitizer ที่เชื่อถือได้และกำหนด Allowlist

## 3. Security Requirement ที่สรุปได้

**SR-OUT-01 — Context-Aware Output Encoding**

ระบบต้องเข้ารหัสข้อมูลที่ไม่น่าเชื่อถือก่อนนำไปแสดงใน HTTP Response, HTML หรือ XML โดยเลือกวิธี Encoding ให้เหมาะสมกับบริบทปลายทาง เช่น HTML Element และ HTML Attribute เพื่อป้องกันการแทรก HTML หรือ Script ที่อาจก่อให้เกิด XSS

### Verification Criteria

- เมื่อผู้ใช้กรอกข้อความ `<script>alert(1)</script>` ในช่องข้อความทั่วไป หน้าเว็บต้องแสดงเป็นข้อความ ไม่เรียกใช้ JavaScript
- ข้อมูลที่นำไปแสดงใน HTML Attribute ต้องไม่สามารถปิด Attribute เดิมและแทรก Event Handler ได้
- ตรวจสอบโค้ดว่าข้อมูลที่ไม่น่าเชื่อถือไม่ได้ถูกนำไปใส่ใน `innerHTML` หรือบริบท JavaScript/CSS โดยไม่มีการจัดการที่เหมาะสม
- ทดสอบทุกตำแหน่งที่นำข้อมูลจากผู้ใช้ไปแสดงผล

## 4. ตัวอย่างการใช้งาน

### สถานการณ์

เว็บไซต์มีช่องแสดงความคิดเห็น ผู้ใช้ส่งข้อความที่มี Script แฝงอยู่ หากระบบนำข้อความไปแสดงด้วย `innerHTML` โดยไม่ Encode หรือ Sanitize เบราว์เซอร์อาจประมวลผล Script นั้นเมื่อผู้ใช้คนอื่นเปิดหน้าเว็บ

### แบบไม่ปลอดภัย

```javascript
const comment = new URLSearchParams(location.search).get('comment');
document.querySelector('#comment').innerHTML = comment;
```

### แบบปลอดภัยสำหรับการแสดงข้อความธรรมดา

```javascript
const comment = new URLSearchParams(location.search).get('comment');
document.querySelector('#comment').textContent = comment;
```

การใช้ `textContent` ทำให้เบราว์เซอร์มองข้อมูลเป็นข้อความ ไม่ใช่ HTML Markup ตัวอย่างนี้เหมาะกับการแสดงข้อความธรรมดา หากต้องแสดง HTML ที่อนุญาตบางส่วน ต้องใช้ Sanitizer ที่เหมาะสมและกำหนดรายการ Tag/Attribute ที่อนุญาต

### Test Cases

| Test ID | วิธีทดสอบ | ผลลัพธ์ที่คาดหวัง |
|---|---|---|
| TC-OUT-01 | กรอก `<script>alert(1)</script>` ในช่องความคิดเห็น | แสดงเป็นข้อความและไม่มี Script ทำงาน |
| TC-OUT-02 | กรอกข้อความที่มี `<`, `>`, `&` | แสดงอักขระได้ถูกต้อง โดยไม่เปลี่ยนโครงสร้าง HTML |
| TC-OUT-03 | ทดสอบข้อมูลที่ถูกนำไปแสดงใน Attribute | ไม่สามารถแทรก Attribute หรือ Event Handler เพิ่มได้ |
| TC-OUT-04 | ตรวจสอบจุดที่ใช้แสดงข้อมูลจากฐานข้อมูลหรือผู้ใช้ | มีการ Encode ตาม Context หรือใช้ API ที่แสดงเป็นข้อความ |

**เกณฑ์ Pass:** ข้อมูลทดสอบถูกแสดงเป็นข้อมูลตามบริบทที่กำหนด ไม่สามารถเปลี่ยนโครงสร้างเอกสารหรือทำให้ Script ทำงานได้

## 5. สรุป

ASVS 1.2.1 เป็นข้อกำหนดเกี่ยวกับการเข้ารหัสข้อมูลก่อนแสดงผล โดยต้องเลือกวิธีให้ตรงกับบริบทของข้อมูล เพื่อป้องกันไม่ให้ข้อมูลจากผู้ใช้ถูกตีความเป็น HTML หรือ Script และลดความเสี่ยงจาก XSS

## 6. เอกสารอ้างอิง

- [OWASP ASVS v5.0.0](https://github.com/OWASP/ASVS)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN — Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)
