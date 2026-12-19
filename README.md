# UAS Teknik Optimasi (Kelompok 10)

**Kajian dan Replikasi Metode *Cutting Plane* untuk Optimasi Jumlah Produksi UKM Bakpia Madania**  
Program Studi Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya

## Anggota Kelompok 10
| No | NIM | Nama |
| :-: | :-: | :--- |
| 1 | 23031554068 | Moch. Faiz Febriawan |
| 2 | 23031554108 | Rakan Refaya Dewangga |
| 3 | 23031554164 | M. Raihan Firdaus |
| 4 | 23031554221 | Lofian Rafi Qurrotul Ain |
| 5 | 23031554245 | Muhammad Abdillah Caesar |

## Artikel Rujukan Utama
M. Fausi dan H. P. Lestari, "Penerapan metode *cutting plane* terhadap optimisasi jumlah produksi," *Jurnal Kajian dan Terapan Matematika*, vol. 8, no. 2, hlm. 85-94, Jul. 2022.  
URL: https://journal.student.uny.ac.id/index.php/jktm/article/view/18107

## Daftar Berkas & Lampiran
- [`UAS_TO_Kelompok10.pdf`](./UAS_TO_Kelompok10.pdf): Laporan *Mini Journal Review* final (4 halaman sesuai panduan, 6 referensi IEEE `[1]`-`[6]` dengan tautan aktif, hasil revisi dosen, memuat tautan langsung ke spreadsheet perhitungan manual).
- [`UAS_TO_Kelompok10.ipynb`](./UAS_TO_Kelompok10.ipynb): Kode komputasi Python (relaksasi LP `scipy.optimize.linprog`, verifikasi MILP `scipy.optimize.milp`, implementasi Dual Simpleks + *Gomory Cutting Plane* eksak `fractions.Fraction`, verifikasi baris $s_8$, analisis *what-if*, serta visualisasi irisan 2D potongan $W_1$).
- **Lampiran Perhitungan Manual (Google Sheets):** [Perhitungan Manual Simpleks & Cutting Plane - Kelompok 10](https://docs.google.com/spreadsheets/d/1nde6k6VGEHqSzflswQ9JBBM_XMeL4t0EBHUiXSumzhk/edit) (memuat 5 tab lengkap: `Data`, `Simpleks` Tablo 0-7, `Cut_W1` Tablo 8-9, `Cut_W2_W6` Tablo 10-15, dan `Ringkasan` termasuk verifikasi baris $s_8$).

## Ringkasan Hasil & Verifikasi Utama
| Tahapan / Metode | $(x_1;\ x_2;\ x_3;\ x_4)$ | Laba $Z$ (Rp) | Keterangan |
| :--- | :-: | :-: | :--- |
| Kondisi Awal UKM (Tablo 4) | $(364;\ 170;\ 20;\ 38)$ | 2.174.360 | Layak (sebelum optimasi) |
| Relaksasi LP (Tablo 7 / Tabel 4 Jurnal) | $(364;\ 175{,}25;\ 21;\ 40)$ | 2.223.070 | Pecahan ($x_2$) |
| Setelah Potongan $W_1$ (Tablo 9) | $(364{,}5;\ 175;\ 21;\ 40)$ | 2.223.045 | Pecahan baru ($x_1$) |
| **Optimal Bulat (Cut $W_6$ / Tablo 15 / MILP / LINGO)** | **$(364;\ 175;\ 21;\ 40)$** | **2.221.820** | **Optimal Bulat (+Rp47.460 / +2,18%)** |
| Uji *What-If* Tanpa Batas Bawah | $(354;\ 180;\ 21;\ 40)$ | 2.222.320 | +Rp500 dibanding optimal historis |

- **Verifikasi Baris $s_8$ Tabel 4-5 Artikel:** Entri `S8 = 1, S12 = 1, B = 10` terbukti **bukan salah tulis acak**, melainkan **1 langkah OBE yang terlewat** ($R_{s_8} - R_{s_{12}}$) dari penjumlahan kendala $(x_2 + s_8 = 180) + (-x_2 + s_{12} = -170) \Rightarrow s_8 + s_{12} = 10$ (secara nilai $4{,}75 + 5{,}25 = 10$ tetap benar). Kesalahan ini terisolasi ($C_B(s_8) = 0$, tidak terlibat pada baris $x_2$, $W_1$, maupun $Z_j - C_j$) dan penyelesaian akhir artikel dilakukan langsung di LINGO 19.0, sehingga solusi optimal akhir tetap valid dan identik dengan verifikasi Python.
