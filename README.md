# HealthCare Mobile — REST API (PWS)

Backend REST API untuk aplikasi **HealthCare Mobile** (`HealthCareMobile-SRS-0140`), disusun untuk memenuhi Final Project mata kuliah **Pengembangan Web Service (PWS) 2026**.

- **Nama / NIM:** Randi Rozikin (`20240140140`) — Kelas C
- **Program Studi:** Teknologi Informasi, Fakultas Teknik, Universitas Muhammadiyah Yogyakarta (UMY)
- **Repository GitHub:** https://github.com/Randirozikin140/0140_HealthCareMobile_PWS
- **Production API (Vercel):** https://0140-health-care-mobile-pws.vercel.app
- **Health Check:** https://0140-health-care-mobile-pws.vercel.app/api/health
- **Swagger UI (OpenAPI 3.0):** https://0140-health-care-mobile-pws.vercel.app/api-docs
- **OpenAPI JSON Spec:** https://0140-health-care-mobile-pws.vercel.app/api-docs.json

---

## 1. Tech Stack & Arsitektur

| Komponen | Teknologi |
| :--- | :--- |
| Runtime & Framework | Node.js, Express.js |
| Database & ORM | PostgreSQL (Supabase), Sequelize ORM |
| Autentikasi & Keamanan | JWT (Access Token + Refresh Token), bcrypt, RBAC Middleware |
| File Upload & Dokumen | Multer / Supabase Storage, PDF Generator (`src/utils/pdf.js`) |
| Dokumentasi API | Swagger UI / OpenAPI 3.0 (`/api-docs`, `/api-docs.json`) |
| Deployment | Vercel (`vercel.json`, preset Express) |

### Struktur Folder

```text
├── src/
│   ├── config/                  # Konfigurasi koneksi PostgreSQL & Sequelize
│   ├── models/                  # Definisi model & asosiasi Sequelize ORM
│   ├── controllers/             # Logika bisnis per modul
│   ├── middleware/              # Autentikasi JWT, RBAC, validasi input, & error handler
│   ├── routes/                  # Routing modular (auth, catalog, user, medical, README.md)
│   ├── utils/                   # Helper JWT (tokens.js), storage (storage.js), & PDF (pdf.js)
│   ├── seed.js                  # Script seeding data awal & akun demo
│   └── server.js                # Entrypoint aplikasi Express.js & Swagger UI
├── storage/medical-records/     # Direktori penyimpanan lokal file rekam medis
├── .env.example                 # Template environment variables
├── .gitignore                   # Pengecualian file sensitif & node_modules
├── vercel.json                  # Konfigurasi deployment Vercel
├── package-lock.json
├── package.json
└── README.md
```

---

## 2. Fitur Utama & Hak Akses (RBAC)

Backend menerapkan pemisahan hak akses berbasis role (`Pasien`, `Dokter`, `Admin`) dengan arsitektur berlapis (**Routes → Middleware → Controller → Model/Sequelize → PostgreSQL**):

1. **Autentikasi & Manajemen Sesi (`auth`, `user`):** Registrasi pasien, login menggunakan bcrypt password hashing, penerbitan JWT Access Token & Refresh Token, pencabutan sesi saat logout, proteksi route via Bearer Token, serta pengelolaan profil pengguna.
2. **Dokter, Spesialisasi & Poliklinik (`catalog`):** Pengelolaan (CRUDS) dan pencarian daftar poliklinik, spesialisasi, profil dokter, serta jadwal praktik dokter.
3. **Jadwal Konsultasi & Janji Temu:** Pembuatan, pembacaan, pencarian, pembaruan status (`Menunggu` → `Dikonfirmasi` → `Selesai` / `Dibatalkan`), dan pembatalan booking dengan validasi ketersediaan slot.
4. **Rekam Medis, Resep & File Storage (`medical`):** Pencatatan diagnosis, tindakan, resep, dan catatan dokter; unggah & akses lampiran rekam medis melalui Multer/Supabase Storage; serta unduh dokumen PDF.
5. **Administrasi Data Master:** Pengelolaan data dokter, spesialisasi, poliklinik, data administratif pasien, dan pemantauan janji temu oleh role Admin (tanpa mengubah isi klinis diagnosis/resep).

> Daftar lengkap path endpoint, parameter query, request body, dan skema response JSON tersedia langsung di Swagger UI: https://0140-health-care-mobile-pws.vercel.app/api-docs (atau `src/routes/README.md`).

### Akun Demo

| Role | Email | Password |
| :--- | :--- | :--- |
| Pasien | `pasien@healthcare.local` | `Pasien12345` |
| Dokter | `budi.santoso@healthcare.local` | `Dokter12345` |
| Admin | `admin@healthcare.local` | `Admin12345` |

### Cara Menguji Endpoint Terproteksi di Swagger UI

1. Buka https://0140-health-care-mobile-pws.vercel.app/api-docs
2. Jalankan `POST /api/auth/login` menggunakan salah satu akun demo di atas.
3. Salin nilai `data.accessToken` dari response JSON.
4. Klik tombol **Authorize** di kanan atas, tempel token **tanpa menulis kata `Bearer`**, lalu klik **Authorize**.
5. Uji endpoint sesuai hak akses role akun yang digunakan.

---

## 3. Cara Menjalankan di Lokal

1. **Install dependencies:**
   ```bash
   npm install
   ```
2. **Siapkan environment variables:**
   Salin `.env.example` menjadi `.env`, lalu sesuaikan nilai koneksi PostgreSQL/Supabase, secret JWT, dan CORS (file `.env` tidak boleh di-commit ke GitHub):
   - `NODE_ENV`, `PORT`
   - `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_SSL`, `DB_SSL_REJECT_UNAUTHORIZED`
   - `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET`, `ACCESS_TOKEN_TTL`, `REFRESH_TOKEN_DAYS`
   - `CORS_ORIGIN`
3. **Jalankan seeding data awal (PostgreSQL/Supabase):**
   ```bash
   npm run seed
   ```
4. **Jalankan server lokal:**
   ```bash
   npm start
   ```
   Akses status server di `http://localhost:3000/api/health` dan Swagger UI di `http://localhost:3000/api-docs`.

---

## 4. Progress Pengembangan (GitHub: 27+ Commit Bertahap)

| Tahap | Ringkasan Progres | Status |
| :--- | :--- | :--- |
| Tahap 1 — Fondasi Backend | Inisialisasi proyek Express.js, `.gitignore`, `.env.example`, struktur modular (`routes`, `middleware`, `controllers`, `utils`), serta perancangan skema relasional | Selesai |
| Tahap 2 — Fitur Inti & Keamanan | Implementasi autentikasi JWT (access & refresh token), hashing bcrypt, RBAC (`Pasien`, `Dokter`, `Admin`), validasi input, error handler, modul katalog, appointment, rekam medis, dan admin | Selesai |
| Tahap 3 — Migrasi PWS (PostgreSQL & Sequelize) | Migrasi database ke PostgreSQL cloud (Supabase) dengan Sequelize ORM, penyesuaian `seed.js`, integrasi storage file rekam medis (`src/utils/storage.js`), dan pembuatan PDF (`src/utils/pdf.js`) | Selesai |
| Tahap 4 — Swagger, Deployment & Dokumentasi | Dokumentasi OpenAPI 3.0 (`/api-docs`, versi `2.0.0`), deployment produksi ke Vercel (`0140-health-care-mobile-pws.vercel.app`), verifikasi `/api/health`, serta finalisasi `README.md` dan diagram sistem | Selesai |

---

## 5. Diagram Sistem (PlantUML)

Diagram berikut diturunkan langsung dari rancangan pada dokumen `HealthCareMobile-SRS-0140` (10 tabel inti, 3 aktor, dan 13 use case) dengan penyesuaian tipe data ke PostgreSQL.

### Entity Relationship Diagram (ERD)

```plantuml
@startuml
title Entity Relationship Diagram - HealthCare Mobile (PWS)
hide circle
skinparam linetype ortho

entity "roles" as roles {
  * id_role : INTEGER <<PK>>
  --
  * nama_role : VARCHAR(30) <<UNIQUE>>
}

entity "users" as users {
  * id_user : BIGINT <<PK>>
  --
  * id_role : INTEGER <<FK>>
  * nama : VARCHAR(100)
  * email : VARCHAR(150) <<UNIQUE>>
  * password_hash : VARCHAR(255)
  nomor_telepon : VARCHAR(20)
  * status_akun : VARCHAR(20)
  * created_at : TIMESTAMPTZ
  * updated_at : TIMESTAMPTZ
}

entity "patients" as patients {
  * id_patient : BIGINT <<PK>>
  --
  * id_user : BIGINT <<FK, UNIQUE>>
  tanggal_lahir : DATE
  alamat : TEXT
}

entity "polyclinics" as polyclinics {
  * id_polyclinic : INTEGER <<PK>>
  --
  * nama : VARCHAR(100)
  deskripsi : TEXT
  * status_aktif : BOOLEAN
}

entity "specializations" as specializations {
  * id_specialization : INTEGER <<PK>>
  --
  * nama : VARCHAR(100) <<UNIQUE>>
  deskripsi : TEXT
}

entity "doctors" as doctors {
  * id_doctor : BIGINT <<PK>>
  --
  * id_user : BIGINT <<FK, UNIQUE>>
  * id_polyclinic : INTEGER <<FK>>
  * id_specialization : INTEGER <<FK>>
  * nomor_lisensi : VARCHAR(50) <<UNIQUE>>
  * status_aktif : BOOLEAN
}

entity "doctor_schedules" as doctor_schedules {
  * id_schedule : BIGINT <<PK>>
  --
  * id_doctor : BIGINT <<FK>>
  * hari : SMALLINT
  * jam_mulai : TIME
  * jam_selesai : TIME
  * durasi_slot_menit : SMALLINT
  * status_aktif : BOOLEAN
}

entity "appointments" as appointments {
  * id_appointment : BIGINT <<PK>>
  --
  * id_patient : BIGINT <<FK>>
  * id_doctor : BIGINT <<FK>>
  * tanggal : DATE
  * jam_mulai : TIME
  * jam_selesai : TIME
  keluhan : TEXT
  * status : VARCHAR(20)
  * created_at : TIMESTAMPTZ
  * updated_at : TIMESTAMPTZ
}

entity "medical_records" as medical_records {
  * id_record : BIGINT <<PK>>
  --
  * id_appointment : BIGINT <<FK, UNIQUE>>
  * tanggal_pemeriksaan : TIMESTAMPTZ
  * diagnosis : TEXT
  tindakan : TEXT
  resep : TEXT
  catatan : TEXT
  * created_at : TIMESTAMPTZ
  * updated_at : TIMESTAMPTZ
}

entity "medical_record_files" as medical_record_files {
  * id_file : BIGINT <<PK>>
  --
  * id_record : BIGINT <<FK>>
  * nama_file : VARCHAR(255)
  * storage_path : VARCHAR(500)
  * mime_type : VARCHAR(100)
  * ukuran_bytes : BIGINT
  * uploaded_at : TIMESTAMPTZ
}

roles ||--o{ users : "memiliki"
users ||--o| patients : "profil pasien"
users ||--o| doctors : "profil dokter"
polyclinics ||--o{ doctors : "menaungi"
specializations ||--o{ doctors : "bidang"
doctors ||--o{ doctor_schedules : "memiliki jadwal"
patients ||--o{ appointments : "membuat"
doctors ||--o{ appointments : "menangani"
appointments ||--o| medical_records : "menghasilkan"
medical_records ||--o{ medical_record_files : "memiliki file"
@enduml
```

### Use Case Diagram

```plantuml
@startuml
title Use Case Diagram - HealthCare Mobile (PWS)
left to right direction
skinparam packageStyle rectangle

actor "Pasien" as Pasien
actor "Dokter" as Dokter
actor "Admin" as Admin

rectangle "HealthCare Mobile" {
  usecase "Lihat Dokter & Poliklinik" as UC_LihatDokter
  usecase "Lihat Jadwal" as UC_LihatJadwal
  usecase "Buat / Kelola Janji Temu" as UC_KelolaJanji
  usecase "Kelola Profil" as UC_KelolaProfil
  usecase "Lihat / Unduh Rekam Medis" as UC_LihatRekam
  usecase "Buat / Perbarui Rekam Medis" as UC_TulisRekam
  usecase "Lihat Janji Temu" as UC_LihatJanji
  usecase "Registrasi / Login" as UC_Auth
  usecase "Kelola Data Dokter" as UC_DataDokter
  usecase "Kelola Spesialisasi" as UC_Spesialisasi
  usecase "Kelola Poliklinik" as UC_Poliklinik
  usecase "Kelola Data Pasien" as UC_DataPasien
  usecase "Pantau Janji Temu" as UC_PantauJanji
}

Pasien --> UC_LihatDokter
Pasien --> UC_LihatJadwal
Pasien --> UC_KelolaJanji
Pasien --> UC_KelolaProfil
Pasien --> UC_LihatRekam
Pasien --> UC_Auth

Dokter --> UC_TulisRekam
Dokter --> UC_LihatJanji
Dokter --> UC_Auth

Admin --> UC_Auth
Admin --> UC_DataDokter
Admin --> UC_Spesialisasi
Admin --> UC_Poliklinik
Admin --> UC_DataPasien
Admin --> UC_PantauJanji
@enduml
```

---

## 6. Dokumen Pendukung Pengumpulan

- **Entity Relationship Diagram (ERD):** Dilampirkan pada tautan Google Docs pengumpulan Final Project PWS.
- **Use Case Diagram:** Dilampirkan pada tautan Google Docs pengumpulan Final Project PWS.
- **Status Endpoint Kesehatan API (`GET /api/health`):**
  ```json
  {
    "success": true,
    "message": "HealthCare Mobile API & PostgreSQL aktif.",
    "data": {
      "status": "ok",
      "database": "connected",
      "orm": "sequelize"
    }
  }
  ```
