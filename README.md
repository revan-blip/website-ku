<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Website Pertamaku</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background-color: #f4f4f4;
    }
    header {
      background-color: #2c3e50;
      color: white;
      padding: 15px;
      text-align: center;
    }
    nav {
      background-color: #34495e;
      padding: 10px;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 10px;
      text-decoration: none;
      font-weight: bold;
    }
    nav a:hover {
      text-decoration: underline;
    }
    main {
      padding: 20px;
    }
    .card {
      background: white;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      margin-bottom: 15px;
    }
    footer {
      background-color: #2c3e50;
      color: white;
      text-align: center;
      padding: 10px;
      position: fixed;
      bottom: 0;
      width: 100%;
    }
  </style>
</head>
<body>

  <header>
    <h1>Selamat Datang</h1>
    <p>Ini adalah website dasar HTML & CSS</p>
  </header>

  <nav>
    <a href="#">Beranda</a>
    <a href="#">Tentang</a>
    <a href="#">Kontak</a>
  </nav>

  <main>
    <div class="card">
      <h2>Halo 👋</h2>
      <p>Ini adalah contoh website sederhana. Kamu bisa mengubah teks, warna, dan menambahkan gambar.</p>
    </div>

    <div class="card">
      <h2>Belajar Web</h2>
      <p>Website ini dibuat menggunakan <b>HTML</b> dan <b>CSS</b> tanpa framework.</p>
    </div>
  </main>

  <footer>
    <p>© 2026 Website Pertamaku</p>
  </footer>

</body>
</html>
