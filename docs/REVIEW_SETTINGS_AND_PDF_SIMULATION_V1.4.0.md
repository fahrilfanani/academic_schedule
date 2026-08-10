# Review Pengaturan & Simulasi PDF — v1.4.0

**© 2026 created by Fahril Fanani**

## 1. Keputusan UX

Pengaturan jadwal memakai pola eksplisit:

`Ubah nilai → Belum disimpan → Simpan & Terapkan → Berlaku`

Alasan: perubahan jam operasional, durasi SKS, jeda, hari aktif, dan maksimum MK/hari dapat mengubah validitas jadwal. Karena itu nilai tidak sebaiknya langsung memengaruhi generator hanya karena input berubah.

## 2. Perilaku penyimpanan

- Perubahan di menu Aturan hanya berada pada draft lokal selama sesi browser.
- Generator selalu memakai `state.rules` terakhir yang sudah disimpan.
- Tombol **Simpan & Terapkan** memvalidasi input sebelum commit.
- Jika jadwal sudah tersedia, jadwal tidak dihapus otomatis; sistem memeriksa ulang terhadap aturan baru.
- Tombol **Batalkan Perubahan** mengembalikan draft ke pengaturan tersimpan.
- Identitas jadwal disimpan bersama pengaturan dan ditampilkan pada preview/export.

## 3. Simulasi PDF

Dataset simulasi memuat 34 sesi yang ditranskripsikan dari jadwal PWK Semester Gasal 2025/2026.

Konfigurasi simulasi:

- Teori: 50 menit/SKS
- Praktik: 50 menit/SKS
- Studio: 50 menit/SKS
- Gap: 0 menit
- Jam aktif: 07:30–15:30
- Hari aktif: Senin–Jumat
- Slot: 10 menit

Jumlah mahasiswa tidak tercantum pada sumber sehingga tidak diisi secara ilustratif.

## 4. Penguatan konflik

- Dosen: tidak boleh overlap.
- Kelompok peserta: tidak boleh overlap.
- Ruang: diperiksa bila ruang terisi.
- Mata kuliah alternatif dapat memiliki kelompok peserta berbeda meskipun semester sama.

## 5. Validasi simulasi

Pemeriksaan terhadap jadwal sumber dengan interval half-open menunjukkan tidak ada overlap dosen, kelompok peserta yang sama, atau ruang yang sama setelah tiga mata kuliah agama diperlakukan sebagai kelompok peserta alternatif.

## 6. Batasan Lite

Generator otomatis belum memilih ruang dari master ruang. Ruang pada jadwal referensi dipertahankan dan dapat diedit manual; pemeriksaan benturan ruang aktif untuk schedule entry yang memiliki ruang.
