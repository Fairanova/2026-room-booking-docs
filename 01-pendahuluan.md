# 01 - Pendahuluan

## 1.1 Latar Belakang

Di lingkungan kampus, pengelolaan penggunaan ruangan seringkali menjadi tantangan. Proses manual seperti penggunaan formulir kertas atau spreadsheet sering menyebabkan:

- **Tumpang Tindih Jadwal (Double Booking)**: Dua pihak mengklaim ruangan yang sama pada waktu yang sama.
- **Kesulitan Pengecekan Ketersediaan**: Mahasiswa harus datang langsung ke admin untuk cek jadwal ruangan kosong.
- **Proses Persetujuan Lambat**: Birokrasi persetujuan manual memakan waktu lama.

Oleh karena itu, dibutuhkan sebuah sistem terdigitalisasi yang dapat menangani seluruh siklus peminjaman ruangan secara efisien, transparan, dan real-time.

## 1.2 Tujuan Proyek

Tujuan utama dari **Sistem Peminjaman Ruangan** adalah:

1.  **Mendigitalisasi Proses**: Mengubah proses manual menjadi sistem web yang modern.
2.  **Transparansi**: Memberikan visibilitas ketersediaan ruangan secara real-time kepada semua pengguna.
3.  **Efisiensi**: Mempercepat proses pengajuan dan persetujuan peminjaman ruangan.
4.  **Pencegahan Konflik**: Mencegah terjadinya booking ganda dengan validasi sistem otomatis.

## 1.3 Ruang Lingkup (Scope)

Proyek ini mencakup pengembangan aplikasi web dengan batasan fitur sebagai berikut:

- **Manajemen Pengguna**: Registrasi, Login, dan Profil.
- **Peran Pengguna (Roles)**:
  - **Mahasiswa**: Peminjam ruangan.
  - **Staf/Admin**: Penyetuju dan pengelola data.
- **Manajemen Ruangan**: CRUD data ruangan, fasilitas, kapasitas, dan lokasi.
- **Manajemen Peminjaman**:
  - Pengajuan booking dengan detail kegiatan.
  - Validasi jadwal (anti-tabrakan).
  - Status booking (Pending, Approved, Rejected, Cancelled).
- **Alur Persetujuan**: Admin/Staf dapat menyetujui atau menolak permintaan.

Fitur di luar lingkup (Out of Scope) saat ini:

- Integrasi kalender eksternal (Google Calendar/Outlook).
- Pembayaran sewa ruangan (saat ini diasumsikan gratis untuk internal kampus).
- Notifikasi Email/SMS (untuk fase pengembangan selanjutnya).
