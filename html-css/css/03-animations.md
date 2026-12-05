# 6. ANIMATIONS DAN TRANSITIONS

Transition dan animation dapat memberi umpan balik visual. Gerakan sebaiknya membantu memahami perubahan, bukan mengganggu atau menghalangi penggunaan halaman.

## 6.1 Transition

`transition` menghaluskan perubahan nilai CSS ketika state berubah:

```css
.button {
  background-color: #1457c5;
  color: white;
  transition: background-color 180ms ease, transform 180ms ease;
}

.button:hover {
  background-color: #0e3f91;
  transform: translateY(-2px);
}
```

Transition berlangsung ketika properti berubah, misalnya saat pointer berada di atas tombol. Hindari `transition: all` bila hanya beberapa properti yang perlu dianimasikan.

## 6.2 State interaksi

Jangan hanya memberi umpan balik untuk hover, karena pengguna layar sentuh tidak memiliki hover yang sama:

```css
.button:hover {
  background-color: #0e3f91;
}

.button:focus-visible {
  outline: 3px solid #f4bd50;
  outline-offset: 3px;
}

.button:active {
  transform: translateY(1px);
}
```

Pastikan perubahan visual tidak menghilangkan indikator fokus.

## 6.3 Keyframe animation

Gunakan `@keyframes` untuk gerakan dengan beberapa tahap:

```css
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(0.5rem);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.intro {
  animation: fade-in 400ms ease-out both;
}
```

Batasi durasi dan jumlah animasi. Animasi yang terus berulang dapat mengganggu fokus pengguna.

## 6.4 Menghormati preferensi reduced motion

Sebagian pengguna mengaktifkan preferensi sistem untuk mengurangi gerakan. Sediakan aturan yang mengurangi atau meniadakan animasi:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

Gunakan gerakan hanya jika menambah kejelasan, dan pastikan konten tetap tersedia ketika animasi tidak dijalankan.

### Praktik

Tambahkan transition pada tombol dan kartu. Pastikan state normal, hover, focus, dan active dapat dibedakan. Uji juga aturan reduced motion pada browser.

### Challenge

Buat animasi pembuka singkat untuk satu bagian halaman. Batasi animasi pada opacity atau transform, lalu tambahkan aturan `prefers-reduced-motion` agar animasi dapat dikurangi.

### Ringkasan

- Transition menghaluskan perubahan state CSS.
- Keyframe animation mendefinisikan beberapa tahap gerak.
- Interaksi harus memiliki state focus yang terlihat.
- Hormati preferensi `prefers-reduced-motion`.

---

Lanjutkan ke [Responsive Design](04-responsive.md).
