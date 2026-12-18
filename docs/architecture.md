# architecture.md — Arsitektur & Struktur Folder Vinch

## 1. Gambaran Besar
Vinch menggunakan arsitektur **Cargo Workspace** yang memisahkan *business logic* (`vinch-core`) dari antarmuka pengguna (`vinch-gui`). Tidak ada server HTTP/REST—komunikasi berlangsung murni *in-process* melalui pemanggilan fungsi Rust, `tokio` channel, dan subscription Iced.

```text
┌────────────────────────────────────────────────────────────────┐
│                        vinch-gui (Iced)                        │
│  views/ (Compress, Convert, PDF, PhotoBG, Queue, Settings)     │
│  state/  ──► JobRequest ──► worker.rs (tokio / rayon pool)     │
│  ▲                                │                            │
│  └────── JobEvent (Progress / Done / Failed) ◄────┘            │
└───────────────────────────────┬────────────────────────────────┘
                                │ Memanggil API internal (api.md)
┌───────────────────────────────▼────────────────────────────────┐
│                  vinch-core (Pure Rust Logic)                  │
│  image/   bg_remove/   pdf/   data/   archive/   convert/      │
│  tools.rs (deteksi PATH/tools/)     db/ (SQLite via rusqlite)  │
└───────────────┬───────────────────────────────┬────────────────┘
                │                               │
                ▼                               ▼
   Local Filesystem / OS Dirs        External Offline Engines
   (~/.config/vinch, %APPDATA%)      (soffice, gs, qpdf, pandoc,
   vinch.db, models/*.onnx            pdftoppm, tesseract, 7z)
```

---

## 2. Peta Struktur Folder

```text
vinch/
├── Cargo.toml                  # Workspace root (members, workspace.package, shared deps)
├── Cargo.lock                  # Versi dependency terkunci
├── agent.md                    # Buku panduan utama AI Agent (OMP)
├── prd.md                      # Spesifikasi produk & batasan
├── tech_stack.md               # Daftar crate & engine yang diizinkan
├── architecture.md             # File ini
├── database.md                 # Skema SQLite lokal
├── api.md                      # Kontrak fungsi & event internal
├── design.md                   # Token desain UI dark mode
├── assets/
│   ├── fonts/                  # Font Inter (Regular, Medium, SemiBold, Bold)
│   └── icons/                  # Ikon aplikasi & ikon SVG monokrom minimalis
└── crates/
    ├── vinch-core/
    │   ├── Cargo.toml
    │   └── src/
    │       ├── lib.rs          # Re-export publik API vinch-core
    │       ├── error.rs        # Tipe VinchError (thiserror)
    │       ├── models.rs       # Struct JobRequest, JobResult, FileInfo, Preset
    │       ├── paths.rs        # Abstraksi folder OS via `directories`
    │       ├── tools.rs        # Deteksi engine eksternal (PATH & folder tools/)
    │       ├── db/
    │       │   ├── mod.rs      # Koneksi SQLite & migrasi skema otomatis
    │       │   ├── jobs.rs     # CRUD job_history
    │       │   ├── presets.rs  # CRUD presets
    │       │   ├── settings.rs # Key-value app_settings
    │       │   └── tools.rs    # Cache status engine eksternal
    │       ├── image/
    │       │   ├── mod.rs      # Convert JPG/PNG/WebP/AVIF/BMP/TIFF/SVG/ICO
    │       │   ├── compress.rs # Binary search target KB + fallback resize
    │       │   ├── edit.rs     # Crop, resize, rotate, flip, watermark
    │       │   └── meta.rs     # Baca & hapus EXIF/GPS
    │       ├── bg_remove/      # (Feature flag: bg-remove)
    │       │   ├── mod.rs      # Sesi ONNX Runtime (ort) & mask inference
    │       │   └── compose.rs  # Ganti warna latar & refine edge (feather/shrink)
    │       ├── pdf/
    │       │   ├── mod.rs      # Merge, split, rotate, delete, watermark, sign
    │       │   ├── compress.rs # Kompres PDF 3 lapis (qpdf -> gs DPI -> rasterize)
    │       │   └── ocr.rs      # Wrapper Tesseract searchable PDF
    │       ├── data/
    │       │   ├── mod.rs      # Deteksi & router format tabel/konfigurasi
    │       │   └── convert.rs  # XLSX/CSV/TSV/JSON/YAML/TOML/XML/MD/SQL
    │       ├── archive/
    │       │   └── mod.rs      # ZIP, TAR.*, 7Z, & ekstrak/repack RAR
    │       ├── convert/
    │       │   ├── mod.rs      # Router konversi lintas kategori
    │       │   ├── office.rs   # Wrapper LibreOffice headless
    │       │   └── markup.rs   # MD/HTML/EPUB/TYP (Pandoc & pulldown-cmark)
    │       └── util/
    │           ├── inspect.rs  # Inspektor detail file
    │           └── checksum.rs # MD5, SHA-256, BLAKE3
    │
    └── vinch-gui/
        ├── Cargo.toml
        └── src/
            ├── main.rs         # Entry point Iced + windows_subsystem gate
            ├── app.rs          # State utama, update(), view(), subscription()
            ├── message.rs      # Enum Message global
            ├── theme.rs        # Implementasi token warna & style dari design.md
            ├── worker.rs       # Background runner (tokio + channel JobEvent)
            ├── components/     # Komponen UI pakai ulang (dropzone, sidebar, card, badge)
            └── views/
                ├── mod.rs
                ├── compress.rs # Tab Compress & Target Ukuran
                ├── convert.rs  # Tab Convert Universal
                ├── pdf.rs      # Tab PDF Suite
                ├── photo_bg.rs # Tab Studio Foto & Hapus Background
                ├── queue.rs    # Tab Antrean & Riwayat Batch
                └── settings.rs # Tab Pengaturan & Status Engine
```

---

## 3. Aturan Penempatan File Baru
- **Algoritma / parsing / I/O file / wrapper CLI:** Selalu taruh di `crates/vinch-core/src/<modul>/`.
- **Query SQLite:** Selalu taruh di `crates/vinch-core/src/db/`.
- **Widget yang dipakai di ≥ 2 halaman:** Taruh di `crates/vinch-gui/src/components/`.
- **Halaman tab utama:** Satu file per tab di `crates/vinch-gui/src/views/`.
- **Unit test:** Taruh di modul `#[cfg(test)] mod tests` atau di `crates/vinch-core/tests/`.

---

## 4. Alur Eksekusi Job (Anti-Freeze)
1. Pengguna menjatuhkan file (*drag-and-drop*) atau memilih lewat dialog `rfd` di `vinch-gui`.
2. UI menyusun struct `JobRequest` (tipe operasi, daftar path input, folder output, opsi JSON).
3. `worker.rs` menyimpan entri awal `queued` ke `vinch.db` lalu mengirim pekerjaan ke pool `tokio::task::spawn_blocking` / `rayon`.
4. Selama proses berjalan, worker mengirim `JobEvent::Progress { job_id, percent, stage }` melalui channel ke Iced.
5. Setelah selesai, worker memperbarui `vinch.db` (`completed` / `failed`), mencatat ukuran awal, ukuran akhir, dan durasi ms, lalu mengirim `JobEvent::Completed` / `JobEvent::Failed` ke UI.
6. UI memperbarui indikator antrean, ringkasan ruang yang dihemat, dan tombol *"Buka Folder Hasil"*.

---

## 5. Penanganan Path Lintas OS
Disediakan oleh `vinch_core::paths::AppPaths`:
- **Config Dir:** `ProjectDirs::from("dev", "melv", "vinch")` → `~/.config/vinch` (Linux) / `%APPDATA%\vinch` (Windows).
- **Data Dir (DB & model AI):** `~/.local/share/vinch/` (Linux) / `%LOCALAPPDATA%\vinch\` (Windows)
  - Database: `<data_dir>/vinch.db`
  - Model ONNX: `<data_dir>/models/`
- **Cache/Temp Dir:** `<cache_dir>/temp/` (dibersihkan otomatis sesuai pengaturan).
- **Local Tools Dir:** `<exe_dir>/tools/` (diperiksa lebih dulu sebelum `PATH` sistem).