# User Guide

Panduan lengkap penggunaan Room Booking System untuk pengguna.

## Pendahuluan

Room Booking System adalah aplikasi web untuk mengelola peminjaman ruangan kampus. Sistem ini memiliki dua jenis user:
- **User** - Mahasiswa/staff yang dapat melihat dan memesan ruangan
- **Admin** - Administrator yang mengelola ruangan dan menyetujui peminjaman

## Memulai

### Akses Aplikasi
Buka browser dan akses: **http://localhost:3000**

### Login
1. Klik tombol **Login** di halaman utama
2. Masukkan email dan password
3. Klik **Login**

**Akun Default untuk Testing:**
- **Admin:**
  - Email: `admin@gmail.com`
  - Password: `admin123`
  - Nama: Rio Septianda
  
- **User 1:**
  - Email: `mira@gmail.com`
  - Password: `12345678`
  - Nama: Amirah Tsabitha

- **User 2:**
  - Email: `rio@gmail.com`
  - Password: `Qq12092005`
  - Nama: Rio Septianda

- **User 3:**
  - Email: `aji@gmail.com`
  - Password: `12345678`
  - Nama: Aji Pamungkas

### Registrasi
1. Klik **Register** di halaman login
2. Isi form:
   - Nama Lengkap
   - Email
   - Password
   - Konfirmasi Password
3. Klik **Register**
4. Anda akan otomatis login sebagai User

---

## Fitur untuk User

### 1. Melihat Daftar Ruangan

Setelah login, Anda akan melihat dashboard dengan daftar ruangan yang tersedia.

**Informasi Ruangan:**
- Nama ruangan
- Kapasitas
- Lokasi
- Fasilitas
- Status (Available/Booked)

**Catatan:** Ruangan yang sudah ter-booking untuk hari ini tidak akan ditampilkan di daftar.

### 2. Membuat Peminjaman

**Langkah-langkah:**

1. **Pilih Ruangan**
   - Klik tombol **Pinjam** pada ruangan yang diinginkan
   
2. **Isi Form Peminjaman**
   - **Tujuan**: Masukkan tujuan peminjaman (contoh: "Meeting Project Tugas Akhir")
   - **Waktu Mulai**: Pilih tanggal dan jam mulai
   - **Waktu Selesai**: Pilih tanggal dan jam selesai
   - **Catatan (Opsional)**: Tambahkan catatan jika perlu
   
3. **Submit**
   - Klik **Simpan Booking**
   - Booking akan dibuat dengan status **Pending**
   - Menunggu persetujuan dari Admin

**Validasi:**
- Waktu selesai harus setelah waktu mulai
- Tidak bisa booking ruangan yang sedang terpakai

### 3. Melihat Peminjaman Saya

Di tab **Peminjaman Saya**, Anda dapat melihat:
- Semua peminjaman yang pernah Anda buat
- Status peminjaman (Pending, Approved, Rejected, Cancelled)
- Detail waktu dan ruangan

**Status Badge:**
- **Pending** - Menunggu approval admin
- **Approved** - Disetujui admin
- **Rejected** - Ditolak admin
- **Cancelled** - Dibatalkan

### 4. Membatalkan Peminjaman

**Syarat:**
- Hanya bisa membatalkan peminjaman dengan status **Pending** atau **Approved**
- Tidak bisa membatalkan yang sudah **Rejected** atau **Cancelled**

**Cara:**
1. Buka tab **Peminjaman Saya**
2. Cari booking yang ingin dibatalkan
3. Klik tombol **Batalkan**
4. Konfirmasi pembatalan
5. Status akan berubah menjadi **Cancelled**

---

## Fitur untuk Admin

Admin memiliki semua fitur User ditambah fitur berikut:

### 1. Kelola Ruangan

Tab **Kelola Ruangan** untuk mengelola master data ruangan.

**Fitur:**

#### A. Lihat Semua Ruangan
- Menampilkan semua ruangan (termasuk yang ter-booking)
- Melihat status Available/Unavailable

#### B. Tambah Ruangan Baru
1. Klik tombol **Tambah Ruangan**
2. Isi form:
   - Nama Ruangan
   - Deskripsi
   - Kapasitas
   - Lokasi
   - Fasilitas
3. Klik **Simpan**

#### C. Edit Ruangan
1. Klik tombol **Edit** pada ruangan yang ingin diubah
2. Ubah informasi yang diperlukan
3. Klik **Simpan**

#### D. Toggle Status Ruangan
- Klik tombol **Aktifkan/Nonaktifkan**
- Ruangan yang dinonaktifkan tidak bisa dibooking

#### E. Hapus Ruangan
1. Klik tombol **Hapus**
2. Konfirmasi penghapusan
3. **Peringatan:** Ruangan yang memiliki booking aktif tidak bisa dihapus

### 2. Cari Peminjaman

Tab **Cari Peminjaman** untuk mengelola semua booking.

**Filter:**
- **Status**: Filter by Pending, Approved, Rejected, Cancelled, atau Semua
- **Ruangan**: Filter by ruangan tertentu
- **Kata Kunci**: Cari di tujuan peminjaman, nama ruangan, atau nama user

**Aksi Admin:**

#### A. Approve Booking
1. Cari booking dengan status **Pending**
2. Klik tombol **Setujui**
3. Tambahkan catatan (opsional)
4. Konfirmasi
5. Status berubah menjadi **Approved**

#### B. Reject Booking
1. Cari booking dengan status **Pending**
2. Klik tombol **Tolak**
3. Berikan alasan penolakan
4. Konfirmasi
5. Status berubah menjadi **Rejected**

**Catatan:** 
- Hanya booking dengan status **Pending** yang bisa di-approve/reject
- User akan melihat perubahan status di dashboard mereka

### 3. Statistik (Dashboard)

Admin dapat melihat:
- Total ruangan
- Total booking hari ini
- Booking pending yang perlu di-review
- Ruangan yang paling sering dibooking

---

## Tips & Best Practices

### Untuk User:
1. **Book lebih awal** - Booking ruangan jauh-jauh hari untuk menghindari penuh
2. **Isi tujuan dengan jelas** - Admin lebih mudah approve jika tujuan jelas
3. **Cancel jika tidak jadi** - Batalkan booking agar orang lain bisa pakai
4. **Perhatikan waktu** - Pastikan waktu mulai dan selesai sudah benar

### Untuk Admin:
1. **Review booking secara berkala** - Jangan biarkan booking pending terlalu lama
2. **Berikan alasan jelas saat reject** - User perlu tahu kenapa ditolak
3. **Update master ruangan** - Pastikan info ruangan selalu update
4. **Monitor ruangan yang sering dipakai** - Pertimbangkan tambah ruangan serupa

---

## FAQ

**Q: Kenapa ruangan tidak muncul di daftar?**  
A: Ruangan yang sudah ter-booking untuk hari ini tidak ditampilkan di daftar available. Coba pilih tanggal lain atau lihat semua ruangan (admin).

**Q: Berapa lama admin menyetujui booking?**  
A: Tergantung admin. Biasanya 1-2 hari kerja. Pastikan booking jauh-jauh hari.

**Q: Bisa booking ruangan untuk besok?**  
A: Ya, bisa booking untuk tanggal kapan saja di masa depan.

**Q: Bisa edit booking yang sudah dibuat?**  
A: Saat ini belum ada fitur edit. Cara terbaik adalah cancel booking lama dan buat booking baru.

**Q: Apa bedanya Pending dan Approved?**  
A: 
- **Pending**: Booking baru dibuat, menunggu admin review
- **Approved**: Admin sudah menyetujui, booking confirmed

**Q: Bisa lihat siapa yang booking ruangan tertentu?**  
A: Hanya admin yang bisa melihat detail booking semua user. User biasa hanya bisa lihat booking sendiri.

---

## 🆘 Troubleshooting

**Tidak bisa login:**
- Pastikan email dan password benar
- Coba refresh halaman
- Pastikan backend sudah running

**Gagal membuat peminjaman:**
- Pastikan sudah login
- Cek apakah waktu valid (selesai > mulai)
- Pastikan ruangan tidak sedang terpakai
- Coba refresh dan ulangi

**Ruangan tidak muncul:**
- Refresh halaman
- Logout dan login lagi
- Pastikan backend running
- Contact admin

---
*Terakhir diupdate: February 16, 2026*
