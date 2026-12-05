# 1. SEMANTIC HTML

HTML (HyperText Markup Language) menyusun konten halaman web. Elemen semantic menjelaskan tujuan konten, bukan hanya tampilannya.

## 1.1 Struktur dokumen

Mulai dengan struktur HTML yang valid:

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Belajar HTML</title>
  </head>
  <body>
    <h1>Halaman pertamaku</h1>
    <p>Konten halaman ditulis di dalam body.</p>
  </body>
</html>
```

- `<!doctype html>` memberi tahu browser bahwa dokumen menggunakan HTML modern.
- `lang="id"` menyatakan bahasa utama halaman.
- `<head>` berisi metadata yang tidak ditampilkan sebagai konten utama.
- `<body>` berisi konten yang dilihat pengguna.

## 1.2 Heading dan konten teks

Gunakan heading sesuai hierarki konten. Setiap halaman sebaiknya memiliki judul utama yang jelas:

```html
<main>
  <h1>Panduan Belajar Web</h1>
  <section>
    <h2>HTML</h2>
    <p>HTML menyusun konten halaman.</p>
    <h3>Elemen semantic</h3>
    <p>Elemen semantic menjelaskan peran konten.</p>
  </section>
</main>
```

Jangan memilih heading hanya untuk mengatur ukuran huruf. Tampilan heading dapat diubah dengan CSS.

## 1.3 Link, gambar, dan daftar

Gunakan `<a>` untuk berpindah ke halaman atau lokasi lain:

```html
<a href="https://developer.mozilla.org/">Baca dokumentasi web</a>
```

Gunakan `<img>` untuk menyisipkan gambar. Atribut `alt` menjelaskan informasi gambar:

```html
<img src="images/kebun.jpg" alt="Kebun sayur di belakang rumah">
```

Jika gambar hanya dekoratif dan tidak menambah informasi, gunakan `alt=""`.

Gunakan list sesuai jenis konten:

```html
<ul>
  <li>Struktur halaman</li>
  <li>Konten</li>
</ul>
```

## 1.4 Elemen semantic untuk layout

```html
<header>
  <a href="/">Belajar Web</a>
  <nav aria-label="Navigasi utama">
    <a href="#materi">Materi</a>
    <a href="#tentang">Tentang</a>
  </nav>
</header>

<main>
  <section id="materi">
    <h2>Materi belajar</h2>
    <article>
      <h3>Dasar HTML</h3>
      <p>Kenali struktur dokumen dan elemen HTML.</p>
    </article>
  </section>
</main>

<footer>
  <p>Materi untuk belajar mandiri.</p>
</footer>
```

- `<header>` berisi pengantar atau navigasi untuk halaman/bagian.
- `<nav>` menandai kelompok link navigasi.
- `<main>` berisi konten utama halaman.
- `<section>` mengelompokkan konten dengan tema yang sama.
- `<article>` menandai konten mandiri yang dapat berdiri sendiri.
- `<footer>` berisi informasi penutup.

Pilih elemen berdasarkan makna kontennya. Tidak semua kelompok konten perlu menggunakan `<section>`; `<div>` tetap berguna sebagai wadah umum ketika tidak ada elemen semantic yang sesuai.

### Praktik

Buat halaman profil sederhana dengan:

1. Judul utama dan dua subbagian.
2. Navigasi ke subbagian menggunakan fragment link.
3. Gambar dengan teks alternatif yang sesuai.
4. Daftar hobi dan paragraf deskripsi.
5. Header, main, dan footer semantic.

### Challenge

Buat halaman artikel berita dengan judul, nama penulis, tanggal publikasi menggunakan `<time>`, isi artikel, gambar, dan link ke artikel terkait. Pastikan elemen semantic dipilih berdasarkan fungsi kontennya.

### Ringkasan

- HTML mendeskripsikan struktur dan makna konten.
- Gunakan heading dalam urutan yang logis.
- Link, gambar, dan list memiliki elemen khusus.
- Elemen semantic membantu struktur halaman lebih mudah dipahami.
