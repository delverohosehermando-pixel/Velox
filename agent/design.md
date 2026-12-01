# UI/UX Design Document
## Sistem Informasi Rental Mobil Pribadi Velox

| Informasi | Keterangan |
|---|---|
| Kode dokumen | DESIGN-VELOX-001 |
| Versi | 1.0 |
| Sumber desain | `Desain UI.pdf` (16 wireframe) |
| Acuan kebutuhan | `SRS-VELOX-001` versi 1.0 |
| Framework CSS | **Bootstrap 5** (disarankan Bootstrap 5.3.3) |
| Jenis aplikasi | Web responsif untuk HP dan komputer |

> Dokumen ini menerjemahkan 16 wireframe dalam file Desain UI menjadi pedoman tampilan dan implementasi. Susunan halaman serta fungsi mengikuti wireframe dan SRS. Warna/ukuran yang tidak ditentukan secara eksplisit dalam sumber merupakan rekomendasi desain agar tampilan konsisten.

---

## 1. Tujuan Desain

Membuat antarmuka Velox yang sederhana, konsisten, responsif, dan mudah digunakan oleh pelanggan maupun admin. Pelanggan harus dapat menemukan mobil, mengajukan pemesanan, dan mengecek status tanpa akun. Admin/pemilik menggunakan login untuk mengelola data dan transaksi.

## 2. Prinsip Desain

1. **Sederhana:** tampilkan informasi inti dan hindari langkah yang tidak diperlukan.
2. **Konsisten:** navbar publik, sidebar admin, tombol, form, tabel, dan label status memakai pola yang sama.
3. **Responsif:** nyaman digunakan pada ponsel, tablet, dan desktop.
4. **Jelas:** tarif, periode, ketersediaan, status pemesanan, dan pesan validasi mudah ditemukan.
5. **Aman:** data pribadi dan riwayat pelanggan tidak ditampilkan kepada pihak yang tidak berwenang.
6. **Aksesibel:** label form jelas, kontras memadai, navigasi keyboard, dan teks alternatif untuk gambar.

## 3. Teknologi dan Struktur CSS

### 3.1 Framework

Gunakan Bootstrap 5.3.3 sebagai framework CSS dan komponen antarmuka. Bootstrap Icons dapat digunakan sebagai pustaka ikon tambahan. Hindari ketergantungan pada jQuery untuk komponen Bootstrap 5.

Contoh pemanggilan Bootstrap melalui CDN:

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
  rel="stylesheet"
>
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css"
  rel="stylesheet"
>
```

Letakkan JavaScript bundle Bootstrap sebelum penutup `</body>` jika menggunakan navbar collapse, dropdown, modal, atau komponen interaktif lain:

```html
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
```

### 3.2 Komponen Bootstrap yang digunakan

| Kebutuhan UI | Komponen Bootstrap |
|---|---|
| Layout dan lebar konten | `.container`, `.container-fluid`, `.row`, `.col-*` |
| Navbar publik | `.navbar`, `.navbar-expand-lg`, `.navbar-toggler` |
| Sidebar admin | `.d-flex`, `.flex-column`, `.offcanvas` untuk layar kecil |
| Kartu mobil | `.card`, `.card-img-top`, `.card-body` |
| Form | `.form-label`, `.form-control`, `.form-select`, `.form-text` |
| Tombol | `.btn`, `.btn-primary`, `.btn-outline-*` |
| Status | `.badge`, `.alert` |
| Data admin | `.table`, `.table-responsive` |
| Dashboard | `.card`, `.row`, `.progress` bila diperlukan |
| Navigasi halaman | `.pagination`, `.breadcrumb` |
| Dialog konfirmasi | `.modal` |
| Pesan hasil/error | `.alert`, `.toast` |
| Jarak dan tipografi | utility `.p-*`, `.m-*`, `.gap-*`, `.text-*`, `.fw-*` |

### 3.3 Rekomendasi token visual

Warna berikut adalah rekomendasi implementasi, bukan nilai warna yang dinyatakan dalam wireframe.

| Token | Nilai rekomendasi | Penggunaan |
|---|---|---|
| Primary | `#173B63` | Navbar, tombol utama, judul penting |
| Primary dark | `#102A46` | Hover/area penekanan |
| Accent | `#F4B544` | Aksen dan elemen perhatian |
| Background | `#F5F7FA` | Latar halaman |
| Surface | `#FFFFFF` | Kartu, tabel, form |
| Text | `#263445` | Teks utama |
| Muted | `#6C757D` | Deskripsi dan metadata |
| Success | Bootstrap success | Tersedia, lunas, selesai |
| Warning | Bootstrap warning | Menunggu verifikasi, sebagian |
| Danger | Bootstrap danger | Ditolak, terlambat, error |
| Info | Bootstrap info | Informasi dan bantuan |

Gunakan variabel CSS agar mudah diubah:

```css
:root {
  --velox-primary: #173b63;
  --velox-primary-dark: #102a46;
  --velox-accent: #f4b544;
  --velox-bg: #f5f7fa;
  --velox-text: #263445;
}

body {
  background: var(--velox-bg);
  color: var(--velox-text);
}

.btn-velox {
  --bs-btn-color: #fff;
  --bs-btn-bg: var(--velox-primary);
  --bs-btn-border-color: var(--velox-primary);
  --bs-btn-hover-bg: var(--velox-primary-dark);
  --bs-btn-hover-border-color: var(--velox-primary-dark);
}
```

## 4. Layout Global

### 4.1 Halaman publik/pelanggan

- Navbar menampilkan brand **VELOX** dan menu Beranda, Mobil, Status, Kontak, serta tombol Login.
- Konten menggunakan `.container` dengan jarak antarbagian konsisten.
- Footer memuat identitas/tautan informasi yang relevan jika dibutuhkan.
- Pada layar kecil, navbar berubah menjadi menu collapse.
- Pelanggan tidak membuat akun dan tidak melakukan login untuk pemesanan maupun cek status.

### 4.2 Halaman admin

- Sidebar menampilkan VELOX dan menu: Dashboard, Data Mobil, Pelanggan, Pemesanan, Pembayaran, Laporan, Pengembalian, Logout.
- Area konten berada di sebelah kanan sidebar.
- Sidebar dapat berubah menjadi offcanvas pada layar ponsel.
- Tabel dibungkus `.table-responsive`.
- Semua halaman admin hanya dapat dibuka setelah autentikasi berhasil.

### 4.3 Breakpoint responsif

| Ukuran | Perilaku |
|---|---|
| Mobile `<576px` | Satu kolom; navbar collapse; sidebar offcanvas; tabel dapat digulir horizontal; tombol utama lebar penuh jika sesuai. |
| Tablet `≥768px` | Kartu dua kolom; form dapat dua kolom; sidebar mulai ditampilkan sesuai ruang. |
| Desktop `≥992px` | Navbar penuh; katalog tiga kolom; sidebar tetap; dashboard memakai beberapa kolom. |
| Desktop lebar `≥1200px` | Konten dibatasi lebar yang nyaman dibaca; tabel menampilkan lebih banyak kolom. |

## 5. Spesifikasi 16 Halaman

### 01 — Beranda

**Tujuan:** memperkenalkan layanan rental dan mengarahkan pelanggan ke katalog mobil.

**Struktur:**
- Navbar publik: VELOX, Beranda, Mobil, Status, Kontak, Login.
- Hero dua kolom: judul “Sewa Mobil Mudah & Terpercaya”, deskripsi singkat, tombol **Lihat Mobil**, dan gambar kendaraan.
- Bagian keunggulan layanan: Mobil terawat, Harga jelas, Proses mudah, Layanan.
- Footer.

**Bootstrap:** `.navbar`, `.container`, `.row`, `.col-lg-6`, `.btn`, `.card` atau `.border`.

**Interaksi:** tombol Lihat Mobil membuka halaman daftar mobil.

### 02 — Daftar Mobil & Ketersediaan

**Tujuan:** menampilkan katalog dan membantu pelanggan menemukan mobil untuk periode tertentu.

**Struktur:**
- Judul Daftar Mobil.
- Filter tanggal/waktu mulai dan tanggal/waktu kembali.
- Tombol **Cari**.
- Kartu mobil (contoh nama pada wireframe: Toyota Avanza, Honda Brio, Mitsubishi Xpander).
- Setiap kartu berisi foto, nama, tarif per hari, status tersedia/tidak tersedia, dan tombol **Detail**.
- Catatan bahwa ketersediaan harus sesuai periode yang dipilih.

**Bootstrap:** `.row`, `.col-md-6`, `.col-lg-4`, `.card`, `.form-control`, `.btn`, `.badge`.

**Interaksi/validasi:** pencarian memeriksa periode; jika tanggal belum dipilih, katalog dapat ditampilkan tanpa menjamin ketersediaan untuk periode tertentu.

### 03 — Detail Mobil

**Tujuan:** memberi informasi kendaraan sebelum pelanggan mengajukan pemesanan.

**Struktur:**
- Foto mobil berukuran besar.
- Nama mobil (contoh wireframe: Toyota Avanza).
- Tarif sewa/hari, jenis kendaraan, kapasitas, transmisi, status ketersediaan.
- Deskripsi kendaraan dan informasi/ketentuan penyewaan.
- Tombol **Ajukan Pemesanan**.

**Bootstrap:** `.row`, `.col-lg-6`, `.img-fluid`, `.list-group`, `.badge`, `.btn`.

**Interaksi:** tombol mengarah ke form pemesanan dengan mobil terpilih.

### 04 — Form Pemesanan

**Tujuan:** menerima data diri pelanggan dan detail periode sewa.

**Struktur:**
- Bagian Data diri pelanggan: Nama lengkap, Nomor telepon, Email.
- Bagian Detail pemesanan: Mobil dipilih, Tanggal & waktu sewa, Tanggal & waktu kembali, Catatan (opsional).
- Tombol **Kirim Pemesanan**.
- Pesan validasi untuk kolom wajib dan jadwal bentrok.

**Bootstrap:** `.card`, `.row`, `.col-md-6`, `.form-label`, `.form-control`, `.form-select`, `.invalid-feedback`, `.btn`.

**Aturan:** kolom wajib ditandai; waktu kembali harus setelah waktu mulai; sistem memeriksa ketersediaan dan konflik. Pengajuan yang berhasil berstatus Menunggu Verifikasi.

### 05 — Pemesanan Berhasil / Kode

**Tujuan:** mengonfirmasi bahwa pengajuan telah dikirim dan memberikan kode untuk pemeriksaan status.

**Struktur:**
- Pesan “Pemesanan berhasil dikirim”.
- Status awal: **Menunggu Verifikasi**.
- Panel kode pemesanan dengan format contoh `VLX-XXXXXXXX`.
- Tombol **Salin Kode** dan **Cek Status Pemesanan**.
- Catatan “Simpan kode untuk melihat status tanpa login”.

**Bootstrap:** `.alert-success`, `.card`, `.text-center`, `.btn`, `.input-group` jika kode ditampilkan dalam field.

**Interaksi:** Salin Kode menyalin kode aktual; Cek Status membuka halaman cek status.

### 06 — Cek Status & Riwayat

**Tujuan:** pelanggan memeriksa status dan riwayat pemesanan menggunakan kode.

**Struktur:**
- Judul Cek status menggunakan kode.
- Input Kode pemesanan dan tombol **Cek**.
- Ringkasan mobil, periode, dan status.
- Tabel riwayat: Kode, Mobil, Tanggal sewa, Status.
- Catatan privasi: tidak menampilkan pesanan pelanggan lain.

**Bootstrap:** `.input-group`, `.form-control`, `.btn`, `.card`, `.table-responsive`, `.table`, `.badge`.

**Aturan:** hasil hanya menampilkan pemesanan yang terkait dengan kode yang valid.

### 07 — Login Admin

**Tujuan:** mengautentikasi admin/pemilik.

**Struktur:**
- Panel login terpusat dengan brand VELOX.
- Username/email.
- Kata sandi.
- Tombol **Login**.
- Pesan kesalahan jika kredensial tidak valid.

**Bootstrap:** `.min-vh-100`, `.card`, `.form-control`, `.form-label`, `.btn`, `.alert-danger`.

**Aturan:** login gagal tidak membocorkan informasi sensitif; akses halaman admin tanpa autentikasi diarahkan ke login.

### 08 — Dashboard Admin

**Tujuan:** memberi ringkasan operasional setelah admin login.

**Struktur:**
- Sidebar admin.
- Judul Dashboard Admin.
- Kartu ringkasan: Total mobil, Pemesanan, Pendapatan.
- Area Ringkasan aktivitas.
- Panel Status pesanan: Menunggu, Diverifikasi, Ditolak, Selesai.

**Bootstrap:** `.d-flex`, `.row`, `.col-xl-4`, `.card`, `.badge`, `.list-group`.

**Catatan:** nilai statistik diambil dari data aktual; gunakan placeholder hanya saat belum ada data.

### 09 — Kelola Data Mobil

**Tujuan:** admin mengelola informasi kendaraan dan tarif.

**Struktur:**
- Sidebar admin.
- Judul Data Mobil.
- Input pencarian mobil.
- Tombol **+ Tambah Mobil**.
- Tabel: No, Mobil, Tarif, Status, Aksi.
- Aksi Edit / Nonaktif.

**Bootstrap:** `.form-control`, `.input-group`, `.btn`, `.table-responsive`, `.table`, `.badge`.

**Aturan:** mobil yang masih memiliki riwayat sewa dinonaktifkan alih-alih dihapus permanen.

### 10 — Kelola Data Pelanggan

**Tujuan:** admin mencari dan memperbarui data pelanggan.

**Struktur:**
- Judul Data Pelanggan.
- Pencarian nama/nomor telepon dan tombol Cari.
- Tabel: No, Nama, No. HP, Identitas, Aksi.
- Aksi Detail/Edit.
- Data identitas ditampilkan secara terbatas/masked sesuai kebutuhan.

**Bootstrap:** `.input-group`, `.form-control`, `.table-responsive`, `.table`, `.btn`.

### 11 — Verifikasi Pemesanan

**Tujuan:** admin memproses pengajuan pelanggan.

**Struktur:**
- Tab/filter status: Menunggu, Diverifikasi, Ditolak.
- Tabel: Kode, Pelanggan, Mobil, Periode, Aksi/Detail.
- Pada detail, tampilkan data pelanggan, periode, dan hasil pemeriksaan ketersediaan.
- Tombol **Terima** dan **Tolak**.
- Catatan bahwa konflik jadwal harus diperiksa sebelum konfirmasi.

**Bootstrap:** `.nav-tabs` atau `.btn-group`, `.table-responsive`, `.table`, `.badge`, `.btn`, `.modal`.

**Aturan:** lakukan pemeriksaan ketersediaan ulang tepat sebelum menyimpan keputusan agar dua pengajuan tidak dikonfirmasi untuk periode yang bertabrakan.

### 12 — Detail Pembayaran

**Tujuan:** mencatat pembayaran manual yang diterima.

**Struktur:**
- Kode pemesanan.
- Jumlah pembayaran.
- Tanggal pembayaran.
- Metode pembayaran: Tunai atau Transfer bank.
- Status pembayaran: Belum dibayar / Sebagian / Lunas.
- Tombol **Simpan Pembayaran**.

**Bootstrap:** `.card`, `.row`, `.form-control`, `.form-select`, `.form-check`, `.badge`, `.btn`.

**Aturan:** validasi jumlah dan tanggal; status lunas hanya jika jumlah yang dibayar memenuhi kewajiban pembayaran sesuai aturan usaha.

### 13 — Laporan

**Tujuan:** menampilkan rekap transaksi dan pendapatan berdasarkan periode.

**Struktur:**
- Filter Dari tanggal dan Sampai tanggal.
- Tombol **Tampilkan**.
- Pilihan Harian, Bulanan, Riwayat sewa.
- Ringkasan Total pemesanan dan Pendapatan tercatat.
- Daftar transaksi dan status kendaraan.

**Bootstrap:** `.row`, `.col-md-*`, `.form-control`, `.btn`, `.card`, `.table-responsive`, `.table`.

**Aturan:** jika tidak ada data pada periode terpilih, tampilkan keadaan kosong dan jangan membuat nilai transaksi.

### 14 — Pengembalian Kendaraan

**Tujuan:** mencatat pengembalian aktual dan kondisi kendaraan.

**Struktur:**
- Kode pemesanan.
- Waktu aktual kembali (tanggal dan jam).
- Kondisi kendaraan: Baik / Perlu servis.
- Catatan kondisi dan catatan tambahan.
- Status: Tepat waktu / Terlambat.
- Tombol **Simpan Pengembalian**.

**Bootstrap:** `.card`, `.form-control`, `.form-select`, `.form-floating` bila sesuai, `.badge`, `.btn`.

**Aturan:** waktu aktual dibandingkan dengan jadwal; kendaraan yang perlu pemeriksaan/servis tidak boleh ditampilkan tersedia.

### 15 — Validasi / Error State

**Tujuan:** memberi umpan balik yang konsisten saat input tidak valid atau data gagal dimuat.

**Keadaan yang harus didukung sesuai wireframe:**
1. Form wajib kosong — tandai kolom yang harus diisi.
2. Tanggal tidak valid — minta pelanggan memperbaiki periode.
3. Mobil tidak tersedia — minta memilih jadwal atau mobil lain.
4. Login gagal — tampilkan pesan kredensial tidak valid tanpa membocorkan informasi sensitif.
5. Data gagal dimuat — tampilkan pesan dan opsi muat ulang.

**Bootstrap:** `.is-invalid`, `.invalid-feedback`, `.alert-danger`, `.alert-warning`, `.btn-outline-secondary`, `.spinner-border` bila sedang memuat.

### 16 — Detail Pemesanan Admin

**Tujuan:** memberi admin ringkasan lengkap sebelum mengambil keputusan.

**Struktur:**
- Kode/status/tanggal dibuat.
- Data pelanggan dan kontak.
- Mobil dan periode penyewaan.
- Pemeriksaan ketersediaan dengan indikator tidak bertabrakan.
- Tombol **Terima** dan **Tolak**.
- Catatan bahwa keputusan dan waktu verifikasi tersimpan.

**Bootstrap:** `.card`, `.list-group`, `.row`, `.badge`, `.alert`, `.btn`, `.modal` untuk konfirmasi tindakan bila diperlukan.

## 6. Komponen dan Pola Bersama

### 6.1 Navigasi publik

- Brand VELOX mengarah ke beranda.
- Menu Mobil mengarah ke katalog.
- Menu Status mengarah ke cek status.
- Login mengarah ke halaman login admin.

### 6.2 Navigasi admin

Urutan menu mengikuti wireframe: Dashboard, Data Mobil, Pelanggan, Pemesanan, Pembayaran, Laporan, Pengembalian, Logout.

### 6.3 Badge status

| Status | Gaya Bootstrap yang disarankan |
|---|---|
| Tersedia / Selesai / Lunas | `.bg-success` |
| Menunggu Verifikasi / Sebagian | `.bg-warning text-dark` |
| Ditolak / Terlambat / Tidak tersedia | `.bg-danger` |
| Informasi umum | `.bg-info text-dark` |
| Nonaktif / Belum dibayar | `.bg-secondary` |

Jangan mengandalkan warna saja; selalu tampilkan teks status.

### 6.4 Form dan validasi

- Semua input memiliki `<label>` yang terhubung melalui `for` dan `id`.
- Kolom wajib diberi penanda yang dapat dipahami.
- Gunakan pesan kesalahan di dekat input yang bermasalah.
- Pertahankan input yang sudah benar saat validasi gagal.
- Gunakan `type="date"` dan `type="datetime-local"` sesuai kebutuhan field.
- Validasi sisi server tetap wajib; validasi Bootstrap di browser hanya membantu pengalaman pengguna.

### 6.5 Tabel

- Gunakan `.table-responsive` untuk mencegah tabel meluber di ponsel.
- Header kolom harus jelas.
- Sediakan keadaan kosong ketika tidak ada data.
- Aksi Edit/Detail/Terima/Tolak harus memiliki label yang jelas, bukan ikon saja.

## 7. Aksesibilitas dan Responsivitas

- Targetkan prinsip WCAG 2.1 AA sebagaimana dicantumkan di SRS.
- Pastikan kontras teks dan latar memadai.
- Semua fungsi dapat dioperasikan dengan keyboard.
- Fokus keyboard terlihat.
- Gambar mobil memiliki teks alternatif yang menjelaskan kendaraan.
- Form memiliki label, instruksi, dan pesan error yang dapat dibaca teknologi bantu.
- Status tidak disampaikan hanya melalui warna.
- Uji lebar layar 360px, 768px, dan 1366px.
- Uji pada Chrome dan Edge versi stabil terbaru.

## 8. Keamanan Antarmuka

- Halaman admin harus dilindungi autentikasi dan otorisasi di sisi server.
- Jangan menampilkan kata sandi atau hash pada UI.
- Masking data identitas pelanggan pada tabel jika detail penuh tidak diperlukan.
- Halaman cek status hanya menampilkan data yang berhubungan dengan kode pemesanan yang valid.
- Pesan login gagal bersifat umum dan tidak mengungkap apakah username atau password yang salah.
- Produksi harus menggunakan HTTPS.
- Jangan menyimpan data sensitif pelanggan di local storage/browser tanpa kebutuhan dan perlindungan yang jelas.

## 9. Struktur File Front-End yang Disarankan

Contoh struktur awal; dapat disesuaikan dengan struktur proyek Laravel/PHP yang dipilih tim:

```text
velox/
├── public/
│   └── assets/
│       ├── css/
│       │   └── velox.css
│       ├── js/
│       │   └── velox.js
│       └── images/
│           └── cars/
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── public.blade.php
│       │   └── admin.blade.php
│       ├── public/
│       │   ├── home.blade.php
│       │   ├── cars.blade.php
│       │   ├── car-detail.blade.php
│       │   ├── booking-form.blade.php
│       │   ├── booking-success.blade.php
│       │   └── booking-status.blade.php
│       └── admin/
│           ├── login.blade.php
│           ├── dashboard.blade.php
│           ├── cars/
│           ├── customers/
│           ├── bookings/
│           ├── payments/
│           ├── reports/
│           └── returns/
└── design.md
```

Struktur di atas adalah rekomendasi pengorganisasian tampilan, bukan struktur yang diwajibkan oleh SRS. Teknologi backend dan basis data belum ditentukan dalam dokumen sumber.

## 10. Kriteria Penerimaan UI

| ID | Kriteria |
|---|---|
| UI-01 | Semua 16 halaman/keadaan yang tercantum pada dokumen desain tersedia sesuai peran pengguna. |
| UI-02 | Pelanggan dapat menemukan katalog, mengirim pemesanan, memperoleh kode, dan mengecek status tanpa login. |
| UI-03 | Admin yang belum login tidak dapat mengakses halaman administrasi. |
| UI-04 | Kartu mobil menampilkan nama, tarif, status, dan akses ke detail. |
| UI-05 | Form pemesanan menampilkan validasi kolom wajib, tanggal tidak valid, dan jadwal bentrok. |
| UI-06 | Dashboard dan halaman admin menampilkan navigasi konsisten serta data yang relevan. |
| UI-07 | Tabel dapat digunakan pada layar kecil tanpa merusak layout. |
| UI-08 | Keadaan berhasil, kosong, gagal, dan sedang memuat memiliki umpan balik yang jelas. |
| UI-09 | Status tidak hanya dibedakan dengan warna; teks status selalu ditampilkan. |
| UI-10 | Tampilan diuji pada lebar 360px, 768px, dan 1366px serta Chrome/Edge. |

## 11. Hal yang Perlu Dikonfirmasi

Sebelum desain final dan implementasi, konfirmasikan jam operasional admin, aturan tarif/durasi, ketentuan uang muka dan denda, status pemesanan final, detail data pelanggan yang wajib, format kode pemesanan, serta kebijakan penyimpanan data. SRS menyatakan beberapa aturan tersebut belum dijabarkan secara rinci.

---
**Akhir dokumen Design — Velox**
