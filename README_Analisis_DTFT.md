# Analisis Komparatif Karakteristik Frekuensi Suara Laki-Laki dan Perempuan Menggunakan Discrete-Time Fourier Transform (DTFT)

Repository ini berisi kode, data pendukung, dan hasil analisis untuk
proyek Pengolahan Sinyal Digital yang membandingkan karakteristik
frekuensi suara laki-laki dan perempuan menggunakan Discrete-Time
Fourier Transform (DTFT).

## Deskripsi Proyek

Proyek ini menganalisis rekaman suara manusia dalam domain waktu dan
domain frekuensi. DTFT digunakan untuk memperoleh representasi spektrum
frekuensi, kemudian beberapa fitur suara diekstraksi dan dibandingkan
antara kelompok laki-laki dan perempuan.

## Dataset

Dataset terdiri atas **20 rekaman suara**: - 10 rekaman suara laki-laki
(`l01.wav` sampai `l10.wav`). - 10 rekaman suara perempuan (`p01.wav`
sampai `p10.wav`).

Rekaman awal memiliki sampling rate 48.000 Hz dan format stereo. Seluruh
rekaman diproses menjadi mono dengan sampling rate 16.000 Hz.

> **Privasi data:** Unggah rekaman suara hanya jika izin dari responden
> telah diperoleh. Jika rekaman tidak boleh dipublikasikan, jangan
> sertakan file audio asli pada repository publik. Sebagai gantinya,
> sediakan petunjuk akses dataset yang diizinkan atau sertakan hasil
> analisis yang telah dianonimkan.

## Tahapan Pengolahan

1.  Pemeriksaan format, jumlah kanal, sampling rate, dan durasi rekaman.
2.  Preprocessing: konversi stereo ke mono, resampling menjadi 16.000
    Hz, penghilangan DC offset, normalisasi amplitudo, dan pemotongan
    bagian hening menggunakan `librosa.effects.trim` dengan `top_db=25`.
3.  Segmentasi sinyal menjadi frame berdurasi 30 ms atau 480 sampel.
4.  Overlap 50% dengan hop length 240 sampel.
5.  Penerapan window Hann.
6.  Perhitungan DTFT secara numerik pada 2.048 titik frekuensi dalam
    rentang 0--8.000 Hz.
7.  Ekstraksi fitur frekuensi fundamental (F0), harmonik, formant,
    spectral centroid, dan spectral bandwidth.
8.  Perbandingan hasil antara kelompok laki-laki dan perempuan
    menggunakan analisis deskriptif dan pengujian statistik.

## Fitur yang Dianalisis

-   **Frekuensi fundamental (F0):** frekuensi dasar yang berkaitan
    dengan tinggi-rendahnya nada suara. Estimasi F0 dilakukan
    menggunakan pYIN sebagai fitur pendukung analisis DTFT.
-   **Harmonik:** komponen frekuensi yang berkaitan dengan kelipatan
    frekuensi fundamental.
-   **Formant:** puncak pada envelope spektrum yang berkaitan dengan
    resonansi saluran vokal.
-   **Spectral centroid:** pusat distribusi magnitude spektrum.
-   **Spectral bandwidth:** ukuran penyebaran spektrum di sekitar
    spectral centroid.

## Ringkasan Hasil

-   Rata-rata median F0 kelompok laki-laki sekitar **161,61 Hz**.
-   Rata-rata median F0 kelompok perempuan sekitar **253,88 Hz**.
-   Uji Mann--Whitney untuk F0 menghasilkan **U = 10** dan **p =
    0,0028** pada pengaturan ambang yang digunakan.
-   Spectral centroid dan spectral bandwidth tidak menunjukkan perbedaan
    yang signifikan secara statistik pada dataset ini.
-   Analisis harmonik dilakukan menggunakan satu segmen berdurasi 100 ms
    untuk setiap responden.
-   Estimasi formant dilakukan menggunakan LPC pada segmen suara yang
    dianalisis.

Hasil tersebut menggambarkan dataset penelitian ini dan tidak
dimaksudkan untuk mewakili seluruh populasi laki-laki dan perempuan.

## Struktur Repository

Contoh struktur folder yang dapat digunakan:

``` text
Analisis-DTFT-Suara/
├── dataset/
│   ├── laki_laki/
│   └── perempuan/
├── notebook/
│   └── Analisis_DTFT.ipynb
├── hasil_analisis/
├── visualisasi/
├── requirements.txt
└── README.md
```

Nama dan lokasi file dapat disesuaikan dengan susunan repository yang
sebenarnya. Jangan mengunggah rekaman yang belum mendapat izin
publikasi.

## Instalasi dan Penggunaan

1.  Clone repository:

    ``` bash
    git clone https://github.com/USERNAME/Analisis-DTFT-Suara.git
    ```

2.  Masuk ke folder repository:

    ``` bash
    cd Analisis-DTFT-Suara
    ```

3.  Instal dependensi:

    ``` bash
    pip install -r requirements.txt
    ```

4.  Buka notebook pada folder `notebook/` menggunakan Jupyter Notebook,
    JupyterLab, atau Google Colab.

5.  Sesuaikan lokasi dataset pada notebook dengan struktur folder yang
    digunakan.

6.  Jalankan setiap sel notebook secara berurutan.

## Teknologi dan Library

Proyek ini menggunakan Python dan library berikut: - NumPy - Pandas -
Librosa - SciPy - Matplotlib - IPython - Jupyter Notebook

Pastikan versi library sesuai dengan kebutuhan kode pada notebook.

## Batasan Analisis

-   Dataset terdiri atas 20 rekaman, yaitu 10 responden laki-laki dan 10
    responden perempuan.
-   Karakteristik suara dapat dipengaruhi oleh variasi individu, cara
    berbicara, intonasi, dan kondisi perekaman.
-   Estimasi F0 menggunakan pYIN sebagai fitur pendukung, bukan sebagai
    pengganti metode DTFT.
-   Analisis harmonik menggunakan satu segmen 100 ms per responden.
-   Estimasi formant menggunakan LPC pada segmen suara yang dianalisis
    dan tidak secara otomatis merepresentasikan satu bunyi vokal
    tertentu.

## Identitas Proyek

**Mata Kuliah:** Pengolahan Sinyal Digital\
**Program Studi:** S1 Sains Data\
**Institusi:** Universitas Negeri Surabaya

**Anggota Kelompok:** - Hariawan Napu - Naufal Zhafran Basalamah -
Nandana Rizky Andromeda

------------------------------------------------------------------------

Repository ini disusun sebagai dokumentasi implementasi dan analisis
proyek DTFT untuk keperluan pembelajaran Pengolahan Sinyal Digital.
