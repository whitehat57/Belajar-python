# Module 02 — Prompt Engineering Fundamentals

**Practical AI & Prompt Engineering**  
*A Self-Learning Handbook for Business & Technical Productivity*

---

## Learning Objectives

Setelah menyelesaikan modul ini, kamu diharapkan mampu:

1. Memahami pengertian dan tujuan prompt engineering.
2. Mengidentifikasi komponen penting dalam sebuah prompt.
3. Menyusun instruksi yang jelas, spesifik, dan tidak ambigu.
4. Menggunakan zero-shot, one-shot, dan few-shot prompting.
5. Membedakan system prompting, contextual prompting, dan role prompting.
6. Menentukan kapan contoh (*examples*) perlu diberikan kepada model.
7. Mengembangkan prompt melalui proses eksperimen dan evaluasi.
8. Menggunakan prompt untuk kebutuhan bisnis dan pekerjaan teknis.

## 1. Introduction: What Is Prompt Engineering?

Pada Modul 01 kita sudah memahami bahwa Large Language Model (LLM) menghasilkan respons berdasarkan input dan konteks yang tersedia.

Sekarang kita akan membahas bagaimana merancang input tersebut agar model menghasilkan output yang sesuai dengan tujuan.

**Prompt** adalah instruksi, pertanyaan, atau rangkaian informasi yang diberikan kepada model untuk memengaruhi respons yang dihasilkan.

**Prompt Engineering** adalah proses merancang, menguji, dan menyempurnakan prompt agar model menghasilkan output yang relevan dengan kebutuhan tertentu.

Prompt engineering bukan sekadar mencari kalimat ajaib yang membuat AI memberikan jawaban sempurna.

Prosesnya lebih dekat dengan kegiatan merancang instruksi untuk sebuah sistem:

1. Menentukan tujuan.
2. Menyediakan informasi yang dibutuhkan.
3. Menjelaskan pekerjaan yang harus dilakukan.
4. Menentukan bentuk hasil.
5. Menguji respons.
6. Memperbaiki instruksi berdasarkan hasil pengujian.

### 1.1 Prompt Engineering Is an Iterative Process

Misalkan Nusa Business Supply ingin menggunakan AI untuk membuat deskripsi produk.

Prompt awal:

```text
Buat deskripsi produk cokelat.
```

Output yang dihasilkan mungkin berupa deskripsi umum. Model belum mengetahui jenis cokelat, karakteristik produk, target pelanggan, atau tujuan penggunaan deskripsi tersebut.

Kita kemudian memperbaikinya:

```text
Buat deskripsi produk cokelat premium
untuk katalog online.

Produk:
Dark Chocolate Bar 70% Cocoa

Karakteristik:
- Menggunakan biji kakao fermentasi.
- Rasa dominan kakao.
- Dikemas dalam ukuran 80 gram.

Target pelanggan:
Konsumen dewasa yang menyukai cokelat premium.

Gunakan bahasa profesional, informatif,
dan menarik. Maksimal 100 kata.
```

Prompt kedua memberikan informasi lebih lengkap sehingga model memiliki dasar yang lebih baik untuk menyusun deskripsi.

Namun, proses belum tentu selesai. Kita masih perlu mengevaluasi apakah hasilnya:

- Akurat terhadap karakteristik produk.
- Tidak menambahkan klaim yang tidak diberikan.
- Sesuai dengan target pelanggan.
- Sesuai dengan batas panjang.
- Layak digunakan pada katalog.

**WHITEPAPER CORE**

Google menekankan bahwa kualitas hasil dapat dipengaruhi oleh kejelasan prompt dan teknik prompting yang digunakan. Model tidak sempurna; instruksi yang lebih jelas membantu model menghasilkan respons yang lebih relevan.

## 2. Anatomy of an Effective Prompt

Tidak ada satu struktur prompt yang wajib digunakan untuk seluruh pekerjaan. Namun, kita dapat menggunakan beberapa komponen sebagai kerangka dasar.

### 2.1 Lima Komponen Utama

Dalam handbook ini kita menggunakan lima komponen praktis:

| Komponen | Fungsi |
|---|---|
| Role | Menentukan perspektif atau peran yang diminta |
| Context | Memberikan latar belakang dan informasi relevan |
| Task / Instruction | Menjelaskan pekerjaan yang harus dilakukan |
| Input | Menyediakan data atau materi yang diproses |
| Output Format | Menentukan bentuk hasil yang diharapkan |

Kelima komponen tersebut merupakan kerangka editorial untuk membantu menyusun prompt. Bukan format baku yang diwajibkan oleh semua model.

### 2.2 Role

Role menentukan perspektif yang diminta dari model.

Contoh:

```text
Bertindak sebagai business analyst.
```

Atau:

```text
Bertindak sebagai Python code reviewer
yang berfokus pada readability, maintainability,
dan keamanan kode.
```

Role membantu mengarahkan fokus dan gaya respons.

Namun, memberikan role tidak otomatis menjadikan model seorang ahli yang memiliki pengalaman profesional nyata. Hasilnya tetap bergantung pada kemampuan model, konteks, dan kualitas instruksi.

### 2.3 Context

Context menyediakan informasi latar belakang yang relevan dengan pekerjaan.

Contoh:

```text
Context:

Nusa Business Supply merupakan perusahaan
distribusi produk makanan dan minuman.

Perusahaan melayani pelanggan B2B seperti:
- Retail store
- Restoran
- Kafe
- Reseller

Saat ini perusahaan ingin meningkatkan
efisiensi proses penjualan.
```

Tanpa konteks, model mungkin memberikan rekomendasi yang terlalu umum.

Dengan konteks, model dapat menyesuaikan respons terhadap situasi yang dijelaskan.

### 2.4 Task / Instruction

Task menjelaskan pekerjaan yang harus dilakukan.

Gunakan kata kerja yang menggambarkan tindakan secara spesifik.

Contoh:

- Analyze
- Classify
- Compare
- Create
- Describe
- Extract
- Generate
- Identify
- Organize
- Recommend
- Rewrite
- Summarize
- Translate

Bandingkan:

```text
Tolong bantu dengan data penjualan ini.
```

Dengan:

```text
Analisis data penjualan berikut.

Identifikasi:
1. Produk dengan penjualan tertinggi.
2. Produk dengan penjualan terendah.
3. Perubahan penjualan bulanan.
4. Anomali yang perlu diperiksa.

Jangan membuat kesimpulan tentang penyebab
perubahan jika tidak didukung oleh data.
```

Instruksi kedua menjelaskan tindakan yang diharapkan secara lebih konkret.

### 2.5 Input

Input adalah data atau materi yang harus diproses oleh model.

Contohnya:

```text
Data penjualan:

| Produk | Quantity | Harga |
|---|---:|---:|
| Dark Chocolate | 50 | 45000 |
| Cocoa Nibs | 30 | 65000 |
| Cocoa Powder | 20 | 55000 |
```

Input dapat berupa teks, tabel, dokumen, gambar, audio, atau format lain yang didukung oleh model.

Jangan menganggap model otomatis mengetahui data internal bisnis hanya karena nama perusahaan atau produk disebutkan.

Jika data dibutuhkan untuk menjawab pertanyaan, sediakan datanya atau hubungkan aplikasi dengan sumber data yang sesuai.

### 2.6 Output Format

Output format menentukan bagaimana hasil harus disajikan.

Contoh:

```text
Sajikan hasil dalam format:

1. Executive Summary
2. Key Findings
3. Data Analysis
4. Recommendations
5. Potential Risks

Gunakan bahasa Indonesia.
Sajikan tabel untuk perbandingan angka.
```

Format output membantu membuat hasil lebih mudah dibaca, dibandingkan, atau diproses lebih lanjut.

### 2.7 Menggabungkan Komponen Prompt

Berikut contoh prompt yang menggabungkan seluruh komponen.

```text
ROLE:
Bertindak sebagai business analyst.

CONTEXT:
Nusa Business Supply adalah perusahaan
distribusi produk makanan dan minuman B2B.

Perusahaan ingin mengevaluasi performa penjualan
selama satu bulan terakhir.

TASK:
Analisis data penjualan yang diberikan.

INPUT:
[MASUKKAN DATA PENJUALAN]

OUTPUT FORMAT:
1. Ringkasan performa penjualan.
2. Lima produk dengan penjualan tertinggi.
3. Produk dengan performa terendah.
4. Temuan penting.
5. Rekomendasi tindak lanjut.

INSTRUCTIONS:
- Gunakan hanya data yang diberikan.
- Tampilkan perhitungan yang relevan.
- Pisahkan fakta dan rekomendasi.
- Tandai informasi yang belum tersedia.
- Gunakan bahasa Indonesia profesional.
```

Prompt ini dapat dijadikan template awal untuk pekerjaan analisis data.

Tidak semua komponen harus selalu digunakan. Prompt sederhana untuk menerjemahkan satu kalimat mungkin tidak membutuhkan role, context, dan output format yang panjang.

**Practical Takeaway:** Gunakan komponen yang memang dibutuhkan oleh tugas. Prompt yang lebih panjang belum tentu lebih baik.

## 3. Zero-Shot Prompting

### 3.1 What Is Zero-Shot?

**WHITEPAPER CORE**

Zero-shot prompting merupakan teknik prompting paling sederhana. Pengguna memberikan deskripsi tugas tanpa memberikan contoh hasil yang harus ditiru.

Contoh dari whitepaper Google adalah klasifikasi ulasan film menjadi kategori POSITIVE, NEUTRAL, atau NEGATIVE.

Contoh sederhana:

```text
Klasifikasikan ulasan pelanggan berikut
menjadi POSITIVE, NEUTRAL, atau NEGATIVE.

Review:
"Produknya bagus, tetapi pengiriman
terlalu lama."

Sentiment:
```

Model diminta langsung melakukan klasifikasi berdasarkan instruksi.

### 3.2 Zero-Shot untuk Bisnis

Nusa Business Supply ingin mengelompokkan pertanyaan pelanggan berdasarkan kategori.

Prompt:

```text
Klasifikasikan pesan pelanggan berikut
ke dalam salah satu kategori:

- PRODUCT_INQUIRY
- PRICE_INQUIRY
- ORDER_STATUS
- COMPLAINT
- OTHER

Pesan:
"Apakah stok cocoa nibs 1 kg masih tersedia?"

Kategori:
```

Output yang diharapkan:

```text
PRODUCT_INQUIRY
```

Model tidak diberikan contoh sebelumnya. Ia hanya mengikuti instruksi dan kategori yang tersedia.

### 3.3 Kapan Menggunakan Zero-Shot?

Zero-shot cocok ketika:

- Tugas cukup sederhana.
- Kategori atau instruksi sudah jelas.
- Tidak diperlukan pola output yang sangat khusus.
- Model sudah mampu memahami bentuk tugas dari instruksi.

Contoh penggunaan:

- Terjemahan sederhana.
- Ringkasan singkat.
- Klasifikasi dasar.
- Penulisan deskripsi umum.
- Ekstraksi informasi sederhana.

### 3.4 Kelemahan Zero-Shot

Zero-shot dapat menghasilkan output yang tidak konsisten ketika:

- Definisi kategori tidak jelas.
- Tugas memiliki banyak pengecualian.
- Format output sangat spesifik.
- Model belum memahami pola yang diharapkan.
- Input memiliki variasi atau kasus khusus.

Jika zero-shot tidak menghasilkan output sesuai harapan, kita dapat memberikan contoh.

## 4. One-Shot and Few-Shot Prompting

### 4.1 One-Shot Prompting

**One-shot prompting** adalah teknik memberikan satu contoh kepada model sebelum model menyelesaikan tugas.

Tujuannya adalah menunjukkan pola yang harus diikuti.

Contoh:

```text
Klasifikasikan pesan pelanggan menjadi:
COMPLAINT, INQUIRY, atau ORDER.

Contoh:

Pesan:
"Barang yang saya terima rusak."

Kategori:
COMPLAINT

Sekarang klasifikasikan pesan berikut:

Pesan:
"Apakah produk cocoa powder tersedia
dalam kemasan 500 gram?"

Kategori:
```

Model mendapatkan satu contoh sebagai referensi.

### 4.2 Few-Shot Prompting

**Few-shot prompting** memberikan beberapa contoh agar model dapat mengenali pola tugas dengan lebih baik.

Contoh:

```text
Klasifikasikan pesan pelanggan menjadi:
COMPLAINT, INQUIRY, atau ORDER.

CONTOH 1

Pesan:
"Barang yang saya terima rusak."

Kategori:
COMPLAINT

CONTOH 2

Pesan:
"Apakah dark chocolate tersedia?"

Kategori:
INQUIRY

CONTOH 3

Pesan:
"Saya ingin memesan 20 kotak cocoa nibs."

Kategori:
ORDER

SEKARANG KLASIFIKASIKAN

Pesan:
"Apakah saya bisa mendapatkan harga
khusus untuk pembelian 100 kg?"

Kategori:
```

Output yang diharapkan:

```text
INQUIRY
```

Model melihat pola beberapa pasangan input-output sebelum menerima tugas baru.

### 4.3 Mengapa Few-Shot Efektif?

Contoh dapat membantu model memahami:

- Bentuk input.
- Pola klasifikasi.
- Format output.
- Gaya penulisan.
- Struktur data.
- Cara menangani variasi tertentu.

Google whitepaper menjelaskan bahwa contoh yang diberikan sebaiknya relevan, beragam, berkualitas, dan ditulis dengan baik.

Whitepaper juga menyebutkan tiga sampai lima contoh sebagai aturan praktis awal untuk few-shot prompting. Jumlah sebenarnya bergantung pada kompleksitas tugas, kualitas contoh, kemampuan model, dan batas input.

### 4.4 Edge Cases dalam Few-Shot Prompting

**Edge case** adalah input yang tidak biasa atau berada di batas kondisi normal, tetapi tetap harus ditangani oleh sistem.

Misalnya, sistem klasifikasi pesan pelanggan.

Contoh normal:

```text
"Apakah produk tersedia?"
```

Contoh yang lebih kompleks:

```text
"Saya ingin memesan 10 kotak, tetapi
sebelumnya saya ingin memastikan harga
dan ketersediaan barang."
```

Pesan tersebut mengandung unsur inquiry dan order.

Jika sistem hanya memiliki contoh yang sangat sederhana, hasil klasifikasi mungkin tidak sesuai kebutuhan.

Kita dapat menambahkan contoh kasus campuran dan menetapkan aturan prioritas.

```text
Jika pelanggan menyatakan jumlah pembelian
yang ingin dipesan secara eksplisit,
gunakan kategori ORDER.

Jika pelanggan hanya menanyakan harga
atau ketersediaan, gunakan INQUIRY.
```

### 4.5 Contoh Few-Shot untuk Ekstraksi Data

Tujuan: mengubah pesan pelanggan menjadi struktur data.

Prompt:

```text
Ekstrak informasi pesanan pelanggan
ke dalam JSON.

CONTOH 1

Input:
"Saya pesan 10 kg cocoa nibs."

Output:
{
  "product": "cocoa nibs",
  "quantity": 10,
  "unit": "kg"
}

CONTOH 2

Input:
"Tolong siapkan 5 kotak dark chocolate."

Output:
{
  "product": "dark chocolate",
  "quantity": 5,
  "unit": "box"
}

SEKARANG PROSES INPUT BERIKUT:

"Saya membutuhkan 20 kg cocoa powder."

Output:
```

Output yang diharapkan:

```json
{
  "product": "cocoa powder",
  "quantity": 20,
  "unit": "kg"
}
```

Untuk penggunaan dalam aplikasi produksi, hasil JSON tetap harus divalidasi oleh program. Jangan menganggap output model selalu valid hanya karena contoh diberikan.

### 4.6 Zero-Shot vs One-Shot vs Few-Shot

| Teknik | Jumlah contoh | Kapan digunakan |
|---|---:|---|
| Zero-shot | 0 | Tugas sederhana dengan instruksi jelas |
| One-shot | 1 | Membutuhkan satu referensi pola |
| Few-shot | Beberapa | Membutuhkan konsistensi pola atau penanganan variasi |

**Practical Takeaway:** Mulailah dengan zero-shot. Jika output tidak konsisten, tambahkan satu contoh. Jika tugas memiliki banyak variasi, gunakan beberapa contoh yang mewakili kasus normal dan edge case.

## 5. System, Contextual, and Role Prompting

Google whitepaper membedakan tiga teknik yang memiliki tujuan utama berbeda, meskipun penggunaannya dapat saling tumpang tindih.

### 5.1 System Prompting

System prompting memberikan instruksi yang mengatur tujuan, perilaku, atau aturan umum model dalam suatu interaksi.

Contoh konseptual:

```text
Kamu adalah asisten klasifikasi pesan pelanggan.

Aturan:
- Klasifikasikan pesan ke kategori yang tersedia.
- Gunakan label dalam huruf kapital.
- Jangan memberikan penjelasan tambahan.
- Jika kategori tidak dapat ditentukan,
  gunakan OTHER.
```

Instruksi tersebut menetapkan bagaimana model harus menjalankan tugas klasifikasi.

System prompt dapat digunakan untuk:

- Menentukan tujuan umum.
- Mengatur perilaku respons.
- Menetapkan aturan.
- Menentukan format output.
- Membatasi ruang lingkup pekerjaan.

**Technical Note:** Dalam aplikasi AI, system instruction dapat ditempatkan pada kanal atau parameter khusus yang disediakan provider. Pada chatbot konsumen, pengguna belum tentu memiliki akses untuk mengatur system prompt secara langsung. Menuliskan kalimat "bertindaklah sebagai..." pada pesan biasa tidak selalu setara dengan mengubah system-level instruction.

### 5.2 Contextual Prompting

Contextual prompting memberikan informasi latar belakang yang spesifik terhadap tugas saat ini.

Contoh:

```text
CONTEXT:

Nusa Business Supply menjual produk kakao
kepada pelanggan B2B.

Pelanggan utama:
- Bakery
- Cafe
- Chocolate manufacturer
- Retailer

Harga produk dapat berubah berdasarkan
jumlah pembelian dan kesepakatan pelanggan.

TASK:

Buat draft jawaban untuk pertanyaan pelanggan
yang menanyakan harga cocoa nibs.
```

Konteks membuat model lebih memahami situasi yang sedang dihadapi.

Konteks biasanya dapat berubah sesuai kebutuhan setiap tugas.

Contoh:

- Untuk pelanggan retail, gunakan informasi harga retail.
- Untuk pelanggan grosir, gunakan kebijakan harga grosir.
- Untuk pelanggan ekspor, gunakan konteks transaksi internasional.

### 5.3 Role Prompting

Role prompting memberikan perspektif atau karakter tertentu kepada model.

Contoh:

```text
Bertindak sebagai sales consultant
untuk perusahaan distribusi B2B.

Buat draft jawaban yang profesional,
informatif, dan berorientasi pada kebutuhan pelanggan.
```

Contoh role lainnya:

| Role | Tujuan |
|---|---|
| Business Analyst | Analisis bisnis |
| Marketing Strategist | Strategi pemasaran |
| Technical Writer | Dokumentasi teknis |
| Python Code Reviewer | Review kode |
| Customer Support Agent | Respons pelanggan |
| Data Analyst | Analisis data |

Role dapat membantu menentukan gaya komunikasi, fokus analisis, dan perspektif output.

### 5.4 Menggabungkan Ketiganya

Ketiga pendekatan tersebut dapat digunakan bersama.

```text
SYSTEM INSTRUCTION:

Kamu adalah asisten customer support
untuk Nusa Business Supply.

Selalu gunakan bahasa Indonesia profesional.
Jangan membuat janji mengenai stok atau harga
tanpa data yang tersedia.

ROLE:

Berperan sebagai customer support B2B
yang ramah dan solutif.

CONTEXT:

Nusa Business Supply menjual produk kakao
untuk pelanggan bisnis.

Harga dan ketersediaan produk harus diperiksa
melalui katalog terbaru.

TASK:

Buat draft jawaban untuk pertanyaan pelanggan.

INPUT:

"Apakah cocoa nibs tersedia untuk pembelian
50 kg dan berapa harganya?"

OUTPUT:

- Draft jawaban
- Informasi yang perlu diverifikasi
- Data yang belum tersedia
```

Perhatikan bahwa role, context, dan system instruction memiliki fungsi berbeda:

- System: aturan umum dan tujuan.
- Context: informasi spesifik.
- Role: perspektif dan gaya respons.

**COMMON MISTAKE**

Menganggap penambahan role otomatis meningkatkan kemampuan model.

Memberikan role "senior cybersecurity expert" tidak membuat model memiliki akses ke sistem target, bukti teknis, atau pengalaman audit nyata. Role hanya salah satu instrumen untuk mengarahkan respons.

## 6. Instructions, Constraints, and Clarity

Prompt yang efektif harus menjelaskan apa yang perlu dilakukan model.

Google whitepaper menekankan pentingnya kesederhanaan, kejelasan, spesifikasi output, serta penggunaan instruksi positif ketika memungkinkan.

### 6.1 Prefer Clear Instructions

Bandingkan dua prompt berikut.

**Kurang efektif:**

```text
Buat artikel tentang video game.
Jangan terlalu panjang dan jangan terlalu
membosankan. Jangan membahas hal yang
tidak penting.
```

Masalah:
- Tidak ada topik spesifik.
- Tidak ada target pembaca.
- Tidak ada definisi panjang.
- Tidak jelas apa yang dianggap penting.

**Lebih efektif:**

```text
Buat artikel sepanjang 3 paragraf tentang
sejarah konsol video game generasi keenam.

Target pembaca:
Penggemar video game umum.

Bahas:
- Periode peluncuran.
- Produsen utama.
- Inovasi teknologi.
- Pengaruh terhadap industri game.

Gunakan bahasa informatif dan mudah dipahami.
```

Prompt kedua menyebutkan hasil yang diinginkan.

### 6.2 Instructions vs Constraints

**Instruction** adalah arahan tentang apa yang harus dilakukan.

**Constraint** adalah batasan mengenai hal yang tidak boleh dilakukan atau batas yang harus dipatuhi.

Contoh:

| Instruction | Constraint |
|---|---|
| Buat ringkasan laporan | Maksimal 200 kata |
| Gunakan bahasa Indonesia | Jangan menggunakan bahasa Inggris |
| Sajikan tabel perbandingan | Jangan menambahkan data yang tidak tersedia |
| Identifikasi risiko | Jangan menyimpulkan penyebab tanpa bukti |

Keduanya penting, tetapi jangan membuat prompt hanya berisi daftar larangan.

Bandingkan:

```text
Jangan membuat jawaban terlalu panjang.
Jangan menggunakan bahasa yang sulit.
Jangan membuat tabel yang rumit.
```

Dengan:

```text
Buat ringkasan maksimal 150 kata.
Gunakan bahasa Indonesia sederhana.
Sajikan maksimal 5 poin utama.
```

Instruksi kedua memberikan gambaran konkret mengenai output yang diharapkan.

### 6.3 Specificity of Output

Instruksi yang terlalu umum dapat menghasilkan jawaban yang generik.

Contoh:

```text
Buat laporan penjualan.
```

Versi lebih spesifik:

```text
Buat laporan penjualan bulanan untuk manajemen.

Sertakan:
1. Total transaksi.
2. Total pendapatan.
3. Rata-rata nilai transaksi.
4. Produk dengan penjualan tertinggi.
5. Perbandingan dengan bulan sebelumnya.

Gunakan tabel untuk angka dan
ringkasan eksekutif maksimal 150 kata.
```

Jika data bulan sebelumnya tidak tersedia, model harus menyebutkan bahwa perbandingan belum dapat dilakukan, bukan mengarang angkanya.

## 7. Prompt Development: From First Draft to Better Output

Prompt engineering sebaiknya dilakukan melalui eksperimen yang terstruktur.

Berikut pendekatan praktis yang dapat digunakan.

### Step 1 — Define the Goal

Tentukan hasil yang ingin dicapai.

Contoh:

```text
Mengubah pesan pelanggan menjadi
data inquiry yang terstruktur.
```

### Step 2 — Define the Input

Identifikasi jenis informasi yang akan diberikan.

Contoh:

```text
Input:
Pesan pelanggan dalam bahasa Indonesia
yang dikirim melalui WhatsApp.
```

### Step 3 — Define the Expected Output

Tentukan bentuk hasil.

Contoh:

```text
Output:
- Customer name
- Product
- Quantity
- Inquiry type
- Follow-up requirement
```

### Step 4 — Write the Initial Prompt

Mulailah dengan zero-shot.

```text
Ekstrak informasi penting dari pesan
pelanggan berikut.

Pesan:
[customer_message]

Tampilkan nama pelanggan, produk,
jumlah, dan jenis pertanyaan.
```

### Step 5 — Test the Prompt

Uji menggunakan beberapa input berbeda.

```text
"Saya ingin membeli 10 kg cocoa nibs."

"Apakah dark chocolate tersedia?"

"Saya ingin membeli 5 kotak, tetapi
minta informasi harga terlebih dahulu."
```

### Step 6 — Analyze the Output

Periksa:

- Apakah semua informasi berhasil diekstrak?
- Apakah kategori sudah benar?
- Apakah model membuat asumsi?
- Apakah format konsisten?
- Apakah ada kasus yang gagal?

### Step 7 — Improve the Prompt

Jika hasil tidak konsisten, tambahkan definisi kategori, contoh, atau instruksi khusus.

### Step 8 — Document the Result

Simpan versi prompt, model yang digunakan, input pengujian, dan hasilnya.

Jangan hanya menyimpan prompt yang terakhir. Riwayat eksperimen membantu mengetahui perubahan apa yang benar-benar meningkatkan kualitas.

## 8. Practical Case Study — Customer Inquiry Classifier

Sekarang kita akan mengembangkan satu prompt dari awal hingga versi yang lebih matang.

### Problem

Nusa Business Supply menerima banyak pesan pelanggan melalui WhatsApp.

Staf harus membaca setiap pesan dan menentukan jenis permintaan.

Tujuannya adalah membuat AI membantu mengklasifikasikan pesan sebelum diproses oleh staf.

### Version 1 — Initial Prompt

```text
Klasifikasikan pesan pelanggan.

Pesan:
"Saya ingin membeli cocoa nibs 20 kg."
```

Masalah:

- Tidak ada definisi kategori.
- Tidak ada format output.
- Tidak ada aturan untuk pesan ambigu.
- Tidak ada contoh.

### Version 2 — Add Task Definition

```text
Klasifikasikan pesan pelanggan menjadi:

- INQUIRY
- ORDER
- COMPLAINT
- OTHER

Pesan:
"Saya ingin membeli cocoa nibs 20 kg."

Keluaran hanya berupa satu kategori.
```

Perbaikan:

Model sudah mengetahui pilihan kategori dan bentuk output.

Namun, definisi setiap kategori belum dijelaskan.

### Version 3 — Add Context and Definitions

```text
Kamu adalah asisten klasifikasi pesan
pelanggan Nusa Business Supply.

Kategori:

INQUIRY:
Pelanggan menanyakan produk, harga,
ketersediaan, atau informasi layanan.

ORDER:
Pelanggan menyatakan keinginan melakukan
pemesanan produk.

COMPLAINT:
Pelanggan menyampaikan keluhan mengenai
produk atau layanan.

OTHER:
Pesan tidak termasuk kategori di atas.

Klasifikasikan pesan berikut:

"Saya ingin membeli cocoa nibs 20 kg."

Keluaran:
Satu kategori saja.
```

Perbaikan:

Definisi kategori lebih jelas.

### Version 4 — Add Few-Shot Examples and Edge Cases

```text
Kamu adalah asisten klasifikasi pesan
pelanggan Nusa Business Supply.

TUGAS:
Klasifikasikan setiap pesan ke salah satu kategori:

- INQUIRY
- ORDER
- COMPLAINT
- OTHER

DEFINISI:

INQUIRY:
Pertanyaan mengenai produk, harga,
stok, atau layanan.

ORDER:
Pernyataan jelas bahwa pelanggan ingin
melakukan pemesanan.

COMPLAINT:
Keluhan mengenai produk atau layanan.

OTHER:
Pesan yang tidak termasuk kategori di atas.

CONTOH 1

Pesan:
"Apakah cocoa nibs tersedia?"

Kategori:
INQUIRY

CONTOH 2

Pesan:
"Saya ingin memesan 20 kg cocoa nibs."

Kategori:
ORDER

CONTOH 3

Pesan:
"Produk yang saya terima rusak."

Kategori:
COMPLAINT

CONTOH 4

Pesan:
"Berapa harga dark chocolate 70%?"

Kategori:
INQUIRY

ATURAN:

Jika pelanggan hanya menanyakan harga
atau stok, gunakan INQUIRY.

Jika pelanggan menyatakan pemesanan
secara jelas, gunakan ORDER.

INPUT:
"Saya ingin membeli cocoa nibs 20 kg."

OUTPUT:
Satu kategori saja.
```

Versi ini memberikan lebih banyak informasi mengenai pola yang diharapkan.

### Version Evaluation

| Aspek | V1 | V2 | V3 | V4 |
|---|---|---|---|---|
| Definisi tugas | Minim | Ada | Jelas | Jelas |
| Definisi kategori | Tidak ada | Nama kategori | Ada | Ada |
| Context | Tidak ada | Tidak ada | Ada | Ada |
| Examples | Tidak ada | Tidak ada | Tidak ada | Ada |
| Edge case | Tidak ada | Tidak ada | Terbatas | Lebih terarah |

Versi 4 merupakan kandidat yang lebih matang, tetapi belum tentu paling optimal.

Untuk membuktikan peningkatan kualitas, uji semua versi menggunakan kumpulan pesan yang sama dan bandingkan hasilnya dengan label yang sudah ditentukan manusia.

**Important:** Prompt yang lebih panjang tidak otomatis menghasilkan performa lebih tinggi. Tambahan instruksi harus memiliki fungsi yang jelas dan tidak saling bertentangan.

## 9. Best Practices from the Google Whitepaper

Bagian ini merangkum praktik yang ditekankan dalam whitepaper Google.

### 9.1 Provide Examples

Berikan contoh jika model perlu mengikuti pola tertentu.

Contoh sangat membantu untuk:

- Klasifikasi.
- Ekstraksi data.
- Format output.
- Gaya penulisan.
- Transformasi data.

Pastikan contoh relevan dan berkualitas.

Kesalahan dalam contoh dapat mengarahkan model pada pola yang salah.

### 9.2 Design with Simplicity

Prompt sebaiknya:

- Ringkas.
- Jelas.
- Mudah dipahami.
- Tidak memuat informasi yang tidak relevan.

Jika instruksi sudah membingungkan bagi pembuatnya, kemungkinan model juga akan kesulitan menafsirkannya.

### 9.3 Be Specific About the Output

Jelaskan secara konkret:

- Panjang respons.
- Format.
- Struktur.
- Bahasa.
- Tingkat detail.
- Target pembaca.

### 9.4 Prefer Instructions Over Excessive Constraints

Utamakan penjelasan tentang apa yang harus dilakukan.

Gunakan constraints ketika memang dibutuhkan untuk keselamatan, akurasi, batasan format, atau aturan tertentu.

### 9.5 Control Output Length

Kamu dapat menentukan panjang respons melalui instruksi prompt atau konfigurasi model jika tersedia.

Contoh:

```text
Jelaskan konsep inventory management
dalam 5 poin utama.
Setiap poin maksimal 2 kalimat.
```

### 9.6 Use Variables in Prompts

Gunakan variabel untuk membuat prompt dapat digunakan kembali.

Contoh:

```text
VARIABLES:

{product_name} = "Cocoa Nibs"
{target_customer} = "Chocolate Manufacturer"
{language} = "Indonesian"

PROMPT:

Buat deskripsi produk {product_name}
untuk target pelanggan {target_customer}.

Gunakan bahasa {language}.
```

Variabel berguna ketika prompt akan diintegrasikan ke dalam aplikasi atau workflow.

### 9.7 Experiment with Input Formats and Writing Styles

Tugas yang sama dapat ditulis dalam beberapa bentuk:

**Question:**

```text
Apa faktor yang memengaruhi penjualan
produk cokelat premium?
```

**Statement:**

```text
Faktor yang memengaruhi penjualan
produk cokelat premium perlu dianalisis.
```

**Instruction:**

```text
Analisis lima faktor yang dapat memengaruhi
penjualan produk cokelat premium.
```

Model dapat menghasilkan respons berbeda berdasarkan cara instruksi disampaikan.

### 9.8 Mix Up Classes in Few-Shot Classification

Untuk tugas klasifikasi, jangan selalu mengurutkan contoh berdasarkan satu pola kelas yang sama.

Misalnya, jangan selalu memberikan contoh:

```text
INQUIRY
INQUIRY
INQUIRY
ORDER
ORDER
ORDER
```

Gunakan contoh yang bervariasi:

```text
INQUIRY
COMPLAINT
ORDER
INQUIRY
OTHER
COMPLAINT
```

Tujuannya membantu mengurangi kecenderungan model mengikuti urutan contoh daripada mengenali karakteristik input.

## 10. Hands-on Experiments

Lakukan eksperimen berikut menggunakan chatbot AI yang tersedia.

### Experiment 1 — Zero-Shot vs Few-Shot

**Objective:** Membandingkan output tanpa contoh dan dengan contoh.

Gunakan tugas klasifikasi berikut.

Prompt zero-shot:

```text
Klasifikasikan pesan pelanggan menjadi:
INQUIRY, ORDER, atau COMPLAINT.

Pesan:
"Saya ingin mengetahui harga cocoa nibs
untuk pembelian 50 kg."

Kategori:
```

Kemudian gunakan prompt few-shot:

```text
Klasifikasikan pesan pelanggan menjadi:
INQUIRY, ORDER, atau COMPLAINT.

Contoh:

Pesan:
"Apakah dark chocolate tersedia?"

Kategori:
INQUIRY

Pesan:
"Saya ingin memesan 20 kg cocoa nibs."

Kategori:
ORDER

Pesan:
"Produk yang dikirim rusak."

Kategori:
COMPLAINT

Sekarang klasifikasikan:

Pesan:
"Saya ingin mengetahui harga cocoa nibs
untuk pembelian 50 kg."

Kategori:
```

Catat:

- Apakah hasilnya sama?
- Apakah format lebih konsisten?
- Apakah model memahami perbedaan inquiry dan order?
- Apakah contoh yang diberikan benar-benar relevan?

### Experiment 2 — Role and Context

**Objective:** Mengamati pengaruh role dan context terhadap respons.

Prompt A:

```text
Buat rekomendasi strategi penjualan
untuk produk cokelat.
```

Prompt B:

```text
Bertindak sebagai sales consultant.

Context:
Perusahaan menjual cokelat premium
kepada pelanggan B2B seperti bakery,
cafe, dan chocolate manufacturer.

Task:
Buat strategi penjualan selama 30 hari.

Fokus:
- Akuisisi pelanggan.
- Penawaran produk.
- Follow-up prospek.
- Retensi pelanggan.
```

Bandingkan:

- Perspektif jawaban.
- Relevansi rekomendasi.
- Tingkat spesifikasi.
- Kesesuaian dengan target pelanggan.

### Experiment 3 — Instruction vs Constraint

**Objective:** Memahami bagaimana instruksi positif membantu memperjelas output.

Prompt A:

```text
Buat laporan penjualan.
Jangan terlalu panjang.
Jangan menggunakan istilah sulit.
Jangan membuat penjelasan yang tidak penting.
```

Prompt B:

```text
Buat ringkasan laporan penjualan
dalam maksimal 150 kata.

Gunakan:
- Bahasa Indonesia sederhana.
- Lima poin utama.
- Angka penting dari data.
- Satu rekomendasi tindak lanjut.
```

Bandingkan hasil dan tentukan prompt mana yang lebih mudah dievaluasi.

### Experiment 4 — Prompt Iteration

**Objective:** Melatih proses pengembangan prompt.

Pilih satu pekerjaan nyata, misalnya:

- Membuat deskripsi produk.
- Mengklasifikasikan email.
- Merangkum laporan.
- Menulis dokumentasi.
- Membuat draft quotation.

Buat tiga versi prompt:

1. Initial prompt.
2. Improved prompt.
3. Final candidate prompt.

Uji menggunakan input yang sama.

Simpan hasil dan catat perubahan yang meningkatkan kualitas.

## 11. Common Mistakes in Prompt Engineering

| Kesalahan | Dampak | Perbaikan |
|---|---|---|
| Instruksi terlalu umum | Output generik | Perjelas tujuan dan ruang lingkup |
| Tidak memberikan konteks | Respons tidak relevan | Tambahkan latar belakang yang dibutuhkan |
| Contoh tidak konsisten | Model meniru pola yang salah | Periksa kualitas contoh |
| Terlalu banyak larangan | Instruksi membingungkan | Jelaskan hasil yang diinginkan |
| Output tidak didefinisikan | Format tidak konsisten | Tentukan struktur output |
| Role terlalu umum | Perspektif tidak jelas | Tentukan fokus pekerjaan |
| Prompt terlalu panjang | Informasi penting tenggelam | Hapus konteks yang tidak relevan |
| Tidak menguji variasi input | Prompt gagal pada kasus tertentu | Uji normal dan edge cases |
| Menganggap output benar | Kesalahan tidak terdeteksi | Lakukan verifikasi |

## 12. Knowledge Check

Jawab pertanyaan berikut sebelum membaca answer key.

**Pertanyaan 1**

Apa yang dimaksud dengan prompt engineering?

**Pertanyaan 2**

Sebutkan lima komponen utama dalam kerangka prompt yang dibahas pada modul ini.

**Pertanyaan 3**

Apa perbedaan zero-shot dan few-shot prompting?

**Pertanyaan 4**

Mengapa contoh dalam few-shot prompting harus relevan dan berkualitas?

**Pertanyaan 5**

Apa perbedaan system prompting, contextual prompting, dan role prompting?

**Pertanyaan 6**

Mengapa role prompting tidak otomatis membuat model menjadi ahli pada bidang tertentu?

**Pertanyaan 7**

Apa perbedaan instruction dan constraint?

**Pertanyaan 8**

Mengapa prompt perlu diuji menggunakan edge cases?

**Pertanyaan 9**

Apa manfaat menggunakan variabel dalam prompt?

**Pertanyaan 10**

Mengapa prompt yang panjang belum tentu lebih baik?

### Answer Key

1. Proses merancang, menguji, dan menyempurnakan instruksi untuk menghasilkan output AI yang sesuai tujuan.
2. Role, context, task/instruction, input, dan output format.
3. Zero-shot tidak memberikan contoh; few-shot memberikan beberapa contoh sebagai referensi pola.
4. Karena model menggunakan contoh sebagai pola untuk menyelesaikan tugas. Contoh buruk dapat menghasilkan pola output yang keliru.
5. System mengatur tujuan dan aturan umum; contextual memberikan informasi spesifik; role menentukan perspektif atau gaya respons.
6. Role hanya mengarahkan respons, bukan memberikan pengalaman, data, atau kemampuan profesional yang tidak dimiliki model.
7. Instruction menjelaskan apa yang harus dilakukan; constraint menentukan batasan.
8. Untuk memastikan prompt tetap berfungsi pada input yang tidak biasa atau kompleks.
9. Variabel membuat prompt dapat digunakan kembali dengan input yang berbeda.
10. Karena informasi tambahan yang tidak relevan dapat membuat instruksi kurang jelas dan tidak selalu meningkatkan kualitas.

## 13. Mini Project — Build a Reusable Prompt Template

**Objective:** Membuat prompt template yang dapat digunakan berulang kali untuk pekerjaan nyata.

Pilih satu kasus:

- Customer inquiry classifier.
- Product description generator.
- Sales report summarizer.
- Email categorizer.
- Technical documentation assistant.
- Code review assistant.

### Project Requirements

Template harus memiliki:

1. Tujuan yang jelas.
2. Task atau instruction.
3. Context yang relevan.
4. Input yang dapat diganti.
5. Output format.
6. Minimal satu constraint penting.
7. Minimal dua contoh jika menggunakan few-shot.
8. Minimal tiga input pengujian.

### Example — Product Description Generator

```text
ROLE:

Bertindak sebagai product copywriter
untuk bisnis B2B.

CONTEXT:

Perusahaan menjual produk kakao
untuk kebutuhan industri makanan
dan minuman.

TASK:

Buat deskripsi produk berdasarkan
informasi yang diberikan.

PRODUCT DATA:

Nama produk:
{product_name}

Jenis:
{product_type}

Berat:
{product_weight}

Karakteristik:
{product_characteristics}

Target pelanggan:
{target_customer}

OUTPUT:

1. Product Title
2. Short Description
3. Product Highlights
4. Target Application

INSTRUCTIONS:

- Gunakan bahasa Indonesia profesional.
- Fokus pada informasi yang diberikan.
- Gunakan kalimat yang mudah dipahami.

CONSTRAINTS:

- Jangan membuat klaim kesehatan.
- Jangan mengarang sertifikasi.
- Jangan menambahkan spesifikasi yang tidak tersedia.
- Tandai informasi yang belum diberikan.
```

### Project Evaluation

| Kriteria | Indikator keberhasilan |
|---|---|
| Clarity | Tujuan mudah dipahami |
| Context | Informasi relevan tersedia |
| Specificity | Tugas dijelaskan secara konkret |
| Output | Format hasil jelas |
| Reusability | Dapat digunakan dengan input berbeda |
| Reliability | Tidak mudah menghasilkan klaim tanpa dasar |
| Testing | Sudah diuji dengan beberapa input |

Simpan template dan hasil pengujiannya. Template ini akan menjadi bahan awal untuk modul tentang prompt design dan context engineering.

---

## Module 02 — Final Reflection

Prompt engineering adalah keterampilan merancang komunikasi antara pengguna dan model AI.

Kualitas prompt tidak ditentukan oleh seberapa banyak kata yang digunakan, tetapi oleh seberapa jelas tujuan, relevansi konteks, ketepatan instruksi, dan kesesuaian format output.

Ingat tiga prinsip:

1. Mulai dari instruksi sederhana.
2. Tambahkan contoh dan konteks jika memang dibutuhkan.
3. Uji dan evaluasi hasil sebelum menggunakan prompt dalam pekerjaan nyata.

Pada modul berikutnya kita akan bergerak dari prompt individual menuju desain prompt yang lebih terstruktur dan dapat digunakan kembali.

**Next Module:** Module 03 — Advanced Prompt Design & Context Engineering

---

## References & Editorial Notes

**WHITEPAPER CORE**

Materi utama modul ini mengacu pada bagian *Prompting Techniques* dan *Best Practices* dari:

Lee Boonstra, Google. *Prompt Engineering*. February 2025.

Topik sumber yang digunakan:

- General prompting / zero-shot.
- One-shot and few-shot prompting.
- System, contextual, and role prompting.
- Providing examples.
- Designing with simplicity.
- Specificity of output.
- Instructions over constraints.
- Controlling output length.
- Using variables.
- Experimenting with input formats and writing styles.
- Mixing classes in few-shot classification.

**MODERN PRACTICE**

Kerangka lima komponen prompt, tahapan pengembangan prompt, evaluasi versi prompt, dan studi kasus Nusa Business Supply merupakan pengembangan praktis untuk kebutuhan bisnis dan teknis.

Materi ini menggunakan konsep whitepaper sebagai fondasi, bukan menyalin seluruh contoh atau menganggap semua platform memiliki mekanisme prompt yang identik.

**Source:** Lee Boonstra, Google. *Prompt Engineering*. February 2025.