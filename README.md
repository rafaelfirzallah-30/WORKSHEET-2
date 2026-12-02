# Proyek Pemrograman Mobile

## Deskripsi
Aplikasi latihan untuk praktikum Pemrograman Mobile menggunakan Flutter (`aplikasi_pertama`).

## Pengembang
Nama panggilan / akun GitHub: Evan Jagadish Satriana (`rafaelfirzallah-30`)

## Status
Proyek awal perkuliahan (pengembangan dokumentasi pada branch `docs/panduan-proyek`).

## Tujuan
Menyediakan aplikasi Flutter dasar sebagai proyek latihan perkuliahan Pemrograman Mobile untuk mempelajari struktur proyek Flutter, alur version control menggunakan Git dan GitHub, serta pengembangan fitur bertahap melalui branch dan pull request.

## Rencana Fitur
1. **Penghitung Interaktif (Counter)**: Menampilkan jumlah ketukan tombol pada antarmuka utama sebagai dasar pengelolaan state sederhana.
2. **Pencatatan Aktivitas Harian**: Menyimpan daftar catatan singkat aktivitas atau pengeluaran harian pengguna.
3. **Ringkasan & Filter Data**: Menampilkan ringkasan catatan serta menyaring daftar berdasarkan kategori.

## Cara Menjalankan
Pastikan terminal berada di dalam folder akar proyek `aplikasi_pertama` (folder yang berisi `pubspec.yaml` dan `lib/`), bukan di folder induknya:

```bash
cd aplikasi_pertama
flutter pub get
flutter run -d chrome
```

Untuk memeriksa kode dan menjalankan pengujian unit/widget:

```bash
flutter analyze
flutter test
```

**Catatan kondisi lingkungan**:
- `flutter pub get`, `flutter analyze`, dan `flutter test` sudah diuji dan berjalan tanpa error.
- Di lingkungan komputer saat ini, perangkat target **Chrome (web)** tersedia untuk menjalankan aplikasi (`flutter run -d chrome`), sedangkan **Android SDK** dan **Visual Studio (Desktop C++)** belum terpasang sehingga perintah `flutter run` pada target Android/Windows membutuhkan instalasi SDK terkait terlebih dahulu.
