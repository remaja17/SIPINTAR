# SI PINTAR CBT — Starter v1.0

Aplikasi PWA ujian sekolah (website installable, cache offline, timer, bank soal lokal, penilaian otomatis) yang siap dipublikasikan sebagai website statis di Cloudflare Pages.

## Akun demo
- Admin: `admin` / `pintar123`
- Siswa: `siswa01` / `pintar123`

**Penting:** akun demo dan bank soal pada versi starter ini disimpan lokal di browser. Jangan gunakan untuk ujian resmi atau data siswa sungguhan sebelum mengaktifkan backend, autentikasi aman, dan penyimpanan server. Password demo bukan sistem keamanan produksi.

## Jalankan lokal
1. Install Node.js LTS.
2. Ekstrak folder proyek.
3. Buka terminal pada folder proyek.
4. Jalankan:
   ```bash
   npm install
   npx wrangler pages dev public
   ```
5. Buka alamat lokal yang ditampilkan Wrangler. Uji offline dengan membuka situs sekali saat online, lalu matikan jaringan dan muat ulang.

Alternatif cepat: jalankan server statis lokal. Service worker membutuhkan HTTPS atau localhost.

## Deploy gratis ke Cloudflare Pages
1. Buat akun Cloudflare.
2. Buat repository GitHub baru, unggah isi folder proyek.
3. Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git. Pastikan membuat proyek Pages, bukan Worker.
4. Pilih repository.
5. Framework preset: None; Build command kosong; Build output directory: `public`; Root directory: `/`. Jangan isi Deploy command; Pages tidak memakai `npx wrangler deploy` pada pengaturan build.
6. Deploy. Cloudflare memberi alamat `https://nama-proyek.pages.dev`.
7. Setiap push ke branch produksi akan memicu deploy ulang.

Endpoint pemeriksaan: `/api/health`.

## Cara uji aplikasi
1. Login sebagai admin, tambahkan soal melalui panel guru.
2. Logout, masuk sebagai `siswa01`.
3. Tekan Mulai Ujian, pilih jawaban, navigasi soal, lalu Selesaikan Ujian.
4. Nilai tampil dan tersimpan pada browser yang sama.
5. Install PWA melalui menu browser atau tombol Pasang Aplikasi (jika didukung).

## Batasan versi starter
- Offline bekerja untuk shell aplikasi dan data lokal browser; paket soal perlu pernah dimuat/ditambahkan di perangkat sebelum offline.
- Nilai offline belum otomatis tersinkron ke server. Endpoint sinkronisasi dan autentikasi produksi perlu dibangun sebelum digunakan lintas perangkat.
- Pengawasan browser hanya mendeteksi sebagian perpindahan fokus/tab. Browser tidak dapat mencegah membuka aplikasi lain, split-screen, screenshot, atau menggunakan perangkat kedua.
- Untuk Android kiosk sesungguhnya, gunakan Android Lock Task Mode / dedicated device dengan provisioning Device Owner oleh administrator sekolah. Ini memerlukan konfigurasi perangkat Android dan native app, bukan sekadar halaman website.

## Struktur
- `public/` — PWA frontend
- `functions/api/health.js` — Pages Function contoh
- `schema.sql` — rancangan skema Cloudflare D1 untuk backend berikutnya
- `android-wrapper/` — catatan integrasi APK
- `docs/` — rancangan teknis
\n\n## Penting: Pages, bukan Workers Build\nRepository ini adalah Cloudflare Pages. Buat proyek melalui Create application → Pages → Connect to Git. Jika layar pengaturan menampilkan Deploy command `npx wrangler deploy`, itu adalah alur Workers dan bukan pengaturan Pages yang dimaksud.\n