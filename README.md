# Tubes Struktur Data: Aplikasi Data Kejuaraan dan Perlombaan

Project Tugas Besar Praktikum Struktur Data menggunakan bahasa pemrograman C++. Aplikasi ini digunakan untuk mengelola data peserta, data kejuaraan/perlombaan, serta hubungan antara peserta dan perlombaan yang diikuti.

## Anggota Kelompok
1. **Ata Sirojul Fata Asna** - `108092500006`
2. **Mohammad Ilham Habibi** - `108092500034`
3. **Muhammad Istighfarin Fanani** - `108092500064`

## Struktur Data yang Digunakan
* **Doubly Linked List**: Mengelola data peserta (`peserta.h` & `peserta.cpp`).
* **Single Linked List**: Mengelola data kejuaraan/perlombaan (`lomba.h` & `lomba.cpp`).
* **Multi-Linked List**: Mengelola relasi *Many-to-Many* antara peserta dan kejuaraan (`relasi.h` & `relasi.cpp`).

## Fitur Utama
1. Menambahkan data peserta.
2. Menambahkan data kejuaraan/perlombaan.
3. Menghubungkan peserta dengan kejuaraan.
4. Menghapus data peserta beserta relasinya.
5. Menghapus data kejuaraan beserta relasinya.
6. Menampilkan seluruh peserta dan kejuaraan yang diikuti.
7. Menampilkan peserta pada kejuaraan tertentu.
8. Menampilkan kejuaraan yang diikuti peserta tertentu.
9. Menampilkan statistik kejuaraan terfavorit dan peserta dengan keikutsertaan paling sedikit.
10. Menampilkan master data peserta dan kejuaraan.

## Struktur File
* `main.cpp` — Program utama dan antarmuka menu konsol.
* `peserta.h` & `peserta.cpp` — Implementasi Doubly Linked List untuk data peserta.
* `lomba.h` & `lomba.cpp` — Implementasi Single Linked List untuk data perlombaan.
* `relasi.h` & `relasi.cpp` — Implementasi Multi-Linked List untuk relasi peserta dan lomba.
* `TubesStrukturData.cbp` — File konfigurasi proyek Code::Blocks.

## Teknologi
* **Bahasa Pemrograman**: C++
* **IDE**: Code::Blocks
* **Version Control**: Git dan GitHub

## Cara Menjalankan Program
1. Unduh atau *clone* repositori ini ke komputer lokal.
2. Buka file **`TubesStrukturData.cbp`** menggunakan aplikasi **Code::Blocks**.
3. Lakukan **Build** proyek (`Ctrl + F9`).
4. **Jalankan** program (`Ctrl + F10` atau tekan `F9` untuk *Build and Run*).
