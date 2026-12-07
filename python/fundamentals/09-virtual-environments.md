# 9. VIRTUAL ENVIRONMENT DAN PIP

Virtual environment mengisolasi package Python untuk satu project. Dengan demikian, dependency satu project tidak perlu bercampur dengan dependency project lain atau instalasi Python sistem.

## 9.1 Membuat virtual environment

Dari direktori project, buat environment bernama `.venv`:

```bash
python -m venv .venv
```

Jika sistem menggunakan perintah `python3`, gunakan `python3 -m venv .venv`.

## 9.2 Mengaktifkan environment

Linux atau macOS:

```bash
source .venv/bin/activate
```

Windows Command Prompt:

```bat
.venv\Scripts\activate.bat
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Setelah aktif, terminal biasanya menampilkan nama environment. Jalankan `python --version` untuk memastikan Python yang digunakan sesuai.

Untuk keluar dari environment, jalankan:

```bash
deactivate
```

## 9.3 Memasang package

Gunakan `python -m pip` agar `pip` berjalan menggunakan interpreter Python yang sedang aktif:

```bash
python -m pip install requests
```

Periksa package yang terpasang:

```bash
python -m pip list
```

Pasang hanya package yang diperlukan dan gunakan sumber package yang tepercaya.

## 9.4 Mencatat dependency project

Salah satu cara mencatat package yang terpasang adalah menyimpan daftar ke `requirements.txt`:

```bash
python -m pip freeze > requirements.txt
```

Environment baru dapat memasang daftar tersebut dengan:

```bash
python -m pip install -r requirements.txt
```

`pip freeze` mencatat seluruh package yang terpasang pada environment saat itu. Untuk project lebih besar, tinjau file dependency dan hindari memasukkan package yang tidak dibutuhkan.

## 9.5 Mengatur file yang tidak perlu di-commit

Tambahkan direktori environment ke `.gitignore`:

```gitignore
.venv/
__pycache__/
```

Commit `requirements.txt` bila project memerlukannya, tetapi jangan commit direktori `.venv`. Environment dapat dibuat ulang dari dependency project.

### Praktik

Buat direktori project baru, buat dan aktifkan `.venv`, lalu periksa versi Python dan daftar package. Setelah selesai, keluar dari environment.

### Challenge

Buat project kecil dengan satu dependency eksternal. Catat dependency ke `requirements.txt`, lalu jelaskan langkah yang diperlukan teman sekelas untuk membuat environment baru dan menjalankan project.

### Ringkasan

- Virtual environment mengisolasi package per project.
- Gunakan `python -m pip` agar interpreter dan `pip` yang dipakai konsisten.
- `requirements.txt` mencatat dependency yang dibutuhkan project.
- Commit file dependency, bukan direktori `.venv`.

### Istilah penting

| Istilah | Arti sederhana |
|---|---|
| Environment | Kumpulan pengaturan dan package yang digunakan saat program berjalan. |
| Virtual environment | Environment Python terpisah untuk satu project. |
| Package manager | Alat untuk memasang dan mengelola package; `pip` adalah package manager Python. |
| Dependency | Package tambahan yang diperlukan oleh project. |
| `.gitignore` | File yang memberi tahu Git file atau folder mana yang tidak perlu dimasukkan ke repository. |

---

Lanjutkan ke [Testing dengan unittest](10-testing.md).
