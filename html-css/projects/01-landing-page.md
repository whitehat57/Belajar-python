# 1. PROJECT — LANDING PAGE

## Membuat halaman informasi produk

Dalam project ini, kita akan menggabungkan semantic HTML, CSS layout, dan responsive design untuk membuat landing page sederhana.

### 1.1 Tujuan project

Halaman yang dibuat harus:

- Memiliki navigasi dan bagian konten yang jelas.
- Menggunakan elemen HTML semantic.
- Memiliki ajakan bertindak yang dapat diakses.
- Berfungsi pada layar sempit maupun lebar.
- Tidak bergantung pada framework eksternal.

### 1.2 Struktur file

```text
landing-page/
├── index.html
└── styles.css
```

### 1.3 Membuat struktur HTML

Buat `index.html`:

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Panduan singkat untuk memulai kebun rumahan.">
    <title>KebunKita — Mulai berkebun di rumah</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <a class="skip-link" href="#main-content">Lewati ke konten</a>
    <header class="site-header">
      <a class="brand" href="#">KebunKita</a>
      <nav aria-label="Navigasi utama">
        <a href="#manfaat">Manfaat</a>
        <a href="#langkah">Langkah awal</a>
        <a href="#mulai">Mulai</a>
      </nav>
    </header>

    <main id="main-content">
      <section class="hero">
        <p class="eyebrow">Panduan berkebun untuk pemula</p>
        <h1>Tanam sesuatu yang baik, mulai dari rumah.</h1>
        <p class="hero__text">
          Pelajari langkah sederhana untuk menumbuhkan tanaman di ruang yang kamu miliki.
        </p>
        <a class="button" href="#langkah">Lihat langkah awal</a>
      </section>

      <section class="section" id="manfaat">
        <h2>Manfaat berkebun</h2>
        <div class="card-grid">
          <article class="card">
            <h3>Mulai sederhana</h3>
            <p>Pilih tanaman yang sesuai dengan cahaya dan ruang di rumah.</p>
          </article>
          <article class="card">
            <h3>Belajar rutin</h3>
            <p>Perhatikan kebutuhan air dan pertumbuhan tanaman secara berkala.</p>
          </article>
          <article class="card">
            <h3>Nikmati proses</h3>
            <p>Catat perubahan dan sesuaikan perawatan berdasarkan pengamatan.</p>
          </article>
        </div>
      </section>

      <section class="section section--accent" id="langkah">
        <h2>Tiga langkah awal</h2>
        <ol>
          <li>Pilih satu jenis tanaman yang mudah dirawat.</li>
          <li>Siapkan pot dengan drainase yang baik.</li>
          <li>Tempatkan tanaman sesuai kebutuhan cahaya.</li>
        </ol>
      </section>

      <section class="callout" id="mulai">
        <h2>Siap mencoba?</h2>
        <p>Pilih satu tanaman dan mulai dari langkah yang paling sederhana.</p>
        <a class="button button--light" href="#langkah">Baca panduan</a>
      </section>
    </main>

    <footer class="site-footer">
      <p>&copy; 2026 KebunKita. Materi untuk belajar.</p>
    </footer>
  </body>
</html>
```

Bagian menggunakan anchor link sehingga navigasi tetap berfungsi tanpa JavaScript.

### 1.4 Mengatur tampilan

Buat `styles.css`:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  color: #1d3127;
  background: #f7f8f2;
  font-family: system-ui, sans-serif;
  line-height: 1.6;
}

body {
  margin: 0;
}

a {
  color: inherit;
}

.skip-link {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  padding: 0.5rem 1rem;
  background: white;
  transform: translateY(-150%);
}

.skip-link:focus {
  transform: translateY(0);
}

.site-header,
.site-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem max(1rem, calc((100% - 72rem) / 2));
}

.site-header nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem 1rem;
}

.brand {
  font-weight: 800;
  text-decoration: none;
}

.hero,
.section,
.callout {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

.hero {
  padding-block: clamp(4rem, 12vw, 9rem);
}

.hero h1 {
  max-width: 13ch;
  margin-block: 0.5rem 1rem;
  font-size: clamp(2.5rem, 7vw, 5rem);
  line-height: 1.05;
}

.hero__text {
  max-width: 55ch;
  font-size: 1.15rem;
}

.eyebrow {
  color: #35654a;
  font-weight: 700;
}

.button {
  display: inline-block;
  margin-top: 1rem;
  padding: 0.75rem 1rem;
  border-radius: 0.5rem;
  background: #245c3e;
  color: white;
  font-weight: 700;
  text-decoration: none;
}

.button:focus-visible,
.site-header a:focus-visible {
  outline: 3px solid #d18b16;
  outline-offset: 3px;
}

.section {
  padding-block: 3rem;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
  gap: 1rem;
}

.card,
.section--accent,
.callout {
  padding: 1.5rem;
  border-radius: 1rem;
  background: white;
}

.section--accent {
  background: #e6efe4;
}

.callout {
  margin-block: 2rem 4rem;
  background: #245c3e;
  color: white;
}

.button--light {
  background: white;
  color: #1d3127;
}

.site-footer {
  border-top: 1px solid #d5ddd3;
}

@media (max-width: 40rem) {
  .site-header {
    align-items: flex-start;
    flex-direction: column;
  }
}
```

### 1.5 Eksperimen dan pengujian

1. Buka `index.html` di browser.
2. Uji semua link navigasi.
3. Ubah lebar viewport dan periksa layout kartu.
4. Gunakan keyboard untuk berpindah fokus.
5. Pastikan indikator fokus terlihat dan teks tetap terbaca.

### Challenge

Tambahkan gambar yang relevan dengan teks alternatif, bagian testimoni, dan footer berisi link kontak. Pastikan warna teks cukup kontras dan layout tetap nyaman pada layar sempit.

### Pertanyaan refleksi

1. Mengapa elemen `<section>` diberi heading?
2. Apa fungsi skip link?
3. Bagaimana Grid menyesuaikan jumlah kolom kartu?
4. Mengapa navigasi tetap berfungsi tanpa JavaScript?
