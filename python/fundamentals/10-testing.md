# 10. TESTING DENGAN UNITTEST

Test memeriksa apakah program menghasilkan perilaku yang diharapkan. Test kecil untuk satu bagian program disebut unit test.

## 10.1 Function yang akan diuji

Buat struktur project:

```text
project/
├── calculations.py
└── test_calculations.py
```

Isi `calculations.py`:

```python
def calculate_total(price, quantity):
    if price < 0:
        raise ValueError("Harga tidak boleh negatif.")
    if quantity < 0:
        raise ValueError("Jumlah tidak boleh negatif.")

    return price * quantity
```

Function ini memvalidasi input dan mengembalikan total harga.

## 10.2 Menulis test

Isi `test_calculations.py`:

```python
import unittest

from calculations import calculate_total


class CalculateTotalTests(unittest.TestCase):
    def test_multiplies_price_by_quantity(self):
        self.assertEqual(calculate_total(5000, 3), 15000)

    def test_zero_quantity_returns_zero(self):
        self.assertEqual(calculate_total(5000, 0), 0)

    def test_negative_price_raises_value_error(self):
        with self.assertRaises(ValueError):
            calculate_total(-1, 3)


if __name__ == "__main__":
    unittest.main()
```

Nama file `test_*.py` memungkinkan `unittest` menemukan test secara otomatis. Setiap test memeriksa satu perilaku yang spesifik.

## 10.3 Menjalankan test

Dari direktori project, jalankan:

```bash
python -m unittest -v
```

`unittest` mencari test dan menampilkan status setiap pemeriksaan. Jika test gagal, baca nilai yang diharapkan dan nilai aktual untuk menemukan penyebabnya.

## 10.4 Assertion yang umum

- `assertEqual(actual, expected)` memeriksa kesamaan nilai.
- `assertTrue(value)` dan `assertFalse(value)` memeriksa kondisi boolean.
- `assertIn(item, collection)` memeriksa keanggotaan.
- `assertRaises(ExceptionType)` memeriksa bahwa exception tertentu terjadi.

Assertion membandingkan hasil program dengan perilaku yang diharapkan; jangan mengubah expected result agar sekadar membuat test lolos tanpa memahami hasil yang benar.

### Praktik

Tulis test untuk function yang menghitung rata-rata. Uji lebih dari satu nilai, satu nilai, dan list kosong sesuai aturan yang kamu tetapkan.

### Challenge

Tambahkan test untuk seluruh aturan validasi `calculate_total()`. Pastikan test mencakup kasus normal, nilai batas, dan input yang tidak valid.

### Ringkasan

- Unit test memeriksa bagian kecil program secara terpisah.
- `unittest.TestCase` menyediakan assertion untuk memeriksa hasil.
- Jalankan test dengan `python -m unittest -v`.
- Test yang baik memeriksa perilaku normal dan kondisi batas yang relevan.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Unit test | Pemeriksaan otomatis untuk satu bagian kecil program, misalnya satu function. |
| Assertion | Pernyataan dalam test yang membandingkan hasil program dengan hasil yang diharapkan. |
| Expected dan actual | Hasil yang seharusnya didapat dan hasil yang benar-benar diberikan program. |
| Edge case | Situasi batas atau tidak biasa, seperti list kosong atau nilai nol. |
| Test discovery | Proses `unittest` mencari file dan function test secara otomatis. |

---

Lanjutkan ke [Type Hints](11-type-hints.md).
