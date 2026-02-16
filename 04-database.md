# 04 - Database & Skema

Sistem menggunakan database relasional **PostgreSQL**. Desain database dinormalisasi untuk menjaga integritas data.

## 4.1 Skema Database (ERD Conceptual)

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    ROOMS ||--o{ BOOKINGS : has

    USERS {
        uuid Id PK
        string Username
        string PasswordHash
        string FullName
        string Email
        int Role
    }

    ROOMS {
        uuid Id PK
        string Name
        string Location
        int Capacity
        string Description
        boolean IsAvailable
    }

    BOOKINGS {
        uuid Id PK
        uuid UserId FK
        uuid RoomId FK
        date BookingDate
        time StartTime
        time EndTime
        int Status
        string Purpose
        string RejectionReason
    }
```

## 4.2 Detail Tabel

### 1. Tabel `Users`

Menyimpan data pengguna sistem.

| Kolom          | Tipe Data | Deskripsi                     |
| :------------- | :-------- | :---------------------------- |
| `Id`           | UUID      | Primary Key                   |
| `Username`     | VARCHAR   | Username unik untuk login     |
| `Email`        | VARCHAR   | Email pengguna (unik)         |
| `PasswordHash` | VARCHAR   | Password terenkripsi (BCrypt) |
| `FullName`     | VARCHAR   | Nama lengkap pengguna         |
| `Role`         | INTEGER   | 1=Student, 2=Staff, 3=Admin   |

### 2. Tabel `Rooms`

Menyimpan data ruangan yang dapat dipinjam.

| Kolom         | Tipe Data | Deskripsi                                   |
| :------------ | :-------- | :------------------------------------------ |
| `Id`          | UUID      | Primary Key                                 |
| `Name`        | VARCHAR   | Nama ruangan (misal: "Lab Komputer 1")      |
| `Location`    | VARCHAR   | Lokasi fisik (misal: "Gedung A Lt. 2")      |
| `Capacity`    | INTEGER   | Jumlah kursi/daya tampung                   |
| `Description` | TEXT      | Keterangan tambahan                         |
| `Amenities`   | TEXT      | Daftar fasilitas (proyektor, AC, dll)       |
| `IsAvailable` | BOOLEAN   | Status ketersediaan umum (Maintenance flag) |

### 3. Tabel `Bookings`

Menyimpan data transaksi peminjaman.

| Kolom             | Tipe Data | Deskripsi                                      |
| :---------------- | :-------- | :--------------------------------------------- |
| `Id`              | UUID      | Primary Key                                    |
| `UserId`          | UUID      | FK ke tabel Users                              |
| `RoomId`          | UUID      | FK ke tabel Rooms                              |
| `BookingDate`     | DATE      | Tanggal peminjaman                             |
| `StartTime`       | TIME      | Waktu mulai                                    |
| `EndTime`         | TIME      | Waktu selesai                                  |
| `Status`          | INTEGER   | 1=Pending, 2=Approved, 3=Rejected, 4=Cancelled |
| `Purpose`         | TEXT      | Tujuan peminjaman                              |
| `RejectionReason` | TEXT      | Alasan penolakan (Nullable)                    |

## 4.3 Relasi

- **Users -> Bookings** (One-to-Many): Satu user bisa memiliki banyak booking.
- **Rooms -> Bookings** (One-to-Many): Satu ruangan bisa memiliki banyak booking (pada waktu berbeda).
