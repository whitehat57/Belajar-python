# 4. CSS BOX MODEL DAN LAYOUT

CSS (Cascading Style Sheets) mengatur tampilan dan layout halaman HTML. Setiap elemen ditampilkan sebagai kotak dengan content, padding, border, dan margin.

## 4.1 Menghubungkan CSS

Tambahkan file `styles.css` ke bagian `<head>`:

```html
<link rel="stylesheet" href="styles.css">
```

Aturan CSS memiliki selector dan deklarasi:

```css
h1 {
  color: #17324d;
  font-size: 2rem;
}
```

Selector `h1` memilih elemen `<h1>`. Properti mengatur aspek tampilan, sedangkan value menentukan nilainya.

## 4.2 Box model

Box model terdiri atas:

1. **Content** — area isi.
2. **Padding** — ruang di dalam border.
3. **Border** — garis di sekitar padding dan content.
4. **Margin** — ruang di luar border.

```css
.card {
  width: 20rem;
  padding: 1.5rem;
  border: 2px solid #cbd5e1;
  margin: 1rem;
}
```

Secara default, `width` hanya mengukur content. Gunakan `box-sizing: border-box` agar padding dan border termasuk dalam ukuran yang ditetapkan:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

## 4.3 Selector dan cascade

```css
body {
  color: #243247;
  font-family: system-ui, sans-serif;
}

.notice {
  padding: 1rem;
  background-color: #e8f1ff;
}

#main-title {
  color: #1457c5;
}
```

- `body` memilih elemen berdasarkan nama tag.
- `.notice` memilih elemen dengan class `notice`.
- `#main-title` memilih elemen dengan ID `main-title`.

Jika beberapa aturan cocok pada satu elemen, cascade dan specificity menentukan deklarasi yang digunakan. Utamakan class untuk styling yang dapat digunakan ulang dan hindari selector yang terlalu spesifik.

## 4.4 Display dan lebar konten

`display` menentukan cara elemen berpartisipasi dalam layout. Elemen block umumnya mengambil satu baris penuh; elemen inline mengikuti alur teks. `inline-block` dapat mengikuti alur namun tetap menerima ukuran.

```css
.page-content {
  width: min(100% - 2rem, 70rem);
  margin-inline: auto;
}

.tag {
  display: inline-block;
  padding: 0.25rem 0.6rem;
  border-radius: 999px;
}
```

`margin-inline: auto` memusatkan block ketika lebar kontennya lebih kecil dari ruang yang tersedia.

### Praktik

Buat halaman dengan header, konten utama, dan kartu informasi. Terapkan `box-sizing: border-box`, batas lebar konten, padding, border, dan margin. Gunakan class untuk aturan yang dapat dipakai ulang.

### Challenge

Tambahkan variasi class `.card--featured` tanpa mengulang semua aturan kartu. Gunakan cascade dengan selector class yang sederhana dan periksa ukuran elemen saat viewport berubah.

### Ringkasan

- CSS menerapkan aturan tampilan pada elemen HTML.
- Box model terdiri atas content, padding, border, dan margin.
- `border-box` membuat ukuran elemen lebih mudah diprediksi.
- Gunakan selector class yang sederhana untuk styling yang dapat digunakan ulang.

---

Lanjutkan ke [Flexbox dan Grid](02-flexbox-grid.md).
