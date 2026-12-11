# Rencana produksi SI PINTAR

1. Identitas pengguna: autentikasi server, password hash Argon2id/bcrypt, sesi aman, reset password, role admin/guru/siswa.
2. Data terpusat: Cloudflare D1 untuk pengguna, kelas, ujian, soal, jawaban, nilai, dan audit log.
3. Paket offline: guru menerbitkan paket ujian bertanda tangan; perangkat mengunduh sebelum ujian; jawaban dicatat lokal dengan ID unik; sinkronisasi idempoten saat koneksi pulih.
4. Integritas ujian: token ujian sekali pakai, batas waktu server, randomisasi soal/opsi, autosave, log visibility/focus/fullscreen, deteksi duplikasi percobaan.
5. Android kiosk: aplikasi native khusus, managed device/Device Owner, Lock Task allowlist, matikan status bar/quick settings melalui kebijakan perangkat jika didukung.
6. Privasi: minimalkan data pribadi, enkripsi transport TLS, kontrol akses guru per kelas, retensi dan backup, audit perubahan nilai.
7. Pengujian: offline/online, kehilangan jaringan saat submit, jam perangkat berubah, refresh, baterai habis, multi-device, aksesibilitas, dan uji keamanan.
