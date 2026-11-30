# UTS_Pemograman-Mobile_Danny-Ahmad-Gunawan_TIF-RP-24E-CNS_24552011168

# Project 1
<img width="1339" height="546" alt="image" src="https://github.com/user-attachments/assets/69b50b0d-3767-417e-8bf7-54f3b1429e32" />
<img width="1337" height="685" alt="image" src="https://github.com/user-attachments/assets/52532c11-b3cc-401e-a05a-56ed43be4d31" />
<img width="1336" height="679" alt="image" src="https://github.com/user-attachments/assets/7d62318b-5187-4d41-81f6-a3015a96e9eb" />
<img width="1339" height="683" alt="image" src="https://github.com/user-attachments/assets/92f03359-866a-4747-ab56-f994eb7e4f34" />
<img width="1334" height="651" alt="image" src="https://github.com/user-attachments/assets/17570116-e0e4-4ef9-9312-534978fdb18b" />
<img width="1340" height="683" alt="image" src="https://github.com/user-attachments/assets/0ba07e48-969f-4626-9b4c-736487b1bd78" />
<img width="1349" height="676" alt="image" src="https://github.com/user-attachments/assets/70f6599f-c5be-48cf-85be-0b7c2d621200" />


# Kodingan
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal Informasi Perusahaan - PT Nusantara Tech</title>
    <!-- Google Font: Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Framework CSS: Bootstrap 5 -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css" rel="stylesheet">
    <style>
        :root {
            --primary-grad: linear-gradient(135deg, #0f172a 0%, #1d4ed8 55%, #0284c7 100%);
            --surface-glass: rgba(255, 255, 255, 0.92);
        }

        body {
            font-family: 'Plus Jakarta Sans', sans-serif;
            display: flex;
            flex-direction: column;
            min-height: 100vh;
            background: radial-gradient(circle at top right, #e0f2fe 0%, #f8fafc 45%, #eef2ff 100%);
            color: #0f172a;
        }

        main {
            flex: 1;
        }

        .navbar-custom {
            background: rgba(15, 23, 42, 0.94);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid rgba(255, 255, 255, 0.08);
        }

        .hero-section {
            background: var(--primary-grad);
            color: #ffffff;
            border-radius: 1.5rem;
            position: relative;
            overflow: hidden;
            box-shadow: 0 20px 35px -15px rgba(29, 78, 216, 0.35);
        }

        .hero-section::after {
            content: "";
            position: absolute;
            width: 280px;
            height: 280px;
            background: rgba(255, 255, 255, 0.08);
            border-radius: 50%;
            right: -70px;
            bottom: -90px;
            pointer-events: none;
        }

        .stat-pill {
            background: rgba(255, 255, 255, 0.14);
            border: 1px solid rgba(255, 255, 255, 0.22);
            backdrop-filter: blur(6px);
            border-radius: 1rem;
            padding: 0.85rem 1.1rem;
        }

        .card-info {
            background: var(--surface-glass);
            border: 1px solid rgba(15, 23, 42, 0.06);
            border-radius: 1.15rem;
            transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
            cursor: pointer;
        }

        .card-info:hover {
            transform: translateY(-6px);
            box-shadow: 0 18px 30px -12px rgba(15, 23, 42, 0.14);
            border-color: rgba(37, 99, 235, 0.35);
        }

        .card-modern {
            background: var(--surface-glass);
            border: 1px solid rgba(15, 23, 42, 0.06);
            border-radius: 1.25rem;
            box-shadow: 0 12px 28px -14px rgba(15, 23, 42, 0.12);
        }

        .filter-btn.active {
            background-color: #1d4ed8 !important;
            color: #ffffff !important;
            border-color: #1d4ed8 !important;
        }

        .page-section {
            display: none;
            animation: fadeInUp 0.28s ease;
        }

        .page-section.active {
            display: block;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(8px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .footer-custom {
            background: #0f172a;
            color: #e2e8f0;
            border-top: 1px solid rgba(255, 255, 255, 0.08);
        }
    </style>
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar navbar-expand-lg navbar-dark navbar-custom sticky-top py-3">
        <div class="container">
            <a class="navbar-brand fw-bold d-flex align-items-center gap-2" href="#" onclick="showPage('home')">
                <span class="d-inline-flex align-items-center justify-content-center bg-primary rounded-3 p-2">
                    <i class="bi bi-buildings-fill fs-6 text-white"></i>
                </span>
                <span>Nusantara<span class="text-info">Tech</span></span>
            </a>
            <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto ms-lg-3 gap-1">
                    <li class="nav-item">
                        <a class="nav-link px-3 rounded-pill" id="nav-home" href="#" onclick="showPage('home')">
                            <i class="bi bi-house-door me-1"></i> Halaman Utama
                        </a>
                    </li>
                    <li class="nav-item d-none" id="navMenuUtama">
                        <a class="nav-link px-3 rounded-pill text-warning fw-semibold" id="nav-dashboard" href="#" onclick="showPage('dashboard')">
                            <i class="bi bi-speedometer2 me-1"></i> Menu Utama
                        </a>
                    </li>
                </ul>
                <div class="d-flex gap-2 mt-2 mt-lg-0" id="authButtons">
                    <button class="btn btn-outline-light btn-sm px-3 rounded-pill" onclick="showPage('login')">
                        <i class="bi bi-box-arrow-in-right me-1"></i> Login
                    </button>
                    <button class="btn btn-primary btn-sm px-3 rounded-pill fw-semibold" onclick="showPage('register')">
                        <i class="bi bi-person-plus me-1"></i> Registrasi
                    </button>
                </div>
                <div class="d-none align-items-center gap-3 mt-2 mt-lg-0" id="userSession">
                    <span class="badge rounded-pill bg-success-subtle text-success border border-success-subtle px-3 py-2" id="loggedUserText">
                        Halo, Admin
                    </span>
                    <button class="btn btn-outline-danger btn-sm px-3 rounded-pill" onclick="handleLogout()">
                        <i class="bi bi-box-arrow-right me-1"></i> Logout
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="container my-4 my-md-5">

        <!-- A. HALAMAN UTAMA (Kumpulan Informasi Perusahaan) -->
        <section id="page-home" class="page-section active">
            <div class="hero-section p-4 p-md-5 mb-4">
                <div class="row align-items-center g-4">
                    <div class="col-lg-7">
                        <span class="badge rounded-pill bg-white text-primary fw-semibold px-3 py-2 mb-3">
                            <i class="bi bi-stars me-1"></i> Portal Resmi Informasi Perusahaan
                        </span>
                        <h1 class="display-6 fw-extrabold mb-3">Inovasi &amp; Informasi Terkini PT Nusantara Tech</h1>
                        <p class="lead text-white-50 mb-0" style="color: rgba(255,255,255,0.88) !important;">
                            Pusat informasi perusahaan, layanan teknologi, pengumuman resmi, dan peluang karier. Klik salah satu kartu informasi untuk membaca detail lengkapnya.
                        </p>
                    </div>
                    <div class="col-lg-5">
                        <div class="row g-3">
                            <div class="col-6">
                                <div class="stat-pill">
                                    <div class="small text-white-50">Total Informasi</div>
                                    <div class="fs-3 fw-bold" id="totalInfoCount">4</div>
                                </div>
                            </div>
                            <div class="col-6">
                                <div class="stat-pill">
                                    <div class="small text-white-50">Status Sistem</div>
                                    <div class="fs-6 fw-bold mt-2" id="apiStatusBadge">Data Lokal</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Filter Kategori -->
            <div class="d-flex flex-wrap justify-content-between align-items-center gap-2 mb-4">
                <h4 class="fw-bold mb-0"><i class="bi bi-grid-1x2-fill text-primary me-2"></i>Kumpulan Informasi Perusahaan</h4>
                <div class="d-flex flex-wrap gap-2" id="categoryFilterGroup">
                    <button class="btn btn-sm btn-outline-primary rounded-pill filter-btn active" onclick="filterCategory('Semua', this)">Semua</button>
                    <button class="btn btn-sm btn-outline-primary rounded-pill filter-btn" onclick="filterCategory('Profil Perusahaan', this)">Profil Perusahaan</button>
                    <button class="btn btn-sm btn-outline-primary rounded-pill filter-btn" onclick="filterCategory('Layanan & Produk', this)">Layanan &amp; Produk</button>
                    <button class="btn btn-sm btn-outline-primary rounded-pill filter-btn" onclick="filterCategory('Pengumuman', this)">Pengumuman</button>
                    <button class="btn btn-sm btn-outline-primary rounded-pill filter-btn" onclick="filterCategory('Karier', this)">Karier</button>
                </div>
            </div>

            <div class="row g-4" id="companyInfoContainer">
                <!-- Card informasi dirender via JavaScript -->
            </div>
        </section>

        <!-- B. HALAMAN DETAIL INFORMASI -->
        <section id="page-detail" class="page-section">
            <button class="btn btn-white border shadow-sm rounded-pill px-3 mb-4" onclick="showPage('home')">
                <i class="bi bi-arrow-left me-1"></i> Kembali ke Halaman Utama
            </button>
            <div class="card card-modern border-0">
                <div class="card-body p-4 p-md-5">
                    <span class="badge rounded-pill bg-primary-subtle text-primary border border-primary-subtle px-3 py-2 mb-3" id="detailCategory">Kategori</span>
                    <h2 class="fw-bold mb-3" id="detailTitle">Judul Informasi</h2>
                    <div class="d-flex flex-wrap gap-3 text-muted small pb-3 mb-4 border-bottom" id="detailMeta">
                        <span><i class="bi bi-calendar3 me-1"></i> Tanggal</span>
                        <span><i class="bi bi-person-badge me-1"></i> Divisi</span>
                    </div>
                    <div class="fs-5 lh-lg text-secondary" id="detailContent">
                        Isi lengkap informasi perusahaan...
                    </div>
                </div>
            </div>
        </section>

        <!-- C. HALAMAN LOGIN -->
        <section id="page-login" class="page-section">
            <div class="row justify-content-center my-4">
                <div class="col-md-5">
                    <div class="card card-modern border-0">
                        <div class="card-body p-4 p-md-5">
                            <div class="text-center mb-4">
                                <div class="d-inline-flex align-items-center justify-content-center bg-primary-subtle text-primary rounded-circle mb-3" style="width: 56px; height: 56px;">
                                    <i class="bi bi-shield-lock-fill fs-4"></i>
                                </div>
                                <h3 class="fw-bold mb-1">Login Sistem</h3>
                                <p class="text-muted small mb-0">Masuk untuk mengakses Halaman Menu Utama</p>
                            </div>

                            <div id="loginAlert" class="alert alert-danger rounded-3 d-none" role="alert"></div>

                            <form onsubmit="handleLogin(event)">
                                <div class="mb-3">
                                    <label class="form-label fw-semibold">Username</label>
                                    <input type="text" id="loginUsername" class="form-control form-control-lg rounded-3" placeholder="Masukkan username (admin)" required>
                                </div>
                                <div class="mb-4">
                                    <label class="form-label fw-semibold">Password</label>
                                    <input type="password" id="loginPassword" class="form-control form-control-lg rounded-3" placeholder="Masukkan password (123456)" required>
                                </div>
                                <button type="submit" class="btn btn-primary btn-lg w-100 rounded-3 fw-semibold shadow-sm">
                                    Masuk Sekarang
                                </button>
                            </form>

                            <div class="text-center mt-4 pt-3 border-top">
                                <small class="text-muted">Belum punya akun? <a href="#" class="fw-semibold text-decoration-none" onclick="showPage('register')">Registrasi di sini</a></small><br>
                                <small class="text-secondary">Akun demo: <b>admin</b> / <b>123456</b></small>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- D. HALAMAN REGISTRASI -->
        <section id="page-register" class="page-section">
            <div class="row justify-content-center my-3">
                <div class="col-md-6">
                    <div class="card card-modern border-0">
                        <div class="card-body p-4 p-md-5">
                            <div class="text-center mb-4">
                                <div class="d-inline-flex align-items-center justify-content-center bg-success-subtle text-success rounded-circle mb-3" style="width: 56px; height: 56px;">
                                    <i class="bi bi-person-plus-fill fs-4"></i>
                                </div>
                                <h3 class="fw-bold mb-1">Registrasi Akun</h3>
                                <p class="text-muted small mb-0">Buat akun baru untuk mengelola informasi perusahaan</p>
                            </div>

                            <form onsubmit="handleRegister(event)">
                                <div class="mb-3">
                                    <label class="form-label fw-semibold">Nama Lengkap</label>
                                    <input type="text" id="regNama" class="form-control rounded-3" placeholder="Masukkan nama lengkap" required>
                                </div>
                                <div class="mb-3">
                                    <label class="form-label fw-semibold">Username</label>
                                    <input type="text" id="regUsername" class="form-control rounded-3" placeholder="Buat username" required>
                                </div>
                                <div class="mb-3">
                                    <label class="form-label fw-semibold">Email Perusahaan</label>
                                    <input type="email" id="regEmail" class="form-control rounded-3" placeholder="nama@nusantaratech.co.id" required>
                                </div>
                                <div class="mb-4">
                                    <label class="form-label fw-semibold">Password</label>
                                    <input type="password" id="regPassword" class="form-control rounded-3" placeholder="Minimal 6 karakter" required>
                                </div>
                                <button type="submit" class="btn btn-success btn-lg w-100 rounded-3 fw-semibold shadow-sm">
                                    Daftar Akun
                                </button>
                            </form>

                            <div class="text-center mt-4 pt-3 border-top">
                                <small class="text-muted">Sudah punya akun? <a href="#" class="fw-semibold text-decoration-none" onclick="showPage('login')">Login di sini</a></small>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- E. HALAMAN MENU UTAMA (Setelah Berhasil Login) -->
        <section id="page-dashboard" class="page-section">
            <div class="d-flex flex-wrap justify-content-between align-items-center gap-3 mb-4">
                <div>
                    <span class="badge rounded-pill bg-primary-subtle text-primary mb-1">Dashboard Pengelola</span>
                    <h2 class="fw-bold mb-0">Halaman Menu Utama</h2>
                    <p class="text-muted mb-0">Kelola Data Informasi Perusahaan (Terhubung ke CRUD API Project 2)</p>
                </div>
                <button class="btn btn-primary rounded-pill px-4 py-2 fw-semibold shadow-sm" onclick="openFormModal()">
                    <i class="bi bi-plus-circle me-1"></i> Tambah Informasi
                </button>
            </div>

            <div class="card card-modern border-0">
                <div class="card-body p-3 p-md-4">
                    <div class="table-responsive">
                        <table class="table table-hover align-middle mb-0">
                            <thead class="table-light">
                                <tr>
                                    <th>ID</th>
                                    <th>Judul Informasi</th>
                                    <th>Kategori</th>
                                    <th>Divisi / Penulis</th>
                                    <th>Tanggal</th>
                                    <th class="text-center">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="dashboardTableBody">
                                <!-- Data tabel dirender via JS -->
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- Modal Tambah/Edit Data untuk Menu Utama -->
    <div class="modal fade" id="dataModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content border-0 rounded-4 shadow">
                <form onsubmit="saveCompanyInfo(event)">
                    <div class="modal-header border-0 pb-0">
                        <h5 class="modal-title fw-bold" id="modalTitle">Tambah Informasi Perusahaan</h5>
                        <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                    </div>
                    <div class="modal-body">
                        <input type="hidden" id="infoId">
                        <div class="mb-3">
                            <label class="form-label fw-semibold">Judul Informasi</label>
                            <input type="text" id="infoTitle" class="form-control rounded-3" required>
                        </div>
                        <div class="mb-3">
                            <label class="form-label fw-semibold">Kategori</label>
                            <select id="infoCategory" class="form-select rounded-3" required>
                                <option value="Profil Perusahaan">Profil Perusahaan</option>
                                <option value="Layanan & Produk">Layanan &amp; Produk</option>
                                <option value="Pengumuman">Pengumuman</option>
                                <option value="Karier">Karier</option>
                            </select>
                        </div>
                        <div class="mb-3">
                            <label class="form-label fw-semibold">Divisi / Penulis</label>
                            <input type="text" id="infoAuthor" class="form-control rounded-3" placeholder="Contoh: Divisi IT & Humas" required>
                        </div>
                        <div class="mb-3">
                            <label class="form-label fw-semibold">Ringkasan Singkat</label>
                            <input type="text" id="infoSummary" class="form-control rounded-3" required>
                        </div>
                        <div class="mb-2">
                            <label class="form-label fw-semibold">Isi Lengkap Informasi</label>
                            <textarea id="infoContent" class="form-control rounded-3" rows="4" required></textarea>
                        </div>
                    </div>
                    <div class="modal-footer border-0 pt-0">
                        <button type="button" class="btn btn-light rounded-pill px-3" data-bs-dismiss="modal">Batal</button>
                        <button type="submit" class="btn btn-primary rounded-pill px-4 fw-semibold">Simpan Data</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- FOOTER WAJIB DI SEMUA HALAMAN -->
    <footer class="footer-custom text-center py-3 mt-auto">
        <div class="container">
            <p class="mb-0 fw-semibold small">@Copyright by 24552011168_Danny Ahmad G_TIF RP 24E CNS</p>
        </div>
    </footer>

    <!-- Bootstrap JS & Script Aplikasi -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        const API_URL = 'http://localhost:3000/api/informasi';

    let companyData = [
            {
                id: 1,
                title: "Profil & Visi Misi PT Nusantara Tech",
                category: "Profil Perusahaan",
                author: "Manajemen Eksekutif",
                date: "2026-11-10",
                summary: "Mengenal lebih dekat perjalanan, visi transformasi digital, dan nilai utama perusahaan kami.",
                content: "PT Nusantara Tech berdiri sebagai perusahaan penyedia solusi perangkat lunak, keamanan jaringan, dan integrasi sistem ERP untuk mendukung transformasi digital di Indonesia. Visi kami adalah menjadi mitra teknologi paling tepercaya dengan standar keandalan tinggi."
            },
            {
                id: 2,
                title: "Layanan Cloud & Keamanan Siber Enterprise",
                category: "Layanan & Produk",
                author: "Divisi Infrastruktur & Security",
                date: "2026-11-15",
                summary: "Solusi perlindungan data terpadu dan manajemen server cloud berkecepatan tinggi.",
                content: "Kami menyediakan layanan audit keamanan jaringan, penetration testing, serta migrasi infrastruktur cloud dengan standar enkripsi tingkat tinggi untuk menjaga kontinuitas bisnis klien."
            },
            {
                id: 3,
                title: "Ekspansi Kantor Cabang Baru di Bandung",
                category: "Pengumuman",
                author: "Divisi Humas",
                date: "2026-11-20",
                summary: "Peresmian pusat riset dan pengembangan (R&D) baru di Kota Bandung.",
                content: "Dalam rangka meningkatkan kapasitas inovasi, PT Nusantara Tech resmi membuka pusat riset dan pengembangan baru di Bandung yang berfokus pada pengembangan sistem informasi modern dan keamanan siber."
            },
            {
                id: 4,
                title: "Rekrutmen Software Engineer & Network Specialist",
                category: "Karier",
                author: "Divisi HRD",
                date: "2026-11-22",
                summary: "Kesempatan bergabung bersama tim pengembang teknologi kami untuk talenta muda.",
                content: "PT Nusantara Tech membuka lowongan untuk posisi Fullstack Web Developer dan Network Security Engineer. Kirimkan portofolio serta CV terbaik Anda melalui portal rekrutmen resmi kami."
            },
            {
                id: 5,
                title: "Struktur Organisasi & Tata Kelola Perusahaan",
                category: "Profil Perusahaan",
                author: "Sekretariat Perusahaan",
                date: "2026-11-23",
                summary: "Transparansi tata kelola, pembagian divisi strategis, dan komitmen kepatuhan regulasi.",
                content: "Struktur organisasi PT Nusantara Tech dirancang untuk mendukung kolaborasi cepat antar divisi Produk, Keamanan Informasi, Operasional, dan Layanan Klien dengan prinsip Good Corporate Governance (GCG)."
            },
            {
                id: 6,
                title: "Platform ERP & Otomasi Bisnis Terintegrasi",
                category: "Layanan & Produk",
                author: "Divisi Enterprise Solutions",
                date: "2026-11-24",
                summary: "Sistem manajemen inventaris, keuangan, dan operasional terpusat untuk skala bisnis.",
                content: "Platform ERP kami membantu perusahaan mengotomatisasi pencatatan stok, alur persetujuan, dan pelaporan keuangan real-time dengan antarmuka yang mudah diadopsi oleh tim operasional."
            },
            {
                id: 7,
                title: "Pemeliharaan Terjadwal Server Utama Akhir Pekan",
                category: "Pengumuman",
                author: "Divisi NOC & Infrastruktur",
                date: "2026-11-25",
                summary: "Pemberitahuan peningkatan kapasitas jaringan dan pembaruan keamanan sistem.",
                content: "Akan dilakukan peningkatan kapasitas bandwidth serta pembaruan patch keamanan pada klaster server utama. Layanan portal diproyeksikan tetap optimal dengan potensi jeda singkat kurang dari 10 menit."
            },
            {
                id: 8,
                title: "Program Magang Mahasiswa IT & Keamanan Jaringan",
                category: "Karier",
                author: "Divisi HRD & Talent Development",
                date: "2026-11-26",
                summary: "Wadah praktik industri langsung bagi mahasiswa semester akhir di bidang teknologi.",
                content: "Program magang berdurasi 3 hingga 6 bulan ini membekali peserta dengan pengalaman kerja nyata pada pengembangan web modern, analisis sistem, dan pemantauan keamanan jaringan."
            },
            {
                id: 9,
                title: "Sertifikasi Standar Keamanan & Kualitas Layanan",
                category: "Profil Perusahaan",
                author: "Divisi Quality Assurance",
                date: "2026-11-27",
                summary: "Komitmen menjaga kualitas perangkat lunak dan keamanan data sesuai standar industri.",
                content: "Setiap rilis produk dan layanan di PT Nusantara Tech melalui tahapan pengujian kualitas menyeluruh, tinjauan kode, dan evaluasi risiko keamanan sebelum diserahkan kepada pengguna."
            },
            {
                id: 10,
                title: "Solusi SOC Monitoring & Incident Response 24/7",
                category: "Layanan & Produk",
                author: "Divisi Security Operations",
                date: "2026-11-28",
                summary: "Pemantauan ancaman siber nonstop dan respons cepat terhadap insiden keamanan.",
                content: "Tim Security Operations Center (SOC) kami memantau log jaringan dan aktivitas sistem sepanjang waktu untuk mendeteksi anomali sejak dini serta meminimalkan dampak potensi serangan siber."
            },
            {
                id: 11,
                title: "Kemitraan Akademik & Kampus Teknologi",
                category: "Pengumuman",
                author: "Divisi Kemitraan Strategis",
                date: "2026-11-29",
                summary: "Kolaborasi riset, seminar teknologi, dan pengembangan talenta digital bersama perguruan tinggi.",
                content: "PT Nusantara Tech menjalin kerja sama strategis dengan berbagai institusi pendidikan untuk menyelenggarakan workshop praktis, studi kasus industri, dan riset terapan."
            },
            {
                id: 12,
                title: "Lowongan UI/UX Designer & QA Automation Engineer",
                category: "Karier",
                author: "Divisi HRD",
                date: "2026-11-30",
                summary: "Peluang berkarier merancang pengalaman pengguna intuitif dan pengujian otomatis.",
                content: "Kami mencari UI/UX Designer yang fokus pada desain antarmuka bersih dan aksesibel serta QA Engineer yang berpengalaman menyusun skenario pengujian otomatis untuk aplikasi web."
            }
        ];

        let registeredUsers = [
            { username: "admin", password: "123456", nama: "Administrator" }
        ];

        let isLoggedIn = false;
        let currentUser = "";
        let activeCategory = "Semua";
        let dataModalInstance;

        document.addEventListener("DOMContentLoaded", () => {
            dataModalInstance = new bootstrap.Modal(document.getElementById('dataModal'));
            loadDataFromAPI();
        });

        async function loadDataFromAPI() {
            const badgeEl = document.getElementById('apiStatusBadge');
            try {
                const response = await fetch(API_URL);
                if (response.ok) {
                    const result = await response.json();
                    companyData = result.data || result;
                    badgeEl.textContent = "API Aktif";
                }
            } catch (error) {
                badgeEl.textContent = "Data Lokal";
            }
            document.getElementById('totalInfoCount').textContent = companyData.length;
            renderHomeCards();
            renderDashboardTable();
        }

        function showPage(pageName) {
            if (pageName === 'dashboard' && !isLoggedIn) {
                alert("Silakan login terlebih dahulu untuk mengakses Halaman Menu Utama!");
                showPage('login');
                return;
            }

            document.querySelectorAll('.page-section').forEach(section => {
                section.classList.remove('active');
            });
            document.getElementById(`page-${pageName}`).classList.add('active');
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function filterCategory(category, btnEl) {
            activeCategory = category;
            document.querySelectorAll('.filter-btn').forEach(btn => btn.classList.remove('active'));
            if (btnEl) btnEl.classList.add('active');
            renderHomeCards();
        }

        function renderHomeCards() {
            const container = document.getElementById('companyInfoContainer');
            container.innerHTML = '';

            const filteredData = activeCategory === 'Semua'
                ? companyData
                : companyData.filter(item => item.category === activeCategory);

            if (filteredData.length === 0) {
                container.innerHTML = `
                    <div class="col-12">
                        <div class="card card-modern p-5 text-center text-muted">
                            Belum ada informasi pada kategori <b>${activeCategory}</b>.
                        </div>
                    </div>
                `;
                return;
            }

            filteredData.forEach(item => {
                container.innerHTML += `
                    <div class="col-md-6 col-lg-3">
                        <div class="card h-100 card-info" onclick="showDetail(${item.id})">
                            <div class="card-body p-4 d-flex flex-column">
                                <span class="badge rounded-pill bg-primary-subtle text-primary align-self-start mb-3 px-3 py-2">${item.category}</span>
                                <h5 class="card-title fw-bold mb-2">${item.title}</h5>
                                <p class="card-text text-muted small flex-grow-1 mb-3">${item.summary}</p>
                                <div class="pt-3 border-top d-flex justify-content-between align-items-center">
                                    <small class="text-secondary"><i class="bi bi-calendar3 me-1"></i>${item.date}</small>
                                    <span class="text-primary fw-semibold small">Detail <i class="bi bi-arrow-right"></i></span>
                                </div>
                            </div>
                        </div>
                    </div>
                `;
            });
        }

        function showDetail(id) {
            const info = companyData.find(item => item.id === id);
            if (info) {
                document.getElementById('detailCategory').textContent = info.category;
                document.getElementById('detailTitle').textContent = info.title;
                document.getElementById('detailMeta').innerHTML = `
                    <span><i class="bi bi-calendar3 me-1"></i> Dipublikasikan pada ${info.date}</span>
                    <span><i class="bi bi-building me-1"></i> Oleh ${info.author}</span>
                `;
                document.getElementById('detailContent').textContent = info.content;
                showPage('detail');
            }
        }

        function handleLogin(event) {
            event.preventDefault();
            const usernameInput = document.getElementById('loginUsername').value.trim();
            const passwordInput = document.getElementById('loginPassword').value.trim();
            const alertBox = document.getElementById('loginAlert');

            const matchedUser = registeredUsers.find(
                u => u.username === usernameInput && u.password === passwordInput
            );

            if (matchedUser) {
                isLoggedIn = true;
                currentUser = matchedUser.nama;
                alertBox.classList.add('d-none');

                document.getElementById('authButtons').classList.add('d-none');
                document.getElementById('userSession').classList.remove('d-none');
                document.getElementById('userSession').classList.add('d-flex');
                document.getElementById('navMenuUtama').classList.remove('d-none');
                document.getElementById('loggedUserText').textContent = `Halo, ${currentUser}`;

                renderDashboardTable();
                showPage('dashboard');
            } else {
                alertBox.textContent = "Login Gagal! Username atau Password tidak sesuai.";
                alertBox.classList.remove('d-none');
            }
        }

        function handleRegister(event) {
            event.preventDefault();
            const nama = document.getElementById('regNama').value.trim();
            const username = document.getElementById('regUsername').value.trim();
            const password = document.getElementById('regPassword').value.trim();

            if (registeredUsers.some(u => u.username === username)) {
                alert("Username sudah digunakan, silakan pilih username lain.");
                return;
            }

            registeredUsers.push({ username, password, nama });
            alert("Registrasi berhasil! Silakan login dengan akun baru Anda.");
            event.target.reset();
            showPage('login');
        }

        function handleLogout() {
            isLoggedIn = false;
            currentUser = "";
            document.getElementById('authButtons').classList.remove('d-none');
            document.getElementById('userSession').classList.add('d-none');
            document.getElementById('userSession').classList.remove('d-flex');
            document.getElementById('navMenuUtama').classList.add('d-none');
            showPage('home');
        }

        function renderDashboardTable() {
            const tbody = document.getElementById('dashboardTableBody');
            tbody.innerHTML = '';

            companyData.forEach(item => {
                tbody.innerHTML += `
                    <tr>
                        <td class="fw-semibold">#${item.id}</td>
                        <td class="fw-semibold">${item.title}</td>
                        <td><span class="badge rounded-pill bg-info-subtle text-dark px-3 py-2">${item.category}</span></td>
                        <td>${item.author}</td>
                        <td>${item.date}</td>
                        <td class="text-center">
                            <button class="btn btn-warning btn-sm rounded-pill px-3 me-1" onclick="editCompanyInfo(${item.id})">Edit</button>
                            <button class="btn btn-danger btn-sm rounded-pill px-3" onclick="deleteCompanyInfo(${item.id})">Hapus</button>
                        </td>
                    </tr>
                `;
            });
        }

        function openFormModal() {
            document.getElementById('modalTitle').textContent = "Tambah Informasi Perusahaan";
            document.getElementById('infoId').value = "";
            document.getElementById('infoTitle').value = "";
            document.getElementById('infoCategory').value = "Profil Perusahaan";
            document.getElementById('infoAuthor').value = "";
            document.getElementById('infoSummary').value = "";
            document.getElementById('infoContent').value = "";
            dataModalInstance.show();
        }

        function editCompanyInfo(id) {
            const item = companyData.find(d => d.id === id);
            if (!item) return;

            document.getElementById('modalTitle').textContent = "Edit Informasi Perusahaan";
            document.getElementById('infoId').value = item.id;
            document.getElementById('infoTitle').value = item.title;
            document.getElementById('infoCategory').value = item.category;
            document.getElementById('infoAuthor').value = item.author;
            document.getElementById('infoSummary').value = item.summary;
            document.getElementById('infoContent').value = item.content;
            dataModalInstance.show();
        }

        async function saveCompanyInfo(event) {
            event.preventDefault();
            const id = document.getElementById('infoId').value;
            const payload = {
                title: document.getElementById('infoTitle').value,
                category: document.getElementById('infoCategory').value,
                author: document.getElementById('infoAuthor').value,
                summary: document.getElementById('infoSummary').value,
                content: document.getElementById('infoContent').value,
                date: new Date().toISOString().split('T')[0]
            };

            try {
                if (id) {
                    const res = await fetch(`${API_URL}/${id}`, {
                        method: 'PUT',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error();
                } else {
                    const res = await fetch(API_URL, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error();
                }
                await loadDataFromAPI();
            } catch (err) {
                if (id) {
                    const index = companyData.findIndex(d => d.id == id);
                    companyData[index] = { id: Number(id), ...payload };
                } else {
                    const newId = companyData.length ? Math.max(...companyData.map(d => d.id)) + 1 : 1;
                    companyData.push({ id: newId, ...payload });
                }
                document.getElementById('totalInfoCount').textContent = companyData.length;
                renderHomeCards();
                renderDashboardTable();
            }

            dataModalInstance.hide();
        }

        async function deleteCompanyInfo(id) {
            if (!confirm("Yakin ingin menghapus informasi ini?")) return;

            try {
                const res = await fetch(`${API_URL}/${id}`, { method: 'DELETE' });
                if (!res.ok) throw new Error();
                await loadDataFromAPI();
            } catch (err) {
                companyData = companyData.filter(d => d.id !== id);
                document.getElementById('totalInfoCount').textContent = companyData.length;
                renderHomeCards();
                renderDashboardTable();
            }
        }
    </script>
</body>
</html>

# Project 2
<img width="1200" height="716" alt="image" src="https://github.com/user-attachments/assets/e8bfed7e-3e7a-4353-b1fa-a0168458dd41" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c124d19e-458c-464b-8c66-145c09cca919" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/566bb821-be0b-4267-895a-2d217cb3c1fa" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/f4b49a41-ac5d-4420-aae6-70e0203358b8" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/4ca2b7f1-63e4-4e15-b730-bd3d0cdae1c4" />
