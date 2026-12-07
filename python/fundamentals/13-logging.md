# 13. LOGGING

Logging mencatat pesan selama program berjalan. Log dapat membantu memahami alur program dan mendiagnosis masalah, terutama ketika output `print()` tidak lagi cukup.

## 13.1 Menggunakan level log

Module `logging` menyediakan beberapa tingkat pesan:

| Level | Kegunaan |
|---|---|
| `DEBUG` | Informasi rinci untuk proses diagnosis |
| `INFO` | Informasi bahwa proses berjalan |
| `WARNING` | Kondisi yang perlu diperhatikan |
| `ERROR` | Operasi gagal |
| `CRITICAL` | Kegagalan serius yang menghambat program |

Contoh penggunaan:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s: %(message)s",
)

logging.debug("Detail diagnosis")
logging.info("Program dimulai")
logging.warning("Menggunakan nilai default")
```

Dengan level `INFO`, pesan `DEBUG` tidak ditampilkan. Atur level ke `DEBUG` saat membutuhkan detail lebih banyak.

## 13.2 Logger per module

Pada program dengan beberapa module, buat logger berdasarkan nama module:

```python
import logging

logger = logging.getLogger(__name__)


def load_settings():
    logger.info("Membaca pengaturan")
```

Konfigurasi dasar biasanya dilakukan sekali pada entry point program:

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
```

Module lain dapat menggunakan `logging.getLogger(__name__)` tanpa mengatur format berulang kali.

## 13.3 Mencatat exception

Gunakan `logger.exception()` di dalam blok `except` untuk mencatat pesan beserta traceback:

```python
import logging
from pathlib import Path

logger = logging.getLogger(__name__)

try:
    text = Path("data.txt").read_text(encoding="utf-8")
except OSError:
    logger.exception("Tidak dapat membaca data.txt")
    raise
```

Contoh ini mencatat error lalu meneruskannya kembali dengan `raise`, sehingga kegagalan tidak disamarkan sebagai keberhasilan.

## 13.4 Menulis log ke file

Untuk project kecil, `basicConfig()` dapat diarahkan ke file:

```python
import logging

logging.basicConfig(
    filename="app.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
    encoding="utf-8",
)
```

Pastikan folder tujuan tersedia dan log tidak menyimpan kata sandi, token, data pribadi, atau informasi sensitif lainnya.

### Praktik

Tambahkan logging ke program yang membaca file: catat saat proses dimulai, saat file berhasil dibaca, dan ketika terjadi error. Tetap tampilkan pesan pengguna yang mudah dipahami.

### Challenge

Tambahkan logger pada CLI dari modul sebelumnya. Gunakan level yang sesuai dan pastikan error tetap menghasilkan kegagalan yang terlihat, bukan pesan sukses palsu.

### Ringkasan

- Logging menyediakan pesan dengan level dan format yang konsisten.
- Gunakan logger per module dan konfigurasi pada entry point.
- `logger.exception()` menyertakan traceback di dalam blok `except`.
- Jangan menulis informasi rahasia ke log.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Log | Catatan yang dibuat program tentang proses atau masalah yang terjadi. |
| Logger | Alat yang digunakan kode untuk membuat dan mengirim pesan log. |
| Log level | Tingkat kepentingan pesan, misalnya `INFO` atau `ERROR`. |
| Traceback | Rangkaian lokasi kode yang membantu menemukan sumber error. |
| Entry point | Bagian awal program tempat konfigurasi dan proses utama dimulai. |

---

Setelah menyelesaikan Fundamentals, lanjutkan ke [Python Fundamentals untuk Cybersecurity](../cybersecurity/01-python-fundamentals.md).
