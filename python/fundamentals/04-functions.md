# 4. FUNCTIONS DAN SCOPE

Function adalah blok kode bernama yang dapat digunakan kembali. Function membantu memecah program menjadi bagian yang lebih kecil dan mudah diuji.

## 4.1 Membuat dan memanggil function

Gunakan kata kunci `def` untuk membuat function:

```python
def greet():
    print("Halo!")

greet()
```

Mendefinisikan function tidak langsung menjalankan isinya. Function baru dijalankan ketika dipanggil.

## 4.2 Parameter dan return value

Parameter menerima data yang diberikan saat function dipanggil. Gunakan `return` untuk mengirimkan hasil kembali:

```python
def calculate_total(price, quantity):
    return price * quantity

total = calculate_total(5000, 3)
print(total)
```

`price` dan `quantity` adalah parameter. Nilai `5000` dan `3` adalah argumen.

Function tanpa `return` secara otomatis menghasilkan `None`. Gunakan `print()` untuk menampilkan pesan; gunakan `return` ketika hasilnya perlu dipakai kembali.

## 4.3 Argumen bernama dan nilai default

Argumen dapat diberikan berdasarkan nama. Parameter juga dapat memiliki nilai default:

```python
def greet(name, greeting="Halo"):
    return f"{greeting}, {name}!"

print(greet("Ayu"))
print(greet("Bima", greeting="Selamat pagi"))
```

Parameter dengan nilai default harus diletakkan setelah parameter tanpa nilai default.

## 4.4 Scope variable

Variable yang dibuat di dalam function bersifat lokal dan hanya tersedia di dalam function tersebut:

```python
def calculate_area(width, height):
    area = width * height
    return area

result = calculate_area(4, 5)
print(result)
```

`area` adalah variable lokal. Karena itu, gunakan parameter untuk mengirim data ke function dan `return` untuk mengirim hasil keluar. Hindari mengubah variable global dari dalam function jika tidak diperlukan.

## 4.5 Praktik — Menghitung rata-rata

```python
def calculate_average(numbers):
    if not numbers:
        return 0

    return sum(numbers) / len(numbers)


scores = [78, 92, 85]
average = calculate_average(scores)
print(f"Rata-rata: {average:.1f}")
```

Function memeriksa list kosong agar pembagian dengan nol tidak terjadi.

### Challenge

Buat program pencatatan belanja dengan function berikut:

1. `calculate_total(price, quantity)` mengembalikan total harga.
2. `apply_discount(total, percentage)` mengembalikan harga setelah diskon.
3. Program utama meminta data, memanggil kedua function, lalu menampilkan hasilnya.

Pisahkan perhitungan ke dalam function dan pastikan hasil akhirnya menggunakan `return`, bukan hanya dicetak dari dalam function.

### Ringkasan

- Function dibuat dengan `def` dan dijalankan dengan memanggil namanya.
- Parameter menerima data dan `return` mengembalikan hasil.
- Scope menentukan bagian program yang dapat mengakses sebuah variable.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Parameter | Nama tempat function menerima data. |
| Argumen | Nilai nyata yang diberikan saat function dipanggil. |
| Return value | Nilai yang dikirim kembali oleh function melalui `return`. |
| Scope | Bagian program tempat sebuah variable dapat digunakan. |
| Variable lokal | Variable yang hanya tersedia di dalam function tempat ia dibuat. |

---

Lanjutkan ke [Object-Oriented Programming](05-oop.md).
