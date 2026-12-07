# 12. MEMBUAT CLI DENGAN ARGPARSE

Command-line interface (CLI) memungkinkan pengguna memberi input melalui argumen terminal. Module standard library `argparse` membantu membaca argumen, membuat bantuan penggunaan, dan memvalidasi tipe dasar.

## 12.1 Membuat parser

Buat file `sum_numbers.py`:

```python
import argparse


def main():
    parser = argparse.ArgumentParser(
        description="Menjumlahkan beberapa bilangan bulat."
    )
    parser.add_argument(
        "numbers",
        nargs="+",
        type=int,
        help="Satu atau lebih bilangan bulat.",
    )
    args = parser.parse_args()

    print(sum(args.numbers))


if __name__ == "__main__":
    main()
```

Argumen `numbers` bersifat positional. `nargs="+"` meminta setidaknya satu nilai, sementara `type=int` mengonversi setiap nilai menjadi integer.

## 12.2 Menjalankan program

Jalankan program dengan beberapa angka:

```bash
python sum_numbers.py 10 20 30
```

Hasilnya:

```text
60
```

`argparse` membuat opsi bantuan secara otomatis:

```bash
python sum_numbers.py --help
```

Jika pengguna tidak memberi angka atau memberikan teks yang bukan integer, parser akan menampilkan pesan penggunaan dan error.

## 12.3 Menambahkan optional argument

Optional argument biasanya diawali `--`:

```python
parser.add_argument(
    "--label",
    default="Total",
    help="Label hasil yang ditampilkan.",
)
```

Setelah `args = parser.parse_args()`, gunakan nilai tersebut:

```python
print(f"{args.label}: {sum(args.numbers)}")
```

Pengguna dapat mengubah label tanpa mengubah kode:

```bash
python sum_numbers.py 10 20 --label Jumlah
```

## 12.4 Memisahkan parsing dari logika

Untuk program yang berkembang, pisahkan perhitungan dari pengolahan argumen:

```python
def calculate_sum(numbers: list[int]) -> int:
    return sum(numbers)
```

Dengan demikian, function perhitungan dapat diuji sendiri, sedangkan `argparse` menangani interaksi terminal.

### Praktik

Buat CLI yang menerima daftar nilai integer dan menampilkan nilai rata-rata. Tambahkan bantuan singkat serta tangani kondisi ketika daftar kosong.

### Challenge

Buat CLI pembaca file CSV yang menerima path file melalui argumen positional dan nama kolom angka melalui `--column`. Validasi file dan kolom, lalu tampilkan ringkasan dengan pesan error yang jelas.

### Ringkasan

- `argparse` membaca argumen CLI dan menghasilkan bantuan otomatis.
- Argumen positional dan optional memiliki kegunaan berbeda.
- `type` dapat membantu mengonversi input dasar.
- Pisahkan logika program dari parsing argumen agar lebih mudah diuji.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| CLI | Cara menggunakan program dengan mengetik perintah di terminal. |
| Argumen | Nilai atau pilihan yang diberikan saat perintah program dijalankan. |
| Argumen positional | Argumen yang dikenali dari urutannya, seperti nama file setelah nama program. |
| Argumen optional | Pilihan tambahan yang biasanya diawali tanda seperti `--label`. |
| Parser | Bagian program yang membaca dan mengartikan argumen. |

---

Lanjutkan ke [Logging](13-logging.md).
