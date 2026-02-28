<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ঐতিহ্যের ছোঁয়া নকশাপাতা | আশা অপুর হস্তশিল্প</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Anek+Bangla:wght@300;500;700&family=Galada&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #0B3D2E; /* Royal Deep Green */
            --accent: #D4AF37;  /* Golden Bronze */
            --bg: #F9F7F2;      /* Off-White Paper */
            --text: #222;
            --white: #ffffff;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body {
            font-family: 'Anek Bangla', sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
        }

        /* --- Stylish Header --- */
        header {
            background: rgba(11, 61, 46, 0.95);
            backdrop-filter: blur(10px);
            padding: 20px 10px;
            text-align: center;
            border-bottom: 4px solid var(--accent);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo {
            font-family: 'Galada', cursive;
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 5px;
        }

        .sub-logo {
            color: var(--white);
            font-size: 1rem;
            letter-spacing: 2px;
            opacity: 0.8;
        }

        /* --- Hero Section --- */
        .hero {
            padding: 60px 20px;
            text-align: center;
            background: linear-gradient(rgba(255,255,255,0.8), rgba(255,255,255,0.8)), url('https://www.transparenttextures.com/patterns/pinstripe.png');
        }

        .hero h2 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 15px;
        }

        /* --- Product Grid --- */
        .container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 20px 100px 20px; /* Space for fixed buttons */
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .card {
            background: var(--white);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            transition: 0.4s ease;
            border: 1px solid #eee;
            position: relative;
        }

        .card:hover {
            transform: translateY(-10px);
            border-color: var(--accent);
            box-shadow: 0 15px 30px rgba(11, 61, 46, 0.15);
        }

        .img-box {
            width: 100%;
            height: 320px;
            overflow: hidden;
            background: #f0f0f0;
        }

        .img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: 0.6s;
        }

        .card:hover .img-box img {
            transform: scale(1.1);
        }

        .info {
            padding: 20px;
            text-align: center;
        }

        .info h3 {
            font-size: 1.3rem;
            color: var(--primary);
            margin-bottom: 10px;
        }

        .price {
            font-size: 1.5rem;
            color: #8B4513;
            font-weight: 700;
            display: block;
            margin-bottom: 15px;
        }

        .order-btn {
            background: var(--primary);
            color: var(--accent);
            border: 1.5px solid var(--accent);
            padding: 10px 25px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
            width: 100%;
            transition: 0.3s;
        }

        .order-btn:hover {
            background: var(--accent);
            color: var(--primary);
        }

        /* --- Bottom Contact Bar (Very User Friendly) --- */
        .contact-bar {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: var(--primary);
            display: flex;
            gap: 15px;
            padding: 12px 25px;
            border-radius: 100px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            border: 2px solid var(--accent);
            z-index: 9999;
        }

        .contact-item {
            text-decoration: none;
            color: var(--white);
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.9rem;
            font-weight: bold;
            transition: 0.3s;
        }

        .contact-item:hover {
            color: var(--accent);
        }

        .separator {
            width: 1px;
            height: 20px;
            background: rgba(255,255,255,0.2);
        }

        /* --- Footer --- */
        footer {
            background: #eee;
            padding: 40px 20px 120px 20px;
            text-align: center;
            font-size: 0.9rem;
            color: #666;
        }

    </style>
</head>
<body>

<header>
    <h1 class="logo">ঐতিহ্যের ছোঁয়া নকশাপাতা</h1>
    <p class="sub-logo">আশা অপুর অনন্য হস্তশিল্প সংগ্রহ</p>
</header>

<div class="hero">
    <h2>শৈল্পিক নকশায় ঘর সাজুক আপন মহিমায়</h2>
    <p>সরাসরি আমাদের থেকে অর্ডার করতে নিচে যোগাযোগ বাটনে ক্লিক করুন</p>
</div>

<div class="container">
    <div class="grid">
        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad1.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০১</h3>
                <span class="price">৳ ১,৫০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০১')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad2.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০২</h3>
                <span class="price">৳ ১,২০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০২')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad4.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৩</h3>
                <span class="price">৳ ২,২০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৩')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad7.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৪</h3>
                <span class="price">৳ ১,৮০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৪')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad6.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৫</h3>
                <span class="price">৳ ৯৫০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৫')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad8.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৬</h3>
                <span class="price">৳ ১,৬৫০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৬')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad10.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৭</h3>
                <span class="price">৳ ২,৫০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৭')">অর্ডার দিন</button>
            </div>
        </div>

        <div class="card">
            <div class="img-box"><img src="file:///C:/Asa%20Apu/Asa%20apur%20hater%20kaj/ad9.jpeg"></div>
            <div class="info">
                <h3>নকশী কারুকাজ ০৮</h3>
                <span class="price">৳ ১,১০০</span>
                <button class="order-btn" onclick="openW('নকশী কারুকাজ ০৮')">অর্ডার দিন</button>
            </div>
        </div>
    </div>
</div>

<div class="contact-bar">
    <a href="tel:01707481066" class="contact-item">📞 কল করুন</a>
    <div class="separator"></div>
    <a href="https://wa.me/8801707481066" target="_blank" class="contact-item">💬 হোয়াটসঅ্যাপ</a>
    <div class="separator"></div>
    <a href="https://www.facebook.com/" target="_blank" class="contact-item">🔵 ফেসবুক</a>
</div>

<footer>
    <p>© ২০২৬ ঐতিহ্যের ছোঁয়া নকশাপাতা। সকল স্বত্ব সংরক্ষিত।</p>
    <p>প্রোপ্রাইটর: আশা অপু | ফোন: 01707481066</p>
</footer>

<script>
    function openW(pName) {
        let msg = "আসসালামু আলাইকুম, আমি '" + pName + "' এই প্রোডাক্টটি অর্ডার করতে চাই।";
        window.open("https://wa.me/8801707481066?text=" + encodeURI(msg), "_blank");
    }
</script>

</body>
</html>
