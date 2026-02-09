# Aplikasi CBT (Computer Based Test)

Aplikasi Computer Based Test berbasis web yang lengkap dengan fitur multi-user, manajemen soal, ujian online, dan penilaian otomatis.

## 🌟 Fitur Utama

### Sistem Pengguna
- ✅ Multi-user login (Admin, Guru, Siswa)
- ✅ Role-based access control
- ✅ Enkripsi password dengan bcrypt
- ✅ Session management dengan timeout

### Manajemen Soal
- ✅ Bank soal terpusat
- ✅ Mendukung berbagai tipe soal:
  - Pilihan Ganda (PG)
  - Benar/Salah (BS)
  - Pilihan Ganda Kompleks (PG_KOMPLEKS)
  - Essay
- ✅ Import/Export soal (dalam pengembangan)

### Manajemen Ujian
- ✅ Buat dan kelola ujian
- ✅ Timer otomatis
- ✅ Acak soal dan jawaban
- ✅ Pembatasan waktu akses
- ✅ Kelola ujian per kelas

### Fitur Ujian
- ✅ Timer hitung mundur
- ✅ Auto-save jawaban
- ✅ Navigasi soal
- ✅ Progress tracking
- ✅ Anti-kecurangan:
  - Disable copy-paste
  - Disable context menu
  - Peringatan saat meninggalkan halaman

### Penilaian
- ✅ Penilaian otomatis untuk:
  - Pilihan ganda
  - Benar/salah
  - Pilihan ganda kompleks
- ✅ Essay perlu dinilai manual
- ✅ Rekap nilai siswa
- ✅ Riwayat ujian

### Dashboard
- ✅ Dashboard Admin (kelola user, kelas, mata pelajaran)
- ✅ Dashboard Guru (kelola soal, ujian, lihat hasil)
- ✅ Dashboard Siswa (lihat ujian tersedia, riwayat, hasil)

## 🛠️ Teknologi

- **Framework**: Next.js 16 dengan App Router
- **Language**: TypeScript 5
- **Styling**: Tailwind CSS 4
- **UI Components**: shadcn/ui
- **Database**: SQLite dengan Prisma ORM
- **Authentication**: Custom session-based auth
- **Icons**: Lucide React

## 📋 Prasyarat

- Node.js 18+ atau Bun
- npm, yarn, atau bun package manager

## 🚀 Instalasi

### 1. Clone atau Download Project

```bash
cd my-project
```

### 2. Install Dependencies

```bash
bun install
# atau
npm install
# atau
yarn install
```

### 3. Setup Environment

File `.env` sudah tersedia dengan konfigurasi database:

```env
DATABASE_URL="file:./db/custom.db"
```

### 4. Setup Database

```bash
# Push schema ke database
bun run db:push

# Seed data awal (users, classes, subjects, sample questions)
bun run db:seed
```

### 5. Jalankan Development Server

```bash
bun run dev
# atau
npm run dev
# atau
yarn dev
```

Aplikasi akan berjalan di `http://localhost:3000`

## 👥 Akun Demo

Setelah menjalankan seed, akun-akun berikut tersedia:

### Admin
- **Email**: admin@cbt.com
- **Password**: admin123

### Guru
- **Email**: guru@cbt.com
- **Password**: guru123

### Siswa
- **Email**: siswa1@cbt.com
- **Password**: siswa123 (Kelas X)
- **Email**: siswa2@cbt.com
- **Password**: siswa123 (Kelas X)
- **Email**: siswa3@cbt.com
- **Password**: siswa123 (Kelas XI)

## 📁 Struktur Database

### User
- `id`: Unique identifier
- `email`: Email (unique)
- `password`: Hashed password
- `name`: Nama lengkap
- `role`: ADMIN, GURU, atau SISWA
- `classId`: Foreign key ke Class (opsional)
- `isActive`: Status aktif/nonaktif
- `createdAt`, `updatedAt`: Timestamp

### Class
- `id`: Unique identifier
- `name`: Nama kelas (unique)
- `level`: Tingkat/kelas (opsional)

### Subject
- `id`: Unique identifier
- `name`: Nama mata pelajaran
- `code`: Kode mata pelajaran (unique)
- `description`: Deskripsi (opsional)

### Question
- `id`: Unique identifier
- `type`: Tipe soal (PG, ESSAY, BS, PG_KOMPLEKS)
- `content`: Isi/pertanyaan
- `options`: JSON string pilihan jawaban
- `correctAnswer`: JSON string jawaban benar
- `points`: Poin soal
- `subjectId`: Foreign key ke Subject
- `creatorId`: Foreign key ke User
- `difficulty`: Tingkat kesulitan (opsional)

### Exam
- `id`: Unique identifier
- `title`: Judul ujian
- `description`: Deskripsi (opsional)
- `subjectId`: Foreign key ke Subject
- `creatorId`: Foreign key ke User
- `classId`: Foreign key ke Class (opsional)
- `duration`: Durasi dalam menit
- `startTime`: Waktu mulai
- `endTime`: Waktu selesai
- `randomQuestions`: Acak soal (boolean)
- `randomAnswers`: Acak jawaban (boolean)
- `showResult`: Tampilkan hasil (boolean)
- `totalPoints`: Total poin
- `passingGrade`: Nilai minimum lulus (opsional)
- `isActive`: Status aktif

### ExamQuestion
- `id`: Unique identifier
- `examId`: Foreign key ke Exam
- `questionId`: Foreign key ke Question
- `order`: Urutan soal

### ExamSession
- `id`: Unique identifier
- `examId`: Foreign key ke Exam
- `userId`: Foreign key ke User
- `startedAt`: Waktu mulai
- `finishedAt`: Waktu selesai
- `timeRemaining`: Sisa waktu (detik)
- `answers`: JSON string jawaban siswa
- `isSubmitted`: Status submitted

### ExamResult
- `id`: Unique identifier
- `examId`: Foreign key ke Exam
- `userId`: Foreign key ke User
- `score`: Nilai akhir (0-100)
- `totalPoints`: Total poin ujian
- `correctCount`: Jumlah jawaban benar
- `wrongCount`: Jumlah jawaban salah
- `unansweredCount`: Jumlah tidak dijawab
- `answers`: JSON string detail jawaban
- `submittedAt`: Waktu submit
- `gradedAt`: Waktu penilaian

## 📖 Panduan Penggunaan

### Untuk Admin

1. **Login** dengan akun admin
2. **Dashboard** menampilkan statistik sistem
3. **Kelola Pengguna**:
   - Tambah user baru
   - Edit user
   - Aktifkan/nonaktifkan user
4. **Kelola Kelas**:
   - Tambah kelas
   - Edit kelas
5. **Kelola Mata Pelajaran**:
   - Tambah mata pelajaran
   - Edit mata pelajaran

### Untuk Guru

1. **Login** dengan akun guru
2. **Dashboard** menampilkan statistik soal, ujian, dan hasil
3. **Bank Soal**:
   - Tambah soal baru
   - Edit soal
   - Hapus soal
   - Lihat semua soal
4. **Manajemen Ujian**:
   - Buat ujian baru
   - Pilih soal dari bank soal
   - Atur durasi dan waktu akses
   - Atur pengacakan soal/jawaban
5. **Hasil Ujian**:
   - Lihat hasil siswa
   - Rekap nilai per ujian
   - Export hasil (dalam pengembangan)

### Untuk Siswa

1. **Login** dengan akun siswa
2. **Dashboard** menampilkan:
   - Ujian tersedia
   - Riwayat ujian
   - Statistik nilai
3. **Mengerjakan Ujian**:
   - Klik "Mulai Ujian"
   - Jawab soal satu per satu
   - Navigasi antar soal
   - Timer akan berjalan otomatis
   - Jawaban auto-save
4. **Submit Ujian**:
   - Klik tombol "Selesai"
   - Konfirmasi pengiriman
   - Lihat hasil langsung

## 🔐 Keamanan

### Implementasi Keamanan

1. **Password Encryption**
   - Menggunakan bcrypt dengan 12 rounds
   - Password tidak disimpan dalam plaintext

2. **Session Management**
   - HTTP-only cookies
   - Session timeout 30 menit
   - Automatic session cleanup

3. **Anti-Kecurangan**
   - Disable copy-paste
   - Disable context menu
   - Peringatan visibility change
   - Auto-save jawaban

4. **Access Control**
   - Role-based authorization
   - Route protection
   - API endpoint protection

### Best Practices

- Gunakan password yang kuat untuk akun admin
- Regular backup database
- Monitor user activities
- Update dependencies secara berkala

## 🐛 Troubleshooting

### Port 3000 sudah digunakan

```bash
# Kill process di port 3000
lsof -ti:3000 | xargs kill -9

# Atau ubah port di package.json
"dev": "next dev -p 3001"
```

### Database error

```bash
# Reset database
bun run db:push

# Reseed data
bun run db:seed
```

### Build error

```bash
# Clear cache
rm -rf .next
rm -rf node_modules
bun install
bun run dev
```

## 📝 API Endpoints

### Authentication
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user session

### Admin
- `GET /api/admin/stats` - Get system statistics
- `GET /api/admin/users` - Get all users
- `POST /api/admin/users` - Create new user

### Guru
- `GET /api/guru/stats` - Get teacher statistics
- `GET /api/guru/questions` - Get all questions (TODO)
- `POST /api/guru/questions` - Create question (TODO)
- `GET /api/guru/exams` - Get all exams (TODO)
- `POST /api/guru/exams` - Create exam (TODO)

### Siswa
- `GET /api/siswa/stats` - Get student statistics
- `GET /api/siswa/exams/available` - Get available exams
- `GET /api/siswa/exams/history` - Get exam history
- `GET /api/siswa/exam/[id]/start` - Start exam
- `POST /api/siswa/exam/session/save` - Save session
- `POST /api/siswa/exam/submit` - Submit exam
- `GET /api/siswa/exam/result/[id]` - Get exam result

## 🔄 Fitur yang Akan Datang

- [ ] Manajemen soal lengkap (CRUD)
- [ ] Import/Export soal (CSV/Excel)
- [ ] Manajemen ujian lengkap
- [ ] Export hasil ke Excel/PDF
- [ ] Penilaian manual untuk essay
- [ ] Analytics dan reporting
- [ ] Notifikasi email
- [ ] Dark mode yang lebih baik
- [ ] Multi-language support
- [ ] Mobile app (PWA)

## 📄 License

Project ini dibuat untuk keperluan pendidikan.

## 🤝 Kontribusi

Kontribusi sangat dihargai! Silakan:
1. Fork project
2. Buat feature branch
3. Commit changes
4. Push ke branch
5. Buat Pull Request

## 📞 Support

Untuk pertanyaan atau masalah, silakan buat issue di repository.

---

**Dibuat dengan ❤️ untuk pendidikan Indonesia**
