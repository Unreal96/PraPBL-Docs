# Database Schema

Dokumentasi lengkap struktur database Room Booking System menggunakan **PostgreSQL**.

## Entity Relationship Diagram

```
┌─────────────────┐         ┌─────────────────┐
│     Users       │         │      Rooms      │
├─────────────────┤         ├─────────────────┤
│ Id (PK)         │         │ Id (PK)         │
│ FullName        │         │ Name            │
│ Email           │         │ Description     │
│ PasswordHash    │         │ Capacity        │
│ Role            │         │ Location        │
│ CreatedAt       │         │ Facilities      │
└────────┬────────┘         │ IsAvailable     │
         │                  └────────┬────────┘
         │                           │
         │                           │
         │    ┌──────────────────┐   │
         └────┤    Bookings      ├───┘
              ├──────────────────┤
              │ Id (PK)          │
              │ UserId (FK)      │
              │ RoomId (FK)      │
              │ Purpose          │
              │ StartTime        │
              │ EndTime          │
              │ Status           │
              │ Notes            │
              │ CreatedAt        │
              └────────┬─────────┘
                       │
                       │
         ┌─────────────┴──────────────┐
         │ BookingStatusHistory       │
         ├────────────────────────────┤
         │ Id (PK)                    │
         │ BookingId (FK)             │
         │ Status                     │
         │ Reason                     │
         │ ChangedAt                  │
         └────────────────────────────┘
```

## Table Descriptions

### 1. Users
Menyimpan informasi pengguna sistem.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | SERIAL | PRIMARY KEY | ID unik user |
| FullName | VARCHAR(100) | NOT NULL | Nama lengkap user |
| Email | VARCHAR(100) | NOT NULL, UNIQUE | Email user (untuk login) |
| PasswordHash | TEXT | NOT NULL | Password yang sudah di-hash |
| Role | VARCHAR(50) | NOT NULL, DEFAULT 'User' | Role user: 'User' atau 'Admin' |
| CreatedAt | TIMESTAMP | NOT NULL, DEFAULT NOW() | Timestamp saat user dibuat |

**Indexes:**
- PRIMARY KEY on `Id`
- UNIQUE INDEX on `Email`

**Sample Data:**
```sql
INSERT INTO "Users" ("FullName", "Email", "PasswordHash", "Role", "CreatedAt") VALUES
('Rio Septianda', 'admin@gmail.com', '<hashed>', 'Admin', NOW()),
('Amirah Tsabitha', 'mira@gmail.com', '<hashed>', 'User', NOW()),
('Rio Septianda', 'rio@gmail.com', '<hashed>', 'User', NOW()),
('Aji Pamungkas', 'aji@gmail.com', '<hashed>', 'User', NOW());
```

---

### 2. Rooms
Menyimpan informasi ruangan yang dapat dibooking.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | SERIAL | PRIMARY KEY | ID unik ruangan |
| Name | VARCHAR(100) | NOT NULL | Nama ruangan |
| Description | TEXT | NULL | Deskripsi ruangan |
| Capacity | INTEGER | NOT NULL | Kapasitas orang |
| Location | VARCHAR(200) | NULL | Lokasi ruangan |
| Facilities | TEXT | NULL | Fasilitas tersedia |
| IsAvailable | BOOLEAN | NOT NULL, DEFAULT true | Status availability |
| CreatedAt | TIMESTAMP | NOT NULL, DEFAULT NOW() | Timestamp saat dibuat |

**Indexes:**
- PRIMARY KEY on `Id`
- INDEX on `IsAvailable`

**Sample Data:**
```sql
INSERT INTO "Rooms" ("Name", "Description", "Capacity", "Location", "Facilities", "IsAvailable") VALUES
('Auditorium', 'Ruang auditorium besar untuk presentasi', 300, 'Gedung Pasca Sarjana', 'Projektor, AC, WiFi, Stage', true),
('Lab Jaringan', 'Laboratorium jaringan komputer', 40, 'Gedung D4, Lantai 3', 'AC, Komputer, Server, LAN, WiFi, Whiteboard', true),
('SAW 10.8', 'Ruang kelas besar', 120, 'Gedung SAW, Lantai 10', 'Sound System, Projektor, AC, WiFi, Whiteboard', true),
('Lab Agile', 'Laboratorium Agile', 60, 'Gedung D4, Lantai 2', 'WiFi, AC, Whiteboard', true),
('Lab Komputer', 'Laboratorium komputer', 30, 'Gedung D4, Lantai 2', 'Komputer, Whiteboard, AC, WiFi', true),
('Mini Theatre', 'Laboratorium multimedia', 25, 'Gedung B, Lantai 3', 'PC Multimedia, Camera, Mic, AC, WiFi', true);
```

---

### 3. Bookings
Menyimpan informasi peminjaman ruangan.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | SERIAL | PRIMARY KEY | ID unik booking |
| UserId | INTEGER | NOT NULL, FOREIGN KEY → Users.Id | ID user yang booking |
| RoomId | INTEGER | NOT NULL, FOREIGN KEY → Rooms.Id | ID ruangan yang di-booking |
| Purpose | TEXT | NOT NULL | Tujuan peminjaman |
| StartTime | TIMESTAMP | NOT NULL | Waktu mulai |
| EndTime | TIMESTAMP | NOT NULL | Waktu selesai |
| Status | VARCHAR(50) | NOT NULL, DEFAULT 'Pending' | Status: Pending, Approved, Rejected, Cancelled |
| Notes | TEXT | NULL | Catatan tambahan |
| CreatedAt | TIMESTAMP | NOT NULL, DEFAULT NOW() | Waktu booking dibuat |

**Indexes:**
- PRIMARY KEY on `Id`
- FOREIGN KEY on `UserId` → `Users.Id` (CASCADE DELETE)
- FOREIGN KEY on `RoomId` → `Rooms.Id` (CASCADE DELETE)
- INDEX on `Status`
- INDEX on `StartTime, EndTime`

**Status Values:**
- `Pending` - Booking baru, menunggu approval
- `Approved` - Disetujui admin
- `Rejected` - Ditolak admin
- `Cancelled` - Dibatalkan user

**Sample Data:**
```sql
INSERT INTO "Bookings" ("UserId", "RoomId", "Purpose", "StartTime", "EndTime", "Status", "Notes", "CreatedAt") VALUES
(2, 1, 'Presentasi Tugas Akhir', '2026-02-10 09:00:00', '2026-02-10 12:00:00', 'Approved', 'Butuh proyektor', '2026-02-07 08:00:00'),
(3, 2, 'Praktikum Jaringan', '2026-02-16 13:00:00', '2026-02-16 16:00:00', 'Approved', 'Kelas semester 4', '2026-02-12 10:00:00'),
(4, 6, 'Shooting Video', '2026-02-17 14:00:00', '2026-02-17 17:00:00', 'Pending', 'Butuh kamera', NOW());
```

---

### 4. BookingStatusHistory
Menyimpan riwayat perubahan status booking (audit trail).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| Id | SERIAL | PRIMARY KEY | ID unik history |
| BookingId | INTEGER | NOT NULL, FOREIGN KEY → Bookings.Id | ID booking terkait |
| Status | VARCHAR(50) | NOT NULL | Status baru |
| Reason | TEXT | NULL | Alasan perubahan status |
| ChangedAt | TIMESTAMP | NOT NULL, DEFAULT NOW() | Waktu perubahan |
| ChangedByUserId | INTEGER | NULL, FOREIGN KEY → Users.Id | ID user yang mengubah |

**Indexes:**
- PRIMARY KEY on `Id`
- FOREIGN KEY on `BookingId` → `Bookings.Id` (CASCADE DELETE)
- INDEX on `BookingId`

**Sample Data:**
```sql
INSERT INTO BookingStatusHistory (BookingId, Status, Reason, ChangedAt) VALUES
(1, 'Pending', 'Booking created', '2026-02-16 08:00:00'),
(1, 'Approved', 'Approved by admin', '2026-02-16 09:00:00');
```

---

## Relationships

### Users → Bookings (One-to-Many)
- Satu user dapat memiliki banyak bookings
- `Bookings.UserId` → `Users.Id`
- Delete CASCADE: Jika user dihapus, booking-nya juga terhapus

### Rooms → Bookings (One-to-Many)
- Satu ruangan dapat memiliki banyak bookings
- `Bookings.RoomId` → `Rooms.Id`
- Delete CASCADE: Jika ruangan dihapus, booking-nya juga terhapus

### Bookings → BookingStatusHistory (One-to-Many)
- Satu booking dapat memiliki banyak history
- `BookingStatusHistory.BookingId` → `Bookings.Id`
- Delete CASCADE: Jika booking dihapus, history-nya juga terhapus

---

## Common Queries

### Get Available Rooms (not booked today)
```sql
SELECT * FROM Rooms
WHERE IsAvailable = 1
AND Id NOT IN (
    SELECT RoomId FROM Bookings
    WHERE DATE(StartTime) = DATE('now')
    AND Status IN ('Pending', 'Approved')
)
```

### Get User's Bookings with Room Info
```sql
SELECT 
    b.Id, b.Purpose, b.StartTime, b.EndTime, b.Status,
    r.Name as RoomName, r.Location
FROM Bookings b
INNER JOIN Rooms r ON b.RoomId = r.Id
WHERE b.UserId = ?
ORDER BY b.StartTime DESC
```

### Get Pending Bookings for Admin
```sql
SELECT 
    b.Id, b.Purpose, b.StartTime, b.EndTime,
    u.FullName as UserName, r.Name as RoomName
FROM Bookings b
INNER JOIN Users u ON b.UserId = u.Id
INNER JOIN Rooms r ON b.RoomId = r.Id
WHERE b.Status = 'Pending'
ORDER BY b.CreatedAt ASC
```

### Check Room Availability for Time Slot
```sql
SELECT COUNT(*) FROM Bookings
WHERE RoomId = ?
AND Status IN ('Pending', 'Approved')
AND (
    (StartTime <= ? AND EndTime > ?) OR
    (StartTime < ? AND EndTime >= ?) OR
    (StartTime >= ? AND EndTime <= ?)
)
```

### Get Booking History
```sql
SELECT * FROM BookingStatusHistory
WHERE BookingId = ?
ORDER BY ChangedAt ASC
```

---

## Data Migration

### Initial Setup
Database dibuat otomatis saat pertama kali menjalankan aplikasi menggunakan Entity Framework Core migrations.

### Seed Data
File: `Backend/Program.cs`

Automatically seeds:
- 4 Users (1 admin, 3 regular users)
- 6 Rooms dengan berbagai kapasitas
- Sample bookings dengan status history

### Reset Database
```bash
# Delete database files
Remove-Item "Backend/roombooking.db*"

# Restart backend - database will be recreated with seed data
cd Backend
dotnet run
```

---

## Security Considerations

1. **Password Storage**
   - Passwords di-hash menggunakan SHA256
   - Tidak pernah menyimpan plain text password

2. **SQL Injection Prevention**
   - Menggunakan Entity Framework Core dengan parameterized queries
   - Input validation di DTO level

3. **Data Access Control**
   - User hanya bisa lihat/edit booking sendiri
   - Admin bisa lihat/edit semua data
   - Authorization check menggunakan JWT claims

---
*Terakhir diupdate: February 16, 2026*
