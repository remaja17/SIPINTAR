# Jalur APK Android

Versi saat ini adalah PWA dan bisa dipasang dari browser Android melalui menu **Install app / Tambahkan ke layar utama**. Untuk file APK native:

1. Buat proyek Android Studio Kotlin baru (min SDK 26).
2. Pilihan paling sederhana adalah Trusted Web Activity (TWA) menggunakan Bubblewrap, setelah domain Pages aktif dan diverifikasi Digital Asset Links.
3. Untuk kiosk mode, gunakan native Android Activity dengan `startLockTask()` dan provisioning perangkat sebagai Device Owner / dedicated device. Jangan mengandalkan `startLockTask()` biasa tanpa provisioning: hasilnya bisa hanya screen pinning dan pengguna masih dapat keluar.
4. Untuk APK yang memuat website, gunakan Capacitor atau TWA. TWA perlu `/.well-known/assetlinks.json` berisi fingerprint sertifikat signing APK.

## Perintah TWA (setelah domain siap)
```bash
npm install -g @bubblewrap/cli
bubblewrap init --manifest=https://NAMA.pages.dev/manifest.json
bubblewrap build
```

Build APK/AAB memerlukan Android SDK, Java, signing key, dan konfigurasi domain. File APK belum disertakan dalam starter ini karena proses signing harus dilakukan dengan kredensial milik pemilik aplikasi.
