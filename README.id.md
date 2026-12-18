# Credit Risk: Approval Cutoff

[English](README.md) | Bahasa Indonesia

Pengajuan pinjaman mana yang sebaiknya disetujui, dan apa dampak tiap batas skor terhadap tingkat persetujuan, tingkat gagal bayar, dan keuntungan?

**Tools:** Python (pandas, scikit-learn, matplotlib), Jupyter  
**Data:** [Home Credit Default Risk](https://www.kaggle.com/competitions/home-credit-default-risk), Kaggle, 307.511 pengajuan pinjaman (asli, dianonimkan)

## Temuan

Di data uji (61.503 pengajuan), kalau semua pengajuan disetujui, tingkat gagal bayarnya 8,1%.

| Batas skor | Disetujui | Gagal bayar dari yang disetujui | Gagal bayar yang tertolak | Nasabah baik yang tertolak |
|---|---|---|---|---|
| Tanpa batas | 100% | 8,1% | 0% | 0% |
| 520 | 95,9% | 7,0% | 17,3% | 3,0% |
| **530** | **91,4%** | **6,3%** | **29,0%** | **6,8%** |
| 540 | 84,3% | 5,5% | 42,9% | 13,3% |
| 550 | 74,2% | 4,7% | 57,2% | 23,0% |

- Dengan asumsi keuntungan saya (pinjaman lancar menghasilkan 15% dari nilai pinjaman, pinjaman gagal bayar rugi 60%), **batas 530 memberi keuntungan tertinggi, 4,4% lebih besar daripada menyetujui semua**.
- Batas terbaik bergeser mengikuti besar kerugian: 520 kalau rugi 40%, 540 kalau rugi 80%.
- Tiga skor eksternal paling bisa membedakan risiko: 16% gagal bayar di seperlima terendah skor 3, dan 3% di seperlima tertinggi.
- Nasabah muda dan pinjaman yang lebih besar dari harga barang lebih berisiko.
- Menurut jenis pekerjaan, karyawan (working) paling sering gagal bayar (9,6%), pensiunan paling jarang (5,4%).

![Default drivers](images/default-drivers.png)

![Cutoff](images/cutoff.png)

## Pendekatan

1. **Cek data:** nilai kosong, angka pengganti 365.243 hari masa kerja (55.374 baris, hampir semuanya pensiunan), 4 baris dengan gender `XNA`, dan satu pendapatan 117 juta.
2. **Fitur:** 15 fitur seperti skor eksternal, umur, lama bekerja, rasio pinjaman terhadap harga barang, dan rasio cicilan terhadap pendapatan. Gender dan status keluarga sengaja tidak dipakai.
3. **Model:** logistic regression (AUC 0,743, Gini 0,49). Gradient boosting hanya sedikit lebih baik (AUC 0,749), jadi model yang lebih sederhana dipakai karena tiap bobotnya bisa dijelaskan.
4. **Skor:** 600 poin = peluang 50 lancar banding 1 gagal bayar, dan tiap tambahan 20 poin melipatgandakan peluang itu.
5. **Batas skor:** tingkat persetujuan, gagal bayar, dan keuntungan untuk batas 490 sampai 600.

## Keterbatasan

- Hanya tabel pengajuan yang dipakai, tanpa riwayat biro kredit atau pengajuan sebelumnya.
- Data hanya berisi pinjaman yang disetujui, jadi model tidak pernah melihat nasabah yang dulu ditolak.
- Tidak ada tanggal pengajuan, jadi data uji diambil acak 20%, bukan periode berikutnya.
- Margin dan tingkat kerugian adalah asumsi.

## Isi repositori

| File | Isi |
|---|---|
| `credit_risk.ipynb` | Analisis lengkap |
| `output/cutoff_table.csv` | Hasil per batas skor |
| `images/` | Grafik |

## Cara menjalankan

Data tidak disertakan di repo ini (aturan kompetisi Kaggle). Unduh `application_train.csv` dari halaman kompetisi dan taruh file zip-nya di folder `Dataset/`.

```
pip install -r requirements.txt
jupyter notebook credit_risk.ipynb
```

## Penulis

Reza Luthfi Akbar, [rezaluthfi.space](https://rezaluthfi.space)
