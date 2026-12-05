# PilahYuk — Solusi Website untuk Masalah Pengelolaan Sampah

**Mata Kuliah:** Artificial Intelligence
**Nama:** Tesya Putri Amalia
**NIM:** 12010224140054
**Program Studi:** Bisnis Digital, Universitas Diponegoro

---

## 1. Identifikasi 10 Permasalahan di Sekitar Kita

Lingkup pengamatan: Kota Semarang, khususnya lingkungan kampus Tembalang dan sekitarnya.

| No | Permasalahan | Deskripsi Singkat |
|----|--------------|-------------------|
| 1 | Pembuangan sampah sembarangan | Masih banyak sampah dibuang di pinggir jalan, selokan, dan lahan kosong sehingga muncul titik sampah liar. |
| 2 | Banjir dan rob | Hujan deras dan pasang air laut menyebabkan genangan di sejumlah wilayah Semarang. |
| 3 | Penurunan muka tanah | Pengambilan air tanah berlebihan membuat permukaan tanah di beberapa wilayah terus turun. |
| 4 | Polusi udara | Asap kendaraan bermotor dan aktivitas industri menurunkan kualitas udara. |
| 5 | Sampah plastik sekali pakai | Mahasiswa dan warga kos banyak memakai kemasan plastik, sedotan, dan kantong sekali pakai. |
| 6 | Krisis air bersih saat kemarau | Beberapa daerah kesulitan mendapat air bersih ketika musim kemarau. |
| 7 | Sisa makanan (*food waste*) | Banyak makanan sisa dari warung, kantin, dan rumah tangga yang langsung dibuang. |
| 8 | Kemacetan lalu lintas | Kepadatan kendaraan pada jam sibuk, terutama di jalur menuju kampus. |
| 9 | Limbah elektronik (*e-waste*) | Baterai, charger, dan HP rusak dibuang bersama sampah biasa. |
| 10 | Berkurangnya ruang terbuka hijau | Lahan hijau beralih fungsi menjadi bangunan dan permukiman. |

## 2. Penentuan 5 Permasalahan Prioritas

### Kriteria Penilaian (skala 1–5)

- **Dampak**: seberapa besar pengaruhnya terhadap masyarakat dan lingkungan
- **Urgensi**: seberapa mendesak masalah harus segera ditangani
- **Relevansi Lingkungan**: seberapa erat kaitannya dengan isu lingkungan hidup
- **Kelayakan Solusi Website**: seberapa mungkin masalah dibantu lewat sebuah website

### Matriks Skor

| No | Permasalahan | Dampak | Urgensi | Relevansi Lingkungan | Kelayakan Website | Total |
|----|--------------|:-----:|:------:|:-------------------:|:----------------:|:-----:|
| 1 | Pembuangan sampah sembarangan | 5 | 5 | 5 | 5 | **20** |
| 2 | Banjir dan rob | 5 | 5 | 5 | 3 | **18** |
| 5 | Sampah plastik sekali pakai | 4 | 4 | 5 | 4 | **17** |
| 4 | Polusi udara | 4 | 4 | 5 | 3 | **16** |
| 7 | Sisa makanan (*food waste*) | 4 | 3 | 4 | 5 | **16** |
| 3 | Penurunan muka tanah | 5 | 4 | 5 | 1 | 15 |
| 6 | Krisis air bersih saat kemarau | 4 | 4 | 4 | 3 | 15 |
| 9 | Limbah elektronik (*e-waste*) | 3 | 3 | 4 | 4 | 14 |
| 8 | Kemacetan lalu lintas | 4 | 3 | 3 | 3 | 13 |
| 10 | Berkurangnya ruang terbuka hijau | 3 | 3 | 4 | 2 | 12 |

### 5 Permasalahan Prioritas

1. **Pembuangan sampah sembarangan** (skor 20)
2. **Banjir dan rob** (skor 18)
3. **Sampah plastik sekali pakai** (skor 17)
4. **Polusi udara** (skor 16)
5. **Sisa makanan / food waste** (skor 16)

## 3. Permasalahan Terpilih dan Solusi

### Permasalahan Terpilih: Pembuangan Sampah Sembarangan

Dipilih karena skornya paling tinggi dan berkaitan langsung dengan tiga masalah prioritas lain: sampah yang menyumbat selokan memperparah **banjir**, sebagian besar sampah liar adalah **plastik sekali pakai**, dan **sisa makanan** yang tidak dipilah ikut menumpuk di tempat pembuangan.

Akar masalahnya:
- Masyarakat belum tahu cara memilah sampah dengan benar
- Tidak ada saluran mudah untuk melaporkan titik sampah liar
- Sampah dianggap tidak bernilai, padahal sebagian bisa dijual ke bank sampah

### Solusi: Website **PilahYuk**

PilahYuk adalah website edukasi dan aksi pengelolaan sampah dengan lima fitur utama:

| Fitur | Fungsi | Masalah yang Diatasi |
|-------|--------|----------------------|
| **Cek Sampah** | Mencari jenis sampah dan menampilkan kategorinya (organik, anorganik, B3, residu) beserta cara membuangnya | Kurangnya pengetahuan memilah sampah |
| **Kalkulator Bank Sampah** | Menghitung estimasi nilai rupiah dari sampah yang disetor | Sampah dianggap tidak bernilai |
| **Lapor Sampah Liar** | Formulir laporan titik sampah liar beserta daftar laporan | Tidak ada saluran pelaporan |
| **Tips Kurangi Sampah** | Kebiasaan sederhana untuk mengurangi plastik dan food waste | Sampah plastik dan sisa makanan |
| **Cari Titik Setor Terdekat** | Mencari bank sampah, dropbox e-waste, dan tempat setor minyak jelantah terdekat lewat Google Maps (fitur tambahan dari Hermes) | Warga tidak tahu harus menyetor sampah terpilah ke mana |

### Model Bisnis (SaaS)

PilahYuk dikembangkan sebagai SaaS (*Software as a Service*) dengan model *freemium*:

| Paket | Pengguna | Harga | Isi |
|-------|----------|-------|-----|
| Warga | Masyarakat umum | Gratis | Semua fitur edukasi dan pelaporan |
| Pro Mini | Bank sampah RT (sampai 50 nasabah) | Rp19.000/bulan | Pencatatan setoran nasabah, saldo otomatis, laporan bulanan |
| Pro | Bank sampah besar, kelurahan, kos | Rp49.000/bulan | Seperti Pro Mini, nasabah tanpa batas |
| Mitra | Perusahaan, pengepul | Sesuai kesepakatan | Sponsor CSR, koneksi dengan bank sampah mitra |

Sumber pendapatan: langganan paket Pro Mini dan Pro, komisi dari pengepul, dan sponsor CSR. Website menampilkan demo dashboard pengelola, dan pendaftaran calon pelanggan dilakukan lewat formulir yang langsung terhubung ke WhatsApp.

### Teknologi

- HTML, CSS, dan JavaScript (tanpa framework, satu file `index.html`)
- Penyimpanan laporan memakai `localStorage` browser
- Dibuat dengan bantuan Hermes (AI agent); fitur Cari Titik Setor Terdekat dihasilkan oleh Hermes

## 4. Cara Menjalankan

1. Unduh atau *clone* repositori ini
2. Buka file `index.html` di browser

Atau aktifkan **GitHub Pages** (Settings → Pages → Branch: `main`) agar website bisa diakses lewat link.

## 5. Struktur Repositori

```
├── README.md          # Analisis permasalahan dan solusi
├── index.html         # Website PilahYuk
└── HERMES_PROMPT.md   # Prompt yang digunakan untuk membangun website dengan Hermes
```

## 6. Pengembangan Selanjutnya

- Menambah peta interaktif lokasi titik sampah liar
- Menyimpan laporan ke database agar dapat dilihat bersama
- Menambah fitur AI pengenal jenis sampah dari foto (klasifikasi gambar)
