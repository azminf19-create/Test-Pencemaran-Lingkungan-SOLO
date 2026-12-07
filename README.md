# BIO-EXAM — Online Examination

Starter MVP aplikasi ujian esai daring berbasis Next.js + Supabase.

## Fitur pada starter ini
- Login administrator menggunakan akun Supabase Auth.
- Membuat ujian esai dan kode akses.
- Peserta masuk menggunakan nama, kelas, dan kode ujian tanpa akun.
- Menampilkan soal esai, menyimpan jawaban, penghitung waktu, pengumpulan jawaban.
- Mencatat perpindahan tab sebagai indikator aktivitas (bukan bukti pasti kecurangan).

## Penting sebelum deployment
1. Pastikan tabel Supabase sesuai skema yang sudah dibuat.
2. `SUPABASE_SERVICE_ROLE_KEY` hanya boleh disimpan di Environment Variables Vercel. Jangan pernah memakai awalan `NEXT_PUBLIC_` untuk secret ini.
3. Isi `ADMIN_USER_ID` dengan UUID akun admin dari Supabase Authentication → Users.
4. Aplikasi menggunakan service role hanya di server API. Jangan menambahkan key tersebut ke kode frontend atau GitHub.
5. Untuk produksi, tambahkan pembatasan percobaan kode ujian, proteksi spam, dan kebijakan retensi data. Uji dahulu dengan akun/data percobaan.

## Variabel lingkungan
Salin `.env.example` menjadi `.env.local` untuk pengembangan lokal atau masukkan nilainya di Vercel → Project → Settings → Environment Variables:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`
- `SUPABASE_SERVICE_ROLE_KEY` (rahasia server)
- `ADMIN_USER_ID` (UUID akun admin)

## Jalankan lokal
```bash
npm install
npm run dev
```
Buka http://localhost:3000

## Deploy
Import repository GitHub ini ke Vercel, isi empat environment variables di atas, lalu deploy.

## Catatan skema
Kode ini mengasumsikan tabel `exams`, `questions`, `participants`, `answers`, dan `activity_logs` sesuai struktur BIO-EXAM yang telah dibuat. Kolom `participants.status` menggunakan nilai `in_progress` dan `submitted`.
