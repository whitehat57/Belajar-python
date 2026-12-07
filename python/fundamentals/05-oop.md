# 5. OBJECT-ORIENTED PROGRAMMING

Object-Oriented Programming (OOP) adalah cara menyusun program menggunakan object. Object menggabungkan data dan perilaku yang berkaitan.

## 5.1 Class dan object

Class adalah cetak biru untuk membuat object. Object adalah instance dari class.

```python
class Book:
    pass


book = Book()
```

`Book` adalah class, sedangkan `book` adalah object yang dibuat dari class tersebut.

## 5.2 Attribute dan constructor

Attribute menyimpan data milik object. Method `__init__()` dijalankan saat object dibuat:

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author


book = Book("Belajar Python", "Ayu")
print(book.title)
```

`self` merujuk pada object yang sedang digunakan. Parameter `title` dan `author` diteruskan ke object lalu disimpan sebagai attribute.

## 5.3 Method

Method adalah function yang didefinisikan di dalam class:

```python
class Book:
    def __init__(self, title, author):
        self.title = title
        self.author = author

    def describe(self):
        return f"{self.title} ditulis oleh {self.author}"


book = Book("Belajar Python", "Ayu")
print(book.describe())
```

Pemanggilan `book.describe()` secara otomatis meneruskan object sebagai `self`.

## 5.4 Menjaga data tetap konsisten

Method dapat mengubah keadaan object. Buat perubahan melalui perilaku yang jelas:

```python
class Counter:
    def __init__(self):
        self.value = 0

    def increment(self):
        self.value += 1


counter = Counter()
counter.increment()
print(counter.value)
```

Dalam Python, penamaan attribute dengan awalan `_`, seperti `_value`, merupakan konvensi bahwa attribute tersebut ditujukan untuk penggunaan internal. Ini bukan mekanisme keamanan yang mencegah akses.

## 5.5 Kapan menggunakan class?

Class berguna ketika beberapa object memiliki data dan perilaku yang sama. Untuk tugas sederhana yang hanya memerlukan beberapa function, function biasa sering kali lebih mudah dipahami.

### Challenge

Buat class `Playlist` yang:

1. Menerima nama playlist saat dibuat.
2. Menyimpan daftar lagu.
3. Memiliki method untuk menambahkan lagu.
4. Memiliki method untuk menampilkan jumlah lagu.

Uji class dengan membuat dua object playlist yang menyimpan data berbeda.

### Ringkasan

- Class mendefinisikan bentuk dan perilaku object.
- Attribute menyimpan data, sedangkan method menjalankan perilaku.
- Gunakan OOP saat data dan perilaku memang saling berkaitan.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| OOP | Cara menyusun program dengan object yang menggabungkan data dan perilaku. |
| Class | Cetak biru yang menjelaskan data dan perilaku object. |
| Instance | Satu object nyata yang dibuat dari sebuah class. |
| Attribute | Data atau sifat yang dimiliki object, misalnya judul buku. |
| Method | Function yang menjadi bagian dari class dan bekerja dengan object. |
| Constructor | Bagian yang menyiapkan object saat dibuat; pada contoh Python digunakan `__init__()`. |

---

Lanjutkan ke [Modules dan Packages](06-modules-packages.md).
