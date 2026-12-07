# 8. ERROR HANDLING

Error dapat terjadi karena input yang tidak sesuai, file yang tidak tersedia, atau operasi yang gagal. Penanganan yang baik membantu program memberi informasi jelas dan tetap mudah diperbaiki.

## 8.1 Memahami exception

Exception adalah kondisi error yang terjadi saat program dijalankan. Contohnya:

```python
number = int("bukan angka")
```

Kode tersebut menimbulkan `ValueError` karena teks tidak dapat dikonversi menjadi integer.

## 8.2 Menangani exception tertentu

Gunakan `try` dan `except` untuk menangani error yang memang dapat diperkirakan:

```python
try:
    age = int(input("Usia: "))
except ValueError:
    print("Masukkan usia dalam bentuk bilangan bulat.")
else:
    print(f"Usia yang dimasukkan: {age}")
```

- `try`: kode yang mungkin menimbulkan exception.
- `except`: tindakan untuk jenis exception tertentu.
- `else`: dijalankan jika blok `try` berhasil tanpa exception.

Tangkap exception yang spesifik agar masalah lain tidak tersembunyi.

## 8.3 Beberapa jenis error

Satu operasi dapat memiliki lebih dari satu jenis kegagalan. Tangani setiap jenis sesuai tindakannya:

```python
from pathlib import Path

file_path = Path("data.txt")

try:
    content = file_path.read_text(encoding="utf-8")
except FileNotFoundError:
    print("File data.txt tidak ditemukan.")
except PermissionError:
    print("Program tidak memiliki izin membaca file.")
else:
    print(content)
```

Hindari `except:` tanpa jenis exception: ini dapat menangkap hal yang tidak dimaksudkan, termasuk interupsi program.

## 8.4 finally dan cleanup

Blok `finally` dijalankan baik operasi berhasil maupun gagal. Gunakan untuk tindakan cleanup yang memang diperlukan:

```python
try:
    print("Menjalankan proses")
except RuntimeError as error:
    print(f"Proses gagal: {error}")
finally:
    print("Proses selesai")
```

Untuk file, context manager `with` biasanya lebih sederhana dan lebih aman daripada menutup file sendiri dalam `finally`.

## 8.5 Menghasilkan exception

Function dapat menolak input yang tidak memenuhi aturan dengan `raise`:

```python
def calculate_discount(price, percentage):
    if price < 0:
        raise ValueError("Harga tidak boleh negatif.")
    if not 0 <= percentage <= 100:
        raise ValueError("Persentase harus antara 0 dan 100.")

    return price * (1 - percentage / 100)
```

Pemanggil dapat menangani `ValueError` jika perlu memberikan pesan yang sesuai:

```python
try:
    total = calculate_discount(100_000, 10)
except ValueError as error:
    print(f"Input tidak valid: {error}")
else:
    print(f"Total setelah diskon: {total}")
```

Jangan gunakan exception sebagai pengganti pemeriksaan kondisi biasa jika kondisi tersebut mudah diperiksa secara langsung.

### Praktik

Buat program yang meminta dua bilangan dan membaginya. Tangani input yang bukan angka serta pembagi nol dengan pesan yang berbeda.

### Challenge

Tambahkan validasi ke program pembaca CSV dari modul sebelumnya. Tangani file yang tidak ditemukan dan nilai angka yang tidak valid tanpa menyembunyikan error lain.

### Ringkasan

- Exception melaporkan kondisi error saat program berjalan.
- Tangkap jenis exception yang memang dapat ditangani.
- `else` berjalan ketika `try` berhasil; `finally` berjalan setelah keduanya.
- Gunakan `raise` untuk menolak input yang melanggar aturan function.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Exception | Sinyal bahwa suatu operasi mengalami masalah saat program berjalan. |
| Traceback | Jejak yang menunjukkan lokasi dan urutan kode saat error terjadi. |
| Validasi | Pemeriksaan apakah input sesuai aturan sebelum digunakan. |
| Cleanup | Langkah menutup atau merapikan sumber daya setelah dipakai. |
| Exception spesifik | Jenis error tertentu, misalnya `FileNotFoundError`, yang dapat ditangani secara tepat. |

---

Lanjutkan ke [Virtual Environment dan pip](09-virtual-environments.md).
