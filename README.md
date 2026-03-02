<!--Rani Perdani (12350120203) Quiz1-->
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>KAI - Booking Tiket Kereta Api</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }

        body {
            background-color: #f4f6f9;
        }

        header {
            background: linear-gradient(90deg, #003366, #0055aa);
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background-color: #ff6b00;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            text-decoration: underline;
        }

        .hero {
            background: url('https://upload.wikimedia.org/wikipedia/commons/7/7e/KAI_Argo_Bromo_Anggrek.jpg') no-repeat center;
            background-size: cover;
            height: 300px;
            display: flex;
    justify-content: center;
    align-items: center;
        }

        .form-box {
            background: white;
            padding: 20px;
            width: 350px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }

        input, select {
            width: 100%;
            padding: 8px;
            margin: 8px 0;
        }

        button {
            width: 100%;
            padding: 10px;
            background-color: #ff6b00;
            border: none;
            color: white;
            font-weight: bold;
            border-radius: 5px;
            cursor: pointer;
        }

        button:hover {
            background-color: #e65c00;
        }

        .info {
            display: flex;
            padding: 20px;
        }

        article {
            flex: 3;
            margin-right: 20px;
            background: white;
            padding: 15px;
            border-radius: 10px;
        }

        aside {
            flex: 1;
            background: white;
            padding: 15px;
            border-radius: 10px;
        }

        footer {
            background-color: #003366;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<header>
    <h1>PT Kereta Api Indonesia (KAI)</h1>
    <p>Pesan Tiket Kereta Mudah & Cepat</p>
</header>

<nav>
    <a href="#">Beranda</a>
    <a href="#">Pesan Tiket</a>
    <a href="#">Jadwal</a>
    <a href="#">Promo</a>
</nav>

<div class="hero">
    <div class="form-box">
        <h3>Cari Tiket</h3>
        <input type="text" placeholder="Stasiun Asal">
        <input type="text" placeholder="Stasiun Tujuan">
        <input type="date">
        <button>Cari Sekarang</button>
    </div>
</div>

<div class="info">
    <article>
        <h2>Jadwal Populer</h2>
        <p>🚆 KA Argo Bromo Anggrek - Jakarta → Surabaya</p>
        <p>🚆 KA Taksaka - Jakarta → Yogyakarta</p>
        <p>🚆 KA Gajayana - Jakarta → Malang</p>
    </article>

    <aside>
        <h3>Promo Terbaru</h3>
        <p>🎉 Diskon hingga 25% minggu ini</p>
        <p>💳 Cashback pembayaran digital</p>
    </aside>
</div>

<footer>
    <p>&copy; 2026 PT Kereta Api Indonesia</p>
</footer>

</body>
</html>
