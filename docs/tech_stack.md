# tech_stack.md — Kunci Framework & Library Vinch

> **ATURAN WAJIB:** Dilarang mengganti framework GUI, database, atau menambah crate di luar daftar ini tanpa persetujuan. Saat inisialisasi pertama, tambahkan crate melalui `cargo add` agar Cargo memilih versi stabil terbaru yang kompatibel dan menguncinya di `Cargo.lock`.

---

## 1. Bahasa, Toolchain & Workspace
- **Bahasa:** Rust (Edition `2021` atau `2024` — dikunci di root `Cargo.toml`).
- **Workspace Layout:** `vinch-core` (library), `vinch-gui` (binary desktop), `vinch-cli` (opsional masa depan).
- **Verifikasi:** `cargo check`, `cargo clippy -- -D warnings`, `cargo test`, `cargo fmt`.

---

## 2. GUI & Runtime (`vinch-gui`)
| Kebutuhan | Crate | Catatan Penguncian |
| :--- | :--- | :--- |
| Framework GUI | `iced` | Aktifkan fitur `tokio`, `image`, `svg`, `advanced` sesuai kebutuhan. **Dilarang mengganti ke egui/Tauri/Slint.** |
| Async Runtime | `tokio` | Fitur `rt-multi-thread`, `sync`, `fs`, `process`, `macros`. |
| Native File Dialog | `rfd` | Dialog pilih file/folder native Linux (Wayland/XDG Portal) & Windows. |
| Buka Folder Hasil | `open` | Membuka file manager OS pada folder output. |
| Clipboard | `arboard` | Salin hasil Base64 / checksum / teks cepat. |

---

## 3. Core Utility, Error, Logging & Storage (`vinch-core`)
| Kebutuhan | Crate | Catatan |
| :--- | :--- | :--- |
| Error Handling | `thiserror` | Untuk tipe error terstruktur `VinchError` di `vinch-core`. |
| Serialisasi | `serde`, `serde_json` | Kontrak config, preset, payload tugas, dan metadata. |
| Path OS Standar | `directories` | Mengambil `~/.config/vinch` (Linux) & `%APPDATA%\vinch` (Windows). |
| Database Lokal | `rusqlite` | Fitur **`bundled`** agar tidak bergantung library SQLite sistem (mudah build Linux & Windows). |
| Paralelisme Batch | `rayon` | Pemrosesan batch foto/data/arsip multi-core. |
| Pencarian Engine | `which` | Mendeteksi lokasi binary eksternal di `PATH`. |
| Waktu & ID | `chrono` (atau `time`), `uuid` | Timestamp riwayat pekerjaan dan ID job unik. |
| Logging | `tracing`, `tracing-subscriber` | Log terstruktur ke stderr/file log lokal. |
| Checksum | `sha2`, `md-5`, `blake3` | Utilitas verifikasi integritas file. |

---

## 4. Olah Gambar, Grafis & AI Offline (`vinch-core`)
| Kebutuhan | Crate | Catatan |
| :--- | :--- | :--- |
| Decode/Encode Dasar | `image` | PNG, JPEG, BMP, TIFF, TGA, QOI, PNM, GIF, HDR, EXR. |
| Kompresi JPEG Tajam | `mozjpeg` atau `jpeg-encoder` | Pilih `jpeg-encoder` (pure Rust, zero C build risk) untuk MVP awal; evaluasi `mozjpeg` belakangan. |
| Kompresi PNG Lossless | `oxipng` | Ditulis murni dalam Rust. |
| Kompresi PNG Lossy | `imagequant` | Kuantisasi warna halus ala TinyPNG. |
| WebP | `webp` | Encode/decode WebP kualitas & target KB. |
| AVIF | `ravif` | Encode AVIF murni Rust. |
| SVG → Raster | `resvg` | Render SVG tajam berdasarkan DPI/skala. |
| Raster → SVG | `vtracer` | *Auto-trace* logo/ikon kontras tinggi (Fase 5). |
| Ikon Windows | `ico` | Membuat `.ico` multi-resolusi (16–256 px). |
| EXIF / Metadata | `kamadak-exif` | Baca metadata EXIF sebelum pembersihan/sanitasi. |
| HEIC/HEIF | `libheif-rs` | Opsional dengan feature flag `heif` (butuh `libheif` sistem). |
| AI Hapus Background | `ort` | Binding Rust untuk ONNX Runtime (feature flag `bg-remove`). Default **CPU**, opsional `cuda` / `directml`. |
| Tensor / Array | `ndarray` | Pra-pemrosesan gambar input & pasca-pemrosesan mask ONNX. |

---

## 5. PDF, Data, Teks & Arsip (`vinch-core`)
| Kebutuhan | Crate | Catatan |
| :--- | :--- | :--- |
| Manipulasi PDF Dasar | `lopdf` | Merge, split, rotate, delete halaman, metadata. |
| Buat PDF dari Gambar | `printpdf` atau `pdf-writer` | Bungkus satu/banyak gambar ke PDF. |
| Excel Read | `calamine` | Baca `.xlsx`, `.xls`, `.ods`. |
| Excel Write | `rust_xlsxwriter` | Tulis `.xlsx` murni Rust. |
| CSV / TSV | `csv` | Parsing & penulisan dengan delimiter kustom (`,` / `;`). |
| YAML / TOML / XML | `serde_yaml_ng`, `toml`, `quick-xml` | Konversi format konfigurasi & data. |
| Markdown → HTML | `pulldown-cmark` | Jalur cepat Pure Rust tanpa Pandoc. |
| Encoding Teks | `encoding_rs` | Konversi `UTF-8`, `UTF-16`, `Windows-1252`, dll. |
| Arsip | `zip`, `tar`, `flate2`, `xz2`, `zstd`, `bzip2`, `sevenz-rust` | Buat, ekstrak, dan *repack* arsip. |

---

## 6. Engine Eksternal Opsional (100% Offline, Tanpa FFmpeg)
Dipanggil melalui `std::process::Command` oleh `vinch-core::tools`:
- **LibreOffice headless** (`soffice`) — Office (`DOCX`/`XLSX`/`PPTX`/`ODT`) ↔ `PDF`.
- **Ghostscript** (`gs` / `gswin64c`) — Kompres PDF downsample/rasterize & `PDF/A`.
- **`qpdf`** — Optimasi struktur lossless, enkripsi/dekripsi, & perbaikan PDF.
- **Poppler** (`pdftoppm`, `pdftotext`) — PDF → gambar & ekstrak teks.
- **Pandoc** (+ **Typst**) — Konversi `MD`, `HTML`, `EPUB`, `TEX`, `RST`.
- **Tesseract OCR** — *Searchable PDF* & ekstrak teks hasil scan (`ind`, `eng`).
- **`7z`** / **`unrar`** — Hanya untuk ekstrak/repack `RAR`, `ISO`, `CAB`.
- **`pdf2docx`** *(opsional Python helper)* — Alternatif PDF → DOCX.

---

## 7. Daftar Larangan Eksplisit
- **DILARANG** menambahkan `ffmpeg`, `ffmpeg-next`, `rodio`, `symphonia`, atau crate video/audio apa pun.
- **DILARANG** menggunakan `unwrap()` pada parsing input atau I/O file pengguna.
- **DILARANG** membundel file model `.onnx` langsung di dalam binary `vinch-gui`.