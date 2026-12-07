# Implementasi Operasi Perkalian dan Invers Matriks dalam Analisis Rincian Biaya Transportasi Harian dan Estimasi Pengeluaran Mingguan

**Mata Kuliah:** Aljabar Linier dan Matriks (IF21303)  
**Jenis Tugas:** Tugas Proyek  
**Studi Kasus:** Pengelolaan Uang Saku Anak Kos Rp1.000.000 per Bulan

**Anggota Kelompok:**

| Nama | NIM |
| :--- | :--- |
| Timotius Willy Narendra | H1D025052 |
| Adridinan Najmi Faza | H1D025059 |
| Afif Muflikhuddin | H1D025061 |
| Fardizza Vinda Rahman | H1D025067 |

---

## Tahap 01 · Identifikasi Masalah

### Masalah Ongkos Transportasi Anak Kos

- **Uang Saku Bulanan:** **Rp1.000.000**
  - Harus mencukupi kebutuhan kos, makan, dan ongkos harian.
  - Model difokuskan khusus pada biaya transportasi dengan tiga moda: **Motor**, **Ojek**, dan **Angkot**.

1. **Operasi Perkalian Matriks — Rincian Biaya Harian & Estimasi Mingguan**  
   Menghitung ongkos tiap hari dan total pekan melalui $b = F \cdot t$.
2. **Operasi Invers Matriks — Kalibrasi Tarif per Moda Transportasi**  
   Menentukan tarif tiap moda dari catatan total harian via $t = A^{-1} \cdot b_a$.

---

## Tahap 02 · Pemodelan Matematis & Data Masukan

### Daftar Rumus yang Digunakan

#### Operasi Perkalian Matriks

- **Perkalian Matriks dengan Vektor (ongkos harian):**
  $$b = F \cdot t$$
- **Perkalian Vektor Baris & Kolom (total mingguan):**
  $$W = 1^T(F \cdot t)$$
- **Perkalian Skalar (estimasi 4 minggu & naik 10%):**
  $$W_4 = 4 \cdot W \quad \text{dan} \quad t' = 1{,}1 \cdot t$$

#### Operasi Invers Matriks

- **Bentuk Matriks SPL (sampel 3 hari):**
  $$A \cdot t = b_a$$
- **Determinan Ekspansi Kofaktor (syarat invers):**
  $$\det(A) \neq 0$$
- **Rumus Invers Matriks Metode Adjoin:**
  $$A^{-1} = \frac{\operatorname{adj}(A)}{\det(A)} = \frac{C^T}{\det(A)}$$
- **Penyelesaian SPL Invers & Sifat Identitas:**
  $$t = A^{-1} \cdot b_a \quad \text{dan} \quad A \cdot A^{-1} = I_3$$

> **Cara Baca:** $^T$ = transpos · $^{-1}$ = invers · $'$ = aksen · $I_3$ = matriks identitas $3 \times 3$

### Frekuensi Perjalanan dan Tarif per Moda

#### Tabel Frekuensi Perjalanan Mingguan

| Hari | Motor | Ojek | Angkot | Jumlah |
| :--- | :---: | :---: | :---: | :---: |
| Senin | 2 | 0 | 0 | 2 |
| Selasa | 2 | 0 | 1 | 3 |
| Rabu | 2 | 1 | 0 | 3 |
| Kamis | 2 | 0 | 1 | 3 |
| Jumat | 2 | 1 | 1 | 4 |
| Sabtu | 1 | 1 | 1 | 3 |
| Minggu | 0 | 0 | 2 | 2 |
| **Total Pekan** | **11** | **3** | **6** | **20** |

#### Tabel Tarif per Moda

| Moda | Tarif / Jalan |
| :--- | ---: |
| Motor (bensin) | Rp2.000 |
| Ojek online | Rp9.000 |
| Angkot / bus | Rp4.000 |

> **Catatan Asumsi Model:** Tarif merupakan asumsi ilustrasi konstan. Estimasi bulanan dihitung 4 minggu per bulan.

---

## Perhitungan 01 · Operasi Perkalian Matriks

### Rincian Biaya Harian: $b = F \cdot t$

Perkalian matriks frekuensi $F$ ($7 \times 3$) dengan vektor tarif $t$ ($3 \times 1$) menghasilkan vektor ongkos harian $b$ ($7 \times 1$):

$$
\begin{pmatrix}
2 & 0 & 0 \\
2 & 0 & 1 \\
2 & 1 & 0 \\
2 & 0 & 1 \\
2 & 1 & 1 \\
1 & 1 & 1 \\
0 & 0 & 2
\end{pmatrix}
\times
\begin{pmatrix}
2.000 \\
9.000 \\
4.000
\end{pmatrix}
=
\begin{pmatrix}
4.000 \\
8.000 \\
13.000 \\
8.000 \\
17.000 \\
15.000 \\
8.000
\end{pmatrix}
$$

**Rincian per Hari:**

| Hari | Ongkos Harian (Rp) |
| :--- | ---: |
| Senin | 4.000 |
| Selasa | 8.000 |
| Rabu | 13.000 |
| Kamis | 8.000 |
| **Jumat** | **17.000** |
| Sabtu | 15.000 |
| Minggu | 8.000 |

- **Contoh Jumat:** $2(2.000) + 1(9.000) + 1(4.000) = \text{Rp}17.000$

### Total Mingguan dan Estimasi 4 Minggu

- **Perkalian Vektor Baris & Kolom:**
  $$W = 1^T(F \cdot t) = \begin{bmatrix} 11 & 3 & 6 \end{bmatrix} \cdot t = \text{Rp}73.000\text{ / minggu}$$
- **Perkalian Skalar (4 Minggu):**
  $$W_4 = 4 \cdot W = \text{Rp}292.000 \quad (29{,}2\%\text{ dari uang saku})$$

---

## Perhitungan 02 · Operasi Invers Matriks

### Matriks Persegi $A$ dan Uji Determinan

Bentuk Matriks SPL dari sampel 3 hari (**Senin, Rabu, Jumat**): $A \cdot t = b_a$

$$
\begin{pmatrix}
2 & 0 & 0 \\
2 & 1 & 0 \\
2 & 1 & 1
\end{pmatrix}
\times
\begin{pmatrix}
t_1 \\
t_2 \\
t_3
\end{pmatrix}
=
\begin{pmatrix}
4.000 \\
13.000 \\
17.000
\end{pmatrix}
$$

**Determinan Matriks (Ekspansi Kofaktor):**

$$\det(A) = 2(1 \cdot 1 - 0 \cdot 1) - 0 + 0 = 2$$

> **Syarat Invers Terpenuhi:** Karena $\det(A) \neq 0$, matriks $A$ memiliki invers $A^{-1}$ yang tunggal.

### Tahapan Mencari Invers Matriks $A^{-1}$

Rumus Invers Metode Adjoin: $A^{-1} = \dfrac{\operatorname{adj}(A)}{\det(A)} = \dfrac{C^T}{\det(A)} = \dfrac{1}{2} \cdot C^T$

1. **Matriks Awal ($A$):**
   $$A = \begin{pmatrix} 2 & 0 & 0 \\ 2 & 1 & 0 \\ 2 & 1 & 1 \end{pmatrix}$$
2. **Matriks Kofaktor ($C$):**
   $$C = \begin{pmatrix} 1 & -2 & 0 \\ 0 & 2 & -2 \\ 0 & 0 & 2 \end{pmatrix}$$
3. **Transpos / Adjoin ($C^T$):**
   $$\operatorname{adj}(A) = C^T = \begin{pmatrix} 1 & 0 & 0 \\ -2 & 2 & 0 \\ 0 & -2 & 2 \end{pmatrix}$$
4. **Bagi $\det(A) = 2$ untuk Memperoleh Invers ($A^{-1}$):**
   $$A^{-1} = \begin{pmatrix} 1/2 & 0 & 0 \\ -1 & 1 & 0 \\ 0 & -1 & 1 \end{pmatrix}$$

### Menghitung Balik Tarif ($t = A^{-1} \cdot b_a$) dan Verifikasi

**Penyelesaian SPL dengan Invers Matriks:**

$$
\begin{pmatrix}
1/2 & 0 & 0 \\
-1 & 1 & 0 \\
0 & -1 & 1
\end{pmatrix}
\times
\begin{pmatrix}
4.000 \\
13.000 \\
17.000
\end{pmatrix}
=
\begin{pmatrix}
2.000 \\
9.000 \\
4.000
\end{pmatrix}
$$

Hasil kalibrasi tarif: **Motor Rp2.000** · **Ojek Rp9.000** · **Angkot Rp4.000**.

**Verifikasi Invers Matriks ($A \cdot A^{-1} = I_3$):**

$$
A \cdot A^{-1} =
\begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix}
= I_3 \quad (\text{Hasil Identitas Valid})
$$

---

## Tahap 04 · Analisis Hasil, Simulasi, dan Kesimpulan

### Temuan Utama Biaya Transportasi

- **37,0% — Porsi Biaya Ojek Online:** Rp27.000/pekan dari 15% perjalanan.
- **Rp17rb — Ongkos Harian Tertinggi:** Terjadi hari Jumat; akhir pekan menyumbang 31,5%.
- **29,2% — Porsi Uang Saku Bulanan:** Rp292.000/4 minggu; sisa uang saku Rp708.000.

**Komposisi Pengeluaran Mingguan per Moda (Total Rp73.000):**

| Moda | Persentase | Biaya Mingguan |
| :--- | :---: | ---: |
| Ojek Online | 37,0% | Rp27.000 |
| Angkot / Bus | 32,9% | Rp24.000 |
| Motor | 30,1% | Rp22.000 |

### Simulasi Hemat dari Uang Saku Rp1.000.000

| Skenario Perjalanan | Per Minggu | Per 4 Minggu | Porsi Uang Saku |
| :--- | ---: | ---: | :---: |
| Kondisi sekarang | Rp73.000 | Rp292.000 | 29,2% |
| Tarif naik 10% — Perkalian Skalar ($t' = 1{,}1 \cdot t$) | Rp80.300 | Rp321.200 | 32,1% |
| 3 perjalanan ojek diganti angkot | Rp58.000 | Rp232.000 | 23,2% |
| Tarif naik 10% + ojek diganti angkot | Rp63.800 | Rp255.200 | 25,5% |

> **Dampak Penghematan:** Mengganti 3 ojek ke angkot menghemat **Rp15.000/minggu** (**Rp60.000/bulan**), atau **-6,0% Uang Saku**.

### Kesimpulan dan Batasan Model

#### Kesimpulan Utama

- **Perkalian Matriks:** Total ongkos Rp73.000/pekan (29,2% uang saku).
- **Invers Matriks:** Kalibrasi tarif akurat Rp2.000, Rp9.000, Rp4.000.
- **Rekomendasi Hemat:** Ganti ojek ke angkot hemat Rp60.000/bulan.

#### Batasan Model

- **Data Ilustrasi:** Frekuensi dan tarif merupakan asumsi studi kasus.
- **Tarif Konstan:** Model mengasumsikan tarif stabil selama 4 minggu.
- **Cakupan Biaya:** Analisis dibatasi khusus pengeluaran transportasi.
