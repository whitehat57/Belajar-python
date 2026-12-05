# 8. BUILDING REST APIS

REST API menyediakan resource melalui endpoint HTTP. Pada modul ini, kita akan membuat API daftar tugas sederhana dengan Express dan penyimpanan sementara di memory.

**Batasan:** Data akan hilang saat server dimulai ulang. Gunakan project ini untuk belajar routing, bukan sebagai penyimpanan produksi.

## 8.1 Menyiapkan aplikasi

Pasang Express dan pastikan project Node.js menggunakan ES modules:

```bash
npm install express
```

Buat `server.js`:

```javascript
import express from "express";

const app = express();
app.use(express.json());

let nextId = 3;
const tasks = [
  { id: 1, title: "Belajar HTTP", completed: true },
  { id: 2, title: "Membuat API", completed: false },
];
```

Array `tasks` bertindak sebagai penyimpanan sementara.

## 8.2 Membaca resource

```javascript
app.get("/tasks", (request, response) => {
  response.json(tasks);
});

app.get("/tasks/:id", (request, response) => {
  const id = Number(request.params.id);
  const task = tasks.find((item) => item.id === id);

  if (!Number.isInteger(id) || !task) {
    return response.status(404).json({ error: "Tugas tidak ditemukan" });
  }

  response.json(task);
});
```

Endpoint pertama mengembalikan koleksi. Endpoint kedua mencari satu tugas berdasarkan ID.

## 8.3 Membuat resource

```javascript
app.post("/tasks", (request, response) => {
  const { title } = request.body;

  if (typeof title !== "string" || title.trim() === "") {
    return response.status(400).json({ error: "title wajib diisi" });
  }

  const task = {
    id: nextId++,
    title: title.trim(),
    completed: false,
  };

  tasks.push(task);
  response.status(201).json(task);
});
```

Status `201 Created` menandakan resource baru berhasil dibuat.

## 8.4 Memperbarui dan menghapus

```javascript
app.patch("/tasks/:id", (request, response) => {
  const id = Number(request.params.id);
  const task = tasks.find((item) => item.id === id);

  if (!Number.isInteger(id) || !task) {
    return response.status(404).json({ error: "Tugas tidak ditemukan" });
  }

  const { title, completed } = request.body;
  if (title !== undefined) {
    if (typeof title !== "string" || title.trim() === "") {
      return response.status(400).json({ error: "title tidak valid" });
    }
    task.title = title.trim();
  }

  if (completed !== undefined) {
    if (typeof completed !== "boolean") {
      return response.status(400).json({ error: "completed harus boolean" });
    }
    task.completed = completed;
  }

  response.json(task);
});

app.delete("/tasks/:id", (request, response) => {
  const id = Number(request.params.id);
  const index = tasks.findIndex((item) => item.id === id);

  if (!Number.isInteger(id) || index === -1) {
    return response.status(404).json({ error: "Tugas tidak ditemukan" });
  }

  tasks.splice(index, 1);
  response.status(204).end();
});
```

PATCH memperbarui sebagian field. Validasi tipe tetap dilakukan sebelum mengubah data.

## 8.5 Menjalankan dan menguji API

Tambahkan di akhir `server.js`:

```javascript
app.use((request, response) => {
  response.status(404).json({ error: "Endpoint tidak ditemukan" });
});

app.listen(3000, "127.0.0.1", () => {
  console.log("API berjalan di http://127.0.0.1:3000");
});
```

Jalankan `node server.js`, kemudian uji endpoint baca dengan:

```bash
curl http://127.0.0.1:3000/tasks
```

Untuk membuat data, kirim request POST dengan body JSON menggunakan alat API yang kamu pahami. Pastikan server hanya digunakan di lingkungan lokal selama latihan.

## 8.6 Challenge

Kembangkan API dengan fitur berikut:

1. Tambahkan filter tugas berdasarkan `completed`.
2. Validasi panjang judul.
3. Pisahkan route handler ke module tersendiri.
4. Tambahkan test untuk respons sukses dan input invalid.
5. Ganti penyimpanan memory dengan database hanya setelah mempelajari validasi dan error handling.

### Ringkasan

- REST API mengelola resource melalui endpoint dan method HTTP.
- Gunakan status code yang sesuai, seperti 201, 204, 400, dan 404.
- Validasi setiap nilai yang dikirim klien sebelum mengubah data.
- Penyimpanan memory tidak persisten dan tidak cocok untuk produksi.
