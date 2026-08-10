# Changelog

## v1.5.0

- Memindahkan **Pengaturan** ke posisi kedua setelah Dashboard agar identitas dan aturan jadwal dikunci sebelum input data akademik.
- Mengubah urutan navigasi menjadi: Dashboard → Pengaturan → Dosen → Mata Kuliah → Penugasan → Generator → Jadwal.
- Menyederhanakan Dashboard agar fokus pada status, alur kerja, import data, dan tindakan awal.
- Menghapus tombol simulasi PWK dan contoh realistis dari toolbar Dashboard.
- Menghapus panel **Kelola Data Excel** dan **Simulasi Jadwal Referensi** dari Dashboard.
- Menyederhanakan aksi Dashboard menjadi **Import Excel** dan **Reset Data**.
- Menambahkan CTA **Mulai Pengaturan** yang langsung membuka panel Pengaturan.
- Menyesuaikan alur penyusunan menjadi empat langkah sesuai urutan kerja baru.
- Memperjelas status Kesiapan Data dengan label `Siap/Belum` dan mengganti istilah `Assignment` menjadi `Penugasan dosen`.
- Menjaga fungsi template Excel pada menu data dan fungsi export Excel pada halaman hasil akhir.

## v1.4.0

- Menambahkan **Simpan & Terapkan** pada Aturan Jadwal.
- Perubahan aturan kini menjadi draft dan tidak memengaruhi generator sampai disimpan.
- Menambahkan **Batalkan Perubahan** dan indikator tersimpan/belum tersimpan.
- Menambahkan identitas jadwal: institusi, program studi, tahun akademik, semester akademik, dan nama jadwal.
- Identitas jadwal tampil pada preview dan export Excel.
- Menambahkan simulasi jadwal PWK Semester Gasal 2025/2026 berdasarkan PDF pengguna.
- Simulasi memuat 34 sesi, ruang, waktu, semester, dosen, dan team teaching.
- Menambahkan dukungan **Kelompok Peserta** sebagai basis konflik mahasiswa, menggantikan asumsi semester sebagai satu-satunya kelompok.
- Menambahkan dukungan ruang pada schedule entry dan pemeriksaan benturan ruang untuk jadwal yang memiliki ruang.
- Editor jadwal sekarang dapat mengubah hari, waktu, dan ruang.
- Preview dan Tabel Hasil menampilkan ruang.
- Workbook import/export mendukung `Kelas`, `Kelompok Peserta`, dan `Ruang`.
- Template Excel diperbarui.
- Reset data tetap tidak melakukan unduhan JSON otomatis.

## v1.3.0

- Multi-lane calendar untuk sesi simultan.
- Preview final dan reset data diperkuat.
