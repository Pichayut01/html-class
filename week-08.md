# สัปดาห์ที่ 8: CSS Layout ขั้นสูง (Positioning, Float, Display)
**วันที่: 6 กรกฎาคม**

---

## 🎯 จุดประสงค์การเรียนรู้
1. เข้าใจกลไกการไหลของกล่องข้อมูล (Document Flow) ด้วยคุณสมบัติ `display` รูปแบบต่างๆ
2. สามารถควบคุมระบบพิกัดตำแหน่งกล่องข้อความด้วย `position` (Relative, Absolute, Fixed, Sticky) ได้อย่างแม่นยำ
3. รู้วิธีการจัดลำดับการซ้อนทับภาพในแนวลึกด้วย `z-index`

---

## 📖 ทฤษฎีและแนวคิดหลัก

### 1. ทำความเข้าใจคุณสมบัติ `display`
ค่าการจัดแสดง (Display) จะกำหนดวิธีที่เบราว์เซอร์จัดการพฤติกรรมรูปทรงกล่องของแท็กแต่ละตัว:
*   **display: block:** แท็กจะทำตัวเป็นบล็อกเดี่ยวครอบเต็มความกว้างหน้าจอเสมอ บังคับขึ้นบรรทัดใหม่ทุกครั้ง และสามารถปรับกว้าง-สูงได้ปกติ เช่น `<div>`, `<p>`, `<h1>`
*   **display: inline:** แท็กจะลื่นไหลไปตามตัวหนังสือในบรรทัดเดียวกัน ไม่ยอมขึ้นบรรทัดใหม่ และ **ไม่สามารถ** ปรับความกว้าง สูง หรือขอบบน-ล่างได้ เช่น `<span>`, `<strong>`, `<a>`
*   **display: inline-block:** เป็นลูกผสม คือวางเรียงต่อในบรรทัดเดียวกันได้เหมือน inline แต่สามารถตั้งค่ากว้าง สูง padding และ margin ได้สมบูรณ์เหมือน block
*   **display: none:** ซ่อนองค์ประกอบนั้นออกไปจากหน้าจอโดยสิ้นเชิง เสมือนไม่เคยมีแท็กนั้นอยู่บนหน้าเว็บเลย

---

## 🆚 ความแตกต่างของระบบพิกัด (CSS Positioning)

ระบบพิกัด (`position`) ช่วยให้เราสามารถดึงแท็กออกจากกลไกการจัดเรียงปกติของเบราว์เซอร์แล้วนำไปวางพิกัดใดก็ได้บนหน้าจอ โดยทำงานร่วมกับค่าพิกัด `top`, `right`, `bottom`, `left`:

| ค่าพิกัด | พฤติกรรมกล่อง | กล่องใช้อะไรเป็นเกณฑ์อ้างอิง? | ตัวอย่างการใช้งาน |
| :--- | :--- | :--- | :--- |
| **static** *(เริ่มต้น)* | เรียงตามลำดับโครงสร้าง HTML ปกติ ไม่สนใจค่า top/right/bottom/left | ไม่มีเกณฑ์อ้างอิงพิกัด | เลย์เอาต์ข้อความทั่วไป |
| **relative** | วางเรียงปกติ แต่สามารถระบุขยับตำแหน่งเบี่ยงเบนจากจุดตั้งต้นของตัวเองได้ | อ้างอิงจากตำแหน่งปกติของตัวมันเองตอนแรกสุด | ใช้เป็น "แม่แบบ" เพื่อให้ลูกที่เป็น absolute มาเกาะตำแหน่ง |
| **absolute** | ดึงลอยหลุดออกจากโครงสร้างหน้าเว็บปกติ ไม่กินพื้นที่เพื่อนร่วมหน้าจอ | อ้างอิงจากกล่องแม่ตัวที่ใกล้ที่สุดที่เป็น `position: relative/absolute/fixed` (หากไม่มีจะอ้างอิงขอบหน้าจอหลัก) | ป้ายแท็กโปรโมชันลดราคาที่ติดทับมุมรูปสินค้า |
| **fixed** | ดึงลอยหลุดและตรึงแน่นอยู่ตำแหน่งเดิมบนขอบหน้าจอตลอดเวลาแม้ว่าจะเลื่อนเมาส์ลงล่าง | อ้างอิงจากขอบหน้าต่างเบราว์เซอร์ (Viewport) เสมอ | แถบเมนูด้านบนเว็บที่เลื่อนตามตัว, ปุ่มกดแชทมุมขวาล่าง |
| **sticky** | ผสมผสานระหว่าง relative (ขยับไหลตามสกรอล) และ fixed (ตรึงตำแหน่งเมื่อถึงพิกัดที่ระบุ) | อ้างอิงตำแหน่งปกติจนกระทั่งขอบเลื่อนชนหน้าจอจะอ้างอิงขอบเบราว์เซอร์ | หัวตารางตารางเรียน หรือเมนูข้างที่ตรึงค้างไว้ตอนอ่านบทความยาวๆ |

---

## 🛠️ คู่มือปฏิบัติทีละขั้นตอน (Step-by-Step)

### ขั้นตอนที่ 1: การสร้างป้ายสติกเกอร์โปรโมชันแบบ Absolute
1. สร้างโฟลเดอร์ `week-08` และสร้างคู่ไฟล์ `index.html` และ `style.css`
2. สร้างกล่องการ์ดสินค้าสินค้า โดยประกาศเป็น `.product-card` และตั้งสไตล์เป็น `position: relative;`
3. ด้านในกล่อง ให้เพิ่มแท็กป้ายลดราคา `.badge-sale` และระบุสไตล์เป็น `position: absolute;`
4. ตั้งค่าให้ป้ายเกาะมุมบนซ้ายโดยใช้ `top: 10px; left: 10px;`

### ขั้นตอนที่ 2: ตั้งค่า z-index เพื่อควบคุมความลึกในการซ้อนทับ
เมื่อเราดึงสไตล์ให้กลอยลอยขึ้นมา (ด้วย absolute/fixed) อาจเกิดการทับซ้อนกันจนมองไม่เห็น
*   ใช้ `z-index: [ตัวเลข]` ในการกำหนดชั้นความลึก ยิ่งเลขมากจะอยู่ด้านหน้าสุด เช่น เมนูแถบบนสุดควรใส่ `z-index: 100` เพื่อให้อยู่ทับบนเนื้อหาหลัก

---

## 📝 ตัวอย่างโค้ดฉบับสมบูรณ์

### ไฟล์ HTML (`index.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ตัวอย่างการจัดตำแหน่ง CSS Layout</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- 1. แถบเมนูด้านบนที่ตรึงติดจอ (Fixed Navigation) -->
    <nav class="sticky-nav">
        <h2>ร้านค้าออนไลน์ของฉัน</h2>
    </nav>

    <div class="content-wrapper">
        <!-- 2. การ์ดสินค้าที่มีป้ายลอยอยู่ข้างใน (Relative Container + Absolute Badge) -->
        <div class="product-card">
            <span class="badge-sale">ลดราคา 20%</span>
            <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30" alt="นาฬิกาสุดหรู" class="product-image">
            <div class="product-info">
                <h3>นาฬิกาข้อมือหรูหรา</h3>
                <p class="price">4,500 บาท</p>
            </div>
        </div>
    </div>

    <!-- 3. ปุ่มติดต่อแชทขวาล่างแบบขยับตามจอ (Fixed Contact Button) -->
    <a href="tel:0812345678" class="btn-chat-fixed">📞 โทรติดต่อเจ้าหน้าที่</a>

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
    background-color: #f1f5f9;
    font-family: system-ui, sans-serif;
    padding-bottom: 100px; /* เพิ่มระยะด้านล่างไม่ให้ข้อความจมปุ่มโทรศัพท์ */
}

/* 1. จัดสไตล์เมนูด้านบนให้ตรึงค้าง (Sticky Navigation) */
.sticky-nav {
    position: sticky;
    top: 0;
    background-color: #0f172a;
    color: white;
    padding: 15px;
    text-align: center;
    z-index: 100; /* ให้อยู่สูงกว่าเนื้อหาการ์ดเสมอตอนสกรอลผ่าน */
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

/* พื้นที่แสดงผลการ์ดสินค้า */
.content-wrapper {
    display: flex;
    justify-content: center;
    padding: 60px 20px;
}

/* 2. การ์ดสินค้า (แม่แบบอ้างอิงพิกัด) */
.product-card {
    background-color: white;
    width: 280px;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    
    position: relative; /* สำคัญ: ต้องประกาศเพื่อจำกัดขอบเขตไม่ให้ Absolute ลูกหลุดลอยออกนอกการ์ด */
}

.product-image {
    width: 100%;
    height: 200px;
    object-fit: cover; /* จัดภาพให้พอดีกล่องรูปทรง */
    display: block;
}

/* ป้ายลดราคา (Absolute ลูกที่มาเกาะขอบการ์ด) */
.badge-sale {
    position: absolute; /* หลุดลอยออกจากลูปปกติ */
    top: 12px;
    left: 12px;
    background-color: #ef4444; /* แดงสด */
    color: white;
    font-size: 0.75rem;
    font-weight: bold;
    padding: 6px 12px;
    border-radius: 20px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.15);
}

.product-info {
    padding: 20px;
}

.product-info h3 {
    font-size: 1.1rem;
    color: #1e293b;
    margin-bottom: 8px;
}

.price {
    color: #10b981; /* เขียว */
    font-weight: bold;
}

/* 3. ปุ่มโทรติดต่อลอยมุมขวาล่าง (Fixed Button) */
.btn-chat-fixed {
    position: fixed; /* ตรึงติดกรอบหน้าต่างเบราว์เซอร์ */
    bottom: 24px;
    right: 24px;
    background-color: #3b82f6;
    color: white;
    text-decoration: none;
    padding: 14px 24px;
    border-radius: 50px;
    font-weight: bold;
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
    z-index: 99; /* สูงกว่าสไตล์บทความปกติ */
    transition: transform 0.2s;
}

.btn-chat-fixed:hover {
    transform: scale(1.05);
}
```

---

## ✍️ แบบฝึกหัดท้ายบทเรียน (Exercise)
ให้สร้างสรรค์โครงงานหน้าเว็บ **"โปรไฟล์ผู้พัฒนาระบบพร้อมไอคอนสถานะการทำงาน (Developer Status Card)"**:
1. สร้างแถบเมนูด้านบนเว็บแบบตรึงตามขอบบนหน้าจอ (`sticky`)
2. สร้างการ์ดข้อมูลส่วนตัวผู้เรียน โดยมี **"จุดสีเขียวกลมๆ แสดงสถานะ Online"** เกาะอยู่ที่มุมล่างขวาของรูปโปรไฟล์ตัวท่านเอง (ใช้เทคนิค `position: relative` ครอบรูป และ `position: absolute` วางตำแหน่งจุดเขียว)
3. ตกแต่งด้วย CSS ให้ดูหรูหรา และเขียนข้อความอธิบายการเรียนรู้ของท่านอย่างตั้งใจ
4. กำหนดให้ปุ่มส่งอีเมลอยู่ที่ขอบล่างขวาของเบราว์เซอร์แบบไม่ขยับหนีไปไหน (`fixed`)
