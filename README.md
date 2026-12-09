# KasirWarungKu

Aplikasi kasir, manajemen stok, pencatatan keuangan, ekspor PDF, dan notifikasi pengingat latar belakang berbasis Android untuk mendukung pengelolaan operasional UMKM/warung.

## Fitur Utama
* **Manajemen Produk & Stok:** Tambah, cari, dan pantau produk (kode, nama, harga beli/HPP, harga jual, dan jumlah stok), dilengkapi perhitungan modal stok (HPP), indikator stok menipis (`<= 5`), dan label stok habis (`0`).
* **Kasir & Keranjang Belanja:** Pencarian produk cepat, pemilihan item, pengaturan jumlah (`+` / `-`), perhitungan total tagihan, dialog pembayaran beserta kembalian, serta pengurangan stok otomatis saat transaksi berhasil.
* **Riwayat Transaksi & Kas Keluar:** Melihat riwayat penjualan dan kas keluar, mencatat pengeluaran operasional warung (kas keluar), membagikan struk/ringkasan teks, serta mengekspor PDF.
* **Laporan Keuangan & Analitik:** Filter periode (*Pertanggal*, *Per Minggu*, *Per Bulan*, *Semua*), ringkasan omzet, laba kotor, total kas keluar, laba bersih akhir, grafik pemasukan vs kas keluar, serta daftar produk terlaris.
* **Ekspor Dokumen (`FileProvider`) & Notifikasi Latar Belakang (`WorkManager`):** Berbagi/membuka file PDF struk dan laporan melalui `FileProvider`, serta menjadwalkan/menguji notifikasi pengingat menggunakan `WorkManager`.

## Teknologi & Arsitektur
* **Bahasa & UI:** Kotlin, XML (`ViewBinding`), tema warna hangat oranye (`#E65100`) dan krem (`#FAF6F2`).
* **Arsitektur & Komponen Android:** `Room`, `ViewModel`, `LiveData`, `Navigation Component`, `WorkManager`, dan `FileProvider`.

## Cara Menjalankan Proyek
1. Buka folder proyek di **Android Studio**.
2. Tunggu proses *Gradle Sync* selesai dan pastikan *build* berhasil (`BUILD SUCCESSFUL`).
3. Hubungkan perangkat Android fisik atau jalankan emulator, lalu klik **Run (`▶`)**.

## Tim / Anggota & Keterangan Proyek
* **Nama / Anggota:
*  1. Hafid Ibnu Dakwan (240201011) — (Perancangan UI/UX, Database Room, Fitur Produk, Kasir, Riwayat, Laporan PDF, Notifikasi WorkManager, Pengujian, dan Dokumentasi)
*  2. Zahara Aulia (240201021) — Pendukung Dokumentasi / Presentasi Proyek
* **Mata Kuliah Mobile Programming 1:** Tugas Akhir Semester (UAS) — Pengembangan Aplikasi UMKM (*KasirWarungKu*)
* **Sumber & Alat Bantu:** Dokumentasi resmi Android Jetpack (`Room`, `ViewModel`, `LiveData`, `Navigation`, `WorkManager`, `FileProvider`) dan bantuan AI dalam pengembangan, serta penyusunan dokumentasi.