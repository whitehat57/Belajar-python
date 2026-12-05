# 3. ACCESSIBILITY (A11Y)

Accessibility memastikan halaman web dapat digunakan oleh sebanyak mungkin orang, termasuk pengguna keyboard, pembaca layar, atau teknologi bantu lainnya.

## 3.1 Struktur dan bahasa

Gunakan bahasa dokumen yang sesuai, heading yang berurutan, landmark semantic, dan judul halaman yang menjelaskan isi:

```html
<html lang="id">
  <head>
    <title>Panduan Memulai — Belajar Web</title>
  </head>
  <body>
    <a href="#main-content">Lewati ke konten utama</a>
    <header>...</header>
    <main id="main-content">
      <h1>Panduan Memulai</h1>
    </main>
  </body>
</html>
```

Link skip membantu pengguna keyboard melewati navigasi berulang.

## 3.2 Teks alternatif dan link

Teks alternatif sebaiknya menjelaskan tujuan atau informasi gambar dalam konteks halaman:

```html
<img src="grafik.png" alt="Jumlah peserta naik dari 20 ke 35 selama satu bulan">
```

Untuk gambar dekoratif, gunakan `alt=""`. Nama link harus bermakna tanpa harus membaca teks di sekitarnya. Hindari link seperti "klik di sini" jika tujuan tidak jelas.

## 3.3 Keyboard dan focus

Pastikan semua kontrol dapat digunakan dengan keyboard dan indikator fokus terlihat. Elemen HTML bawaan seperti `<button>` dan `<a>` sudah menyediakan perilaku keyboard yang sesuai:

```css
a:focus-visible,
button:focus-visible,
input:focus-visible {
  outline: 3px solid #1457c5;
  outline-offset: 3px;
}
```

Jangan menghapus outline tanpa menyediakan indikator fokus pengganti yang jelas. Urutan tab sebaiknya mengikuti urutan visual dan struktur dokumen.

## 3.4 Kontras dan instruksi

Pastikan teks cukup kontras dengan latar belakang. Untuk teks normal, WCAG merekomendasikan rasio kontras minimal 4.5:1; untuk teks besar minimal 3:1. Jangan mengandalkan warna saja untuk menyampaikan status.

Tambahkan label yang terlihat pada input. Berikan pesan error yang menjelaskan masalah dan cara memperbaikinya.

## 3.5 ARIA dengan tepat

ARIA dapat menambahkan informasi semantik ketika elemen HTML bawaan tidak cukup. Utamakan HTML semantic; ARIA tidak otomatis menambahkan perilaku keyboard atau interaksi.

```html
<button type="button" aria-expanded="false" aria-controls="help-panel">
  Tampilkan bantuan
</button>
<div id="help-panel" hidden>
  Informasi bantuan.
</div>
```

Jika status `aria-expanded` berubah saat tombol berinteraksi, JavaScript juga harus memperbarui atribut tersebut dan menampilkan/menyembunyikan panel.

### Praktik — Audit halaman

Periksa halaman yang dibuat pada modul sebelumnya:

1. Coba gunakan hanya keyboard: `Tab`, `Shift+Tab`, `Enter`, dan tombol panah.
2. Pastikan fokus terlihat dan urutannya masuk akal.
3. Periksa heading dan landmark.
4. Pastikan semua input memiliki label.
5. Periksa teks alternatif dan kontras.
6. Gunakan pembaca layar atau alat audit otomatis sebagai bantuan, bukan satu-satunya cara pengujian.

### Challenge

Pilih halaman sederhana yang kamu buat, catat tiga masalah aksesibilitas yang ditemukan, lalu perbaiki. Jelaskan bagaimana perubahan membantu pengguna tertentu.

### Ringkasan

- Semantic HTML menjadi dasar aksesibilitas.
- Semua fungsi harus dapat digunakan dengan keyboard.
- Berikan teks alternatif, label, kontras yang cukup, dan focus indicator.
- ARIA melengkapi HTML tetapi tidak menggantikan semantic dan perilaku interaksi.
