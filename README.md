# RapiFy

Aplikasi pemutar musik open source berbasis Flutter. Streaming musik, kelola playlist, dan dengarkan offline, semuanya dalam satu aplikasi yang ringan.

RapiFy adalah fork dari [Musify](https://github.com/gokadzev/Musify) karya Valeri Gokadze, dengan nama, branding, dan jalur dukungan sendiri.

## DISCLAIMER
ini cuma recode Dari Musify

## Fitur

- Streaming musik dari YouTube Music, tanpa akun
- Pencarian lagu, album, playlist, dan artis
- Playlist buatan sendiri, lagu favorit, dan impor playlist Spotify lewat CSV
- Mode offline dan pemutaran file lokal
- Lirik, equalizer, dan dukungan SponsorBlock
- Sinkronisasi lokal antar perangkat di jaringan Wi-Fi yang sama
- Ringkasan mendengarkan (Time Machine dan Wrapped)
- Stasiun radio
- Android Auto
- Tersedia untuk Android, Windows, dan Linux

## Instalasi

Unduh versi terbaru dari halaman **Releases** di repositori ini.

| Platform | File |
| --- | --- |
| Android | `.apk` |
| Windows | `.zip` (ekstrak, lalu jalankan `.exe`) |
| Linux | `.tar.gz` (jalankan `install-linux-desktop.sh` untuk menambahkan ke menu aplikasi) |

## Build dari source

Butuh [Flutter SDK](https://docs.flutter.dev/get-started/install) yang sesuai dengan versi di `pubspec.yaml`.

```bash
flutter pub get
flutter gen-l10n
flutter run
```

Build rilis:

```bash
# Android
flutter build apk --release --split-per-abi

# Windows
flutter build windows --release

# Linux
flutter build linux --release
```

Build Android rilis perlu keystore sendiri untuk menandatangani APK.

## Lapor bug

Ada yang error? Buka **Pengaturan → Lainnya → Laporkan bug** di dalam aplikasi. Tombol itu membuka WhatsApp ke developer dengan versi aplikasi dan sistem operasi yang sudah terisi. Tinggal tulis bug yang terjadi, dan lampirkan log lewat menu **Salin catatan** kalau ada.

## Dukung pengembangan

Kalau RapiFy berguna buatmu, kamu bisa mendukung lewat donasi DANA ke **083854944887**. Buka **Pengaturan → Menjadi sponsor** untuk menyalin nomornya.

## Terjemahan

File bahasa ada di `lib/localization/` (format `.arb`). Pull request untuk terjemahan baru atau perbaikan sangat diterima.

## Lisensi dan atribusi

RapiFy dirilis di bawah **GNU General Public License v3.0**, sama seperti proyek aslinya. Hak cipta kode asli © 2026 Valeri Gokadze. Lihat file `LICENSE` untuk teks lengkapnya.

Aplikasi ini mengambil konten dari layanan pihak ketiga dan tidak berafiliasi dengan, atau didukung oleh, YouTube, Google, atau Spotify. Gunakan sesuai ketentuan layanan masing-masing.
