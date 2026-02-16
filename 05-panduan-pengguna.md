# 05 - Panduan Pengguna (User Manual)

Panduan praktis untuk menggunakan aplikasi Sistem Peminjaman Ruangan.

## 🎓 Panduan Mahasiswa

### Cara Login

1. Buka aplikasi di browser.
2. Klik menu **Login** di pojok kanan atas.
3. Masukkan username dan password Anda.
   - _Akun Demo_: `student001` / `Student123`.
4. Klik tombol **Login**. Anda akan diarahkan ke halaman utama.

### Cara Meminjam Ruangan (Booking)

1. Setelah login, klik menu **Rooms**.
2. Jelajahi daftar ruangan yang tersedia. Anda bisa melihat kapasitas dan lokasi.
3. Klik tombol **Book Room** pada ruangan yang diinginkan.
4. Isi formulir **Booking Request**:
   - Pilih Tanggal.
   - Atur Jam Mulai dan Jam Selesai.
   - Tulis Keperluan (Purpose) peminjaman.
5. Klik **Submit Booking**.
6. Status booking Anda akan menjadi **Pending** (Menunggu persetujuan).

### Cara Cek Status Peminjaman

1. Klik menu **My Bookings**.
2. Anda akan melihat daftar semua peminjaman Anda.
3. Perhatikan kolom **Status**:
   - 🟡 **Pending**: Sedang menunggu review Staf/Admin.
   - 🟢 **Approved**: Booking disetujui, silakan gunakan ruangan.
   - 🔴 **Rejected**: Booking ditolak (lihat alasan penolakan).
4. Jika status masih **Pending**, Anda bisa membatalkannya dengan tombol **Cancel**.

## 👔 Panduan Staf & Admin

### Cara Menyetujui/Menolak Peminjaman

1. Login sebagai Admin/Staf.
   - _Akun Demo Admin_: `admin` / `Admin123`.
2. Masuk ke **Dashboard Admin** (klik menu Admin).
3. Anda akan melihat daftar **Booking Requests**.
4. Untuk setiap permintaan:
   - Klik ✅ **Approve** untuk menyetujui.
   - Klik ❌ **Reject** untuk menolak. Jika menolak, Anda wajib menuliskan **Alasan Penolakan** pada popup yang muncul.

### Cara Menambah Ruangan (Admin Only)

1. Login sebagai Admin.
2. Masuk ke halaman **Admin Panel**.
3. Pilih tab **Manage Rooms**.
4. Klik tombol **+ Add New Room**.
5. Isi formulir detail ruangan (Nama, Lokasi, Kapasitas, Fasilitas).
6. Klik **Save Room**. Ruangan baru akan langsung muncul di daftar pencarian mahasiswa.

## ❓ FAQ (Pertanyaan Umum)

**Q: Mengapa saya tidak bisa meminjam ruangan?**
A: Pastikan tanggal dan jam yang dipilih valid (tidak di masa lalu) dan durasinya minimal 30 menit. Jika tombol submit tidak aktif, mungkin ruangan tersebut sudah dibooking orang lain pada jam tersebut (status Approved).

**Q: Apakah saya bisa mengubah jadwal booking yang sudah dibuat?**
A: Saat ini fitur edit belum tersedia. Silakan batalkan (Cancel) booking lama Anda, lalu buat booking baru dengan jadwal yang benar.
