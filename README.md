<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portofolio Pribadi - [Isep Setia Permana]</title>
    
    <!-- Google Fonts: Poppins -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <style>
        /* --- Variabel CSS Global --- */
        :root {
            --primary-color: #008080; /* Hijau Tua/Emerald */
            --text-color: #333;
            --bg-color: #FAFAFA; /* Abu-abu Muda */
            --white: #FFFFFF;
            --light-gray: #EEEEEE;
            --transition: all 0.3s ease;
            .about-img img {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    object-fit: cover;
    border: 5px solid var(--primary-color);
    box-shadow: 0 0 15px rgba(0, 128, 128, 0.5);
    animation: glowPulse 2.5s infinite ease-in-out;
    transition: all 0.4s ease;
}

@keyframes glowPulse {
    0% {
        box-shadow: 0 0 12px rgba(0, 128, 128, 0.4);
    }
    50% {
        box-shadow: 0 0 35px rgba(0, 128, 128, 0.9);
        transform: scale(1.03);
    }
    100% {
        box-shadow: 0 0 12px rgba(0, 128, 128, 0.4);
    }
}

        }

        /* --- Reset & Gaya Dasar --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* --- Header & Navigasi --- */
        header {
            position: sticky;
            top: 0;
            background-color: var(--white);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            z-index: 1000;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 600;
            color: var(--primary-color);
        }

        .nav-links {
            display: flex;
            list-style: none;
        }

        .nav-links li {
            margin-left: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-color);
            font-weight: 500;
            position: relative;
            transition: var(--transition);
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--primary-color);
            transition: var(--transition);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .hamburger {
            display: none;
            cursor: pointer;
            flex-direction: column;
            justify-content: space-between;
            width: 25px;
            height: 21px;
        }

        .hamburger span {
            display: block;
            width: 100%;
            height: 3px;
            background-color: var(--text-color);
            transition: var(--transition);
        }

        /* --- Hero Section --- */
        .hero {
            padding: 5rem 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 1rem;
            font-weight: 700;
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            color: #666;
        }

        .btn-group {
            display: flex;
            justify-content: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 0.8rem 1.5rem;
            border-radius: 5px;
            font-weight: 500;
            text-decoration: none;
            transition: var(--transition);
            display: inline-block;
            cursor: pointer;
            border: none;
        }

        .btn-primary {
            background-color: var(--primary-color);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: #006666;
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 128, 128, 0.2);
        }

        .btn-outline {
            background-color: transparent;
            color: var(--primary-color);
            border: 2px solid var(--primary-color);
        }

        .btn-outline:hover {
            background-color: var(--primary-color);
            color: var(--white);
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0, 128, 128, 0.2);
        }

        /* --- About Section --- */
        .about {
            padding: 5rem 0;
            background-color: var(--white);
        }
        
        .section-title {
            text-align: center;
            margin-bottom: 3rem;
            font-size: 2.5rem;
            position: relative;
            display: inline-block;
            width: 100%;
        }

        .section-title::after {
            content: '';
            position: absolute;
            width: 80px;
            height: 3px;
            background-color: var(--primary-color);
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        .about-content {
            display: flex;
            align-items: center;
            gap: 3rem;
            flex-wrap: wrap;
            justify-content: center;
        }

        .about-text {
            flex: 1;
            min-width: 300px;
        }

        .about-text p {
            margin-bottom: 1.5rem;
            font-size: 1.1rem;
        }

        .about-img {
            flex: 0 0 200px;
        }

        .about-img img {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            border: 5px solid var(--primary-color);
        }

        /* --- Skills Section --- */
        .skills {
            padding: 5rem 0;
        }

        .skills-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1.5rem;
        }

        .skill-card {
            background-color: var(--white);
            padding: 1.5rem;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
        }

        .skill-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }

        .skill-card i {
            font-size: 2.5rem;
            color: var(--primary-color);
            margin-bottom: 1rem;
        }

        .skill-card h3 {
            font-size: 1.1rem;
            font-weight: 600;
        }

        /* --- Portfolio Section --- */
        .portfolio {
            padding: 5rem 0;
            background-color: var(--white);
        }

        .portfolio-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .portfolio-card {
            background-color: var(--bg-color);
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .portfolio-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.1);
        }

        .portfolio-img {
            height: 200px;
            background-color: var(--light-gray);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .portfolio-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .portfolio-card:hover .portfolio-img img {
            transform: scale(1.1);
        }

        .portfolio-content {
            padding: 1.5rem;
            flex-grow: 1;
            display: flex;
            flex-direction: column;
        }

        .portfolio-content h3 {
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .portfolio-content p {
            margin-bottom: 1.5rem;
            color: #666;
            flex-grow: 1;
        }

        /* --- Contact Section --- */
        .contact {
            padding: 5rem 0;
            background-color: var(--bg-color);
        }

        .contact-content {
            text-align: center;
        }

        .contact-info {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
            flex-wrap: wrap;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 0.5rem;
            font-size: 1.1rem;
        }

        .contact-item i {
            color: var(--primary-color);
            font-size: 1.2rem;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .social-links a {
            display: flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: var(--primary-color);
            color: var(--white);
            border-radius: 50%;
            text-decoration: none;
            transition: var(--transition);
        }

        .social-links a:hover {
            background-color: #006666;
            transform: translateY(-5px);
        }

        /* --- Footer --- */
        footer {
            background-color: var(--text-color);
            color: var(--white);
            text-align: center;
            padding: 2rem 0;
        }

        /* --- Responsive Design --- */
        @media (max-width: 768px) {
            .hamburger {
                display: flex;
            }

            .nav-links {
                position: fixed;
                top: 70px; /* Tinggi header */
                left: -100%;
                width: 100%;
                height: calc(100vh - 70px);
                background-color: var(--white);
                flex-direction: column;
                align-items: center;
                justify-content: flex-start;
                padding-top: 2rem;
                transition: var(--transition);
                box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            }

            .nav-links.active {
                left: 0;
            }

            .nav-links li {
                margin: 1rem 0;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .about-content {
                flex-direction: column;
                text-align: center;
            }
        }
    </style>
</head>
<body>

    <!-- Header & Navigasi -->
    <header>
        <nav class="container">
            <div class="logo">Portofolio</div>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#skills">Skills</a></li>
                <li><a href="#portfolio">Portfolio</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <div class="hamburger" id="hamburger">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </nav>
    </header>

    <main>
        <!-- Hero Section -->
        <section id="home" class="hero">
            <div class="container">
                <h1>Halo, Saya [Isep Setia Permana]</h1>
                <div class="btn-group">
                    <a href="#portfolio" class="btn btn-primary">Lihat Portofolio</a>
                    <a href="#contact" class="btn btn-outline">Hubungi Saya</a>
                </div>
            </div>
        </section>

        <!-- About Section -->
        <section id="about" class="about">
            <div class="container">
                <h2 class="section-title">Tentang Saya</h2>
                <div class="about-content">
                    <div class="about-text">
                        <p>Saya adalah seorang Mahasiswa Teknik Informatika yang sedang menempuh semester ke-5 di Universitas Pamulang (UNPAM). Saya memiliki semangat yang tinggi dalam bidang [Sebutkan Minat Utama, contoh: pengembangan web modern atau analisis data.</p>
                        <p>Selama masa studi, saya telah aktif mempelajari dasar-dasar pemrograman seperti HTML, CSS, dan JavaScript, serta mendalami konsep [Sebutkan konsep/bahasa pemrograman yang dipelajari, contoh: struktur data, algoritma, dan basis data MySQL]. Saya memiliki kemampuan dalam [Sebutkan 2-3 skill yang paling dikuasai, contoh: membuat landing page responsif dan menggunakan framework Bootstrap]..</p>
                        <p>Saat ini, saya fokus untuk mengaplikasikan ilmu teoritis yang didapat di kampus ke dalam proyek-proyek nyata, dan saya antusias mencari peluang magang atau proyek freelance untuk mengembangkan skill dan memberikan kontribusi nyata dalam tim teknologi..</p>
                    </div>
                    <div class="about-img">
                        <!-- Ganti 'URL_FOTO_ANDA' dengan link foto profil Anda -->
                        <img src="WhatsApp Image 2025-11-05 at 22.37.31_724234d0.jpg" alt="Profile Picture">
                    </div>
                </div>
            </div>
        </section>

        <!-- Skills Section -->
        <section id="skills" class="skills">
            <div class="container">
                <h2 class="section-title">Keahlian</h2>
                <div class="skills-container">
                    <div class="skill-card">
                        <i class="fab fa-react"></i>
                        <h3>ReactJS</h3>
                    </div>
                    <div class="skill-card">
                        <i class="fab fa-python"></i>
                        <h3>Python/Django</h3>
                    </div>
                    <div class="skill-card">
                        <i class="fab fa-figma"></i>
                        <h3>Figma</h3>
                    </div>
                    <div class="skill-card">
                        <i class="fas fa-cloud"></i>
                        <h3>Cloud Computing</h3>
                    </div>
                    <div class="skill-card">
                        <i class="fab fa-node-js"></i>
                        <h3>Node.js</h3>
                    </div>
                    <div class="skill-card">
                        <i class="fas fa-database"></i>
                        <h3>Database Management</h3>
                    </div>
                </div>
            </div>
        </section>

        <!-- Portfolio Section -->
        <section id="portfolio" class="portfolio">
            <div class="container">
                <h2 class="section-title">Portofolio</h2>
                <div class="portfolio-container">
                    <div class="portfolio-card">
                        <div class="portfolio-img">
                            <img src="https://picsum.photos/seed/project1/400/200.jpg" alt="Project 1">
                        </div>
                        <div class="portfolio-content">
                            <h3>E-Commerce Platform</h3>
                            <p>Platform e-commerce modern dengan fitur pembayaran terintegrasi, sistem inventaris, dan dashboard analitik real-time untuk pemantauan penjualan.</p>
                            <a href="#" class="btn btn-primary">Lihat Proyek</a>
                        </div>
                    </div>
                    <div class="portfolio-card">
                        <div class="portfolio-img">
                            <img src="https://picsum.photos/seed/project2/400/200.jpg" alt="Project 2">
                        </div>
                        <div class="portfolio-content">
                            <h3>Task Management App</h3>
                            <p>Aplikasi manajemen tugas dengan fitur kolaborasi tim, notifikasi real-time, dan integrasi dengan berbagai platform produktivitas populer.</p>
                            <a href="#" class="btn btn-primary">Lihat Proyek</a>
                        </div>
                    </div>
                    <div class="portfolio-card">
                        <div class="portfolio-img">
                            <img src="https://picsum.photos/seed/project3/400/200.jpg" alt="Project 3">
                        </div>
                        <div class="portfolio-content">
                            <h3>Data Visualization Dashboard</h3>
                            <p>Dashboard visualisasi data interaktif untuk analisis bisnis dengan kemampuan filtering real-time dan laporan yang dapat dikustomisasi.</p>
                            <a href="#" class="btn btn-primary">Lihat Proyek</a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Contact Section -->
        <section id="contact" class="contact">
            <div class="container">
                <h2 class="section-title">Hubungi Saya</h2>
                <div class="contact-content">
                    <p>Terima kasih telah mengunjungi portofolio saya. Jika Anda memiliki pertanyaan atau ingin berkolaborasi, jangan ragu untuk menghubungi saya.</p>
                    <div class="contact-info">
                        <div class="contact-item">
                            <i class="fas fa-envelope"></i>
                            <!-- Ganti dengan email Anda -->
                            <span>setia.isep321@gmail.com</span>
                        </div>
                        <div class="contact-item">
                            <i class="fas fa-phone"></i>
                            <!-- Ganti dengan nomor telepon Anda -->
                            <span>+62 812-3456-7890</span>
                        </div>
                    </div>
                    <div class="social-links">
                        <!-- Ganti '#' dengan link profil Anda -->
                        <a href="#" target="_blank" title="LinkedIn"><i class="fab fa-linkedin-in"></i></a>
                        <a href="#" target="_blank" title="GitHub"><i class="fab fa-github"></i></a>
                        <a href="#" target="_blank" title="Instagram"><i class="fab fa-instagram"></i></a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>&copy; 2025 [Isep Setia Permana]. All Rights Reserved.</p>
        </div>
    </footer>

    <!-- JavaScript untuk Menu Hamburger (Mobile) -->
    <script>
        const hamburger = document.getElementById('hamburger');
        const navLinks = document.getElementById('navLinks');

        hamburger.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });

        // Menutup menu saat salah satu link diklik
        document.querySelectorAll('.nav-links a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });
    </script>

</body>
</html>
