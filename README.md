<!DOCTYPE html>
<html lang="hu">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professzionális Festő Szolgáltatások</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        header {
            position: relative;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            overflow: hidden;
        }

        .hero-bg {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-image: url('https://images.unsplash.com/photo-1589939705384-5185137a7f0f?w=1600');
            background-size: cover;
            background-position: center;
            filter: brightness(0.4);
            animation: zoomIn 20s ease-in-out infinite alternate;
        }

        @keyframes zoomIn {
            0% { transform: scale(1); }
            100% { transform: scale(1.1); }
        }

        .hero-content {
            position: relative;
            z-index: 2;
            color: white;
            padding: 20px;
            animation: fadeInUp 1s ease-out;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h1 {
            font-size: 4em;
            margin-bottom: 20px;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.5);
            animation: pulse 2s ease-in-out infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.02); }
        }

        .subtitle {
            font-size: 1.5em;
            margin-bottom: 40px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .cta-button {
            display: inline-block;
            background: linear-gradient(135deg, #ff6b6b, #ee5a6f);
            color: white;
            padding: 20px 50px;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            font-size: 1.2em;
            transition: all 0.3s;
            box-shadow: 0 8px 25px rgba(238, 90, 111, 0.4);
            cursor: pointer;
        }

        .cta-button:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 12px 35px rgba(238, 90, 111, 0.6);
        }

        .services {
            padding: 100px 20px;
            background: linear-gradient(180deg, #f8f9fa 0%, #e9ecef 100%);
        }

        .services h2 {
            font-size: 3em;
            margin-bottom: 60px;
            text-align: center;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .service-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 40px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .service-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: all 0.4s;
            cursor: pointer;
        }

        .service-card:hover {
            transform: translateY(-15px) rotate(2deg);
            box-shadow: 0 20px 50px rgba(0,0,0,0.2);
        }

        .service-img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: transform 0.4s;
        }

        .service-card:hover .service-img {
            transform: scale(1.1);
        }

        .service-content {
            padding: 30px;
        }

        .service-icon {
            font-size: 3em;
            margin-bottom: 15px;
        }

        .service-card h3 {
            font-size: 1.8em;
            margin-bottom: 15px;
            color: #667eea;
        }

        .service-card p {
            color: #666;
            line-height: 1.8;
        }

        .gallery {
            padding: 100px 20px;
            background: white;
        }

        .gallery h2 {
            font-size: 3em;
            margin-bottom: 60px;
            text-align: center;
            background: linear-gradient(135deg, #ff6b6b, #ee5a6f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            max-width: 1400px;
            margin: 0 auto;
        }

        .gallery-item {
            position: relative;
            height: 300px;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            cursor: pointer;
            transition: transform 0.3s;
        }

        .gallery-item:hover {
            transform: scale(1.05);
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .gallery-item:hover img {
            transform: scale(1.2);
        }

        .gallery-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            color: white;
            padding: 20px;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .gallery-item:hover .gallery-overlay {
            transform: translateY(0);
        }

        .contact {
            padding: 100px 20px;
            text-align: center;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            position: relative;
            overflow: hidden;
        }

        .contact::before {
            content: '';
            position: absolute;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 50px 50px;
            animation: moveBackground 20s linear infinite;
        }

        @keyframes moveBackground {
            0% { transform: translate(0, 0); }
            100% { transform: translate(50px, 50px); }
        }

        .contact-content {
            position: relative;
            z-index: 2;
        }

        .contact h2 {
            font-size: 3em;
            margin-bottom: 40px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .contact-info {
            font-size: 1.3em;
            margin: 25px 0;
        }

        .contact-info a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            padding: 5px 10px;
            border-radius: 5px;
            transition: background 0.3s;
            cursor: pointer;
        }

        .contact-info a:hover {
            background: rgba(255,255,255,0.2);
        }

        .website-promo {
            margin-top: 50px;
            padding: 40px;
            background: rgba(255,255,255,0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            display: inline-block;
        }

        .website-promo p {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .website-link {
            display: inline-block;
            background: white;
            color: #667eea;
            padding: 18px 45px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.1em;
            transition: all 0.3s;
            box-shadow: 0 8px 25px rgba(0,0,0,0.2);
            cursor: pointer;
        }

        .website-link:hover {
            transform: scale(1.1) rotate(-2deg);
            box-shadow: 0 12px 35px rgba(0,0,0,0.3);
        }

        footer {
            background: #2d3748;
            color: white;
            text-align: center;
            padding: 40px 20px;
        }

        @media (max-width: 768px) {
            h1 {
                font-size: 2.5em;
            }

            .subtitle {
                font-size: 1.2em;
            }

            .services h2, .gallery h2, .contact h2 {
                font-size: 2em;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="hero-bg"></div>
        <div class="hero-content">
            <h1>🎨 Professzionális Festő Szolgáltatások</h1>
            <p class="subtitle">Minőségi munka, lenyűgöző eredmények, megbízható kivitelezés</p>
            <a href="#contact" class="cta-button">Ingyenes Árajánlat!</a>
        </div>
    </header>

    <section class="services">
        <h2>Szolgáltatásaink</h2>
        <div class="service-grid">
            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1562259949-e8e7689d7828?w=600" alt="Lakásfestés" class="service-img">
                <div class="service-content">
                    <div class="service-icon">🏠</div>
                    <h3>Lakásfestés</h3>
                    <p>Teljes körű lakásfestési szolgáltatás professzionális kivitelezéssel. Precíz munka, tiszta környezet.</p>
                </div>
            </div>
            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1541888946425-d81bb19240f5?w=600" alt="Irodafestés" class="service-img">
                <div class="service-content">
                    <div class="service-icon">🏢</div>
                    <h3>Irodafestés</h3>
                    <p>Gyors és hatékony festés minimális fennakadással. Üzleti környezetre optimalizált megoldások.</p>
                </div>
            </div>
            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1589939705384-5185137a7f0f?w=600" alt="Mázolás" class="service-img">
                <div class="service-content">
                    <div class="service-icon">🎨</div>
                    <h3>Mázolás</h3>
                    <p>Precíz mázolási munkák tapasztalt szakemberekkel. Kiváló minőségű anyagok használata.</p>
                </div>
            </div>
            <div class="service-card">
                <img src="https://images.unsplash.com/photo-1604709177225-055f99402ea3?w=600" alt="Dekorációs festés" class="service-img">
                <div class="service-content">
                    <div class="service-icon">✨</div>
                    <h3>Dekorációs Festés</h3>
                    <p>Különleges technikák és egyedi megoldások. Egyedi stílusok megvalósítása kreatívan.</p>
                </div>
            </div>
        </div>
    </section>

    <section class="gallery">
        <h2>Munkáink Galéria</h2>
        <div class="gallery-grid">
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1615873968403-89e068629265?w=600" alt="Modern nappali">
                <div class="gallery-overlay">
                    <h3>Modern Nappali</h3>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1560185007-5f0bb1866cab?w=600" alt="Elegáns hálószoba">
                <div class="gallery-overlay">
                    <h3>Elegáns Hálószoba</h3>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1616486338812-3dadae4b4ace?w=600" alt="Színes gyerekszoba">
                <div class="gallery-overlay">
                    <h3>Színes Gyerekszoba</h3>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1616137466211-f939a420be84?w=600" alt="Professzionális iroda">
                <div class="gallery-overlay">
                    <h3>Professzionális Iroda</h3>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1560185127-6ed189bf02f4?w=600" alt="Hangulatos konyha">
                <div class="gallery-overlay">
                    <h3>Hangulatos Konyha</h3>
                </div>
            </div>
            <div class="gallery-item">
                <img src="https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?w=600" alt="Luxus fürdőszoba">
                <div class="gallery-overlay">
                    <h3>Luxus Fürdőszoba</h3>
                </div>
            </div>
        </div>
    </section>

    <section class="contact" id="contact">
        <div class="contact-content">
            <h2>Lépjen Kapcsolatba Velünk!</h2>
            <div class="contact-info">
                <p>📧 Email: <a href="#" onclick="return false;">info@festo.hu</a></p>
                <p>📞 Telefon: <a href="#" onclick="return false;">+36 30 123 4567</a></p>
            </div>
            <div class="website-promo">
                <p>Legyen egyedi festő weboldalad!</p>
                <a href="#" onclick="alert('https://szobafesto-mester.hu/festo-mazolo.html'); return false;" class="website-link">
                    Tudj Meg Többet
                </a>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2024 Professzionális Festő Szolgáltatások. Minden jog fenntartva.</p>
    </footer>
</body>
</html>
