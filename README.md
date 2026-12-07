# Simulasi Dispersi Gas Beracun + Surrogate Machine Learning (Manajemen Keselamatan Proses)

Tugas Pengganti UAS – Pemodelan Berbasis Python di Google Colab.
Pendekatan: **First Principle Model** (gas ideal, kekekalan massa, Gaussian plume) + **Machine Learning** (neural network surrogate).

[![Open In Colab](https://colab.research.google.com/drive/1eV9eQDDscZ3QbJSBkEU_LaHID1wrAbS_#scrollTo=K-mlDRpYOXqP](https://github.com/johanfrohmawan/Simulasi-Dispersi-Gas-Beracun-Surrogate-Machine-Learning/blob/main/Simulasi_Dispersi_Gas_H2S.ipynb)



## Latar belakang & tujuan
Pelepasan gas beracun (contoh: H₂S) di fasilitas proses perlu dinilai jarak bahayanya. Proyek ini menghitung konsentrasi
dengan model fisika, lalu melatih surrogate ML agar ribuan skenario cuaca dapat dievaluasi cepat untuk analisis risiko.

## Struktur repositori
```
├── Simulasi_Dispersi_Gas_H2S.ipynb   # notebook utama (Run All)
└── README.md
```

## Cara menjalankan (reproducible)
1. Klik badge **Open in Colab** (ganti `johanfrohmawan/Simulasi Dispersi Gas Beracun + Surrogate Machine Learning (Manajemen Keselamatan Proses`)
2. `Runtime > Run all`
3. Ubah `CONFIG` untuk skenario lain (bahan, laju emisi, angin, stabilitas atmosfer)

## Metode
| Tahap | Isi |
|---|---|
| Fisika | Gaussian plume + sigma Briggs, konversi g/m³→ppm (gas ideal) |
| Validasi | Kekekalan massa (galat ~0%), uji konsistensi Q×2 dan u×2 pada model ML |
| ML | MLP (scikit-learn) pada 20.000 skenario Latin Hypercube, R² ≈ 0,997 |
| Aplikasi PSM | Jarak bahaya vs REL/OSHA/IDLH, peta plume, peluang melampaui ambang |

## Hasil
Menambahkan gambar `Surrogate vs model fisika.png` dan `H2S, kelas D.png` serta tabel jarak bahaya dari notebook.

## Batasan
Untuk edukasi/penapisan awal. Tidak memodelkan plume rise, gas berat, topografi, bangunan, atau arah angin.
Verifikasi ambang dengan SDS/regulasi setempat.

## Referensi
- Turner, D.B. (1994). *Workbook of Atmospheric Dispersion Estimates*. CRC Press.
- Briggs, G.A. (1973). *Diffusion Estimation for Small Emissions*. NOAA ATDL No. 79.
- Crowl, D.A. & Louvar, J.F. *Chemical Process Safety: Fundamentals with Applications*.
- CCPS. *Guidelines for Chemical Process Quantitative Risk Analysis*.
- NIOSH. *Pocket Guide to Chemical Hazards*.
- Raissi et al. (2019). Physics-informed neural networks. *J. Comput. Phys.* 378.
- Pedregosa et al. (2011). Scikit-learn. *JMLR* 12.
- Inspirasi: github.com/riezqa/3DGasDispersionModel

## Penulis
Johan F. Rohmawan / 2506564172 / Analisa Data Dalam Keselamatan Proses – Ir. Riezqa Andika, S.T., Ph.D.
