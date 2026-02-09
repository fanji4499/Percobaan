# Panduan Deployment Aplikasi CBT

Panduan lengkap untuk mengonlinekan aplikasi CBT agar bisa diakses dari internet.

## 🌟 Opsi Deployment

Ada beberapa opsi untuk mengonlinekan aplikasi Next.js:

1. **Vercel** (Rekomendasi - Paling Mudah)
2. **Railway** (Mudah, mendukung database)
3. **Render** (Gratis untuk deployment)
4. **VPS** (DigitalOcean, AWS, dll - Lebih fleksibel)

---

## 🚀 Opsi 1: Vercel (Rekomendasi)

Vercel adalah platform buatan pencipta Next.js, sehingga sangat optimal untuk aplikasi ini.

### Langkah 1: Persiapan

1. Pastikan kode sudah di-commit ke Git (GitHub/GitLab/Bitbucket)
2. Siapkan akun Vercel di [vercel.com](https://vercel.com)

### Langkah 2: Setup Database untuk Production

⚠️ **PENTING**: SQLite tidak cocok untuk production dengan banyak user. Gunakan PostgreSQL.

#### Install PostgreSQL di lokal atau gunakan layanan cloud:
- **Supabase** (Gratis, PostgreSQL)
- **Neon** (Gratis, PostgreSQL)
- **PlanetScale** (MySQL)

#### Update Prisma Schema untuk PostgreSQL:

Buka `prisma/schema.prisma` dan ubah:

```prisma
datasource db {
  provider = "postgresql"  // Ganti dari "sqlite"
  url      = env("DATABASE_URL")
}
```

### Langkah 3: Push ke GitHub

```bash
# Jika belum ada git
git init

# Add semua file
git add .

# Commit
git commit -m "Initial commit - CBT Application"

# Buat repository di GitHub, lalu:
git remote add origin https://github.com/username/cbt-app.git
git branch -M main
git push -u origin main
```

### Langkah 4: Deploy ke Vercel

1. Login ke [Vercel Dashboard](https://vercel.com/dashboard)
2. Klik **"Add New..."** → **"Project"**
3. Import repository GitHub Anda
4. Konfigurasi Environment Variables:

   Di bagian **Environment Variables**, tambahkan:

   ```
   DATABASE_URL = postgresql://user:password@host:5432/database?sslmode=require
   ```

   Contoh dari Supabase:
   ```
   DATABASE_URL = postgresql://postgres:[YOUR-PASSWORD]@db.[YOUR-PROJECT].supabase.co:5432/postgres
   ```

5. Klik **"Deploy"**

6. Setelah deploy selesai, Vercel akan memberikan URL seperti:
   ```
   https://cbt-app.vercel.app
   ```

### Langkah 5: Setup Database di Vercel

Setelah deploy pertama:

1. Buka **Settings** → **Environment Variables**
2. Pastikan `DATABASE_URL` sudah benar
3. Push database schema:

```bash
# Generate Prisma Client
npx prisma generate

# Push schema ke database production
npx prisma db push

# Seed data (opsional)
node prisma/seed.ts
```

### Langkah 6: Re-deploy

1. Vercel akan otomatis redeploy saat Anda push ke GitHub
2. Atau manual dari dashboard Vercel

### Kelebihan Vercel:
✅ Gratis untuk personal use
✅ Auto HTTPS (SSL)
✅ Auto deploy dari GitHub
✅ CDN global
✅ Sangat cepat untuk Next.js

---

## 🚂 Opsi 2: Railway (Mendukung Database Bawaan)

Railway menyediakan hosting dan database dalam satu platform.

### Langkah 1: Sign Up

1. Daftar di [railway.app](https://railway.app)
2. Connect akun GitHub

### Langkah 2: Buat Project

1. Klik **"New Project"** → **"Deploy from GitHub repo"**
2. Pilih repository CBT Anda
3. Railway akan mendeteksi Next.js secara otomatis

### Langkah 3: Tambah Database

1. Di project Railway, klik **"New Service"** → **"Database"** → **"PostgreSQL"**
2. Railway akan membuat database PostgreSQL

### Langkah 4: Konfigurasi Environment Variables

1. Klik pada service Next.js
2. Masuk ke tab **"Variables"**
3. Tambahkan:

```
DATABASE_URL = ${{postgres.DATABASE_URL}}
NODE_ENV = production
```

4. Tambahkan script di `package.json`:

```json
"scripts": {
  "postinstall": "prisma generate"
}
```

### Langkah 5: Setup Database

1. Buka service database
2. Klik **"Connect"** → **"Prisma"**
3. Copy schema ke `prisma/schema.prisma`:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

4. Push schema:
```bash
npx prisma db push
```

### Langkah 6: Deploy

1. Railway akan otomatis deploy
2. URL akan diberikan seperti: `https://cbt-app.up.railway.app`

### Kelebihan Railway:
✅ Database included
✅ Mudah setup
✅ Dashboard yang bagus
✅ Gratis tier cukup untuk testing

---

## ☁️ Opsi 3: Render (Gratis)

### Langkah 1: Sign Up

1. Daftar di [render.com](https://render.com)
2. Connect GitHub

### Langkah 2: Deploy Web Service

1. Klik **"New +"** → **"Web Service"**
2. Pilih repository CBT Anda
3. Configure:
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `npm start`
   - **Environment**: Node

### Langkah 3: Setup Database

1. Buat PostgreSQL database di Render (New → PostgreSQL)
2. Copy **Internal Database URL**
3. Di Web Service, tambahkan Environment Variable:

```
DATABASE_URL = [paste-database-url-here]
```

### Langkah 4: Update Schema

Ubah `prisma/schema.prisma`:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

### Langkah 5: Deploy

Render akan otomatis deploy. URL akan seperti:
`https://cbt-app.onrender.com`

### Kelebihan Render:
✅ Gratis untuk web service
✅ Gratis PostgreSQL database
✅ Auto SSL
✅ Auto deploy dari GitHub

---

## 🖥️ Opsi 4: VPS (DigitalOcean, AWS, dll)

Untuk kontrol penuh, gunakan VPS.

### Langkah 1: Setup VPS

Contoh dengan DigitalOcean:

1. Buat droplet di [DigitalOcean](https://digitalocean.com)
2. Pilih OS: Ubuntu 22.04
3. Pilih size: Minimal 1GB RAM
4. Access via SSH

```bash
ssh root@your-server-ip
```

### Langkah 2: Install Dependencies

```bash
# Update system
apt update && apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt install -y nodejs

# Install PostgreSQL
apt install -y postgresql postgresql-contrib

# Install Nginx
apt install -y nginx

# Install PM2
npm install -g pm2
```

### Langkah 3: Setup Database

```bash
# Masuk ke PostgreSQL
sudo -u postgres psql

# Buat database dan user
CREATE DATABASE cbt_db;
CREATE USER cbt_user WITH PASSWORD 'strong_password';
GRANT ALL PRIVILEGES ON DATABASE cbt_db TO cbt_user;
\q
```

### Langkah 4: Clone & Setup Project

```bash
# Clone repository
git clone https://github.com/username/cbt-app.git
cd cbt-app

# Install dependencies
npm install

# Setup environment
cat > .env << EOF
DATABASE_URL="postgresql://cbt_user:strong_password@localhost:5432/cbt_db"
NODE_ENV=production
EOF

# Update Prisma schema ke PostgreSQL
# Edit prisma/schema.prisma: provider = "postgresql"

# Push database
npx prisma generate
npx prisma db push

# Seed data (opsional)
node prisma/seed.ts
```

### Langkah 5: Build & Start

```bash
# Build application
npm run build

# Start dengan PM2
pm2 start npm --name "cbt-app" -- start

# Save PM2 config
pm2 save
pm2 startup
```

### Langkah 6: Setup Nginx Reverse Proxy

```bash
# Create Nginx config
cat > /etc/nginx/sites-available/cbt << EOF
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host \$host;
        proxy_cache_bypass \$http_upgrade;
    }
}
EOF

# Enable site
ln -s /etc/nginx/sites-available/cbt /etc/nginx/sites-enabled/

# Test & restart Nginx
nginx -t
systemctl restart nginx
```

### Langkah 7: Setup SSL (Let's Encrypt)

```bash
# Install Certbot
apt install -y certbot python3-certbot-nginx

# Get SSL certificate
certbot --nginx -d your-domain.com
```

### Kelebihan VPS:
✅ Kontrol penuh
✅ Bisa custom configuration
✅ Lebih murah untuk traffic tinggi
✅ Bisa host multiple app

---

## 📝 Checklist Sebelum Deploy

### 1. Environment Variables
Pastikan environment variables tersedia:
- `DATABASE_URL` (PostgreSQL connection string)
- `NODE_ENV=production`

### 2. Database Migration
```bash
npx prisma generate
npx prisma db push
```

### 3. Build Test
```bash
npm run build
npm start
```

### 4. Security Check
- [ ] Password di environment variable, bukan di code
- [ ] Database tidak accessible dari public
- [ ] HTTPS enabled
- [ ] Rate limiting (opsional)

### 5. Performance Check
- [ ] Images optimized
- [ ] Bundle size reasonable
- [ ] CDN configured (jika perlu)

---

## 🔧 Troubleshooting

### Error: Database Connection Failed

**Masalah**: Tidak bisa connect ke database

**Solusi**:
1. Cek `DATABASE_URL` environment variable
2. Pastikan database sudah dibuat
3. Pastikan user database memiliki permission yang cukup
4. Cek firewall tidak memblokir port database

### Error: Build Failed

**Masalah**: Build gagal di Vercel/Railway/Render

**Solusi**:
1. Cek logs untuk error detail
2. Pastikan `package.json` scripts benar
3. Cek dependencies terinstall
4. Pastikan Prisma schema valid

### Error: Runtime Error

**Masalah**: App berhasil deploy tapi error saat diakses

**Solusi**:
1. Cek runtime logs
2. Pastikan database migration sudah dijalankan
3. Cek environment variables
4. Pastikan Prisma Client sudah di-generate

### Database Selalu Reset

**Masalah**: Data hilang setiap redeploy

**Solusi**:
1. Jangan gunakan SQLite untuk production
2. Gunakan external database (PostgreSQL)
3. Pastikan `DATABASE_URL` mengarah ke database persisten

---

## 💡 Tips Best Practices

### 1. Gunakan Database Cloud
- **Supabase**: Gratis, PostgreSQL, mudah
- **Neon**: Serverless PostgreSQL
- **PlanetScale**: MySQL, scalable

### 2. Monitor & Logging
- Setup error tracking (Sentry)
- Monitor uptime (UptimeRobot)
- Log analytics (Vercel Analytics, Google Analytics)

### 3. Backup Database
- Automated backup (supabase/Neon punya fitur ini)
- Regular backup manual untuk VPS

### 4. Security
- Selalu gunakan HTTPS
- Environment variables untuk sensitive data
- Rate limiting untuk API
- Regular dependency updates

### 5. Performance
- Enable image optimization
- Use CDN untuk static assets
- Implement caching
- Monitor bundle size

---

## 📊 Perbandingan Platform

| Platform | Gratis | Database | Ease of Use | Speed |
|----------|--------|----------|-------------|-------|
| Vercel | ✅ | ❌ (perlu external) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Railway | ✅ | ✅ PostgreSQL | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Render | ✅ | ✅ PostgreSQL | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| VPS | ❌ | Manual setup | ⭐⭐ | ⭐⭐⭐⭐ |

---

## 🎯 Rekomendasi

### Untuk Testing/Penggunaan Kecil:
**Vercel + Supabase** (Gratis)
- Vercel untuk hosting
- Supabase untuk database

### Untuk Production Scale:
**VPS (DigitalOcean/Linode) + Managed Database**
- Lebih kontrol
- Lebih hemat untuk traffic tinggi
- Database terpisah untuk backup

### Untuk Quick Start:
**Railway**
- Semua dalam satu platform
- Sangat mudah setup

---

## 📚 Resources Tambahan

- [Vercel Docs](https://vercel.com/docs)
- [Railway Docs](https://docs.railway.app)
- [Render Docs](https://render.com/docs)
- [Prisma Deployment](https://www.prisma.io/docs/guides/deployment)
- [Next.js Deployment](https://nextjs.org/docs/deployment)

---

**Catatan**: Pilih platform yang sesuai dengan kebutuhan dan budget Anda. Untuk mulai, Vercel + Supabase adalah kombinasi terbaik (gratis dan powerful).
