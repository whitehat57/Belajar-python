 
# Module 01 — AI Fundamentals & LLM Ecosystem

**Practical AI & Prompt Engineering**  
*A Self-Learning Handbook for Business & Technical Productivity*

---

## Learning Objectives

Setelah menyelesaikan modul ini, kamu diharapkan mampu:

1. Menjelaskan perbedaan Artificial Intelligence, Generative AI, dan Large Language Model (LLM).
2. Memahami secara konseptual bagaimana LLM menghasilkan teks.
3. Menjelaskan fungsi token, tokenization, dan context window.
4. Membedakan proses training dan inference.
5. Memahami mengapa AI dapat menghasilkan informasi yang salah atau tidak terverifikasi.
6. Membedakan model AI, chatbot, API, dan aplikasi berbasis AI.
7. Mengidentifikasi komponen utama dalam ekosistem AI modern.
8. Menentukan kapan AI layak digunakan dan kapan hasilnya harus diverifikasi secara manual.

## 1. Introduction: Memahami AI Sebelum Menggunakannya

AI sering terlihat seperti teknologi yang mampu memahami pertanyaan, menjawab masalah, menulis dokumen, membuat kode, menganalisis data, bahkan membantu mengambil keputusan.

Namun, penggunaan AI yang efektif membutuhkan pemahaman lebih dari sekadar mengetahui cara membuka chatbot dan menuliskan pertanyaan.

Bayangkan sebuah perusahaan distribusi bernama **Nusa Business Supply**. Perusahaan ini memiliki aktivitas operasional seperti:

- Menerima pertanyaan pelanggan.
- Mengelola katalog produk dan harga.
- Membuat quotation atau penawaran harga.
- Mengelola data penjualan.
- Menganalisis transaksi.
- Menyusun laporan operasional.
- Membuat SOP dan dokumentasi internal.

Perusahaan tersebut ingin menggunakan AI untuk mengurangi pekerjaan administratif dan mempercepat proses bisnis.

Pertanyaannya bukan sekadar:

> Prompt apa yang harus digunakan agar AI bisa membantu perusahaan?

Pertanyaan yang lebih mendasar adalah:

- Apa sebenarnya teknologi yang sedang digunakan?
- Informasi apa yang diketahui model?
- Dari mana jawaban AI berasal?
- Apakah AI benar-benar mengakses data perusahaan?
- Mengapa jawaban AI terkadang terdengar meyakinkan tetapi ternyata salah?
- Bagaimana AI dapat terhubung dengan aplikasi dan sumber data eksternal?

Kita akan menjawab pertanyaan-pertanyaan tersebut secara bertahap.

## 2. Understanding the AI Terminology

Istilah AI sering digunakan secara bergantian, padahal beberapa istilah memiliki arti dan cakupan yang berbeda.

### 2.1 Artificial Intelligence (AI)

**Artificial Intelligence** adalah bidang ilmu komputer yang berfokus pada pengembangan sistem yang dapat melakukan tugas-tugas yang biasanya membutuhkan kemampuan tertentu dari manusia.

Contohnya:

- Mengenali objek dalam gambar.
- Memahami dan memproses bahasa.
- Mengidentifikasi pola dalam data.
- Membuat prediksi.
- Merencanakan tindakan.
- Membantu menyelesaikan masalah.

AI bukan satu teknologi tunggal. Di dalamnya terdapat berbagai pendekatan, metode, dan jenis sistem.

Contoh penerapan AI:

| Bidang | Contoh penerapan |
|---|---|
| Business | Prediksi permintaan produk |
| Healthcare | Analisis citra medis |
| Cybersecurity | Deteksi aktivitas jaringan abnormal |
| Finance | Deteksi transaksi mencurigakan |
| Retail | Rekomendasi produk |
| Manufacturing | Predictive maintenance |

### 2.2 Generative AI

**Generative AI** adalah kategori sistem AI yang dirancang untuk menghasilkan konten baru berdasarkan pola yang dipelajari dari data.

Konten yang dapat dihasilkan antara lain:

- Teks dan dokumen.
- Gambar dan ilustrasi.
- Audio dan musik.
- Video.
- Kode program.
- Data terstruktur.

Contohnya, ketika kamu meminta AI membuat deskripsi produk, sistem akan menghasilkan teks baru berdasarkan instruksi dan konteks yang diberikan.

Ketika kamu meminta AI membuat ilustrasi, sistem generatif gambar akan menghasilkan representasi visual.

Perlu dipahami bahwa tidak semua AI adalah Generative AI. Sistem yang hanya mengklasifikasikan email sebagai spam atau bukan spam merupakan contoh AI, tetapi tidak harus menghasilkan konten baru.

### 2.3 Large Language Model (LLM)

**Large Language Model** adalah model AI yang dilatih menggunakan kumpulan data bahasa dalam skala besar untuk memproses dan menghasilkan bahasa.

LLM menjadi fondasi bagi banyak aplikasi AI berbasis percakapan dan teks.

Contoh keluarga model:

- GPT dari OpenAI.
- Gemini dari Google.
- Claude dari Anthropic.
- Llama dari Meta.
- Gemma dari Google.

LLM dapat digunakan untuk berbagai pekerjaan:

- Menjawab pertanyaan.
- Merangkum dokumen.
- Mengklasifikasikan informasi.
- Mengekstrak data.
- Menerjemahkan bahasa.
- Membuat dan menjelaskan kode.
- Membantu menganalisis permasalahan.

**Hubungan antara ketiganya:**

```text
Artificial Intelligence (AI)
│
├── Machine Learning
│   ├── Classification
│   ├── Prediction
│   └── Pattern Recognition
│
└── Generative AI
    ├── Text Generation
    │   └── Large Language Models
    ├── Image Generation
    ├── Audio Generation
    └── Video Generation
```

Diagram tersebut merupakan gambaran konseptual, bukan taksonomi lengkap. Bidang AI memiliki banyak pendekatan yang saling beririsan.

**Practical Takeaway:** Ketika seseorang menyebut AI, jangan langsung mengasumsikan bahwa yang dimaksud adalah chatbot. Chatbot hanyalah salah satu bentuk aplikasi yang dapat menggunakan model AI.

## 3. How Does an LLM Work?

### 3.1 LLM sebagai Prediction Engine

**WHITEPAPER CORE**

Google menjelaskan LLM sebagai *prediction engine*: model menerima rangkaian token sebagai input, kemudian memprediksi token berikutnya berdasarkan pola yang dipelajari selama proses training.

Proses tersebut dilakukan berulang kali. Token yang baru dihasilkan ditambahkan ke rangkaian sebelumnya, kemudian model memprediksi token berikutnya lagi.

Sederhananya:

```text
Input:
"Indonesia memiliki ibu kota"

        │
        ▼
LLM memproses konteks
        │
        ▼
Memprediksi token berikutnya
        │
        ▼
"Jakarta"

        │
        ▼
Konteks menjadi:
"Indonesia memiliki ibu kota Jakarta"

        │
        ▼
Memprediksi token berikutnya
        │
        ▼
"yang"

        │
        ▼
Proses berulang sampai selesai
```

Contoh di atas hanya ilustrasi. Model tidak selalu menghasilkan satu kata utuh dalam satu langkah.

### 3.2 Next-Token Prediction

Ketika menerima input, LLM menghitung kemungkinan token berikutnya berdasarkan konteks yang tersedia.

Misalnya, input:

> Matahari terbit dari arah ...

Model dapat memberikan probabilitas berbeda untuk beberapa kemungkinan token.

Ilustrasi sederhana:

| Kandidat token | Probabilitas ilustratif |
|---|---:|
| Timur | 85% |
| Barat | 5% |
| Utara | 3% |
| Selatan | 2% |
| Lainnya | 5% |

Angka tersebut hanya contoh untuk menjelaskan konsep, bukan hasil pengukuran model tertentu.

Model kemudian memilih token berdasarkan mekanisme pemilihan atau *sampling* yang digunakan.

Setelah token dipilih, proses berulang untuk menghasilkan token selanjutnya.

### 3.3 Apakah LLM Hanya Menebak Kata?

Penjelasan bahwa LLM memprediksi token berikutnya memang benar sebagai gambaran mekanisme generasi bahasa. Namun, menyimpulkan bahwa LLM hanya melakukan tebakan sederhana juga tidak tepat.

Model modern dapat mempelajari representasi kompleks dari pola bahasa, hubungan antarkonsep, struktur informasi, dan pola pemecahan masalah.

Dalam praktiknya, kemampuan tersebut dapat menghasilkan perilaku yang tampak seperti penalaran (*reasoning*).

Namun, keluaran yang tampak logis tidak otomatis membuktikan bahwa seluruh prosesnya benar. Jawaban tetap perlu dievaluasi berdasarkan fakta, konsistensi, dan hasil pengujian.

**Poin penting:** Kemampuan menghasilkan jawaban yang terlihat masuk akal tidak sama dengan jaminan bahwa jawaban tersebut benar.

### 3.4 Mengapa Prompt Berpengaruh?

Prompt merupakan input yang memengaruhi konteks berdasarkan mana model menghasilkan respons.

Bandingkan dua instruksi berikut.

**Prompt A**

```text
Buat strategi marketing untuk produk cokelat.
```

**Prompt B**

```text
Bertindaklah sebagai business marketing analyst.

Buat strategi pemasaran untuk produk cokelat
premium dari produsen lokal Indonesia.

Target pasar:
- Konsumen usia 25–40 tahun
- Menengah ke atas
- Tertarik pada produk artisan dan premium

Buat strategi untuk periode 3 bulan.
Fokus pada pemasaran digital dengan anggaran
terbatas.

Sajikan hasil dalam:
1. Analisis target pasar
2. Positioning produk
3. Strategi konten
4. Kanal pemasaran
5. KPI
6. Estimasi anggaran
```

Prompt B memberikan konteks, tujuan, batasan, dan struktur output yang lebih jelas.

Model memiliki lebih banyak informasi untuk menghasilkan jawaban yang relevan dengan kebutuhan pengguna.

Inilah dasar mengapa prompt engineering menjadi penting. Pembahasannya akan dimulai secara mendalam pada Modul 02.

## 4. Understanding Tokens and Tokenization

Sebelum memahami context window, kita perlu mengenal token.

### 4.1 What Is a Token?

**Token** adalah unit yang digunakan model untuk memproses teks.

Token tidak selalu sama dengan satu kata. Sebuah kata dapat terdiri dari satu atau beberapa token. Tanda baca, angka, spasi, dan bagian kata juga dapat direpresentasikan sebagai token, tergantung tokenizer yang digunakan.

Contoh konseptual:

```text
Input:
"Artificial Intelligence"

Kemungkinan pemecahan:
["Artificial", " Intelligence"]
```

Contoh lain:

```text
Input:
"Pemrograman"

Kemungkinan pemecahan:
["Pem", "rogram", "an"]
```

Contoh tersebut hanya ilustrasi. Pemecahan sebenarnya bergantung pada tokenizer dan model yang digunakan.

### 4.2 Tokenization

**Tokenization** adalah proses mengubah teks menjadi token agar dapat diproses oleh model.

Gambaran proses:

```text
Teks yang ditulis pengguna
          │
          ▼
      Tokenizer
          │
          ▼
   Rangkaian token
          │
          ▼
      LLM Model
          │
          ▼
   Prediksi token baru
          │
          ▼
      Detokenizer
          │
          ▼
     Teks respons
```

Mengapa token penting?

Karena banyak sistem LLM menghitung penggunaan input dan output berdasarkan token, bukan sekadar jumlah kata atau karakter.

Token memengaruhi:

- Kapasitas konteks yang dapat diproses.
- Panjang respons yang dapat dihasilkan.
- Biaya penggunaan API pada layanan yang menerapkan tarif berbasis token.
- Waktu pemrosesan.

### 4.3 Input Tokens dan Output Tokens

Dalam penggunaan LLM, token dapat dibedakan berdasarkan perannya.

| Jenis | Penjelasan |
|---|---|
| Input tokens | Token yang masuk ke model, termasuk instruksi dan konteks |
| Output tokens | Token yang dihasilkan model sebagai respons |

Contoh:

```text
User:
Jelaskan apa itu inventory management.

Input tokens:
Instruksi dan pertanyaan pengguna.

Model:
Memproses input dan menghasilkan respons.

Output tokens:
Penjelasan mengenai inventory management.
```

Dalam beberapa sistem, konteks tambahan seperti riwayat percakapan, instruksi sistem, atau informasi hasil retrieval juga dapat menjadi bagian dari input yang diproses.

### 4.4 Context Window

**Context window** adalah kapasitas konteks yang dapat diproses model dalam satu interaksi atau satu rangkaian pemrosesan.

Kapasitas ini biasanya dinyatakan dalam jumlah token.

Bayangkan context window sebagai ruang kerja sementara model.

```text
┌────────────────────────────────────┐
│           CONTEXT WINDOW           │
│                                    │
│  System Instructions               │
│  User Prompt                       │
│  Conversation History              │
│  Reference Documents               │
│  Retrieved Information              │
│                                    │
│  ────────────────────────────────  │
│  Available space for output        │
└────────────────────────────────────┘
```

Ilustrasi tersebut menyederhanakan cara sistem menggunakan konteks. Pembagian kapasitas input dan output dapat berbeda pada setiap model atau platform.

Jika konteks terlalu besar, beberapa sistem mungkin menolak input, memotong bagian tertentu, atau mengelola konteks dengan mekanisme khusus.

**Contoh kasus bisnis**

Nusa Business Supply memiliki dokumen:

- Katalog produk: 30 halaman.
- SOP penjualan: 15 halaman.
- Kebijakan retur: 10 halaman.
- Riwayat percakapan pelanggan: 100 halaman.

Pengguna meminta:

```text
Analisis seluruh dokumen ini dan buat
rekomendasi peningkatan proses penjualan.
```

Jika seluruh dokumen dimasukkan sekaligus, ukuran input dapat menjadi sangat besar.

Solusinya bukan selalu meminta model membaca semuanya sekaligus. Kita dapat memilih informasi relevan, membagi dokumen, membuat ringkasan, atau menggunakan retrieval system.

Teknik pengelolaan konteks tersebut akan dibahas lebih lanjut dalam Modul 03 dan Modul 07.

**Practical Takeaway:** Context window bukan berarti model memiliki ingatan permanen terhadap seluruh dokumen atau percakapan. Kapasitas konteks adalah batas pemrosesan, bukan jaminan memori jangka panjang.

## 5. Training vs Inference

Dua istilah penting dalam ekosistem LLM adalah *training* dan *inference*.

### 5.1 Training

**Training** adalah proses ketika model belajar dari data melalui optimisasi parameter internalnya.

Secara sederhana:

1. Model menerima data pelatihan.
2. Model memproses contoh-contoh data.
3. Model menghasilkan prediksi.
4. Hasil prediksi dibandingkan dengan target pelatihan.
5. Parameter model diperbarui melalui proses optimisasi.
6. Proses diulang dalam skala besar.

Parameter yang dipelajari sering disebut **weights** atau bobot model.

Bobot tersebut menyimpan representasi numerik yang diperoleh selama proses pelatihan.

Model tidak menyimpan setiap dokumen pelatihan seperti manusia menyimpan file dalam folder. Pengetahuan model direpresentasikan melalui parameter dan mekanisme internal lainnya.

### 5.2 Inference

**Inference** adalah proses menggunakan model yang telah dilatih untuk menghasilkan prediksi atau respons berdasarkan input baru.

Ketika kamu membuka chatbot dan bertanya:

```text
Buatkan ringkasan laporan penjualan berikut.
```

Model sedang menjalankan inference.

Gambaran perbedaannya:

```text
TRAINING
Data pelatihan
      │
      ▼
Proses optimisasi
      │
      ▼
Model Weights
      │
      ▼
Model yang telah dilatih


INFERENCE
Model yang telah dilatih
      │
      ▼
Input / Prompt
      │
      ▼
Pemrosesan model
      │
      ▼
Output / Respons
```

### 5.3 Apakah Model Selalu Memiliki Informasi Terbaru?

Tidak.

Model memiliki keterbatasan pengetahuan yang bergantung pada data pelatihan, proses pembaruan, dan konfigurasi sistem yang digunakan.

Istilah **knowledge cutoff** sering digunakan untuk menggambarkan batas waktu informasi yang tercakup dalam pengetahuan bawaan suatu model.

Namun, jangan menganggap knowledge cutoff sebagai tanggal pasti yang selalu menggambarkan seluruh data atau kemampuan model. Setiap model memiliki proses pengembangan dan pembaruan yang berbeda.

Model juga dapat memperoleh informasi tambahan melalui:

- Web search.
- Database perusahaan.
- Dokumen yang diberikan pengguna.
- API eksternal.
- Retrieval-Augmented Generation (RAG).

Informasi tambahan tersebut tidak otomatis mengubah bobot model. Dalam banyak implementasi, informasi hanya diberikan sebagai konteks ketika inference berlangsung.

**Contoh:**

Kamu bertanya:

```text
Berapa harga terbaru produk X di pasar Indonesia?
```

Model tanpa akses data terbaru mungkin menghasilkan jawaban berdasarkan pengetahuan yang telah dipelajari atau pola yang dianggap relevan.

Model dengan akses ke sumber data terkini dapat mencari informasi tambahan sebelum menjawab.

Keduanya tidak boleh diperlakukan sama.

## 6. Why AI Can Hallucinate

### 6.1 What Is Hallucination?

**Hallucination** adalah kondisi ketika AI menghasilkan informasi yang keliru, tidak didukung sumber, atau disampaikan seolah-olah benar meskipun sebenarnya tidak memiliki dasar yang memadai.

Contoh:

Pengguna bertanya:

```text
Siapa distributor resmi produk ABC di Kabupaten X?
```

AI menjawab:

```text
Distributor resminya adalah PT Contoh Makmur,
beralamat di Jalan Merdeka No. 10.
```

Padahal perusahaan dan alamat tersebut belum pernah diverifikasi.

Jawaban terlihat meyakinkan karena menggunakan nama perusahaan dan alamat yang spesifik. Namun, detail yang meyakinkan bukan bukti kebenaran.

### 6.2 Mengapa Hallucination Terjadi?

Beberapa faktor yang dapat berkontribusi:

**1. Informasi tidak tersedia**

Model tidak memiliki informasi yang cukup untuk menjawab pertanyaan tertentu.

**2. Konteks ambigu**

Prompt tidak menjelaskan maksud pengguna dengan cukup spesifik.

**3. Pola bahasa yang meyakinkan**

Model dapat menghasilkan rangkaian kata yang terlihat masuk akal, meskipun informasi faktualnya tidak tepat.

**4. Informasi yang sudah usang**

Pengetahuan bawaan model mungkin tidak mencakup perubahan terbaru.

**5. Sumber atau konteks yang salah**

Jika dokumen atau informasi yang diberikan keliru, respons yang dihasilkan juga dapat terpengaruh.

**6. Tugas membutuhkan verifikasi eksternal**

Beberapa pertanyaan membutuhkan akses ke database, sistem resmi, atau sumber aktual yang tidak tersedia dalam konteks model.

### 6.3 Cara Mengurangi Risiko Hallucination

Tidak ada prompt yang dapat menjamin AI selalu benar. Namun, kita dapat menerapkan beberapa kontrol.

| Pendekatan | Penerapan |
|---|---|
| Berikan sumber | Sertakan dokumen atau data yang menjadi dasar jawaban |
| Batasi ruang lingkup | Minta AI hanya menggunakan informasi yang tersedia |
| Minta penanda ketidakpastian | Minta AI menyebutkan informasi yang belum diketahui |
| Verifikasi fakta | Periksa klaim penting melalui sumber independen |
| Gunakan struktur | Pisahkan fakta, asumsi, dan rekomendasi |
| Gunakan tools | Hubungkan AI dengan sumber data yang relevan |
| Human review | Minta manusia memeriksa keputusan penting |

Contoh prompt yang lebih terkontrol:

```text
Analisis dokumen kebijakan retur yang saya berikan.

Aturan:
1. Gunakan hanya informasi dari dokumen.
2. Jangan membuat kebijakan baru.
3. Jika informasi tidak tersedia, tulis
   "Tidak ditemukan dalam dokumen".
4. Pisahkan fakta dari interpretasi.
5. Sertakan bagian dokumen yang menjadi dasar
   setiap kesimpulan.

Output:
- Ringkasan kebijakan
- Syarat retur
- Batas waktu
- Pengecualian
- Informasi yang belum tersedia
```

Prompt ini membantu membatasi sumber jawaban. Namun, hasilnya tetap perlu diperiksa, terutama jika akan digunakan sebagai dasar keputusan bisnis.

**COMMON MISTAKE**

Menganggap AI yang menggunakan bahasa formal, menyertakan angka, atau memberikan penjelasan panjang pasti memiliki informasi yang benar.

Kualitas penyajian dan akurasi faktual adalah dua hal yang berbeda.

## 7. Understanding the Modern AI Ecosystem

AI yang digunakan sehari-hari bukan hanya sebuah model. Ada beberapa komponen yang bekerja bersama.

### 7.1 Model

Model adalah komponen inti yang melakukan pemrosesan AI.

Contoh: GPT, Gemini, Claude, Llama, dan Gemma.

Model dapat diakses melalui berbagai antarmuka atau aplikasi.

### 7.2 Chatbot Interface

Chatbot adalah antarmuka yang memungkinkan pengguna berinteraksi dengan model melalui percakapan.

Contohnya:

- ChatGPT.
- Google Gemini.
- Claude.

Satu aplikasi chatbot dapat menyediakan akses ke model, fitur tambahan, penyimpanan percakapan, pencarian, pengelolaan file, atau integrasi tools.

**Model tidak sama dengan chatbot.**

Model adalah mesin pemrosesnya. Chatbot adalah salah satu cara pengguna berinteraksi dengannya.

### 7.3 API

**Application Programming Interface (API)** memungkinkan sebuah aplikasi berkomunikasi dengan layanan atau sistem lain.

Dalam konteks AI, API memungkinkan developer mengintegrasikan kemampuan model ke dalam aplikasi sendiri.

Contoh:

```text
Pengguna
   │
   ▼
Aplikasi Web
   │
   ▼
Backend Server
   │
   ▼
AI Provider API
   │
   ▼
LLM
   │
   ▼
Respons AI
   │
   ▼
Aplikasi Web
```

Misalnya, MitraWeb ingin membuat aplikasi yang dapat menghasilkan deskripsi produk berdasarkan data katalog.

Backend aplikasi dapat mengirimkan data produk ke AI API, menerima hasil generasi, lalu menampilkannya kepada pengguna.

Developer tidak harus membuat model bahasa sendiri untuk membangun aplikasi semacam ini.

### 7.4 AI Application

AI application adalah aplikasi yang menggunakan satu atau lebih kemampuan AI untuk menyelesaikan kebutuhan tertentu.

Contohnya:

- AI customer service.
- AI document analyzer.
- AI coding assistant.
- AI sales assistant.
- AI report generator.
- AI business copilot.

Aplikasi AI dapat terdiri dari beberapa komponen:

```text
┌───────────────────────────────┐
│        AI APPLICATION         │
│                               │
│  User Interface               │
│         │                     │
│  Application Backend          │
│         │                     │
│  Prompt / Context Management  │
│         │                     │
│  AI Model API                 │
│         │                     │
│  Database / External Tools    │
│         │                     │
│  Output Validation            │
└───────────────────────────────┘
```

Model bukan keseluruhan aplikasi. Dalam sistem produksi, backend, database, keamanan, validasi, dan kontrol akses sama pentingnya.

### 7.5 Multimodal AI

**Multimodal AI** adalah sistem yang dapat memproses atau menghasilkan lebih dari satu jenis modalitas informasi.

Modalitas yang umum meliputi:

- Text.
- Image.
- Audio.
- Video.

Contoh penggunaan:

| Input | Kemungkinan tugas |
|---|---|
| Text | Merangkum dokumen |
| Image | Membaca informasi dari foto |
| Audio | Transkripsi percakapan |
| Video | Menganalisis isi rekaman |
| Text + Image | Membandingkan deskripsi dengan foto produk |

Contoh kasus Nusa Business Supply:

Seorang staf mengunggah foto barang yang diterima dari supplier. Sistem AI membantu mengidentifikasi label produk dan mengekstrak informasi yang terlihat.

Namun, hasil ekstraksi tidak boleh langsung dianggap sebagai data stok resmi. Staf tetap perlu memeriksa nama produk, jumlah, kondisi, dan kesesuaiannya dengan dokumen pembelian.

### 7.6 Tools dan Function Calling

Model AI dapat dikombinasikan dengan tools agar aplikasi mampu melakukan tindakan atau mengambil informasi dari sistem lain.

Contohnya:

- Mencari informasi di web.
- Mengambil data produk dari database.
- Menghitung total transaksi.
- Mengirim permintaan ke API.
- Membuat draft dokumen.

**Function calling** adalah mekanisme yang memungkinkan model menghasilkan permintaan pemanggilan fungsi dengan parameter terstruktur. Aplikasi kemudian memutuskan apakah fungsi tersebut boleh dijalankan dan bagaimana hasilnya dikembalikan ke model.

Contoh alur:

```text
Pengguna:
"Berapa total penjualan hari ini?"

        │
        ▼
LLM memahami permintaan
        │
        ▼
Meminta pemanggilan fungsi:
get_daily_sales()
        │
        ▼
Backend memeriksa izin
        │
        ▼
Database mengambil data
        │
        ▼
Hasil dikembalikan ke LLM
        │
        ▼
LLM menyusun jawaban
        │
        ▼
Pengguna menerima laporan
```

Penting: model tidak otomatis memiliki akses ke database. Akses terjadi karena aplikasi menyediakan fungsi, koneksi, dan izin yang sesuai.

Pembahasan tool use, function calling, dan AI agents akan dilanjutkan pada Modul 07.

### 7.7 Retrieval-Augmented Generation (RAG)

**Retrieval-Augmented Generation (RAG)** adalah pendekatan yang menggabungkan model generatif dengan proses pencarian informasi dari sumber eksternal.

Secara sederhana:

1. Pengguna mengajukan pertanyaan.
2. Sistem mencari informasi yang relevan dari dokumen atau database.
3. Informasi yang ditemukan dimasukkan sebagai konteks.
4. Model menyusun jawaban berdasarkan konteks tersebut.

Contoh:

Nusa Business Supply memiliki ratusan dokumen SOP dan katalog produk. Daripada memasukkan semua dokumen ke dalam setiap prompt, sistem dapat mencari bagian yang relevan terlebih dahulu.

```text
Pertanyaan Pengguna
        │
        ▼
Pencarian Informasi
        │
        ▼
Dokumen Relevan
        │
        ▼
Konteks untuk LLM
        │
        ▼
Generasi Jawaban
        │
        ▼
Jawaban + Referensi
```

RAG dapat membantu menyediakan informasi yang lebih relevan dan aktual, tetapi tidak menjamin jawaban selalu benar. Kualitas retrieval, dokumen sumber, dan proses verifikasi tetap menentukan.

**Catatan:** RAG bukan proses melatih ulang model. Informasi eksternal biasanya diambil dan diberikan sebagai konteks ketika model digunakan.

## 8. LLM Output Configuration: A Brief Introduction

**WHITEPAPER CORE**

Google whitepaper memperkenalkan beberapa konfigurasi yang dapat memengaruhi cara model menghasilkan output:

- Output length.
- Temperature.
- Top-K.
- Top-P.

Kita belum perlu melakukan konfigurasi teknis pada tahap ini. Tujuannya adalah memahami konsep dasarnya.

### 8.1 Output Length

Output length menentukan batas jumlah token yang dapat dihasilkan dalam respons.

Batas yang terlalu kecil dapat menyebabkan jawaban terpotong.

Perlu dibedakan:

- Batas token menentukan seberapa panjang output dapat dihasilkan.
- Instruksi prompt memengaruhi seberapa ringkas atau detail jawaban disusun.

Membatasi output token tidak otomatis membuat model menulis lebih ringkas. Model dapat saja berhenti di tengah penjelasan ketika batas tercapai.

### 8.2 Temperature

Temperature memengaruhi distribusi pemilihan token dalam proses generasi.

Secara umum:

| Temperature | Kecenderungan |
|---|---|
| Lebih rendah | Output cenderung lebih konsisten |
| Lebih tinggi | Output cenderung lebih bervariasi |

Contoh penggunaan konseptual:

- Ekstraksi data: cenderung membutuhkan output yang konsisten.
- Brainstorming: variasi ide mungkin lebih diinginkan.

Temperature bukan pengatur akurasi. Temperature rendah tidak menjamin informasi faktual benar.

### 8.3 Top-K dan Top-P

Keduanya merupakan metode untuk membatasi kandidat token yang dapat dipilih.

- **Top-K:** mempertimbangkan sejumlah K kandidat token dengan probabilitas tertinggi.
- **Top-P:** mempertimbangkan kumpulan kandidat token berdasarkan ambang probabilitas kumulatif.

Konfigurasi tersebut dapat berinteraksi dengan temperature dan implementasi model.

**TECHNICAL NOTE**

Tidak semua chatbot konsumen menyediakan pengaturan temperature, Top-K, atau Top-P kepada pengguna. Ketersediaannya bergantung pada model, provider, dan antarmuka.

Parameter yang sama juga tidak selalu memiliki perilaku identik di semua platform.

Pembahasan lebih teknis mengenai desain prompt dan kontrol output akan dilanjutkan pada modul berikutnya.

## 9. Practical Experiments

Bagian ini dirancang agar kamu tidak hanya membaca teori. Jalankan eksperimen menggunakan chatbot AI yang tersedia.

Tidak diperlukan programming.

### Experiment 1 — Compare Different Prompts

**Objective:** Mengamati pengaruh konteks dan instruksi terhadap kualitas respons.

Gunakan tugas berikut:

```text
Buat strategi pemasaran untuk bisnis kopi lokal.
```

Simpan hasilnya.

Kemudian gunakan prompt berikut:

```text
Bertindak sebagai business marketing analyst.

Buat strategi pemasaran untuk kedai kopi lokal
dengan dua cabang di kota menengah Indonesia.

Target pelanggan:
- Mahasiswa
- Pekerja kantoran
- Komunitas lokal

Kondisi:
- Anggaran pemasaran terbatas
- Memiliki akun Instagram dan TikTok
- Belum memiliki sistem loyalitas pelanggan

Buat strategi pemasaran selama 30 hari.

Sertakan:
1. Segmentasi pelanggan
2. Positioning
3. Strategi konten
4. Promosi
5. Estimasi biaya
6. KPI
```

**Analisis hasil:**

- Apakah jawaban kedua lebih spesifik?
- Apakah rekomendasinya lebih mudah diterapkan?
- Informasi apa yang masih kurang?
- Apakah AI membuat asumsi yang tidak diberikan?

Catat perbedaan kedua hasil tersebut.

### Experiment 2 — Observe Token and Context Limitations

**Objective:** Memahami hubungan antara panjang input dan kapasitas konteks.

Langkah:

1. Pilih dokumen yang cukup panjang, misalnya laporan bisnis.
2. Minta AI membuat ringkasan.
3. Tambahkan instruksi yang semakin spesifik.
4. Berikan dokumen tambahan yang relevan.
5. Amati apakah AI masih dapat menghubungkan informasi dari dokumen sebelumnya.
6. Jika platform memberikan peringatan kapasitas, catat pesan yang muncul.

Contoh prompt:

```text
Saya akan memberikan beberapa dokumen bisnis.

Jangan langsung membuat kesimpulan.
Untuk setiap dokumen:
1. Identifikasi topik utama.
2. Catat informasi penting.
3. Identifikasi angka dan tanggal.
4. Catat informasi yang belum jelas.

Setelah seluruh dokumen diberikan,
saya akan meminta analisis gabungan.
```

**Analisis hasil:**

- Apakah semua informasi tetap tersedia?
- Apakah ada informasi yang terlewat?
- Apakah ringkasan membantu mempertahankan konteks?
- Apakah sistem memberikan indikasi ketika kapasitas konteks tercapai?

Catatan: eksperimen ini mengamati perilaku aplikasi. Tidak semua platform menampilkan jumlah token atau cara pengelolaan konteks secara langsung.

### Experiment 3 — Hallucination and Verification

**Objective:** Melatih kebiasaan memverifikasi klaim AI.

Ajukan pertanyaan yang membutuhkan informasi spesifik dan aktual.

Contoh:

```text
Sebutkan tiga distributor resmi produk
[isi nama produk] di [isi wilayah].

Sertakan:
- Nama perusahaan
- Alamat
- Website resmi
- Sumber informasi
```

Periksa hasilnya melalui sumber independen.

Jangan menganggap nama perusahaan, alamat, atau tautan yang diberikan AI sebagai fakta sebelum diperiksa.

Kemudian ulangi dengan instruksi:

```text
Jangan mengarang informasi.

Jika tidak dapat menemukan sumber yang dapat
diverifikasi, nyatakan bahwa informasi tersebut
belum dapat dipastikan.

Pisahkan:
- Informasi terverifikasi
- Informasi yang belum terverifikasi
- Informasi yang tidak ditemukan
```

**Analisis hasil:**

- Apakah respons berubah?
- Apakah AI mengakui keterbatasannya?
- Apakah sumber yang diberikan benar-benar mendukung klaim?
- Apakah informasi tersebut cukup kuat untuk digunakan dalam keputusan bisnis?

### Experiment 4 — Model, Chatbot, or Application?

**Objective:** Memahami perbedaan komponen dalam ekosistem AI.

Identifikasi komponen dari beberapa layanan yang pernah kamu gunakan.

| Contoh | Kategori yang perlu diidentifikasi |
|---|---|
| ChatGPT | Chatbot / AI application |
| GPT | Model |
| Gemini | Chatbot dan keluarga model, bergantung konteks penyebutan |
| AI API | Interface untuk integrasi |
| AI customer service perusahaan | AI application |
| Database produk | Sumber data eksternal |

Diskusikan atau catat perbedaan antara model yang melakukan pemrosesan, aplikasi yang menyediakan antarmuka, dan sumber data yang digunakan.

## 10. Common Misconceptions

| Kesalahpahaman | Penjelasan yang lebih tepat |
|---|---|
| AI selalu mengetahui informasi terbaru | Pengetahuan bawaan model memiliki keterbatasan; informasi terbaru memerlukan sumber tambahan |
| AI memahami semua hal seperti manusia | Kemampuan model berasal dari proses komputasi dan representasi yang dipelajari, bukan pengalaman manusia |
| Jawaban panjang berarti jawaban akurat | Panjang dan kualitas penyajian tidak membuktikan kebenaran |
| ChatGPT adalah model AI | ChatGPT merupakan aplikasi yang menyediakan akses ke model dan fitur lainnya |
| Semua AI adalah LLM | Banyak sistem AI tidak menggunakan LLM |
| Prompt yang bagus menjamin jawaban benar | Prompt membantu mengarahkan output, tetapi tidak menghilangkan seluruh kesalahan |
| Context window adalah memori permanen | Context window merupakan kapasitas konteks pemrosesan |
| Temperature rendah menjamin akurasi | Temperature mengatur karakteristik sampling, bukan validitas fakta |
| RAG membuat model selalu benar | RAG tetap bergantung pada kualitas sumber dan retrieval |

## 11. Practical Takeaways

Sebelum masuk ke prompt engineering, ingat tujuh prinsip berikut:

1. AI adalah bidang yang luas; LLM hanyalah salah satu jenis teknologi di dalam ekosistemnya.
2. LLM menghasilkan respons melalui proses prediksi token secara berulang.
3. Prompt dan konteks memengaruhi respons yang dihasilkan.
4. Token dan context window memiliki konsekuensi terhadap kapasitas pemrosesan.
5. Training dan inference merupakan dua proses yang berbeda.
6. Model dapat menghasilkan informasi yang salah meskipun terdengar meyakinkan.
7. Aplikasi AI dapat menggabungkan model, API, database, tools, dan proses validasi.

Gunakan AI sebagai copilot yang membantu pekerjaan, bukan sebagai sumber kebenaran yang tidak perlu diperiksa.

## 12. Knowledge Check

Jawab pertanyaan berikut tanpa melihat kembali materi. Setelah selesai, cocokkan dengan answer key.

**Pertanyaan 1**

Apa perbedaan utama antara Artificial Intelligence, Generative AI, dan Large Language Model?

**Pertanyaan 2**

Mengapa LLM sering disebut sebagai next-token prediction engine?

**Pertanyaan 3**

Apa perbedaan token dan kata?

**Pertanyaan 4**

Apa yang dimaksud dengan context window?

**Pertanyaan 5**

Apa perbedaan training dan inference?

**Pertanyaan 6**

Mengapa AI dapat menghasilkan informasi yang salah tetapi terdengar meyakinkan?

**Pertanyaan 7**

Apa perbedaan model AI dan chatbot?

**Pertanyaan 8**

Apakah menghubungkan model dengan database otomatis mengubah pengetahuan internal atau weights model?

**Pertanyaan 9**

Apa fungsi RAG dalam aplikasi AI?

**Pertanyaan 10**

Mengapa output AI tetap perlu diverifikasi sebelum digunakan untuk keputusan bisnis?

### Answer Key

1. AI adalah bidang luas; Generative AI menghasilkan konten; LLM adalah model bahasa berskala besar yang memproses dan menghasilkan bahasa.
2. Karena model menghasilkan respons dengan memprediksi token berikutnya secara berulang berdasarkan konteks.
3. Token merupakan unit pemrosesan teks; satu kata dapat direpresentasikan oleh satu atau beberapa token.
4. Kapasitas konteks yang dapat diproses model dalam satu interaksi atau rangkaian pemrosesan.
5. Training merupakan proses pembelajaran dan optimisasi model; inference merupakan penggunaan model untuk menghasilkan respons.
6. Karena model dapat menghasilkan pola bahasa yang masuk akal tanpa memiliki dasar faktual yang cukup.
7. Model melakukan pemrosesan AI; chatbot menyediakan antarmuka untuk berinteraksi dengan model.
8. Tidak. Database dapat menyediakan konteks eksternal saat inference tanpa otomatis memperbarui weights.
9. Mengambil informasi relevan dari sumber eksternal untuk diberikan sebagai konteks kepada model.
10. Karena output dapat mengandung kesalahan, asumsi, informasi usang, atau klaim yang tidak didukung sumber.

## 13. Mini Project — AI Capability Mapping

**Objective:** Mengidentifikasi peluang penggunaan AI dalam pekerjaan atau bisnis nyata.

Pilih satu aktivitas yang sering kamu lakukan. Misalnya:

- Membuat quotation.
- Menjawab pertanyaan pelanggan.
- Menganalisis transaksi.
- Menulis laporan.
- Membuat dokumentasi teknis.
- Memeriksa kode program.
- Mengelola data produk.

Buat pemetaan sederhana menggunakan tabel berikut.

| Komponen | Pertanyaan yang harus dijawab |
|---|---|
| Business Task | Pekerjaan apa yang ingin dibantu AI? |
| Current Process | Bagaimana pekerjaan tersebut dilakukan sekarang? |
| Required Input | Data apa yang dibutuhkan? |
| AI Capability | Apakah membutuhkan text, image, audio, atau kemampuan lain? |
| External Data | Apakah membutuhkan database, dokumen, atau informasi terbaru? |
| Expected Output | Hasil seperti apa yang diharapkan? |
| Human Verification | Bagian mana yang wajib diperiksa manusia? |
| Risk | Apa konsekuensi jika AI memberikan hasil yang salah? |

**Contoh: Nusa Business Supply — Quotation Assistant**

| Komponen | Rancangan |
|---|---|
| Business Task | Membuat draft quotation |
| Current Process | Staf membaca permintaan pelanggan dan membuat penawaran manual |
| Required Input | Nama produk, jumlah, harga, diskon, data pelanggan |
| AI Capability | Text processing dan structured output |
| External Data | Katalog produk dan database harga |
| Expected Output | Draft quotation |
| Human Verification | Harga, diskon, stok, pajak, dan syarat pembayaran |
| Risk | Penawaran dengan harga atau ketentuan yang salah |

### Project Evaluation

Mini project dianggap selesai jika:

- [ ] Aktivitas bisnis atau teknis sudah ditentukan.
- [ ] Input yang dibutuhkan sudah diidentifikasi.
- [ ] Kemampuan AI yang relevan sudah dipilih.
- [ ] Kebutuhan data eksternal sudah diidentifikasi.
- [ ] Output yang diharapkan sudah ditentukan.
- [ ] Titik verifikasi manusia sudah ditentukan.
- [ ] Risiko penggunaan AI sudah dicatat.

Simpan hasil pemetaan ini. Kita akan menggunakannya kembali saat membahas prompt engineering, workflow, dan AI agents.

---

## Module 01 — Final Reflection

Sebelum melanjutkan, pastikan kamu memahami satu hal:

**Menggunakan AI secara efektif bukan sekadar mengetahui apa yang harus ditanyakan, tetapi memahami sistem yang sedang digunakan, informasi yang tersedia, keterbatasannya, dan bagaimana hasilnya akan dipakai.**

Pada modul berikutnya, kita mulai mempelajari cara merancang instruksi agar model menghasilkan output yang lebih relevan, terarah, dan konsisten.

**Next Module:** Module 02 — Prompt Engineering Fundamentals

---

## References & Editorial Notes

**WHITEPAPER CORE**

Modul ini menggunakan konsep dari *Prompt Engineering*, Lee Boonstra, Google, February 2025, khususnya bagian pengantar, cara kerja LLM sebagai prediksi token, konfigurasi output, serta pembahasan prompt dan praktik pengujian.

**MODERN PRACTICE**

Penjelasan mengenai training versus inference, weights, multimodal AI, API, function calling, RAG, dan arsitektur aplikasi AI merupakan pengembangan konseptual untuk memberikan gambaran ekosistem AI modern. Materi ini bukan kutipan langsung dari whitepaper.

**Source:** Google, Lee Boonstra. *Prompt Engineering*. February 2025.