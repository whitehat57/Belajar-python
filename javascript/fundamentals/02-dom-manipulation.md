# 2. DOM MANIPULATION

Document Object Model (DOM) adalah representasi halaman HTML yang dapat dibaca dan diubah menggunakan JavaScript.

## 2.1 Menyiapkan halaman

Buat file `index.html`:

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Belajar DOM</title>
  </head>
  <body>
    <h1 id="page-title">Daftar tugas</h1>
    <button id="toggle-button" type="button">Ubah judul</button>
    <script src="app.js" defer></script>
  </body>
</html>
```

`defer` membuat browser memproses script setelah HTML selesai dibaca.

## 2.2 Memilih elemen

Gunakan `querySelector()` untuk mengambil elemen pertama yang cocok dengan selector CSS:

```javascript
const title = document.querySelector("#page-title");
const button = document.querySelector("#toggle-button");
```

Gunakan `querySelectorAll()` jika perlu memilih beberapa elemen. Hasilnya adalah NodeList yang dapat diproses dengan `for...of`.

## 2.3 Mengubah teks dan class

Gunakan `textContent` untuk mengubah teks:

```javascript
title.textContent = "Tugas hari ini";
```

Gunakan `classList` untuk mengatur class tanpa menimpa class lain:

```javascript
title.classList.add("highlight");
title.classList.toggle("highlight");
```

Untuk masukan yang berasal dari pengguna, gunakan `textContent` alih-alih `innerHTML`. `innerHTML` menafsirkan teks sebagai HTML dan dapat menyebabkan konten tak tepercaya dijalankan.

## 2.4 Menangani event

Event listener menjalankan function saat suatu peristiwa terjadi:

```javascript
button.addEventListener("click", () => {
  title.textContent = "Judul berhasil diubah";
});
```

Pemisahan HTML dan JavaScript ini lebih mudah dirawat daripada menulis kode JavaScript langsung di atribut HTML.

## 2.5 Mengolah form

Tambahkan form berikut di dalam `<body>`:

```html
<form id="task-form">
  <label for="task-input">Tugas baru</label>
  <input id="task-input" name="task" required>
  <button type="submit">Tambah tugas</button>
</form>
<ul id="task-list"></ul>
```

Tambahkan kode berikut ke `app.js`:

```javascript
const form = document.querySelector("#task-form");
const input = document.querySelector("#task-input");
const taskList = document.querySelector("#task-list");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  const taskName = input.value.trim();
  if (!taskName) return;

  const item = document.createElement("li");
  item.textContent = taskName;
  taskList.append(item);

  form.reset();
  input.focus();
});
```

`preventDefault()` mencegah browser mengirim form dan memuat ulang halaman. `createElement()` membuat elemen baru dan `append()` menambahkannya ke daftar.

### Challenge

Kembangkan daftar tugas agar setiap item memiliki tombol "Selesai". Saat tombol ditekan, tambahkan atau hapus class `completed` pada item. Gunakan event listener dan `classList`.

### Ringkasan

- DOM memungkinkan JavaScript memilih dan mengubah elemen halaman.
- `querySelector()` memilih elemen menggunakan selector CSS.
- `addEventListener()` menghubungkan tindakan pengguna dengan function.
- Gunakan `textContent` untuk menampilkan teks yang berasal dari pengguna.

---

Lanjutkan ke [Async/Await](03-async-await.md).
