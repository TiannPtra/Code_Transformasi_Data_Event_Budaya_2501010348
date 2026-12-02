[README (1).md](https://github.com/user-attachments/files/35743007/README.1.md)
# Transformasi Data Event Budaya Bali

Proyek praktikum **Pertemuan 9 — Transformasi Data** pada mata kuliah **BIFP-243 Akuisisi dan Manajemen Data**, Program Studi Informatika INSTIKI.

Notebook ini mengubah data tiket event budaya Bali yang sudah bersih (*interim*) menjadi data yang siap dianalisis (*processed*): menormalisasi kategori, mem-parsing tanggal, merapikan teks komentar, membuat fitur turunan, mengubah format wide ↔ long, dan melakukan scaling. Setiap keputusan transformasi didokumentasikan dalam berkas JSON agar dapat diulang.

> **Catatan:** data yang dipakai adalah **data contoh fiktif** untuk keperluan praktikum dan tidak memuat data pribadi.

- **Sub-CPMK:** SubCPMK-243-06-17-03 — mentransformasi data (normalisasi kategori, parsing tanggal, text normalization, derived feature)
- **Penulis:** _isi nama_ · **NIM:** _isi NIM_

---

## Daftar Isi

1. [Dataset](#dataset)
2. [Struktur Folder](#struktur-folder)
3. [Cara Menjalankan](#cara-menjalankan)
4. [Alur Transformasi](#alur-transformasi)
5. [Hasil Utama](#hasil-utama)
6. [Keluaran](#keluaran)
7. [Keterbatasan dan Asumsi](#keterbatasan-dan-asumsi)
8. [Etika dan Privasi](#etika-dan-privasi)

---

## Dataset

**Berkas:** `data/interim/event_budaya_bersih.csv` · **150 baris × 10 kolom** · periode 1 Maret – 26 Agustus 2026

| Kolom | Tipe awal | Keterangan |
|---|---|---|
| `id_tiket` | teks | pengenal unik tiket (TK1000, TK1001, ...) |
| `tanggal_event` | teks | **dua format campuran**: `YYYY-MM-DD` dan `DD/MM/YYYY` |
| `nama_event` | teks | 5 event: Pesta Kesenian Bali, Ubud Writers Festival, Festival Seni Badung, Festival Layang-Layang, Sanur Village Festival |
| `kabupaten` | teks | Denpasar, Gianyar, Badung |
| `jenis_tiket` | teks | 8 ejaan berbeda (`vip `, `REGULER`, `Student`, ...) |
| `asal_pengunjung` | teks | 6 ejaan berbeda (`WNA`, `Turis Asing`, `lokal`, `domestik `, ...) |
| `jumlah_tiket` | int | 1–8 tiket per transaksi |
| `harga_satuan` | int | Rp 50.000 – Rp 250.000 |
| `durasi_menit` | int | 50–237 menit |
| `komentar` | teks | komentar bebas dengan huruf kapital, tanda baca, dan emotikon |

Data ini "bersih" dalam arti tidak ada nilai kosong atau duplikat, tetapi **belum siap dianalisis** karena masalah format di atas. Itulah yang diselesaikan pada tahap transformasi.

## Struktur Folder

```
proyek_event_budaya/
├── data/
│   ├── raw/                 # data mentah (read-only, tidak disentuh)
│   ├── interim/             # hasil cleaning -> INPUT notebook
│   │   └── event_budaya_bersih.csv
│   └── processed/           # hasil transformasi -> OUTPUT
├── docs/                    # mapping, parameter scaler, catatan transformasi
├── reports/
│   └── figures/             # grafik
├── notebooks/
│   └── Pertemuan09_Transformasi_Data_EventBudaya.ipynb
├── requirements.txt
└── README.md
```

Alur data: `raw` → *cleaning* → `interim` → **transformasi (repo ini)** → `processed`. Folder `data/raw` tidak ditimpa sama sekali.

## Cara Menjalankan

**Lokal**

```bash
git clone <url-repo-anda>
cd proyek_event_budaya
pip install -r requirements.txt
jupyter notebook notebooks/Pertemuan09_Transformasi_Data_EventBudaya.ipynb
```

Lalu pilih **Run All**. Notebook dapat dijalankan dari folder proyek maupun dari folder `notebooks/`; ia mencari folder `data/` secara otomatis dan membuat folder keluaran yang belum ada.

**Google Colab**

1. Unggah folder proyek (atau ekstrak ZIP) ke Colab / Google Drive.
2. Pastikan `event_budaya_bersih.csv` berada di `data/interim/` relatif terhadap lokasi kerja notebook.
3. Jalankan semua sel.

Jika berkas input tidak ditemukan, notebook menampilkan pesan galat yang menunjukkan lokasi yang diharapkan.

> Diuji dengan Python 3, pandas 3.0.6, numpy 2.5.4, dan matplotlib 3.11.2. Penyimpanan Parquet bersifat opsional (butuh `pyarrow`); bila tidak terpasang, langkah ini dilewati tanpa menghentikan notebook.

## Alur Transformasi

| Langkah | Isi | Teknik |
|---|---|---|
| 1 | Persiapan pustaka dan struktur folder | `pathlib`, deteksi folder proyek otomatis |
| 2 | Normalisasi kategori | mapping eksplisit, `str.strip()`, label `Tidak Diketahui`, `crosstab` audit, tipe `category` |
| 3 | Parsing tanggal dan komponen waktu | format eksplisit per pola, komponen tanggal, *high season*, libur nasional, hari raya Bali |
| 4 | Normalisasi teks komentar | *case folding*, hapus tanda baca, stopword, sentimen berbasis kamus |
| 5 | Fitur turunan | rasio, binning, rolling mean, selisih, kumulatif |
| 6 | Reshape wide ↔ long | `pivot_table`, `melt`, `assert` konsistensi total |
| 7 | Scaling | min-max vs z-score, simulasi pencegahan *data leakage* |
| 8 | Etika | k-anonymity pada beberapa tingkat generalisasi |
| 9 | Penyimpanan | CSV, (opsional) Parquet, `catatan_transformasi.json` |

### Normalisasi kategori

| Kolom | Sebelum | Sesudah | Distribusi |
|---|---|---|---|
| `jenis_tiket` | 8 ejaan | 3 kategori | Reguler 60 · Pelajar 50 · VIP 40 |
| `asal_pengunjung` | 6 ejaan | 2 kategori | Mancanegara 83 · Domestik 67 |

Tanpa mapping, nilai seperti `vip ` (dengan spasi) dan `VIP` terhitung sebagai dua kategori berbeda. Seluruh aturan disimpan di `docs/mapping_kategori.json`, termasuk asumsinya. Nilai di luar mapping tidak dibuang, tetapi diberi label `Tidak Diketahui` agar terlihat, dan notebook memverifikasi bahwa tidak ada yang jatuh ke label tersebut pada data ini.

### Parsing tanggal

Dari 150 baris, 101 memakai `YYYY-MM-DD` dan 49 memakai `DD/MM/YYYY`. Urutan hari/bulan dibuktikan lewat kode: bagian pertama bisa bernilai hingga 29, sedangkan bagian kedua maksimal 8, sehingga formatnya pasti DD/MM. Tidak ada tanggal yang gagal di-parse.

### Fitur turunan

| Kelompok | Fitur |
|---|---|
| Nilai transaksi | `pendapatan`, `pendapatan_per_menit`, `pendapatan_kumulatif` |
| Binning | `segmen_grup`, `segmen_durasi`, `segmen_harga` |
| Deret waktu | `tiket_hari_itu`, `tiket_ma7`, `delta_tiket` |
| Tanggal & kalender | `hari`, `minggu_ke`, `akhir_pekan`, `high_season`, `libur_nasional`, `hari_raya_bali`, `hari_libur` |
| Teks | `komentar_bersih`, `komentar_token`, `jumlah_kata`, `sentimen_komentar`, `ada_emotikon_sedih` |
| Scaling | `pendapatan_minmax`, `pendapatan_z`, `durasi_menit_minmax`, `durasi_menit_z` |

Rata-rata bergerak 7 hari dihitung pada **total tiket per hari kalender** (hari tanpa transaksi dihitung 0), bukan per baris, karena satu hari bisa memuat beberapa transaksi atau tidak ada sama sekali.

## Hasil Utama

- Dataset bertambah dari **10 menjadi 42 kolom** dengan jumlah baris tetap **150**.
- Total **643 tiket** terjual dengan total pendapatan **Rp 81.775.000**.
- Pendapatan terbesar berasal dari **Festival Layang-Layang** (Rp 21.975.000), disusul Pesta Kesenian Bali (Rp 19.575.000).
- Sebanyak **33,3%** transaksi terjadi pada akhir pekan.
- `pendapatan` condong ke kanan (skewness ≈ 1,51), sehingga z-score lebih mudah dipakai untuk mendeteksi transaksi tidak biasa dibanding min-max.

### Tren tiket harian

![Tren tiket harian](reports/figures/tren_tiket_ma7.png)

### Perbandingan scaling

![Perbandingan scaling pendapatan](reports/figures/scaling_pendapatan.png)

Bentuk sebaran tidak berubah; scaling hanya mengubah skala sumbu.

## Keluaran

| Lokasi | Berkas | Isi |
|---|---|---|
| `data/processed/` | `event_budaya_transformed.csv` | data lengkap hasil transformasi (150 × 42) |
| | `event_budaya_wide.csv` | tiket per event × asal pengunjung (format wide) |
| | `event_budaya_long.csv` | data yang sama dalam format long |
| | `pendapatan_bulan_jenis_wide.csv` | pendapatan per bulan × jenis tiket |
| `docs/` | `mapping_kategori.json` | aturan mapping dan asumsinya |
| | `scaler_params.json` | parameter min, max, mean, std untuk dipakai ulang |
| | `catatan_transformasi.json` | ringkasan: sumber, jumlah baris/kolom, kolom baru, langkah |
| `reports/figures/` | `tren_tiket_ma7.png`, `scaling_pendapatan.png` | grafik |

**Wide vs long.** Format *wide* cocok untuk laporan dan tabel ringkas yang dibaca manusia. Format *long* cocok untuk `groupby`, filter, dan grafik berkelompok. Kedua format berisi informasi yang sama; notebook membuktikannya dengan `assert` pada total tiket.

## Keterbatasan dan Asumsi

- **Asumsi mapping:** `Student` dianggap sama dengan `Pelajar`; `lokal` dianggap `Domestik`; `WNA` dan `Turis Asing` dianggap `Mancanegara`.
- **Daftar hari libur ringkas.** Hanya hari libur nasional dan hari raya Bali yang jatuh pada periode data dan telah diperiksa terhadap kalender 2026. Lengkapi sesuai kebutuhan dari kalender resmi (SKB 3 Menteri).
- **Sentimen sederhana.** Berbasis kamus kata tanpa memahami negasi atau bentuk kata (stemming). Komentar pada data hanya terdiri dari 5 kalimat berbeda, sehingga distribusi sentimen per event **tidak boleh ditafsirkan sebagai temuan nyata**.
- **Data kecil.** Hanya 150 baris dengan sekitar 100 hari bertransaksi dari 179 hari; rata-rata bergerak 7 hari cukup berfluktuasi.
- **Hari tanpa transaksi dihitung 0** pada deret harian. Pada data sungguhan, bedakan "tidak ada penjualan" dari "data tidak tercatat".

## Etika dan Privasi

Notebook menghitung **k-anonymity** pada beberapa kombinasi *quasi-identifier*:

| Kombinasi kolom | k minimum | Baris berisiko (k < 3) |
|---|---|---|
| tanggal + event + asal | 1 | 150 |
| minggu + event + asal | 1 | 140 |
| bulan + event + asal | 1 | 43 |
| bulan + kabupaten + asal | 1 | 19 |

Generalisasi (tanggal → minggu → bulan → kabupaten) mengurangi baris berisiko secara bertahap, tetapi pada data sekecil ini belum cukup untuk membuat `k` minimum melebihi 1. Jika dataset serupa berisi **data pembeli sungguhan**, hapus `id_tiket` dan komentar bebas, serta pertimbangkan agregasi yang lebih kasar sebelum membagikan data (UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi).

Ketentuan praktikum yang dipenuhi: notebook dijalankan dari awal sampai akhir dengan output tersimpan, tidak ada API key, dan `data/raw` tidak ditimpa.

## Lisensi

Belum ditentukan. Tambahkan berkas `LICENSE` sesuai kebutuhan. Data bersifat fiktif dan hanya untuk keperluan pembelajaran.
