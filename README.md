# UMKM-laundry-dashboard
Proyek UAS mata kuliah Business Intelligence &amp; Data Warehousing: dashboard Power BI (DAX), analisis loyalitas pelanggan, dan prediksi omset &amp; churn dengan python untuk UMKM laundry


![Dashboard](screenshots/1_ringkasan.png)

## 1. Executive Summary

Proyek ini menganalisis data transaksi sebuah UMKM laundry pada periode Agustus-Oktober 2026 dengan total transaksi sebanyak 1.616 dan total pelanggan aktif sebanyak 368

Tiga temuan utama:
- **Pelanggan pengguna antar-jemput lebih loyal.** 38,4% dari mereka tergolong loyal aktif, dibanding 12,9% pada pelanggan yang tidak memakai layanan itu.
- **Pelanggan yang nota pertamanya dijemput lebih sering kembali** (87,4% vs 58,2%).
- **Prediksi omset 30 hari ke depan sekitar Rp33,9 juta**, dan **131 dari 368 pelanggan** berisiko tinggi berhenti datang.

## 2. Business Problem

Pemilik UMKM laundry mencatat transaksi setiap hari, tetapi belum punya gambaran yang jelas tentang:
1. Bagaimana kinerja penjualan berubah dari bulan ke bulan.
2. Pelanggan mana yang setia dan mana yang cenderung berhenti datang.
3. Apakah layanan antar-jemput benar-benar berkaitan dengan loyalitas pelanggan.
4. Berapa omset yang kemungkinan didapat bulan depan.

## 3. Methodology

**Data.** Enam tabel CSV: transaksi, detail transaksi, produk, pelanggan, antar, dan jemput (Agustus–Oktober 2026).

**Pengolahan dan model data (Power BI).**
- Power Query untuk menggabungkan tabel dan merapikan kolom.
- Relasi antar tabel, tabel kalender, serta measure DAX untuk pendapatan, pertumbuhan, retensi, loyalitas, dan indikator antar-jemput.

**Dashboard.** Halaman ringkasan, pelanggan dan waktu, antar-jemput vs loyalitas, dan prediksi.

**Prediksi (Python, `model/model.ipynb`).**
- *Omset:* Ridge Regression dengan fitur kalender dan riwayat omset, divalidasi dengan *rolling-origin* (3 lipatan × 14 hari), lalu prediksi rekursif 30 hari.
- *Churn:* pelanggan dianggap churn jika tidak bertransaksi dalam 30 hari berikutnya. Fitur berupa recency, frequency, dan monetary, dengan pembagian data berurutan waktu. Model terpilih: Gradient Boosting.

| Model omset | Selisih rata-rata harian |
|---|---|
| Ridge (dipakai) | Rp327.802 |
| Rata-rata 7 hari | Rp335.609 |
| Tebakan naif | Rp520.287 |

| Model churn | AUC |
|---|---|
| Gradient Boosting (dipakai) | 0,805 |
| Logistic Regression | 0,779 |
| Aturan recency | 0,779 |

## 4. Skills

| Bidang | Yang dipakai |
|---|---|
| Business Intelligence | Power BI, dashboard multi-halaman, desain visual |
| Data Modeling | Power Query, relasi tabel, tabel kalender |
| Analitik | DAX (retensi, loyalitas, pertumbuhan, segmentasi) |
| Machine Learning | Python, pandas, scikit-learn, validasi time series |
| Komunikasi | Insight dan rekomendasi bisnis untuk pemilik UMKM |

## 5. Results & Business Recommendation

### Hasil
- **Kinerja penjualan:** pendapatan bulanan Agustus Rp33,7 juta, September Rp33,2 juta (−1,5%), Oktober Rp38,5 juta (+16,0%). Retensi pelanggan naik dari 56,9% (September) ke 66,5% (Oktober).
- **Antar-jemput:** 190 dari 368 pelanggan memakai layanan ini dan menyumbang 75,6% pendapatan.
- **Prediksi omset:** sekitar Rp33,9 juta untuk 30 hari ke depan, sekitar 7,3% di bawah 30 hari terakhir (Rp36,6 juta).
- **Churn:** 131 pelanggan berisiko tinggi, 86 sedang, 151 rendah. Pelanggan berisiko tinggi mewakili Rp10,3 juta (9,8%) pendapatan. Sebagian besar adalah pelanggan yang hanya datang sekali (111 dari 146).

### Rekomendasi
1. **Tawarkan antar-jemput sejak transaksi pertama.** Pelanggan yang nota pertamanya dijemput lebih sering kembali. Coba uji dengan promo ongkos jemput gratis untuk pelanggan baru.
2. **Hubungi pelanggan berisiko tinggi.** Gunakan daftar risiko churn di dashboard untuk mengirim pesan pengingat atau diskon kembali.
3. **Fokus pada pelanggan sekali datang.** Mereka kelompok terbesar yang berisiko hilang, jadi beri alasan untuk datang kedua kali, misalnya kartu stempel atau diskon kunjungan berikutnya.
4. **Pakai prediksi untuk perencanaan.** Sesuaikan jumlah tenaga dan bahan dengan perkiraan omset, sambil mengingat rentang ketidakpastiannya.

## 6. Keterbatasan

- Data hanya **3 bulan**, jadi pola musiman belum bisa dipelajari dan prediksi bersifat awal.
- Selisih akurasi model omset terhadap rata-rata 7 hari sederhana kecil.
- Hubungan antar-jemput dan loyalitas adalah **korelasi**, bukan bukti sebab-akibat. Pelanggan yang sudah setia mungkin memang lebih sering memakai antar-jemput.
- Model churn mendefinisikan churn sebagai "tidak bertransaksi 30 hari", yang belum tentu sama dengan pelanggan benar-benar berhenti.

## 7. Next Steps

- Kumpulkan data lebih panjang (minimal 12 bulan) agar pola musiman terbaca.
- Latih ulang model setiap bulan dan bandingkan prediksi dengan omset aktual.
- Uji rekomendasi (misalnya promo jemput pertama) lalu ukur dampaknya pada tingkat kembali.
- Otomatiskan pembaruan data ke dashboard.
- Tambahkan informasi biaya agar bisa menghitung laba, bukan hanya omset.

## Isi Repositori

| Folder / File | Keterangan |
|---|---|
| `powerbi/` | File Power BI berisi model data, measure DAX, dan dashboard |
| `model/model.ipynb` | Notebook prediksi omset dan churn |
| `screenshots/` | Tangkapan layar dashboard |

## Cara Menjalankan

**Dashboard:** buka file `.pbix` di Power BI Desktop. Jika diminta, arahkan sumber data ke folder dataset di komputer Anda (Transform data → Data source settings).

**Model:**
```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook model/model.ipynb
```
Ubah variabel `FOLDER` di notebook agar menunjuk ke folder dataset. Hasilnya dua file CSV (prediksi omset dan risiko churn) yang dibaca oleh dashboard.




