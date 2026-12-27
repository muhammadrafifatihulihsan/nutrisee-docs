> **Note:** Source code is kept private. This README is adapted from the project repository to share the problem, features, and tech stack. For a live demo or technical walkthrough, reach out via [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or email `rafifatihulihsanm@gmail.com`.

<p align="center">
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
</p>

**NutriSee** (berevolusi dari nama rancangan awal *NutriLens AI*) adalah aplikasi mobile pendukung keputusan nutrisi personal (*Personalized Nutrition Decision Support*) berbasis kecerdasan buatan (AI) yang dirancang khusus untuk konteks kuliner dan pangan di Indonesia.

NutriSee mentransformasi data nilai gizi yang rumit dan fenomena **"kebutaan label"** (*nutrition label blindness*) menjadi wawasan yang mudah dipahami, relevan, dan dapat langsung ditindaklanjuti secara sadar oleh pengguna. Melalui pemindaian foto makanan piring maupun tabel gizi kemasan, NutriSee mengenali hidangan, memverifikasi data nutrisi secara deterministik berdasarkan acuan resmi, dan menyajikan analisis kelebihan serta kekurangan (*trade-off*) yang dipersonalisasi sesuai prioritas nutrisi masing-masing pengguna.

---

## Latar Belakang dan Urgensi Nasional

Pola makan masyarakat Indonesia sedang menghadapi transisi nutrisi (*nutritional transition*) yang mengkhawatirkan. Makanan tinggi kalori, lemak jenuh, gula pasir, dan natrium sangat mudah diakses dengan harga terjangkau, sementara tingkat literasi gizi masyarakat masih sangat minim.

<p align="center">
</p>

### Fakta Riset Empiris dan Urgensi Nasional:
1. **Survei Kesehatan Indonesia (SKI) 2023 - Kementerian Kesehatan RI:**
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
2. **Tabel Komposisi Pangan Indonesia (TKPI 2020) - Kementerian Kesehatan RI:**
   - Menjadi basis data acuan utama (*ground truth reference*) untuk estimasi profil nutrisi masakan tradisional dan pangan lokal nusantara.
3. **Peraturan BPOM RI Nomor 26 Tahun 2021 tentang Pengawasan Informasi Nilai Gizi pada Pangan Olahan:**
   - Standar acuan untuk ekstraksi dan pelaporan 8 parameter gizi wajib pada produk kemasan.

---

## Filosofi dan Nilai Inti Produk

<p align="center">
</p>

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
