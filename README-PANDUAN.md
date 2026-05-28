# Pengumuman Kelulusan SDN 183/II Sumber Mulya

**Sekolah Pemimpin Masa Depan**  
Tahun Pelajaran 2025/2026

## File siap dipublikasikan
- `index.html` — halaman aplikasi utama.
- `assets/logo.png` — logo sekolah.
- `.nojekyll` — memastikan GitHub Pages menayangkan file statis langsung.
- `robots.txt` — meminta mesin pencari tidak mengindeks halaman.

## Cara publikasi ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `pengumuman-kelulusan-2026`.
2. Unggah seluruh file/folder ini ke bagian utama repository, termasuk folder `assets` dan file `.nojekyll`.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch **main** dan folder **/(root)**, lalu klik **Save**.
6. Setelah situs terbit, tautan akan tersedia pada menu **Settings → Pages**.

## Login siswa
- Nama harus ditulis sesuai data sekolah; huruf besar/kecil tidak masalah.
- Password menggunakan NISN siswa.
- Pada halaman hasil, NISN otomatis disamarkan.

## Perlindungan yang sudah diterapkan
- NISN dan nama peserta didik tidak ditulis sebagai teks terbuka di source code aplikasi.
- Data siswa terenkripsi dan hanya terbuka ketika kombinasi nama + NISN sesuai.
- Login dibatasi sementara setelah tiga percobaan salah.
- Halaman meminta mesin pencari untuk tidak mengindeks aplikasi.

## Catatan keamanan penting
GitHub Pages adalah hosting statis dan halaman tetap dapat diakses publik melalui tautan. Enkripsi sisi browser ini melindungi dari pembacaan data secara langsung di source code, tetapi bukan pengganti autentikasi server/database. Untuk keamanan setingkat sistem resmi jangka panjang, gunakan backend seperti Firebase Authentication + Firestore Security Rules atau server API.
