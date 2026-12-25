# AGENTS.md — Aturan Proyek CatatDulu

## Perintah "Push in dong"

Jika user menulis **"Push in dong"**, artinya: commit semua perubahan yang ada, lalu push semuanya sekaligus tanpa perlu bertanya lagi — **kecuali** ada konflik, secret, atau hal ambigu (dalam kasus itu berhenti dan laporkan ke user).

## Aturan Commit

1. **Stage selektif per layer/fitur** dengan path eksplisit. Jangan gunakan `git add .` atau `git add -A`. Alur: `git add <grup-file>` → `git status` → `git commit`. Buat **atomic commit** satu per satu.
2. Format commit **wajib multi-line dan detail**:

   ```
   [TAG] : Ringkasan perubahan

   - [TAG] : Detail perubahan: file/layer, perilaku yang berubah, dan dampaknya
   - [TAG] : Detail perubahan lainnya
   ```

3. Gunakan tag sesuai jenis perubahan:
   `[CREATE]`, `[ADD]`, `[UPDATE]`, `[FIX]`, `[DELETE]`, `[REMOVE]`, `[REFACTOR]`, `[MOVE]`/`[RENAME]`, `[STYLE]`, `[PERF]`, `[SECURITY]`, `[TEST]`, `[DOCS]`, `[CONFIG]`, `[CHORE]`/`[BUILD]`, `[INIT]`, `[REVERT]`.
   Setiap commit wajib punya deskripsi mendetail tentang apa yang dibuat/diubah — bukan kata umum seperti "update files" atau "fix bug".
4. Pastikan **tidak ada** secret, database lokal, binary, log, atau artifact runtime yang ikut ter-commit.
5. Setelah semua commit selesai dan working tree bersih, **push sekali** untuk semua commit:
   - `git push`
   - Jika belum ada upstream: `git push -u origin <branch>`
   - **Jangan pernah force push.**
6. Laporkan:
   - Daftar commit yang dibuat (hash + pesan)
   - Branch dan remote tujuan
   - Hasil push

## Konvensi Proyek

- Stack: Flutter, arsitektur MVVM, Riverpod, database Drift.
- Dokumen kebutuhan: `PRD.md`.
- Dokumentasi proyek: `README.md`.
- Jangan meng-commit file sensitif atau artifact build/runtime (lihat `.gitignore`).
