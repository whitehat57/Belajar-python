# 5. MODULES

Module membagi program JavaScript menjadi file-file yang dapat mengekspor dan menggunakan kembali nilai atau function.

## 5.1 Named export dan import

Buat file `math.js`:

```javascript
export function add(first, second) {
  return first + second;
}

export const multiplier = 2;
```

Gunakan export tersebut pada `app.js`:

```javascript
import { add, multiplier } from "./math.js";

console.log(add(3, 4));
console.log(multiplier);
```

Nama pada named import harus sesuai dengan nama export. Path relatif dimulai dengan `./` atau `../`.

## 5.2 Default export

Satu module dapat memiliki satu default export:

```javascript
// greet.js
export default function greet(name) {
  return `Halo, ${name}!`;
}
```

Import default tidak menggunakan kurung kurawal dan dapat diberi nama lokal:

```javascript
import greet from "./greet.js";

console.log(greet("Ayu"));
```

Gunakan named export ketika module menyediakan beberapa hal yang bernama. Default export cocok jika module memiliki satu nilai utama.

## 5.3 Menjalankan module di browser

Tambahkan script module ke HTML:

```html
<script type="module" src="./app.js"></script>
```

Module browser berjalan dalam strict mode dan memiliki scope sendiri. Untuk mencoba import melalui browser, jalankan halaman lewat development server lokal; membuka file langsung dapat dibatasi kebijakan keamanan browser.

## 5.4 Menjalankan module di Node.js

Untuk menggunakan syntax `import`/`export` di project Node.js, tambahkan `package.json`:

```json
{
  "type": "module"
}
```

Setelah itu, jalankan file melalui terminal:

```bash
node app.js
```

Tanpa konfigurasi module yang sesuai, Node.js dapat menafsirkan file menggunakan sistem module yang berbeda. Ikuti satu sistem module secara konsisten dalam project.

## 5.5 Menyusun struktur project

```text
project/
├── index.html
├── app.js
└── modules/
    ├── math.js
    └── greet.js
```

Dari `app.js`, path import untuk module pada folder `modules` adalah `./modules/math.js`. File lokal pada browser dan Node.js umumnya perlu menyertakan ekstensi `.js`.

### Challenge

Pecah program daftar nilai menjadi tiga module:

1. `scores.js` mengekspor function untuk menghitung rata-rata.
2. `students.js` mengekspor data siswa.
3. `app.js` mengimpor keduanya dan menampilkan nama serta rata-rata.

Jalankan program dan pastikan path setiap import sesuai struktur folder.

### Ringkasan

- `export` membuat nilai tersedia dari sebuah module.
- `import` menggunakan nilai dari module lain.
- Named dan default export memiliki aturan import berbeda.
- Module browser dan Node.js perlu dijalankan dengan cara yang sesuai lingkungannya.

---

Setelah mempelajari JavaScript di browser, lanjutkan ke [Introduction to Node.js](../nodejs/01-intro.md).
