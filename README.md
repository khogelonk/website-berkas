<html lang="id"> <!-- Awal dokumen HTML, bahasa Indonesia -->
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Profil Kelurahan Berkas</title>
  <meta name="description" content="Website profil Kelurahan Berkas: informasi layanan, struktur organisasi, berita, dan kontak." />

  <!-- ===================== CSS ===================== -->
  <style>
    :root {
      --brand: #052aa5;
      --accent: #00f40c;
      --light: #f9f9f9;
      --dark: #222;
    }

    body {
      margin: 0;
      font-family: Arial, sans-serif;
      line-height: 1.6;
      color: var(--dark);
      background: url("background.jpeg") no-repeat center center fixed;
      background-size: cover;
    }

    h1, h2, h3 {
      margin-top: 0;
      color: var(--brand);
    }

    a {
      color: var(--brand);
      text-decoration: none;
    }

    .container {
      width: 90%;
      max-width: 1100px;
      margin: auto;
      padding: 20px 0;
    }

    header {
      background: var(--brand);
      color: white;
      padding: 10px 0;
      position: sticky;
      top: 0;
      z-index: 1000;
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    nav .brand {
      font-size: 1.3rem;
      font-weight: bold;
      color: white;
    }

    nav .menu a {
      margin: 0 10px;
      color: white;
    }

    nav .btn {
      background: var(--accent);
      padding: 5px 12px;
      border-radius: 5px;
      color: black;
      font-weight: bold;
    }

    .hero {
      background: url("https://via.placeholder.com/1200x400") center/cover no-repeat;
      color: white;
      text-align: center;
      padding: 100px 20px;
    }

    .hero h1 {
      font-size: 2.5rem;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 20px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }

    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    .table {
      width: 100%;
      border-collapse: collapse;
    }

    .table td {
      border: 1px solid #ddd;
      padding: 8px;
    }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 10px;
    }

    .gallery img {
      width: 100%;
      border-radius: 10px;
    }

    .map {
      width: 100%;
      height: 500px;
      object-fit: cover;
      border-radius: 10px;
    }

    footer {
      text-align: center;
      padding: 20px;
      background: var(--brand);
      color: white;
      margin-top: 20px;
    }

    #struktur .card img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      border-radius: 10px;
      margin-bottom: 10px;
    }

    #berita .card {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }
  </style>
</head>
<body>

  <!-- ====================== NAVBAR ====================== -->
  <header>
    <div class="container">
      <nav>
        <a class="brand" href="#beranda">Kelurahan Berkas</a>
        <div class="menu">
          <a href="#profil">Profil</a>
          <a href="#visi">Visi & Misi</a>
          <a href="#layanan">Layanan</a>
          <a href="#struktur">Struktur</a>
          <a href="#berita">Berita</a>
          <a href="#galeri">Galeri</a>
          <a href="#lokasi">Peta</a>
          <a href="#kontak" class="btn">Kontak</a>
        </div>
      </nav>
    </div>
  </header>

  <!-- ====================== HERO ====================== -->
  <section id="beranda" class="hero">
    <div class="container">
      <h1>Selamat Datang di Website Kelurahan Berkas</h1>
      <p>Pusat informasi layanan publik dan aktivitas masyarakat.</p>
    </div>
  </section>

  <!-- ====================== PROFIL ====================== -->
  <section id="profil">
    <div class="container grid-2">
      <div class="card">
        <h2>Profil Kelurahan</h2>
        <p>Kelurahan Berkas berada di Kecamatan Teluk Segara, Kota Bengkulu. 
           Wilayah ini memiliki potensi ekonomi, sosial, dan budaya yang berkembang.</p>
      </div>
      <div class="card">
        <h3>Data Singkat</h3>
        <table class="table">
          <tbody>
            <tr><td>Kecamatan</td><td>Teluk Segara</td></tr>
            <tr><td>Kota/Kabupaten</td><td>Bengkulu</td></tr>
            <tr><td>Provinsi</td><td>Bengkulu</td></tr>
            <tr><td>Luas Wilayah</td><td>22.876 Ha</td></tr>
            <tr><td>Kode Pos</td><td>38114</td></tr>
            <tr><td>Telepon</td><td>+6285273777590</td></tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- ====================== VISI MISI ====================== -->
  <section id="visi">
    <div class="container grid-2">
      <div class="card">
        <h2>Visi</h2>
        <p>“Menjadi kelurahan yang maju, transparan, dan berdaya saing, terutama dalam dunia kelautan dan perikana.”</p>
      </div>
      <div class="card">
        <h2>Misi</h2>
        <ul>
          <li>Meningkatkan kualitas pelayanan publik.</li>
          <li>Mendorong partisipasi aktif masyarakat.</li>
          <li>Mengembangkan potensi lokal, seperti UMKM dan lain-lain.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ====================== LAYANAN ====================== -->
  <section id="layanan">
    <div class="container">
      <h2>Layanan Kelurahan</h2>
      <div class="grid-3">
        <div class="card">
          <h3>Administrasi Kependudukan</h3>
          <p>KTP, KK, akta lahir, surat pindah.</p>
        </div>
        <div class="card">
          <h3>Surat Pengantar</h3>
          <p>SKTM, domisili, usaha, pernikahan.</p>
        </div>
        <div class="card">
          <h3>Pengaduan Warga</h3>
          <p>Layanan aduan terkait fasilitas umum dan sosial.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================== STRUKTUR ORGANISASI ====================== -->
  <section id="struktur">
    <div class="container">
      <h2>Struktur Organisasi</h2>
      <div class="grid-3">
        <!-- Lurah -->
        <div class="card" style="text-align:center">
          <img src="lurah.jpg" alt="Lurah">
          <h3>Lurah</h3>
          <p>Luna Maswita, S.E</p>
        </div>

        <!-- Sekretaris -->
        <div class="card" style="text-align:center">
          <img src="sekretaris.jpg" alt="Sekretaris">
          <h3>Sekretaris</h3>
          <p>Yeni Abriyanti, S.E</p>
        </div>

        <!-- Kasi Pembangunan -->
        <div class="card" style="text-align:center">
          <img src="kasi_pembangunan.jpg" alt="Kasi Pembangunan">
          <h3>Kasi Pembangunan</h3>
          <p>Wira Yoneta</p>
        </div>

        <!-- Kasi Pelayanan Umum -->
        <div class="card" style="text-align:center">
          <img src="kasi_pelayananumum.jpg" alt="Kasi Pelayanan Umum">
          <h3>Kasi Pelayanan Umum</h3>
          <p>Dien Chandra, S.Sos</p>
        </div>

        <!-- Penata Layanan Operasional -->
        <div class="card" style="text-align:center">
          <img src="penata_layanan.jpg" alt="Penata Layanan Operasional">
          <h3>Penata Layanan Operasional</h3>
          <p>Vevi Selyeni, S.E</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ====================== BERITA ====================== -->
  <section id="berita">
    <div class="container">
      <h2>Berita & Agenda</h2>
      <div class="grid-3">
        <article class="card">
          <h3>Kegiatan 1</h3>
          <p>Kegiatan 1.</p>
        </article>
        <article class="card">
          <h3>Kegiatan 2</h3>
          <p>Kegiatan 2.</p>
        </article>
        <article class="card">
          <h3>Kegiatan 3</h3>
          <p>Kegiatan 3.</p>
        </article>
      </div>
    </div>
  </section>

  <!-- ====================== GALERI ====================== -->
  <section id="galeri">
    <div class="container">
      <h2>Galeri</h2>
      <div class="gallery">
        <img src="foto1.jpg" alt="Kegiatan 1">
        <img src="foto2.jpg" alt="Kegiatan 2">
        <img src="foto3.jpg" alt="Kegiatan 3">
      </div>
    </div>
  </section>

  <!-- ====================== PETA ====================== -->
  <section id="lokasi">
    <div class="container">
      <h2>Peta Lokasi</h2>
      <img src="map.png" alt="Peta Lokasi Kelurahan Berkas" class="map">
    </div>
  </section>

  <!-- ====================== KONTAK ====================== -->
  <section id="kontak">
    <div class="container">
      <h2>Kontak</h2>
      <p>Alamat: Jl. Pari, Ps. Berkas, Kec. Tlk. Segara, Kota Bengkulu, Bengkulu, Indonesia</p>
      <p>Telepon:+6285273777590</p>
      <p>Email: kelurahan@berkas.go.id</p>
    </div>
  </section>

  <!-- ====================== FOOTER ====================== -->
  <footer>
    <div class="container">
      <p>© 2025 Kelurahan Berkas "KKN 25 UNIVERSITAS MUHAMMADIYAH BENGKULU"</p>
    </div>
  </footer>

</body>
</html>
