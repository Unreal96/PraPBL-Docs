# Installation Guide

Panduan lengkap untuk instalasi dan konfigurasi Room Booking System.

## Prerequisites

### Software Requirements
- **.NET SDK 8.0 atau lebih baru** - untuk Backend
- **Node.js 18.x atau lebih baru** - untuk Frontend
- **PostgreSQL 15+** - database server
- **Git** - untuk version control
- **VS Code** atau IDE pilihan Anda

### Sistem Operasi
- Windows 10/11
- macOS 10.15+
- Linux (Ubuntu 20.04+)

## Backend Setup

### 1. Navigate ke Backend Directory
```bash
cd "Project trial/Backend"
```

### 2. Restore Dependencies
```bash
dotnet restore
```

### 3. Konfigurasi appsettings.json
File `appsettings.json` sudah dikonfigurasi dengan default settings:
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=roombooking;Username=postgres;Password=Qq12092005;Pooling=true;"
  },
  "Jwt": {
    "Key": "YourSuperSecretKeyHere123456789!@#",
    "Issuer": "RoomBookingSystem",
    "Audience": "RoomBookingUsers",
    "ExpiryMinutes": 1440
  }
}
```

**PENTING:** Sesuaikan username dan password PostgreSQL dengan konfigurasi Anda!

### 4. Setup PostgreSQL Database

**Windows:**
```powershell
# Install PostgreSQL (if not installed)
# Download dari: https://www.postgresql.org/download/windows/

# Buat database
psql -U postgres -c "CREATE DATABASE roombooking;"
```

**Linux/Mac:**
```bash
# Install PostgreSQL (Ubuntu/Debian)
sudo apt-get install postgresql

# Buat database
sudo -u postgres psql -c "CREATE DATABASE roombooking;"
```

### 5. Run Migrations (Otomatis)
Database akan dibuat otomatis saat pertama kali menjalankan aplikasi.

### 5. Run Migrations (Otomatis)
Database akan dibuat otomatis saat pertama kali menjalankan aplikasi.

### 6. Run Backend
```bash
dotnet run
```

Backend akan berjalan di: **http://localhost:5001**

## Frontend Setup

### 1. Navigate ke Frontend Directory
```bash
cd "Project trial/Frontend"
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure API Endpoint
File `src/api.ts` sudah dikonfigurasi untuk terhubung ke backend:
```typescript
const API_URL = 'http://localhost:5001/api';
```

### 4. Run Development Server
```bash
npm run dev
```

Frontend akan berjalan di: **http://localhost:3000**

## Database Setup

### Automatic Seeding
Saat pertama kali menjalankan backend, database akan otomatis ter-seed dengan:

**Users:**
- Admin: `admin@gmail.com` / `admin123` (Rio Septianda) - Role: Admin
- User 1: `mira@gmail.com` / `12345678` (Amirah Tsabitha) - Role: User
- User 2: `rio@gmail.com` / `Qq12092005` (Rio Septianda) - Role: User
- User 3: `aji@gmail.com` / `12345678` (Aji Pamungkas) - Role: User

**Rooms:**
- Auditorium (300 orang, Gedung Pasca Sarjana)
- Lab Jaringan (40 orang, Gedung D4 Lantai 3)
- SAW 10.8 (120 orang, Gedung SAW Lantai 10)
- Lab Agile (60 orang, Gedung D4 Lantai 2)
- Lab Komputer (30 orang, Gedung D4 Lantai 2)
- Mini Theatre (25 orang, Gedung B Lantai 3)

**Bookings:**
- 10 dummy bookings dengan tanggal berbeda-beda untuk testing

### Manual Database Reset
Jika ingin reset database:
```bash
# Drop dan recreate database
cd Backend
dotnet ef database drop --force

# Restart backend - database akan dibuat ulang dengan seed data
dotnet run
```

## Testing Installation

### Test Backend
```bash
# Test backend health
curl http://localhost:5001/api/rooms

# Test login
curl -X POST http://localhost:5001/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@gmail.com","password":"admin123"}'
```

### Test Frontend
1. Buka browser: `http://localhost:3000`
2. Login dengan credentials admin atau user
3. Coba buat peminjaman ruangan

## Troubleshooting

### Port Already in Use
Jika port 5001 atau 3000 sudah digunakan:

**Backend:**
```bash
# Windows
Stop-Process -Name "dotnet" -Force
```

**Frontend:**
```bash
# Hentikan process node
Stop-Process -Name "node" -Force
```

### Database Locked
```bash
# Restart backend application
# atau hapus file .db-shm dan .db-wal
```

### CORS Errors
Pastikan frontend URL sudah terdaftar di Backend CORS policy:
```csharp
policy.WithOrigins("http://localhost:3000", "http://localhost:5173")
```

## Verification Checklist

- [ ] Backend berjalan di http://localhost:5001
- [ ] Frontend berjalan di http://localhost:3000
- [ ] Bisa login dengan credentials dummy
- [ ] Bisa melihat daftar ruangan
- [ ] Bisa membuat peminjaman
- [ ] Admin bisa approve/reject peminjaman

## Next Steps

Setelah instalasi berhasil:
1. Baca [User Guide](USER_GUIDE.md) untuk memahami fitur-fitur
2. Lihat [API Documentation](API_DOCUMENTATION.md) untuk pengembangan
3. Pelajari [Architecture](ARCHITECTURE.md) untuk memahami sistem

---
*Terakhir diupdate: February 16, 2026*
