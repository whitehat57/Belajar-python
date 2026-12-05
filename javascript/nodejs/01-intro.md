# 6. INTRODUCTION TO NODE.JS

Node.js adalah runtime yang menjalankan JavaScript di luar browser. Dengan Node.js, JavaScript dapat digunakan untuk membuat program command-line, server, dan berbagai alat pengembangan.

## 6.1 Memeriksa instalasi

Periksa versi Node.js dan npm dari terminal:

```bash
node --version
npm --version
```

npm adalah package manager yang membantu mengelola dependency dan script project.

## 6.2 Membuat project

Buat folder project, masuk ke dalamnya, lalu inisialisasi `package.json`:

```bash
mkdir belajar-node
cd belajar-node
npm init -y
```

File `package.json` menyimpan metadata, dependency, dan script project.

Untuk menggunakan ES modules di Node.js, tambahkan `"type": "module"` ke `package.json`:

```json
{
  "name": "belajar-node",
  "version": "1.0.0",
  "type": "module"
}
```

## 6.3 Membaca dan menulis file

Node.js menyediakan module bawaan, termasuk `node:fs/promises` untuk operasi file asynchronous:

```javascript
import { readFile, writeFile } from "node:fs/promises";

async function main() {
  await writeFile("catatan.txt", "Belajar Node.js\n", "utf8");
  const content = await readFile("catatan.txt", "utf8");
  console.log(content);
}

main().catch((error) => {
  console.error("Operasi file gagal:", error);
  process.exitCode = 1;
});
```

Gunakan `try...catch` atau `.catch()` untuk menangani error file, misalnya file yang tidak dapat dibaca. Jangan menganggap operasi berhasil tanpa memeriksa hasilnya.

## 6.4 Membuat server HTTP sederhana

Module `node:http` dapat membuat server tanpa dependency tambahan:

```javascript
import { createServer } from "node:http";

const server = createServer((request, response) => {
  response.writeHead(200, { "content-type": "text/plain; charset=utf-8" });
  response.end("Halo dari Node.js");
});

server.listen(3000, "127.0.0.1", () => {
  console.log("Server berjalan di http://127.0.0.1:3000");
});
```

Simpan sebagai `server.js`, lalu jalankan `node server.js`. Buka alamat tersebut di browser. Hentikan server dengan `Ctrl+C`.

Contoh mengikat server pada `127.0.0.1` agar hanya dapat diakses dari komputer sendiri selama praktik.

## 6.5 Menggunakan npm script

Tambahkan script ke bagian `"scripts"` di `package.json`:

```json
{
  "scripts": {
    "start": "node server.js"
  }
}
```

Jalankan dengan:

```bash
npm start
```

### Challenge

Buat program command-line yang membaca file teks, menghitung jumlah baris, lalu menampilkan hasilnya. Tangani file yang tidak ditemukan dan tetapkan exit code non-zero jika program gagal.

### Ringkasan

- Node.js menjalankan JavaScript di luar browser.
- npm membantu mengelola project dan package.
- Module bawaan Node.js dapat diimpor menggunakan prefix `node:`.
- Operasi I/O perlu menangani kegagalan secara eksplisit.

---

Lanjutkan ke [Express.js Basics](02-express.md).
