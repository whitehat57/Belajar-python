# 7. RESPONSIVE DESIGN

Responsive design membuat konten tetap dapat digunakan pada berbagai ukuran layar dan metode input.

## 7.1 Viewport dan layout dasar

Cantumkan meta viewport di `<head>`:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Mulai dengan layout yang berfungsi pada layar sempit. Hindari lebar tetap yang memaksa pengguna menggulir secara horizontal:

```css
.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

img {
  max-width: 100%;
  height: auto;
}
```

## 7.2 Mobile-first dan media query

Tulis aturan dasar untuk layar sempit, kemudian tambahkan perubahan layout ketika tersedia ruang:

```css
.page-layout {
  display: grid;
  gap: 1.5rem;
}

@media (min-width: 48rem) {
  .page-layout {
    grid-template-columns: 15rem minmax(0, 1fr);
  }
}
```

Breakpoint sebaiknya ditentukan berdasarkan kapan konten membutuhkan ruang tambahan, bukan berdasarkan nama perangkat tertentu.

## 7.3 Ukuran yang fleksibel

Gunakan unit relatif dan fungsi CSS untuk menyesuaikan ukuran:

```css
h1 {
  font-size: clamp(2rem, 5vw, 3.5rem);
}

.content {
  max-width: 68ch;
}
```

`clamp(min, preferred, max)` menjaga ukuran di antara batas minimum dan maksimum. `ch` dapat membantu membatasi lebar teks agar mudah dibaca.

## 7.4 Navigasi dan konten

Biarkan daftar link membungkus ketika ruang sempit:

```css
.navigation-links {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem 1rem;
}
```

Pastikan gambar, tabel, dan konten panjang tidak memaksa halaman melebar. Untuk tabel data yang benar-benar memerlukan lebar, sediakan wadah yang dapat digulir secara horizontal dan beri konteks yang jelas.

## 7.5 Menguji layout

1. Uji lebar viewport sempit, sedang, dan lebar.
2. Perbesar zoom browser untuk memeriksa teks dan layout.
3. Periksa navigasi dengan keyboard.
4. Pastikan kontrol cukup mudah dioperasikan dengan sentuhan.
5. Perhatikan overflow horizontal dan teks yang terpotong.

### Praktik

Ambil layout halaman yang sudah dibuat. Mulai dari tampilan satu kolom, lalu gunakan media query untuk menyusun sidebar dan konten secara berdampingan ketika ruang cukup.

### Challenge

Buat halaman artikel yang memiliki gambar, teks, dan daftar link terkait. Pastikan gambar tetap berada di dalam container, teks memiliki lebar nyaman dibaca, dan semua konten dapat digunakan pada viewport sempit tanpa scroll horizontal.

### Ringkasan

- Responsive design beradaptasi dengan ruang yang tersedia.
- Gunakan layout mobile-first dan media query berdasarkan kebutuhan konten.
- Gunakan ukuran fleksibel seperti `%`, `rem`, `ch`, dan `clamp()`.
- Uji halaman pada beberapa ukuran, zoom, dan metode input.
