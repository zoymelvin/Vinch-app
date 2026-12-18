# api.md — Kontrak API Internal (`vinch-gui` ↔ `vinch-core`)

> **Catatan Arsitektur:** Karena Vinch adalah aplikasi desktop **100% offline** tanpa server HTTP, dokumen ini mendefinisikan **kontrak fungsi Rust, payload request, dan bentuk response/event** di antara `vinch-gui` dan `vinch-core`. Setiap modul baru wajib mengikuti pola ini.

---

## 1. Tipe Error & Event Global

### `VinchError` (`vinch_core::error`)
Semua fungsi publik di `vinch-core` mengembalikan `Result<T, VinchError>`:
- `Io(std::io::Error)` — gagal baca/tulis file atau direktori.
- `UnsupportedFormat { format: String }` — format asal/tujuan tidak didukung.
- `TargetUnreachable { target_bytes: u64, achieved_bytes: u64 }` — batas ukuran tidak tercapai meski sudah di kualitas/resolusi minimum.
- `ToolMissing { tool_id: String, hint: String }` — engine eksternal opsional tidak ditemukan.
- `ExternalToolFailed { tool_id: String, code: Option<i32>, stderr: String }` — proses CLI gagal.
- `ModelMissing { model_id: String }` — file `.onnx` lokal belum terpasang.
- `Database(rusqlite::Error)` — kegagalan query SQLite lokal.
- `InvalidOption(String)` — parameter pengguna tidak valid (mis. rentang halaman salah).
- `Cancelled` — pekerjaan dibatalkan pengguna.

### `JobEvent` (Channel Progress dari Worker ke GUI)
```rust
pub enum JobEvent {
    Started { job_id: String },
    Progress { job_id: String, percent: u8, stage: String },
    Completed(JobOutcome),
    Failed { job_id: String, error: String },
    Cancelled { job_id: String },
}
```

### `JobOutcome` (Bentuk Response Sukses)
```rust
pub struct JobOutcome {
    pub job_id: String,
    pub output_path: PathBuf,
    pub input_bytes: u64,
    pub output_bytes: u64,
    pub saved_bytes: i64,         // positif = hemat
    pub engine_used: String,      // 'pure_rust' | 'qpdf' | 'ghostscript' | ...
    pub duration_ms: u64,
    pub warnings: Vec<String>,    // mis. "Fallback resize aktif ke 1280x720"
}
```

---

## 2. Modul `vinch_core::image`

### `convert_image(req: ImageConvertRequest) -> Result<JobOutcome, VinchError>`
- **Request:**
  - `input_path: PathBuf`, `output_path: PathBuf`
  - `target_format: ImageFormat` (`Jpg`, `Png`, `Webp`, `Avif`, `Bmp`, `Tiff`, `Tga`, `Qoi`, `Ico`, `Pdf`)
  - `quality: Option<u8>` (1–100)
  - `strip_metadata: bool`
- **Response:** `JobOutcome`

### `compress_image_to_target(req: ImageCompressRequest) -> Result<JobOutcome, VinchError>`
- **Request:**
  - `input_path: PathBuf`, `output_path: PathBuf`
  - `target_format: ImageFormat` (`Jpg`, `Webp`, `Avif`, `Png`)
  - `target_bytes: u64` (mis. `200 * 1024` untuk 200 KB)
  - `allow_resize: bool` (izinkan fallback penyusutan dimensi)
  - `min_quality: u8` (default `15`), `max_quality: u8` (default `95`)
  - `strip_metadata: bool`
- **Perilaku Wajib:** Jalankan *binary search* nilai kualitas. Jika masih `> target_bytes` dan `allow_resize == true`, turunkan resolusi bertahap (mis. faktor `0.85`) lalu ulangi pencarian.
- **Response:** `JobOutcome` (menyertakan `warnings` jika resolusi diubah).

### `edit_image(req: ImageEditRequest) -> Result<JobOutcome, VinchError>`
- **Request:** `input_path`, `output_path`, `crop: Option<CropRect>`, `resize: Option<(u32, u32)>`, `rotate: RotateDeg`, `flip_h: bool`, `flip_v: bool`, `strip_metadata: bool`.

---

## 3. Modul `vinch_core::bg_remove` *(feature: `bg-remove`)*

### `remove_background(req: BgRemoveRequest) -> Result<JobOutcome, VinchError>`
- **Request:**
  - `input_path: PathBuf`, `output_path: PathBuf`
  - `model_id: String` (`u2netp` | `u2net` | `isnet` | `birefnet`)
  - `provider: ExecutionProvider` (`Cpu`, `Cuda`, `DirectMl`)
  - `background: BackgroundFill` (`Transparent` | `Solid { hex: String }`)
  - `feather_px: f32`, `mask_expand_px: i32`
- **Response:** `JobOutcome` (PNG/WebP transparan atau JPG/PNG berlatar solid).

---

## 4. Modul `vinch_core::pdf`

### `merge_pdfs(inputs: Vec<PathBuf>, output: PathBuf) -> Result<JobOutcome, VinchError>`
- Menerima campuran file PDF dan gambar (JPG/PNG/WebP).

### `split_pdf(req: PdfSplitRequest) -> Result<Vec<JobOutcome>, VinchError>`
- `mode`: `EveryPage` | `Ranges(String)` (contoh: `"1-3, 5, 8-10"`) | `ChunkSize(usize)`.

### `compress_pdf(req: PdfCompressRequest) -> Result<JobOutcome, VinchError>`
- **Request:** `input_path`, `output_path`, `target_bytes: Option<u64>`, `level: PdfCompressLevel` (`Lossless`, `Balanced`, `Strong`, `ForceRasterize`), `allow_rasterize_fallback: bool`.
- **Alur 3 Lapis:**
  1. `qpdf` optimasi struktur lossless.
  2. Ghostscript downsample DPI (`300 → 200 → 150 → 120 → 96 → 72`).
  3. Rasterize halaman menjadi gambar terkompres lalu bungkus kembali ke PDF jika `allow_rasterize_fallback == true`.

### `ocr_pdf(req: OcrRequest) -> Result<JobOutcome, VinchError>`
- **Request:** `input_path`, `output_path`, `languages: Vec<String>` (default `["ind", "eng"]`). Membutuhkan `tesseract`.

---

## 5. Modul `vinch_core::data` & `vinch_core::archive`

### `convert_data(req: DataConvertRequest) -> Result<JobOutcome, VinchError>`
- Format: `Xlsx`, `Xls`, `Ods`, `Csv`, `Tsv`, `Json`, `Jsonl`, `Yaml`, `Toml`, `Xml`, `MarkdownTable`, `SqlInsert`.
- Opsi: `sheet_name: Option<String>`, `csv_delimiter: u8` (`b','` atau `b';'`), `pretty_print: bool`.

### `create_archive(req: ArchiveCreateRequest) -> Result<JobOutcome, VinchError>`
- Format: `Zip`, `Tar`, `TarGz`, `TarXz`, `TarZst`, `TarBz2`, `SevenZ`.
- Opsi: `inputs: Vec<PathBuf>`, `output_path: PathBuf`, `compression_level: u8`, `password: Option<String>`, `split_mb: Option<u64>`.

### `extract_archive(input: PathBuf, output_dir: PathBuf, password: Option<String>) -> Result<JobOutcome, VinchError>`
- Mendukung semua format di atas plus `Rar`/`Iso`/`Cab` via engine `7z`/`unrar`.

---

## 6. Modul `vinch_core::tools`, `vinch_core::util` & `vinch_core::db`

- `detect_all_tools(custom_overrides: &HashMap<String, PathBuf>) -> Vec<ToolStatus>` — memeriksa `<exe_dir>/tools/` lalu `PATH`.
- `inspect_file(path: &Path) -> Result<FileInfo, VinchError>` — mengembalikan tipe MIME/format, ukuran byte, dimensi gambar/DPI/EXIF, jumlah halaman PDF, atau info sheet/arsip.
- `compute_checksum(path: &Path, algo: HashAlgo) -> Result<String, VinchError>` — `Md5`, `Sha256`, `Blake3`.
- `Database::open(path: &Path) -> Result<Database, VinchError>` — migrasi otomatis & method CRUD untuk `presets`, `job_history`, `app_settings`, `external_tools`, `ai_models`.