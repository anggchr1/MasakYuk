# MasakYuk — Aplikasi Resep Masak Nusantara

Aplikasi mobile Flutter untuk mencari, menyimpan, dan memasak resep khas Nusantara, dilengkapi mode memasak dengan timer, notifikasi komentar/rating, ensiklopedia bahan, dan detail pembuat resep. Dikerjakan bersama dengan backend web Laravel (`masakyuk_web`).

## 🔗 Link Terkait

- **Aplikasi (Flutter):** https://github.com/anggchr1/MasakYuk
- **Backend Web (Laravel):** https://github.com/anggapraseetio/MasakYuk
- **Unduhan APK:** lihat [Releases](https://github.com/anggchr1/MasakYuk/releases) (unduh file `.apk` lalu pasang di Android)
- **Versi Web:** tersedia sebagai backend API Laravel; lihat repo web di atas untuk dokumentasi dan deployment

> Catatan: versi web belum memiliki URL publik tetap di sini. Cek repo web atau Releases Flutter untuk tautan web terbaru.

---

## 📱 Apa itu MasakYuk?

MasakYuk adalah aplikasi resep masak rumah tangga dengan nuansa Nusantara. Pengguna dapat menjelajahi resep, melihat bahan & langkah memasak, menyimpan resep favorit, memberi komentar dan rating, serta menggunakan mode memasak dengan foto proses per langkah dan timer nyata.

### Fitur utama

- **Tambah Resep** —Judul, deskripsi, porsi, waktu, kategori/tag (termasuk "Tag Baru"), bahan (nama + jumlah + satuan + grup), langkah (instruksi + durasi menit/detik + foto proses maks 3), dan gambar sampul (default jika tidak diunggah).
- **Detail Resep** — Sampul, kategori, profil pembuat (nama + foto), bar waktu/rating, bahan dengan checklist, langkah, dan tips.
- **Mode Memasak** — Foto proses per langkah (bukan hanya sampul), timer durasi langkah, navigasi tahap, dan tips memasak.
- **Notifikasi** — Komentar baru dan rating pada resepmu, badge jumlah belum dibaca di ikon lonceng (Favorit & Profil), polling otomatis tiap 45 detik saat login.
- **Ensiklopedia Kuliner** — Bahan, resep, dan tempat makan dengan pagination bertahap (24 entri pertama, lalu "Lihat lagi") agar ringan saat dimuat.
- **Profil** — Nama, foto avatar, riwayat resep yang disimpan, bantuan/FAQ, dan tombol keluar.

---

## 🚀 Cara Unduh & Pasang APK

1. Buka halaman [Releases](https://github.com/anggchr1/MasakYuk/releases).
2. Unduh berkas `.apk` terbaru (contoh: `masakyuk.apk`).
3. Pindahkan ke handphone Android.
4. Buka berkas dan pasang (aktifkan "Instal dari sumber tidak dikenal" jika diminta).
5. Buka aplikasi dan mulai jelajahi resep.

Aplikasi bisa digunakan sebagai **tamu** tanpa login, tapi fitur simpan, komentar, rating, dan notifikasi memerlukan akun (login Google / OTP).

---

## 🛠️ Teknologi

| Bagian | Teknologi |
|--------|-----------|
| Mobile | Flutter (Dart) |
| Backend / Web | Laravel (PHP), MySQL |
| Notifikasi push | Firebase Cloud Messaging (FCM) |
| Gambar | Cloudinary |
| Autentikasi | Laravel Sanctum + Google Sign-In |
| Simpan data lokal | `shared_preferences` |

---

## 🧱 Struktur Repo (Flutter)

```
lib/
  core/             # tema, widget, API client, push service, sapaan
  data/             # repository & sumber data API
  models/           # resep, bahan, langkah, notifikasi, komentar, ensiklopedia
  features/
    add_recipe/     # form Tambah Resep
    cooking/        # mode memasak
    detail/         # detail resep
    encyclopedia/   # ensiklopedia kuliner
    favorites/      # favorit + ikon notifikasi
    home/           # beranda + sapaan
    notifications/  # inbox notifikasi
    places/         # detail tempat makan
    profile/        # profil + pengaturan
    search/         # hasil pencarian
  test/             # tes widget & unit
```

---

## 💻 Menjalankan Secara Lokal (Developer)

```bash
# Kloning repo
git clone https://github.com/anggchr1/MasakYuk.git
cd MasakYuk

# Install dependensi
flutter pub get

# Jalankan analyser & tes
flutter analyze
flutter test

# Jalankan aplikasi
flutter run
```

Pastikan Flutter SDK sudah terinstal dan sebuah emulator/handphone terhubung (`flutter devices`).

Backend Laravel perlu dijalankan terpisah (lihat repo `masakyuk_web`) dan `APIClient` di Flutter disesuaikan ke URL backend.

---

## 🧪 Pengujian

- `flutter analyze` — bebas peringatan lint.
- `flutter test` — semua tes widget & unit lulus.
- Web: `php artisan test` (Laravel) — tes API resep & notifikasi lulus.

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan kuliah/proyek. Silakan dikembangkan kembali.

---

Dibuat dengan ☕ dan ❤️ untuk pecahan masak Nusantara.
