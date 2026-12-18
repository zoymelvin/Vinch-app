# database.md — Skema Database SQLite Lokal (`vinch.db`)

Database menggunakan **SQLite** lewat crate `rusqlite` (fitur `bundled`). Lokasi file mengikuti `AppPaths::db_path()` (`~/.local/share/vinch/vinch.db` di Linux, `%LOCALAPPDATA%\vinch\vinch.db` di Windows).

---

## 1. Pengaturan Koneksi & Migrasi
Setiap kali `Database::open()` dipanggil, jalankan pragma berikut:
```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA synchronous = NORMAL;
```
Gunakan `schema_migrations` untuk mengelola versi skema secara aman saat aplikasi diperbarui.

---

## 2. Tabel & Skema DDL

### `schema_migrations`
Melacak versi migrasi yang sudah diterapkan.
```sql
CREATE TABLE IF NOT EXISTS schema_migrations (
    version     INTEGER PRIMARY KEY,
    applied_at  TEXT NOT NULL DEFAULT (datetime('now'))
);
```

### `app_settings`
Menyimpan pengaturan aplikasi dalam format key-value JSON.
```sql
CREATE TABLE IF NOT EXISTS app_settings (
    key         TEXT PRIMARY KEY,
    value_json  TEXT NOT NULL,
    updated_at  TEXT NOT NULL DEFAULT (datetime('now'))
);
```
**Key default:**
- `theme`: `"dark"` *(default awal)*
- `max_threads`: `0` *(`0` = otomatis mengikuti jumlah core CPU)*
- `default_output_mode`: `"subfolder"` *(`"same_dir"` | `"subfolder"` | `"custom"`)*
- `default_output_dir`: `""`
- `default_subfolder_name`: `"vinch_out"`
- `overwrite_policy`: `"rename"` *(`"rename"` | `"skip"` | `"overwrite"`)*
- `auto_clean_temp`: `true`
- `ai_provider`: `"cpu"` *(`"cpu"` | `"cuda"` | `"directml"`)*
- `ai_default_model`: `"u2netp"`

---

### `presets`
Menyimpan profil kompresi, konversi, atau *chain action* favorit (bawaan maupun buatan pengguna).
```sql
CREATE TABLE IF NOT EXISTS presets (
    id              TEXT PRIMARY KEY,      -- UUID v4 atau slug builtin
    name            TEXT NOT NULL,
    category        TEXT NOT NULL,         -- 'compress' | 'convert' | 'pdf' | 'photo_bg' | 'data' | 'archive' | 'chain'
    description     TEXT NOT NULL DEFAULT '',
    is_builtin      INTEGER NOT NULL DEFAULT 0 CHECK (is_builtin IN (0, 1)),
    config_json     TEXT NOT NULL,         -- Serialisasi struct opsi sesuai category
    usage_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at      TEXT NOT NULL DEFAULT (datetime('now'))
);

CREATE INDEX IF NOT EXISTS idx_presets_category ON presets(category);
```
**Contoh Preset Bawaan (`is_builtin = 1`):**
- `Pas Foto 3x4 Latar Merah <= 200 KB` (`category = 'chain'`)
- `Pas Foto 3x4 Latar Biru <= 200 KB` (`category = 'chain'`)
- `Dokumen Upload <= 500 KB` (`category = 'pdf'`)
- `Web Ringan (WebP 80%)` (`category = 'convert'`)

---

### `job_history`
Mencatat setiap pekerjaan yang dijalankan untuk tab **Queue / History** dan statistik total ruang yang dihemat.
```sql
CREATE TABLE IF NOT EXISTS job_history (
    id              TEXT PRIMARY KEY,      -- UUID v4
    batch_id        TEXT,                  -- Mengelompokkan satu aksi batch drag-and-drop
    category        TEXT NOT NULL,         -- 'compress' | 'convert' | 'pdf' | 'photo_bg' | 'data' | 'archive' | 'ocr' | 'checksum'
    operation       TEXT NOT NULL,         -- Contoh: 'image_target_kb', 'pdf_compress', 'bg_remove', 'data_convert'
    input_path      TEXT NOT NULL,
    output_path     TEXT,
    input_format    TEXT NOT NULL,
    output_format   TEXT,
    input_bytes     INTEGER NOT NULL DEFAULT 0,
    output_bytes    INTEGER,
    saved_bytes     INTEGER,               -- input_bytes - output_bytes (bisa negatif jika convert ke lossless)
    target_bytes    INTEGER,               -- Null jika tidak memakai mode target KB/MB
    status          TEXT NOT NULL CHECK (status IN ('queued', 'running', 'completed', 'failed', 'cancelled')),
    error_message   TEXT,
    options_json    TEXT NOT NULL DEFAULT '{}',
    engine_used     TEXT NOT NULL DEFAULT 'pure_rust', -- 'pure_rust' | 'ort' | 'qpdf' | 'ghostscript' | 'libreoffice' | 'pandoc' | 'tesseract' | 'poppler' | '7z'
    duration_ms     INTEGER,
    created_at      TEXT NOT NULL DEFAULT (datetime('now')),
    finished_at     TEXT
);

CREATE INDEX IF NOT EXISTS idx_job_history_status ON job_history(status);
CREATE INDEX IF NOT EXISTS idx_job_history_batch ON job_history(batch_id);
CREATE INDEX IF NOT EXISTS idx_job_history_created ON job_history(created_at DESC);
```

---

### `external_tools`
Menyimpan cache hasil deteksi engine eksternal offline (dapat dioverride manual oleh pengguna di Settings).
```sql
CREATE TABLE IF NOT EXISTS external_tools (
    tool_id          TEXT PRIMARY KEY,     -- 'libreoffice' | 'ghostscript' | 'qpdf' | 'poppler' | 'pandoc' | 'typst' | 'tesseract' | '7z' | 'pdf2docx'
    display_name     TEXT NOT NULL,
    detected_path    TEXT,
    custom_path      TEXT,                 -- Diisi jika user menunjuk path manual
    version          TEXT,
    is_available     INTEGER NOT NULL DEFAULT 0 CHECK (is_available IN (0, 1)),
    last_checked_at  TEXT NOT NULL DEFAULT (datetime('now'))
);
```

---

### `ai_models`
Melacak file model `.onnx` lokal untuk fitur hapus background (file biner tetap disimpan di disk, bukan di SQLite).
```sql
CREATE TABLE IF NOT EXISTS ai_models (
    model_id        TEXT PRIMARY KEY,      -- 'u2netp' | 'u2net' | 'isnet' | 'birefnet'
    display_name    TEXT NOT NULL,
    file_path       TEXT NOT NULL,
    file_bytes      INTEGER NOT NULL,
    license         TEXT NOT NULL,         -- 'Apache-2.0' | 'MIT'
    sha256          TEXT,
    is_default      INTEGER NOT NULL DEFAULT 0 CHECK (is_default IN (0, 1)),
    installed_at    TEXT NOT NULL DEFAULT (datetime('now'))
);
```

---

## 3. Query Statistik Utama
Total ruang yang dihemat & total file selesai:
```sql
SELECT
    COUNT(*) AS total_jobs,
    COALESCE(SUM(input_bytes), 0) AS total_input_bytes,
    COALESCE(SUM(output_bytes), 0) AS total_output_bytes,
    COALESCE(SUM(CASE WHEN saved_bytes > 0 THEN saved_bytes ELSE 0 END), 0) AS total_saved_bytes
FROM job_history
WHERE status = 'completed';
```