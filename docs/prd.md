# PRD.md — Product Requirements Document: Vinch

## 1. Visi & Masalah yang Diselesaikan
Banyak orang masih bergantung pada situs web gratisan (seperti iLovePDF, TinyPNG, CloudConvert, remove.bg) untuk mengolah dokumen sensitif (KTP, ijazah, berkas lamaran, dokumen kerja). Risikonya adalah kebocoran privasi, batas kuota harian, ukuran file terbatas, dan iklan.

**Vinch** hadir sebagai satu aplikasi desktop native **100% offline** yang ringan, cepat, aman untuk data pribadi, dan langsung jalan di **Linux** maupun **Windows**.

---

## 2. Prinsip Produk
1. **100% Offline & Privat:** Tidak ada file pengguna yang pernah dikirim ke internet.
2. **Target Ukuran Eksak:** Kompresi tidak hanya memakai slider tebak-tebakan, tetapi bisa menargetkan angka pasti (mis. `≤ 200 KB`, `≤ 500 KB`, `≤ 1 MB`).
3. **Ringan & Modular:** Fitur inti (Foto, Target KB, Data/Tabel, Arsip, AI BG Remover) berjalan **Pure Rust**; fitur berat (LibreOffice, Ghostscript, `qpdf`, Pandoc, Tesseract) aktif otomatis jika terdeteksi di sistem atau folder `tools/`.
4. **Fokus Tajam:** Tidak ada fitur **Video, Audio, maupun Subtitle**.

---

## 3. Target Pengguna
- Pelamar kerja / mahasiswa yang sering mengurus pas foto, PDF, dan batas upload berkas.
- Pekerja kantoran / admin yang mengonversi dokumen Office, CSV/Excel, JSON, dan arsip secara offline.
- Pengguna desktop Linux & Windows yang menginginkan satu utilitas file minimalis tanpa bloatware.

---

## 4. Cakupan Fitur MVP (Fase 1–2)

### F1. Compress & Target Ukuran (Fitur Andalan)
- **Target Ukuran Eksak (KB / MB):** Input bebas atau preset cepat (`100 KB`, `200 KB`, `500 KB`, `1 MB`, `2 MB`).
- **Foto (`JPG`, `WebP`, `AVIF`, `PNG`):** Algoritma *binary search* kualitas tertinggi yang masih di bawah target; jika kualitas minimum belum cukup, otomatis *fallback* menyusutkan resolusi piksel bertahap (dapat dimatikan jika dimensi harus tetap).
- **Mode Kualitas / Persentase Manual:** Slider 1–100 atau preset (*Ringan*, *Seimbang*, *Maksimal*).
- **Preview & Ringkasan Hemat:** Ukuran awal, ukuran akhir, persentase penghematan, serta perbandingan visual sebelum vs sesudah.

### F2. Convert & Studio Foto Dasar (Pure Rust)
- **Konversi Format Gambar:** `JPG`, `PNG`, `WebP`, `AVIF`, `BMP`, `TIFF`, `TGA`, `QOI`, `PNM`, `SVG → raster`, `ICO`, `GIF → rangkaian PNG/JPG`, `Gambar → PDF`, `Gambar → Base64`.
- **Edit Ringan:** *Crop* rasio bebas & preset (`1:1`, `4:5`, `16:9`, pas foto `2×3`, `3×4`, `4×6` cm), *resize* piksel, *rotate*, *flip*, dan hapus metadata EXIF/GPS.
- **Batch Processing:** Proses puluhan file paralel tanpa membekukan GUI, dengan pola nama hasil otomatis (`{nama}_compressed`, `{nama}_{format}`) dan proteksi agar tidak menimpa file asli.

### F3. Data, Tabel & Arsip (Pure Rust)
- **Data & Tabel:** Saling konversi `XLSX`/`XLS`/`ODS` ↔ `CSV`/`TSV` ↔ `JSON`/`JSONL` ↔ `YAML` ↔ `TOML` ↔ `XML`, plus ekspor tabel `Markdown` & `SQL INSERT` (dukungan delimiter `,` dan `;`).
- **Arsip:** Buat & ekstrak `ZIP`, `TAR`, `TAR.GZ`, `TAR.XZ`, `TAR.ZST`, `TAR.BZ2`, dan `7Z`; ekstrak/repack `RAR`/`ISO`/`CAB` jika engine `7z`/`unrar` tersedia.

### F4. Manajemen Preset, Riwayat & Pengaturan Lokal
- Simpan preset kompresi/konversi favorit ke SQLite lokal.
- Catat riwayat pekerjaan dan total ruang penyimpanan yang telah dihemat.
- Halaman Settings untuk tema, batas *thread* CPU, folder output default, dan status deteksi engine eksternal.

---

## 5. Fitur Pengembangan Lanjutan (Fase 3–5)

### F5. Studio Foto & Hapus Background AI Offline (`ort` / ONNX)
- Pemisahan subjek 100% lokal dengan model `.onnx` terpisah (`u2netp`, `u2net`, `IS-Net`, `BiRefNet`).
- Pilihan eksekusi CPU (default) dan opsional GPU (CUDA di NVIDIA / DirectML di Windows).
- Ganti latar solid (Merah `#DB1514`, Biru `#0066CC`, Putih `#FFFFFF`, hex bebas) + *refine edge* (*feather* & *expand/shrink mask*).
- **Chain Action:** Satu klik untuk *Hapus BG → Ganti latar → Crop 3×4 → Convert JPG → Kompres ≤ 200 KB*.

### F6. PDF Suite & Kompres PDF 3 Lapis
- *Merge* (gabung PDF + gambar), *split* (per halaman / rentang / per N halaman), putar/hapus/urut halaman, *protect/unlock* AES-256, tanda tangan/stempel PNG transparan, nomor halaman, watermark teks, dan perbaikan PDF rusak.
- **Kompres PDF 3 Lapis:**
  1. *Lossless/Struktur* (`qpdf`).
  2. *Downsample gambar bertahap* (`300 → 200 → 150 → 120 → 96 → 72 DPI` via Ghostscript).
  3. *Mode Paksa Rasterize* agar target sangat ketat (mis. `≤ 200 KB`) hampir pasti tembus.
- Ekstrak teks ke `.txt` dan ekstrak seluruh gambar di dalam PDF.

### F7. Konversi Dokumen Office, Markup & E-Book
- `DOCX`/`DOC`/`ODT`/`RTF` ↔ `PDF`/`TXT`/`HTML`, `XLSX`/`XLS`/`ODS` → `PDF`, `PPTX`/`PPT`/`ODP` → `PDF`/gambar, dan `PDF → PDF/A` melalui **LibreOffice headless** / Ghostscript.
- `PDF → DOCX` (LibreOffice atau *helper* opsional `pdf2docx`).
- `MD`/`HTML`/`EPUB`/`TEX`/`RST`/`TYP` via **Pandoc** (+ **Typst** opsional).
- Konversi *encoding* teks (`UTF-8`, `UTF-16`, `Windows-1252`, dll.) dan *line ending* (`LF ↔ CRLF`).

### F8. Power Tools & Privasi
- **OCR Offline (Tesseract):** Ubah PDF hasil scan / foto dokumen menjadi *searchable PDF* (`ind` & `eng`).
- **Auto-Trace SVG (`vtracer`):** Konversi logo/ikon raster menjadi SVG vektor.
- **Inspektor File & Checksum:** Lihat detail piksel, DPI, ICC, EXIF, jumlah halaman PDF, serta hitung hash `MD5`, `SHA-256`, `BLAKE3`.
- **CLI Companion (`vinch-cli`):** Opsional tahap akhir untuk otomasi terminal.

---

## 6. Batasan & Non-Goals (Out of Scope)
- **TIDAK ADA Video & Audio:** Tidak ada konversi/kompresi `MP4`, `MKV`, `MOV`, `MP3`, `WAV`, `FLAC`, subtitle `SRT`/`VTT`, maupun bundling FFmpeg.
- **PDF → DOCX tidak dijamin 100% identik** untuk layout poster, majalah, atau tabel bersarang rumit (keterbatasan umum semua engine offline).
- **Membuat file `.rar` tidak didukung** (format *proprietary*; hanya ekstrak/repack saja).
- **Model AI tidak dibundel ke dalam binary utama** agar installer tetap ringan; model `.onnx` disimpan terpisah di folder data pengguna dan wajib memakai lisensi aman (`Apache-2.0` / `MIT` seperti `u2netp`, `u2net`, `IS-Net`, `BiRefNet`).