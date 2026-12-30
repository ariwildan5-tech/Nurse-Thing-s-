# Panduan Build APK — Nurse Thing's

Proyek ini berisi versi terbaru aplikasi web **Nurse Thing's** (`app/src/main/assets/index.html`) yang sudah dibungkus dalam proyek Android WebView siap-compile.

## Cara 1: Otomatis via GitHub Actions (Tanpa Install Android Studio)
1. Buat repository baru di GitHub.
2. Ekstrak file ZIP ini, lalu upload semua isi folder ke repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut ter-upload).
3. Buka tab **Actions** di GitHub → pilih workflow **Build Nurse Thing's APK** → klik **Run workflow** (atau otomatis jalan saat push ke `main`/`master`).
4. Setelah selesai (±2–3 menit), klik hasil build → unduh artifact **NurseThings-APK** → ekstrak → instal file `app-debug.apk` di HP Android.

## Cara 2: Lokal via Android Studio
1. Ekstrak file ZIP ini.
2. Buka **Android Studio** → **Open** → pilih folder hasil ekstrak.
3. Tunggu proses **Gradle Sync** selesai.
4. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File `.apk` tersedia di: `app/build/outputs/apk/debug/app-debug.apk`.

## Cara 3: Converter Online / Tool Cepat
Jika ingin lebih praktis tanpa GitHub atau Android Studio, Anda bisa langsung mengambil file `app/src/main/assets/index.html` lalu memasukkannya ke layanan pembungkus HTML ke APK seperti **WebIntoApp** atau **Website 2 APK Builder**.

## Catatan Penggunaan di Android
- Aplikasi menggunakan izin `INTERNET` agar styling Tailwind & ikon Lucide dimuat dengan tampilan penuh seperti versi web.
- Saat instalasi pertama kali di Android, aktifkan opsi **Izinkan instal dari sumber tidak dikenal (Install unknown apps)** jika diminta.
