# 🏪 Sistem Manajemen Inventaris Toko

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?logo=python&logoColor=white)
![Antarmuka](https://img.shields.io/badge/Antarmuka-Konsol-black)
![Dependensi](https://img.shields.io/badge/Dependensi-Pustaka%20Standar-brightgreen)

Aplikasi konsol berbasis teks untuk mengelola stok, harga, dan penjualan mingguan sebuah toko. Proyek satu file ini juga menjadi media belajar **konsep dasar pemrograman dan struktur data** dengan Python.

## 👤 Penulis

| Nama | NIM |
|---|---|
| ACHMAD ROZAAQ ADIPRAYITNO | 2609116098 |

## 📑 Daftar Isi

- [Fitur](#-fitur)
- [Cara Menjalankan](#-cara-menjalankan)
- [Contoh Tampilan](#-contoh-tampilan)
- [Konsep yang Diterapkan](#-konsep-yang-diterapkan)
- [Struktur Data](#-struktur-data)
- [Flag Status Bitwise](#-flag-status-bitwise)
- [Kompleksitas Algoritma](#-kompleksitas-algoritma)
- [Pengujian](#-pengujian)
- [Keterbatasan](#-keterbatasan)

## ✨ Fitur

| Menu | Fitur | Keterangan |
|:---:|---|---|
| 1 | Tampilkan data | Tabel inventaris dengan format rapi |
| 2 | Tambah barang | Dilengkapi validasi input dan kode unik |
| 3 | Transaksi | Penjualan dan restok |
| 4 | Cari barang | Linear Search berdasarkan kode atau nama |
| 5 | Urutkan | Stok atau harga (Bubble Sort), nama (Selection Sort) |
| 6 | Kelola flag | Mengubah status Diskon dan Pecah Belah dengan XOR |
| 7 | Laporan penjualan | Matriks penjualan 4 minggu, total, dan rata-rata |
| 8 | Nilai persediaan | Perhitungan rekursif dengan jejak *call stack* |
| 9 | Laboratorium konsep | Demo tipe data, *casting*, presisi *float*, dan memori |
| 0 | Keluar | Keluar dengan konfirmasi |

## 🚀 Cara Menjalankan

**Prasyarat:** Python 3.8 atau lebih baru. Tidak perlu memasang pustaka tambahan.

Unduh atau *clone* repositori ini, buka terminal di folder proyek, lalu jalankan:

```bash
python inventaris_toko.py
```

Di sebagian sistem Linux dan macOS, gunakan `python3`.

Lima data barang contoh sudah tersedia saat program dibuka.

## 🖥 Contoh Tampilan

```text
No | Kode | Nama Barang          |   Stok |    Harga (Rp) | Flag
------------------------------------------------------------------------
 1 | 105  | Beras 5 Kg           |     40 |        78,000 | T---
 2 | 101  | Gelas Kaca           |      4 |        12,500 | TR-P
 3 | 110  | Minyak Goreng 1 L    |     25 |        19,500 | T-D-
 4 | 103  | Gula Pasir 1 Kg      |      0 |        17,500 | ----
 5 | 108  | Piring Keramik       |     18 |        22,000 | T--P
------------------------------------------------------------------------
Flag: T=Tersedia  R=Stok Rendah  D=Diskon 10%  P=Pecah Belah
```

## 🧠 Konsep yang Diterapkan

| Konsep | Lokasi di kode |
|---|---|
| `for`, `while`, perulangan bersarang | `laporan_penjualan`, `bubble_sort`, `selection_sort` |
| `do-while` (simulasi) | `input_ya_tidak` |
| Label dan `goto` (simulasi) | `main` |
| *Char array* dan manipulasi string | `buat_char_array`, `kapital_char`, `bandingkan_char`, `mengandung_char` |
| Array 1D dan matriks 2D | `nama_list`, `data`, `jual` |
| Batas tipe data | `input_bilangan`, `menu_transaksi`, `demo_batas_tipe` |
| *Type casting* dan *operator precedence* | `demo_casting_presedensi` |
| Operasi bitwise | `perbarui_flag`, `teks_flag`, `menu_flag` |
| Presisi *floating-point* | `harga_jual`, `demo_float` |
| Parameter, nilai balik, dan memori | `ubah_parameter`, `demo_memori` |
| Linear Search | `cari_kode`, `cari_nama` |
| Bubble Sort dan Selection Sort | `bubble_sort`, `selection_sort` |
| Rekursi | `nilai_persediaan` |

### Catatan tentang simulasi

Python tidak menyediakan beberapa fitur yang umum di C/C++, sehingga proyek ini menirunya:

| Fitur | Cara simulasi |
|---|---|
| `do-while` | `while True` dengan pemeriksaan syarat dan `break` di akhir |
| Label dan `goto` | Variabel `label` yang diproses oleh satu perulangan *dispatcher* |
| *Char array* | `bytearray` berukuran tetap dengan terminator `\0` |
| Batas tipe primitif | Pemeriksaan batas manual, serta demo *overflow* dengan `ctypes` |

## 🗂 Struktur Data

Program memakai tiga struktur paralel. Indeks yang sama merujuk ke barang yang sama.

```text
nama_list[i]  ->  char array nama barang (maksimal 20 karakter)
data[i]       ->  [kode, stok, harga, flag]
jual[i]       ->  [minggu_1, minggu_2, minggu_3, minggu_4]
```

Saat pengurutan, fungsi `tukar` memindahkan ketiganya sekaligus agar data tetap sinkron.

| Data | Batas |
|---|---|
| Jumlah barang | 20 |
| Kode barang | 100 – 999 |
| Stok dan penjualan per minggu | 0 – 65.535 (setara `uint16`) |
| Harga | 1 – 2.147.483.647 (batas atas `int32`) |

## 🚩 Flag Status Bitwise

Empat status disimpan dalam satu bilangan bulat.

| Bit | Nilai biner | Kode | Arti | Pengaturan |
|:---:|:---:|:---:|---|---|
| 0 | `0001` | T | Tersedia | Otomatis (stok > 0) |
| 1 | `0010` | R | Stok rendah | Otomatis (stok 1–5) |
| 2 | `0100` | D | Diskon 10% | Manual |
| 3 | `1000` | P | Pecah belah | Manual |

Contoh: nilai `1011` berarti barang **tersedia**, **stoknya rendah**, dan **pecah belah**.

## ⏱ Kompleksitas Algoritma

`n` adalah jumlah barang. Waktu pencarian nama juga bergantung pada panjang teks, yang di sini dibatasi 20 karakter.

| Algoritma | Terbaik | Terburuk | Memori tambahan |
|---|:---:|:---:|:---:|
| Linear Search (kode) | O(1) | O(n) | O(1) |
| Bubble Sort (berhenti lebih awal) | O(n) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(1) |
| Rekursi nilai persediaan | O(n) | O(n) | O(n) pada *call stack* |

## 🧪 Pengujian

Diuji pada **Python 3.13**:

- Pemeriksaan sintaks.
- Menu utama dengan input otomatis, termasuk sejumlah input tidak valid.
- Hasil pengurutan dan sinkronisasi ketiga struktur data.
- Pencarian dan perbandingan *char array* terhadap fungsi bawaan Python pada 3.000 pasangan teks acak.
- Hasil rekursi terhadap perhitungan biasa.
- Penolakan barang ke-21.

Tidak semua cabang input diuji, dan versi Python 3.8 belum diuji secara langsung.

## ⚠ Keterbatasan

- Data hanya tersimpan di memori dan akan kembali ke data contoh saat program dibuka ulang.
- Belum ada fitur ubah nama, ubah harga, atau hapus barang.
- Nama barang hanya menerima karakter ASCII.
- Riwayat transaksi satu per satu tidak disimpan, hanya total unit terjual per minggu.
