# 1. DASAR-DASAR JAVASCRIPT

JavaScript adalah bahasa pemrograman yang banyak digunakan untuk menambahkan interaksi pada halaman web. JavaScript juga dapat dijalankan di luar browser menggunakan Node.js.

Pada modul ini, kita akan mengenal variable, tipe data, operator, kondisi, perulangan, dan function.

## 1.1 Menjalankan JavaScript

Cara termudah mencoba JavaScript adalah melalui Developer Console di browser. Buka halaman web, buka Developer Tools, lalu pilih tab Console.

Kita juga dapat menjalankan file menggunakan Node.js. Buat `hello.js`:

```javascript
console.log("Halo, JavaScript!");
```

Jalankan dari terminal:

```bash
node hello.js
```

## 1.2 Variable

Gunakan `const` untuk nilai yang tidak akan ditetapkan ulang dan `let` jika variable perlu ditetapkan ulang.

```javascript
const studentName = "Ayu";
let score = 80;

score = 90;
console.log(`${studentName} mendapat nilai ${score}`);
```

`const` mencegah variable diberi nilai baru, tetapi tidak membekukan isi object atau array. Hindari `var` pada kode baru karena aturan scope-nya berbeda dari `let` dan `const`.

## 1.3 Tipe data

Tipe data dasar yang umum digunakan:

| Tipe | Contoh | Keterangan |
|---|---|---|
| String | `"Ayu"` | Teks |
| Number | `17`, `89.5` | Bilangan bulat maupun desimal |
| Boolean | `true`, `false` | Nilai benar atau salah |
| Undefined | `undefined` | Nilai belum diberikan |
| Null | `null` | Tidak ada nilai secara sengaja |
| Object | `{ name: "Ayu" }` | Kumpulan properti |
| Array | `[80, 90]` | Urutan kumpulan nilai |

JavaScript menggunakan `===` untuk membandingkan nilai sekaligus tipe data. Gunakan ini daripada `==` agar konversi tipe implisit tidak mengejutkan.

```javascript
console.log(5 === 5);   // true
console.log(5 === "5"); // false
```

## 1.4 Operator

Operator aritmetika yang umum digunakan:

| Operator | Contoh | Hasil |
|---|---|---|
| `+` | `7 + 2` | `9` |
| `-` | `7 - 2` | `5` |
| `*` | `7 * 2` | `14` |
| `/` | `7 / 2` | `3.5` |
| `%` | `7 % 2` | `1` |
| `**` | `2 ** 3` | `8` |

Operator `+` juga dapat menggabungkan string. Template literal menggunakan backtick dan `${...}`:

```javascript
const firstName = "Ayu";
const greeting = `Halo, ${firstName}!`;
console.log(greeting);
```

## 1.5 Conditional

Gunakan `if`, `else if`, dan `else` untuk memilih instruksi berdasarkan kondisi:

```javascript
const score = 82;

if (score >= 90) {
  console.log("Nilai A");
} else if (score >= 80) {
  console.log("Nilai B");
} else {
  console.log("Perlu latihan lagi");
}
```

Blok kode ditulis di antara `{}`. Indentasi yang konsisten membantu keterbacaan.

## 1.6 Perulangan

Gunakan `for` ketika jumlah iterasi diketahui:

```javascript
for (let number = 1; number <= 3; number += 1) {
  console.log(number);
}
```

Gunakan `for...of` untuk membaca item array:

```javascript
const subjects = ["Matematika", "Sains", "Bahasa"];

for (const subject of subjects) {
  console.log(subject);
}
```

## 1.7 Function

Function mengelompokkan instruksi agar dapat digunakan kembali:

```javascript
function calculateTotal(price, quantity) {
  return price * quantity;
}

const total = calculateTotal(5000, 3);
console.log(total);
```

Parameter menerima data; `return` mengirimkan hasil kembali. Function expression juga dapat disimpan ke variable:

```javascript
const double = (number) => number * 2;
console.log(double(4));
```

### Challenge

Buat program yang menyimpan nama dan nilai siswa, menentukan apakah nilainya lulus (minimal 75), lalu menampilkan pesan dengan template literal. Pisahkan pemeriksaan kelulusan ke dalam sebuah function.

### Ringkasan

- Gunakan `const` sebagai pilihan awal dan `let` bila variable perlu ditetapkan ulang.
- `===` membandingkan nilai dan tipe data.
- Conditional memilih instruksi, perulangan memproses data berulang.
- Function menerima input melalui parameter dan mengembalikan hasil dengan `return`.

---

Lanjutkan ke [DOM Manipulation](02-dom-manipulation.md).
