<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website Resmi Kelas 1B Manajemen</title>
    <style>
        /* --- CSS VARIABLES & RESET --- */
        :root {
            --primary: #2c3e50;
            --accent: #e67e22;
            --light: #ecf0f1;
            --dark: #34495e;
            --white: #ffffff;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }

        /* --- NAVIGATION --- */
        nav {
            background: var(--primary);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        .logo {
            color: var(--white);
            font-size: 1.5rem;
            font-weight: bold;
        }

        .logo span {
            color: var(--accent);
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            margin-left: 20px;
            font-weight: 500;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--accent);
        }

        /* --- HERO SECTION --- */
        .hero {
            background: linear-gradient(rgba(44, 62, 80, 0.8), rgba(44, 62, 80, 0.8)), url('https://images.unsplash.com/photo-1523050854058-8df90110c9f1?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            height: 80vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: var(--white);
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 20px;
            max-width: 600px;
        }

        .btn {
            background: var(--accent);
            color: var(--white);
            padding: 10px 25px;
            border: none;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        .btn:hover {
            background: #d35400;
            transform: translateY(-2px);
        }

        /* --- SECTIONS GENERAL --- */
        section {
            padding: 60px 5%;
        }

        h2.section-title {
            text-align: center;
            margin-bottom: 40px;
            color: var(--primary);
            text-transform: uppercase;
            letter-spacing: 2px;
            position: relative;
        }

        h2.section-title::after {
            content: '';
            display: block;
            width: 50px;
            height: 3px;
            background: var(--accent);
            margin: 10px auto;
        }

        /* --- ORGANISASI (CARDS) --- */
        .org-container {
            display: flex;
            justify-content: center;
            gap: 20px;
            flex-wrap: wrap;
        }

        .card {
            background: var(--white);
            width: 250px;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            text-align: center;
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .avatar {
            width: 100px;
            height: 100px;
            background: #ddd;
            border-radius: 50%;
            margin: 0 auto 15px;
            background-image: url('https://cdn-icons-png.flaticon.com/512/3135/3135715.png'); /* Placeholder Icon */
            background-size: cover;
        }

        .card h3 { color: var(--primary); margin-bottom: 5px; }
        .card p { color: #7f8c8d; font-size: 0.9rem; }

        /* --- JADWAL (GRID) --- */
        .schedule-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .day-card {
            background: var(--white);
            border-left: 5px solid var(--accent);
            padding: 20px;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        .day-card h3 {
            margin-bottom: 15px;
            color: var(--primary);
        }

        .subject {
            margin-bottom: 10px;
            padding-bottom: 10px;
            border-bottom: 1px dashed #ddd;
        }

        .subject:last-child { border-bottom: none; }
        .time { font-weight: bold; font-size: 0.85rem; color: var(--accent); }

        /* --- FOOTER --- */
        footer {
            background: var(--primary);
            color: var(--white);
            text-align: center;
            padding: 20px;
            margin-top: auto;
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 768px) {
            .hero h1 { font-size: 2.5rem; }
            .nav-links { display: none; } /* Simpel: sembunyikan menu di HP untuk demo ini */
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">MGT <span>1B</span></div>
        <div class="nav-links">
            <a href="#home">Beranda</a>
            <a href="#struktur">Struktur</a>
            <a href="#jadwal">Jadwal</a>
            <a href="#kontak">Kontak</a>
        </div>
    </nav>

    <section id="home" class="hero">
        <h1>Selamat Datang!</h1>
        <p>Website Resmi Mahasiswa Manajemen Kelas 1B. <br> "Solid, Kreatif, dan Berprestasi"</p>
        <a href="#jadwal" class="btn">Lihat Jadwal Kuliah</a>
    </section>

    <section id="struktur">
        <h2 class="section-title">Perangkat Kelas</h2>
        <div class="org-container">
            <div class="card">
                <div class="avatar"></div>
                <h3>Nama Ketua</h3>
                <p>Ketua Tingkat (Komting)</p>
            </div>
            <div class="card">
                <div class="avatar"></div>
                <h3>Nama Wakil</h3>
                <p>Wakil Ketua</p>
            </div>
            <div class="card">
                <div class="avatar"></div>
                <h3>Nama Sekretaris</h3>
                <p>Sekretaris</p>
            </div>
            <div class="card">
                <div class="avatar"></div>
                <h3>Nama Bendahara</h3>
                <p>Bendahara</p>
            </div>
        </div>
    </section>

    <section id="jadwal" style="background-color: #eef2f3;">
        <h2 class="section-title">Jadwal Kuliah</h2>
        <div class="schedule-grid">
            
            <div class="day-card">
                <h3>Senin</h3>
                <div class="subject">
                    <span class="time">08:00 - 10:00</span><br>
                    Pengantar Manajemen<br>
                    <small>Ruang B.201 - Dr. Santoso</small>
                </div>
                <div class="subject">
                    <span class="time">10:30 - 12:30</span><br>
                    Matematika Ekonomi<br>
                    <small>Ruang A.105 - Ibu Rina</small>
                </div>
            </div>

            <div class="day-card">
                <h3>Selasa</h3>
                <div class="subject">
                    <span class="time">09:00 - 11:30</span><br>
                    Bahasa Inggris Bisnis<br>
                    <small>Lab Bahasa - Mr. John</small>
                </div>
            </div>

            <div class="day-card">
                <h3>Rabu</h3>
                <div class="subject">
                    <span class="time">08:00 - 10:00</span><br>
                    Akuntansi Dasar<br>
                    <small>Ruang C.303 - Pak Budi</small>
                </div>
                <div class="subject">
                    <span class="time">13:00 - 15:00</span><br>
                    Hukum Bisnis<br>
                    <small>Ruang B.201 - Ibu Siti</small>
                </div>
            </div>

            <div class="day-card">
                <h3>Kamis</h3>
                <div class="subject">
                    <span class="time">10:00 - 12:00</span><br>
                    Pancasila<br>
                    <small>Aula - Tim Dosen</small>
                </div>
            </div>

        </div>
    </section>

    <footer id="kontak">
        <p>&copy; 2024 Manajemen 1B - Universitas Kita.</p>
        <p><small>Dibuat dengan semangat solidaritas.</small></p>
    </footer>

</body>
</html>
