# Manajemen Paket Rehabilitasi Medis

Sistem manajemen digital untuk mengelola paket layanan rehabilitasi medis secara terintegrasi dengan SIMRS, Electronic Medical Record (ERM), dan modul Billing. Dokumen ini disusun berdasarkan konsep dan software design dari paket rehabilitasi medis yang ditujukan untuk mempercepat, memudahkan, dan memastikan validitas penggunaan paket pasien.

![Digitalisasi Manajemen Paket Rehabilitasi Medis](Digitalisasi_Manajemen_Paket_Rehabilitasi_Medis.png)

## Latar Belakang
Instalasi Rehabilitasi Medis terus berkembang dengan berbagai bentuk pelayanan berbasis paket terapi. Semakin banyaknya variasi paket menyebabkan pencatatan manual menggunakan kartu fisik menjadi kurang efektif, terutama saat layanan dilakukan di beberapa lokasi.

Permasalahan utama yang ingin diatasi antara lain:
- Kartu fisik mudah hilang atau terlupa dibawa pasien
- Petugas harus mencari kartu manual saat pelayanan
- Sulit memantau sisa paket secara real time
- Sulit melakukan audit penggunaan paket
- Tidak terintegrasi dengan SIMRS, ERM, dan Billing

## Tujuan Pengembangan
Modul ini dikembangkan untuk:
- Mengintegrasikan pengelolaan paket dengan SIMRS, ERM, dan Billing
- Menghilangkan ketergantungan pada kartu manual
- Mendukung pelayanan multi lokasi
- Memudahkan monitoring penggunaan paket
- Menyediakan laporan dan riwayat penggunaan secara real time

## Ruang Lingkup Sistem
### Peran Pengguna
- Petugas Kasir (Billing)
- Perawat atau petugas ERM
- Fisioterapis atau Terapis
- Manajemen

### Fitur Utama
- Integrasi otomatis paket aktif setelah pembayaran berhasil di kasir
- Pemotongan sisa kuota sesi secara otomatis untuk paket single service
- Pemilihan jenis tindakan untuk paket multi service
- Validasi masa berlaku paket (expired date)
- Pencatatan riwayat penggunaan paket sebagai audit trail

## Jenis Paket
### Single Service Package
Paket yang hanya berlaku untuk satu jenis tindakan rehabilitasi. Contohnya:
- Paket Fisioterapi
- Paket Hidroterapi
- Paket Terapi Wicara
- Paket Terapi Okupasi

Sistem akan mengetahui jenis tindakan secara otomatis sehingga petugas tidak perlu memilih kembali.

### Multi Service Package
Paket yang dapat digunakan untuk beberapa jenis layanan rehabilitasi, misalnya:
- Fisioterapi
- Terapi Wicara
- Terapi Okupasi

Pada paket ini, sistem memerlukan informasi jenis tindakan yang digunakan pada kunjungan tertentu sebelum kuota paket berkurang.

## Alur Integrasi Sistem
- Billing Integration: saat pembayaran paket berhasil, sistem akan membuat data paket pasien secara otomatis
- ERM Integration: saat kunjungan pasien dibuka, sistem menampilkan daftar paket aktif beserta sisa sesi, masa berlaku, dan status paket
- Modul Paket: mencatat penggunaan paket dan menjaga sinkronisasi data antar sistem

## Arsitektur dan Desain Software
### Teknologi yang Direkomendasikan
- Backend: PHP Laravel
- Database: MySQL
- Frontend: JavaScript modern, bisa menggunakan Vue.js atau Laravel Blade dengan AJAX
- Arsitektur: Model-View-Controller (MVC)

### Struktur Data Inti
- master_paket
- master_jenis_tindakan
- paket_pasien
- riwayat_penggunaan

## Aturan Bisnis Utama
1. Validasi masa berlaku paket sebelum penggunaan
2. Validasi sisa sesi harus lebih dari nol
3. Untuk paket multi service, jenis tindakan harus dipilih sebelum sesi dipotong
4. Pengurangan sesi dilakukan dalam transaksi database untuk menjaga konsistensi data

## Manfaat Implementasi
- Mengurangi kesalahan pencatatan manual
- Meningkatkan akurasi sisa kuota paket
- Mempercepat pelayanan pasien
- Memudahkan monitoring dan pelaporan
- Menyediakan jejak audit penggunaan paket secara lengkap
