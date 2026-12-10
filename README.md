# 🎓 PPDB System — Sistem Informasi Penerimaan Peserta Didik Baru

Aplikasi web *full-stack* untuk mendigitalisasi proses pendaftaran calon siswa, verifikasi berkas administrasi, hingga pengumuman hasil seleksi Penerimaan Peserta Didik Baru (PPDB) secara terpusat.

🔗 **Live Demo:** *(Isi URL deploy di sini setelah online)*

---

## ✨ Fitur Utama

- **Pendaftaran Online Calon Siswa:** Formulir pengisian biodata lengkap, pemilihan jalur pendaftaran, serta pengunggahan dokumen persyaratan secara mandiri.
- **Dashboard Verifikasi Admin:** Panel panitia untuk memeriksa data pendaftar, memvalidasi kelengkapan berkas, dan memperbarui status seleksi (*Menunggu Verifikasi*, *Terverifikasi*, *Diterima*, *Ditolak*).
- **Cek Status Seleksi Real-Time:** Calon siswa dapat memantau progres verifikasi berkas dan hasil kelulusan langsung melalui akun atau nomor pendaftaran.
- **Manajemen Gelombang & Kuota:** Pengaturan jadwal pendaftaran, jalur seleksi, serta kuota penerimaan secara dinamis.

---

## 🛠️ Tech Stack

- **Frontend:** Next.js, TypeScript, Tailwind CSS
- **Backend:** Node.js, Express.js
- **Database & ORM:** Supabase (PostgreSQL), Prisma ORM

---

## 🚀 Instalasi & Menjalankan Secara Lokal

1. **Clone repositori ini:**
   ```bash
   git clone [https://github.com/argabayu-cloud/ppdb-system.git](https://github.com/argabayu-cloud/ppdb-system.git)
   cd ppdb-system
   ```

2. **Install dependencies (Frontend & Backend):**
   ```bash
   npm install
   ```

3. **Konfigurasi Environment Variables:**
   Salin `.env.example` menjadi `.env` pada folder backend dan frontend, lalu sesuaikan kredensial Supabase dan URL API:
   ```env
   DATABASE_URL=your_supabase_postgresql_connection_url
   DIRECT_URL=your_supabase_direct_connection_url
   PORT=5000
   NEXT_PUBLIC_API_URL=http://localhost:5000
   ```

4. **Sinkronisasi skema database Prisma:**
   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Jalankan server development:**
   ```bash
   npm run dev
   ```
