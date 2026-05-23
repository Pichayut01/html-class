# สัปดาห์ที่ 10: การออกแบบ Layout ด้วย Semantic HTML
**วันที่: 20 กรกฎาคม**

---

## 🎯 จุดประสงค์การเรียนรู้
1. เข้าใจโครงสร้างการวางเลย์เอาต์หน้าเพจระดับโครงกระดูกโดยใช้แท็กโครงสร้าง HTML5 Semantic Elements
2. สามารถแยกแยะความแตกต่างและเลือกใช้งานแท็กจัดส่วนเพจต่างๆ ได้อย่างเป็นระบบ
3. รู้วิธีการจัดหมวดหมู่หน้าเว็บเพื่อส่งผลต่อคะแนน SEO (Search Engine Optimization) และการเข้าถึงข้อมูลของโปรแกรมอ่านหน้าจอ (Screen Reader)

---

## 📖 ทฤษฎีและแนวคิดหลัก

### 1. ทำไมต้องใช้ Semantic HTML ในการจัด Layout?
ในยุคก่อน HTML5 นักพัฒนาจะสร้างเลย์เอาต์ทั้งหมดโดยการเขียนแท็ก `<div>` ซ้อนๆ กันแล้วตั้งชื่อคลาสบอกตำแหน่ง เช่น `<div class="header">`, `<div class="footer">` (เรียกว่าปัญหา **"Div Soup"**) 
*   **ปัญหา:** เบราว์เซอร์และบ็อทค้นหาข้อมูล (เช่น Googlebot) ไม่เข้าใจลึกซึ้งว่าข้อมูลส่วนใดเป็นเนื้อหาหลักหรือเมนูนำทาง เพราะทุกอย่างถูกระบุเป็น `<div>` เหมือนกันหมด
*   **การแก้ไขของ HTML5:** นำเสนอแท็กเฉพาะที่ทำหน้าที่แสดงตัวตนของพื้นที่ชัดเจนโดยตรง ทำให้โครงสร้างโค้ดสื่อสารความหมายด้วยตัวเอง (Semantic)

---

## 🆚 ความแตกต่างของแท็กจัด Layout หลัก

นี่คือกลุ่มแท็กจัด Layout หลักที่นำมาทดแทน `<div>` แบบเดิม:

| แท็ก HTML5 | หน้าที่การจัดแสดงข้อมูล | ความแตกต่างและข้อสังเกต |
| :--- | :--- | :--- |
| **`<header>`** | ส่วนหัวของหน้าเว็บหรือส่วนหัวของบทความย่อย | จัดเก็บโลโก้ ชื่อเว็บ สโลแกน หรือข้อมูลการเปิดบทความ |
| **`<nav>`** | แถบลิสต์เมนูการนำทางหลัก (Navigation) | มีไว้สำหรับเมนูเชื่อมโยงหลักๆ เท่านั้น ไม่จำเป็นต้องใส่ลิงก์สัพเพเหระทั้งหมดลงไป |
| **`<main>`** | ข้อมูลและเนื้อหาหลักที่เป็นจุดเด่นที่สุดของหน้าเว็บ | **มีได้เพียง 1 แท็กต่อหน้าเพจเท่านั้น** ห้ามมีซ้ำสองจุดในหน้าเดียวกัน |
| **`<section>`** | กลุ่มเนื้อหาที่มีความเกี่ยวข้องกันเชิงตรรกะหรือหัวข้อ | ต้องมีชื่อหัวข้อกำกับข้างในเสมอ เช่น ส่วนบริการเสริม, ส่วนแนะนำสมาชิก |
| **`<article>`** | เนื้อหาบทความที่เป็นตัวของตัวเอง สามารถนำไปแชร์ต่อหน้าอื่นได้เดี่ยวๆ | เช่น โพสต์ข่าวสาร, บทความบล็อก, คอมเมนต์โพสต์ |
| **`<aside>`** | เนื้อหาแถบข้างที่ไม่ใช่เนื้อหาหลักแต่เกี่ยวข้องกันทางอ้อม | เช่น แบนเนอร์โฆษณา, บทความแนะนำล่าสุด, ข้อมูลโปรไฟล์ผู้เขียนข้างบทความ |
| **`<footer>`** | ส่วนท้ายล่างสุดของหน้าเว็บหรือบล็อก | ใช้เก็บข้อมูลลิขสิทธิ์ (Copyright), ลิงก์นโยบายความเป็นส่วนตัว, ช่องทางติดต่อย่อย |

---

## 🛠️ คู่มือปฏิบัติทีละขั้นตอน (Step-by-Step)

### ขั้นตอนที่ 1: เลิกเขียน Div Soup หันมาเขียน Semantic Outline
1. สร้างโฟลเดอร์ `week-10` และสร้างคู่ไฟล์ `index.html` และ `style.css`
2. แทนที่จะเขียนกล่องนอกสุดด้วย `<div>` ให้เขียนเรียงลำดับชั้นโครงร่างตามหลัก Semantic ดังนี้:
```html
<body>
    <header>
        <nav><!-- เมนู --></nav>
    </header>
    
    <main>
        <article><!-- เนื้อหาหลัก --></article>
        <aside><!-- แถบโฆษณาข้าง --></aside>
    </main>
    
    <footer><!-- ลิขสิทธิ์ --></footer>
</body>
```

### ขั้นตอนที่ 2: วางแผน CSS สำหรับแบ่งคอลัมน์ซ้ายขวา (Main & Aside)
เราจะจัดเรียงเนื้อหา `<main>` โดยให้บทความ (`<article>`) อยู่ซ้าย และแถบข้าง (`<aside>`) อยู่ขวา ด้วยการประยุกต์ใช้ Flexbox แบบยืดหยุ่น:
```css
main {
    display: flex;
    gap: 20px; /* ระยะห่างช่องว่างตรงกลางระหว่างสองกล่อง */
}
article {
    flex: 3; /* กว้าง 3 ส่วน (ขนาดใหญ่) */
}
aside {
    flex: 1; /* กว้าง 1 ส่วน (แถบข้างแคบๆ) */
}
```

---

## 📝 ตัวอย่างโค้ดฉบับสมบูรณ์

### ไฟล์ HTML (`index.html`)
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>หน้าแรกบล็อกข่าวสารเทคโนโลยี</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- 1. ส่วนหัวเว็บไซต์ -->
    <header class="site-header">
        <h1>TechDaily Blog</h1>
        <p>อัปเดตข่าวสารไอทีและเว็บเทคโนโลยีทุกวัน</p>
        <!-- เมนูนำทาง -->
        <nav class="main-nav">
            <a href="#">หน้าแรก</a>
            <a href="#">บทความ</a>
            <a href="#">เกี่ยวกับเรา</a>
        </nav>
    </header>

    <!-- 2. พื้นที่เนื้อหาหลักของหน้าเพจ -->
    <main class="main-content">
        
        <!-- บทความหลัก -->
        <article class="blog-post">
            <header>
                <h2>เริ่มต้นเขียนโปรแกรมเว็บเบสด้วย HTML5 & CSS3</h2>
                <p class="post-meta">เขียนโดย: แอดมินแจ็ค | เมื่อ: <time datetime="2026-05-23">23 พ.ค. 2026</time></p>
            </header>
            <p>การเขียนเว็บไซต์ในยุคปัจจุบันมีความก้าวหน้าไปมาก เทคโนโลยี HTML5 มุ่งเน้นการจัดโครงสร้างแบบสื่อความหมายเพื่อพัฒนาคะแนนการแสดงผลค้นหาให้เหมาะสม และทำให้บ็อทสแกนเข้าใจง่ายขึ้น...</p>
            <p>เมื่อเราเข้าใจหลักการออกแบบเลย์เอาต์ด้วยโครงสร้างที่ถูกต้อง เราจะสามารถเขียน CSS ตกแต่งต่อยอดให้ดูมีมิติและจัดเรียงคอลัมน์ได้อย่างยืดหยุ่นสบายตา</p>
        </article>

        <!-- แถบข้างเนื้อหาย่อย -->
        <aside class="sidebar">
            <div class="widget">
                <h3>ผู้เขียนบทความ</h3>
                <p>แจ็ค ยินดีต้อนรับสู่สังคมของนักเขียนโค้ดและพัฒนาโปรแกรมระดับอาชีพ</p>
            </div>
            <div class="widget">
                <h3>บทความแนะนำ</h3>
                <ul>
                    <li><a href="#">พื้นฐานระบบสี HSL</a></li>
                    <li><a href="#">วิธีการตั้งค่าเซิร์ฟเวอร์คลาวด์</a></li>
                </ul>
            </div>
        </aside>

    </main>

    <!-- 3. ส่วนท้ายเว็บไซต์ -->
    <footer class="site-footer">
        <p>&copy; 2026 TechDaily Blog. สงวนลิขสิทธิ์ทุกประการ.</p>
        <p>สนับสนุนการเรียนรู้การเขียนเว็บแบบประณีต</p>
    </footer>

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
    background-color: #f8fafc;
    font-family: system-ui, sans-serif;
    color: #334155;
    line-height: 1.6;
}

/* ส่วนหัวเพจ */
.site-header {
    background-color: #1e293b;
    color: white;
    padding: 30px 20px;
    text-align: center;
}

.site-header h1 {
    font-size: 2.2rem;
    margin-bottom: 6px;
}

.site-header p {
    color: #94a3b8;
    margin-bottom: 20px;
}

/* ลิงก์เมนูนำทาง */
.main-nav a {
    color: #38bdf8;
    text-decoration: none;
    margin: 0 12px;
    font-weight: 500;
}

.main-nav a:hover {
    text-decoration: underline;
}

/* การจัดวางแบ่งพื้นที่บทความซ้ายขวาในส่วนหลัก */
.main-content {
    max-width: 1000px;
    margin: 30px auto;
    padding: 0 20px;
    
    display: flex;
    gap: 30px; /* เว้นระยะตรงกลางระว่างซ้ายขวา */
}

/* ส่วนของบทความซ้ายมือ (กว้างกว่า) */
.blog-post {
    flex: 3;
    background-color: white;
    padding: 30px;
    border-radius: 12px;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
}

.blog-post h2 {
    font-size: 1.8rem;
    color: #0f172a;
    margin-bottom: 10px;
}

.post-meta {
    font-size: 0.85rem;
    color: #64748b;
    margin-bottom: 20px;
}

.blog-post p {
    margin-bottom: 15px;
}

/* ส่วนของแถบข้างขวามือ (แคบกว่า) */
.sidebar {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.widget {
    background-color: white;
    padding: 20px;
    border-radius: 12px;
    box-shadow: 0 4px 6px -1px rgba(0,0,0,0.05);
}

.widget h3 {
    font-size: 1.1rem;
    margin-bottom: 12px;
    border-bottom: 2px solid #e2e8f0;
    padding-bottom: 6px;
    color: #0f172a;
}

.widget ul {
    list-style-type: none;
}

.widget ul li {
    margin-bottom: 8px;
}

.widget ul li a {
    color: #2563eb;
    text-decoration: none;
}

.widget ul li a:hover {
    text-decoration: underline;
}

/* ส่วนท้ายเว็บ */
.site-footer {
    background-color: #0f172a;
    color: #94a3b8;
    text-align: center;
    padding: 24px;
    margin-top: 60px;
    font-size: 0.9rem;
}
```

---

## ✍️ แบบฝึกหัดท้ายบทเรียน (Exercise)
ให้สร้างสรรค์โครงร่างเว็บไซต์ **"หน้าหลักประวัติของสถาบัน/โรงเรียน (Academy Landing Page)"**:
1. ใช้แท็กโครงสร้าง HTML5 Semantic Layout ครบถ้วน ได้แก่ `<header>`, `<nav>`, `<main>`, `<section>`, และ `<footer>`
2. ในส่วน `<main>` ให้มีการแบ่งพื้นที่ออกเป็น 2 คอลัมน์โดยใช้ Flexbox:
    *   ฝั่งหลัก (`<section>`) แสดงประวัติความเป็นมาและข้อมูลหลักสูตรที่มีให้เรียน
    *   ฝั่งขวา (`<aside>`) แสดงแผนที่หรือข่าวประชาสัมพันธ์ล่าสุดของสถาบัน
3. เขียนสไตล์ตกแต่งให้สวยงาม สะอาดตา และห้ามมีแท็ก `<div>` อยู่ในโครงสร้างระดับบนสุดของการแบ่งพื้นที่เลย์เอาต์
