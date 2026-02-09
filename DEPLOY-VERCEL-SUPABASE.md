# Panduan Deployment Cepat: Vercel + Supabase

Panduan step-by-step untuk mengonlinekan aplikasi CBT menggunakan Vercel dan Supabase (GRATIS).

## 🎯 Kenapa Vercel + Supabase?

- ✅ **Vercel**: Hosting Next.js terbaik, gratis untuk personal use, sangat cepat
- ✅ **Supabase**: PostgreSQL gratis, mudah, includes authentication & storage
- ✅ **Keduanya Gratis**: Cocok untuk testing dan penggunaan kecil-menengah
- ✅ **Auto Deploy**: Update otomatis dari GitHub

---

## 📋 Prasyarat

1. Akun GitHub ([github.com](https://github.com))
2. Akun Vercel ([vercel.com](https://vercel.com))
3. Akun Supabase ([supabase.com](https://supabase.com))
4. Git terinstall di komputer

---

## 🚀 Langkah 1: Setup Supabase (Database)

### 1.1 Buat Project Supabase

1. Login ke [supabase.com](https://supabase.com)
2. Klik **"New Project"**
3. Isi form:
   - **Name**: `cbt-database`
   - **Database Password**: Buat password yang kuat (SIMPAN!)
   - **Region**: Pilih terdekat (Singapore untuk Indonesia)
   - **Pricing Plan**: Free
4. Klik **"Create new project"**

### 1.2 Dapatkan Database URL

1. Tunggu 1-2 menit sampai project siap
2. Buka project yang baru dibuat
3. Klik **Settings** → **Database**
4. Scroll ke **Connection Info**
5. Copy **Connection String**:

```
postgresql://postgres:[YOUR-PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres
```

**PENTING**: Simpan connection string ini!

---

## 📦 Langkah 2: Persiapan Code untuk Production

### 2.1 Update Prisma Schema

Buka file `prisma/schema.prisma`, ubah:

```prisma
datasource db {
  provider = "postgresql"  // ← Ganti dari "sqlite" ke "postgresql"
  url      = env("DATABASE_URL")
}
```

### 2.2 Setup Environment Variables Lokal

Buat file `.env` di root project:

```env
DATABASE_URL="postgresql://postgres:[PASSWORD-SUPABASE]@db.[PROJECT-REF].supabase.co:5432/postgres"
NODE_ENV=development
```

Ganti:
- `[PASSWORD-SUPABASE]` dengan password yang Anda buat
- `[PROJECT-REF]` dengan project reference dari Supabase

### 2.3 Test Database Connection

Di terminal, jalankan:

```bash
# Install dependencies jika belum
bun install

# Generate Prisma Client
bun run db:generate

# Push schema ke Supabase
bun run db:push

# Seed data (opsional - untuk data contoh)
bun run db:seed
```

Jika berhasil, Anda akan melihat data di Supabase:
1. Buka Supabase Dashboard
2. Klik **Table Editor**
3. Anda akan melihat tabel: User, Class, Subject, Question, dll

---

## 🔧 Langkah 3: Push ke GitHub

### 3.1 Inisialisasi Git

```bash
# Jika belum ada .git
git init

# Buat .gitignore jika belum ada
cat > .gitignore << EOF
# Dependencies
node_modules
.pnp
.pnp.js

# Testing
coverage

# Next.js
.next/
out/
build
dist

# Production
*.log

# Misc
.DS_Store
*.pem

# Debug
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Local env files
.env
.env*.local
.env.production

# Vercel
.vercel

# Typescript
*.tsbuildinfo
next-env.d.ts

# Database
db/*.db
db/*.db-journal
EOF

# Add semua file
git add .

# Commit
git commit -m "feat: CBT application with Supabase"
```

### 3.2 Buat Repository GitHub

1. Buka [github.com/new](https://github.com/new)
2. Repository name: `cbt-app` (atau nama lain)
3. Pilih **Public** atau **Private**
4. Jangan centang "Initialize with README"
5. Klik **"Create repository"**

### 3.3 Push ke GitHub

```bash
# Add remote
git remote add origin https://github.com/[USERNAME-ANDA]/cbt-app.git

# Ganti branch ke main
git branch -M main

# Push
git push -u origin main
```

Ganti `[USERNAME-ANDA]` dengan username GitHub Anda.

---

## 🌐 Langkah 4: Deploy ke Vercel

### 4.1 Connect GitHub ke Vercel

1. Login ke [Vercel Dashboard](https://vercel.com/dashboard)
2. Klik **"Add New..."** → **"Project"**
3. Klik **"Import Git Repository"**
4. Cari dan klik repository `cbt-app` Anda
5. Klik **"Import"**

### 4.2 Konfigurasi Project

Vercel akan auto-detect Next.js. Configure:

**Framework Preset**: Next.js

**Root Directory**: `./` (biarkan default)

**Environment Variables**:

Klik **"Environment Variables"**, tambahkan:

| Name | Value |
|------|-------|
| `DATABASE_URL` | `[PASTE-DATABASE-URL-DARI-SUPABASE]` |
| `NODE_ENV` | `production` |

Paste connection string dari Supabase yang Anda copy sebelumnya.

### 4.3 Deploy

1. Klik **"Deploy"**
2. Tunggu proses build (1-2 menit)
3. Jika berhasil, Anda akan melihat:
   ```
   🎉 Deployed!
   https://cbt-app-xxxxx.vercel.app
   ```

### 4.4 Masalah Build?

Jika build gagal, cek:

1. **Build Logs**: Klik "Failed" untuk melihat error
2. **Common Issues**:
   - Database URL salah
   - Prisma schema error
   - Dependencies tidak terinstall

---

## ✅ Langkah 5: Verifikasi Deployment

### 5.1 Cek Website

1. Buka URL yang diberikan Vercel
2. Anda akan melihat halaman login
3. Coba login dengan akun demo:
   - Admin: admin@cbt.com / admin123
   - Siswa: siswa1@cbt.com / siswa123

### 5.2 Cek Database

1. Buka Supabase Dashboard
2. Klik **Table Editor**
3. Pastikan semua tabel ada

### 5.3 Test Fitur

1. Login sebagai siswa
2. Coba kerjakan ujian
3. Submit dan cek hasil

---

## 🔄 Langkah 6: Update Code (Opsional)

Setiap kali Anda mengubah code:

```bash
# Commit perubahan
git add .
git commit -m "feat: update fitur"
git push

# Vercel akan otomatis redeploy!
```

---

## 🛠️ Langkah 7: Setup Custom Domain (Opsional)

### 7.1 Beli Domain

Beli domain di:
- Namecheap
- GoDaddy
- Niagahoster
- Domainesia

### 7.2 Tambah Domain di Vercel

1. Buka project di Vercel
2. Klik **Settings** → **Domains**
3. Masukkan domain Anda (misal: `sekolah.sch.id`)
4. Ikuti instruksi DNS yang diberikan Vercel

### 7.3 Update DNS

Di registrar domain Anda, tambahkan DNS records sesuai instruksi Vercel:

```
Type: CNAME
Name: @
Value: cname.vercel-dns.com

Type: CNAME
Name: www
Value: cname.vercel-dns.com
```

### 7.4 SSL Certificate

Vercel akan otomatis setup SSL (HTTPS) dalam beberapa menit.

---

## 📊 Langkah 8: Monitoring & Maintenance

### 8.1 Monitor di Vercel

1. Buka project di Vercel
2. Lihat **Analytics** untuk traffic
3. Lihat **Logs** untuk error
4. Lihat **Deployments** untuk history deploy

### 8.2 Backup Database Supabase

Supabase otomatis backup:
- **Daily backups** (gratis)
- **Point-in-time recovery** (7 days, gratis)

Cek di: Supabase → Settings → Database → Backups

### 8.3 Update Dependencies

Secara berkala:

```bash
# Cek update
npm outdated

# Update dependencies
npm update

# Commit & push
git add .
git commit -m "chore: update dependencies"
git push
```

---

## 🐛 Troubleshooting

### Masalah: "Connection Refused"

**Solusi**:
1. Cek DATABASE_URL di Vercel
2. Pastikan password Supabase benar
3. Cek Supabase project tidak paused

### Masalah: "Prisma Client Not Generated"

**Solusi**:
1. Tambahkan script di `package.json`:

```json
"scripts": {
  "postinstall": "prisma generate"
}
```

2. Re-deploy di Vercel

### Masalah: "Cannot Read Property of Undefined"

**Solusi**:
1. Cek database migration sudah berjalan
2. Pastikan semua tabel ada di Supabase

### Masalah: Website Lambat

**Solusi**:
1. Enable caching di Vercel
2. Optimize images
3. Gunakan CDN (Vercel sudah include)

---

## 💰 Biaya

### Gratis Tier:

**Vercel**:
- ✅ Unlimited deployments
- ✅ 100GB bandwidth/bulan
- ✅ SSL gratis
- ✅ CDN global

**Supabase**:
- ✅ 500MB database storage
- ✅ 1GB file storage
- ✅ 50,000 monthly active users
- ✅ 2GB bandwidth/bulan

### Kapan Perlu Upgrade?

- User > 100 active/bulan
- Database > 500MB
- Bandwidth > 2GB/bulan
- Butuh custom domain (bisa di free tier Vercel)

---

## 📚 Resources

- [Vercel Docs](https://vercel.com/docs)
- [Supabase Docs](https://supabase.com/docs)
- [Prisma Deployment](https://www.prisma.io/docs/guides/deployment)

---

## 🎉 Selesai!

Aplikasi CBT Anda sekarang online! 🚀

URL Anda: `https://cbt-app-xxxxx.vercel.app`

Anda bisa:
- Share URL ke siswa/guru
- Update kapan saja dengan git push
- Monitor performance di Vercel
- Manage data di Supabase

**Selamat!** 🎊
