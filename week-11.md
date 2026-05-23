# สัปดาห์ที่ 11: การสร้างฟอร์มรับข้อมูล (Forms)
**วันที่: 27 กรกฎาคม**

---

## 🎯 จุดประสงค์การเรียนรู้
1. เข้าใจโครงสร้างของฟอร์ม (`<form>`) และวิธีการรับข้อมูลประเภทต่างๆ จากผู้ใช้งานบนหน้าเว็บ
2. สามารถแยกแยะและเลือกใช้แอตทริบิวต์ระเบียบรับข้อมูลที่เหมาะสม เช่น ข้อความ, รหัสผ่าน, ตัวเลือก, และวันที่
3. เข้าใจความปลอดภัยและพฤติกรรมความต่างของระบบคำขอแบบ `GET` และ `POST`
4. รู้วิธีการทำฟอร์มที่ถูกต้องตามหลักการเข้าถึงข้อมูล (Accessibility) โดยการเชื่อมโยง Label และ Input

---

## 📖 ทฤษฎีและแนวคิดหลัก

### 1. โครงสร้างฟอร์มเบื้องต้น
ฟอร์มทำหน้าที่เป็นหน้าด่านรับข้อมูลจากผู้ใช้เพื่อส่งไปประมวลผลต่อยังฐานข้อมูลหรือเซิร์ฟเวอร์เบื้องหลัง โดยประกาศครอบด้วยแท็ก `<form>` ที่ระบุข้อมูลปลายทางหลักดังนี้:
*   **action:** ที่อยู่ไฟล์สคริปต์บนเซิร์ฟเวอร์ที่จะรับช่วงข้อมูลไปบันทึกหรือประมวลผลต่อ (เช่น `register.php`, `/api/save`)
*   **method:** รูปแบบวิธีการส่งผ่านข้อมูลของแพ็กเก็ตอินเทอร์เน็ต

---

## 🆚 ความแตกต่างของระบบฟอร์มและการเขียนโค้ด

### 1. ความแตกต่างระหว่าง `method="get"` vs `method="post"`
*   **GET (ส่งข้อมูลผ่านแถบที่อยู่):** 
    *   เบราว์เซอร์จะแนบข้อมูลทั้งหมดที่ผู้ใช้กรอกห้อยท้ายไปกับ URL เช่น `search.html?keyword=ส้มตำ`
    *   *ข้อดี:* สามารถก๊อปปี้ URL ที่ค้นหานั้นไปแบ่งปันให้เพื่อนเปิดลิงก์ผลลัพธ์เดียวกันได้ทันที
    *   *ข้อห้าม:* **ห้ามใช้ส่งรหัสผ่าน ข้อมูลบัตรเครดิต หรือข้อมูลส่วนตัวเด็ดขาด** เนื่องจากค่าจะโชว์เด่นหราบนหน้าจอและจัดเก็บในประวัติการเข้าชมเบราว์เซอร์
*   **POST (ส่งข้อมูลแบบปิดผนึกซ่อนเร้น):**
    *   เบราว์เซอร์จะนำข้อมูลไปแพ็ครวมไว้ในร่างกายของแพ็กเก็ต (Request Body) ทำให้ค่าที่กรอกไม่แสดงในแถบ URL ด้านบน
    *   *ความปลอดภัย:* ปลอดภัยกว่า มีความจุในการส่งข้อมูลมากกว่า สามารถแนบไฟล์รูปภาพหรือไฟล์เอกสารขนาดใหญ่ได้

### 2. เปรียบเทียบ Checkbox vs Radio Button
*   **Radio Button (`type="radio"`):** ตัวเลือกที่ผู้ใช้ **เลือกได้เพียงข้อเดียวจากกลุ่มคำถาม** (เช่น เพศ ชาย/หญิง)
    *   *ความลับการเขียน:* แต่ละตัวเลือกที่จะให้อยู่ในกลุ่มเดียวกัน **ต้องตั้งชื่อแอตทริบิวต์ `name` เหมือนกันเป๊ะ** เพื่อให้ระบบบล็อกระบบสลับปุ่มได้ถูกต้อง
*   **Checkbox (`type="checkbox"`):** ตัวเลือกแบบกล่องที่ผู้ใช้ **สามารถติ๊กเลือกหลายข้อได้พร้อมกัน** หรือจะเลือกเพียงบางข้อก็ได้ (เช่น งานอดิเรก ความสนใจ)
    *   *ความแตกต่าง:* ตัวเลือกแต่ละตัวจะมีชื่อ `name` แยกอิสระต่อกันหรือมีค่าเฉพาะตัวที่ชัดเจน

### 3. การเชื่อมโยง Label และ Input (สำคัญมาก!)
*   **วิธีที่ไม่ดี (ขี้เกียจ):** เขียนข้อความลอยๆ หน้ากล่องกรอกข้อมูล
*   **วิธีที่ดีที่สุด:** ครอบข้อความในแท็ก `<label>` และผูกมิตรกับ `<input>` โดยระบุค่าให้ตรงกันระหว่าง `for` (บน label) และ `id` (บน input):
    ```html
    <label for="username-field">ชื่อผู้ใช้:</label>
    <input type="text" id="username-field" name="username">
    ```
    *   *ประโยชน์:* นอกจากช่วยโปรแกรมอ่านหน้าจอแล้ว เมื่อผู้ใช้เอานิ้วไปแตะตรงตัวหนังสือ "ชื่อผู้ใช้" เบราว์เซอร์จะทำการโฟกัส (Focus cursor) ในกล่องป้อนข้อมูลให้อัตโนมัติ เพิ่มความสะดวกบนโทรศัพท์มือถือ

---

## 🛠️ คู่มือปฏิบัติทีละขั้นตอน (Step-by-Step)

### ขั้นตอนที่ 1: เตรียมโครงร่างป้อนข้อมูลสมาชิก
1. สร้างโฟลเดอร์ `week-11` และสร้างคู่ไฟล์ `index.html` และ `style.css`
2. สร้างแบบฟอร์มลงทะเบียน กำหนดส่งข้อมูลแบบ `POST`

### ขั้นตอนที่ 2: วางประเภทกล่องข้อความให้เหมาะกับสเปก
*   ชื่อ-สกุล: `<input type="text">` พร้อมระบุแอตทริบิวต์ `required` บังคับต้องกรอก
*   รหัสผ่าน: `<input type="password">` เพื่อซ่อนตัวหนังสือให้กลายเป็นจุดกลมดำ
*   เลือกแผนการเรียน: `<select>` ซ้อนด้วยแอตทริบิวต์ `<option>`

---

## 📝 ตัวอย่างโค้ดฉบับสมบูรณ์

### ไฟล์ HTML (`index.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>แบบฟอร์มสมัครสมาชิกใหม่</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="form-container">
        <h2>สมัครสมาชิก TechAcademy</h2>
        <p>กรุณากรอกข้อมูลจริงเพื่อผลประโยชน์ในการรับใบรับรองการศึกษา</p>
        
        <!-- ฟอร์มส่งข้อมูลแบบ POST -->
        <form action="/save-profile" method="POST">
            
            <!-- 1. ช่องกรอกข้อมูลปกติ (ต้องผูก label ด้วย id) -->
            <div class="form-group">
                <label for="fullname">ชื่อ - นามสกุล *</label>
                <input type="text" id="fullname" name="fullname" placeholder="นาย สมชาย ใจดี" required>
            </div>

            <div class="form-group">
                <label for="email">อีเมลติดต่อ *</label>
                <input type="email" id="email" name="email" placeholder="example@mail.com" required>
            </div>

            <div class="form-group">
                <label for="password">รหัสผ่านสำหรับล็อกอิน *</label>
                <input type="password" id="password" name="password" placeholder="อย่างน้อย 8 ตัวอักษร" required>
            </div>

            <!-- 2. กล่องเลือกตัวเลือกเดียว (Radio: name ต้องเหมือนกัน) -->
            <div class="form-group">
                <label>เพศของคุณ</label>
                <div class="radio-group">
                    <input type="radio" id="gender-male" name="gender" value="male" checked>
                    <label for="gender-male">ชาย</label>

                    <input type="radio" id="gender-female" name="gender" value="female">
                    <label for="gender-female">หญิง</label>
                </div>
            </div>

            <!-- 3. กล่องปุ่มกดเลือกตามลิสต์ (Dropdown Select) -->
            <div class="form-group">
                <label for="course">หลักสูตรที่ต้องการเรียน</label>
                <select id="course" name="course">
                    <option value="html-css">พื้นฐาน HTML5 & CSS3</option>
                    <option value="javascript">พื้นฐาน JavaScript</option>
                    <option value="firebase">การขึ้นระบบด้วย Firebase</option>
                </select>
            </div>

            <!-- 4. กล่องกดยอมรับติ๊กเลือกได้หลายอย่าง (Checkbox) -->
            <div class="form-group checkbox-group">
                <input type="checkbox" id="accept-terms" name="terms" required>
                <label for="accept-terms">ฉันกดยอมรับข้อตกลงและนโยบายความเป็นส่วนตัวของสถาบัน</label>
            </div>

            <!-- ปุ่มกดส่งข้อมูล -->
            <button type="submit" class="btn-submit">ส่งใบสมัครเรียน</button>

        </form>
    </div>

</body>
</html>
```

### ไฟล์ CSS (`style.css`)
```css
* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background-color: #f3f4f6;
    font-family: system-ui, -apple-system, sans-serif;
    padding: 40px 20px;
    display: flex;
    justify-content: center;
}

.form-container {
    background-color: white;
    max-width: 500px;
    width: 100%;
    padding: 30px;
    border-radius: 16px;
    box-shadow: 0 10px 25px -5px rgba(0,0,0,0.05);
}

h2 {
    color: #111827;
    margin-bottom: 8px;
}

p {
    color: #6b7280;
    font-size: 0.9rem;
    margin-bottom: 24px;
}

/* การจัดวางช่องป้อนแต่ละกลุ่ม */
.form-group {
    margin-bottom: 20px;
    display: flex;
    flex-direction: column;
}

/* ป้ายกำกับตัวข้อความ */
.form-group > label {
    font-size: 0.9rem;
    font-weight: 600;
    color: #374151;
    margin-bottom: 8px;
}

/* กล่องป้อนข้อความทั่วไป */
input[type="text"],
input[type="email"],
input[type="password"],
select {
    padding: 12px 14px;
    border: 1px solid #d1d5db;
    border-radius: 8px;
    font-size: 0.95rem;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
}

/* สถานะเมื่อกดโฟกัสกล่องกรอก */
input[type="text"]:focus,
input[type="email"]:focus,
input[type="password"]:focus,
select:focus {
    border-color: #4f46e5; /* สีน้ำเงินอินดิโก */
    box-shadow: 0 0 0 3px rgba(79, 70, 229, 0.15);
}

/* จัดสไตล์กลุ่ม Radio */
.radio-group {
    display: flex;
    gap: 20px;
    align-items: center;
    padding-top: 4px;
}

.radio-group input[type="radio"] {
    width: 18px;
    height: 18px;
    cursor: pointer;
}

.radio-group label {
    font-size: 0.95rem;
    color: #4b5563;
    margin-left: -12px; /* ดึงคำเข้ามาใกล้ปุ่ม */
    cursor: pointer;
}

/* จัดสไตล์ Checkbox */
.checkbox-group {
    flex-direction: row; /* เรียงแนวนอน */
    align-items: flex-start;
    gap: 10px;
}

.checkbox-group input[type="checkbox"] {
    width: 18px;
    height: 18px;
    margin-top: 3px;
    cursor: pointer;
}

.checkbox-group label {
    font-size: 0.88rem;
    color: #4b5563;
    cursor: pointer;
}

/* ตกแต่งปุ่มกดส่ง */
.btn-submit {
    background-color: #4f46e5;
    color: white;
    font-size: 1rem;
    font-weight: 600;
    padding: 14px;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    width: 100%;
    margin-top: 10px;
    transition: background-color 0.2s;
}

.btn-submit:hover {
    background-color: #4338ca;
}
```

---

## ✍️ แบบฝึกหัดท้ายบทเรียน (Exercise)
ให้สร้างสรรค์โครงงานแบบฟอร์ม **"แบบฟอร์มส่งข้อมูลติดต่อเราพร้อมแนบลิงก์ผลงาน (Contact Form Showcase)"**:
1. ฟอร์มป้อนข้อมูลติดต่อประกอบด้วย ชื่อ, อีเมล, ลิงก์พอร์ตของตนเอง (ใช้ `<input type="url">`)
2. มีการประยุกต์ใช้ `<textarea>` สำหรับป้อนพิมพ์คำบรรยายข้อความขนาดใหญ่หัวข้อความเห็น
3. กำหนดความปลอดภัยของการส่งข้อมูลแบบ `POST`
4. มีการใช้กล่อง `<label>` เชื่อมโยงถูกต้อง และตั้งสไตล์ CSS ให้ช่องกรอกเปลี่ยนสีกรอบสวยงามยามเมื่อคลิกโฟกัสป้อนข้อมูล
