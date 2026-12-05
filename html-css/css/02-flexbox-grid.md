# 5. FLEXBOX DAN GRID

Flexbox dan CSS Grid adalah alat layout modern. Flexbox cocok untuk susunan satu dimensi; Grid cocok untuk baris dan kolom dua dimensi.

## 5.1 Flexbox

Aktifkan Flexbox pada parent dengan `display: flex`:

```css
.navigation {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}
```

- `justify-content` mengatur distribusi pada main axis.
- `align-items` mengatur posisi pada cross axis.
- `gap` memberi jarak antar-item.
- `flex-wrap: wrap` memungkinkan item pindah baris ketika ruang tidak cukup.

```css
.tag-list {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}
```

## 5.2 CSS Grid

Grid membagi ruang ke dalam baris dan kolom:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1.5rem;
}
```

`minmax(0, 1fr)` membantu kolom mengecil tanpa melampaui ruang yang tersedia.

Untuk jumlah kolom yang menyesuaikan ruang:

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: 1.5rem;
}
```

`auto-fit` mengatur jumlah kolom yang muat; setiap kolom memiliki ukuran minimum yang ditentukan.

## 5.3 Memilih layout yang tepat

- Gunakan Flexbox untuk bar navigasi, toolbar, dan baris kontrol.
- Gunakan Grid untuk kumpulan kartu, galeri, dan layout baris-kolom.
- Layout dapat dikombinasikan: Grid untuk halaman dan Flexbox di dalam komponen.

Contoh layout utama:

```css
.page {
  display: grid;
  grid-template-columns: 15rem minmax(0, 1fr);
  gap: 2rem;
}

.sidebar {
  align-self: start;
}
```

### Praktik

Buat bar navigasi menggunakan Flexbox dan kumpulan kartu materi menggunakan Grid. Berikan `gap` untuk jarak dan pastikan teks panjang tidak membuat layout melebar.

### Challenge

Buat layout dashboard dengan sidebar dan konten utama. Gunakan Grid untuk area halaman, lalu gunakan Flexbox untuk menata isi header dan tombol pada setiap kartu.

### Ringkasan

- Flexbox mengatur item sepanjang satu dimensi.
- Grid mengatur baris dan kolom.
- Gunakan `gap` untuk jarak konsisten.
- Pilih alat berdasarkan bentuk layout, bukan sekadar preferensi.

---

Lanjutkan ke [Animations dan Transitions](03-animations.md).
