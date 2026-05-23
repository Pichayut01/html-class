# สัปดาห์ที่ 6: การสร้างการเชื่อมโยง (Hyperlinks)
**วันที่: 22 มิถุนายน**

---

## 🎯 จุดประสงค์การเรียนรู้
1. เข้าใจกลไกการสร้างไฮเปอร์ลิงก์ (Hyperlinks) เพื่อเชื่อมโยงเนื้อหาต่างๆ บนเว็บไซต์
2. สามารถใช้แท็ก `<a>` ร่วมกับแอตทริบิวต์ `href`, `target`, `download` ได้อย่างคล่องแคล่ว
3. รู้วิธีการทำลิงก์ประเภทต่างๆ ทั้ง ลิงก์ภายใน (Internal), ภายนอก (External) และการกระโดดไปยังจุดต่างๆ บนหน้าเพจเดียวกัน (Anchor Links)
4. เข้าใจประเด็นความปลอดภัยในการเปิดแท็บใหม่ด้วย `target="_blank"`

---

## 📖 ทฤษฎีและแนวคิดหลัก

### 1. ลิงก์ทำงานอย่างไรในระดับเบราว์เซอร์?
แท็ก `<a>` (ย่อมาจาก Anchor - สมอเรือ) ใช้เพื่อระบุจุดปลายทางที่ผู้ใช้สามารถกดเพื่อย้ายหน้ากระดาษไปยังจุดอื่น โดยมีแอตทริบิวต์หัวใจหลักคือ `href` (Hypertext Reference) ซึ่งรับค่าเป็นปลายทางไม่ว่าจะเป็น URL หน้าเว็บอื่น ไฟล์ดาวน์โหลด หรือตำแหน่งพิกัดเฉพาะเจาะจง

---

## 🆚 ความแตกต่างของประเภทลิงก์และการเขียนโค้ด

### 1. การเขียนประเภทลิงก์แบบต่างๆ
| ประเภทลิงก์ | ตัวอย่างค่า `href` | วิธีการนำไปใช้งาน |
| :--- | :--- | :--- |
| **ลิงก์ภายนอก (External)** | `href="https://google.com"` | ลิงก์ออกไปยังเว็บไซต์อื่นนอกระบบของเรา ต้องเขียนโปรโตคอล `https://` เสมอ |
| **ลิงก์ภายใน (Internal)** | `href="about.html"` | ลิงก์ย้ายไปยังหน้าเพจอื่นภายในโครงสร้างโฟลเดอร์เดียวกันของเราเอง |
| **ลิงก์สมอเรือ (Anchor)** | `href="#contact-section"` | ลิงก์แบบย่อลงมาด้านล่าง (Jump Link) บนหน้าเพจเดียวกัน โดยระบุค่าไอดีปลายทาง |
| **ลิงก์ติดต่อตรง (Contact)** | `href="mailto:test@mail.com"`<br>`href="tel:+66812345678"` | ลิงก์สั่งเบราว์เซอร์ให้เปิดแอปพลิเคชันส่งอีเมลหลัก หรือกดโทรออกในโทรศัพท์มือถือ |

### 2. ทำไมต้องใช้ `rel="noopener noreferrer"` ร่วมกับ `target="_blank"`?
*   **เมื่อเขียนแค่ `target="_blank"` (เปิดแท็บใหม่):** เพจปลายทางที่ถูกเปิดใหม่จะมีสิทธิ์ในการย้อนกลับมาควบคุมแท็บเดิมผ่านสคริปต์ย้อนกลับ (`window.opener`) ซึ่งแฮกเกอร์อาจเปลี่ยนเส้นทางหน้าเว็บเดิมของเราไปสู่หน้าเว็บปลอม (Phishing Page) เพื่อขโมยรหัสผ่านได้ (เรียกว่าช่องโหว่ Tabnabbing)
*   **การแก้ไขที่ปลอดภัย:** ทุกครั้งที่เขียน `target="_blank"` ให้ใส่แอตทริบิวต์ `rel="noopener noreferrer"` เสมอ เพื่อตัดขาดสิทธิ์การควบคุมย้อนกลับของเพจปลายทาง

---

## 🛠️ คู่มือปฏิบัติทีละขั้นตอน (Step-by-Step)

### ขั้นตอนที่ 1: เตรียมไฟล์หลายหน้าเพื่อลิงก์ภายใน
1. ในโฟลเดอร์งานสร้างไฟล์ 2 ไฟล์: `index.html` (หน้าแรก) และ `contact.html` (หน้าติดต่อ)
2. เขียนโครงสร้างเริ่มต้น HTML ในทั้งสองไฟล์

### ขั้นตอนที่ 2: สร้างเมนูการนำทาง (Navigation Bar)
1. ในส่วนบนสุดของทั้งสองไฟล์ สร้างแท็ก `<nav>` สำหรับวางเมนูหลัก
2. ใน `index.html` เขียนลิงก์ไปหาหน้าติดต่อ: `<a href="contact.html">ติดต่อเรา</a>`
3. ใน `contact.html` เขียนลิงก์เพื่อย้อนกลับมาหน้าแรก: `<a href="index.html">กลับหน้าแรก</a>`

### ขั้นตอนที่ 3: ออกแบบลิงก์สมอเรือ (Anchor Links) ในหน้ายาว
1. ในหน้าแรก `index.html` ให้เพิ่มส่วนของเนื้อหาที่มีความสูงจำนวนมาก เช่น บริการของเรา ประวัติเรา โดยระบุแอตทริบิวต์ `id` ที่กล่องปลายทาง เช่น `<div id="services">`
2. สร้างลิงก์ด้านบนสุดระบุปลายทางเป็นไอดีนั้นๆ: `<a href="#services">ไปดูสเปกบริการ</a>`

---

## 📝 ตัวอย่างโค้ดฉบับสมบูรณ์

### ไฟล์ HTML หน้าแรก (`index.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>พอร์ตโฟลิโอส่วนตัว</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- 1. เมนูการนำทางหลัก (Navigation Bar) -->
    <nav class="navbar">
        <a href="#home" class="nav-brand">MyPortfolio</a>
        <div class="nav-links">
            <a href="#about">ประวัติ</a>
            <a href="#projects">ผลงาน</a>
            <a href="contact.html">ติดต่อเรา (หน้าอื่น)</a>
        </div>
    </nav>

    <!-- 2. ส่วนเนื้อหาหลักยาวๆ เพื่อทดสอบ Anchor Links -->
    <section id="home" class="section hero">
        <h1>ยินดีต้อนรับสู่พอร์ตโฟลิโอของฉัน</h1>
        <p>คุณสามารถกดศึกษาข้อมูลหรือดาวน์โหลดเอกสารประวัติได้ด้านล่าง</p>
        <!-- ลิงก์ดาวน์โหลดไฟล์ -->
        <a href="assets/resume.pdf" download class="btn-download">ดาวน์โหลดใบสมัครงาน (PDF)</a>
    </section>

    <section id="about" class="section bg-light">
        <h2>เกี่ยวกับตัวฉัน</h2>
        <p>ฉันคือนักพัฒนาเว็บไซต์มือใหม่ที่ตั้งใจสร้างสรรค์โค้ดที่สะอาดและสวยงาม...</p>
    </section>

    <section id="projects" class="section">
        <h2>ผลงานเด่นที่ผ่านมา</h2>
        <p>รับชมโค้ดต้นฉบับบนคลาวด์ภายนอกได้ที่ลิงก์ที่ปลอดภัยด้านล่าง:</p>
        <!-- ลิงก์ภายนอกอย่างปลอดภัย -->
        <a href="https://github.com" target="_blank" rel="noopener noreferrer" class="link-external">ไปที่ GitHub ของฉัน (เปิดแท็บใหม่)</a>
    </section>

</body>
</html>
```

### ไฟล์ HTML หน้าติดต่อ (`contact.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ติดต่อฉัน</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="contact-card">
        <h1>ช่องทางติดต่อ</h1>
        <p>สามารถกดที่ช่องทางติดต่อด้านล่างเพื่อทำการส่งอีเมลหรือโทรออกได้ทันที</p>
        
        <div class="contact-links">
            <!-- ลิงก์ส่งอีเมลและโทรศัพท์ -->
            <a href="mailto:myname@gmail.com" class="contact-item mail">อีเมล: myname@gmail.com</a>
            <a href="tel:+66812345678" class="contact-item tel">เบอร์โทรศัพท์: 081-234-5678</a>
        </div>

        <hr>
        <!-- ลิงก์เชื่อมโยงย้อนกลับหน้าแรก -->
        <a href="index.html" class="link-back">← ย้อนกลับไปหน้าพอร์ตหลัก</a>
    </div>

</body>
</html>
```

### ไฟล์ CSS สำหรับตกแต่งลิงก์ (`style.css`)
```css
/* การตกแต่งและรีเซ็ตสากล */
html {
    scroll-behavior: smooth; /* สั่งให้การคลิก Anchor Link เป็นแบบเลื่อนนุ่มนวล ไม่กระตุกหักดิบ */
}

body {
    margin: 0;
    font-family: system-ui, sans-serif;
    color: #333;
}

/* ตกแต่งแถบ Navbar */
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    background-color: #2c3e50;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 30px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    z-index: 1000;
}

.navbar a {
    color: #ecf0f1;
    text-decoration: none; /* ลบเส้นใต้ลิงก์เริ่มต้นของเบราว์เซอร์ */
    margin-left: 20px;
    font-weight: 500;
    transition: color 0.2s;
}

.navbar a:hover {
    color: #3498db; /* เปลี่ยนสีลิงก์เมื่อเมาส์ชี้ผ่าน */
}

.nav-brand {
    font-weight: 700 !important;
    font-size: 1.25rem;
    margin-left: 0 !important;
}

/* ส่วนของเนื้อหาแต่ละบท */
.section {
    padding: 100px 30px 80px; /* เพิ่ม padding บนเพื่อให้เนื้อหาไม่จมหายไปใต้ Navbar ที่เป็น Fixed */
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

.bg-light {
    background-color: #f8f9fa;
}

/* ตกแต่งปุ่มดาวน์โหลด */
.btn-download {
    display: inline-block;
    background-color: #e67e22;
    color: white;
    text-decoration: none;
    padding: 12px 24px;
    border-radius: 30px;
    margin-top: 20px;
    font-weight: bold;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    transition: transform 0.2s, background-color 0.2s;
}

.btn-download:hover {
    background-color: #d35400;
    transform: translateY(-2px);
}

/* สไตล์การ์ดติดต่อ */
.contact-card {
    max-width: 400px;
    margin: 100px auto;
    padding: 30px;
    border: 1px solid #ddd;
    border-radius: 12px;
    text-align: center;
}

.contact-links a {
    display: block;
    margin: 10px 0;
    padding: 12px;
    background-color: #34495e;
    color: white;
    text-decoration: none;
    border-radius: 6px;
}

.contact-links a:hover {
    background-color: #2c3e50;
}

.link-back {
    color: #3498db;
    text-decoration: none;
    font-weight: 500;
    display: inline-block;
    margin-top: 15px;
}
```

---

## ✍️ แบบฝึกหัดท้ายบทเรียน (Exercise)
ให้จำลองระบบเว็บไซต์ร้านค้า 1 หน้าเพจ:
1. ออกแบบส่วนหัวที่มีแถบนำทาง (Navbar) ลิงก์สมอเรือไปยังหัวข้อ: "สินค้าแนะนำ" และ "ที่ตั้งร้านค้า"
2. ในปุ่มหัวข้อ "สินค้าแนะนำ" ให้มีปุ่มย่อยสำหรับสั่งซื้อสินค้า ซึ่งเมื่อคลิกจะลิงก์ออกไปยังเว็บไซต์ภายนอกแบบปลอดภัย (`rel="noopener noreferrer"` เปิดแท็บใหม่)
3. ในหัวข้อ "ที่ตั้งร้านค้า" ให้มีเบอร์ติดต่อสอบถามข้อมูลการเดินทาง ซึ่งผู้ใช้สามารถคลิกบนมือถือแล้วกดโทรออกได้ทันที (`tel:`)
4. ตกแต่งสีสันของลิงก์ให้นุ่มนวลสบายตา และใช้คุณสมบัติ `scroll-behavior: smooth` ร่วมด้วย
