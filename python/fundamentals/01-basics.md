# 1. DASAR-DASAR PYTHON

Python adalah bahasa pemrograman yang dapat digunakan untuk membuat program, mengolah data, dan mengotomatisasi tugas.

Pada modul ini, kita akan mengenal cara menjalankan Python, menulis instruksi, menggunakan variable, dan mengolah nilai sederhana.

## 1.1 Menjalankan Python

Pastikan Python 3 sudah terpasang. Periksa versi dari terminal:

```bash
python --version
```

Pada beberapa sistem, gunakan `python3 --version`.

Buat file bernama `hello.py`, lalu tuliskan:

```python
print("Halo, Python!")
```

Jalankan file tersebut dari terminal:

```bash
python hello.py
```

Jika sistem menggunakan perintah `python3`, jalankan `python3 hello.py`.

### Memahami syntax

Python membaca instruksi dari atas ke bawah. Indentasi digunakan untuk menandai blok kode dan harus konsisten. Kita akan menggunakannya lebih lanjut pada modul control flow.

```python
name = "Ayu"
print("Halo,", name)
```

Nama variable sebaiknya menjelaskan data yang disimpan. Gunakan `snake_case`, seperti `student_name`, dan hindari nama yang diawali angka atau menggunakan kata kunci Python seperti `if`.

## 1.2 Variable dan tipe data

Variable adalah nama yang merujuk pada suatu nilai.

```python
name = "Ayu"
age = 17
average_score = 89.5
is_enrolled = True
```

| Tipe data | Contoh | Kegunaan |
|---|---|---|
| `str` | `"Ayu"` | Teks |
| `int` | `17` | Bilangan bulat |
| `float` | `89.5` | Bilangan desimal |
| `bool` | `True` atau `False` | Nilai benar atau salah |
| `NoneType` | `None` | Menandai belum ada nilai |

Gunakan `type()` untuk memeriksa tipe data:

```python
print(type(name))
print(type(age))
```

Teks harus ditulis di antara tanda kutip. Nilai boolean Python menggunakan `True` dan `False` dengan huruf awal kapital.

## 1.3 Operasi dan konversi nilai

Operator aritmetika yang umum digunakan:

| Operator | Contoh | Hasil |
|---|---|---|
| `+` | `7 + 2` | `9` |
| `-` | `7 - 2` | `5` |
| `*` | `7 * 2` | `14` |
| `/` | `7 / 2` | `3.5` |
| `//` | `7 // 2` | `3` |
| `%` | `7 % 2` | `1` |
| `**` | `2 ** 3` | `8` |

Fungsi `int()`, `float()`, dan `str()` dapat mengubah nilai jika bentuk asalnya mendukung konversi:

```python
year_text = "2026"
year = int(year_text)

print(year + 1)
```

Hasil konversi dari teks yang bukan angka, misalnya `int("dua")`, akan menimbulkan `ValueError`. Penanganan error akan dibahas pada materi lanjutan.

## 1.4 Menampilkan dan menerima input

Gunakan `print()` untuk menampilkan informasi. F-string memudahkan penyisipan nilai variable ke dalam teks:

```python
name = "Ayu"
print(f"Halo, {name}!")
```

Gunakan `input()` untuk menerima teks dari pengguna:

```python
name = input("Siapa nama kamu? ")
print(f"Halo, {name}!")
```

Nilai yang dikembalikan oleh `input()` selalu berupa string. Jika masukan perlu diproses sebagai angka, lakukan konversi secara eksplisit, misalnya `age = int(input("Usia: "))`.

## 1.5 Praktik — Menghitung total belanja

Buat file `total_belanja.py`:

```python
item_name = input("Nama barang: ")
price = float(input("Harga satuan: "))
quantity = int(input("Jumlah barang: "))

total = price * quantity

print(f"{quantity} {item_name}: Rp{total:,.2f}")
```

Contoh masukan `5000` untuk harga dan `2` untuk jumlah menghasilkan total `Rp10,000.00`.

Format angka pada contoh mengikuti pemisah ribuan dan desimal standar Python. Pengaturan format mata uang lokal dapat dipelajari terpisah.

### Challenge

Buat program yang meminta nama dan tahun lahir pengguna, lalu menampilkan nama serta perkiraan usia pada tahun 2026. Gunakan variable, `input()`, konversi tipe data, dan f-string.

### Ringkasan

- Python menjalankan instruksi secara berurutan.
- Variable menyimpan atau merujuk pada nilai.
- Tipe data menentukan jenis nilai yang diolah.
- `input()` menghasilkan string, sedangkan `print()` menampilkan hasil.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Syntax | Aturan penulisan instruksi yang dapat dipahami Python. |
| Interpreter | Program yang membaca dan menjalankan kode Python. |
| Indentasi | Jarak spasi di awal baris untuk menunjukkan kelompok instruksi. |
| Konversi tipe | Mengubah nilai dari satu jenis data ke jenis lain, misalnya teks `"17"` menjadi angka `17`. |
| F-string | Cara menyisipkan nilai variable ke dalam teks, ditandai dengan huruf `f` sebelum tanda kutip. |

---

Lanjutkan ke [Control Flow](02-control-flow.md).
