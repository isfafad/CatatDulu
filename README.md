# CatatDulu

Aplikasi todo offline-first berbasis Flutter yang membagi tugas ke dalam **Work**, **Personal**, dan **Wishlist**, dilengkapi kalender jadwal serta grafik kontribusi harian ala GitHub.

> Dokumen kebutuhan lengkap tersedia di [PRD.md](PRD.md).

---

## Fitur

- **Tasks** — CRUD task dengan tab kategori `All`, `Work`, `Personal`, `Wishlist`, status, prioritas, tanggal mulai, dan deadline.
- **Calendar** — tampilan kalender bulanan dengan penanda task pada tanggal mulai dan deadline; ketuk tanggal untuk melihat daftar task.
- **Contribution** — heatmap kontribusi 12 bulan bergaya GitHub berdasarkan task yang selesai tiap hari, beserta total dan streak.
- **Offline-first** — seluruh data tersimpan lokal menggunakan Drift (SQLite).
- **Tema** — terang dan gelap mengikuti sistem.

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Framework | Flutter (Dart 3) |
| Arsitektur | MVVM |
| State Management | Riverpod |
| Database | Drift (SQLite) |
| Navigasi | go_router |
| Code Generation | build_runner, drift_dev, riverpod_generator |

## Struktur Proyek

```
lib/
├── main.dart
├── app.dart
├── core/               # router, theme, constants, utils
├── data/
│   ├── local/          # database Drift, tabel, DAO
│   └── repositories/   # implementasi repository
├── domain/
│   ├── entities/       # model domain
│   ├── enums/          # TaskCategory, TaskStatus, TaskPriority
│   └── repositories/   # kontrak repository
└── presentation/
    ├── features/
    │   ├── tasks/      # views, viewmodels, widgets
    │   ├── calendar/
    │   └── contribution/
    └── shared/         # widget bersama, bottom navigation
```

Alur data: **View → ViewModel (Riverpod) → Repository → DAO (Drift) → SQLite**.

## Skema Data Utama

| Field | Tipe | Keterangan |
|---|---|---|
| id | int | Primary key |
| title | String | Wajib, maks 120 karakter |
| description | String? | Opsional |
| category | TaskCategory | `work`, `personal`, `wishlist` |
| status | TaskStatus | `todo`, `inProgress`, `done` |
| priority | TaskPriority | `low`, `medium`, `high` |
| startAt | DateTime? | Tanggal mulai |
| deadlineAt | DateTime? | Tenggat (harus ≥ startAt) |
| completedAt | DateTime? | Terisi otomatis saat selesai |
| createdAt / updatedAt | DateTime | Audit waktu |

## Memulai

### Prasyarat

- Flutter SDK (Dart 3)
- Android Studio / Xcode / Visual Studio (sesuai target platform)

### Instalasi

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

### Perintah Berguna

```bash
flutter analyze
flutter test
dart run build_runner watch --delete-conflicting-outputs
```

## Roadmap

| Fase | Lingkup | Status |
|---|---|---|
| 0 | Fondasi proyek, tema, Riverpod, Drift | ☐ |
| 1 | CRUD Tasks + filter kategori + bottom navigation | ☐ |
| 2 | Calendar dengan penanda start & deadline | ☐ |
| 3 | Contribution heatmap + streak | ☐ |
| 4 | Polish, dark mode, pengujian | ☐ |
| 5 | Notifikasi, subtask, tag, pencarian, backup | ☐ |

## Kontribusi

1. Buat branch fitur dari `main`.
2. Ikuti struktur MVVM dan konvensi kode yang berlaku.
3. Pastikan `flutter analyze` dan `flutter test` lolos sebelum membuat pull request.

## Lisensi

Belum ditentukan.
