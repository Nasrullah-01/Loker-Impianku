<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Loker Impianku - Portal Lowongan Kerja Terpercaya</title>
  <style>
    /* Reset & Variabel Warna */
    :root {
      --biru-utama: #0284c7;
      --biru-gelap: #0369a1;
      --biru-muda: #e0f2fe;
      --teks-gelap: #0f172a;
      --teks-abu: #475569;
      --putih: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background-color: #f8fafc;
      color: var(--teks-gelap);
      line-height: 1.6;
    }

    /* Navigasi */
    nav {
      background-color: var(--putih);
      padding: 1rem 5%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
      position: sticky;
      top: 0;
      z-index: 100;
    }

    .logo {
      font-size: 1.5rem;
      font-weight: 800;
      color: var(--biru-utama);
      text-decoration: none;
    }

    .logo span {
      color: var(--teks-gelap);
    }

    .btn-nav {
      background-color: var(--biru-utama);
      color: var(--putih);
      padding: 0.6rem 1.2rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.9rem;
      transition: background 0.3s;
    }

    .btn-nav:hover {
      background-color: var(--biru-gelap);
    }

    /* Hero Section dengan Pola Titik Halus Biru */
    .hero {
      background-color: #f0f9ff;
      background-image: radial-gradient(#38bdf8 1.2px, transparent 1.2px);
      background-size: 20px 20px;
      padding: 4rem 5%;
      text-align: center;
      border-bottom: 1px solid #bae6fd;
    }

    .hero h1 {
      font-size: 2.2rem;
      color: var(--teks-gelap);
      margin-bottom: 0.8rem;
    }

    .hero p {
      color: var(--teks-abu);
      max-width: 600px;
      margin: 0 auto 2rem auto;
      font-size: 1.05rem;
    }

    /* Kotak Pencarian */
    .search-box {
      background: var(--putih);
      padding: 1rem;
      border-radius: 12px;
      box-shadow: 0 10px 25px rgba(2, 132, 199, 0.12);
      max-width: 800px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
    }

    .search-box input {
      flex: 1;
      min-width: 200px;
      padding: 0.8rem 1rem;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 1rem;
    }

    .search-box button {
      background-color: var(--biru-utama);
      color: var(--putih);
      border: none;
      padding: 0.8rem 2rem;
      border-radius: 8px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.3s;
    }

    .search-box button:hover {
      background-color: var(--biru-gelap);
    }

    /* Container Utama */
    .container {
      max-width: 1000px;
      margin: 3rem auto;
      padding: 0 5%;
    }

    .section-title {
      font-size: 1.5rem;
      margin-bottom: 1.5rem;
      color: var(--teks-gelap);
      border-left: 4px solid var(--biru-utama);
      padding-left: 0.8rem;
    }

    /* Kartu Lowongan */
    .job-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 1.5rem;
    }

    .job-card {
      background: var(--putih);
      padding: 1.5rem;
      border-radius: 12px;
      border: 1px solid #e2e8f0;
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .job-card:hover {
      transform: translateY(-4px);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.06);
    }

    .job-badge {
      display: inline-block;
      background: var(--biru-muda);
      color: var(--biru-gelap);
      font-size: 0.75rem;
      font-weight: 700;
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
      margin-bottom: 0.8rem;
    }

    .job-card h3 {
      font-size: 1.2rem;
      margin-bottom: 0.3rem;
    }

    .company-name {
      color: var(--teks-abu);
      font-weight: 600;
      font-size: 0.95rem;
      margin-bottom: 0.8rem;
    }

    .job-meta {
      font-size: 0.85rem;
      color: var(--teks-abu);
      margin-bottom: 1.2rem;
    }

    .btn-apply {
      display: block;
      text-align: center;
      background-color: #f1f5f9;
      color: var(--biru-utama);
      padding: 0.6rem;
      border-radius: 8px;
      text-decoration: none;
      font-weight: 600;
      transition: all 0.3s;
    }

    .btn-apply:hover {
      background-color: var(--biru-utama);
      color: var(--putih);
    }

    /* Bagian Pendaftaran Perusahaan (Mitra) */
    .partner-section {
      background: var(--putih);
      border-radius: 16px;
      padding: 2.5rem;
      margin-top: 4rem;
      border: 2px solid var(--biru-muda);
      box-shadow: 0 10px 30px rgba(2, 132, 199, 0.08);
    }

    .price-tag {
      background: var(--biru-muda);
      color: var(--biru-gelap);
      padding: 1rem;
      border-radius: 10px;
      margin: 1rem 0 1.5rem 0;
      font-weight: 600;
    }

    .form-group {
      margin-bottom: 1.2rem;
    }

    .form-group label {
      display: block;
      font-weight: 600;
      margin-bottom: 0.4rem;
      font-size: 0.95rem;
    }

    .form-group input, .form-group textarea {
      width: 100%;
      padding: 0.8rem;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 1rem;
    }

    .btn-submit-wa {
      width: 100%;
      background-color: #16a34a;
      color: var(--putih);
      border: none;
      padding: 1rem;
      border-radius: 8px;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      transition: background 0.3s;
    }

    .btn-submit-wa:hover {
      background-color: #15803d;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 2rem 5%;
      margin-top: 4rem;
      background-color: var(--teks-gelap);
      color: #94a3b8;
      font-size: 0.9rem;
    }

    @media (max-width: 600px) {
      .hero h1 { font-size: 1.7rem; }
      .search-box button { width: 100%; }
    }
  </style>
</head>
<body>

  <!-- Navigasi -->
  <nav>
    <a href="#" class="logo">Loker<span>Impianku</span></a>
    <a href="#daftar-perusahaan" class="btn-nav">+ Pasang Loker</a>
  </nav>

  <!-- Hero & Pencarian -->
  <header class="hero">
    <h1>Temukan Karier Impianmu Hari Ini</h1>
    <p>Ribuan peluang kerja terbaru dari perusahaan terpercaya di seluruh Indonesia siap menantimu.</p>
    
    <div class="search-box">
      <input type="text" id="inputPosisi" placeholder="Posisi atau kata kunci (misal: Admin, Staf)..." onkeyup="filterLoker()">
      <input type="text" id="inputLokasi" placeholder="Kota atau Provinsi..." onkeyup="filterLoker()">
      <button onclick="filterLoker()">Cari Loker</button>
    </div>
  </header>

  <!-- Daftar Lowongan -->
  <main class="container">
    <h2 class="section-title">Lowongan Kerja Terbaru</h2>
    
    <div class="job-grid" id="daftarLoker">
      <!-- Loker 1 -->
      <div class="job-card" data-posisi="staff administrasi keuangan" data-lokasi="bima ntb">
        <span class="job-badge">Full Time</span>
        <h3>Staff Administrasi & Keuangan</h3>
        <div class="company-name">PT Maju Bersama Sejahtera</div>
        <div class="job-meta">📍 Bima, NTB • 💰 Rp 3.500.000 - Rp 4.500.000</div>
        <a href="https://wa.me" target="_blank" class="btn-apply">Lamar Sekarang</a>
      </div>

      <!-- Loker 2 -->
      <div class="job-card" data-posisi="digital marketing media sosial" data-lokasi="mataram lombok">
        <span class="job-badge">Full Time</span>
        <h3>Digital Marketing Specialist</h3>
        <div class="company-name">CV Kreatif Nusantara</div>
        <div class="job-meta">📍 Mataram, NTB • 💰 Rp 4.000.000 - Rp 5.500.000</div>
        <a href="https://wa.me" target="_blank" class="btn-apply">Lamar Sekarang</a>
      </div>

      <!-- Loker 3 -->
      <div class="job-card" data-posisi="customer service kasir" data-lokasi="jakarta selatan">
        <span class="job-badge">Kontrak</span>
        <h3>Customer Service Officer</h3>
        <div class="company-name">PT Bintang Niaga Indonesia</div>
        <div class="job-meta">📍 Jakarta Selatan • 💰 Rp 5.000.000 - Rp 6.000.000</div>
        <a href="https://wa.me" target="_blank" class="btn-apply">Lamar Sekarang</a>
      </div>
    </div>

    <!-- Pendaftaran Perusahaan & Sistem Pembayaran -->
    <section class="partner-section" id="daftar-perusahaan">
      <h2 class="section-title">Daftarkan Perusahaan & Pasang Loker</h2>
      <p>Jangkau ribuan pencari kerja potensial dengan menayangkan lowongan perusahaan Anda di <strong>Loker Impianku</strong>.</p>
      
      <div class="price-tag">
        💳 Biaya Registrasi Mitra Perusahaan: <strong>Rp 1.000.000</strong> (Tayang Penuh + Promosi Prioritas)<br>
        <small>Transfer ke Rekening: <strong>BCA 1234567890</strong> a.n. <strong>Nasrullah, S.E.</strong></small>
      </div>

      <form onsubmit="kirimPendaftaranWA(event)">
        <div class="form-group">
          <label>Nama Perusahaan / Instansi *</label>
          <input type="text" id="namaPerusahaan" required placeholder="Contoh: PT Sumber Makmur Abadi">
        </div>
        <div class="form-group">
          <label>Nama PIC / HRD *</label>
          <input type="text" id="namaPic" required placeholder="Nama lengkap penanggung jawab">
        </div>
        <div class="form-group">
          <label>Posisi Lowongan yang Dibuka *</label>
          <input type="text" id="posisiDibuka" required placeholder="Contoh: Supervisor Gudang, Kasir">
        </div>
