# Radio Kita

Project Kotlin Native hasil generate Katia App Builder.

- Package: `com.katia.radiokita`
- Versi: 1.0 (versionCode 1)
- Output: APK debug

## Permission Android

- `android.permission.INTERNET`
- `android.permission.WAKE_LOCK`
- `android.permission.POST_NOTIFICATIONS`
- `android.permission.FOREGROUND_SERVICE`

Permission di atas sudah tertulis di AndroidManifest.xml. Permission berbahaya
(kamera, lokasi, kontak, SMS, dll) tetap harus disetujui pengguna saat aplikasi
berjalan, dan Play Store dapat meminta justifikasi untuk permission sensitif.

## Build lokal

```bash
# Butuh JDK 17 + Android SDK. Buat wrapper sekali:
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
```

## Build lewat GitHub Actions

Cara tercepat: buka Katia App Builder, hubungkan akun GitHub sekali, lalu klik
**Build & Download APK** — website membuat repository build,
mengupload project ini, menjalankan GitHub Actions, dan mengunduh hasilnya
otomatis dari GitHub Release. Workflow memakai cache dependensi
(Cache Gradle (~/.gradle/caches + ~/.gradle/wrapper, kunci dari file Gradle)) supaya build berikutnya lebih cepat.

Cara manual: push folder ini ke repository GitHub, buka tab **Actions**, lalu
jalankan workflow "Build APK (kotlin)" lewat tombol
**Run workflow** (push saja tidak menjalankan build). Hasil APK
tersedia sebagai artifact dan juga diterbitkan ke GitHub Release repo itu.


## Signing release

Mode signing: **none** (tanpa keystore khusus).

Build debug memakai debug key dan bisa langsung diinstall untuk pengujian.
Untuk rilis Play Store, buat keystore sendiri dan isi secrets GitHub
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
(Settings > Secrets and variables > Actions), atau generate ulang project
ini dengan mode signing generate/upload di Katia App Builder. Tanpa
keystore, build release berstatus unsigned/debug-signed dan tidak bisa
diupload ke Play Console.
