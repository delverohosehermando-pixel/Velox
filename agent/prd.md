# Product Requirements Document (PRD)
## Sistem Informasi Rental Mobil Pribadi Velox

| Informasi | Keterangan |
|---|---|
| Nama produk | Sistem Informasi Rental Mobil Pribadi (Velox) |
| Kode dokumen | PRD-VELOX-001 |
| Versi | 1.0 |
| Tanggal acuan | 15 Oktober 2026 |
| Sumber utama | SRS-VELOX-001 versi 1.0 — SRS TUGAS BENAR |
| Penyusun SRS | Delvero Hose Hermando dan Noriani — Kelompok 8 |
| Mata kuliah / dosen | Rekayasa Web / Rudy Hartono, M.Kom |
| Program studi | Sistem Informasi |
| Status | Draf berdasarkan SRS; menunggu validasi pemilik usaha |

> Dokumen ini mengubah kebutuhan dalam SRS menjadi ringkasan kebutuhan produk dan acuan implementasi. Isi yang belum ditetapkan dalam SRS ditandai sebagai **belum ditentukan**, bukan diasumsikan sebagai keputusan final.

---

## 1. Ringkasan Produk

Velox adalah aplikasi web untuk mendukung operasional usaha rental mobil pribadi. Sistem memusatkan pengelolaan data kendaraan, pelanggan, jadwal sewa, pemesanan, pembayaran, pengembalian, dan laporan yang sebelumnya dicatat secara manual melalui buku dan ponsel.

Pelanggan dapat melihat mobil, tarif, dan ketersediaan; mengirim pengajuan sewa; serta memeriksa status dan riwayat pemesanan menggunakan kode pemesanan tanpa harus login. Admin/pemilik melakukan login untuk mengelola seluruh kegiatan administrasi.

### 1.1 Masalah yang diselesaikan

- Pencatatan pelanggan, jadwal, pembayaran, dan pengembalian masih tersebar di buku dan ponsel.
- Admin harus memeriksa jadwal secara manual sehingga pencarian informasi lambat dan risiko bentrok jadwal meningkat.
- Pelanggan membutuhkan informasi harga, ketersediaan, dan status pemesanan yang lebih jelas.
- Pemilik membutuhkan rekap pemesanan, pendapatan, riwayat penyewaan, dan keterlambatan pengembalian.

### 1.2 Tujuan bisnis

| ID | Tujuan | Indikator keberhasilan dari SRS |
|---|---|---|
| KB-01 | Mengurangi kesalahan pencatatan dan bentrok jadwal melalui pengelolaan jadwal terpusat. | Sistem menolak konfirmasi pemesanan yang bertabrakan untuk kendaraan yang sama. |
| KB-02 | Mempermudah pengelolaan mobil, pelanggan, tarif, jadwal, dan administrasi sewa. | Admin dapat menambah, melihat, mengubah, dan mencari data; target pencarian maksimal 3 detik pada kondisi pengujian yang ditetapkan. |
| KB-03 | Meningkatkan pelayanan melalui informasi ketersediaan, harga, status pemesanan, dan transaksi yang jelas. | Pelanggan dapat melihat informasi mobil/tarif; admin dapat menelusuri status pemesanan dan riwayat pembayaran. |

## 2. Pengguna dan Hak Akses

| Pengguna | Kebutuhan | Hak akses |
|---|---|---|
| Pelanggan | Mengetahui pilihan mobil, harga, periode yang tersedia, mengajukan sewa, dan memeriksa status. | Melihat halaman publik, mengirim formulir pemesanan, menerima kode, serta melihat status/riwayat yang terkait dengan kode tersebut. Tidak memerlukan akun/login. |
| Admin/Pemilik | Mengelola operasional rental dan memantau transaksi. | Login; mengelola mobil, pelanggan, pemesanan, pembayaran, pengembalian, dan laporan. |

**Aturan akses:** hanya Admin/Pemilik yang masuk melalui autentikasi untuk membuka halaman administrasi. Kode pemesanan digunakan pelanggan untuk melihat pemesanan miliknya; sistem tidak boleh menampilkan pemesanan pelanggan lain.

## 3. Ruang Lingkup Produk

### 3.1 Termasuk dalam versi awal

1. Halaman beranda dan informasi layanan.
2. Katalog mobil, detail kendaraan, tarif, dan informasi ketersediaan berdasarkan periode.
3. Formulir pemesanan online berisi data pelanggan, mobil, tanggal/waktu mulai, tanggal/waktu kembali, dan catatan opsional.
4. Pembuatan kode pemesanan dan halaman berhasil.
5. Pemeriksaan status dan riwayat pemesanan menggunakan kode.
6. Login Admin/Pemilik.
7. Pengelolaan data mobil dan pelanggan.
8. Verifikasi pengajuan: terima atau tolak.
9. Pencatatan pembayaran manual (tunai atau transfer bank).
10. Pencatatan pengembalian, kondisi kendaraan, dan keterlambatan.
11. Laporan pemesanan, pendapatan, riwayat sewa, serta status kendaraan.
12. Pencarian data dan perlindungan data sesuai hak akses.

### 3.2 Di luar ruang lingkup versi awal

- Integrasi pembayaran otomatis/payment gateway.
- Pelacakan lokasi kendaraan menggunakan GPS.
- Notifikasi WhatsApp otomatis dan email otomatis.

Fitur tersebut dapat dipertimbangkan pada tahap pengembangan berikutnya. Pembayaran versi awal dicatat admin setelah diterima secara tunai atau melalui transfer bank manual.

## 4. Alur Produk Utama

### 4.1 Alur pelanggan

1. Pelanggan membuka beranda dan memilih menu mobil.
2. Pelanggan memilih tanggal/waktu mulai dan kembali, kemudian mencari ketersediaan.
3. Sistem menampilkan mobil dan tarif; ketersediaan dihitung terhadap jadwal sewa dan status kendaraan.
4. Pelanggan membuka detail mobil dan mengisi data diri serta detail pemesanan.
5. Sistem memvalidasi kolom wajib, periode, dan konflik jadwal.
6. Jika valid, sistem menyimpan pengajuan dengan status **Menunggu Verifikasi** dan menghasilkan kode pemesanan.
7. Pelanggan menyimpan kode tersebut dan menggunakannya pada halaman Cek Status & Riwayat.

### 4.2 Alur admin

1. Admin login dengan username/email dan kata sandi.
2. Admin masuk ke dashboard.
3. Admin mengelola data mobil dan pelanggan.
4. Admin membuka pengajuan, memeriksa data dan ketersediaan terkini, lalu menerima atau menolak.
5. Admin mencatat pembayaran dan metode pembayaran.
6. Admin mencatat waktu serta kondisi pengembalian kendaraan.
7. Admin melihat laporan sesuai periode.

### 4.3 Aturan bisnis penting

- Pengajuan pelanggan bukan konfirmasi akhir; status awalnya **Menunggu Verifikasi**.
- Admin harus memeriksa kembali ketersediaan saat akan menyetujui pengajuan.
- Sistem tidak boleh mengizinkan dua pemesanan terkonfirmasi/aktif yang waktunya bertabrakan untuk mobil yang sama.
- Jika tanggal/waktu tidak valid atau mobil tidak tersedia, sistem menolak proses terkait dan meminta pengguna memperbaiki periode atau memilih mobil lain.
- Mobil yang sedang diperiksa atau tidak layak disewa tidak boleh ditampilkan tersedia.
- Mobil yang memiliki riwayat penyewaan sebaiknya dinonaktifkan, bukan dihapus permanen, agar riwayat transaksi tetap terjaga.
- Status pembayaran menjadi lunas hanya jika jumlah pembayaran memenuhi jumlah yang wajib dibayar sesuai aturan usaha.
- Pendapatan pada laporan dihitung dari transaksi pembayaran yang tercatat.
- Pelanggan hanya dapat melihat pemesanan terkait kode yang dimasukkan.

## 5. Kebutuhan Fungsional

Prioritas: **M** = Must have, **S** = Should have, **C** = Could have, **W** = Won't have saat ini.

| ID | Fitur | Kebutuhan produk | Prioritas |
|---|---|---|---|
| KF-01 | Autentikasi admin | Sistem menyediakan login admin dengan kredensial valid dan menolak akses administrasi yang belum terautentikasi. | M |
| KF-02 | Pengelolaan mobil | Admin dapat menambah, melihat, mengubah, dan menonaktifkan mobil beserta jenis kendaraan, tarif, dan statusnya. | M |
| KF-03 | Pengelolaan pelanggan | Sistem menyimpan data pelanggan dan memungkinkan admin mencari serta memperbaruinya. | M |
| KF-04 | Informasi/ketersediaan | Sistem menampilkan mobil, tarif, dan ketersediaan berdasarkan tanggal serta waktu sewa yang dipilih. | M |
| KF-05 | Pemesanan | Pelanggan mengirim data diri, memilih mobil, mengisi periode sewa/kembali, lalu memperoleh kode setelah pengajuan berhasil. | M |
| KF-06 | Verifikasi pemesanan | Admin memeriksa data pelanggan dan ketersediaan, lalu menerima atau menolak pengajuan. | M |
| KF-07 | Pembayaran | Admin mencatat jumlah, tanggal, metode (tunai/transfer bank manual), dan status pembayaran. | M |
| KF-08 | Laporan | Sistem menyediakan laporan pemesanan harian/bulanan, pendapatan, riwayat sewa, serta kendaraan tersedia/disewa. | M |
| KF-09 | Pengembalian/pengingat | Admin mencatat jadwal, waktu aktual, dan kondisi kendaraan; sistem menandai keterlambatan dan menampilkan pengingat jadwal kepada admin. | S |
| KF-10 | Keamanan data | Sistem membatasi akses berdasarkan peran, melindungi kredensial, dan hanya menampilkan data pelanggan kepada pihak berwenang. | M |
| KF-11 | Riwayat pemesanan | Pelanggan melihat status dan riwayat pemesanannya sendiri melalui kode pemesanan. | S |
| KF-12 | Pencarian data | Admin mencari mobil, pelanggan, dan pemesanan menggunakan kata kunci/identitas yang sesuai. | S |
| KF-13 | Notifikasi/GPS | Notifikasi WhatsApp/email otomatis dan pelacakan GPS disiapkan untuk tahap berikutnya, bukan versi awal. | W |

## 6. Kebutuhan Non-Fungsional

| ID | Kategori | Target/kriteria dari SRS | Prioritas |
|---|---|---|---|
| KNF-01 | Kinerja | Halaman utama, daftar mobil, dan hasil pencarian maksimal 3 detik untuk sekurangnya 95% dari sedikitnya 20 permintaan berulang pada kondisi uji yang ditetapkan. | M |
| KNF-02 | Keamanan | Kata sandi disimpan sebagai hash yang sesuai; kontrol akses berbasis peran; HTTPS pada produksi; pengujian mengacu OWASP. | M |
| KNF-03 | Kegunaan | Sedikitnya 4 dari 5 calon pengguna menyelesaikan tugas utama tanpa bantuan; pelanggan mengajukan pemesanan maksimal 5 tahap utama (di luar verifikasi admin). | M |
| KNF-04 | Aksesibilitas | Menerapkan prinsip WCAG 2.1 tingkat AA pada halaman utama, daftar mobil, formulir, dan dashboard. | S |
| KNF-05 | Kompatibilitas | Responsif pada lebar 360, 768, dan 1366 piksel; berjalan pada versi stabil terbaru Chrome dan Edge. | M |
| KNF-06 | Ketersediaan | Halaman informasi kendaraan dan formulir ditargetkan dapat diakses 24 jam; target uptime bulanan 99% pada hosting produksi. | S |
| KNF-07 | Skalabilitas | Menangani sedikitnya 10 sesi pengguna bersamaan pada pengujian awal tanpa kegagalan fungsi utama. | S |
| KNF-08 | Keterpeliharaan | Kode sumber memakai version control; tersedia dokumentasi instalasi, konfigurasi, skema basis data, backup, dan pemulihan. | S |
| KNF-09 | Privasi/kepatuhan | Pengumpulan data dibatasi pada kebutuhan rental; data identitas/transaksi dilindungi; aturan akses, retensi, dan penghapusan diterapkan sesuai kebijakan dan peraturan yang berlaku. | M |
| KNF-10 | SEO | Halaman publik memiliki judul sesuai, struktur heading jelas, dan URL mudah dipahami. | C |

## 7. Kebutuhan Antarmuka dan Halaman

Rincian visual dan komponen antarmuka dijelaskan di `design.md`. Daftar halaman yang ditunjukkan dalam dokumen Desain UI:

| No. | Halaman | Pengguna |
|---|---|---|
| 01 | Beranda | Publik |
| 02 | Daftar Mobil & Ketersediaan | Publik |
| 03 | Detail Mobil | Publik |
| 04 | Form Pemesanan | Publik |
| 05 | Pemesanan Berhasil — Kode | Pelanggan |
| 06 | Cek Status & Riwayat | Pelanggan |
| 07 | Login Admin | Admin |
| 08 | Dashboard Admin | Admin |
| 09 | Kelola Data Mobil | Admin |
| 10 | Kelola Data Pelanggan | Admin |
| 11 | Verifikasi Pemesanan | Admin |
| 12 | Detail Pembayaran | Admin |
| 13 | Laporan | Admin |
| 14 | Pengembalian Kendaraan | Admin |
| 15 | Validasi / Error State | Publik dan Admin |
| 16 | Detail Pemesanan Admin | Admin |

## 8. Data Produk

Entitas konseptual yang tercantum di SRS:

| Entitas | Atribut utama |
|---|---|
| Pengguna | `id_pengguna`, nama, email/username, `kata_sandi_hash`, peran, status |
| Pelanggan | `id_pelanggan`, `id_pengguna` (opsional), nama, nomor_telepon, nomor_identitas, alamat |
| Mobil | `id_mobil`, nomor_polisi, merek, model, jenis, tarif_sewa, status |
| Pemesanan | `id_pemesanan`, `id_pelanggan`, `id_mobil`, periode, status |
| Pembayaran | `id_pembayaran`, `id_pemesanan`, tanggal_pembayaran, jumlah, metode, status |
| Pengembalian | `id_pengembalian`, `id_pemesanan`, waktu_pengembalian_aktual, kondisi_kendaraan, catatan |

Catatan: SRS menyebut `id_pengguna` pelanggan sebagai opsional jika autentikasi pelanggan diterapkan. Alur produk dan desain UI versi ini tidak menyediakan login pelanggan; pelanggan mengakses status/riwayat menggunakan kode pemesanan. Detail implementasi skema perlu diselaraskan pada tahap desain basis data.

## 9. Metrik Keberhasilan Produk

- Tidak ada pemesanan yang disetujui untuk mobil yang sama pada periode yang bertabrakan.
- Admin dapat mengelola dan mencari data melalui sistem dengan target pencarian maksimal 3 detik pada kondisi uji.
- Pelanggan dapat melihat tarif dan informasi ketersediaan sebelum mengirim pengajuan.
- Pelanggan memperoleh kode setelah pengajuan berhasil dan dapat memeriksa status/riwayat dengan kode tersebut.
- Pengujian kinerja, kegunaan, kompatibilitas, keamanan, dan aksesibilitas memenuhi target KNF pada Bagian 6.

## 10. Batasan, Asumsi, dan Hal yang Belum Diputuskan

### 10.1 Batasan dari SRS

- Anggaran usaha terbatas.
- Sistem harus dapat diakses melalui HP dan komputer serta tidak memerlukan perangkat spesifikasi tinggi.
- Tenggat pengembangan ditargetkan sampai akhir semester ganjil (semester 5).
- Koneksi internet diperlukan.
- Teknologi server, basis data, dan hosting belum ditetapkan dalam wawancara.

### 10.2 Keputusan implementasi yang belum ditetapkan sumber

Hal-hal berikut perlu dikonfirmasi sebelum implementasi final: jam operasional admin; aturan perhitungan durasi dan tarif; uang muka/denda; detail status pemesanan selain status yang ditampilkan pada wireframe; format dan masa berlaku kode pemesanan; kebijakan retensi data; teknologi server/basis data/hosting; serta detail validasi nomor identitas dan kontak.

## 11. Risiko dan Mitigasi Produk

| Risiko | Dampak | Mitigasi yang diturunkan dari kebutuhan |
|---|---|---|
| Jadwal bentrok | Dua pelanggan mengharapkan mobil yang sama. | Periksa ketersediaan saat pencarian dan lakukan pemeriksaan ulang sebelum admin menyetujui. |
| Data pelanggan terbuka | Pelanggaran privasi. | Batasi akses admin dan tampilkan hanya riwayat yang terkait dengan kode pelanggan. |
| Data mobil/transaksi terhapus | Riwayat tidak lengkap. | Nonaktifkan mobil yang sudah memiliki riwayat; dokumentasikan backup/pemulihan. |
| Admin terlambat memproses | Pengajuan menumpuk. | Status menunggu verifikasi ditampilkan dengan jelas; admin melihat daftar pengajuan. |
| Keterbatasan anggaran | Integrasi meningkatkan biaya. | Tunda payment gateway, GPS, dan notifikasi otomatis pada versi awal. |

## 12. Referensi dan Keterlacakan

- `SRS TUGAS BENAR_Sistem_Informasi_Rental_Mobil_Velox_Lengkap.pdf`, SRS-VELOX-001 versi 1.0, khususnya ruang lingkup, stakeholder, kebutuhan fungsional, model data, KNF, dan prioritisasi.
- `Desain UI.pdf`, 16 rancangan/wireframe halaman Velox.
- Standar yang disebut dalam SRS: ISO/IEC/IEEE 29148:2018, WCAG 2.1, OWASP, serta UU No. 27 Tahun 2022 (dicantumkan sebagai referensi pada SRS; penerapan rinci perlu ditinjau pada tahap implementasi).

| Kebutuhan | Bagian produk/desain terkait |
|---|---|
| KF-01, KF-10 | Login Admin, Dashboard, seluruh halaman admin |
| KF-02, KF-03, KF-12 | Kelola Data Mobil, Kelola Data Pelanggan |
| KF-04 | Daftar Mobil & Ketersediaan, Detail Mobil |
| KF-05, KF-11 | Form Pemesanan, Pemesanan Berhasil, Cek Status & Riwayat |
| KF-06 | Verifikasi Pemesanan, Detail Pemesanan Admin |
| KF-07 | Detail Pembayaran |
| KF-08 | Laporan |
| KF-09 | Pengembalian Kendaraan |
| KNF-01, KNF-03, KNF-05 | Seluruh halaman responsif dan alur pelanggan |
| KNF-02, KNF-09 | Login, kontrol akses, pembatasan data pelanggan |
| KNF-04 | Seluruh komponen form, navigasi, tabel, dan status |
| KNF-06, KNF-07, KNF-08 | Operasional aplikasi, pengujian, dokumentasi, dan pemeliharaan |

---
**Akhir dokumen PRD — Velox**
