# Excel Workflow — Academic Schedule SPA Lite v1.2.0

**© 2026 created by Fahril Fanani**

## 1. Tujuan

SPA Lite v1.2.0 mendukung alur Excel dua arah: import data akademik dari `.xlsx`, penyusunan/generate jadwal di browser, dan export seluruh kondisi sistem kembali menjadi `.xlsx`.

## 2. Pilihan Template

Folder `templates/` menyediakan:

- `Template_Import_Dosen_Academic_Schedule.xlsx` — import dosen saja.
- `Template_Import_Mata_Kuliah_Academic_Schedule.xlsx` — import mata kuliah saja.
- `Template_Import_Workbook_Lengkap_Academic_Schedule.xlsx` — workbook multi-sheet untuk input lengkap.
- `Contoh_Data_Kompleks_Academic_Schedule.xlsx` — contoh realistis yang dapat langsung diimpor.

## 3. Workbook Lengkap

Sheet yang dikenali:

### `Dosen`

`Kode | Nama Dosen | Maksimum MK/Hari`

Kode harus unik. Baris dengan kode yang sudah tersedia akan dilewati agar import tidak menggandakan master data.

### `Mata_Kuliah`

`Kode MK | Nama Mata Kuliah | Semester | SKS | Jenis | Jumlah Mahasiswa | Kuota`

Jenis yang dikenali: `Teori`, `Praktek`, `Studio`. Jumlah kelas dibentuk otomatis berdasarkan jumlah mahasiswa dan kuota.

### `Penugasan`

`Kode MK | Kelas | Kode Dosen`

Untuk team teaching, tuliskan lebih dari satu baris dengan kombinasi `Kode MK + Kelas` yang sama tetapi `Kode Dosen` berbeda.

### `Aturan`

`Parameter | Nilai | Keterangan`

Parameter yang dikenali antara lain `theoryMinutes`, `practicumMinutes`, `studioMinutes`, `maxCoursesPerDay`, `gapMinutes`, `startTime`, `endTime`, `slotMinutes`, dan `activeDays`.

### `Jadwal` (opsional)

Workbook hasil export sistem memiliki sheet `Jadwal`. Jika workbook itu diimpor kembali, SPA mencoba memulihkan jadwal dan tetap memvalidasi konflik sebelum memasukkan setiap baris.

## 4. Urutan Import Workbook

Sistem membaca sheet dalam urutan:

1. Dosen;
2. Mata Kuliah;
3. pembentukan Class Section;
4. Penugasan;
5. Aturan;
6. Jadwal (bila tersedia).

Jika data sudah ada, pengguna diminta mengonfirmasi proses merge. Kode dosen/MK yang duplikat dilewati.

## 5. Export Excel

`Export Excel` menghasilkan workbook dengan sheet:

- `Ringkasan`;
- `Dosen`;
- `Mata_Kuliah`;
- `Penugasan`;
- `Jadwal`;
- `Aturan`.

Workbook ini dapat digunakan sebagai arsip, bahan pemeriksaan, atau diimpor kembali ke SPA.

## 6. Catatan Teknis

Parsing dan penulisan `.xlsx` pada browser menggunakan SheetJS dari CDN. Karena itu, fitur Excel membutuhkan koneksi internet saat library tersebut belum tersedia di cache browser. Fungsi inti SPA, localStorage, generator, JSON backup, dan CSV tetap dapat digunakan tanpa backend.

---

## Pembaruan v1.4.0

Sheet `Mata_Kuliah` mendukung kolom opsional `Kelas` dan `Kelompok Peserta`. Sheet `Jadwal` mendukung kolom `Ruang`. Workbook hasil export membawa ketiga informasi tersebut sehingga dapat digunakan kembali untuk import.

`Kelompok Peserta` menentukan kelompok mahasiswa yang tidak boleh memiliki jadwal saling tumpang tindih. Bila kosong, aplikasi menggunakan `S` + nomor semester.
