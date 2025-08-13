<!DOCTYPE html><html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>العقارات الفاخرة</title>
    <style>
        body {
            font-family: 'Tahoma', sans-serif;
            margin: 0;
            background-color: #f5f5f5;
        }
        header {
            background-color: #000;
            color: gold;
            padding: 20px;
            text-align: center;
            font-size: 2em;
            font-weight: bold;
        }
        nav {
            display: flex;
            justify-content: center;
            background-color: #111;
            padding: 10px;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-size: 1.1em;
        }
        nav a:hover {
            color: gold;
        }
        .hero {
            background: url('https://images.unsplash.com/photo-1600585152220-90363fe7e115') no-repeat center center/cover;
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 2em;
            font-weight: bold;
            text-shadow: 2px 2px 10px #000;
        }
        .properties {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            padding: 20px;
        }
        .property {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        .property:hover {
            transform: translateY(-5px);
        }
        .property img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }
        .property-info {
            padding: 15px;
        }
        .property-info h3 {
            margin: 0 0 10px;
            color: #333;
        }
        .property-info p {
            margin: 0;
            color: #555;
        }
        footer {
            background-color: #000;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 30px;
        }
    </style>
</head>
<body><header>العقارات الفاخرة</header>

<nav>
    <a href="#">الرئيسية</a>
    <a href="#">عقارات للبيع</a>
    <a href="#">عقارات للكراء</a>
    <a href="#">اتصل بنا</a>
</nav>

<div class="hero">أجمل العقارات بين يديك</div>

<section class="properties">
    <div class="property">
        <img src="https://images.unsplash.com/photo-1560185127-6ed189bf02f4" alt="فيلا فاخرة">
        <div class="property-info">
            <h3>فيلا فاخرة في مراكش</h3>
            <p>السعر: 5,000,000 درهم</p>
        </div>
    </div>
    <div class="property">
        <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c" alt="شقة حديثة">
        <div class="property-info">
            <h3>شقة حديثة بالدار البيضاء</h3>
            <p>السعر: 1,200,000 درهم</p>
        </div>
    </div>
    <div class="property">
        <img src="https://images.unsplash.com/photo-1600607687920-4e6b3c7e74a6" alt="منزل ريفي">
        <div class="property-info">
            <h3>منزل ريفي بأكادير</h3>
            <p>السعر: 800,000 درهم</p>
        </div>
    </div>
</section>

<footer>© 2025 جميع الحقوق محفوظة - موقع العقارات الفاخرة</footer>

</body>
</html>
