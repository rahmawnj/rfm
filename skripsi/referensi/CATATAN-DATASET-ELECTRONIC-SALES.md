# Catatan Dataset Alternatif: Electronic Sales (Sep 2023–Sep 2024)

## Sumber Dataset

- **Nama:** Customer Purchase Behavior - Electronic Sales Data (Sep 2023–Sep 2024)
- **Platform:** Kaggle
- **Pembuat:** Cameron Seamons
- **URL:** https://www.kaggle.com/datasets/cameronseamons/electronic-sales-sep2023-sep2024
- **Nama file CSV yang ditemukan pada referensi:** `Electronic_sales_Sep2023-Sep2024.csv`
- **Periode data:** September 2023–September 2024 (perlu diverifikasi kembali dari file asli).

## Gambaran Awal Isi Dataset

Referensi publik yang menggunakan dataset ini menyebutkan atribut seperti:

- Identitas pelanggan: `Customer ID`
- Informasi demografis: `Age`, `Gender`
- Keanggotaan: `Loyalty Member`
- Informasi produk: `Product Type`, `SKU`
- Transaksi: `Quantity`, `Unit Price`, `Total Price`, `Purchase Date`, `Order Status`, `Payment Method`
- Informasi tambahan: `Rating`, `Shipping Type`, `Add-ons Purchased`, `Add-on Total`

Salah satu proyek publik yang memakai dataset ini melaporkan 20.000 baris dan 16 kolom. Angka dan daftar atribut tersebut merupakan informasi awal dari referensi sekunder, bukan hasil pemeriksaan file CSV asli. Verifikasi ulang struktur, jumlah baris, nilai kosong, duplikasi, rentang tanggal, serta kategori aktual setelah dataset diunduh.

## Catatan untuk Penelitian

Dataset ini disimpan sebagai **kandidat dataset alternatif / bahan kajian**, bukan sebagai pengganti otomatis dataset Olist yang sedang digunakan pada draf BAB I.

Potensi analisis yang dapat dikaji setelah pemeriksaan data:
- Segmentasi pelanggan berdasarkan perilaku transaksi.
- Pembentukan variabel RFM jika definisi transaksi, tanggal acuan, dan nilai pembelian mendukung.
- Segmentasi atau analisis produk berdasarkan jenis produk, SKU, kuantitas, dan nilai penjualan, dengan unit analisis yang dirumuskan secara tepat.

## Hal yang Wajib Diperiksa Sebelum Dipakai

1. Unduh CSV asli dari Kaggle dan pastikan versi dataset yang digunakan.
2. Periksa apakah satu baris merepresentasikan satu transaksi, satu item, atau unit pencatatan lain.
3. Periksa apakah `Customer ID` berulang dan apakah pelanggan memiliki transaksi pada tanggal yang berbeda. Ini penting jika ingin menghitung RFM.
4. Periksa status pesanan (`Order Status`), terutama transaksi dibatalkan atau dikembalikan, sebelum menentukan transaksi yang masuk perhitungan.
5. Pastikan definisi `Total Price`, `Quantity`, dan `Unit Price` konsisten; hindari menghitung nilai transaksi ganda.
6. Periksa apakah data merupakan data transaksi nyata, data sintetis, atau data simulasi berdasarkan keterangan resmi pembuat dataset. Jangan menyebutnya sebagai data transaksi riil sebelum hal tersebut terkonfirmasi.
7. Dokumentasikan versi, tanggal unduh, lisensi, dan ketentuan penggunaan dataset.

## Status

- [x] Tautan dataset dicatat di repository.
- [ ] File CSV asli belum disimpan atau diperiksa dalam catatan ini.
- [ ] Struktur dan kualitas data belum diverifikasi secara langsung.
- [ ] Kelayakan dataset untuk topik penelitian belum diputuskan.

---
**Catatan:** Penyimpanan tautan ini tidak mengubah judul, dataset, maupun isi BAB I yang sedang menggunakan Brazilian E-Commerce Public Dataset by Olist.
