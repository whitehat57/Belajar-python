# 2. PROJECT — DASHBOARD UI

## Membuat dashboard ringkasan

Pada project ini, kita akan menyusun tampilan dashboard dengan navigasi samping, ringkasan metrik, dan tabel aktivitas. Data yang digunakan bersifat statis untuk latihan layout.

### 2.1 Tujuan project

- Menata halaman dengan CSS Grid dan Flexbox.
- Menggunakan semantic HTML dan heading yang terstruktur.
- Membuat tabel data yang dapat dipahami.
- Menyesuaikan layout untuk viewport sempit.
- Menjaga fokus keyboard dan kontras.

### 2.2 Struktur file

```text
dashboard/
├── index.html
└── styles.css
```

### 2.3 Membuat HTML dashboard

Buat `index.html`:

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Dashboard — RuangBelajar</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>
    <a class="skip-link" href="#main-content">Lewati ke konten</a>
    <div class="dashboard">
      <aside class="sidebar">
        <a class="brand" href="#">RuangBelajar</a>
        <nav aria-label="Navigasi dashboard">
          <a class="nav-link nav-link--active" href="#overview" aria-current="page">Ringkasan</a>
          <a class="nav-link" href="#courses">Kelas</a>
          <a class="nav-link" href="#activity">Aktivitas</a>
        </nav>
        <p class="sidebar__note">Belajar sedikit demi sedikit setiap hari.</p>
      </aside>

      <main class="main-content" id="main-content">
        <header class="page-header" id="overview">
          <div>
            <p class="eyebrow">Ruang belajar</p>
            <h1>Ringkasan</h1>
          </div>
          <button type="button" class="profile-button">Profil Ayu</button>
        </header>

        <section class="metrics" aria-label="Statistik belajar">
          <article class="metric-card">
            <h2>Kelas aktif</h2>
            <p class="metric-value">4</p>
            <p>Materi yang sedang dipelajari</p>
          </article>
          <article class="metric-card">
            <h2>Jam belajar</h2>
            <p class="metric-value">12</p>
            <p>Total minggu ini</p>
          </article>
          <article class="metric-card">
            <h2>Progres</h2>
            <p class="metric-value">68%</p>
            <p>Rata-rata kelas aktif</p>
          </article>
        </section>

        <section class="panel" id="courses">
          <h2>Kelas yang dipelajari</h2>
          <div class="course-grid">
            <article class="course-card">
              <p class="course-card__category">Web development</p>
              <h3>Dasar HTML</h3>
              <progress value="80" max="100">80%</progress>
              <p>Progres 80%</p>
            </article>
            <article class="course-card">
              <p class="course-card__category">Web development</p>
              <h3>CSS Layout</h3>
              <progress value="45" max="100">45%</progress>
              <p>Progres 45%</p>
            </article>
          </div>
        </section>

        <section class="panel" id="activity">
          <h2>Aktivitas terbaru</h2>
          <div class="table-scroll">
            <table>
              <caption>Aktivitas belajar terbaru</caption>
              <thead>
                <tr>
                  <th scope="col">Materi</th>
                  <th scope="col">Status</th>
                  <th scope="col">Tanggal</th>
                </tr>
              </thead>
              <tbody>
                <tr>
                  <th scope="row">Semantic HTML</th>
                  <td><span class="status status--done">Selesai</span></td>
                  <td><time datetime="2026-12-01">1 Desember 2026</time></td>
                </tr>
                <tr>
                  <th scope="row">Flexbox</th>
                  <td><span class="status">Berlangsung</span></td>
                  <td><time datetime="2026-12-03">3 Desember 2026</time></td>
                </tr>
              </tbody>
            </table>
          </div>
        </section>
      </main>
    </div>
  </body>
</html>
```

### 2.4 Mengatur layout

Buat `styles.css`:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  color: #202b3c;
  background: #f2f5f9;
  font-family: system-ui, sans-serif;
  line-height: 1.5;
}

body {
  margin: 0;
}

.dashboard {
  min-height: 100vh;
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 2rem;
  padding: 1.5rem;
  background: #172a46;
  color: white;
}

.brand {
  color: white;
  font-size: 1.25rem;
  font-weight: 800;
  text-decoration: none;
}

.sidebar nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.nav-link {
  padding: 0.6rem 0.8rem;
  border-radius: 0.5rem;
  color: #e3eaf5;
  text-decoration: none;
}

.nav-link--active,
.nav-link:hover {
  background: #2e4567;
  color: white;
}

.sidebar__note {
  margin-top: auto;
  color: #d3deed;
}

.main-content {
  width: min(100% - 2rem, 78rem);
  margin-inline: auto;
  padding-block: 2rem;
}

.page-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.5rem;
}

h1,
h2,
h3,
p {
  margin-top: 0;
}

.eyebrow,
.course-card__category {
  color: #52647a;
  font-weight: 700;
}

.profile-button {
  padding: 0.65rem 0.9rem;
  border: 1px solid #cbd5e1;
  border-radius: 0.5rem;
  background: white;
  color: inherit;
  font: inherit;
}

.metrics,
.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  gap: 1rem;
}

.metric-card,
.panel,
.course-card {
  padding: 1.25rem;
  border: 1px solid #dce3ec;
  border-radius: 0.8rem;
  background: white;
}

.metric-card h2 {
  font-size: 1rem;
}

.metric-value {
  margin-bottom: 0.25rem;
  font-size: 2rem;
  font-weight: 800;
}

.panel {
  margin-top: 1.5rem;
}

.course-card progress {
  width: 100%;
  accent-color: #245c3e;
}

.table-scroll {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
}

caption {
  padding-bottom: 0.75rem;
  text-align: left;
}

th,
td {
  padding: 0.8rem;
  border-bottom: 1px solid #dce3ec;
}

.status {
  display: inline-block;
  padding: 0.2rem 0.55rem;
  border-radius: 999px;
  background: #fff2cc;
  color: #594000;
  font-weight: 700;
}

.status--done {
  background: #dff3e5;
  color: #174b2b;
}

.skip-link {
  position: absolute;
  top: 0.5rem;
  left: 0.5rem;
  z-index: 1;
  padding: 0.5rem 1rem;
  background: white;
  transform: translateY(-150%);
}

.skip-link:focus {
  transform: translateY(0);
}

a:focus-visible,
button:focus-visible {
  outline: 3px solid #f0ad2e;
  outline-offset: 3px;
}

@media (min-width: 52rem) {
  .dashboard {
    display: grid;
    grid-template-columns: 16rem minmax(0, 1fr);
  }

  .sidebar nav {
    flex-direction: column;
  }
}
```

### 2.5 Pengujian

1. Pastikan semua link navigasi menuju bagian yang benar.
2. Gunakan keyboard untuk menguji link dan tombol.
3. Periksa tabel pada layar sempit.
4. Pastikan nilai `<progress>` tetap memiliki teks yang menjelaskan progres.
5. Periksa kontras teks status dan indikator fokus.

### Challenge

Tambahkan filter aktivitas, tombol untuk membuka detail kelas, serta state kosong jika tidak ada aktivitas. Pastikan semua tindakan memiliki label yang dapat dipahami dan dapat dijalankan dengan keyboard.

### Pertanyaan refleksi

1. Mengapa sidebar berubah menjadi kolom di layar lebar?
2. Apa manfaat caption dan header pada tabel?
3. Bagaimana status tetap terbaca tanpa mengandalkan warna saja?
4. Bagaimana layout tabel ditangani pada layar sempit?
