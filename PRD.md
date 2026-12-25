# Product Requirements Document (PRD)

## Aplikasi Todo — **CatatDulu**

| Field | Detail |
|---|---|
| Nama Produk | CatatDulu |
| Versi Dokumen | 1.0 |
| Status | Draft |
| Platform | Flutter (Android, iOS; disiapkan untuk Web/Desktop) |
| Arsitektur | MVVM + Riverpod |
| Database Lokal | Drift (SQLite) |
| Mode Data | Offline-first (lokal penuh) |

---

## 1. Latar Belakang & Tujuan

Banyak aplikasi todo terlalu generik dan tidak membedakan konteks pekerjaan, kehidupan pribadi, serta keinginan jangka panjang. CatatDulu membagi tugas ke dalam kategori yang jelas, menampilkan jadwal dan tenggat pada kalender, serta memberi visualisasi konsistensi penyelesaian tugas ala GitHub Contributions.

**Tujuan utama:**

1. Membantu pengguna mencatat tugas dengan cepat, terorganisir berdasarkan kategori.
2. Menyediakan tampilan kalender untuk memantau tugas berdasarkan **tanggal mulai** dan **deadline**.
3. Memotivasi pengguna melalui grafik kontribusi harian atas tugas yang diselesaikan.
4. Menjaga seluruh data tetap lokal, cepat, dan dapat diakses tanpa internet.

**Metrik keberhasilan:**

- Pengguna dapat membuat task baru dalam ≤ 3 langkah.
- Data tersimpan permanen dan konsisten di Drift tanpa kehilangan data.
- Grafik kontribusi akurat sesuai jumlah task selesai per hari.

---

## 2. Target Pengguna & Persona

| Persona | Kebutuhan |
|---|---|
| Pekerja / Mahasiswa | Memisahkan tugas kerja/kuliah (Work) dan kebutuhan pribadi (Personal). |
| Perencana | Menjadwalkan tugas dengan tanggal mulai dan tenggat agar terlihat di kalender. |
| Pengguna dengan target jangka panjang | Menyimpan keinginan/rencana dalam Wishlist dan memantau progres. |
| Pengguna yang suka konsistensi | Melihat riwayat penyelesaian tugas seperti kontribusi GitHub. |

---

## 3. Ruang Lingkup (Scope)

### 3.1 In Scope (MVP)

- Manajemen task: buat, baca, ubah, hapus, tandai selesai.
- Kategori task: **Work**, **Personal**, **Wishlist**, dan tampilan **All**.
- Kalender bulanan dengan penanda task berdasarkan tanggal mulai dan deadline.
- Grafik kontribusi harian bergaya GitHub.
- Navigasi bawah dengan 3 tujuan: **Tasks**, **Calendar**, **Contribution**.
- Penyimpanan lokal menggunakan Drift.
- Tema terang/gelap (mengikuti sistem).

### 3.2 Out of Scope (MVP)

- Sinkronisasi cloud / multi-device.
- Kolaborasi atau sharing task.
- Pengingat push notification (masuk Fase 2).
- Subtask, lampiran, dan tag bebas (masuk Fase 2).
- Autentikasi akun.

---

## 4. Informasi Arsitektur & Teknologi

### 4.1 Stack

| Komponen | Pilihan |
|---|---|
| Framework | Flutter (Dart 3) |
| State Management | Riverpod (`flutter_riverpod` / `riverpod_generator`) |
| Database | Drift (`drift`, `sqlite3_flutter_libs`, `path_provider`, `path`) |
| Code Generation | `build_runner`, `drift_dev`, `riverpod_generator` |
| Tanggal | `intl` |
| Navigasi | `go_router` (disarankan) |

### 4.2 Arsitektur MVVM + Riverpod

Alur: **View → ViewModel (Riverpod Notifier) → Repository → DAO (Drift) → SQLite**

- **Model**: Entity domain dan tabel Drift.
- **View**: Widget Flutter murni, tanpa logika bisnis, `ref.watch` terhadap ViewModel.
- **ViewModel**: `AsyncNotifier` / `Notifier` Riverpod yang menyimpan state UI dan memanggil Repository.
- **Repository**: Abstraksi akses data (`TaskRepository`) agar ViewModel tidak bergantung langsung pada Drift.
- **Service**: Logika turunan (pengelompokan kalender, agregasi kontribusi).

### 4.3 Struktur Folder

```
lib/
├── main.dart
├── app.dart
├── core/
│   ├── router/
│   ├── theme/
│   ├── constants/
│   └── utils/
│       ├── date_utils.dart
│       └── uuid.dart
├── data/
│   ├── local/
│   │   ├── database.dart
│   │   ├── tables/
│   │   │   └── tasks_table.dart
│   │   └── daos/
│   │       └── task_dao.dart
│   └── repositories/
│       └── task_repository_impl.dart
├── domain/
│   ├── entities/
│   │   └── task.dart
│   ├── enums/
│   │   ├── task_category.dart
│   │   └── task_status.dart
│   └── repositories/
│       └── task_repository.dart
└── presentation/
    ├── features/
    │   ├── tasks/
    │   │   ├── views/
    │   │   │   ├── tasks_page.dart
    │   │   │   └── task_form_page.dart
    │   │   ├── viewmodels/
    │   │   │   ├── task_list_viewmodel.dart
    │   │   │   ├── task_form_viewmodel.dart
    │   │   │   └── task_filter_viewmodel.dart
    │   │   └── widgets/
    │   │       ├── task_card.dart
    │   │       ├── category_tab_bar.dart
    │   │       └── task_empty_state.dart
    │   ├── calendar/
    │   │   ├── views/calendar_page.dart
    │   │   ├── viewmodels/calendar_viewmodel.dart
    │   │   └── widgets/calendar_month_view.dart
    │   └── contribution/
    │       ├── views/contribution_page.dart
    │       ├── viewmodels/contribution_viewmodel.dart
    │       └── widgets/contribution_grid.dart
    └── shared/
        ├── widgets/bottom_nav_bar.dart
        └── widgets/confirm_dialog.dart
```

---

## 5. Model Data

### 5.1 Entity `Task`

| Field | Tipe | Nullable | Keterangan |
|---|---|---|---|
| id | `int` (autoIncrement) / UUID | Tidak | Primary key |
| title | `String` | Tidak | Judul task (wajib, max 120) |
| description | `String` | Ya | Deskripsi opsional |
| category | `TaskCategory` | Tidak | `work`, `personal`, `wishlist` |
| status | `TaskStatus` | Tidak | `todo`, `inProgress`, `done` (default `todo`) |
| priority | `TaskPriority` | Tidak | `low`, `medium`, `high` (default `medium`) |
| startAt | `DateTime` | Ya | Tanggal mulai |
| deadlineAt | `DateTime` | Ya | Tenggat akhir |
| completedAt | `DateTime` | Ya | Diisi saat status menjadi `done` |
| createdAt | `DateTime` | Tidak | Waktu dibuat |
| updatedAt | `DateTime` | Tidak | Waktu terakhir diubah |

**Aturan:**

- `deadlineAt` tidak boleh lebih awal dari `startAt`.
- `completedAt` otomatis terisi ketika status diubah ke `done`; di-reset `null` bila dikembalikan ke status lain.
- Kategori `all` **bukan** nilai yang disimpan; hanya filter tampilan.

### 5.2 Enum

```dart
enum TaskCategory { work, personal, wishlist }
enum TaskStatus { todo, inProgress, done }
enum TaskPriority { low, medium, high }
```

### 5.3 Tabel Drift

```dart
class Tasks extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 120)();
  TextColumn get description => text().nullable()();
  TextColumn get category => textEnum<TaskCategory>()();
  TextColumn get status => textEnum<TaskStatus>()();
  TextColumn get priority => textEnum<TaskPriority>()();
  DateTimeColumn get startAt => dateTime().nullable()();
  DateTimeColumn get deadlineAt => dateTime().nullable()();
  DateTimeColumn get completedAt => dateTime().nullable()();
  DateTimeColumn get createdAt => dateTime()();
  DateTimeColumn get updatedAt => dateTime()();
}
```

**Index yang disarankan:** `(category)`, `(status)`, `(startAt)`, `(deadlineAt)`, `(completedAt)`.

---

## 6. Spesifikasi Fitur

### 6.1 Navigasi Bawah (Bottom Navigation)

Tiga tujuan utama, urutan dari kiri ke kanan:

| # | Tujuan | Ikon | Halaman |
|---|---|---|---|
| 1 | **Tasks** | checklist | Daftar task dengan tab kategori |
| 2 | **Calendar** | calendar_month | Kalender bulanan |
| 3 | **Contribution** | grid_on / calendar_view_week | Grafik kontribusi ala GitHub |

**Kebutuhan:**

- Menggunakan `NavigationBar` Material 3.
- State tab terakhir dipertahankan saat berpindah halaman (mis. filter kategori).
- Memilih tab tidak menghapus riwayat scroll.

---

### 6.2 Tab 1 — Tasks

Halaman utama berisi:

1. **App Bar**: judul "Tasks", tombol pencarian (opsional Fase 2), tombol tambah task.
2. **Category Tab** (segmented/tab): `All`, `Work`, `Personal`, `Wishlist`.
   - `All` menampilkan seluruh task aktif dari semua kategori.
   - Tab kategori lain hanya menampilkan task kategori terkait.
   - Filter dilakukan melalui ViewModel dengan query Drift (bukan filter list di UI).
3. **Daftar Task**:
   - Urut default: status belum selesai lebih dulu, lalu `deadlineAt` terdekat, lalu prioritas.
   - Kartu task menampilkan: checkbox selesai, judul, chip kategori, prioritas, tanggal deadline (jika ada), indikator status.
   - Swipe untuk selesai/hapus (dengan konfirmasi hapus).
   - Tap kartu membuka form edit.
   - Task `done` diletakkan di bawah atau pada bagian terpisah.
4. **Empty State** sesuai tab/filter.

**Fungsionalitas Task:**

| Aksi | Deskripsi |
|---|---|
| Tambah Task | Membuka form dengan field judul, deskripsi, kategori, prioritas, tanggal mulai, deadline, status. |
| Edit Task | Form terisi data existing. |
| Hapus Task | Konfirmasi dialog sebelum menghapus. |
| Toggle Selesai | Perubahan status `done`/`todo`; `completedAt` diisi/ dikosongkan. |
| Filter Kategori | `All`, `Work`, `Personal`, `Wishlist`. |

**Validasi Form:**

- Judul wajib, 1–120 karakter.
- Kategori wajib dipilih (default `personal`).
- Deadline ≥ start date.
- Tanggal opsional boleh kosong.

---

### 6.3 Tab 2 — Calendar

Tampilan kalender bulanan (grid 7 hari) dengan navigasi bulan sebelumnya/berikutnya dan aksi "Today".

**Aturan tampilan task di kalender:**

- Task ditandai pada tanggal **start** (`startAt`) dan **deadline** (`deadlineAt`).
- Jika tanggal mulai dan deadline sama, satu penanda digabung.
- Rentang (range) antar start dan deadline disarankan dirender sebagai bar/latar pada grid **untuk Fase 1.1**; di MVP cukup titik/penanda pada kedua tanggal.
- Warna/bentuk penanda membedakan:
  - **Mulai** (mis. titik biru/hijau).
  - **Deadline** (mis. titik merah).
  - **Selesai** (penanda redup).
- Mengetuk tanggal akan menampilkan daftar di bawah kalender:
  - Task yang mulai pada tanggal tersebut.
  - Task yang deadline pada tanggal tersebut.
  - Task yang sedang berlangsung (`startAt <= tanggal <= deadlineAt`) — opsional ditandai.

**ViewModel `CalendarViewModel`:**

- State: `focusedMonth`, `selectedDate`, `Map<DateTime, List<TaskMarker>>`.
- Provider turunan membaca tasks pada rentang bulan dari Drift (`startAt` atau `deadlineAt` berada di rentang bulan).
- Navigasi bulan memicu pemuatan ulang data bulan yang dipilih.

**Acceptance Criteria:**

- Kalender menampilkan semua task dengan start/deadline pada bulan yang aktif.
- Memilih tanggal menampilkan task yang relevan dengan tanggal tersebut.
- Mengubah/menghapus task langsung tercermin di kalender setelah kembali.

---

### 6.4 Tab 3 — Contribution (ala GitHub)

Halaman paling kanan menampilkan **contribution graph** bergaya GitHub.

**Definisi kontribusi:**

- 1 kontribusi = 1 task yang diselesaikan (`status == done`) pada tanggal `completedAt`.
- Jumlah kontribusi harian = jumlah task dengan `completedAt` pada tanggal tersebut (dihitung di timezone lokal pengguna).

**Tampilan:**

- Grid mingguan vertikal/horizontal: **kolom = minggu, baris = hari (Senin–Minggu)**, rentang default **12 bulan terakhir (≈ 53 kolom × 7 baris)**.
- Skala warna 5 level:
  - Level 0: 0 task (abu-abu).
  - Level 1: 1–2 task.
  - Level 2: 3–4 task.
  - Level 3: 5–6 task.
  - Level 4: ≥ 7 task.
- Header menampilkan ringkasan: **total kontribusi tahun ini**, **current streak**, **longest streak**.
- Legenda warna "Less → More".
- Tap/tekan lama sel menampilkan tooltip: tanggal dan jumlah task selesai (serta daftar judul bila memungkinkan).
- Scroll horizontal untuk melihat rentang tanggal.
- Warna mengikuti tema (hijau pada tema terang, hijau cerah pada tema gelap, dengan aksesibilitas kontras).

**ViewModel `ContributionViewModel`:**

- Query agregasi Drift:
  ```sql
  SELECT date(completed_at) AS day, COUNT(*) AS total
  FROM tasks
  WHERE completed_at IS NOT NULL
  GROUP BY day;
  ```
- Hasil dipetakan ke model `ContributionDay(date, count, level)`.
- Perhitungan streak dilakukan di service (`ContributionCalculator`) agar mudah diuji.

**Acceptance Criteria:**

- Menyelesaikan task hari ini menambah 1 pada sel hari ini.
- Mengubah task `done` kembali ke `todo` mengurangi kontribusi hari `completedAt`.
- Sel kosong tetap terlihat pada tanggal tanpa task.
- Grid responsif terhadap orientasi layar.

---

## 7. Kebutuhan Non-Fungsional

| Aspek | Kebutuhan |
|---|---|
| Performa | Query daftar < 100 ms untuk 1.000 task; grafik kontribusi < 200 ms. |
| Offline | Semua fitur berjalan tanpa koneksi internet. |
| Persistensi | Data tetap ada setelah aplikasi ditutup/dibuka kembali. |
| Migrasi | Skema Drift menggunakan `schemaVersion` dan migrasi saat perubahan skema. |
| Tema | Mendukung tema terang dan gelap. |
| Aksesibilitas | Kontras warna memadai; ikon memiliki label semantik. |
| Lokalisasi | Bahasa Indonesia agar; struktur teks siap untuk lokalisasi. |
| Responsif | Beradaptasi dengan berbagai ukuran layar dan orientasi. |

---

## 8. Alur Pengguna Utama

### 8.1 Menambah Task

1. Pengguna di tab **Tasks**.
2. Menekan tombol tambah (+).
3. Mengisi form: judul, kategori, (opsional) deskripsi, start, deadline, prioritas.
4. Menyimpan → task muncul pada tab kategori terkait dan pada kalender/grafik bila relevan.

### 8.2 Menyelesaikan Task

1. Pengguna mencentang/menyelesaikan task.
2. `status = done`, `completedAt = now()`.
3. Task berpindah ke bagian selesai.
4. Tab Contribution menambah 1 level pada sel hari ini.

### 8.3 Melihat Jadwal di Kalender

1. Pengguna membuka tab **Calendar**.
2. Melihat penanda start/deadline pada bulan berjalan.
3. Mengetuk tanggal → daftar task pada tanggal tersebut tampil.
4. Mengetuk task → membuka detail/edit.

### 8.4 Memantau Konsistensi

1. Pengguna membuka tab **Contribution**.
2. Melihat grid kontribusi 12 bulan dan streak.
3. Mengetuk sel untuk melihat jumlah task pada tanggal tersebut.

---

## 9. Rencana Rilis & Milestone

| Fase | Lingkup | Estimasi |
|---|---|---|
| **Fase 0 — Fondasi** | Setup proyek Flutter, struktur folder, tema, konfigurasi Riverpod & Drift, skema tabel | 2–3 hari |
| **Fase 1 — Tasks** | CRUD task, filter kategori, form validasi, bottom navigation | 4–5 hari |
| **Fase 2 — Calendar** | Tampilan bulanan, penanda start/deadline, daftar per tanggal | 3–4 hari |
| **Fase 3 — Contribution** | Agregasi harian, grid heatmap, streak, tooltip | 3–4 hari |
| **Fase 4 — Polish** | Empty state, animasi, dark mode, pengujian, bug fixing | 2–3 hari |
| **Fase 5 — Pasca-MVP** | Notifikasi, subtask, tag, pencarian, pencadangan | Selanjutnya |

---

## 10. Resiko & Mitigasi

| Resiko | Mitigasi |
|---|---|
| Timezone membuat `completedAt` salah hari | Simpan dalam UTC, konversi ke lokal saat agregasi harian; uji lintas timezone. |
| Query kontribusi lambat | Tambah index `completedAt` dan agregasi di level SQL. |
| Data hilang saat migrasi skema | Gunakan migrasi Drift + uji upgrade dari versi sebelumnya. |
| Kalender padat saat banyak task | Tampilkan penanda maksimum (mis. "+N") dan daftar detail saat tanggal dipilih. |
| Regresi state antar tab | Gunakan `GoRouter` + `StatefulShellRoute` atau penyimpanan state terpisah per tab. |

---

## 11. Acceptance Criteria Ringkas (Definition of Done)

- [ ] Aplikasi memiliki bottom navigation dengan 3 tab: Tasks, Calendar, Contribution.
- [ ] Tasks memiliki tab filter `All`, `Work`, `Personal`, `Wishlist`.
- [ ] CRUD task berfungsi dan tersimpan di Drift.
- [ ] Form memvalidasi judul dan urutan tanggal start/deadline.
- [ ] Kalender menampilkan penanda start dan deadline per task.
- [ ] Mengetuk tanggal menampilkan daftar task terkait.
- [ ] Halaman Contribution menampilkan grid 12 bulan dengan 5 level warna.
- [ ] Menyelesaikan task memperbarui kontribusi hari tersebut secara real-time.
- [ ] Streak (current & longest) dan total kontribusi tahunan dihitung benar.
- [ ] Data tetap ada setelah restart aplikasi.
- [ ] Tidak ada error/lint pada `flutter analyze` dan tes unit/skema lulus.
