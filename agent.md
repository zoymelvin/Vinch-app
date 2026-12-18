# AGENTS.md — Buku Panduan Utama Pengembangan Vinch

> **PERINGATAN:** Ini adalah dokumen aturan wajib bagi semua AI Agent (OMP / 9Router / model apa pun) yang bekerja di repositori **Vinch**. Karena model dapat berganti di tengah sesi, jangan mengandalkan ingatan percakapan sebelumnya—selalu patuhi dokumen ini dan file di `docs/`.

---

## 1. Identitas Proyek
- **Nama Aplikasi:** Vinch
- **Tagline:** *"Pinch, convert, and clean files — 100% offline."*
- **Jenis:** Aplikasi desktop GUI native lintas OS (**Linux Wayland/X11** & **Windows 10/11**).
- **Bahasa & GUI:** Rust + **Iced** (tema awal **dark mode** minimalis hitam-putih-biru).
- **Lingkungan Kerja Utama:** CachyOS Linux (Zed + OMP + 9Router).
- **Cakupan Ketat:** Dokumen, PDF, Foto/Gambar, Hapus Background AI lokal, Data/Tabel, dan Arsip. **TIDAK ADA fitur Video, Audio, maupun Subtitle (dan dilarang menambahkan FFmpeg).**

---

## 2. File Wajib Dibaca Sebelum Menulis Kode
Setiap memulai *task* baru atau setelah pergantian model, baca dokumen ini secara berurutan sesuai kebutuhan tugas:

1. `agent.md` *(file ini)* — aturan main, larangan, perintah verifikasi.
2. `prd.md` — fitur MVP, cakupan lanjutan, dan batasan produk.
3. `tech_stack.md` — daftar crate Rust yang diizinkan dan aturan penguncian versi.
4. `architecture.md` — peta folder Cargo workspace (`vinch-core`, `vinch-gui`, `vinch-cli`) dan alur data.
5. `database.md` — skema SQLite lokal (`rusqlite`) untuk riwayat, preset, dan konfigurasi.
6. `api.md` — kontrak fungsi/pesan internal antara `vinch-gui` ↔ `vinch-core` (pengganti REST API karena aplikasi 100% offline).
7. `design.md` — token warna hex, tipografi, radius, *spacing*, dan pola komponen UI Iced.

---

## 3. Aturan Main Wajib (Non-Negotiable)

### A. Disiplin Pengerjaan Tugas
- **Atomic Task:** Kerjakan **hanya** apa yang diminta pada prompt saat ini. Jangan melakukan *refactor* besar di luar cakupan atau menambah fitur yang belum diminta.
- **Jangan Menulis Placeholder:** Hindari meninggalkan `todo!()`, `unimplemented!()`, atau fungsi kosong pada alur yang sudah diklaim selesai.
- **Jangan Menambah Crate Sembarangan:** Hanya gunakan crate yang terdaftar di `tech_stack.md`. Jika benar-benar butuh crate baru, jelaskan alasannya terlebih dahulu sebelum memodifikasi `Cargo.toml`.
- **Cek API Aktual, Jangan Halusinasi:** Ekosistem `iced`, `ort`, `image`, dan `lopdf` sering berubah. Selalu periksa versi aktual di `Cargo.toml` / `Cargo.lock` dan dokumentasi lokal sebelum menulis kode.

### B. Pemisahan Workspace
- **`vinch-core`** **DILARANG** memiliki dependensi ke `iced` atau crate GUI apa pun. Semua logika olah file, database SQLite, deteksi engine eksternal, dan inferensi ONNX harus tinggal di `vinch-core`.
- **`vinch-gui`** hanya menangani *state* tampilan, *layout*, tema, serta pengiriman tugas ke *background worker* async agar UI tidak pernah *freeze*.

### C. Disiplin Cross-Platform (Linux & Windows)
- Selalu gunakan `std::path::Path` / `PathBuf` (dilarang *hardcode* `/` atau `\`).
- Gunakan crate `directories` untuk semua path konfigurasi, cache, database, temp, dan model AI:
  - Linux: `~/.config/vinch/`, `~/.local/share/vinch/`, `~/.cache/vinch/`
  - Windows: `%APPDATA%\vinch\`, `%LOCALAPPDATA%\vinch\`
- Pisahkan kode khusus OS menggunakan `#[cfg(target_os = "linux")]` dan `#[cfg(target_os = "windows")]`.
- Tambahkan `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]` di `crates/vinch-gui/src/main.rs`.

### D. Kualitas Kode & Error Handling
- **Dilarang `unwrap()` atau `expect()`** pada jalur input file pengguna, parsing data, I/O disk, SQLite, maupun pemanggilan engine eksternal.
- Di `vinch-core`, kembalikan `Result<T, VinchError>` menggunakan `thiserror`.
- Di `vinch-gui`, ubah error teknis menjadi pesan singkat yang ramah pengguna di banner/toast/kartu antrean.
- Semua proses berat (kompresi gambar, binary search target KB, ONNX, PDF, wrapper engine eksternal) **wajib berjalan di luar thread UI**.

---

## 4. Perintah Build, Run & Verifikasi

```bash
# Cek kompilasi seluruh workspace
cargo check --workspace

# Jalankan aplikasi GUI Vinch (mode dev)
cargo run -p vinch-gui

# Jalankan unit test logika inti (tanpa GUI)
cargo test -p vinch-core

# Pemeriksaan kualitas kode (wajib lulus tanpa error)
cargo clippy --workspace --all-targets -- -D warnings

# Format kode otomatis
cargo fmt --all
```

### Definisi "Selesai" (Definition of Done)
Sebuah *task* **belum dianggap selesai** sebelum:
1. `cargo fmt --all -- --check` bersih.
2. `cargo clippy --workspace --all-targets -- -D warnings` lulus.
3. `cargo test -p vinch-core` lulus (untuk perubahan di `vinch-core`).
4. Tidak ada perubahan tidak relevan di luar file target tugas.
5. `git diff` bersih dan siap di-*commit* (1 *task* sukses = 1 *commit*).

---

## 5. Format Laporan Akhir Agent
Setiap menyelesaikan tugas, berikan ringkasan singkat dan padat:
- **File yang diubah/dibuat:** daftar path file.
- **Ringkasan perubahan:** poin teknis utama.
- **Status verifikasi:** hasil `cargo check`, `clippy`, dan `test` (sebutkan jika ada error yang belum beres secara jujur).
- **Catatan/batasan:** hal yang masih perlu dicek manual di GUI (Zed / Wayland).