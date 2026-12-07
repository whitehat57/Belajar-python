# 6. MODULES DAN PACKAGES

Module membantu membagi program ke beberapa file agar kode dapat digunakan kembali dan lebih mudah dirawat. Package mengelompokkan module ke dalam direktori.

## 6.1 Menggunakan standard library

Python menyediakan standard library yang dapat digunakan tanpa memasang package tambahan:

```python
from pathlib import Path

current_directory = Path.cwd()
print(current_directory)
```

`pathlib` menyediakan alat untuk bekerja dengan path file dan direktori.

Kita juga dapat mengimpor module lalu menggunakan nama module untuk mengakses isinya:

```python
import math

print(math.sqrt(25))
```

## 6.2 Membuat module sendiri

Buat dua file pada direktori yang sama:

```text
project/
├── main.py
└── calculations.py
```

Isi `calculations.py`:

```python
def calculate_total(price, quantity):
    return price * quantity
```

Isi `main.py`:

```python
from calculations import calculate_total

total = calculate_total(5000, 3)
print(total)
```

Saat `main.py` dan `calculations.py` berada di direktori yang sama, Python dapat menemukan module tersebut melalui nama file tanpa ekstensi `.py`.

## 6.3 Menjalankan file sebagai program

Sebuah file dapat berfungsi sebagai module yang diimpor atau sebagai program yang dijalankan langsung. Gunakan pola berikut untuk kode yang hanya perlu berjalan saat file dijalankan langsung:

```python
def main():
    print("Program utama berjalan")


if __name__ == "__main__":
    main()
```

Saat file dijalankan langsung, nilai `__name__` adalah `"__main__"`. Saat diimpor dari file lain, blok tersebut tidak dijalankan.

## 6.4 Package

Package adalah direktori untuk mengelompokkan module terkait:

```text
project/
├── main.py
└── tools/
    ├── __init__.py
    └── text.py
```

Isi `tools/text.py`:

```python
def normalize(text):
    return text.strip().lower()
```

Gunakan function dari `main.py`:

```python
from tools.text import normalize

print(normalize("  Halo Python  "))
```

File `__init__.py` membuat package mudah dikenali dan dapat digunakan untuk inisialisasi package. Pada versi Python modern, beberapa package dapat bekerja tanpa file tersebut, tetapi struktur ini tetap jelas untuk materi pemula.

## 6.5 Memasang package pihak ketiga

Package pihak ketiga dipasang terpisah dari standard library. Buat dan aktifkan virtual environment terlebih dahulu agar dependency project terisolasi. Langkah lengkapnya dibahas pada [Virtual Environment dan pip](09-virtual-environments.md).

Setelah environment aktif, pasang package menggunakan `pip`, misalnya:

```bash
python -m pip install nama-package
```

Gunakan dokumentasi resmi package untuk memeriksa nama dan cara pemakaiannya. Jangan memasang package yang tidak dikenal atau tidak diperlukan.

### Challenge

Susun ulang program pencatatan belanja dari modul sebelumnya:

1. Simpan function perhitungan dalam module tersendiri.
2. Buat function `main()` pada file utama.
3. Gunakan `if __name__ == "__main__":` untuk menjalankan `main()`.
4. Jalankan program dari terminal dan pastikan import berhasil.

### Ringkasan

- Module adalah file Python yang dapat diimpor.
- Package mengelompokkan module.
- `if __name__ == "__main__":` memisahkan kode yang berjalan langsung dari kode yang diimpor.
- Virtual environment membantu mengisolasi dependency setiap project.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Import | Memakai kode dari module lain di dalam program. |
| Standard library | Kumpulan module bawaan Python yang tidak perlu dipasang terpisah. |
| Package | Direktori yang mengelompokkan module terkait. |
| Dependency | Library atau package lain yang dibutuhkan agar program bekerja. |
| Entry point | File atau bagian awal yang menjalankan program, biasanya memanggil `main()`. |

---

Lanjutkan ke [File Handling dan JSON/CSV](07-file-handling.md).
