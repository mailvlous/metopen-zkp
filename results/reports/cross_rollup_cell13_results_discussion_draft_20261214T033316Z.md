# BAB IV — HASIL DAN PEMBAHASAN (DRAF BERBASIS OUTPUT CELL 07–13)

> **Status dokumen:** draf otomatis dari output analisis. Periksa kembali kesesuaian istilah, format pedoman kampus, serta narasi metodologi sebelum dimasukkan ke naskah final. Periode observasi: 1 September 2026 sampai 30 November 2026 (UTC).

## 4.1 Ikhtisar hasil dan cakupan data

Penelitian ini menganalisis biaya settlement Ethereum L1 dan karakteristik lifecycle native pada Scroll, Linea, Starknet, dan ZKsync Era. Cohort canonical terdiri atas **20,794 receipt unik**. Harmonisasi Cell 08B menghasilkan rekonsiliasi jumlah receipt dan biaya secara tepat untuk keempat rollup. Total biaya settlement seluruh cohort adalah **4.828026409152 ETH**, yang terdiri atas execution fee sebesar **4.778800322847 ETH** dan blob fee sebesar **0.049226086304 ETH**.

Seluruh biaya dipertahankan dalam integer wei pada tahap accounting. Konversi ETH hanya dilakukan untuk penyajian. Analisis inferensial lintas-rollup tidak dipaksakan ketika unit native, cakupan receipt, endpoint lifecycle, atau denominator workload tidak sebanding.

## 4.2 RQ1 — Besaran dan komposisi biaya settlement

### 4.2.1 Biaya settlement per rollup

| Rollup | Receipt | Total biaya (ETH) | Execution share (%) | Blob share (%) |
|---|---|---|---|---|
| linea | 1344 | 0.291121403481 | 98.864 | 1.136 |
| scroll | 2818 | 1.687249702488 | 99.552 | 0.448 |
| starknet | 3541 | 1.374190476065 | 98.100 | 1.900 |
| zksync | 13091 | 1.475464827118 | 99.170 | 0.830 |

Secara agregat, execution fee membentuk sekitar **98.9804%** dari total settlement fee, sedangkan blob fee membentuk sekitar **1.0196%**. Temuan ini menggambarkan komposisi biaya pada receipt cohort yang diamati, bukan perbandingan efisiensi kausal antar-rollup.

### 4.2.2 Normalisasi biaya per transaksi L2

| Rollup | L2 transactions | Fee per observed L2 tx (ETH) | Status denominator |
|---|---|---|---|
| linea | Tidak tersedia | — | UNAVAILABLE_IN_AUDITED_SOURCES |
| scroll | 1.442.744 | 0.000001169472687107 | AVAILABLE_IN_AUDITED_SOURCE |
| starknet | 15.402 | 0.000089221560580781 | OBSERVED_DENOMINATOR_WITH_751_ZERO_COUNT_UNITS_REVIEW |
| zksync | 1.627.666 | 0.000000906491151820 | AVAILABLE_IN_AUDITED_SOURCE |

Normalisasi per L2 transaction hanya dilaporkan ketika denominator tersedia dan dapat ditelusuri. Scroll menggunakan jumlah transaksi L2 yang tercakup pada bundle. ZKsync menggunakan jumlah transaksi L2 dari seluruh 4.384 batch dalam periode, termasuk batch dengan lifecycle parsial. Linea tidak memiliki denominator transaksi L2 yang terverifikasi; jumlah 858.650 merupakan L2 blocks dan tidak digunakan sebagai pengganti transaksi. Starknet memiliki 15.402 transaksi teramati pada pemetaan state-update, tetapi 751 native unit mempunyai hitungan nol. Oleh karena itu, denominator Starknet harus dijelaskan sebagai **observed mapped transaction count**, bukan otomatis sebagai jumlah lengkap seluruh transaksi rollup selama periode.

### 4.2.3 Keterbatasan verifikasi komponen blob fee

Cell 07 memvalidasi formula biaya untuk seluruh 20.794 receipt. Pemeriksaan ulang raw field pada Cell 09 dapat dilakukan pada 20.122 baris; 672 baris Linea memiliki metadata `blob_gas_used` kosong dengan audited blob fee nol. Tidak ada positive blob fee yang kekurangan raw field dan tidak ada formula mismatch pada baris yang dapat dihitung ulang. Karena itu, komponen biaya cohort dipertahankan dengan provenance Cell 07, sedangkan pemeriksaan raw-field Cell 09 dinyatakan parsial.

## 4.3 RQ2 — Karakteristik distribusi native lifecycle latency

### 4.3.1 Statistik deskriptif

| Rollup | Endpoint | n | Mean (jam) | Median (jam) | P95 (jam) |
|---|---|---|---|---|---|
| linea | submission_to_finalization | 672 | 0.391 | 0.007 | 0.010 |
| scroll | commit_to_finalize | 1409 | 0.132 | 0.073 | 0.297 |
| zksync | commit_to_execute | 4330 | 15.801 | 24.253 | 24.383 |
| zksync | commit_to_prove | 4330 | 0.637 | 0.520 | 1.570 |
| zksync | prove_to_execute | 4330 | 15.164 | 23.235 | 24.110 |

Endpoint di atas mempunyai semantik protokol yang berbeda. Scroll mengukur Commit-to-Finalize pada bundle, Linea mengukur Submission-to-Finalization pada shnarf, sedangkan ZKsync mengukur segmen lifecycle batch. Median endpoint tersebut tidak boleh disusun sebagai peringkat efisiensi lintas-protokol tanpa penyelarasan semantik tambahan.

Endpoint L2-block-to-L1-StateUpdate Starknet tidak dihitung karena sumber yang diaudit tidak menyediakan field timestamp L2 block yang teridentifikasi secara eksplisit. Timestamp receipt L1 saja tidak cukup untuk membentuk interval lifecycle.

### 4.3.2 Perbandingan pasangan stage ZKsync

Pada 4.330 batch dengan tiga stage lengkap, selisih durasi berpasangan Prove-to-Execute dikurangi Commit-to-Prove memiliki rata-rata **52,298.16 detik** dan median **79,806.00 detik**. Interval bootstrap 95% untuk rata-rata selisih adalah **[45,006.41, 59,891.48] detik**. Uji berpasangan dengan standard error cluster menurut tanggal commit menghasilkan p-value mentah **4.3166e-43**, p-value Holm dalam keluarga **4.3166e-43**, dan p-value Holm global **6.4750e-42**.

Satu pengamatan Prove-to-Execute bernilai nol dipertahankan karena timestamp awal dan akhir sama pada resolusi pencatatan. Nilai ini tidak ditafsirkan sebagai bukti bahwa waktu elapsed wall-clock secara fisik benar-benar nol.

## 4.4 RQ3 — Hubungan workload, Data Availability, biaya, dan latency

### 4.4.1 Spesifikasi model

Model eksploratori Cell 11C menggunakan natural logarithm pada outcome biaya atau latency, prediktor kontinu yang distandardisasi dalam masing-masing rollup, kontrol gas-weighted mean L1 `baseFeePerGas`, fixed effect bulan UTC, serta standard error cluster-robust menurut tanggal UTC. Outcome fee-per-transaction tidak digunakan sebagai outcome utama karena transaction count merupakan denominator outcome tersebut sekaligus prediktor workload, sehingga berpotensi menimbulkan mathematical coupling.

### 4.4.2 Keputusan hipotesis formal

| Hipotesis | Rollup | H0 | H1 | β | Efek per 1 SD (%) | p Holm keluarga | p Holm global | Keputusan Holm keluarga | Keputusan Holm global |
|---|---|---|---|---|---|---|---|---|---|
| H3A_SCROLL | scroll | The adjusted workload coefficient is zero for log total settlement fee per native unit. | The adjusted workload coefficient is non-zero for log total settlement fee per native unit. | 0.003324 | 0.33 | 0.706401 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H3A_LINEA | linea | The adjusted workload coefficient is zero for log total settlement fee per native unit. | The adjusted workload coefficient is non-zero for log total settlement fee per native unit. | 0.172939 | 18.88 | 0.000232 | 0.000927 | Tolak H0 | Tolak H0 |
| H3A_STARKNET | starknet | The adjusted workload coefficient is zero for log total settlement fee per native unit. | The adjusted workload coefficient is non-zero for log total settlement fee per native unit. | 0.144626 | 15.56 | 1.016e-07 | 3.304e-07 | Tolak H0 | Tolak H0 |
| H3A_ZKSYNC | zksync | The adjusted workload coefficient is zero for log total settlement fee per native unit. | The adjusted workload coefficient is non-zero for log total settlement fee per native unit. | -0.005821 | -0.58 | 0.247869 | 0.991476 | Tidak menolak H0 | Tidak menolak H0 |
| H3B_SCROLL | scroll | The adjusted DA-stage blob-gas coefficient is zero for log execution-only settlement fee per native unit. | The adjusted DA-stage blob-gas coefficient is non-zero for log execution-only settlement fee per native unit. | 0.001893 | 0.19 | 0.862595 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H3B_LINEA | linea | The adjusted DA-stage blob-gas coefficient is zero for log execution-only settlement fee per native unit. | The adjusted DA-stage blob-gas coefficient is non-zero for log execution-only settlement fee per native unit. | -0.121745 | -11.46 | 0.009332 | 0.034216 | Tolak H0 | Tolak H0 |
| H3B_STARKNET | starknet | The adjusted DA-stage blob-gas coefficient is zero for log execution-only settlement fee per native unit. | The adjusted DA-stage blob-gas coefficient is non-zero for log execution-only settlement fee per native unit. | -0.148095 | -13.77 | 0.693950 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H3B_ZKSYNC | zksync | The adjusted DA-stage blob-gas coefficient is zero for log execution-only settlement fee per native unit. | The adjusted DA-stage blob-gas coefficient is non-zero for log execution-only settlement fee per native unit. | 0.011373 | 1.14 | 1.826e-08 | 6.391e-08 | Tolak H0 | Tolak H0 |
| H3C_SCROLL | scroll | The adjusted workload coefficient is zero for log native lifecycle latency. | The adjusted workload coefficient is non-zero for log native lifecycle latency. | 0.113933 | 12.07 | 0.044467 | 0.148222 | Tolak H0 | Tidak menolak H0 |
| H3C_LINEA | linea | The adjusted workload coefficient is zero for log native lifecycle latency. | The adjusted workload coefficient is non-zero for log native lifecycle latency. | 0.149868 | 16.17 | 0.135630 | 0.991476 | Tidak menolak H0 | Tidak menolak H0 |
| H3C_ZKSYNC | zksync | The adjusted workload coefficient is zero for log native lifecycle latency. | The adjusted workload coefficient is non-zero for log native lifecycle latency. | 0.034008 | 3.46 | 0.113765 | 0.511943 | Tidak menolak H0 | Tidak menolak H0 |
| H3D_SCROLL | scroll | The adjusted DA-stage blob-gas coefficient is zero for log native lifecycle latency. | The adjusted DA-stage blob-gas coefficient is non-zero for log native lifecycle latency. | 0.039830 | 4.06 | 0.930789 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H3D_LINEA | linea | The adjusted DA-stage blob-gas coefficient is zero for log native lifecycle latency. | The adjusted DA-stage blob-gas coefficient is non-zero for log native lifecycle latency. | -0.082249 | -7.90 | 0.578523 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H3D_ZKSYNC | zksync | The adjusted DA-stage blob-gas coefficient is zero for log native lifecycle latency. | The adjusted DA-stage blob-gas coefficient is non-zero for log native lifecycle latency. | 0.000950 | 0.10 | 0.930789 | 1.000000 | Tidak menolak H0 | Tidak menolak H0 |
| H2A_ZKSYNC_STAGE_MEAN_DIFFERENCE | zksync | The mean paired difference between prove-to-execute and commit-to-prove duration is zero. | The mean paired difference between prove-to-execute and commit-to-prove duration is non-zero. | 52298.156120 | — | 4.317e-43 | 6.475e-42 | Tolak H0 | Tolak H0 |

Dari 15 hipotesis formal, **6** ditolak setelah koreksi Holm dalam keluarga yang telah ditetapkan. Pada pemeriksaan sensitivitas Holm global terhadap seluruh pengujian, **5** tetap ditolak. Keputusan ini didasarkan pada p-value yang disesuaikan, bukan p-value mentah.

Asosiasi workload dengan total settlement cost terdeteksi pada Linea dan Starknet. Interpretasi Linea terbatas pada L2 block count per shnarf, bukan transaksi L2. Asosiasi DA-stage blob gas dengan execution-only fee terdeteksi pada Linea dan ZKsync, tetapi arah asosiasinya berbeda. Temuan ini adalah hubungan observasional setelah kontrol model, bukan bukti bahwa perubahan blob gas menyebabkan perubahan execution fee.

Untuk workload dan lifecycle latency, hipotesis Scroll ditolak pada Holm dalam keluarga, tetapi tidak bertahan pada Holm global. Untuk DA blob gas dan lifecycle latency, tidak ada hipotesis yang ditolak setelah Holm dalam keluarga. Endpoint latency Starknet tidak tersedia sehingga hipotesis terkait tidak diuji.

### 4.4.3 Pemeriksaan base fee dan stabilitas model

Seluruh **10.006 native unit** memiliki coverage base fee 100% setelah 20.047 unique Ethereum L1 block header diperiksa silang terhadap timestamp dan block hash receipt. Ringkasan coverage native-unit dibaca dari artefak descriptive summary Cell 11B, sedangkan validasi pasangan receipt dibaca terpisah dari native-link validation; kedua tabel tidak dipertukarkan. Model Cell 11C yang dapat diestimasi berjumlah 11; model latency Starknet dinyatakan unavailable sesuai keterbatasan endpoint sumber.

Nilai VIF kontinu tertinggi adalah **8.233** pada rollup **scroll**, model **total_settlement_cost**, prediktor **z_ln1p_da_blob_gas**. Nilai tersebut menunjukkan bahwa hubungan antar-prediktor tetap perlu diperhatikan ketika menafsirkan koefisien individual. Khusus Scroll, VIF workload dan DA blob gas berada di sekitar 8, sehingga interpretasi kedua koefisien secara terpisah perlu kehati-hatian.

Base fee adalah kontrol harga yang relevan, tetapi mempunyai hubungan mekanis dengan execution fee melalui formula transaksi L1. Koefisien base fee karenanya tidak ditafsirkan sebagai efek kausal independen.

## 4.5 Ringkasan keputusan hipotesis

- **F1 — Workload vs. total settlement cost:** Linea dan Starknet menolak H0 setelah Holm dalam keluarga.
- **F2 — DA-stage blob gas vs. execution-only fee:** Linea dan ZKsync menolak H0 setelah Holm dalam keluarga.
- **F3 — Workload vs. lifecycle latency:** Scroll menolak H0 setelah Holm dalam keluarga, tetapi tidak pada Holm global.
- **F4 — DA-stage blob gas vs. lifecycle latency:** tidak ada H0 yang ditolak setelah Holm dalam keluarga.
- **F5 — Perbedaan paired lifecycle duration ZKsync:** H0 ditolak; Prove-to-Execute lebih lama daripada Commit-to-Prove dalam cohort yang diamati.

## 4.6 Keterbatasan penelitian

1. Denominator transaksi L2 Linea tidak tersedia pada sumber yang diaudit; jumlah block tidak diperlakukan sebagai transaksi.
2. Starknet mempunyai 751 mapped unit dengan transaction count nol. Unit tersebut dipertahankan, tetapi model workload positif menggunakan 2.790 observasi.
3. Endpoint latency Starknet tidak tersedia karena timestamp L2 yang diperlukan belum teridentifikasi dalam skema sumber terverifikasi.
4. Endpoint native antar-rollup mempunyai semantik berbeda sehingga tidak dilakukan pooled ranking latency.
5. `blob_gas_used` adalah konsumsi blob gas L1, bukan payload bytes atau total ukuran data availability.
6. ZKsync menggunakan 4.384 batch untuk accounting RQ1; 4.330 batch lengkap digunakan untuk lifecycle penuh. Enam batch tanpa blob gas pada DA-stage tidak masuk model biaya Cell 11C yang mensyaratkan data tersebut.
7. Model bersifat observasional. Koefisien dan asosiasi tidak membuktikan kausalitas.
8. Hipotesis formal ditetapkan pada tahap formal testing setelah eksplorasi awal; pengujian tidak boleh disebut prospective preregistration.
9. Periode observasi hanya tiga bulan, sehingga generalisasi ke kondisi jangka panjang perlu dibatasi.

## 4.7 Kesimpulan sementara

Secara keseluruhan, penelitian berhasil membangun accounting biaya settlement berbasis receipt dan menghubungkannya dengan native settlement unit pada empat Ethereum ZK-rollup. Validasi exact fee menunjukkan konsistensi penuh antara receipt-level ledger dan agregasi native unit. Analisis deskriptif memperlihatkan perbedaan komposisi biaya dan distribusi latency antarprotokol, sementara pengujian formal menemukan beberapa asosiasi workload dan DA dengan biaya pada rollup tertentu serta perbedaan durasi antartahap ZKsync. Hasil tersebut harus dibaca bersama keterbatasan denominator, semantik endpoint, coverage metadata, serta sifat observasional desain penelitian.

---

## Catatan sumber artefak

Seluruh tabel di atas dihasilkan dari file CSV/JSON terverifikasi pada folder `quality_assurance`. File `cross_rollup_cell13_evidence_inventory_20261214T033316Z.csv` mencatat nama artefak sumber dan timestamp modifikasinya. Draf ini belum menggantikan pemeriksaan manual terhadap narasi, sitasi literatur, dan pedoman penulisan institusi.
