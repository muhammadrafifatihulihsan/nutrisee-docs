> **Note:** Source code is kept private. Below is the project overview adapted from its repository (with original badges, icons, and previews). For a demo or technical walkthrough, contact me on [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or `rafifatihulihsanm@gmail.com`.

<p align="center">
  <img src="assets/logo.png" alt="NutriSee Logo" width="140" />
</p>

<h1 align="center">NutriSee</h1>

<p align="center">
  <strong>Personalized Nutrition Decision Support & AI Health Literacy Platform</strong><br>
  <em>"Lihat isinya, pilih dengan paham. Pahami kandungan, pilih sesuai prioritasmu."</em>
</p>

<p align="center">
  <a href="https://drive.google.com/drive/folders/1yuB_mItMEmbxDc6mfs3OC-sCF7P8Ql0g?usp=sharing" target="_blank"><img src="https://img.shields.io/badge/Unduh%20APK-Google%20Drive-0C7D7E?style=for-the-badge&logo=googledrive&logoColor=white" alt="Unduh APK di Google Drive" /></a>
  <a href="#ringkasan-teknologi"><img src="https://img.shields.io/badge/Flutter%203-Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter" /></a>
  <a href="#ringkasan-teknologi"><img src="https://img.shields.io/badge/Node.js-TypeScript-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js & TypeScript" /></a>
  <a href="#ringkasan-teknologi"><img src="https://img.shields.io/badge/Vision%20AI-DeepSeek%20%2B%20ML%20Kit-7C3AED?style=for-the-badge&logo=thealgorithms&logoColor=white" alt="AI Vision" /></a>
</p>

<p align="center">
  <a href="#ringkasan-eksekutif">Ringkasan</a> •
  <a href="#latar-belakang-dan-urgensi-nasional">Masalah & Riset</a> •
  <a href="#kesesuaian-standar-dan-regulasi-kemenkes-ri">Standar Kemenkes</a> •
  <a href="#filosofi-dan-nilai-inti-produk">Filosofi</a> •
  <a href="#fitur-utama-dan-keunggulan-produk">Fitur Unggulan</a> •
  <a href="#cara-nutrisee-bekerja">Cara Kerja</a> •
  <a href="#galeri-antarmuka-aplikasi">Galeri UI</a> •
  <a href="#unduh-aplikasi-apk-android">Unduh APK</a> •
  <a href="#tim-pengembang">Tim</a>
</p>

---

## Ringkasan Eksekutif

<p align="center">
  <img src="assets/slide-overview.jpg" alt="NutriSee Overview" width="100%" />
</p>

**NutriSee** (berevolusi dari nama rancangan awal *NutriLens AI*) adalah aplikasi mobile pendukung keputusan nutrisi personal (*Personalized Nutrition Decision Support*) berbasis kecerdasan buatan (AI) yang dirancang khusus untuk konteks kuliner dan pangan di Indonesia.

NutriSee mentransformasi data nilai gizi yang rumit dan fenomena **"kebutaan label"** (*nutrition label blindness*) menjadi wawasan yang mudah dipahami, relevan, dan dapat langsung ditindaklanjuti secara sadar oleh pengguna. Melalui pemindaian foto makanan piring maupun tabel gizi kemasan, NutriSee mengenali hidangan, memverifikasi data nutrisi secara deterministik berdasarkan acuan resmi, dan menyajikan analisis kelebihan serta kekurangan (*trade-off*) yang dipersonalisasi sesuai prioritas nutrisi masing-masing pengguna.

---

## Latar Belakang dan Urgensi Nasional

Pola makan masyarakat Indonesia sedang menghadapi transisi nutrisi (*nutritional transition*) yang mengkhawatirkan. Makanan tinggi kalori, lemak jenuh, gula pasir, dan natrium sangat mudah diakses dengan harga terjangkau, sementara tingkat literasi gizi masyarakat masih sangat minim.

<p align="center">
  <img src="assets/slide-masalah.jpg" alt="Statistik Masalah Makanan Kemasan dan Siap Santap" width="85%" />
</p>

### Fakta Riset Empiris dan Urgensi Nasional:
1. **Survei Kesehatan Indonesia (SKI) 2023  -  Kementerian Kesehatan RI:**
   - **47,5%** penduduk usia $\ge$3 tahun mengonsumsi Minuman Berpemanis Dalam Kemasan (MBDK) setidaknya sekali setiap hari.
   - Pada usia muda produktif, konsumsinya sangat masif: **45,8%** (usia 15-19 tahun), **44,3%** (usia 20-24 tahun), dan **45,0%** (usia 25-29 tahun).
   - Prevalensi obesitas dewasa melonjak dari **21,8%** (Riskesdas 2018) menjadi **23,4%** (SKI 2023), memicu kenaikan kasus Diabetes Melitus Tipe 2 dan Hipertensi usia muda.
2. **Kebutaan Label Nilai Gizi (Mauludyani dkk., Jurnal Gizi dan Pangan / IPB, 2021):**
   - **69,4%** responden jarang membaca label kemasan.
   - Hanya **37,5%** yang memperhatikan tabel **Informasi Nilai Gizi (ING)** sebelum membeli.
   - Skor pemahaman objektif masyarakat terhadap label gizi hanya **7,7 dari 14 (skor 55% / kategori rendah-sedang)** karena istilah takaran saji dan % AKG terlalu teknis.
3. **The "Culinary Blind Spot" Makanan Siap Santap (Nasution dkk., Journal of Consumer Sciences, 2024):**
   - **92,5%** produsen/penjual makanan siap saji dan kaki lima **tidak memiliki informasi gizi** sama sekali pada produknya.
   - Hanya **2%** pembeli yang mempertimbangkan aspek gizi saat membeli makanan siap santap karena ketiadaan akses informasi.

<p align="center">
  <img src="assets/slide-dampak.jpg" alt="Dampak yang Dituju: Sebelum vs Sesudah Menggunakan NutriSee" width="85%" />
</p>

---

## Kesesuaian Standar dan Regulasi Kemenkes RI

NutriSee dibangun dengan merujuk langsung pada regulasi resmi pemerintah Republik Indonesia:

1. **Permenkes RI Nomor 41 Tahun 2014 tentang Pedoman Gizi Seimbang (PGS):**
   - Mengimplementasikan 4 Pilar Pedoman Gizi Seimbang: konsumsi aneka ragam pangan, perilaku hidup bersih, aktivitas fisik, dan pemantauan berat badan.
   - Mengadopsi prinsip batasan konsumsi harian **GGL (Gula, Garam/Natrium, Lemak)**:
     - Gula maksimum: **4 sendok makan (50 gram)** per hari.
     - Garam/Natrium maksimum: **1 sendok teh (2.000 mg Natrium / 5 gram Garam)** per hari.
     - Lemak maksimum: **5 sendok makan (67 gram)** per hari.
2. **Tabel Komposisi Pangan Indonesia (TKPI 2020)  -  Kementerian Kesehatan RI:**
   - Menjadi basis data acuan utama (*ground truth reference*) untuk estimasi profil nutrisi masakan tradisional dan pangan lokal nusantara.
3. **Peraturan BPOM RI Nomor 26 Tahun 2021 tentang Pengawasan Informasi Nilai Gizi pada Pangan Olahan:**
   - Standar acuan untuk ekstraksi dan pelaporan 8 parameter gizi wajib pada produk kemasan.

---

## Filosofi dan Nilai Inti Produk

<p align="center">
  <img src="assets/slide-pembeda.jpg" alt="Pembeda dan Dampak NutriSee" width="85%" />
</p>

```
   ┌───────────────────────────────────────────────────────────────┐
   │                  FILOSOFI NUTRISEE                            │
   ├───────────────────────────────┬───────────────────────────────┤
   │ 1. Decision Support           │ 2. No Universal Moral Score   │
   │    Bukan alat diagnosis medis │    Trade-off personal:        │
   │    atau resep klinis.         │    kelebihan & kekurangan.    │
   ├───────────────────────────────┼───────────────────────────────┤
   │ 3. No Hallucinated Numbers    │ 4. Radical Data Provenance    │
   │    Kalkulasi 100% matematika  │    Jujur atas asal data:      │
   │    deterministik di backend.  │    null != 0 (data hilang).   │
   └───────────────────────────────┴───────────────────────────────┘
```

1. **Decision Support, Bukan Alat Medis/Klinis:**
   NutriSee memosisikan diri sebagai sarana literasi dan pendukung keputusan sadar. Aplikasi tidak mendiagnosis penyakit, menganjurkan obat, atau menggantikan peran tenaga medis profesional.
2. **Tidak Ada Label Moral "Sehat" vs "Tidak Sehat" (No Universal Healthy Score):**
   Tidak ada makanan yang 100% "baik" atau 100% "jahat". Susu tinggi protein sangat baik bagi pembentukan otot, namun berbahaya bagi penderita intoleransi laktosa. NutriSee menggantikan skor angka universal dengan **Analisis Trade-Off Personal (Kelebihan & Kekurangan)** sesuai prioritas spesifik pengguna.
3. **Pemisahan AI Probabilistik dan Logika Deterministik (No Hallucinated Numbers):**
   Model AI Vision hanya bertugas mengenali visual makanan dan membaca teks tabel gizi. **Seluruh kalkulasi perkalian porsi dan akumulasi harian dieksekusi 100% oleh fungsi matematika deterministik berpresisi Decimal di backend.** Angka nutrisi tidak pernah diserahkan pada tebakan/halusinasi LLM.
4. **Transparansi Radikal Atas Ketidakpastian Data (*Data Provenance*):**
   - `model_estimate`: Nilai gizi makanan siap santap tanpa label yang diestimasi model acuan.
   - `label_extracted_unverified`: Nilai gizi hasil pembacaan OCR tabel kemasan.
   - **Prinsip `null != 0`:** Nutrisi yang datanya tidak tersedia dipertahankan sebagai nilai kosong (`null` / *"Belum diketahui"*), bukan disulap menjadi 0 gram yang membahayakan penderita diabetes atau hipertensi.

---

## Fitur Utama dan Keunggulan Produk

### 1. Dual-Mode Smart Scanner (Mode Makanan dan Mode Label)
- **Mode Makanan (Siap Santap):** Dirancang khusus untuk makanan piring tanpa label (Nasi Padang, Soto, Ayam Goreng, Bakso, Gado-Gado, camilan warung). AI multimodal mengidentifikasi jenis hidangan dan mencocokkannya ke basis data gizi acuan TKPI Kemenkes.
- **Mode Label (Kemasan):** Dirancang untuk produk kemasan pabrik maupun UMKM. Memanfaatkan Google ML Kit Text Recognition (OCR) berkecepatan tinggi dengan verifikasi bukti teks numerik anti-halusinasi untuk mengekstrak takaran saji dan gramasi nutrisi nyata.

### 2. Zero-Waste On-Device AI Gating
Menghemat kuota dan biaya API secara signifikan dengan memvalidasi citra langsung di smartphone pengguna:
- **Object Detection On-Device:** Memastikan objek foto adalah makanan dengan ambang keyakinan (*confidence threshold*) $\ge 0.65$.
- **Image Labeling Fallback:** Mendeteksi 19 kategori minuman lokal/global (*Coffee, Tea, Juice, Milk, Smoothie, Soda*, dll.).
- **Local Rejection:** Jika pengguna memotret sembarang objek non-makanan (meja, sandal, laptop), pemrosesan dibatalkan langsung di perangkat secara offline tanpa membebani server backend.
- **Label Keyword Validator:** Memverifikasi keberadaan kata kunci esensial gizi pada mode label (*"informasi nilai gizi"*, *"takaran saji"*, *"protein"*, *"natrium"*, dll.) sebelum memanggil AI.

### 3. Analisis Trade-Off Personal (Kelebihan dan Kekurangan Objektif)
NutriSee tidak pernah menghakimi makanan favorit pengguna. Hasil analisis disajikan dalam bentuk trade-off objektif:
- **Kelebihan (Pros):** *"Ayam bakar memberikan asupan 22 gram protein berkualitas tinggi yang sangat mendukung target pemulihan ototmu."*
- **Kekurangan / Perhatian (Cons):** *"Kuah gulai mengandung santan kental dengan lemak jenuh yang relatif tinggi; pertimbangkan mengurangi kuah jika kamu membatasi asupan kalori harian."*
- Disesuaikan dengan **5 Fokus Nutrisi Utama**: Gula, Natrium, Protein, Kalori, dan Keseimbangan Gizi.

### 4. Interactive Portion Scaler (Kalkulasi Porsi Instan)
- Pengguna dapat menyesuaikan porsi makanan secara reaktif melalui **Quick Chips (1x, 2x, 3x, 4x)** maupun tombol stepper porsi (`-` / `+`).
- Seluruh 8 parameter nutrisi terkalibrasi secara instan (<15 ms) menggunakan kalkulasi matematika presisi di backend tanpa menunggu inferensi AI ulang dan tanpa biaya token tambahan.

### 5. Pelacakan 8 Parameter Nutrisi dan Penanganan Nilai Hilang
NutriSee memantau 8 indikator nutrisi terstandarisasi:
1. **Energi / Kalori** (`kkal`)
2. **Protein Total** (`g`)
3. **Lemak Total** (`g`)
4. **Lemak Jenuh** (`g`)
5. **Karbohidrat Total** (`g`)
6. **Gula Total** (`g`)
7. **Natrium / Garam** (`mg`)
8. **Serat Pangan** (`g`)

Jika suatu nilai tidak ditemukan dalam basis acuan, status ditampilkan sebagai **"Belum diketahui"**, menjaga kejujuran data di depan pengguna.

### 6. Aksesibilitas Suara (Text-to-Speech Bahasa Indonesia)
- Menghasilkan ringkasan suara percakapan santai (2-3 kalimat, maksimal 60 kata) berbahasa Indonesia ramah awam.
- Menggunakan mesin **Flutter TTS On-Device** secara lokal tanpa memerlukan streaming audio berbayar atau kuota internet tambahan.
- Membantu pengguna disabilitas netra, lansia, maupun saat kedua tangan sedang menikmati santapan.

### 7. Fitur Jelajah: Bandingkan Pilihan dan Asisten Nutrisi AI
- **Bandingkan Dua Pilihan (Food Comparison):** Pengguna dapat mengambil foto 2 produk/makanan berdampingan (contoh: Susu Almond vs Susu Oat, atau Gado-Gado vs Salad Buah) dan sistem menyajikan tabel komparasi nutrisi instan dengan kesimpulan *"Mending yang mana?"* sesuai prioritas pengguna.
- **NutriSee AI Assistant:** Ruang diskusi gizi interaktif bertenaga AI dengan chip pertanyaan cepat (*quick question chips*) untuk mendiskusikan alternatif makanan sehat, tips mengurangi santan, dan pola makan seimbang lokal.

---

## Cara NutriSee Bekerja

<p align="center">
  <img src="assets/slide-cara-kerja.jpg" alt="Cara NutriSee Bekerja" width="85%" />
</p>

```
   [ 1. Pindai & Kenali ]       ───►    [ 2. Pastikan Jenis & Porsi ]    ───►    [ 3. Hasil & Pertimbangan ]
   • Mode Makanan Siap Santap            • Pengguna verifikasi nama              • Ringkasan Trade-Off Personal
   • Mode Label Kemasan (OCR)            • Sesuaikan porsi (1x, 2x, dll.)        • 8 Parameter Nutrisi Riil
   • On-Device Gating (ML Kit)           • Skalasi matematis deterministik       • Penjelasan Audio TTS Ramah
```

1. **Langkah 1: Pindai dan Kenali**
   Pengguna membidik makanan siap santap atau tabel gizi kemasan dengan kamera. Sistem on-device memverifikasi kelayakan gambar sebelum mengirimkannya ke backend AI.
2. **Langkah 2: Pastikan Jenis dan Porsi**
   AI mengusulkan nama hidangan dan takaran saji; pengguna memiliki kendali penuh untuk mengonfirmasi jenis makanan serta menyesuaikan porsi konsumsi.
3. **Langkah 3: Hasil dan Pertimbangan**
   Aplikasi menampilkan analisis trade-off kelebihan dan kekurangan secara personal, grid nutrisi berpresisi, serta kesimpulan audio yang dapat langsung didengarkan.

---

## Galeri Antarmuka Aplikasi

Tampilan antarmuka nyata aplikasi mobile NutriSee pada perangkat Android:

| Beranda & Hero Card | Penyesuaian Porsi & Analisis | Riwayat & Audio TTS | Jelajahi & Bandingkan | Profil & Personalisasi |
|:---:|:---:|:---:|:---:|:---:|
| <img src="assets/app-home.jpg" width="190" alt="Beranda NutriSee"/> | <img src="assets/app-detail-portion.jpg" width="190" alt="Penyesuaian Porsi"/> | <img src="assets/app-history.jpg" width="190" alt="Riwayat Konsumsi"/> | <img src="assets/app-explore.jpg" width="190" alt="Jelajahi Fitur"/> | <img src="assets/app-profile.jpg" width="190" alt="Profil Personalisasi"/> |
| *Sapaan waktu, fokus aktif, & pintasan foto* | *Foto hidangan nyata, porsi reaktif 1x-4x* | *Catatan kemasan & piring, pemutar suara TTS* | *Bandingkan dua pilihan & asisten AI* | *Fokus nutrisi, preferensi halal, & alergen* |

---

## Unduh Aplikasi (APK Android)

Aplikasi mobile NutriSee telah di-build dan siap diunduh serta dipasang langsung pada smartphone Android melalui Google Drive:

<p align="center">
  <a href="https://drive.google.com/drive/folders/1yuB_mItMEmbxDc6mfs3OC-sCF7P8Ql0g?usp=sharing" target="_blank">
    <img src="https://img.shields.io/badge/Buka%20Folder%20Unduh%20APK-Google%20Drive-0C7D7E?style=for-the-badge&logo=googledrive&logoColor=white" alt="Unduh APK Google Drive" />
  </a>
</p>

Tautan langsung: [Google Drive  -  Berkas APK NutriSee](https://drive.google.com/drive/folders/1yuB_mItMEmbxDc6mfs3OC-sCF7P8Ql0g?usp=sharing)

Tersedia beberapa varian berkas APK di dalam tautan Google Drive tersebut:

| Varian Build | Format Arsitektur (ABI) | Ukuran File | Target Penggunaan | Nama Berkas di Drive |
|---|---|:---:|---|---|
| **Universal Release** | Semua Arsitektur (Fat APK) | `~133 MB` | Kompatibel untuk semua perangkat Android | `app-release.apk` |
| **ARM 64-bit (Rekomendasi)** | `arm64-v8a` | `~60.1 MB` | Smartphone Android modern (Android 10+) | `app-arm64-v8a-release.apk` |
| **ARM 32-bit** | `armeabi-v7a` | `~50.0 MB` | Perangkat Android model lama | `app-armeabi-v7a-release.apk` |
| **x86 64-bit** | `x86_64` | `~63.3 MB` | Emulator Android Studio / PC Test | `app-x86_64-release.apk` |

### Petunjuk Pemasangan APK di Android:
1. Unduh berkas APK dari tautan Google Drive di atas (disarankan `app-arm64-v8a-release.apk` untuk ukuran lebih hemat).
2. Buka berkas APK yang telah diunduh melalui aplikasi *File Manager*.
3. Izinkan *"Install unknown apps"* bila diminta oleh sistem Android.
4. Buka aplikasi **NutriSee** dan mulai telusuri keputusan nutrisi makanan Anda.

---

## Ringkasan Teknologi

NutriSee dibangun menggunakan arsitektur modern multi-tier yang mengedepankan performa responsif, efisiensi komputasi, dan akurasi tinggi:

```
[ FRONTEND: Mobile Client ]
  • Flutter 3.x & Dart
  • Google ML Kit (On-Device Object Detection, Image Labeling, Text Recognition OCR)
  • Flutter Text-to-Speech (TTS) Engine Lokal
  • SharedPreferences & GoRouter

[ BACKEND: API Service ]
  • Node.js, Express, & TypeScript
  • Prisma ORM & MySQL / MariaDB
  • Sharp Image Normalization (544 × 544 px pad)
  • Deterministic Decimal Math Engine & Idempotency State Machine

[ AI & BASIS PENGETAHUAN ]
  • DeepSeek Vision Multimodal Engine
  • SQL-based Context RAG (User Profile, Daily Intake, & Curated Data)
  • Basis Acuan: TKPI 2020 Kemenkes RI, Permenkes No. 41/2014, PerBPOM No. 26/2021
```

---

## Penafian Medis dan Batasan Sistem

1. **Bukan Alat Medis:** NutriSee adalah platform literasi gizi dan pendukung keputusan (*decision support*), bukan alat diagnosis, terapi medis, atau pengganti nasihat dokter/ahli gizi berlisensi.
2. **Sifat Estimasi:** Nilai nutrisi makanan siap santap adalah estimasi berbasis data acuan (TKPI Kemenkes). Komposisi aktual masakan dapat bervariasi bergantung pada resep pedagang, minyak goreng, dan takaran bumbu.
3. **Kendali Pengguna:** Hasil pengenalan visual AI dapat keliru. Pengguna diberikan kendali penuh untuk memverifikasi jenis hidangan serta memastikan ukuran porsi sebelum disimpan ke riwayat.

---

## Tim Pengembang

<p align="center">
  <img src="assets/logo-team-masbro.jpg" alt="Logo Masbro Team" width="160" />
  <br><br>
  <strong>Masbro Team</strong>
  <br><br>
  Salman &nbsp;•&nbsp; Rachel &nbsp;•&nbsp; Gerald &nbsp;•&nbsp; Mildvi &nbsp;•&nbsp; Rafi
</p>

---

<p align="center">
  Platform pendukung keputusan nutrisi personal dan literasi pangan Indonesia.<br>
  © 2026 Masbro Team
</p>
