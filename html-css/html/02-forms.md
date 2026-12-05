# 2. FORMS DAN VALIDATION

Form HTML mengumpulkan data yang dimasukkan pengguna. Label, tipe input, dan validasi membantu pengguna mengisi data dengan benar.

## 2.1 Label dan input

Hubungkan setiap input dengan label menggunakan `for` dan `id` yang sama:

```html
<label for="full-name">Nama lengkap</label>
<input id="full-name" name="fullName" type="text" autocomplete="name" required>
```

`name` menjadi nama field saat browser mengirim form. Placeholder bukan pengganti label karena placeholder dapat menghilang saat pengguna mulai mengetik.

## 2.2 Tipe input dan validasi bawaan

```html
<form action="/register" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" autocomplete="email" required>

  <label for="age">Usia</label>
  <input id="age" name="age" type="number" min="13" max="120" required>

  <label for="password">Kata sandi</label>
  <input id="password" name="password" type="password" minlength="8" required>

  <button type="submit">Daftar</button>
</form>
```

Browser memeriksa aturan seperti `required`, `type="email"`, `min`, `max`, dan `minlength`. Validasi di browser membantu pengalaman pengguna, tetapi server tetap harus memvalidasi data karena permintaan dapat dibuat tanpa menggunakan form tersebut.

## 2.3 Mengelompokkan pilihan

Gunakan `fieldset` dan `legend` untuk mengelompokkan pilihan yang berkaitan:

```html
<fieldset>
  <legend>Pilih metode belajar</legend>
  <label>
    <input type="radio" name="format" value="online" required>
    Online
  </label>
  <label>
    <input type="radio" name="format" value="offline">
    Offline
  </label>
</fieldset>
```

Radio button dengan nilai `name` yang sama menjadi satu kelompok pilihan. Checkbox digunakan jika pengguna dapat memilih lebih dari satu opsi.

## 2.4 Pesan bantuan dan struktur form

```html
<label for="bio">Tentang kamu</label>
<textarea
  id="bio"
  name="bio"
  rows="4"
  maxlength="300"
  aria-describedby="bio-help"
></textarea>
<p id="bio-help">Maksimal 300 karakter.</p>
```

`aria-describedby` menghubungkan input dengan teks bantuan tambahan. Pastikan instruksi penting tetap terlihat dan tidak hanya disampaikan melalui placeholder.

## 2.5 Memahami pengiriman form

- `action` menentukan alamat tujuan pengiriman.
- `method="get"` menambahkan data pada URL dan cocok untuk pencarian sederhana.
- `method="post"` mengirim data dalam body request; ini bukan pengganti HTTPS atau validasi server.
- Tombol di dalam form secara default bertipe submit. Gunakan `type="button"` untuk tombol yang tidak mengirim form.

Jika aplikasi belum memiliki server, form tetap dapat digunakan untuk latihan HTML, tetapi data tidak akan tersimpan secara otomatis.

### Praktik

Buat form pendaftaran kelas yang memiliki nama, email, tanggal mulai, pilihan format kelas, checkbox persetujuan, dan tombol kirim. Hubungkan semua label dan gunakan validasi bawaan yang relevan.

### Challenge

Tambahkan ringkasan aturan pengisian yang terlihat sebelum form. Uji form dengan data kosong, email tidak valid, serta pilihan yang belum diisi. Pastikan pengguna dapat memperbaiki kesalahan dengan keyboard.

### Ringkasan

- Setiap input perlu label yang jelas.
- Pilih tipe input yang sesuai dengan data.
- Validasi HTML membantu pengguna tetapi server tetap wajib memvalidasi.
- `fieldset`, `legend`, dan teks bantuan memperjelas form.
