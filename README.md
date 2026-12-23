# Smart Guitar Tuner: Perbandingan Algoritma FFT dan YIN

## Deskripsi Proyek

Proyek ini membahas implementasi dan perbandingan dua algoritma pengolahan sinyal digital, yaitu Fast Fourier Transform (FFT) dan YIN, dalam melakukan estimasi frekuensi fundamental pada senar gitar.

Kedua metode diuji untuk mengetahui perbedaan kinerja berdasarkan tingkat galat estimasi frekuensi, waktu komputasi, serta ketahanan terhadap noise dan variasi durasi sinyal. Hasil pengujian kemudian digunakan sebagai dasar pengembangan sistem Smart Guitar Tuner untuk membantu proses penyeteman gitar.

## Tujuan

1. Mengimplementasikan algoritma FFT dan YIN untuk mengestimasi frekuensi fundamental.
2. Membandingkan hasil estimasi kedua metode berdasarkan frekuensi referensi.
3. Menganalisis pengaruh noise dan durasi sinyal terhadap hasil estimasi.
4. Mengembangkan demonstrasi Smart Guitar Tuner berdasarkan hasil implementasi dan pengujian.

## Metode yang Digunakan

- **Fast Fourier Transform (FFT):** Mengestimasi frekuensi fundamental melalui analisis spektrum frekuensi.
- **YIN:** Mengestimasi frekuensi fundamental menggunakan pendekatan fungsi selisih dan cumulative mean normalized difference function (CMNDF).

## Tahapan Penelitian

1. Persiapan dan pembacaan data audio.
2. Konversi audio stereo menjadi mono.
3. Normalisasi dan segmentasi sinyal.
4. Implementasi algoritma FFT.
5. Implementasi algoritma YIN.
6. Perbandingan hasil estimasi kedua metode.
7. Pengujian terhadap noise dan variasi durasi sinyal.
8. Implementasi demonstrasi Smart Guitar Tuner.

## Teknologi yang Digunakan

- Python
- Google Colab
- NumPy
- Pandas
- SciPy
- SoundFile
- Matplotlib
- HTML

## Dokumentasi dan Implementasi

- **Laporan Akhir:** Tersedia pada folder `laporan/`.
- **Notebook Implementasi:** Tersedia pada folder `notebook/`.
- **Demonstrasi Smart Guitar Tuner:** Tersedia pada folder `aplikasi/`.

## Anggota Kelompok

Nayla Rizky Amalia (25031554184)
Vania Felicia Gita W. (25031554058)
Gloria Jesika O. P. (25031554148)

## Mata Kuliah

Pengolahan Sinyal Digital (PSD)

Program Studi Sains Data  
Fakultas Matematika dan Ilmu Pengetahuan Alam  
Universitas Negeri Surabaya

Tahun Akademik 2026/2027
