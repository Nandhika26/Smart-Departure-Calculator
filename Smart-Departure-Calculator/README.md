# Smart Departure Calculator

## Deskripsi
Smart Departure Calculator adalah program Python sederhana untuk membantu karyawan memperkirakan waktu keberangkatan menuju kantor. Program menghitung waktu berangkat berdasarkan jam masuk kerja, estimasi durasi perjalanan, dan waktu antisipasi kemacetan.

## Tujuan
Membantu pengguna merencanakan waktu keberangkatan agar memiliki perkiraan waktu perjalanan yang lebih teratur.

## Fitur
- Memasukkan jam masuk kerja dengan format `HH:MM`.
- Memasukkan estimasi durasi perjalanan dalam menit.
- Memasukkan waktu antisipasi kemacetan dalam menit.
- Memvalidasi format jam dan nilai durasi.
- Menghitung total waktu perjalanan.
- Menampilkan rekomendasi waktu keberangkatan.

## Teknologi
- Python 3

## Cara Menjalankan
1. Pastikan Python 3 sudah terpasang.
2. Unduh atau clone repository ini.
3. Buka terminal pada folder proyek.
4. Jalankan perintah:

```bash
python smart_departure_calculator.py
```

Program juga dapat dijalankan melalui Google Colab dengan mengunggah file Python atau menyalin isi kodenya ke satu cell.

## Contoh Penggunaan
Input:
- Jam masuk kerja: `08:00`
- Estimasi perjalanan: `90` menit
- Waktu antisipasi macet: `30` menit

Perhitungan:
- Total waktu perjalanan = 90 + 30 = 120 menit
- Rekomendasi waktu berangkat = 08:00 - 120 menit = 06:00

Output utama:
- Total waktu perjalanan: 120 menit
- Rekomendasi berangkat: 06:00

## IPO (Input - Process - Output)

### Input
1. Jam masuk kerja.
2. Estimasi durasi perjalanan.
3. Waktu antisipasi kemacetan.

### Process
1. Memvalidasi data yang dimasukkan.
2. Mengubah jam masuk kerja menjadi satuan menit.
3. Menjumlahkan durasi perjalanan dan waktu antisipasi.
4. Mengurangi jam masuk kerja dengan total waktu perjalanan.
5. Menyesuaikan hasil jika waktu keberangkatan melewati tengah malam.

### Output
1. Total waktu perjalanan.
2. Rekomendasi waktu keberangkatan.
3. Pesan kesalahan jika input tidak valid.

## Batasan
Program menggunakan estimasi durasi perjalanan yang dimasukkan pengguna. Program belum terhubung dengan GPS, peta, atau data kemacetan secara real-time. Hasil perhitungan merupakan perkiraan, bukan jaminan waktu tempuh.

## Struktur Folder
```text
Smart-Departure-Calculator/
├── README.md
├── smart_departure_calculator.py
├── flowchart/
│   └── flowchart.mmd
└── presentation/
    └── Smart_Departure_Calculator_Presentation.pptx
```
