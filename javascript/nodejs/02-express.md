# 7. EXPRESS.JS BASICS

Express.js adalah framework Node.js untuk membuat web server dan mengatur route HTTP dengan lebih ringkas.

## 7.1 Menyiapkan project

Di dalam folder project Node.js, pasang Express:

```bash
npm install express
```

Pastikan `package.json` menggunakan ES modules dengan `"type": "module"`.

## 7.2 Membuat server dan route

Buat `server.js`:

```javascript
import express from "express";

const app = express();
const port = 3000;

app.get("/", (request, response) => {
  response.send("Halo dari Express");
});

app.listen(port, "127.0.0.1", () => {
  console.log(`Server berjalan di http://127.0.0.1:${port}`);
});
```

Jalankan `node server.js`, lalu buka alamat server di browser. Mengikat ke `127.0.0.1` membatasi server ke komputer sendiri saat belajar.

Pada contoh berikutnya, letakkan middleware dan seluruh route sebelum `app.listen()` di akhir file agar urutan setup mudah diikuti.

## 7.3 Memahami route

Route menghubungkan method HTTP dan path dengan handler:

```javascript
app.get("/about", (request, response) => {
  response.json({ page: "about" });
});
```

Contoh method umum:

- `GET`: membaca data.
- `POST`: membuat data.
- `PUT` atau `PATCH`: memperbarui data.
- `DELETE`: menghapus data.

## 7.4 Middleware dan JSON

Middleware memproses request sebelum route handler. Gunakan `express.json()` untuk membaca body JSON:

```javascript
app.use(express.json());

app.post("/messages", (request, response) => {
  const { text } = request.body;

  if (typeof text !== "string" || text.trim() === "") {
    return response.status(400).json({ error: "text wajib diisi" });
  }

  response.status(201).json({ text: text.trim() });
});
```

Validasi input dari klien tetap diperlukan. Jangan mempercayai nilai `request.body` hanya karena klien mengirim JSON.

## 7.5 Route parameter dan query

Route parameter menjadi bagian dari path:

```javascript
app.get("/users/:userId", (request, response) => {
  response.json({ userId: request.params.userId });
});
```

Query parameter digunakan untuk filter atau opsi sederhana, misalnya `/search?q=python`:

```javascript
app.get("/search", (request, response) => {
  const query = request.query.q ?? "";
  response.json({ query });
});
```

Sebelum memakai input ini pada operasi lain, validasi tipe, panjang, dan nilainya sesuai kebutuhan.

## 7.6 Menangani route yang tidak ditemukan

Tambahkan handler setelah seluruh route:

```javascript
app.use((request, response) => {
  response.status(404).json({ error: "Route tidak ditemukan" });
});
```

Urutan middleware penting: Express menjalankan middleware sesuai urutan pendaftarannya.

### Challenge

Buat route `/greet/:name` yang mengembalikan JSON sapaan. Jika parameter nama kosong atau tidak sesuai aturan sederhana yang kamu tentukan, kembalikan status 400. Tambahkan pula route 404 dan uji menggunakan browser atau `curl` ke server lokal.

### Ringkasan

- Express menyediakan route dan middleware untuk server HTTP.
- Method dan path menentukan handler yang dijalankan.
- Validasi request dan response status merupakan bagian dari API yang baik.
- Urutan middleware memengaruhi alur pemrosesan request.

---

Lanjutkan ke [Building REST APIs](03-api-building.md).
