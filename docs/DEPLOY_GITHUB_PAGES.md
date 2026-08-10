# Deploy ke GitHub Pages

**© 2026 created by Fahril Fanani**

## Metode yang disiapkan

Folder ini menggunakan GitHub Actions untuk memublikasikan seluruh static frontend ke GitHub Pages.

## Langkah

1. Buat repository baru, misalnya `academic-schedule-spa-lite`.
2. Upload atau push seluruh isi folder ini ke root repository.
3. Pastikan file `index.html` berada langsung di root.
4. Pastikan branch utama `main`.
5. Di GitHub buka **Settings → Pages**.
6. Pada **Build and deployment → Source**, pilih **GitHub Actions**.
7. Push perubahan ke branch `main`.
8. Buka tab **Actions** dan pilih workflow **Deploy SPA to GitHub Pages**.
9. Setelah status hijau, alamat situs biasanya berbentuk:

```text
https://USERNAME.github.io/NAMA-REPOSITORY/
```

## Mengapa path template aman

Tautan template pada aplikasi menggunakan relative URL:

```text
templates/Template_Import_Dosen_Academic_Schedule.xlsx
templates/Template_Import_Mata_Kuliah_Academic_Schedule.xlsx
```

Karena itu tautan tetap bekerja baik saat aplikasi dibuka dari root domain maupun subpath repository GitHub Pages.

## Catatan data

GitHub Pages hanya menyajikan aplikasi statis. Data pengguna tetap tersimpan lokal di browser melalui `localStorage` dan tidak disimpan ke GitHub.

Jangan mengunggah export JSON pengguna ke repository apabila berisi data internal.
