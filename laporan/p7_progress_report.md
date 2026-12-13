
# Progress Report SIMUTEH | Rifaldy Gumilang M (2330511021)

1. **Masalah dan Pengguna:** Membantu petugas sortir teh rakyat di Sukabumi mengatasi subjektivitas manual dengan sistem deteksi bercak otomatis.
2. **Data Citra dan Izinnya:** 60 citra sintetis (SEED 1021). Izin akuisisi lapangan akan diajukan ke pemilik kebun mitra.
3. **Rangkaian Praproses:** Menggunakan CLAHE pada kanal V (HSV) untuk menyeimbangkan pencahayaan, dilanjutkan dengan penapis median.
4. **Hasil Segmentasi:** Metode Otsu (T=100) memberikan varians tertinggi (7439.1). Akurasi segmentasi mencapai >90% pada kondisi normal.
5. **Umpan Balik Mitra:** Overlay membantu visualisasi, namun perlu peningkatan pada area bayangan ekstrem.
6. **Risiko dan Rencana:** Risiko bias data sintetis. Rencana: akuisisi data asli dan implementasi Watershed (P10) serta CNN (P12).
