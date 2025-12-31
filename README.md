# Vedat
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Adult Gymnastics</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        /* Genel Stil */
        body {
            margin: 0;
            font-family: Arial, Helvetica, sans-serif;
            background-color: #000;
            color: #fff;
            line-height: 1.6;
        }

        a {
            color: #fff;
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        /* Üst Menü */
        header {
            position: sticky;
            top: 0;
            background-color: #000;
            border-bottom: 1px solid #333;
            padding: 15px 30px;
            z-index: 10;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 22px;
            font-weight: bold;
            letter-spacing: 2px;
        }

        .menu a {
            margin-left: 20px;
            font-size: 15px;
        }

        /* Bölümler */
        section {
            padding: 80px 30px;
            max-width: 1000px;
            margin: auto;
        }

        section h2 {
            font-size: 32px;
            margin-bottom: 20px;
            border-bottom: 1px solid #444;
            padding-bottom: 10px;
        }

        /* Hero */
        .hero {
            text-align: center;
            padding-top: 120px;
            padding-bottom: 120px;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 18px;
            color: #ccc;
        }

        /* Kartlar */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
        }

        .card {
            border: 1px solid #333;
            padding: 25px;
            background-color: #050505;
        }

        .card h3 {
            margin-top: 0;
            margin-bottom: 10px;
        }

        .card p {
            color: #ccc;
            font-size: 14px;
        }

        /* Footer */
        footer {
            border-top: 1px solid #333;
            text-align: center;
            padding: 30px;
            font-size: 13px;
            color: #888;
        }
    </style>
</head>
<body>

<header>
    <nav>
        <div class="logo">ADULT GYMNASTICS</div>
        <div class="menu">
            <a href="#anasayfa">Ana Sayfa</a>
            <a href="#programlar">Programlar</a>
            <a href="#neden">Neden Biz</a>
            <a href="#iletisim">İletişim</a>
        </div>
    </nav>
</header>

<section id="anasayfa" class="hero">
    <h1>Yetişkinler İçin Jimnastik</h1>
    <p>
        Güç, esneklik ve beden kontrolünü yeniden keşfet.
        Profesyonel, sade ve odaklı bir antrenman yaklaşımı.
    </p>
</section>

<section id="programlar">
    <h2>Antrenman Programları</h2>
    <div class="cards">
        <div class="card">
            <h3>Temel Esneklik</h3>
            <p>
                Hareket kabiliyetini artırmaya yönelik, eklem dostu
                ve kontrollü esneme çalışmaları.
            </p>
        </div>
        <div class="card">
            <h3>Güç & Kontrol</h3>
            <p>
                Vücut ağırlığıyla yapılan, core ve denge odaklı
                jimnastik temelli güç antrenmanları.
            </p>
        </div>
        <div class="card">
            <h3>İleri Seviye</h3>
            <p>
                Handstand, planche ve ring çalışmaları gibi
                ileri seviye jimnastik hareketleri.
            </p>
        </div>
    </div>
</section>

<section id="neden">
    <h2>Neden Yetişkin Jimnastiği?</h2>
    <p>
        Jimnastik sadece çocuklara özel değildir. Yetişkinler için
        uygulandığında duruşu iyileştirir, sakatlık riskini azaltır
        ve zihinsel odaklanmayı artırır.
    </p>
    <p>
        Bu platform, estetikten çok fonksiyona odaklanan,
        disiplinli ve sade bir yaklaşımı benimser.
    </p>
</section>

<section id="iletisim">
    <h2>İletişim</h2>
    <p>
        Sorularınız ve program detayları için bize ulaşabilirsiniz.
    </p>
    <p>
        E-posta: info@adultgymnastics.com<br>
        Telefon: +90 555 000 00 00
    </p>
</section>

<footer>
    © 2025 Adult Gymnastics — Tüm Hakları Saklıdır
</footer>

</body>
</html>
