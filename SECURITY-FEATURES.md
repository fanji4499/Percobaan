# Fitur Keamanan Ujian CBT

## 📋 Ringkasan

Aplikasi CBT dilengkapi dengan berbagai fitur keamanan untuk mencegah kecurangan selama ujian berlangsung.

## 🔒 Fitur Keamanan yang Tersedia

### 1. Mode Fullscreen Wajib
- **Deskripsi**: Siswa diwajibkan berada dalam mode fullscreen selama ujian
- **Cara Kerja**:
  - Saat memulai ujian, siswa akan diminta masuk ke mode fullscreen
  - Overlay muncul meminta siswa mengaktifkan fullscreen
  - Jika keluar dari fullscreen, peringatan akan muncul
  - Tombol tersedia untuk kembali ke fullscreen

### 2. Anti-Screenshot
- **Deskripsi**: Mencegah pengambilan screenshot halaman ujian
- **Cara Kerja**:
  - Blokir tombol PrintScreen
  - Peringatan muncul jika mencoba screenshot
  - Catat sebagai pelanggaran

### 3. Anti-Copy/Paste
- **Deskripsi**: Mencegah copy dan paste selama ujian
- **Cara Kerja**:
  - Blokir event copy, cut, dan paste
  - Blokir shortcut keyboard (Ctrl+C, Ctrl+V, Ctrl+X)
  - Peringatan muncul jika mencoba melakukan copy/paste

### 4. Anti-Klik Kanan
- **Deskripsi**: Mencegah klik kanan (context menu)
- **Cara Kerja**:
  - Blokir event contextmenu
  - Peringatan muncul jika mencoba klik kanan

### 5. Deteksi Split Screen
- **Deskripsi**: Mendeteksi jika siswa menggunakan split screen
- **Cara Kerja**:
  - Pantau perubahan ukuran window
  - Jika ukuran berubah signifikan, kemungkinan split screen
  - Peringatan muncul dan meminta kembali ke fullscreen
  - Catat sebagai pelanggaran

### 6. Deteksi Double Monitor
- **Deskripsi**: Mencegah penggunaan monitor ganda
- **Cara Kerja**:
  - Mode fullscreen membatasi tampilan ke satu monitor
  - Jika mencoba menggunakan monitor lain, fullscreen akan keluar
  - Terdeteksi sebagai pelanggaran

### 7. Deteksi Meninggalkan Halaman
- **Deskripsi**: Mendeteksi jika siswa meninggalkan tab atau browser
- **Cara Kerja**:
  - Gunakan Page Visibility API
  - Catat waktu halaman disembunyikan
  - Jika lebih dari 3 detik, catat sebagai pelanggaran
  - Peringatan muncul saat kembali ke halaman

### 8. Anti-Developer Tools
- **Deskripsi**: Mencegah pembukaan Developer Tools
- **Cara Kerja**:
  - Blokir F12
  - Blokir Ctrl+Shift+I
  - Peringatan muncul jika mencoba membuka

### 9. Sistem Pelanggaran
- **Deskripsi**: Melacak dan memberi konsekuensi untuk pelanggaran
- **Cara Kerja**:
  - Setiap pelanggaran dihitung
  - Peringatan muncul dengan nomor pelanggaran
  - Setelah 3 pelanggaran, ujian otomatis dikumpulkan
  - Counter pelanggaran ditampilkan di header

### 10. Auto-Save Jawaban
- **Deskripsi**: Menyimpan jawaban secara otomatis
- **Cara Kerja**:
  - Auto-save setiap 10 detik
  - Auto-save 2 detik setelah jawaban berubah
  - Notifikasi "Tersimpan" muncul saat berhasil
  - Notifikasi "Gagal menyimpan" jika terjadi error

### 11. Anti-Text Selection
- **Deskripsi**: Mencegah seleksi teks
- **Cara Kerja**:
  - CSS `user-select: none`
  - Blokir event selectstart
  - Tidak bisa menyeleksi teks soal atau jawaban

### 12. Anti-Drag and Drop
- **Deskripsi**: Mencegah drag dan drop konten
- **Cara Kerja**:
  - Blokir event dragstart
  - Blokir event drop
  - Tidak bisa drag gambar atau teks

## 📊 Indikator Visual

### Header Menampilkan:
1. **Status Aman/Perhatian** - Badge yang menunjukkan status fullscreen
2. **Counter Pelanggaran** - Badge yang menunjukkan jumlah pelanggaran (jika ada)
3. **Timer** - Waktu sisa ujian dengan peringatan warna jika kurang dari 5 menit
4. **Progress Jawaban** - Jumlah soal yang sudah dijawab

### Navigasi Soal Menampilkan:
1. **Status Auto-save** - Menunjukkan bahwa auto-save aktif
2. **Status Fullscreen** - Menunjukkan apakah fullscreen aktif

### Notifikasi:
1. **Auto-save** - Notifikasi hijau saat tersimpan, merah saat gagal
2. **Peringatan Fullscreen** - Alert merah jika keluar dari fullscreen

## 🚨 Alur Pelanggaran

### Pelanggaran 1:
- Peringatan: "Pelanggaran ke-1"
- Siswa diminta kembali ke fullscreen
- Ujian berlanjut

### Pelanggaran 2:
- Peringatan: "Pelanggaran ke-2"
- Siswa diminta kembali ke fullscreen
- Ujian berlanjut

### Pelanggaran 3:
- Alert: "Anda telah melakukan 3 pelanggaran. Ujian akan otomatis dikumpulkan."
- Jawaban otomatis dikumpulkan
- Siswa diarahkan ke halaman hasil

## 💡 Tips Penggunaan

### Untuk Siswa:
1. **Selalu dalam mode fullscreen** - Pastikan tidak keluar dari fullscreen selama ujian
2. **Jangan buka tab lain** - Fokus hanya pada tab ujian
3. **Jangan gunakan shortcut keyboard** - Hindari Ctrl+C, Ctrl+V, dll
4. **Perhatikan notifikasi** - Baca semua peringatan yang muncul
5. **Jawaban auto-save** - Tidak perlu khawatir kehilangan jawaban

### Untuk Guru/Admin:
1. **Jelaskan aturan** - Beritahu siswa tentang sistem keamanan sebelum ujian
2. **Demo mode fullscreen** - Tunjukkan cara masuk fullscreen
3. **Monitor pelanggaran** - Perhatikan jika ada siswa dengan pelanggaran banyak
4. **Backup data** - Pastikan data jawaban tersimpan dengan baik

## 🔧 Technical Details

### Browser Support:
- **Chrome/Edge**: Full support
- **Firefox**: Full support
- **Safari**: Full support (dengan prefix webkit)
- **Opera**: Full support

### APIs yang Digunakan:
1. **Fullscreen API** - Untuk mode fullscreen
2. **Page Visibility API** - Untuk mendeteksi tab inactive
3. **Clipboard API** - Untuk memblokir copy/paste
4. **Keyboard Events** - Untuk memblokir shortcut
5. **Resize Event** - Untuk mendeteksi perubahan ukuran layar

### Limitations:
1. **OS-level screenshot** (PrintScreen di OS) tidak bisa sepenuhnya diblokir
2. **Screenshot dengan perangkat eksternal** (kamera) tidak bisa dideteksi
3. **Multiple browser windows** di monitor berbeda bisa jadi celah
4. **Mobile devices** memiliki perilaku fullscreen yang berbeda

## 📝 Log Perubahan

### Versi Terbaru:
- ✅ Tambah mode fullscreen wajib
- ✅ Tambah anti-screenshot
- ✅ Tambah anti-copy/paste
- ✅ Tambah deteksi split screen
- ✅ Tambah deteksi double monitor
- ✅ Tambah sistem pelanggaran (3x auto-submit)
- ✅ Tingkatkan auto-save (setiap 10 detik)
- ✅ Tambah anti-text selection
- ✅ Tambah anti-drag and drop
- ✅ Tambah indikator visual di header
- ✅ Tambah overlay prompt fullscreen

## 🆘 Troubleshooting

### Fullscreen tidak bisa diaktifkan:
1. Pastikan browser mendukung Fullscreen API
2. Coba refresh halaman
3. Pastikan tidak ada popup blocker
4. Coba browser lain (Chrome/Edge/Firefox)

### Tidak bisa mengetik jawaban essay:
1. Pastikan tidak dalam mode seleksi
2. Coba klik lagi pada text area
3. Refresh halaman (jawaban tersimpan)

### Peringatan terus muncul:
1. Pastikan browser dalam mode fullscreen
2. Tutup tab lain yang mungkin terbuka
3. Pastikan tidak ada notifikasi yang mengganggu

### Ujian otomatis dikumpulkan:
- Ini terjadi karena 3 pelanggaran terdeteksi
- Hubungi guru/admin jika ini adalah kesalahan
- Jawaban sudah tersimpan sebelum dikumpulkan

---

**Catatan**: Fitur keamanan ini dirancang untuk mencegah kecurangan dasar. Tidak ada sistem yang 100% kebal terhadap kecurangan. Kombinasi pengawasan manual dan teknis diperlukan untuk hasil terbaik.
