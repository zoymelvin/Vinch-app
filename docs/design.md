# design.md — Sistem Desain & Aturan Visual UI Vinch

> **Arah Estetika:** Minimalis modern (gaya desktop *craft* ala macOS/Linear), **Dark Mode** sebagai tema awal, palet **hitam–putih–biru** yang tenang dan fokus pada file pengguna. Semua nilai di dokumen ini wajib dipusatkan di `crates/vinch-gui/src/theme.rs`—**dilarang *hardcode* kode warna acak di dalam file `views/`.**

---

## 1. Palet Warna (Hex Token — Dark Mode)

| Token (`theme.rs`) | Hex | Penggunaan |
| :--- | :--- | :--- |
| `BG_CANVAS` | `#0B0D10` | Latar belakang jendela utama |
| `BG_SIDEBAR` | `#101318` | Latar sidebar navigasi kiri |
| `BG_SURFACE` | `#151921` | Kartu konten, dropzone, panel kontrol |
| `BG_ELEVATED` | `#1C212B` | Dropdown, input field, hover kartu |
| `BORDER_SUBTLE` | `#242A36` | Garis pemisah tipis (`1px`), tepi kartu |
| `BORDER_STRONG` | `#323B4B` | Tepi input fokus / hover |
| `TEXT_PRIMARY` | `#F4F6FA` | Judul, label utama, nilai penting |
| `TEXT_SECONDARY` | `#9AA4B2` | Deskripsi, subjudul, metadata file |
| `TEXT_MUTED` | `#667085` | Placeholder input, label non-aktif |
| `ACCENT_BLUE` | `#3B82F6` | Tombol aksi utama, item sidebar aktif, progress bar |
| `ACCENT_BLUE_HOVER` | `#2563EB` | Hover tombol utama |
| `ACCENT_BLUE_SOFT` | `#172554` | Latar badge aktif / area drag-hover |
| `SUCCESS` | `#22C55E` | Status selesai, angka penghematan (`-72%`) |
| `WARNING` | `#F59E0B` | Status engine opsional belum terpasang / fallback resize |
| `DANGER` | `#EF4444` | Status gagal, tombol hapus/batal |

---

## 2. Tipografi (`Inter`)
Gunakan font **Inter** (fallback sistem sans-serif) dan **JetBrains Mono / monospace sistem** khusus untuk angka ukuran file, checksum, dan path.

| Peran | Ukuran | Weight | Line Height |
| :--- | :--- | :--- | :--- |
| Judul Halaman | `22 px` | SemiBold (`600`) | `1.25` |
| Judul Seksi / Kartu | `15 px` | SemiBold (`600`) | `1.35` |
| Body / Kontrol | `14 px` | Regular (`400`) / Medium (`500`) | `1.4` |
| Label / Helper | `12 px` | Medium (`500`) | `1.35` |
| Metadata / Angka Mono | `12 px` | Regular (`400`) | `1.3` |

---

## 3. Tata Letak, Spacing & Radius
- **Ukuran Jendela Default:** `1120 × 720 px` (minimal `900 × 600 px`).
- **Sidebar Kiri:** Lebar tetap `220 px`, padding horizontal `12 px`, berisi logo/judul **Vinch**, 6 menu utama:
  1. `Compress` *(Target KB/MB)*
  2. `Convert` *(Semua format didukung)*
  3. `PDF Tools` *(Merge/Split/Sign/OCR)*
  4. `Photo & BG` *(Hapus background & Edit)*
  5. `Queue` *(Antrean & Riwayat)*
  6. `Settings` *(Engine, AI Model, Preferensi)*
- **Skala Spacing (kelipatan 4):** `XS = 4`, `SM = 8`, `MD = 12`, `LG = 16`, `XL = 24`, `XXL = 32 px`.
- **Radius Sudut:**
  - `RADIUS_SM = 6 px` (badge, tag kecil)
  - `RADIUS_MD = 10 px` (tombol, input, item sidebar aktif)
  - `RADIUS_LG = 14 px` (kartu konten, panel kontrol)
  - `RADIUS_DROP = 16 px` (area *drag-and-drop*)
- **Tinggi Kontrol:** Input & tombol standar `38 px`, tombol aksi utama (*Primary CTA*) `42 px`.

---

## 4. Aturan Komponen Wajib
1. **Dropzone:** Garis putus-putus/tipis `1.5 px` dengan `BORDER_STRONG`, berubah ke `ACCENT_BLUE` dan latar `ACCENT_BLUE_SOFT` saat file di-hover/drag. Tampilkan teks singkat (*"Jatuhkan file di sini atau klik untuk memilih"*) + hint format yang diterima.
2. **Kartu File / Antrean:** Baris ringkas berisi nama file (truncate tengah jika panjang), badge format asal → tujuan, ukuran awal → akhir (monospace), badge penghematan (`SUCCESS`, mis. `-68%`), dan progress bar tipis `4 px`.
3. **Tombol:** Maksimal **1 tombol solid `ACCENT_BLUE`** per area kerja (aksi utama seperti *"Kompres Sekarang"* atau *"Convert Semua"*); aksi lain memakai gaya *secondary* (`BG_ELEVATED` + `BORDER_SUBTLE`) atau *ghost*.
4. **Empty State & Error Banner:** Tidak boleh membiarkan layar kosong melompong; selalu beri panduan 1 kalimat aksi berikutnya. Jika engine opsional (mis. LibreOffice / Ghostscript) belum ada, tampilkan badge `WARNING` yang mengarah ke tab `Settings`.
5. **Indikator 100% Offline:** Boleh tampilkan label kecil `"Offline"` yang tenang di bagian bawah sidebar sebagai identitas produk.