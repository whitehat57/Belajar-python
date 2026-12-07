# 11. TYPE HINTS

Type hints menjelaskan tipe data yang diharapkan oleh function atau variable. Petunjuk ini membantu pembaca dan editor, tetapi Python tidak otomatis menegakkannya saat program berjalan.

## 11.1 Menambahkan anotasi pada function

Gunakan anotasi parameter dan return value:

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity


total = calculate_total(12.5, 3)
print(total)
```

`price: float` dan `quantity: int` menjelaskan tipe input yang diharapkan. `-> float` menjelaskan tipe hasil.

Type hints bukan pengganti validasi. Pemanggil masih dapat memberikan nilai dengan tipe berbeda; program perlu memvalidasi data jika kebenaran input penting.

## 11.2 Tipe koleksi

Pada Python modern, gunakan tipe bawaan dengan parameter tipe:

```python
def calculate_average(scores: list[float]) -> float:
    if not scores:
        return 0.0

    return sum(scores) / len(scores)
```

Beberapa contoh lain:

```python
names: list[str] = ["Ayu", "Bima"]
coordinates: tuple[float, float] = (-6.2, 106.8)
unique_ids: set[int] = {10, 20, 30}
scores_by_name: dict[str, int] = {"Ayu": 90}
```

## 11.3 Nilai yang mungkin tidak tersedia

Gunakan `| None` jika suatu nilai dapat berupa tipe tertentu atau `None` (Python 3.10+):

```python
def find_score(scores: dict[str, int], name: str) -> int | None:
    return scores.get(name)


score = find_score({"Ayu": 90}, "Bima")
if score is not None:
    print(f"Nilai: {score}")
else:
    print("Nilai belum tersedia")
```

Memeriksa `is not None` memastikan nilai yang belum ada tidak dipakai seolah-olah merupakan angka.

## 11.4 Anotasi class dan variable

Anotasi dapat membantu menjelaskan atribut dan nilai:

```python
class Student:
    def __init__(self, name: str, scores: list[int]) -> None:
        self.name: str = name
        self.scores: list[int] = scores
```

`-> None` berarti function tidak mengembalikan nilai yang digunakan pemanggil.

### Praktik

Tambahkan type hints pada function perhitungan dan validasi dari modul sebelumnya. Pastikan parameter dan return value terdokumentasi.

### Challenge

Tambahkan anotasi ke function yang membaca daftar tugas dari JSON. Nyatakan tipe hasil yang diharapkan dan tentukan bagaimana function akan melaporkan data yang tidak valid.

### Ringkasan

- Type hints mendokumentasikan tipe input dan output.
- Anotasi dapat digunakan pada parameter, return value, variable, dan atribut.
- Python tidak menegakkan type hints secara otomatis saat runtime.
- Validasi tetap diperlukan untuk input yang tidak tepercaya.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Type hint | Petunjuk tentang jenis nilai yang diharapkan pada variable atau function. |
| Anotasi | Catatan tipe yang ditulis di kode, misalnya `name: str`. |
| Runtime | Waktu ketika program benar-benar sedang dijalankan. |
| Static type checker | Alat yang memeriksa kecocokan tipe dari kode sebelum program dijalankan. |
| Tipe opsional | Tipe yang mungkin berisi nilai tertentu atau `None` jika nilainya belum tersedia. |

---

Lanjutkan ke [Membuat CLI dengan argparse](12-argparse-cli.md).
