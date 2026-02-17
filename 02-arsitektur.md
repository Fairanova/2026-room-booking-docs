# 02 - Arsitektur Sistem

## 2.1 Tinjauan Arsitektur (Architecture Overview)

Sistem ini dibangun menggunakan pendekatan **Client-Server Architecture** dengan komunikasi berbasis **REST API**. Aplikasi Frontend (Client) dan Backend (Server) dikembangkan secara terpisah (decoupled) untuk memungkinkan fleksibilitas deployment dan pengembangan.

### Diagram Konteks Sistem

```mermaid
flowchart LR
  User[Pengguna] -->|Ajukan booking| Web[Frontend React + Vite]
  Admin[Admin] -->|Verifikasi/Proses| Web
  Web -->|API| BE[Backend ASP.NET]
  BE -->|Query/Write| DB[(SQLite)]
  BE -->|Swagger UI| Docs[API Docs]
```

## 2.2 Stack Teknologi (Tech Stack)

### Backend (Server-Side)

- **Framework**: .NET 10 (ASP.NET Core Web API)
- **Language**: C#
- **ORM**: Entity Framework Core 9.0
- **Database**: PostgreSQL (Npgsql Provider)
- **Authentication**: JWT (JSON Web Token) with Bearer Schema
- **Documentation**: Swagger UI (OpenAPI)

### Frontend (Client-Side)

- **Core**: Vanilla JavaScript (ES6+)
- **Structure**: Single Page Application (SPA) Custom Architecture
- **Marketing/UI**: HTML5, CSS3 (Custom Design System, No Framework)
- **Data Fetching**: Native Fetch API

### Infrastructure & Tools

- **Version Control**: Git (GitHub)
- **API Testing**: Swagger UI, Thunder Client/Postman
- **Diagramming**: Mermaid JS

## 2.3 Keputusan Desain (Design Decisions)

1.  **Monolithic Layered Architecture**:
    - Dipilih karena sistem belum terlalu kompleks untuk Microservices.
    - Memudahkan pengembangan awal dan deployment sederhana.
    - Struktur lapisan: Controller -> Service -> Repository (via EF Core) -> Database.

2.  **Code-First Database**:
    - Menggunakan EF Core Migrations untuk mendefinisikan skema database dari kode C#.
    - Memudahkan versioning perubahan database.

3.  **Authentication via JWT**:
    - Stateless authentication, cocok untuk skalabilitas API.
    - Token disimpan di LocalStorage pada sisi Client (dengan pertimbangan kemudahan implementasi untuk demo).

4.  **Vanilla JS Frontend**:
    - Menghindari overhead build tools kompleks (seperti Webpack/Vite) untuk fase awal.
    - Memaksimalkan pemahaman dasar web technologies.
