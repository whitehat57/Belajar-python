# 3. ASYNC/AWAIT

Operasi seperti meminta data dari server dapat memerlukan waktu. JavaScript menyediakan Promise untuk mewakili hasil operasi yang selesai di masa mendatang. `async` dan `await` membantu menulis kode asynchronous dengan alur yang mudah dibaca.

## 3.1 Memahami Promise

Promise dapat berada pada status pending, fulfilled, atau rejected. Method `.then()` menangani hasil dan `.catch()` menangani error:

```javascript
const result = Promise.resolve("Data siap");

result
  .then((value) => console.log(value))
  .catch((error) => console.error("Gagal:", error));
```

## 3.2 Menggunakan async dan await

Function yang diberi `async` selalu mengembalikan Promise. `await` menunggu Promise di dalam function tersebut:

```javascript
async function showMessage() {
  const message = await Promise.resolve("Halo!");
  console.log(message);
}

showMessage();
```

`await` dapat digunakan di dalam function `async`. Program lain tetap dapat berjalan saat operasi asynchronous menunggu.

## 3.3 Mengambil data dengan fetch

Contoh berikut mengambil satu record dari API demo publik:

```javascript
async function loadPost() {
  const response = await fetch(
    "https://jsonplaceholder.typicode.com/posts/1"
  );

  if (!response.ok) {
    throw new Error(`Permintaan gagal: ${response.status}`);
  }

  const post = await response.json();
  console.log(post.title);
}

loadPost().catch((error) => {
  console.error("Tidak dapat memuat post:", error);
});
```

`fetch()` menolak Promise untuk beberapa kegagalan jaringan, tetapi status HTTP seperti 404 tidak otomatis dianggap error. Karena itu, periksa `response.ok`.

## 3.4 Menangani error dengan try/catch

Saat menggunakan `await`, gunakan `try...catch` untuk menangani kegagalan secara terpusat:

```javascript
async function loadPost() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/posts/1"
    );

    if (!response.ok) {
      throw new Error(`Status HTTP ${response.status}`);
    }

    const post = await response.json();
    console.log(post.title);
  } catch (error) {
    console.error("Data tidak berhasil dimuat:", error);
  }
}

loadPost();
```

Tangani error dengan pesan yang membantu. Jangan mengabaikan error atau menampilkan hasil seolah-olah permintaan berhasil.

## 3.5 Menampilkan status pada halaman

```html
<p id="status" role="status">Memuat data...</p>
<h2 id="post-title"></h2>
<script src="app.js" defer></script>
```

```javascript
const statusMessage = document.querySelector("#status");
const postTitle = document.querySelector("#post-title");

async function loadPost() {
  try {
    const response = await fetch(
      "https://jsonplaceholder.typicode.com/posts/1"
    );
    if (!response.ok) throw new Error(`Status HTTP ${response.status}`);

    const post = await response.json();
    postTitle.textContent = post.title;
    statusMessage.textContent = "Data berhasil dimuat.";
  } catch (error) {
    statusMessage.textContent = "Data gagal dimuat. Coba lagi nanti.";
    console.error(error);
  }
}

loadPost();
```

### Challenge

Buat tombol "Muat ulang" yang mengambil data post ketika diklik. Tampilkan status loading, pesan gagal jika permintaan error, dan judul post jika berhasil. Gunakan satu function `async`.

### Ringkasan

- Promise mewakili hasil operasi asynchronous.
- `async` membuat function mengembalikan Promise; `await` menunggu hasilnya.
- `fetch()` perlu diikuti pemeriksaan `response.ok`.
- Gunakan `try...catch` untuk menangani kegagalan dengan jelas.

---

Lanjutkan ke [ES6+ Features](04-es6+.md).
