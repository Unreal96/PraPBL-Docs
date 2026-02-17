# API Documentation

Dokumentasi lengkap REST API untuk Room Booking System.

**Base URL:** `http://localhost:5001/api`

## Authentication

Sistem menggunakan JWT (JSON Web Token) untuk autentikasi. Token harus disertakan di header setiap request:

```
Authorization: Bearer <your-jwt-token>
```

---

## Authentication Endpoints

### 1. Register
Mendaftarkan user baru.

**Endpoint:** `POST /auth/register`  
**Auth Required:** No

**Request Body:**
```json
{
  "fullName": "Amirah Tsabitha",
  "email": "mira@gmail.com",
  "password": "12345678",
  "confirmPassword": "12345678"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "fullName": "John Doe",
  "email": "john@example.com",
  "role": "User",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### 2. Login
Login user yang sudah terdaftar.

**Endpoint:** `POST /auth/login`  
**Auth Required:** No

**Request Body:**
```json
{
  "email": "rio@gmail.com",
  "password": "Qq12092005"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "fullName": "John Doe",
  "email": "john@example.com",
  "role": "User",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Error Response:** `401 Unauthorized`
```json
{
  "message": "Email atau password salah"
}
```

---

## Room Endpoints

### 1. Get Available Rooms
Mendapatkan daftar ruangan yang available (tidak ter-booking hari ini).

**Endpoint:** `GET /rooms`  
**Auth Required:** Yes

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "name": "Auditorium",
    "description": "Ruang auditorium besar untuk presentasi",
    "capacity": 300,
    "location": "Gedung Pasca Sarjana",
    "facilities": "Projektor, AC, WiFi, Stage",
    "isAvailable": true
  },
  {
    "id": 2,
    "name": "Lab Jaringan",
    "description": "Laboratorium jaringan komputer",
    "capacity": 40,
    "location": "Gedung D4, Lantai 3",
    "facilities": "AC, Komputer, Server, LAN, WiFi, Whiteboard",
    "isAvailable": true
  }
]
```

### 2. Get All Rooms (Admin Only)
Mendapatkan semua ruangan termasuk yang ter-booking.

**Endpoint:** `GET /rooms/all`  
**Auth Required:** Yes (Admin only)

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "name": "Ruang Meeting A",
    "description": "Ruang meeting dengan kapasitas besar",
    "capacity": 50,
    "location": "Gedung A, Lantai 2",
    "facilities": "Projector, AC, Whiteboard, WiFi",
    "isAvailable": true
  }
]
```

### 3. Get Room by ID
Mendapatkan detail ruangan berdasarkan ID.

**Endpoint:** `GET /rooms/{id}`  
**Auth Required:** Yes

**Response:** `200 OK`
```json
{
  "id": 1,
  "name": "Ruang Meeting A",
  "description": "Ruang meeting dengan kapasitas besar",
  "capacity": 50,
  "location": "Gedung A, Lantai 2",
  "facilities": "Projector, AC, Whiteboard, WiFi",
  "isAvailable": true
}
```

### 4. Create Room (Admin Only)
Membuat ruangan baru.

**Endpoint:** `POST /rooms`  
**Auth Required:** Yes (Admin only)

**Request Body:**
```json
{
  "name": "Lab Komputer 2",
  "description": "Lab komputer dengan 30 PC",
  "capacity": 30,
  "location": "Gedung B, Lantai 2",
  "facilities": "30 PC, AC, Projector"
}
```

**Response:** `200 OK`
```json
{
  "id": 7,
  "name": "Lab Komputer 2",
  "description": "Lab komputer dengan 30 PC",
  "capacity": 30,
  "location": "Gedung B, Lantai 2",
  "facilities": "30 PC, AC, Projector",
  "isAvailable": true
}
```

### 5. Update Room (Admin Only)
Update informasi ruangan.

**Endpoint:** `PUT /rooms/{id}`  
**Auth Required:** Yes (Admin only)

**Request Body:**
```json
{
  "name": "Lab Komputer 2 (Updated)",
  "description": "Lab komputer dengan 35 PC",
  "capacity": 35,
  "location": "Gedung B, Lantai 2",
  "facilities": "35 PC, AC, Projector, WiFi"
}
```

**Response:** `200 OK`

### 6. Toggle Room Status (Admin Only)
Mengubah status available/unavailable ruangan.

**Endpoint:** `PUT /rooms/{id}/toggle-status`  
**Auth Required:** Yes (Admin only)

**Response:** `200 OK`
```json
{
  "message": "Status ruangan berhasil diubah"
}
```

### 7. Delete Room (Admin Only)
Menghapus ruangan.

**Endpoint:** `DELETE /rooms/{id}`  
**Auth Required:** Yes (Admin only)

**Response:** `200 OK`
```json
{
  "message": "Ruangan berhasil dihapus"
}
```

---

## Booking Endpoints

### 1. Get My Bookings
Mendapatkan semua booking milik user yang sedang login.

**Endpoint:** `GET /bookings/my`  
**Auth Required:** Yes

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "userId": 2,
    "userName": "John Doe",
    "roomId": 1,
    "roomName": "Ruang Meeting A",
    "purpose": "Meeting Project",
    "startTime": "2026-02-16T10:00:00",
    "endTime": "2026-02-16T12:00:00",
    "status": "Pending",
    "notes": null,
    "createdAt": "2026-02-16T08:00:00"
  }
]
```

### 2. Search Bookings
Mencari dan filter booking (dapat diakses oleh semua user yang login).

**Endpoint:** `POST /bookings/search`  
**Auth Required:** Yes

**Request Body:**
```json
{
  "status": "Pending",
  "searchTerm": "meeting",
  "sortBy": "createdAt",
  "sortOrder": "desc"
}
```

**Note:** Semua field opsional. Jika tidak ada filter, akan return semua booking.

**Response:** `200 OK`
```json
[
  {
    "id": 1,
    "userId": 2,
    "userName": "John Doe",
    "roomId": 1,
    "roomName": "Ruang Meeting A",
    "purpose": "Meeting Project",
    "startTime": "2026-02-16T10:00:00",
    "endTime": "2026-02-16T12:00:00",
    "status": "Pending",
    "notes": null,
    "createdAt": "2026-02-16T08:00:00"
  }
]
```

### 3. Create Booking
Membuat peminjaman baru.

**Endpoint:** `POST /bookings`  
**Auth Required:** Yes

**Request Body:**
```json
{
  "roomId": 1,
  "purpose": "Meeting Project",
  "startTime": "2026-02-16T10:00:00",
  "endTime": "2026-02-16T12:00:00",
  "notes": "Butuh proyektor"
}
```

**Response:** `200 OK`
```json
{
  "id": 1,
  "userId": 2,
  "userName": "John Doe",
  "roomId": 1,
  "roomName": "Ruang Meeting A",
  "purpose": "Meeting Project",
  "startTime": "2026-02-16T10:00:00",
  "endTime": "2026-02-16T12:00:00",
  "status": "Pending",
  "notes": "Butuh proyektor",
  "createdAt": "2026-02-16T08:00:00"
}
```

**Error Response:** `400 Bad Request`
```json
{
  "message": "Ruangan sudah dibooking pada waktu tersebut"
}
```

### 4. Approve Booking (Admin Only)
Menyetujui booking yang pending.

**Endpoint:** `PUT /bookings/{id}/approve`  
**Auth Required:** Yes (Admin only)

**Request Body:**
```json
{
  "reason": "Approved by admin"
}
```

**Response:** `200 OK`

### 5. Reject Booking (Admin Only)
Menolak booking yang pending.

**Endpoint:** `PUT /bookings/{id}/reject`  
**Auth Required:** Yes (Admin only)

**Request Body:**
```json
{
  "reason": "Ruangan sudah terpakai untuk acara lain"
}
```

**Response:** `200 OK`

### 6. Cancel Booking
User membatalkan booking sendiri.

**Endpoint:** `POST /bookings/{id}/cancel`  
**Auth Required:** Yes

**Response:** `200 OK`
```json
{
  "message": "Booking berhasil dibatalkan"
}
```

**Error Response:** `400 Bad Request`
```json
{
  "message": "Hanya booking dengan status Pending atau Approved yang bisa dibatalkan"
}
```

---

## Status Codes

| Code | Description |
|------|-------------|
| 200 | OK - Request berhasil |
| 201 | Created - Resource berhasil dibuat |
| 400 | Bad Request - Request tidak valid |
| 401 | Unauthorized - Token tidak valid atau tidak ada |
| 403 | Forbidden - Tidak memiliki akses |
| 404 | Not Found - Resource tidak ditemukan |
| 500 | Internal Server Error - Error di server |

## Booking Status Flow

```
Pending → Approved (by Admin)
        → Rejected (by Admin)
        → Cancelled (by User)

Approved → Cancelled (by User)
```

---

## Demo Accounts

**Admin Account:**
- Email: `admin@gmail.com`
- Password: `admin123`
- Role: Admin

**User Accounts:**
- Email: `mira@gmail.com` | Password: `12345678` | Name: Amirah Tsabitha
- Email: `rio@gmail.com` | Password: `Qq12092005` | Name: Rio Septianda
- Email: `aji@gmail.com` | Password: `12345678` | Name: Aji Pamungkas

---
*Terakhir diupdate: February 17, 2026*
