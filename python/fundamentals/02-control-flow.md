# 2. CONTROL FLOW

Control flow mengatur instruksi yang dijalankan program. Dengan kondisi dan perulangan, program dapat memilih tindakan dan memproses data berulang kali.

## 2.1 Perbandingan dan kondisi

Operator perbandingan menghasilkan nilai boolean:

| Operator | Arti |
|---|---|
| `==` | Sama dengan |
| `!=` | Tidak sama dengan |
| `>` | Lebih besar dari |
| `<` | Lebih kecil dari |
| `>=` | Lebih besar dari atau sama dengan |
| `<=` | Lebih kecil dari atau sama dengan |

Gunakan `if`, `elif`, dan `else` untuk memilih instruksi:

```python
score = 82

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "Perlu belajar lagi"

print(f"Nilai: {grade}")
```

Blok kode ditentukan oleh indentasi. Kondisi diperiksa dari atas ke bawah; blok pertama yang kondisinya benar akan dijalankan.

## 2.2 Operator logika

Operator logika menggabungkan atau membalikkan kondisi:

| Operator | Arti |
|---|---|
| `and` | Semua kondisi harus benar |
| `or` | Minimal satu kondisi benar |
| `not` | Membalik nilai kondisi |

```python
age = 20
has_ticket = True

if age >= 18 and has_ticket:
    print("Boleh masuk")
else:
    print("Belum memenuhi syarat")
```

## 2.3 Perulangan `for`

Gunakan `for` untuk memproses setiap item dalam suatu urutan:

```python
subjects = ["Matematika", "Sains", "Bahasa"]

for subject in subjects:
    print(f"Mata pelajaran: {subject}")
```

Fungsi `range()` menghasilkan urutan bilangan:

```python
for number in range(1, 4):
    print(number)
```

Contoh tersebut menampilkan `1`, `2`, dan `3`. Nilai batas akhir `range()` tidak disertakan.

## 2.4 Perulangan `while`

Gunakan `while` selama kondisi bernilai benar. Pastikan ada langkah yang membuat kondisi akhirnya berhenti:

```python
count = 3

while count > 0:
    print(count)
    count -= 1

print("Selesai")
```

Jika kondisi tidak pernah berubah menjadi salah, program dapat terus berjalan tanpa henti.

## 2.5 Mengatur jalannya perulangan

- `break` menghentikan perulangan saat itu juga.
- `continue` melewati sisa instruksi pada iterasi saat ini.

```python
for number in range(1, 6):
    if number == 3:
        continue
    print(number)
```

Program tersebut melewati angka `3`, tetapi tetap memproses iterasi berikutnya.

## 2.6 Praktik — Memeriksa bilangan

```python
number = int(input("Masukkan bilangan bulat: "))

if number % 2 == 0:
    print("Bilangan genap")
else:
    print("Bilangan ganjil")
```

Operator `%` menghasilkan sisa pembagian. Bilangan genap memiliki sisa `0` saat dibagi `2`.

### Challenge

Buat program yang meminta satu nilai angka, lalu:

1. Menampilkan `"positif"`, `"negatif"`, atau `"nol"`.
2. Menampilkan semua bilangan dari `1` hingga nilai tersebut menggunakan `for`.
3. Menjumlahkan bilangan yang ditampilkan.

Uji juga nilai `0` dan pikirkan bagaimana program sebaiknya menangani masukan yang tidak dapat dikonversi menjadi angka.

### Ringkasan

- `if`, `elif`, dan `else` memilih jalur berdasarkan kondisi.
- Operator logika menggabungkan beberapa kondisi.
- `for` memproses urutan, sedangkan `while` mengulang selama kondisi benar.
- `break` dan `continue` mengubah jalannya perulangan.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Control flow | Urutan dan pilihan langkah yang dijalankan program. |
| Kondisi | Pernyataan yang hasilnya benar (`True`) atau salah (`False`). |
| Iterasi | Satu putaran dalam perulangan. |
| Perulangan tanpa akhir | Perulangan yang tidak berhenti karena kondisinya selalu benar atau tidak pernah berubah. |

---

Lanjutkan ke [Struktur Data](03-data-structures.md).
