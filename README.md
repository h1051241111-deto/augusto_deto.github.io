<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Biodata Augusto Deto Delarose</title>

  <!-- Bootstrap CSS -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">

  <!-- Bootstrap Icons -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap-icons/font/bootstrap-icons.css" rel="stylesheet">

  <!-- Animate.css -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>

  <style>
    body {
      font-family: 'Segoe UI', sans-serif;
      scroll-behavior: smooth; /* Smooth scrolling */
    }

    /* Navbar */
    .navbar {
      transition: background 0.3s;
    }
    .navbar.scrolled {
      background: rgba(0, 0, 0, 0.9) !important;
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), 
                  url("background-saya.jpg") no-repeat center center;
      background-size: cover;
      height: 100vh;
      color: rgb(255, 255, 255);
      text-align: center;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .profile-img {
      width: 180px;
      height: 180px;
      border-radius: 50%;
      border: 5px solid #fff;
      object-fit: cover;
      margin-bottom: 20px;
    }

    .social-icons a {
      font-size: 1.8rem;
      margin: 0 10px;
      color: rgb(255, 255, 255);
      transition: 0.3s;
    }
    .social-icons a:hover {
      color: #ffc107;
    }

    section {
      padding: 70px 0;
      scroll-margin-top: 70px;
    }

    .gallery img {
      border-radius: 15px;
      transition: transform 0.3s;
    }
    .gallery img:hover {
      transform: scale(1.05);
    }

    footer {
      background: #111;
      color: rgb(255, 255, 255);
      padding: 20px;
    }
  </style>
</head>
<body>

  <!-- Navbar -->
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark fixed-top shadow">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#hero">Biodata Saya</a>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse justify-content-end" id="navbarNav">
        <ul class="navbar-nav">
          <li class="nav-item"><a class="nav-link active" href="#hero">Beranda</a></li>
          <li class="nav-item"><a class="nav-link" href="#tentang">Tentang</a></li>
          <li class="nav-item"><a class="nav-link" href="#pendidikan">Pendidikan</a></li>
          <li class="nav-item"><a class="nav-link" href="#skill">Skill & Hobi</a></li>
          <li class="nav-item"><a class="nav-link" href="#galeri">Galeri</a></li>
          <li class="nav-item"><a class="nav-link" href="#kontak">Kontak</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- Hero Section -->
  <section id="hero" class="hero">
    <div>
      <img src="Foto_profil.jpg" alt="Foto Profil" class="profile-img animate__animated animate__fadeInDown">
      <h1 class="display-4 animate__animated animate__fadeInUp">Halo, Saya <span class="text-warning">Augusto Deto Delarose</span></h1>
      <p class="lead animate__animated animate__fadeInUp">Mahasiswa Rekayasa Sistem Komputer | Web Developer (AMINN)</p>

      <a href="#tentang" class="btn btn-warning btn-lg mt-3 animate__animated animate__pulse animate__infinite">
        Tentang Saya <i class="bi bi-arrow-down"></i>
      </a>

      <div class="mt-4 social-icons">
        <a href="#"><i class="bi bi-facebook"></i></a>
        <a href="#"><i class="bi bi-instagram"></i></a>
      </div>
    </div>
  </section>

  <!-- Tentang Saya -->
  <section id="tentang" class="container text-center">
    <h2 class="text-primary mb-4">Tentang Saya</h2>
    <p class="col-md-8 mx-auto">
      Halo! Saya adalah seseorang mahasiswa yang memiliki rasa ketertarikan terhadap dunia teknologi informasi.
      Website ini saya buat sebagai latihan serta memperdalam keingintahuan saya:)
    </p>
  </section>

  <!-- Pendidikan -->
  <section id="pendidikan" class="bg-light">
    <div class="container">
      <h2 class="text-center text-primary mb-4">Pendidikan</h2>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="card p-3 shadow text-center">
            <h5>SD Negeri 14 Teraju</h5>
            <p>2012 - 2018</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card p-3 shadow text-center">
            <h5>SMP Negeri 1 Toba</h5>
            <p>2018 - 2021</p>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card p-3 shadow text-center">
            <h5>Universitas Tanjungpura</h5>
            <p>2024 - Sekarang</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Skill & Hobi -->
  <section id="skill" class="container">
    <h2 class="text-center text-primary mb-4">Skill & Hobi</h2>
    <div class="row text-center justify-content-center">
      <div class="col-md-4">
        <i class="bi bi-controller fs-1 text-success"></i>
        <p>Game</p>
      </div>
      <div class="col-md-4">
        <i class="bi bi-music-note-beamed fs-1 text-danger"></i>
        <p>Musik</p>
      </div>
    </div>
  </section>

  <!-- Galeri Foto -->
  <section id="galeri" class="bg-light">
    <div class="container gallery">
      <h2 class="text-center text-primary mb-4">Galeri Foto random aja</h2>
      <div class="row g-3">
        <div class="col-md-4"><img src="Foto1.jpg" class="img-fluid shadow" alt="Foto 1"></div>
        <div class="col-md-4"><img src="Foto2.jpg" class="img-fluid shadow" alt="Foto 2"></div>
        <div class="col-md-4"><img src="Foto3.jpg" class="img-fluid shadow" alt="Foto 3"></div>
      </div>
    </div>
  </section>

  <!-- Kontak -->
  <section id="kontak">
    <div class="container">
      <h2 class="text-center text-primary mb-4">Kontak</h2>
      <form class="col-md-6 mx-auto">
        <div class="mb-3">
          <label class="form-label">Nama</label>
          <input type="text" class="form-control" placeholder="Masukkan nama">
        </div>
        <div class="mb-3">
          <label class="form-label">Email</label>
          <input type="email" class="form-control" placeholder="Masukkan email">
        </div>
        <div class="mb-3">
          <label class="form-label">Pesan</label>
          <textarea class="form-control" rows="3" placeholder="Tulis pesan..."></textarea>
        </div>
        <button type="submit" class="btn btn-primary">Kirim</button>
      </form>
    </div>
  </section>

  <!-- Footer -->
  <footer class="text-center">
    <p>&copy; 2025 Biodata Saya | Augusto Deto Delarose</p>
  </footer>

  <!-- Bootstrap JS -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js"></script>

  <script>
    
    window.addEventListener('scroll', function () {
      const navbar = document.querySelector('.navbar');
      if (window.scrollY > 50) {
        navbar.classList.add('scrolled');
      } else {
        navbar.classList.remove('scrolled');
      }
    });
  </script>
</body>
</html>
