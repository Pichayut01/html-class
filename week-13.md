# สัปดาห์ที่ 13: การโต้ตอบด้วย JavaScript (Events & DOM)
**วันที่: 10 สิงหาคม**

---

## 🎯 จุดประสงค์การเรียนรู้
1. เข้าใจสถาปัตยกรรมโมเดลวัตถุของเอกสาร (Document Object Model - DOM) 
2. สามารถเข้าถึงแท็ก HTML ได้ถูกต้องผ่านคำสั่ง `document.querySelector()`
3. สามารถผูกพฤติกรรมการคลิกด้วยการสร้างตัวฟังเหตุการณ์ (Event Listeners) ได้ถูกต้อง
4. รู้วิธีเขียนสั่งแก้ไขข้อความ สไตล์ และสลับคลาส CSS บนหน้าจอได้ทันทีโดยไม่ต้องรีโหลดหน้าเว็บ

---

## 📖 ทฤษฎีและแนวคิดหลัก

### 1. DOM คืออะไร?
เมื่อเว็บเบราว์เซอร์อ่านโค้ด HTML ของเราเสร็จแล้ว มันจะสร้างโครงสร้างต้นไม้เสมือนที่เรียกว่า **DOM (Document Object Model)** ขึ้นมาในหน่วยความจำ โดยมองแต่ละแท็ก HTML เป็น "โหนด (Node)" หรือ "วัตถุ (Object)" ซึ่งมีคุณสมบัติและหน้าที่ให้สคริปต์ JavaScript สามารถสั่งการ เข้าถึง ลบ ปรับเปลี่ยน สลับสี หรือเคลื่อนย้ายตำแหน่งได้โดยตรง

---

## 🆚 ความแตกต่างของวิธีการเขียนและการรักษาความปลอดภัย

### 1. วิธีดักฟังเหตุการณ์ (Inline onclick vs Event Listener)
*   **การเขียนแบบเก่า (Inline - ไม่แนะนำ):**
    ```html
    <button onclick="showAlert()">คลิกที่นี่</button>
    ```
    *   *ข้อจำกัด:* โค้ด HTML และตรรกะ JavaScript ปะปนกัน (ขาดระเบียบ Separation of Concerns) ตรวจสอบบั๊กยาก และสามารถใส่เหตุการณ์เข้าไปได้เพียงอย่างเดียวต่อหนึ่งปุ่ม
*   **การเขียนแบบใหม่ (Event Listener - แนะนำที่สุด):**
    ```javascript
    // เขียนแยกเฉพาะในไฟล์ JS
    const myBtn = document.querySelector('#btn-alert');
    myBtn.addEventListener('click', showAlert);
    ```
    *   *ข้อดี:* โค้ด HTML สะอาด มีความเป็นระบบระเบียบสูง สามารถใส่ตัวตรวจเช็คเหตุการณ์ได้หลายคำสั่งกับปุ่มเดียว และปลอดภัยกว่าตามมาตรฐานด้านความปลอดภัย (Content Security Policy)

### 2. เปรียบเทียบ `.textContent` vs `.innerHTML` (ความปลอดภัยต่อระบบ)
*   **`.textContent` (ปลอดภัยมาก):** ใส่ข้อความดิบเพียวๆ ลงไปเท่านั้น แม้จะเขียนโค้ด HTML แนบไป ระบบจะเรนเดอร์เป็นตัวหนังสือพิมพ์ธรรมดา ไม่ทำงานเป็นโค้ด ป้องกันการถูกโจมตีผ่านช่องโหว่การใส่สคริปต์แฝงตัว (Cross-Site Scripting - XSS)
*   **`.innerHTML` (ต้องระวังสูง):** ส่งผ่านตัวหนังสือและสั่งให้เบราว์เซอร์ตีความแท็ก HTML ที่แนบไปด้วย เช่น `<strong>ข้อความหนา</strong>` หากข้อมูลนั้นรับมาจากช่องกรอกของผู้ใช้งานแปลกหน้า อาจโดนเขียนแฝงปุ่มล็อกอินปลอมหรือสคริปต์ล่วงความลับข้อมูลได้

---

## 🛠️ คู่มือปฏิบัติทีละขั้นตอน (Step-by-Step)

### ขั้นตอนที่ 1: เตรียมโค้ดสลับโหมดสีจอ
1. สร้างโฟลเดอร์ `week-13` และสร้างคู่ไฟล์ `index.html` และ `app.js`
2. สร้างปุ่มสลับโหมดหน้าจอ และตั้งรหัสระบุพิกัดเป้าหมาย:
    ```html
    <button id="theme-toggle">สลับเป็นโหมดกลางคืน</button>
    ```

### ขั้นตอนที่ 2: ดักจับและเขียนสั่งการใน JavaScript
1. ค้นหาปุ่มโดยใช้คำสั่ง `document.querySelector('#theme-toggle')`
2. ผูกฟังก์ชันตรวจหาพฤติกรรมคลิกตัวแปรปุ่ม
3. เขียนสั่งการทำงานร่วมกับ `.classList.toggle('dark-mode')` บนแท็ก `<body>` เพื่อเปิดปิดคลาส

---

## 📝 ตัวอย่างโค้ดฉบับสมบูรณ์

### ไฟล์ HTML (`index.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ระบบสลับโหมดกลางวัน/กลางคืน</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="box-container">
        <h1 id="main-title">โหมดปกติ (กลางวัน)</h1>
        <p>คุณสามารถกดปุ่มด้านล่างเพื่อสลับสไตล์การตกแต่งสีหน้ากระดาษด้วยการทำงานของ DOM และ Event ใน JavaScript</p>
        
        <!-- ปุ่มหลักที่ใช้สั่งงาน -->
        <button id="theme-btn">สลับเป็นโหมดกลางคืน 🌙</button>
    </div>

    <script src="app.js"></script>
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
    background-color: #ffffff;
    color: #1e293b;
    font-family: system-ui, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    transition: background-color 0.3s, color 0.3s; /* สลับสีให้นุ่มนวล */
}

/* คลาสที่จะสลับเปิดปิดผ่าน JavaScript */
body.dark-mode {
    background-color: #0f172a; /* มืดเข้ม */
    color: #f1f5f9;
}

.box-container {
    text-align: center;
    max-width: 400px;
    padding: 24px;
    border: 1px solid #e2e8f0;
    border-radius: 12px;
}

body.dark-mode .box-container {
    border-color: #334155;
}

h1 {
    font-size: 1.75rem;
    margin-bottom: 12px;
}

p {
    font-size: 0.95rem;
    color: #64748b;
    margin-bottom: 24px;
}

body.dark-mode p {
    color: #94a3b8;
}

/* ตกแต่งปุ่ม */
button {
    background-color: #3b82f6;
    color: white;
    border: none;
    padding: 12px 24px;
    font-size: 1rem;
    font-weight: 600;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.2s, transform 0.1s;
}

button:hover {
    background-color: #2563eb;
}

button:active {
    transform: scale(0.98); /* ยุบตัวลงเล็กน้อยเมื่อกดเพื่อเพิ่มสัมผัสตอบสนองที่ดี */
}

/* เปลี่ยนสีปุ่มเมื่อเปลี่ยนโหมด */
body.dark-mode button {
    background-color: #eab308; /* ส้มเหลืองดวงอาทิตย์ */
    color: #0f172a;
}

body.dark-mode button:hover {
    background-color: #ca8a04;
}
```

### ไฟล์ JavaScript (`app.js`)
```javascript
// 1. ดักจับอ้างอิงของวัตถุบนหน้าเว็บ
const themeButton = document.querySelector('#theme-btn');
const pageTitle = document.querySelector('#main-title');
const bodyElement = document.body;

// 2. ฟังก์ชันหลักที่จะสั่งงานเมื่อมีการคลิก
const toggleTheme = () => {
    // สลับคลาส 'dark-mode' บน body (ถ้ามีอยู่จะลบออก ถ้าไม่มีจะแอดใส่ให้)
    bodyElement.classList.toggle('dark-mode');
    
    // 3. ตรวจเช็คสถานะปัจจุบันของเพจเพื่อเปลี่ยนตัวหนังสืออธิบายแบบปลอดภัย (.textContent)
    if (bodyElement.classList.contains('dark-mode')) {
        pageTitle.textContent = "โหมดกลางคืน (มืดสนิท)";
        themeButton.textContent = "สลับเป็นโหมดกลางวัน ☀️";
    } else {
        pageTitle.textContent = "โหมดปกติ (กลางวัน)";
        themeButton.textContent = "สลับเป็นโหมดกลางคืน 🌙";
    }
};

// 4. ผูกตัวดักฟังเหตุการณ์การคลิก (Event Listener) แทนการเขียน Inline onclick
themeButton.addEventListener('click', toggleTheme);
```

---

## ✍️ แบบฝึกหัดท้ายบทเรียน (Exercise)
ให้พัฒนาหน้าเพจ **"เครื่องปรับฟอนต์อักษรเพิ่มลดความสูง (Interactive Font Resizer)"**:
1. สร้างปุ่มสองปุ่ม: "เพิ่มขนาดอักษร (+)" และ "ลดขนาดอักษร (-)"
2. สร้างกล่องข้อความย่อหน้าสำหรับอ่านบทความความยาว 3 บรรทัด
3. เขียนสคริปต์ JavaScript ดักจับการคลิกปุ่มแต่ละปุ่ม:
    *   เมื่อกดปุ่มเพิ่มขนาดอักษร ให้สคริปต์แก้ไขคุณสมบัติ `.style.fontSize` ของแท็กกล่องบทความเพื่อเพิ่มขนาดขึ้นครั้งละ `2px`
    *   เมื่อกดปุ่มลดขนาดอักษร ให้ปรับระดับขนาดอักษรลดลงครั้งละ `2px`
4. ห้ามเขียนฟังก์ชันด้วยแอตทริบิวต์ `onclick` บนแท็ก HTML โดยเด็ดขาด ให้ระบุตัวดักเหตุการณ์อย่างถูกวิธีในสคริปต์แยกไฟล์
