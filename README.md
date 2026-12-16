# Prediksi Fidelitas Sirkuit Kuantum Sebelum Dijalankan dengan Pembelajaran Mesin

Muhammad Satria Obama dan Tazkia Mu’thi Zain

Repositori ini memuat kode dan tabel hasil untuk karya tulis ilmiah *Penyaringan Sirkuit Kuantum Era NISQ Sebelum Dijalankan: Prediksi Fidelitas dengan Pembelajaran Mesin dan Audit Validitas Data*. Penelitian membangun model regresi yang memprediksi skor fidelitas sebuah sirkuit kuantum dari 28 fitur strukturalnya tanpa mengeksekusi sirkuit tersebut, kemudian menguji tiga hal, yaitu apakah dataset bebas dari kebocoran data, apakah hubungan antara kedalaman sirkuit (*depth*) dan skor dapat ditafsirkan secara fisis, dan sejauh mana label dipengaruhi oleh sampling *shot* yang terbatas.

## 1. Data dan target

Data adalah dataset dari publik Kaggle *Synthetic Quantum Circuit Reliability Dataset* (https://www.kaggle.com/datasets/ykmadhav/synthetic-quantum-circuit-reliability-dataset): $N=50.000$ sirkuit acak sintetis berukuran $n\in\{2,\dots,12\}$ qubit dengan 37 kolom numerik, hasil simulasi Qiskit Aer, bukan perangkat keras nyata. Berkas data tidak disertakan di sini; unduh dari halaman Kaggle tersebut dan atur jalurnya pada sel pertama notebook sesuai jalur anda. Misalkan $p$ dan $q$ adalah distribusi probabilitas keluaran sirkuit pada $2^n$ keadaan basis tanpa dan dengan *noise*. Target `reliability_score` $y$ didefinisikan sebagai fidelitas Hellinger yang diskalakan ke 0–100,

$$
F=(1-H^{2})^{2},\qquad H^{2}=1-\sum_{i=1}^{2^{n}}\sqrt{p_i\,q_i},\qquad y=100\,F,
$$

sehingga $F=\left(\sum_i\sqrt{p_iq_i}\right)^{2}$ adalah kuadrat koefisien Bhattacharyya. Kedua identitas di atas diverifikasi secara numerik pada seluruh baris. Karena semua kolom probabilitas merupakan kelipatan $1/1024$, distribusi $p$ dan $q$ konsisten diestimasi dari 1.024 *shot* per sirkuit, bukan dihitung secara eksak.

## 2. Audit kebocoran dan pemilihan fitur

Fitur $\mathbf x$ hanya boleh berisi besaran yang diketahui sebelum sirkuit dieksekusi. Kolom `estimated_fidelity` identik dengan $F$ (korelasi 1,000 dengan target), sedangkan `hellinger_distance`, `total_variation_distance`, `success_probability_noisy`, dan `success_probability_ideal` merupakan keluaran simulasi. Kolom `reliability_class` adalah transformasi deterministik dari $y$ dengan ambang 85 dan 95, dan `circuit_name` serta `source_file` hanyalah pengenal. Kesembilan kolom itu dikeluarkan sehingga tersisa 28 fitur struktural (jumlah qubit, kedalaman, jumlah operasi, jumlah gerbang menurut jenis dan *arity*, serta ukuran sirkuit). Percobaan awal yang menyertakan seluruh kolom menghasilkan $R^2\approx1{,}000$ dengan RMSE di bawah 0,01 poin, yang merupakan tanda kebocoran dan bukan kinerja model.

## 3. Pemodelan dan metrik

Data dibagi 80:20 dengan `random_state`=42 menjadi 40.000 sirkuit latih dan 10.000 sirkuit uji. Seluruh praproses berada di dalam `Pipeline` scikit-learn, termasuk standardisasi $z_j=(x_j-\mu_j)/\sigma_j$ dengan $\mu_j$ dan $\sigma_j$ yang dihitung hanya dari data latih. Model yang dibandingkan adalah rerata sederhana (*dummy*), Ridge, Random Forest (50 pohon), dan HistGradientBoosting dengan hiperparameter bawaan scikit-learn tanpa penalaan. Validasi silang 5-lipat dilakukan hanya pada data latih, dan data uji dipakai satu kali. Sebagai pembanding bergaya fisika, fidelitas dimodelkan sebagai hasil kali fidelitas gerbang, $F\approx\prod_g(1-\varepsilon_g)^{n_g}$, yang berarti

$$
\ln F\approx-\sum_g n_g\,\varepsilon_g ,\qquad \ln y=\beta_0+\boldsymbol{\beta}^{\top}\mathbf z,\qquad \hat y=\exp\!\big(\hat\beta_0+\hat{\boldsymbol\beta}^{\top}\mathbf z\big),
$$

dengan $n_g$ jumlah gerbang jenis $g$; regresi linier dipasang pada $\ln y$ dan dievaluasi pada skala asli setelah transformasi balik. Kinerja diukur dengan

$$
\mathrm{RMSE}=\sqrt{\tfrac{1}{M}\sum_{k=1}^{M}(y_k-\hat y_k)^2},\qquad
\mathrm{MAE}=\tfrac{1}{M}\sum_{k=1}^{M}|y_k-\hat y_k|,\qquad
R^{2}=1-\frac{\sum_k(y_k-\hat y_k)^2}{\sum_k(y_k-\bar y)^2},
$$

dengan $M$ banyaknya sirkuit yang dievaluasi. Evaluasi dipisah menurut ukuran, $n\le8$ dan $n\ge9$, dan untuk perbandingan antarkelompok digunakan RMSE dan MAE karena $R^2$ bergantung pada varians target di tiap kelompok

## 4. Analisis depth

Hubungan antara kedalaman $d$ dan skor dianalisis dengan koefisien korelasi Spearman $\rho_s$, yaitu korelasi Pearson antar peringkat, dihitung secara agregat dan terpisah untuk tiap nilai $n$. Pengaruh independen $d$ dinilai dengan korelasi parsial Spearman yang mengendalikan jumlah qubit dan total operasi $\mathbf c=(n,\,n_{\text{op}})$,

$$
\rho_{dy\cdot\mathbf c}=\operatorname{corr}\!\big(r_d-\hat r_d(\mathbf c),\; r_y-\hat r_y(\mathbf c)\big),
$$

dengan $r_\cdot$ adalah peringkat dan $\hat r_\cdot(\mathbf c)$ prediksi regresi linier peringkat terhadap kovariat. Selanjutnya, *permutation importance* bersyarat menguji apakah $d$ membawa informasi di luar $\mathbf c$: sirkuit uji dikelompokkan ke dalam blok $\mathcal B_{n,m}$ (jumlah qubit sama dan desil total operasi $m$ sama), $d$ diacak hanya di dalam tiap block, dan penurunan $R^2$ dirata ratakan atas $B=20$ pengulangan; gerbang entangling diperlakukan dengan cara yang sama sebagai kontrol positif. Terakhir, eksperimen "bagaimana jika" menggeser kedalaman sebesar $\delta=\pm5$ lapis dengan fitur lain tetap,

$$
\hat\Delta_n(\delta)=\frac{1}{|S_n|}\sum_{k\in S_n}\Big[f\big(\mathbf x_k+\delta\,\mathbf e_{d}\big)-f(\mathbf x_k)\Big],
$$

dengan $f$ model HistGradientBoosting, $\mathbf e_d$ vektor satuan pada fitur kedalaman, dan $S_n$ himpunan sirkuit uji berukuran $n$ yang kedalaman barunya tetap berada di antara persentil ke-5 dan ke-95 kedalaman pada ukuran yang sama. Nilai $\hat\Delta_n$ adalah sifat model terhadap data, bukan intervensi fisik.

## 5. Kepentingan fitur per kelompok

Karena beberapa fitur redundan (misalnya lebar sirkuit sama dengan dua kali jumlah qubit), kepentingan fitur dihitung per kelompok $G$ pada data uji dengan model Random Forest. Kelompok yang dipakai adalah ukuran sirkuit (5 kolom), agregat gerbang (6 kolom), jenis gerbang spesifik (16 kolom), dan kedalaman (1 kolom). Kolom kolom dalam satu kelompok diacak bersama dengan permutasi baris yang sama $\pi_b$, dan kepentingannya adalah penurunan $R^2$ rata-rata atas $B=10$ pengulangan,

$$
\Delta R^{2}_{G}=R^{2}_{\text{dasar}}-\frac{1}{B}\sum_{b=1}^{B}R^{2}\!\big(\mathbf X^{(\pi_b,\,G)}\big).
$$

Karena kelompok agregat dan jenis gerbang saling dapat merekonstruksi, nilai keduanya cenderung terlalu kecil.

## 6. Artefak sampling

Untuk menguji apakah label dipengaruhi sampling terbatas, disimulasikan dua sampel independen berukuran $N_s=1024$ dari satu distribusi seragam yang identik pada $K=2^n$ keadaan, yaitu tanpa *noise* sama sekali. Dengan $\mathbf c,\mathbf c'\sim\mathrm{Mult}(N_s,\mathbf u)$, $u_i=2^{-n}$, $\hat p=\mathbf c/N_s$, dan $\hat q=\mathbf c'/N_s$, lantai sampling pada ukuran $n$ adalah

$$
\text{lantai}_n=100\cdot\frac{1}{R}\sum_{r=1}^{R}\Big(\sum_{i=1}^{2^{n}}\sqrt{\hat p_i\,\hat q_i}\Big)^{2},\qquad R=300 .
$$

Distribusi seragam merupakan kasus terburuk bagi sampling, sehingga lantai ini adalah batas bawah efek sampling pada distribusi nyata. Sebagai bukti pendukung dihitung $\rho_s$ antara skor dan `success_probability_ideal` di dalam tiap kelompok qubit.

## 7. Model sebagai penyaring

Dengan ambang 85, sebuah sirkuit ditandai buruk bila $\hat y<85$ dan dinilai terhadap kebenaran $y<85$. Dari jumlah positif benar (TP), positif palsu (FP), negatif benar (TN), dan negatif palsu (FN) dihitung

$$
\text{presisi}=\frac{TP}{TP+FP},\qquad
\text{recall}=\frac{TP}{TP+FN},\qquad
\text{FPR}=\frac{FP}{FP+TN},
$$

dengan FPR menyatakan proporsi sirkuit baik yang ikut terbuang. Sebagai pembanding digunakan aturan sederhana "tandai buruk bila $n\ge8$". Untuk tiga kelas LOW ($y<85$), MEDIUM ($85\le y<95$), dan HIGH ($y\ge95$), dilaporkan akurasi dan macro-F1, $\frac{1}{3}\sum_{c}2P_cR_c/(P_c+R_c)$.

## 8. Hasil

HistGradientBoosting memberikan kinerja terbaik pada data uji dengan RMSE 4,81, MAE 2,96, dan $R^2=0{,}967$ (RMSE validasi silang 4,79 ± 0,09), diikuti Random Forest ($R^2=0{,}965$), Ridge ($R^2=0{,}791$), dan baseline log-linier ($R^2=0{,}419$ pada skala asli dan 0,607 pada skala log). Galat model lebih kecil pada $n\le8$ (RMSE 3,04; MAE 2,03) daripada pada $n\ge9$ (RMSE 6,96; MAE 4,66). Kelompok ukuran sirkuit paling berpengaruh dengan $\Delta R^2=1{,}328$, jauh di atas agregat gerbang (0,155), jenis gerbang (0,037), dan kedalaman (0,003). Korelasi $\rho_s$ antara kedalaman dan skor secara agregat hanya +0,009, tetapi negatif kuat dalam tiap kelompok qubit (−0,28 pada $n=3$ hingga −0,76 pada $n=9$ dan $n=10$); ini adalah paradoks Simpson dengan jumlah qubit sebagai perancunya. Setelah $\mathbf c$ dikendalikan, $\rho_{dy\cdot\mathbf c}=-0{,}022$ (CI 95% [−0,03; −0,01]), pengacakan bersyarat menurunkan $R^2$ hanya 0,0005 dibanding 0,0144 untuk gerbang *entangling*, dan pergeseran $\pm5$ lapis mengubah prediksi kurang dari 0,01 poin pada $n\le8$ serta 0,09–0,94 poin pada $n\ge9$, semuanya di bawah galat model. Lantai sampling bernilai 93,6 pada $n=7$, 64,7 pada $n=9$, 35,7 pada $n=10$, dan 4,7 pada $n=12$, sementara rerata skor data adalah 85,0, 65,8, 50,5, dan 25,4; tanda $\rho_s$ antara skor dan `success_probability_ideal` berbalik dari −0,57 pada $n=2$ menjadi +0,85 pada $n=12$. Sebagai penyaring pada seluruh data uji, model mencapai presisi 0,953 dan *recall* 0,949 (FPR 4,6%) dibanding presisi 0,962 dan *recall* 0,868 untuk aturan $n\ge8$, dengan akurasi tiga kelas 0,885 dan macro-F1 0,864; pada $n\le8$ presisinya 0,856 dan *recall* 0,827 (FPR 4,0%), sedangkan pada $n\ge9$ sekitar 99% sirkuit memang berskor di bawah 85 sehingga angka penyaringnya tidak informatif.

## 9. Keterbatasan

Data bersifat sintetis dengan satu konfigurasi *noise* yang tidak dirinci, sehingga hasil tidak dapat digeneralisasi ke perangkat keras nyata atau ke dekoherensi yang bergantung pada waktu idle; dataset ini tidak memuat parameter $T_1$ maupun $T_2$. Model belum diuji pada ukuran di luar 2–12 qubit, hiperparameter belum dituning, dan kepentingan fitur menunjukkan besar pengaruh, bukan arahnya. Bukti artefak sampling bersifat tidak langsung, dan pemisahan kuantitatif antara *noise* dan sampling memerlukan label dari probabilitas eksak, misalnya simulasi matriks kerapatan.

## 10. Menjalankan ulang

Buka `reliability_quantum.ipynb` di Google Colab, unggah `quantum_reliability_dataset.csv` dari Kaggle, atur jalur data dan folder keluaran pada sel pertama, lalu jalankan seluruh sel secara berurutan. Pustaka yang dipakai adalah pandas, NumPy, SciPy, scikit-learn, Matplotlib, pingouin, dan shap (lihat `requirements.txt`). Tabel hasil `tabel_1` sampai `tabel_9` dan gambar disimpan di folder `results/`.