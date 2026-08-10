# Review & Revisi Preview / Reset Data — v1.3.0

**© 2026 created by Fahril Fanani**

## Temuan Review

1. Kalender versi sebelumnya memberi setiap kartu lebar penuh kolom hari. Kelas yang valid tetapi berlangsung simultan pada semester/dosen berbeda dapat saling menutupi secara visual.
2. Kartu kalender belum menampilkan metadata akademik yang cukup untuk pemeriksaan hasil akhir.
3. Tabel hasil belum memuat jenis pembelajaran dan jumlah peserta.
4. Reset Data menawarkan unduhan JSON otomatis sehingga tindakan reset memicu download yang tidak selalu diinginkan pengguna.
5. Ditemukan regresi identifier pada fungsi workbook Excel pada build sebelumnya; identifier tersebut diperbaiki pada v1.3.0.

## Revisi Preview

- Kalender menggunakan multi-lane layout untuk sesi simultan.
- Lebar kolom hari bertambah otomatis ketika jumlah kelas simultan meningkat.
- Kartu menampilkan kode MK, nama MK, semester, kelas, SKS, jenis pembelajaran, peserta, waktu, dan dosen.
- Warna kartu dipakai secara fungsional untuk membedakan Teori, Praktek, dan Studio dengan palet muted.
- Informasi lengkap tetap tersedia melalui tooltip dan dialog edit bila kartu menjadi sempit karena banyak sesi simultan.
- Tabel Hasil menambahkan kolom `Jenis` dan `Peserta`.
- Export Excel jadwal juga membawa `Jenis` dan `Peserta`.

## Revisi Reset Data

- Checkbox unduh cadangan otomatis dihapus.
- Reset tidak memanggil fungsi download JSON.
- Reset selektif tetap tersedia.
- Reset seluruh data tetap membutuhkan konfirmasi teks `RESET`.
- Fitur **Cadangkan Data** tetap tersedia sebagai tindakan manual terpisah pada halaman hasil akhir.

## Pemeriksaan Release

- JavaScript syntax check menggunakan Node.js.
- Pemeriksaan duplicate DOM IDs.
- Pemeriksaan seluruh `getElementById()` memiliki target DOM.
- Pemeriksaan tautan asset/template relatif.
- Pemeriksaan bahwa Reset Data tidak memiliki referensi auto-download.
- Pemeriksaan integritas ZIP.

Catatan: runtime Chromium pada lingkungan build membatasi navigasi lokal, sehingga release ini tidak mengklaim browser E2E penuh dari environment build. Validasi browser pengguna tetap direkomendasikan setelah ekstraksi atau deployment GitHub Pages.
