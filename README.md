# Academic Schedule SPA Lite v1.5.0

**© 2026 created by Fahril Fanani**

SPA statis untuk menyiapkan data dosen dan mata kuliah, menetapkan pengaturan jadwal, melakukan penugasan dosen, menyusun jadwal otomatis, serta memeriksa hasil akhir melalui kalender dan tabel.

## Struktur kerja v1.5.0

Urutan navigasi:

1. **Dashboard**
2. **Pengaturan**
3. **Dosen**
4. **Mata Kuliah**
5. **Penugasan**
6. **Generator**
7. **Jadwal**

Pengaturan ditempatkan langsung setelah Dashboard agar identitas jadwal, durasi pembelajaran, jam operasional, hari aktif, dan jeda ditetapkan sebelum data akademik diproses.

## Dashboard

Dashboard difokuskan pada:

- jumlah Dosen, Mata Kuliah, Kelas, dan kelas Terjadwal;
- status Kesiapan Data;
- Alur Penyusunan;
- tombol **Mulai Pengaturan**;
- **Import Excel**;
- **Reset Data**.

Elemen simulasi/demo dan panel Excel besar tidak lagi ditampilkan pada Dashboard.

## Excel

Aksi **Import Excel** pada Dashboard membaca workbook lengkap. Template spesifik tetap tersedia pada menu Dosen dan Mata Kuliah. Export Excel tersedia pada halaman hasil akhir Jadwal.

Fitur `.xlsx` menggunakan SheetJS CDN sehingga akses internet dibutuhkan apabila library belum tersimpan di cache browser.

## Menjalankan

Buka `index.html` secara langsung atau deploy folder `frontend/` sebagai static site/GitHub Pages.

## Urutan penggunaan

1. Klik **Mulai Pengaturan**.
2. Isi identitas dan ketentuan jadwal.
3. Tekan **Simpan & Terapkan**.
4. Input/import Dosen dan Mata Kuliah.
5. Lakukan Penugasan dosen.
6. Jalankan Generator.
7. Periksa Kalender Mingguan dan Tabel Hasil.
8. Edit bila diperlukan, lalu Export Excel atau Cetak.

Lihat `docs/DASHBOARD_AND_NAVIGATION_REVIEW_V1.5.0.md`.
