# Panduan Cepat - Aplikasi CBT

## 🚀 Langkah Cepat untuk Memulai

### 1. Install Dependencies
```bash
bun install
```

### 2. Setup Database
```bash
# Push schema ke database
bun run db:push

# Seed data awal (users, classes, subjects, questions)
bun run db:seed

# (Opsional) Buat ujian contoh
bun run db:sample-exam
```

### 3. Jalankan Aplikasi
```bash
bun run dev
```

Aplikasi akan berjalan di: **http://localhost:3000**

## 👤 Akun Login

### Admin
- Email: `admin@cbt.com`
- Password: `admin123`

### Guru
- Email: `guru@cbt.com`
- Password: `guru123`

### Siswa
- Email: `siswa1@cbt.com`
- Password: `siswa123` (Kelas X)
- Email: `siswa2@cbt.com`
- Password: `siswa123` (Kelas X)
- Email: `siswa3@cbt.com`
- Password: `siswa123` (Kelas XI)

## 📝 Cara Menggunakan

### Sebagai Admin
1. Login dengan akun admin
2. Dashboard admin akan menampilkan statistik
3. Kelola pengguna, kelas, dan mata pelajaran

### Sebagai Guru
1. Login dengan akun guru
2. Dashboard guru akan menampilkan statistik soal dan ujian
3. Lihat dan kelola bank soal
4. Buat dan kelola ujian

### Sebagai Siswa
1. Login dengan akun siswa
2. Dashboard siswa akan menampilkan ujian tersedia
3. Klik "Mulai Ujian" untuk mengerjakan
4. Selesaikan semua soal sebelum waktu habis
5. Klik "Selesai" untuk submit jawaban
6. Lihat hasil ujian

## 🎯 Fitur yang Tersedia

✅ Sistem login multi-user (Admin, Guru, Siswa)
✅ Dashboard untuk setiap role
✅ Bank soal dengan berbagai tipe (PG, BS, PG_KOMPLEKS, Essay)
✅ Timer ujian otomatis
✅ Auto-save jawaban
✅ Anti-kecurangan (disable copy-paste, peringatan visibility change)
✅ Penilaian otomatis untuk soal pilihan ganda
✅ Riwayat ujian siswa
✅ Lihat hasil ujian

## 🔧 Perintah yang Tersedia

```bash
# Development
bun run dev              # Jalankan development server
bun run lint             # Cek kualitas kode

# Database
bun run db:push          # Push schema ke database
bun run db:generate      # Generate Prisma Client
bun run db:seed          # Seed data awal
bun run db:sample-exam   # Buat ujian contoh
bun run db:reset         # Reset database

# Production
bun run build            # Build untuk production
bun run start            # Jalankan production server
```

## 📊 Data yang Tersedia Setelah Seed

Setelah menjalankan `bun run db:seed`, Anda akan mendapatkan:

### Kelas
- Kelas X
- Kelas XI
- Kelas XII

### Mata Pelajaran
- Matematika (MTK)
- Bahasa Indonesia (BIN)
- Ilmu Pengetahuan Alam (IPA)

### Pengguna
- 1 Admin
- 1 Guru
- 3 Siswa

### Soal Contoh
- 5 soal Matematika (PG, BS, PG_KOMPLEKS, Essay)
- 2 soal Bahasa Indonesia (PG, Essay)

### Ujian Contoh (setelah db:sample-exam)
- Ujian Matematika Dasar (5 soal, 60 menit)

## 🎮 Demo Ujian

Untuk mencoba fitur ujian:

1. Login sebagai siswa (misal: siswa1@cbt.com / siswa123)
2. Di dashboard, akan ada ujian "Ujian Matematika Dasar"
3. Klik "Mulai Ujian"
4. Jawab soal-soal yang tersedia
5. Timer akan berjalan mundur
6. Klik "Selesai" setelah selesai
7. Lihat hasil nilai Anda

## ⚠️ Catatan Penting

1. **Timer**: Ujian memiliki waktu terbatas. Pastikan menyelesaikan sebelum waktu habis.
2. **Auto-save**: Jawaban akan tersimpan otomatis setiap 30 detik.
3. **Anti-cheat**: Dilarang meninggalkan halaman ujian.
4. **Session**: Sesi akan timeout setelah 30 menit tidak aktif.

## 🐛 Masalah Umum

### Database Error
```bash
# Reset dan seed ulang
bun run db:push
bun run db:seed
```

### Port 3000 Terpakai
```bash
# Kill process di port 3000
lsof -ti:3000 | xargs kill -9
```

### Build Error
```bash
# Clear cache dan rebuild
rm -rf .next
bun install
bun run dev
```

## 📚 Dokumentasi Lengkap

Lihat `README.md` untuk dokumentasi lengkap termasuk:
- Struktur database
- API endpoints
- Panduan penggunaan detail
- Security best practices

---

**Selamat menggunakan Aplikasi CBT! 🎉**
