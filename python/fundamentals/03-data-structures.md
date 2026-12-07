# 3. STRUKTUR DATA

Struktur data membantu kita menyimpan dan mengelola kumpulan nilai. Pada modul ini, kita akan mempelajari `list`, `tuple`, `set`, dan `dict`.

## 3.1 List

`list` menyimpan urutan nilai yang dapat diubah. List menggunakan tanda kurung siku:

```python
tasks = ["belajar", "berlatih", "istirahat"]

print(tasks[0])
tasks.append("membaca")
tasks[1] = "mengerjakan latihan"

print(tasks)
```

Index dimulai dari `0`, sehingga `tasks[0]` mengambil item pertama. Index yang tidak tersedia akan menimbulkan `IndexError`.

Operasi list yang umum:

| Operasi | Kegunaan |
|---|---|
| `append(item)` | Menambahkan satu item di akhir |
| `extend(items)` | Menambahkan beberapa item |
| `remove(item)` | Menghapus item berdasarkan nilai |
| `pop()` | Menghapus dan mengembalikan item |
| `len(list)` | Menghitung jumlah item |

## 3.2 Tuple

`tuple` menyimpan urutan nilai yang tidak dapat diubah setelah dibuat:

```python
location = (-6.2, 106.8)
latitude, longitude = location

print(latitude, longitude)
```

Tuple cocok untuk kumpulan nilai tetap yang urutannya bermakna.

## 3.3 Set

`set` menyimpan nilai unik tanpa menjamin urutan:

```python
attendees = {"Ayu", "Bima", "Ayu"}
print(attendees)
```

Nama `"Ayu"` hanya tersimpan sekali. Gunakan `add()` untuk menambahkan nilai dan `discard()` untuk menghapus nilai tanpa error jika item tidak ditemukan.

## 3.4 Dictionary

`dict` menyimpan pasangan key dan value:

```python
student = {
    "name": "Ayu",
    "grade": 11,
    "active": True,
}

print(student["name"])
student["grade"] = 12
student["school"] = "SMA Nusantara"
```

Gunakan `get()` jika key mungkin tidak tersedia:

```python
email = student.get("email", "Belum diisi")
print(email)
```

Key harus unik. Mengakses key yang tidak ada dengan `student["email"]` akan menimbulkan `KeyError`.

## 3.5 Mengolah kumpulan data

Struktur data dapat digunakan bersama perulangan:

```python
scores = [78, 92, 85]

for score in scores:
    print(f"Nilai: {score}")

average = sum(scores) / len(scores)
print(f"Rata-rata: {average:.1f}")
```

Gunakan bentuk data yang sesuai dengan kebutuhan:

- `list`: urutan yang mungkin berubah atau berisi duplikat.
- `tuple`: urutan tetap.
- `set`: nilai unik.
- `dict`: pencarian nilai berdasarkan key.

### Praktik — Daftar kontak

Buat list berisi beberapa dictionary kontak:

```python
contacts = [
    {"name": "Ayu", "phone": "081234567890"},
    {"name": "Bima", "phone": "089876543210"},
]

for contact in contacts:
    print(f"{contact['name']}: {contact['phone']}")
```

### Challenge

Buat program yang:

1. Menyimpan minimal tiga nama dan nilai dalam list of dictionaries.
2. Menampilkan nama dan nilai setiap orang.
3. Menghitung nilai tertinggi dan rata-rata kelas.
4. Menggunakan set untuk menampilkan nama yang unik.

### Ringkasan

- List, tuple, set, dan dictionary memiliki karakteristik yang berbeda.
- Pilih struktur data berdasarkan cara data akan digunakan.
- Kumpulan data dapat diproses menggunakan perulangan dan fungsi bawaan.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Struktur data | Cara menyusun dan menyimpan kumpulan nilai agar mudah digunakan. |
| Index | Nomor posisi item dalam urutan; di Python, posisi pertama bernomor `0`. |
| Mutable | Dapat diubah setelah dibuat, seperti `list` dan `dict`. |
| Immutable | Tidak dapat diubah setelah dibuat, seperti `tuple`. |
| Key dan value | Pada dictionary, key adalah nama untuk mencari data dan value adalah data yang disimpan. |
| Duplikat | Nilai yang muncul lebih dari sekali dalam kumpulan data. |

---

Lanjutkan ke [Functions dan Scope](04-functions.md).
