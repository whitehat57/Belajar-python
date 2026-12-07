# 7. FILE HANDLING DAN JSON/CSV

Program sering perlu membaca atau menyimpan data. Python menyediakan `pathlib` untuk mengelola path, serta module `json` dan `csv` untuk format data umum.

## 7.1 Bekerja dengan file teks

Gunakan `Path` untuk membuat path file. `write_text()` menulis teks dan mengganti isi file jika file sudah ada:

```python
from pathlib import Path

notes_path = Path("notes.txt")
notes_path.write_text("Belajar Python\n", encoding="utf-8")
```

Gunakan `read_text()` untuk membaca seluruh isi file:

```python
content = notes_path.read_text(encoding="utf-8")
print(content)
```

Untuk file besar, baca baris demi baris agar seluruh isi tidak harus dimuat ke memori sekaligus:

```python
with notes_path.open(encoding="utf-8") as file:
    for line in file:
        print(line.rstrip())
```

`with` memastikan file ditutup setelah selesai digunakan. Path relatif dihitung dari working directory saat program dijalankan, bukan selalu dari direktori tempat file Python berada.

## 7.2 Membaca dan menulis JSON

JSON cocok untuk menyimpan data terstruktur seperti dictionary dan list:

```python
import json
from pathlib import Path

settings = {
    "theme": "light",
    "notifications": True,
}

settings_path = Path("settings.json")
settings_path.write_text(
    json.dumps(settings, indent=2),
    encoding="utf-8",
)
```

Gunakan `json.loads()` untuk mengubah teks JSON menjadi data Python:

```python
loaded_settings = json.loads(
    settings_path.read_text(encoding="utf-8")
)

print(loaded_settings["theme"])
```

`json.dumps()` menghasilkan teks JSON dari data Python, sedangkan `json.loads()` membaca teks JSON. JSON yang tidak valid akan menimbulkan `json.JSONDecodeError`.

## 7.3 Membaca dan menulis CSV

CSV umum digunakan untuk data berbentuk tabel. `DictReader` dan `DictWriter` menghubungkan setiap kolom dengan nama field:

```python
import csv
from pathlib import Path

scores_path = Path("scores.csv")
rows = [
    {"name": "Ayu", "score": 90},
    {"name": "Bima", "score": 82},
]

with scores_path.open("w", newline="", encoding="utf-8") as file:
    writer = csv.DictWriter(file, fieldnames=["name", "score"])
    writer.writeheader()
    writer.writerows(rows)
```

Baca data tersebut:

```python
with scores_path.open(newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)

    for row in reader:
        print(row["name"], row["score"])
```

Nilai dari file CSV dibaca sebagai string. Konversikan ke tipe yang sesuai sebelum melakukan perhitungan, misalnya `int(row["score"])`.

### Praktik

Buat program yang menyimpan daftar tugas sebagai JSON. Setiap tugas memiliki `title` dan `done`. Baca file tersebut kembali dan tampilkan tugas yang belum selesai.

### Challenge

Buat program yang membaca nilai siswa dari CSV, menghitung rata-rata, lalu menyimpan hasil ringkasan ke file JSON. Pertimbangkan apa yang harus dilakukan jika file tidak ada atau CSV tidak berisi baris data.

### Ringkasan

- `pathlib.Path` membantu membaca dan menulis file.
- Gunakan `with` agar file ditutup dengan benar.
- Module `json` mengolah data terstruktur; module `csv` mengolah data tabular.
- Data teks dari file perlu divalidasi dan dikonversi sebelum digunakan.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Path | Alamat atau lokasi file di dalam folder. |
| Path relatif | Lokasi file yang dihitung dari folder kerja saat program dijalankan. |
| Encoding | Aturan untuk mengubah teks menjadi data yang disimpan; UTF-8 mendukung banyak jenis karakter. |
| JSON | Format teks untuk menyimpan data terstruktur, seperti object dan daftar. |
| CSV | Format teks untuk menyimpan data berbentuk baris dan kolom. |
| Serialisasi | Mengubah data program menjadi bentuk yang dapat disimpan atau dikirim, seperti JSON. |
| Context manager | Mekanisme `with` yang mengatur awal dan akhir pemakaian sumber daya, seperti file. |

---

Lanjutkan ke [Error Handling](08-error-handling.md).
