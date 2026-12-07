# Simulasi Dispersi Gas Beracun (Manajemen Keselamatan Proses)

Tugas Pengganti UAS – Pemodelan Berbasis Python di Google Colab.
Pendekatan: **First Principle Model** (gas ideal, kekekalan massa, Gaussian plume) + **Machine Learning** (neural network surrogate).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/johanfrohmawan/Simulasi-Dispersi-Gas-Beracun/blob/main/Simulasi_Dispersi_Gas_H2S.ipynb)

## Latar belakang & tujuan
Pelepasan gas beracun (contoh: H₂S) di fasilitas proses perlu dinilai jarak bahayanya. Proyek ini menghitung konsentrasi dengan model fisika, lalu melatih surrogate ML agar ribuan skenario cuaca dapat dievaluasi cepat untuk analisis risiko.

## Struktur repositori
```
├── Simulasi_Dispersi_Gas_H2S.ipynb   # notebook utama (Run All)
├── h2s_kelas_d.png                   # peta sebaran H2S, kelas stabilitas D
├── surrogate_vs_fisika.png           # perbandingan surrogate ML vs model fisika
└── README.md
```
Data tidak perlu diunduh: notebook membangkitkan 20.000 skenario sintetis sendiri dari model fisika (seed tetap, sehingga reproducible).

## Cara menjalankan (reproducible)
1. Klik badge **Open in Colab** di atas.
2. Pilih menu `Runtime > Run all` (Jalankan semua). Tidak ada path lokal yang perlu diubah.
3. Ubah `CONFIG` untuk skenario lain (bahan, laju emisi, angin, stabilitas atmosfer).

## Metode
| Tahap | Isi |
|---|---|
| Fisika | Gaussian plume + sigma Briggs, konversi g/m³ → ppm (gas ideal) |
| Validasi | Kekekalan massa (galat ~0%), uji konsistensi Q×2 dan u×2 pada model ML |
| ML | MLP (scikit-learn) pada 20.000 skenario Latin Hypercube, R² ≈ 0,997 |
| Aplikasi PSM | Jarak bahaya vs REL/OSHA/IDLH, peta plume, peluang melampaui ambang |

## Hasil
**Peta konsentrasi H₂S di permukaan (kelas stabilitas D)**

![Peta sebaran H2S kelas D](h2s_kelas_d.png)

**Surrogate ML vs model fisika (parity plot)**

![Surrogate vs model fisika](surrogate_vs_fisika.png)

Tabel jarak bahaya per kelas stabilitas dan peluang melampaui ambang dapat dilihat pada output notebook.

## Batasan
Untuk edukasi/penapisan awal. Tidak memodelkan plume rise, gas berat, topografi, bangunan, atau arah angin. Verifikasi nilai ambang dengan SDS/regulasi setempat.

## Referensi
- Turner, D.B. (1994). *Workbook of Atmospheric Dispersion Estimates*. CRC Press.
- Briggs, G.A. (1973). *Diffusion Estimation for Small Emissions*. NOAA ATDL No. 79.
- Crowl, D.A. & Louvar, J.F. *Chemical Process Safety: Fundamentals with Applications*.
- CCPS. *Guidelines for Chemical Process Quantitative Risk Analysis*.
- NIOSH. *Pocket Guide to Chemical Hazards*.
- Raissi et al. (2019). Physics-informed neural networks. *J. Comput. Phys.* 378.
- Pedregosa et al. (2011). Scikit-learn. *JMLR* 12.
- Inspirasi: https://github.com/riezqa/3DGasDispersionModel

## Penulis
Johan F. Rohmawan / 2506564172 / Analisa Data Dalam Keselamatan Proses – Ir. Riezqa Andika, S.T., Ph.D.
