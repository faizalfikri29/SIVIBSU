# SiVibsu Portal - Sistem Informasi Bantuan Sosial Terpadu

SiVibsu Portal adalah kerangka purwarupa digital terpadu (high-fidelity prototype) untuk memeriksa dan mengelola basis data penerima bantuan sosial kementerian sosial. Aplikasi ini dirancang berdasarkan mockup antarmuka pemerintah resmi (light mode, navy blue accents, rounded cards) yang responsif untuk perangkat seluler maupun desktop.

## 📁 Struktur Folder Portal

```text
/sivibsu-portal
├── index.html                 → Landing Page & Cek Status NIK (Mockup 1)
├── hasil-cek.html             → Hasil Cek NIK Berhasil & Unduh PDF (Mockup 5)
├── gagal.html                 → Hasil Cek NIK Tidak Ditemukan / Gagal
├── login.html                 → Masuk Akun Petugas/Admin (Mockup 4)
├── register.html              → Registrasi Akun Petugas Baru dengan Role (RBAC)
├── info-program.html          → Halaman Publik Informasi Program & Syarat Bansos
├── Dockerfile                 → Konfigurasi Build Container Nginx
├── docker-compose.yml         → Orkestrasi Deployment Container
├── .env.example               → Template Variabel Lingkungan Produksi Pemda
├── dashboard/
│   ├── index.html             → Ringkasan Realisasi Dinamis & Laporan Eksekutif PDF
│   ├── data-penerima.html     → CRUD & Verifikasi Penerima Bansos (Dinamis + jsPDF)
│   ├── peta-sebaran.html      → Peta Spasial Geografis Penerima (Dinamis Leaflet)
│   └── integrasi.html         → Monitor API Integrasi Kemensos, ESDM & Kemendikbud
├── assets/
│   ├── css/
│   │   └── style.css          → Desain Sistem Utama (Light Mode & Tab)
│   └── img/
│       └── control_room_hero.png  → Ilustrasi Pusat Kendali Hero
└── README.md                  → Dokumentasi Teknis
```

---

## ⚡ Fitur Utama & Skenario Pengujian

### 1. Pencarian Status Kepesertaan (Public NIK Checker)
- Buka [index.html](index.html) di browser Anda.
- Masukkan 16 digit Nomor Induk Kependudukan (NIK) di kolom pencarian.
- Sistem akan memeriksa database dinamis di `LocalStorage`. Jika ditemukan dan berstatus **Aktif**, Anda dialihkan ke [hasil-cek.html](hasil-cek.html) lengkap dengan tombol **Unduh Surat Keterangan** (PDF) dan **Lihat Info Bantuan**. Jika berstatus **Pending / Di Tolak**, Anda akan dialihkan ke [gagal.html](gagal.html).
- **Fallback Skenario**: Jika NIK tidak ada di database, sistem menggunakan kecocokan angka terakhir: **Genap** mengarah ke sukses, dan **Ganjil** mengarah ke gagal.

### 2. Autentikasi & Hak Akses Berbasis Peran (RBAC)
- Daftarkan akun baru di [register.html](register.html) dan tentukan Peran Akses Anda:
  - **Petugas Input**: Mampu menambahkan data KPM baru dan mengedit detail dasar, namun tidak bisa mengedit status verifikasi (terkunci) dan dilarang menghapus data.
  - **Verifikator**: Mampu meninjau KPM dan merubah status verifikasi (Aktif/Pending/Ditolak), namun tidak bisa menambah KPM baru atau menghapusnya.
  - **Admin**: Hak akses penuh (CRUD, Verifikasi, Hapus, manual sync lintas API).
- Masuk melalui [login.html](login.html) dengan email terdaftar, atau gunakan akun default:
  - **Email**: `admin@sivibsu.go.id`
  - **Sandi**: `admin123` (Masuk otomatis sebagai Admin).

### 3. Dashboard Ringkasan & Laporan Eksekutif PDF
- Halaman [dashboard/index.html](dashboard/index.html) menampilkan visualisasi statistik dinamis berdasarkan database `LocalStorage`.
- Klik tombol **"Laporan Eksekutif (PDF)"** untuk membangkitkan dokumen laporan agregat resmi untuk Pemda Depok secara instan (di bawah 2 detik).

### 4. Peta Spasial Distribusi Dinamis
- Halaman [dashboard/peta-sebaran.html](dashboard/peta-sebaran.html) memvisualisasikan data penerima di wilayah Depok (Cimanggis, Cilodong, Beji) secara geografis secara otomatis. Marker dan diagram sidebar terhitung real-time.

### 5. Integrasi Data Lintas Lembaga
- Buka halaman [dashboard/integrasi.html](dashboard/integrasi.html) untuk memeriksa status koneksi API otomatis dengan Kemensos RI (DTKS), Kementerian ESDM, dan Kemendikbud Ristek.

---

## 🚀 Cara Menjalankan & Deployment Server

### A. Menjalankan Langsung Secara Lokal
1. Buka berkas [index.html](index.html) langsung melalui double-click pada file explorer Anda.
2. (Opsional) Jalankan server python di dalam direktori folder root `sivibsu-portal/`:
   ```bash
   python -m http.server 8000
   ```
   Buka browser dan akses alamat `http://localhost:8000`.

### B. Deployment dengan Docker (Rekomendasi Pemda Depok)
Sistem ini siap di-deploy secara instan ke server produksi pemerintah menggunakan kontainerisasi Docker:
1. Pastikan Docker dan Docker Compose telah terpasang di server.
2. Buat file `.env` berdasarkan template `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Jalankan container dengan perintah:
   ```bash
   docker-compose up --build -d
   ```
4. Aplikasi akan aktif di alamat `http://localhost:8080` melalui port web server Nginx yang aman.
