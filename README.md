# Flutter CRUD SQLite (Android)

Aplikasi CRUD (Create, Read, Update, Delete) sederhana menggunakan Flutter dan
database lokal SQLite (sqflite). Aplikasi ini berjalan secara offline dan
ditujukan untuk platform Android (real device atau emulator).

---

## Fitur Aplikasi

- Create: Menambahkan data user
- Read: Menampilkan daftar user dari SQLite
- Delete: Menghapus data user
- Database lokal (offline)
- UI sederhana dan mudah dipahami

---

## Teknologi yang Digunakan

- Flutter (Stable)
- Dart
- SQLite (sqflite)
- Android SDK

---

## Struktur Folder

lib/ <br>
├── main.dart <br>
├── models/ <br>
│   └── user.dart <br>
├── database/ <br>
│   └── db_helper.dart <br>
└── pages/ <br>
    └── user_page.dart <br>

---

## Dependencies

Tambahkan dependencies berikut pada file pubspec.yaml:

dependencies:
  flutter:
    sdk: flutter
  sqflite: ^2.3.3
  path: ^1.9.0

Jalankan perintah:
flutter pub get

---

## Cara Menjalankan Aplikasi (Android HP)

### 1. Aktifkan Developer Mode di HP
- Buka Settings → About phone
- Tekan Build Number sebanyak 7 kali
- Aktifkan USB Debugging

### 2. Hubungkan HP ke Laptop
- Gunakan kabel USB data
- Pilih "Allow USB debugging" pada HP

### 3. Pastikan Device Terdeteksi
```
flutter devices
```

Contoh output:
V2029 • android-arm64 • Android 13

### 4. Jalankan Aplikasi
```
  flutter run -d android
```
Aplikasi akan terinstall dan terbuka otomatis di HP.

---

## Database

Nama database: user.db  
Nama tabel: users  

Struktur tabel:
- id (INTEGER, Primary Key, Autoincrement)
- name (TEXT)
- email (TEXT)

---

## Catatan Penting

- SQLite tidak mendukung Flutter Web
- Gunakan Android Emulator atau Android HP
- Jangan menggunakan sqfliteFfiInit() di Android
- Gunakan Hot Restart jika data tidak langsung muncul

---

## Pengembangan Lanjutan

- Update (Edit data)
- Validasi input
- State management (Provider / Riverpod)
- UI Material 3
- Build APK Release

---

## Author

Nama: Veros Ariferdinand {Vosha}
Project: Flutter CRUD SQLite  
Platform: Android
