Proyek SIMUTEH: Sistem Pemeriksaan Mutu Daun Teh



Repositori ini berisi kode, dataset, dan dokumentasi untuk proyek SIMUTEH (Sistem Pemeriksaan Mutu Daun Teh Berbasis Citra). Proyek ini dikembangkan untuk membantu petugas sortir kelompok tani di Kabupaten Sukabumi dalam mengklasifikasikan mutu daun teh (Sehat, Bercak Ringan, Bercak Berat) secara objektif dan otomatis.



**Catatan Penting:** Seluruh penjelasan teknis yang sangat detail, termasuk analisis hasil, tabel perbandingan lengkap, dan pembahasan mendalam untuk Pertemuan 1 hingga Pertemuan 12, telah Saya didokumentasikan secara lengkap di dalam laporan PDF yang disertakan pada repositori ini dan di masukan ke bagian **repositori bagian laporan**.



Struktur Repositori



simuteh-2330511035/

├── data/

│   └── sintetis/

│       ├── bersih/                 # 60 citra daun bersih

│       ├── citra/                  # 60 citra daun

│       ├── mask\_bercak/            # Mask acuan bercak

│       ├── mask\_daun/              # Mask acuan daun

│       └── label.csv

│

├── hasil/

│   ├── b1\_bgr\_rgb.png

│   ├── b1\_pipeline.png

│   ├── b2\_kb\_kanal.csv

│   ├── b3\_\*.png / \*.csv

│   ├── b4\_\*.png / \*.csv

│   ├── b5\_\*.png / \*.csv

│   ├── diagram\_rangkaian\_praproses.png

│   ├── p5\_\*.png / \*.csv

│   ├── p6\_\*.png / \*.csv

│   ├── p7\_\*.png / \*.csv

│   ├── p9\_\*.png / \*.csv

│   ├── p10\_\*.png / \*.csv

│   ├── p11\_\*.png / \*.csv

│   ├── p12\_\*.png / \*.csv

│   ├── model\_svm\_p11.joblib

│   ├── model\_tl\_p12.keras

│   ├── param\_bercak.json

│   ├── param\_geometri.json

│   ├── param\_klasifikasi.json

│   ├── param\_praproses.json

│   ├── param\_segmentasi.json

│   ├── param\_segmentasi\_p9.json

│   ├── pembagian\_data.csv

│   ├── pedoman\_anotasi.md

│   └── skala\_fitur.json

│

├── notebook/

│   ├── B1\_lingkungan.ipynb

│   ├── B2\_citra\_warna.ipynb

│   ├── B3\_histogram.ipynb

│   ├── B4\_penapisan.ipynb

│   ├── B5\_praproses.ipynb

│   ├── P5\_tepi.ipynb

│   ├── P6\_morfologi.ipynb

│   ├── Praktikum\_P7\_Segmentasi\_SIMUTEH.ipynb

│   ├── Praktikum\_P9\_Fitur\_SIMUTEH\_.ipynb

│   ├── Praktikum\_P10\_Geometri\_SIMUTEH\_.ipynb

│   ├── Praktikum\_P11\_Klasifikasi\_SIMUTEH.ipynb

│   └── Praktikum\_P12\_CNN\_SIMUTEH.ipynb

│

├── src/

│   ├── \_buat\_tahap2.py

│   ├── bercak.py

│   ├── buat\_dataset\_sintetis.py

│   ├── fitur.py

│   ├── geometri.py

│   ├── klasifikasi.py

│   ├── praproses.py

│   ├── praproses\_acuan.py

│   ├── segmentasi.py

│   ├── simulasi.py

│   ├── utils\_cv.py

│   ├── utils\_segmentasi.py

│   └── utils\_tepi.py

│

├── laporan/

│   ├── logbook.csv

│   └── p7\_progress\_report.md

&#x20;   ├── LAPORAN PRATIKUM P1-P4.PDF

│   ├── LAPORAN PRATIKUM P5-P6.PDF

│   ├── LAPORAN PRATIKUM 7.PDF

│   ├── LAPORAN PRATIKUM 9.PDF

│   ├── LAPORAN PRATIKUM 10.PDF

│   ├── LAPORAN PRATIKUM 11.PDF

│   ├── LAPORAN PRATIKUM 12.PDF

│

├── .gitignore

├── requirements.txt

└── README.md



Ringkasan Tahapan Proyek (P1 - P12)



**P1-P4: Akuisisi, Praproses, dan Analisis Ruang Warna**

Pada tahap awal ini, fokus utama adalah membangun fondasi dataset dan praproses. Dataset sintetis dibangkitkan menggunakan skrip `buat\_dataset\_sintetis.py` dengan SEED 1021. Dataset terdiri dari 60 citra (20 Sehat, 20 Ringan, 20 Berat) dengan 5 variasi kondisi cahaya dan noise Gaussian. Analisis ruang warna (RGB, HSV, Grayscale) dilakukan untuk menemukan kanal dengan kontras bercak tertinggi. Hasilnya, Kanal R (Merah) dan G (Hijau) memiliki kontras tertinggi. Untuk mengatasi pencahayaan tidak merata, metode CLAHE pada kanal V (HSV) terbukti paling efektif dibandingkan ekualisasi histogram global.



**P5-P6: Deteksi Tepi dan Operasi Morfologi**

Tahap ini berfokus pada segmentasi awal menggunakan deteksi tepi dan morfologi. Berbagai operator deteksi tepi diuji pada kanal R. Dari pengujian tersebut, diperoleh perbandingan sebagai berikut:



Operator Tepi | Akurasi (F1) | Catatan |

&#x20;Canny | 0.458 | Terbaik, namun garis tepi putus-putus |

&#x20;LoG | 0.456 | Stabil untuk tepi melingkar |

&#x20;Sobel/Prewitt | 0.380 | Kurang tajam pada kontras rendah |



Setelah deteksi tepi, operasi morfologi (Opening dan Closing) dengan SE Elips 5x5 diterapkan untuk membersihkan noise dan menutup lubang pada bercak. Hasil akhirnya adalah modul `bercak.py` yang mampu menghitung jumlah bercak dan persentase keparahan dengan \*\*akurasi 93.3%\*\* dan \*\*IoU bercak 0.848\*\*.



**P7: Segmentasi dengan Otsu dan Evaluasi**

Pertemuan ini mendalami metode segmentasi ambang batas (thresholding). Dilakukan perhitungan manual untuk metode Otsu pada data piksel V = \[10, 20, 20, 30, 180, 190, 200, 200]. Dari perhitungan tersebut, diperoleh nilai varians antarkelas untuk setiap ambang batas:



| Nilai T | Varians Antarkelas | Keterangan |

| :--- | :--- | :--- |

| T = 25 | 4815.1 | Varians rendah |

| T = 100 | \*\*7439.1\*\* | \*\*Varians tertinggi (Optimal)\*\* |

| T = 185 | 4905.1 | Varians menengah |



Nilai T=100 menghasilkan varians tertinggi, yang berarti ambang batas tersebut paling optimal untuk memisahkan daun dan bercak. Evaluasi segmentasi dilakukan menggunakan metrik IoU dan Dice Coefficient.



P**9: Ekstraksi Fitur dan Seleksi Fitur**

Pada tahap ini, dilakukan ekstraksi fitur yang komprehensif dari citra daun. Fitur yang diekstraksi meliputi fitur bentuk (luas, keliling, momen Hu), fitur warna (rerata RGB, HSV, persen kuning), dan fitur tekstur (GLCM, LBP, HOG). Seleksi fitur dilakukan menggunakan \*\*Rasio Fisher\*\* untuk memilih fitur yang paling membedakan kelas mutu (F\_kelas tinggi) dan tahan terhadap perubahan cahaya (F\_kondisi rendah). Fitur terpilih kemudian distandarisasi (Z-score) dan disimpan dalam `skala\_fitur.json`.



**P10: Transformasi Geometri dan Penjajaran Citra**

Pertemuan ini berfokus pada normalisasi geometri untuk mengatasi foto yang miring atau tidak sejajar. Dilakukan pelurusan perspektif menggunakan Homografi 4 titikuntuk memetakan ulang sudut nampan menjadi persegi panjang yang sejajar. Selain itu, dilakukan normalisasi orientasi daun menggunakan momen orde dua. Untuk penjajaran foto berkala, digunakan SIFT dan RANSAC dengan syarat mutu inlier\_min=30 dan rasio=0.30. Hasilnya, galat sudut nampan hanya 2.7 piksel dan IoU daun 0.989



**P11: Klasifikasi dengan KNN dan SVM**

Tahap klasifikasi mutu daun dilakukan menggunakan dua algoritma:K-Nearest Neighbors (KNN) dan Support Vector Machine (SVM). Dilakukan tuning hyperparameter menggunakan validasi silang (StratifiedGroupKFold) untuk mencegah kebocoran data. Data uji dibuka sekali setelah parameter dikunci. Hasil perbandingan model adalah sebagai berikut:



| Model | F1 Makro Uji | Parameter Terbaik |

| :--- | :--- | :--- |

| SVM | \*\*0.983\*\* | C=1, gamma=1 (RBF) |

| KNN | 0.967 | k=9, weights=uniform |

| CNN dari Awal | 0.570 | Overfitting |



SVM dengan C=1 dan gamma=1 memberikan performa terbaik dengan F1 Makro 0.983, jauh mengungguli CNN dari awal.



**P12: CNN dan Transfer Learning**

Pertemuan terakhir ini memperkenalkan Convolutional Neural Network (CNN) dan Transfer Learning (TL). CNN dari awal dilatih dengan 2 lapisan konvolusi, namun mengalami overfitting karena data terbatas. Augmentasi data berhasil menekan overfitting. Selanjutnya, Transfer Learning menggunakan MobileNetV2 yang telah dilatih pada ImageNet. Backbone dibekukan dan hanya kepala (Dense) yang dilatih, menghasilkan F1 0.932. Fine-tuning pada 30 lapisan terakhir dengan laju belajar kecil (1e-5) meningkatkan F1 menjadi 0.950. Peta okulasi (saliency map) membuktikan bahwa TL fokus pada area bercak, bukan background.



Catatan Penting

Keterbatasan P1-P4:Implementasi praproses dan analisis ruang warna pada tahap awal belum sepenuhnya sempurna Beberapa metode (seperti ekualisasi histogram global) masih memiliki keterbatasan pada kondisi pencahayaan ekstrem (bayangan). Perbaikan lebih lanjut dilakukan pada pertemuan selanjutnya (P5-P12) dengan menggunakan CLAHE dan segmentasi yang lebih canggih.



Penulis

\- Nama:Rifaldy Gumilang M

\- NIM:2330511021

\- Kelas 7A)

\- Mata Kuliah:Computer Vision

