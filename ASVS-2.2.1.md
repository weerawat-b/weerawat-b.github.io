# ASVS 2.2.1 — Input Validation

**มาตรฐาน:** OWASP Application Security Verification Standard (ASVS) v5.0.0  
**หมวดหมู่:** V2 Validation and Business Logic  
**Verification Level:** Level 1 (L1)

[← กลับหน้าหลัก](../README.md) · [ไปยัง ASVS 1.2.1](../ASVS-1.2.1/README.md)

---

## 1. ข้อกำหนดจาก OWASP ASVS

### Original Requirement

> Verify that input is validated to enforce business or functional expectations for that input. This should either use positive validation against an allow list of values, patterns, and ranges, or be based on comparing the input to an expected structure and logical limits according to predefined rules. For L1, this can focus on input which is used to make specific business or security decisions. For L2 and up, this should apply to all input.

### คำแปลภาษาไทย

ตรวจสอบว่าข้อมูลนำเข้าถูกตรวจสอบเพื่อให้เป็นไปตามข้อกำหนดด้านธุรกิจหรือการทำงานของข้อมูลนั้น โดยควรใช้การตรวจสอบแบบ Positive Validation เทียบกับรายการค่าที่อนุญาต (Allowlist) รูปแบบ (Patterns) และช่วงค่าที่กำหนด หรือเปรียบเทียบข้อมูลกับโครงสร้างที่คาดหวังและขอบเขตทางตรรกะตามกฎที่กำหนดไว้ล่วงหน้า สำหรับ Level 1 สามารถเน้นข้อมูลที่ใช้ในการตัดสินใจด้านธุรกิจหรือความปลอดภัย ส่วน Level 2 ขึ้นไปควรใช้กับข้อมูลนำเข้าทั้งหมด

## 2. การวิเคราะห์ข้อกำหนด

ข้อกำหนดนี้ต้องการให้ระบบตรวจสอบว่าข้อมูลที่ได้รับมีความถูกต้องตามกฎการทำงานที่กำหนดไว้ ไม่ใช่เชื่อถือข้อมูลจากผู้ใช้โดยตรง เช่น หากระบบรับจำนวนสินค้า ระบบควรตรวจสอบว่าเป็นตัวเลขและต้องอยู่ในช่วงที่อนุญาตก่อนนำไปคำนวณหรือบันทึก

แนวทางสำคัญคือ Positive Validation หรือ Allowlist ซึ่งกำหนดสิ่งที่อนุญาตไว้อย่างชัดเจน รวมถึงตรวจสอบโครงสร้างและขอบเขตทางตรรกะของข้อมูล เช่น ค่าต้องเป็นจำนวนเต็ม ต้องไม่ติดลบ และต้องไม่เกินจำนวนสินค้าคงเหลือ

### AI ตัวที่ 1: Gemini

ให้นำ Requirement ต้นฉบับไปถาม Gemini แล้วบันทึกคำตอบจริงในส่วนนี้ โดยพิจารณาประเด็นต่อไปนี้:

1. ความหมายของ Input Validation และ Positive Validation
2. การใช้ Allowlist, Pattern และ Range
3. การตรวจสอบเงื่อนไขทางธุรกิจและข้อมูลที่ใช้ตัดสินใจด้านความปลอดภัย

**ผลวิเคราะห์จาก Gemini:** [เพิ่มผลลัพธ์ที่ได้จากการทดลองใช้งานจริง]

### AI ตัวที่ 2: ChatGPT

ข้อกำหนดนี้เน้นให้ระบบตรวจสอบข้อมูลนำเข้าก่อนนำไปใช้ โดยพิจารณาจากชนิด รูปแบบ ช่วงค่า และกฎทางธุรกิจที่กำหนดไว้ ตัวอย่างเช่น หากระบบรับจำนวนสินค้า ระบบควรตรวจสอบว่าเป็นจำนวนเต็ม อยู่ในช่วงที่อนุญาต และไม่เกินจำนวนสินค้าคงเหลือ

### ภัยคุกคามที่เกี่ยวข้อง

- **Invalid Input:** ผู้ใช้ส่งข้อมูลผิดชนิด ผิดรูปแบบ หรืออยู่นอกช่วงที่ระบบรองรับ
- **Business Logic Abuse:** ผู้โจมตีแก้ไขค่าที่ส่งจาก Client เช่น ราคา จำนวน หรือสถานะ เพื่อให้ระบบทำงานผิดจากกฎธุรกิจ
- **Parameter Tampering:** ผู้ใช้แก้ไขพารามิเตอร์ใน Request ก่อนส่งไปยัง Server เพื่อเปลี่ยนผลลัพธ์ที่ระบบควรอนุญาต

### แนวทางป้องกัน

- ตรวจสอบข้อมูลฝั่ง Server ทุกครั้ง แม้จะตรวจสอบที่หน้าเว็บแล้วก็ตาม
- กำหนด Allowlist, Data Type, Format, Minimum และ Maximum ให้ชัดเจน
- ตรวจสอบเงื่อนไขทางธุรกิจ เช่น จำนวนสินค้าต้องไม่เกินสต็อก และราคาต้องมาจากข้อมูลที่ Server เชื่อถือได้
- ปฏิเสธข้อมูลที่ไม่ผ่าน Validation และไม่ใช้ข้อมูลนั้นดำเนินการต่อ

## 3. Security Requirement ที่สรุปได้

**SR-IN-01 — Server-side Input Validation**

ระบบต้องตรวจสอบข้อมูลนำเข้าที่ใช้ในการทำงานหรือตัดสินใจด้านธุรกิจและความปลอดภัยบนฝั่ง Server โดยกำหนดชนิดข้อมูล รูปแบบ ช่วงค่า และเงื่อนไขตาม Allowlist หรือกฎที่กำหนดไว้ล่วงหน้า หากข้อมูลไม่ผ่านเงื่อนไข ระบบต้องปฏิเสธคำขอและไม่ดำเนินการกับข้อมูลดังกล่าว

### Verification Criteria

- เมื่อส่งข้อมูลผิดชนิด เช่น ส่งข้อความแทนจำนวนสินค้า ระบบต้องปฏิเสธคำขอ
- เมื่อส่งค่าต่ำกว่าหรือสูงกว่าช่วงที่กำหนด ระบบต้องไม่บันทึกหรือประมวลผลข้อมูลนั้น
- เมื่อแก้ไขค่าทางธุรกิจจาก Client เช่น จำนวนสินค้าเกินสต็อก Server ต้องตรวจสอบและปฏิเสธ
- การตรวจสอบต้องทำที่ Server ไม่พึ่งพาการตรวจสอบจาก Browser เพียงอย่างเดียว

## 4. ตัวอย่างการใช้งาน

### สถานการณ์

เว็บไซต์ขายสินค้าเปิดให้ผู้ใช้สั่งซื้อสินค้า โดยรับค่าจำนวนสินค้าจาก Request หากระบบไม่ตรวจสอบข้อมูล ผู้ใช้อาจแก้ไขจำนวนเป็นค่าติดลบ ค่าที่ไม่ใช่ตัวเลข หรือจำนวนที่มากกว่าสินค้าคงเหลือ ทำให้ยอดสั่งซื้อหรือสต็อกผิดพลาด

### แบบไม่ปลอดภัย

```javascript
app.post('/api/orders', async (req, res) => {
  const quantity = req.body.quantity;
  const product = await db.product.findUnique({
    where: { id: req.body.productId }
  });

  // ไม่ตรวจชนิดข้อมูล ช่วงค่า หรือจำนวนคงเหลือ
  const total = product.price * quantity;
  await createOrder(product.id, quantity, total);
  res.json({ total });
});
```

### แบบปลอดภัย — ตรวจสอบข้อมูลก่อนประมวลผล

```javascript
app.post('/api/orders', async (req, res) => {
  const productId = Number(req.body.productId);
  const quantity = Number(req.body.quantity);

  if (!Number.isInteger(productId) || productId <= 0) {
    return res.status(400).json({ error: 'Invalid product ID' });
  }

  if (!Number.isInteger(quantity) || quantity < 1 || quantity > 10) {
    return res.status(400).json({ error: 'Invalid quantity' });
  }

  const product = await db.product.findUnique({
    where: { id: productId }
  });

  if (!product) {
    return res.status(404).json({ error: 'Product not found' });
  }

  if (quantity > product.stock) {
    return res.status(400).json({ error: 'Insufficient stock' });
  }

  const total = product.price * quantity;
  await createOrder(product.id, quantity, total);
  return res.json({ total });
});
```

ตัวอย่างนี้เป็นแนวทางประกอบการเรียนรู้ ในระบบจริงควรตรวจสอบความถูกต้องของข้อมูลทุกฟิลด์ที่เกี่ยวข้อง และใช้ Transaction หรือการจัดการ Concurrency เพื่อป้องกันสต็อกเปลี่ยนระหว่างตรวจสอบกับบันทึกคำสั่งซื้อ

### Test Cases

| Test ID | วิธีทดสอบ | ผลลัพธ์ที่คาดหวัง |
|---|---|---|
| TC-IN-01 | ส่ง quantity เป็นข้อความ เช่น `abc` | ระบบตอบกลับ 400 และไม่สร้างคำสั่งซื้อ |
| TC-IN-02 | ส่ง quantity เป็น 0 หรือติดลบ | ระบบปฏิเสธข้อมูล |
| TC-IN-03 | ส่ง quantity เกินค่าสูงสุดที่กำหนด | ระบบปฏิเสธข้อมูลและไม่บันทึกรายการ |
| TC-IN-04 | ส่ง quantity มากกว่าจำนวนสินค้าในสต็อก | ระบบปฏิเสธคำสั่งซื้อ |
| TC-IN-05 | แก้ไข productId ให้เป็นค่าที่ไม่มีอยู่จริง | ระบบตอบกลับ 404 หรือข้อผิดพลาดตามที่ออกแบบ และไม่สร้างคำสั่งซื้อ |

**เกณฑ์ Pass:** ระบบยอมรับเฉพาะข้อมูลที่ตรงตามชนิด รูปแบบ ช่วงค่า และกฎธุรกิจที่กำหนด และปฏิเสธข้อมูลที่ไม่ผ่านโดยไม่มีการเปลี่ยนแปลงข้อมูลในระบบ

## 5. สรุป

ASVS 2.2.1 เป็นข้อกำหนดเกี่ยวกับการตรวจสอบข้อมูลนำเข้าก่อนนำไปประมวลผล โดยพิจารณาชนิด รูปแบบ ช่วงค่า และกฎทางธุรกิจ เพื่อป้องกันข้อมูลที่ไม่ถูกต้องหรือการแก้ไขค่าที่ทำให้ระบบตัดสินใจผิดพลาด

## 6. เอกสารอ้างอิง

- [OWASP ASVS v5.0.0](https://github.com/OWASP/ASVS)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [Express Validator Documentation](https://express-validator.github.io/docs/)
