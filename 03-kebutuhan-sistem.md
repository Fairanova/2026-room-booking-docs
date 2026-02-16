# 03 - Kebutuhan Sistem (System Requirements)

## 3.1 Aktor Sistem (User Roles)

Sistem memiliki tiga peran utama pengguna:

| Peran                   | Deskripsi                                | Hak Akses Utama                                                    |
| :---------------------- | :--------------------------------------- | :----------------------------------------------------------------- |
| **Mahasiswa (Student)** | Pengguna akhir yang membutuhkan ruangan. | Melihat ruangan, membuat booking, melihat history booking sendiri. |
| **Staf (Staff)**        | Pengawas operasional harian.             | Melihat semua booking, menyetujui/menolak booking.                 |
| **Administrator**       | Pengelola sistem penuh.                  | Semua akses Staf + Manajemen Data Ruangan (CRUD).                  |

## 3.2 Use Cases (Fungsional)

Berikut adalah daftar Use Case utama sistem:

### UC-01: Autentikasi

- **Deskripsi**: Aktor melakukan login untuk mendapatkan akses sistem.
- **Aktor**: Semua.
- **Pre-kondisi**: Aktor sudah terdaftar.
- **Post-kondisi**: Aktor menerima Token JWT dan diarahkan ke Dashboard.

### UC-02: Cari & Lihat Ruangan

- **Deskripsi**: Aktor melihat daftar ruangan beserta detail fasilitas dan kapasitas.
- **Aktor**: Semua.
- **Fitur**: Pencarian by nama, filter lokasi.

### UC-03: Cek Ketersediaan

- **Deskripsi**: Sistem memvalidasi apakah ruangan kosong pada tanggal dan jam tertentu.
- **Aktor**: Semua (Otomatis saat booking).

### UC-04: Buat Booking (Peminjaman)

- **Deskripsi**: Mahasiswa mengajukan permohonan peminjaman ruangan.
- **Aktor**: Mahasiswa.
- **Input**: Tanggal, Jam Mulai, Jam Selesai, Keperluan.
- **Validasi Sistem**:
  - Tanggal tidak boleh lampau.
  - Jam selesai > Jam mulai.
  - Tidak ada booking lain yang _Approved_ pada slot waktu yang sama.

### UC-05: Kelola Booking (Approval)

- **Deskripsi**: Staf/Admin meninjau permintaan masuk.
- **Aktor**: Staf, Admin.
- **Aksi**:
  - **Approve**: Status berubah menjadi `Approved`.
  - **Reject**: Status berubah menjadi `Rejected` (wajib isi alasan).

### UC-06: Manajemen Ruangan (CRUD)

- **Deskripsi**: Admin menambah, mengubah, atau menghapus data ruangan.
- **Aktor**: Admin.

## 3.3 Diagram Use Case

```mermaid
usecaseDiagram
    actor "Mahasiswa" as M
    actor "Staf" as S
    actor "Admin" as A

    package "Room Booking System" {
        usecase "UC-01 Login" as UC1
        usecase "UC-02 Lihat Daftar Ruangan" as UC2
        usecase "UC-04 Buat Booking" as UC4
        usecase "UC-05 Approve/Reject Booking" as UC5
        usecase "UC-06 CRUD Ruangan" as UC6
    }

    M --> UC1
    M --> UC2
    M --> UC4

    S --> UC1
    S --> UC2
    S --> UC5

    A --> UC1
    A --> UC2
    A --> UC5
    A --> UC6
```
